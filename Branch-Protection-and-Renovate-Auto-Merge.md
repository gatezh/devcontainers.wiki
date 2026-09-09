# Branch Protection and Renovate Auto-Merge

Runbook for making `master` require the `CI complete` check so Renovate's grouped agent-tool PRs merge themselves on green.

Do the steps in order. Step 3 is the one that can deadlock open PRs if you skip step 2.

---

## What this sets up

| Piece | Where it lives | State |
|---|---|---|
| `CI complete` aggregate job | `.github/workflows/ci.yml` | on `master` (added in #126) |
| `automerge: true` on the agent-tools group | `.github/renovate.json5` | on `master` |
| `Allow auto-merge` repo setting | Settings → General | enabled |
| Ruleset requiring `CI complete` | Settings → Rules → Rulesets | **created manually — steps below** |

Renovate relies on its default `platformAutomerge: true`, which uses GitHub's *native* auto-merge. Native auto-merge is only offered on a PR that is **blocked by something**. With no ruleset, every PR is `CLEAN` the moment it opens, GitHub never offers auto-merge, and Renovate silently falls back to merging from its own run — which is the race that left #121 open and green for 3.5 weeks. The ruleset is what makes the whole mechanism work.

---

## Step 1 — Confirm `Allow auto-merge` is on

1. Go to the repository's main page.
2. Click the **Settings** tab. (If it isn't visible, use the **More** dropdown.)
3. In the left sidebar, click **General**.
4. Scroll to the **Pull Requests** section.
5. Confirm the checkbox **Allow auto-merge** is ticked.

Or from the CLI:

```bash
gh api repos/gatezh/devcontainers --jq '.allow_auto_merge'
# expect: true
```

---

## Step 2 — Drain every PR that predates `CI complete`

**Do this before step 3.**

A required status check that never appears blocks a PR forever. Any PR whose head commit branched before `CI complete` existed in `ci.yml` produces no such check, so once the ruleset is active it can never satisfy it.

```bash
# List open PRs and whether their head SHA has a "CI complete" check
for pr in $(gh pr list --state open --json number --jq '.[].number'); do
  has=$(gh pr view "$pr" --json statusCheckRollup \
        --jq '[.statusCheckRollup[]?.name] | index("CI complete") != null')
  echo "PR #$pr  CI complete present: $has"
done
```

For every PR reporting `false`, either merge it now, or rebase it onto a `master` that already contains `CI complete` so a fresh run produces the check.

This applies every time the check is renamed, too — changing the job's `name:` in `ci.yml` orphans every open PR in exactly the same way, and the ruleset has to be updated to match.

---

## Step 3 — Create the ruleset

Use a **ruleset**, not a classic branch protection rule:

- Rulesets are GitHub's current mechanism; classic branch protection is legacy.
- They are free on public repositories, and `gatezh/devcontainers` is public.
- Bypass is per-actor and explicit, including GitHub Apps installed on the repo — classic protection only has the blunt `enforce_admins` toggle.

### 3.1 — Open the ruleset editor

1. Repository → **Settings** tab.
2. Left sidebar, under **Code, planning, and automation**, click **Rules**, then **Rulesets**.
3. Click **New ruleset** → **New branch ruleset**.

### 3.2 — Name and enforcement

4. Under **Ruleset Name**, enter: `master`
5. Set the enforcement dropdown (defaults to **Disabled**) to **Active**.

> Leaving it **Disabled** creates the ruleset without enforcing anything, and the Rule Insights tab will still show what *would* have been blocked. A safe way to look before committing.

### 3.3 — Bypass list

6. In the **Bypass list** section, click **Add bypass**.
7. Select **Repository admin**, then **Add Selected**.
8. Leave the mode as **Always allow**.

**Repository admin is required.** Rulesets do *not* exempt admins automatically — unlike classic branch protection's `enforce_admins=false`. Without it your own direct pushes to `master` are blocked.

**GitHub Actions is not offered here, and that is expected.** The bypass picker lists repository roles (Deploy keys, Repository admin, Maintain, Write) and *GitHub Apps installed on the repo* — for this repo: Claude, Copilot, Copilot code review, Claude agent, Renovate, Travis CI. GitHub Actions is built into GitHub rather than an installed app, so it does not appear.

Do **not** add **Renovate** to the bypass list. Renovate is supposed to be *subject* to the rule — waiting for `CI complete` is the entire mechanism. Bypassing it would merge bumps with no CI at all.

See [Known gap: the ralphex-fe bump workflow](#known-gap-the-ralphex-fe-bump-workflow) below before you finish.

### 3.4 — Target branches

9. In the **Target branches** section, click **Add a target**.
10. Choose **Include default branch**.

`master` is the default branch, so this targets exactly it and keeps working if the default is ever renamed.

### 3.5 — The rule

11. Under **Branch protections**, tick **Require status checks to pass**.
12. In the settings that appear, add the check by name: type `CI complete` and click the **+** icon.
13. Leave **Require branches to be up to date before merging** **unticked**.

> Ticking it makes checks "strict": every PR must be rebased onto the newest `master` before merging, which re-runs CI on each rebase and reintroduces a variant of the race this whole setup exists to avoid.

14. Do **not** tick **Require a pull request before merging**, and do **not** add required reviews. Renovate cannot approve its own PR, so a review requirement would block every bump permanently.

15. Optionally tick **Restrict deletions** and **Block force pushes** — both are on by default for new rulesets and neither interferes with anything here.

16. Click **Create**.

### 3.6 — CLI alternative

Creates the same ruleset. The repository-admin bypass is omitted because GitHub does not document the numeric role ids — add it through the UI afterwards.

```bash
gh api --method POST repos/gatezh/devcontainers/rulesets --input - <<'JSON'
{
  "name": "master",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["refs/heads/master"], "exclude": [] }
  },
  "rules": [
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [{ "context": "CI complete" }]
      }
    }
  ]
}
JSON
```

---

## Known gap: the ralphex-fe bump workflow

`.github/workflows/update-and-build-ralphex-fe.yml` pushes a version-bump commit **directly to `master`** as `github-actions[bot]`. `ci.yml` only triggers on `pull_request`, so a pushed commit never carries a `CI complete` status.

**Whether the ruleset blocks that push is unverified.** GitHub's documentation says required status checks apply "before collaborators can make changes to a branch", which reads as covering pushes, but it never states it plainly, and `github-actions[bot]` cannot be added to the bypass list (see 3.3). Do not assume either way.

**This is safe to leave unresolved while you set the ruleset up**, because that workflow is `workflow_dispatch` only — it never fires on its own. Nothing breaks silently.

**To find out, test it deliberately:**

```bash
# Dispatch it as a no-op version bump (same versions already in the Dockerfile)
gh workflow run update-and-build-ralphex-fe.yml
gh run watch
```

If the `Commit and push changes` step fails with a protected-branch rejection, the ruleset does block pushes. The fixes, best first:

1. **Teach Renovate to bump Bun and Hugo, and delete the workflow.** `ARG BUN_VERSION` and `ARG HUGO_VERSION` in `ralphex-fe/Dockerfile` carry no `# renovate:` annotation, which is the only reason a manual workflow exists. Annotating them routes those bumps through the same PR + auto-merge path as the four agent tools and removes the direct push entirely. This is the real fix.
2. **Convert the workflow to open a PR** instead of pushing, so the bump flows through CI like everything else.
3. **Push with a GitHub App or PAT identity** that *can* be added to the bypass list. Works, but adds a secret to manage for a workflow that should not need one.

---

## Step 4 — Verify

```bash
# 1. The ruleset exists and is active
gh api repos/gatezh/devcontainers/rulesets --jq '.[] | {id, name, enforcement}'

# 2. It requires exactly "CI complete", non-strict, and lists the admin bypass
gh api repos/gatezh/devcontainers/rulesets/<ID> --jq \
  '{bypass: [.bypass_actors[] | {actor_type, actor_id, bypass_mode}],
    rules: [.rules[] | select(.type=="required_status_checks") | .parameters]}'

# 3. An open PR now reports as blocked rather than CLEAN
gh pr view <PR> --json mergeStateStatus --jq .mergeStateStatus
# expect: BLOCKED (while CI runs) -> then auto-merge becomes available
```

The real end-to-end test is the next Renovate bump: it should open, go green, and merge with no Renovate run in between and no manual click.

---

## Troubleshooting

**A PR sits at `BLOCKED` forever and shows no `CI complete` check.**
Its head commit predates the `ci-complete` job. Rebase it onto current `master`. This is what step 2 prevents.

**`update-and-build-ralphex-fe.yml` fails at `git push` with a protected-branch rejection.**
Expected if the ruleset gates pushes — `github-actions[bot]` cannot be added to the bypass list. See [Known gap: the ralphex-fe bump workflow](#known-gap-the-ralphex-fe-bump-workflow) for the three fixes, best first.

**Your own `git push` to `master` is rejected.**
The **Repository admin** bypass is missing. Rulesets do not exempt admins by default.

**Renovate PRs go green but still don't merge.**
Check in this order:
1. `gh api repos/gatezh/devcontainers --jq '.allow_auto_merge'` → must be `true`.
2. The ruleset is **Active**, not Disabled.
3. The required check name is exactly `CI complete` — it must match the job's `name:` in `ci.yml`, not the job id `ci-complete`.
4. The Mend portal. Commit `88a2161` records that portal toggles can override a correct `renovate.json5`. If PRs are being *created*, Silent mode is off, but automerge can still be overridden there.

**`CI complete` fails with `Jobs missing from ci-complete.needs: <name>`.**
Working as intended. Someone added a job to `ci.yml` without adding it to `ci-complete`'s `needs` list. Add it. `CI complete` is the only required check, so an unwatched job would otherwise fail while the gate stayed green.

---

## Why the gate is shaped this way

- **One aggregate check, not N required checks.** Per-image builds are path-filtered by `detect-changes`, so most of them are legitimately skipped on any given PR. Requiring them individually would deadlock every PR that doesn't touch that image.
- **`CI complete` accepts `success` *or* `skipped`.** That is what lets the path-filtered builds skip without blocking.
- **`ci.yml` has no `paths:` filter on `on: pull_request`.** A required check that never runs blocks a PR forever, so CI must trigger on every PR. The always-on jobs are lint-only and finish in seconds.
- **The job uses `if: always()`, not `if: !cancelled()`.** GitHub counts a **skipped** required check as *passing*. With `!cancelled()`, a cancelled run would skip `ci-complete`, and the ruleset would read that skip as green.
- **`minimumReleaseAge: '3 days'`, except claude-code.** These bumps merge unreviewed and publishing follows automatically, so non-claude tools soak for three days first. `@anthropic-ai/claude-code` is tracked at latest deliberately.

---

## References

- [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) — availability: public repos on GitHub Free
- [Creating rulesets for a repository](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)
- [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- [Managing auto-merge for pull requests](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository)
- [Renovate `platformAutomerge`](https://docs.renovatebot.com/configuration-options/#platformautomerge) — carries the warning that `automerge` + `platformAutomerge` with *no* required status check selected can auto-merge PRs with failing tests
- [REST API: create a repository ruleset](https://docs.github.com/en/rest/repos/rules)

---

## Sources

- [#116](https://github.com/gatezh/devcontainers/pull/116) — introduced `automerge: true` for the agent-tools group
- [#121](https://github.com/gatezh/devcontainers/pull/121) — the bump PR that sat open and green for 3.5 weeks, exposing the race
- [#123](https://github.com/gatezh/devcontainers/pull/123) — the docs-only PR that would have deadlocked under a path-filtered CI
- [#126](https://github.com/gatezh/devcontainers/pull/126) — origin of this page: the `CI complete` aggregate check, dropped path filters, and the auto-merge fix

> **On UI labels:** GitHub's own documentation lags its settings UI. The click-paths above were corrected against the live UI on 2026-09-09 — the docs still said *"Code and automation"* where the sidebar reads *"Code, planning, and automation"*, and listed Target branches before the Bypass list. If a label here doesn't match what you see, trust the UI and fix this page.

*Last verified: 2026-09-09 (steps 3.1–3.5 checked against the live UI)*
