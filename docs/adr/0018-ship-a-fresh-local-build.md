# Ship a fresh local build

We attach a fresh build to a release and leave `main.js` out of git again. The template's CI and release workflows are gone. We run the checks locally and a checkout alone no longer gives us an installable plugin.

This replaces [ADR 0014](0014-commit-the-release-bundle.md). For our own vault, setting `OBSIDIAN_DEPLOY_DEST` makes a build copy the bundle, manifest and stylesheet into place. With it set, even a build we only meant to try changes the installed copy.

## Considered Options

- **Commit the bundle.** It gave the release checks something to compare against, but those checks had gone and the conflicts remained.
- **Deploy separately.** A build left the vault alone, at the cost of another step each time we wanted to try it there.
