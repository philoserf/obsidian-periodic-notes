# Keep one calendar per vault

Each period has one format, one folder and one optional template. The ribbon, commands and calendar all use them. We can put weeks in a different folder from days, but we can't switch between two daily journals.

This replaces [ADR 0001](0001-index-each-calendar-set.md). Taking out the choice of calendar took out the set manager, the pages for naming and copying sets, and a level of the cache. A command asking for today's note needs only the day.

## Considered Options

- **Named sets.** We could switch journals without changing any settings, at the cost of carrying the active set through settings, commands and lookups.
