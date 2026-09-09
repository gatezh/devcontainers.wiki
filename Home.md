# devcontainers wiki

Operational runbooks for this repo — the procedures that live in GitHub settings rather than in the tree, and so can't be reviewed in a PR.

For what the images *are* and how to consume them, see the [README](https://github.com/gatezh/devcontainers#readme) and the per-image `README.md` files.

## Runbooks

- **[Branch Protection and Renovate Auto-Merge](Branch-Protection-and-Renovate-Auto-Merge)** — making `master` require the `CI complete` check so Renovate's grouped agent-tool bumps merge themselves on green. Covers the ruleset click-path, the two bypass actors this repo needs, verification, and troubleshooting.

## Conventions

Pages here should be procedures with exact UI labels and runnable commands, not background reading. Anything that belongs next to the code — naming rules, Dockerfile style, how to add a new image — belongs in `.claude/CLAUDE.md` and `.claude/rules/` instead, where it is versioned with the thing it describes.
