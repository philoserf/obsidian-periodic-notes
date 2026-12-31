# Commit the release bundle

Superseded by [ADR 0018](0018-ship-a-fresh-local-build.md).

We put `main.js` back under version control to use the same release checks as our other Obsidian plugins. Both the pull request and the release had to produce a bundle identical to the one in git. This time a difference stopped the release.

This replaces [ADR 0013](0013-build-the-bundle-at-the-tag.md). Even a dependency update could now need a new bundle in the same branch. We taught Dependabot to rebuild it.

## Considered Options

- **Build only from the tagged source.** Fewer conflicts, but nothing in the checkout to compare the release against as the plugin template required.
