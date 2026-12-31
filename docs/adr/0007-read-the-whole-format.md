# Read the whole format that wrote the note

We recognise a Markdown note in its configured folder by the same Moment format we use to name it. We take as many parts from the end of the path as the format writes. With `YYYY/MM`, the year lives in the directory. Reading only `09.md` once put every September in the current year, even when filling in the new note's template.

A matching frontmatter property takes precedence. That gives a note called `standup.md` a way to say which day it belongs to. Move it outside the daily folder and that claim no longer counts.

## Considered Options

- **A date at the start of the name.** The loose parser let a title follow the date, but a dated file could count without fitting the journal's format.
- **Try the basename as well.** A flat note could stand in for a nested one, even when the missing directory held part of the date.
