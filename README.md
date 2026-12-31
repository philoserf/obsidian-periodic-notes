# Periodic Notes

![Status: Stable](https://img.shields.io/badge/Status-Stable-brightgreen.svg)

Create and manage daily, weekly, monthly, and yearly notes in [Obsidian](https://obsidian.md/). Originally created by [Liam Cain](https://github.com/liamcain/obsidian-periodic-notes).

## You probably shouldn't install this

This is personal tooling, not a general-purpose plugin. It is opinionated in ways that only make sense for one person's workflow:

- **Single user.** The only known installation is the maintainer's. Breaking changes ship without migration paths (see `CHANGELOG.md` — 1.3.0 removed the quick switcher and NLDates dependency, 2.0.0 dropped quarter granularity, openAtStartup, legacy migrations, and reset existing settings to defaults).
- **Fork, not upstream.** This diverged from `liamcain/obsidian-periodic-notes` and is not a drop-in replacement. Settings, features, and internal structure have all changed. The [architectural decisions](docs/adr/) explain how the fork evolved.
- **Svelte 5 + Vite.** The calendar sidebar uses Svelte 5 runes. The rest of the plugin uses native Obsidian APIs. There is no compatibility layer for older Obsidian versions.
- **No issue triage for feature requests.** Bugs are welcome; feature requests from other users will almost always be closed as out-of-scope.

If you want something similar, the code is MIT-licensed — fork it and adapt. Don't expect upstream to accommodate your workflow.

## Features

- Four granularities — daily, weekly, monthly, yearly — each independently enabled with its own format, folder, and template.
- Sidebar calendar view. Click any day, week, month, or year to open (or create) that note.
- Template tokens for date math, including offsets like `{{date+1d:YYYY-MM-DD}}`.
- Jump forwards or backwards to the closest existing note at the same granularity.
- Ribbon icons and full command palette integration.
- Cmd-click (macOS) / Ctrl-click to open in a split.

## Usage

- **Ribbon icons** — one per enabled granularity, each opening that granularity's note for the current period. Right-click any of them for a menu of all enabled granularities.
- **Command palette** — `Open today's daily note`, `Jump forwards to closest weekly note`, etc. One set of commands per enabled granularity.
- **Calendar sidebar** — run `Periodic Notes: Show calendar` to add it to the right panel. Click a day, week number, month, or year to open or create that note. Right-click for delete/file-menu actions.
- **Command line** — `obsidian periodic-notes:create date=2026-10-28 granularity=week` gets or creates the note for that period, from its template, and prints its vault path without opening it. Both flags are optional: `granularity` defaults to `day` and `date` to today. On failure it prints `error: ` and the reason.

## Settings

Requires Obsidian 1.13 or later.

**First day of the week** sits at the top of the settings tab: Monday (the default), Sunday, or Language default. It sets where the calendar's rows begin and which days a weekly note covers. Changing it keeps `ww` week numbers, except for the days that move into another week. Which week counts as week 1 still follows your language, so two devices in different languages can number the same week differently. ISO formats (`GGGG-[W]WW`) are Monday-first whatever it says. It is a setting because the plugin cannot read your device's First Day of Week preference.

Each granularity has its own page in the settings tab. The page's entry shows its format and folder, or "Off", and carries a warning badge when the folder or template doesn't exist yet. Format, Folder and Template appear only while the granularity is enabled. A value that would place notes outside the vault is rejected and never saved. A folder or template that doesn't exist yet is saved with a warning. Settings synced from another device take effect without restarting Obsidian.

| Setting  | Description                                                                                                                                                                                                                |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Enabled  | Turn this granularity on or off.                                                                                                                                                                                           |
| Format   | Moment.js format string. Defaults: `YYYY-MM-DD` (day), `gggg-[W]ww` (week), `YYYY-MM` (month), `YYYY` (year).                                                                                                              |
| Folder   | Folder where these notes live. Nested folders in the format string (e.g. `YYYY/MM/YYYY-MM-DD`) are supported — a note is matched on the whole path the format renders, so a file must actually sit at that depth to count. |
| Template | Markdown file applied as the template when a new note is created.                                                                                                                                                          |

## Template Tokens

Tokens are replaced when a new note is created from a template.

**The sections below are limits, not just groupings.** A token listed under one granularity is replaced only in that granularity's notes; anywhere else it is left in the note as literal text. In particular the parameterized `{{date:FMT}}` and `{{time:FMT}}` forms are **daily-only** — a monthly template containing `{{date:YYYY}}` writes those characters out verbatim. Use `{{month:YYYY}}` or `{{year:YYYY}}` instead. The unparameterized `{{date}}`, `{{title}}` and `{{time}}` work everywhere.

### All granularities

| Token                   | Replaced with                |
| ----------------------- | ---------------------------- |
| `{{date}}`, `{{title}}` | The new note's basename.     |
| `{{time}}`              | The current time as `HH:mm`. |

### Daily notes

| Token                           | Replaced with                                                               |
| ------------------------------- | --------------------------------------------------------------------------- |
| `{{yesterday}}`, `{{tomorrow}}` | Adjacent day formatted with the daily format.                               |
| `{{date:FMT}}`                  | The note's date, at the current time of day, formatted with `FMT`.          |
| `{{date+1d:YYYY-MM-DD}}`        | The note's date offset by the given amount, formatted. Supports `+` or `-`. |
| `{{time+2h:HH:mm}}`             | The current time of day offset by the given amount, formatted.              |

### Weekly notes

| Token                   | Replaced with                                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{{monday:YYYY-MM-DD}}` | Monday of the active week, formatted. Same for `sunday`…`saturday`. Format is required. With Monday first, `sunday` is the week's last day; with Sunday first, its first. |

### Monthly notes

| Token                  | Replaced with                                  |
| ---------------------- | ---------------------------------------------- |
| `{{month:MMMM YYYY}}`  | First day of the month, formatted.             |
| `{{month-1M:YYYY-MM}}` | Offset month (previous month here), formatted. |

### Yearly notes

| Token              | Replaced with                                |
| ------------------ | -------------------------------------------- |
| `{{year:YYYY}}`    | First day of the year, formatted.            |
| `{{year-1y:YYYY}}` | Offset year (previous year here), formatted. |

Offset units follow [Moment.js](https://momentjs.com/docs/#/manipulating/add/): `y` years, `M` months, `w` weeks, `d` days, `h` hours, `m` minutes, `s` seconds.

## Alternatives

- [liamcain/obsidian-periodic-notes](https://github.com/liamcain/obsidian-periodic-notes) — the original upstream this fork diverged from.
- [Daily Notes](https://help.obsidian.md/daily-notes) — Obsidian core, daily granularity only.
- [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) — sidebar calendar without periodic-note management.
