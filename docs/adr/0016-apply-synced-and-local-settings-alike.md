# Apply synced and local settings alike

We apply changes from Sync just as we apply edits in the tab. Both compare the new settings with what the index last used. A change of folder, format, week start or which periods are enabled costs a scan. A new template leaves every existing note where it was.

A failed save gets reported, but we still apply the edit the tab shows. Until a save succeeds, a reload can lose it.

## Considered Options

- **Read once at startup.** The next local edit could write the old settings back over a change from another device.
- **Rescan on every save.** We could walk the journal for each letter typed in a template path.
- **Wait for a successful save.** The tab could show a period enabled while its ribbon icon was still missing.
