# Test the rules outside Obsidian

We keep the rules in modules Bun can load. Obsidian supplies types at development time, but the app itself supplies the values. The code that listens for a metadata change reads the property for us, for instance, so a test of which date wins can supply its own reader.

That leaves the order in which Obsidian delivers events to be checked in the vault. A test can show what removing a file does to the index without ever finding out whether the listener runs.

## Considered Options

- **Copy the rule into the test.** We did this for template rendering and cache keys. The tests could stay green after the code they described had changed.
