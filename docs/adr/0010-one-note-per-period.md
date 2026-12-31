# Give each period one note

We index one note for each period, by both path and period start. If two files claim the same day, a day written in frontmatter wins over a date read from a filename. Otherwise the path that sorts first wins. That's arbitrary, but the calendar and the jump commands agree whichever folder Obsidian visited first.

We keep the other claims out of both lookups and remember them separately. Delete the winner or change its date and the next file takes its place. Both files stay on disk.

## Considered Options

- **Last file seen.** A second scan could give the day to a different file.
- **Forget the loser.** We did that even after settling the order. Deleting the winner left the day empty until a rescan found the other note again.
