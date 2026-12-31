# Index each calendar set separately

Superseded by [ADR 0002](0002-one-calendar-per-vault.md).

We kept a map of files for each calendar set. Two sets could each have a daily note for Monday. Switching sets changed which one the commands opened, and the switcher looked for related files in the active set.

That made the set part of almost every question we asked of the cache. Even looking up a file by path needed a rule for which set to try first. We tried the active one.

## Considered Options

- **One map by path.** The first cache had room for only one answer about a file, even when it belonged to two sets.
- **The daily notes interface.** The earlier commands used the library's lookups. We replaced them with a cache the plugin could share with other plugins.
