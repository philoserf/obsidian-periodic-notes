# Let Obsidian draw the settings

We give Obsidian a description of the settings, one page per period. Obsidian supplies the pickers and knows which fields belong in search. Turn off weekly notes and their format drops out of search as well as out of sight.

We can test the pages as data. The price is a minimum of Obsidian 1.13. Settings themselves are a plain object. The calendar is the only part of the plugin that still needs Svelte.

## Considered Options

- **Build each control by hand.** The earlier native tab ran on older versions, but we had our own path suggestions, timers for saves and code to put a rejected edit back.
- **Svelte settings.** The first settings components shared a writable store with the rest of the plugin. Even a command had to read the store to get a format.
