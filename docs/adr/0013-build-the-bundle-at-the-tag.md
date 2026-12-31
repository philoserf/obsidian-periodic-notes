# Build the bundle at the tag

Superseded by [ADR 0014](0014-commit-the-release-bundle.md).

We stopped committing `main.js`. The release workflow already checked out the tag and built the file it attached. The only reader of the committed copy was a check that compared it with another build.

Two branches changing unrelated source files could still conflict in the same 74 KB of JavaScript. Leaving the bundle out let us merge those changes independently. A checkout needed a build before it could be installed.

## Considered Options

- **Keep the comparison.** It caught a missed rebuild, but a missed rebuild in a branch made no difference to what shipped.
