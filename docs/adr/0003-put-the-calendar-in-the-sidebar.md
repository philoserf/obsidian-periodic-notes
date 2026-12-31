# Put the calendar in a sidebar view

The calendar belongs to Periodic Notes and opens a note just as a ribbon click does. Much of the separate Calendar plugin duplicated work we already did. We kept its view name, `calendar`, so a saved layout could still place it, and left out its settings, word counts and confirmation before creation.

The little week we used to put in every Markdown view went away separately. There is no calendar to maintain in each editor any more. You have to show the sidebar to see one.

## Considered Options

- **A separate plugin.** Calendar had its own settings and sources for the dots. Here a dot tells you only that the day has a note.
- **The timeline in each note.** It put the week and a relative date beside the text, but tied a piece of calendar UI to every Markdown view.
