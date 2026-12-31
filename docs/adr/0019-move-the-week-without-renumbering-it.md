# Move the week without renumbering it

We start the week on Monday unless you choose Sunday or the language default. A language tag can't tell us that an iPad showing Sunday first was set to Monday. We change Moment's locale so the calendar, weekly lookups and weekday tokens move together. Other plugins see the change too, until we restore the locale on unload.

When Sunday moves to the end of the preceding week, the other six days keep their local week number. Languages can still disagree on week one. ISO weeks keep their own Monday start, so we use the fourth day of a calendar row to label and open it. The Sunday at the left edge can belong to the previous ISO week.

## Considered Options

- **Follow the language alone.** No setting to keep, but the same journal could start its weeks on different days on different devices.
- **Hold the January day that defines week one fixed.** We tried that. In a year beginning on Sunday, moving that Sunday could renumber the whole year's weekly notes under the English rule.
