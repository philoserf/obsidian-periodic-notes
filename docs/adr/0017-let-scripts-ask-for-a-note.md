# Let scripts ask the plugin for a note

The command `periodic-notes:create` takes a day and a kind of note and prints the vault path without opening a pane. A script can ask for the week containing a day without knowing how we name weeks. It gives the day as `YYYY-MM-DD` whatever format we use in the vault.

The command looks in the same index as a ribbon click and calls the same creation code on a miss. Two requests for the same path can share a creation in progress. An error goes back to the terminal.

## Considered Options

- **Have scripts write journal files.** They could write a file directly, but would have to know where it belongs and how to fill it from the template. A note found by frontmatter might already be there under another name.
