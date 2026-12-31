# Drop the date switcher

We took out the date and related files switchers together. That left the plugin with no other community plugin to install. The calendar takes you to a date and the jump commands find the nearest existing note, but neither understands a phrase typed in the switcher.

## Considered Options

- **Keep Natural Language Dates.** It supplied the date parser for the switcher and was our only plugin dependency. Even when we had quarterly notes we had to leave quarters out of the switcher because the parser didn't know them.
