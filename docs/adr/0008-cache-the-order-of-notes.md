# Cache the order of notes

Superseded by [ADR 0012](0012-sort-when-jumping.md).

We kept a sorted list of keys for each period type and searched it by halves. A second jump through the daily notes took no sorting at all if the keys hadn't changed. Every change to the index had to tell us whether the list was still good.

## Considered Options

- **Sort on every jump.** This was simpler, but going through a journal one note at a time sorted the same days over and over.
