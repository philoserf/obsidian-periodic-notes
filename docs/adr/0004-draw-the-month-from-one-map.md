# Draw the month from one map

The calendar looks up the visible month once per refresh. Each cell gets a file or an empty place in the same map. Whether a click can create a note is a separate question. A disabled day still has a square on the calendar, while a disabled week column takes up no room.

We sometimes redraw for a file that has nothing to do with the calendar. Fifty lookups are cheap enough to save us having to know which listener ran first.

## Considered Options

- **Subscribe in each cell.** The first port gave all 42 days and up to six weeks their own subscriptions to the same changes.
- **Refresh only for indexed files.** By the time the calendar hears of a deletion, the index may already have forgotten the file whose dot needs to go.
