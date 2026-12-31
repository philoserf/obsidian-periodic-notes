# Sort the keys when we jump

We sort the keys for one kind of note each time we look for a neighbour. We still search the result by halves. Every public lookup checks the file against the vault, so a missed deletion costs a jump another sort and another try, and the search can reach the next real note.

This replaces [ADR 0008](0008-cache-the-order-of-notes.md). Removing a missing neighbour spoiled the very list the next pass was going to use. We gave up the saving on repeated jumps through an unchanged journal and took the bookkeeping out of every write.

## Considered Options

- **Keep the sorted lists.** They paid off between changes, but the search itself could invalidate one on every pass.
