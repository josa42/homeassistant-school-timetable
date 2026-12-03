# School Timetable for Home Assistant

Custom integration that turns your kids' school timetables into Home Assistant
calendars. Each kid gets one calendar entity named after them, with one event per school
day and the day's lessons in the event description.

Everything is edited in a **Stundenplan** panel in the sidebar: kids, their
weekly grids, and the shared list of school and public holidays. Holidays can be
typed in, loaded for a Bundesland from the OpenHolidays API, or imported from an
ICS file. The panel lists the kids down the left,
with Ferien and Settings underneath them.

## What it generates

A date produces an event for a kid when all of these hold:

| Condition | Where you set it |
|---|---|
| A timetable is in force on that date | Timetable `valid from` / `valid to` |
| That weekday has at least one lesson | The lesson grid |
| The date is not a school or public holiday | Shared holiday list |
| The kid has no personal day off | Days off, per kid |

Classes with the same name get the same colour, so a week reads at a glance.

The event runs from the first lesson's start to the last lesson's end:

```yaml
calendar.schule_anna:
  state: on
  attributes:
    message: Schule (Anna)
    start_time: "2026-09-14 08:00:00"
    end_time: "2026-09-14 13:25:00"
    description: |-
      08:00 Mathe
      08:50 Deutsch
      09:55 Sport
      10:45 Englisch
```

Nothing is stored per day. Events are generated from the timetable whenever
something asks for them, so an edit in the panel shows up immediately.

## Requirements

- Home Assistant **2026.9.1** or newer

<!-- ha-marketplace:exclude-start -->
## Installation

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=josa42&repository=homeassistant-school-timetable&category=integration)

[Manual installation](docs/manual_installation.md) covers adding the repository
by hand and installing without HACS.
<!-- ha-marketplace:exclude-end -->

Restart Home Assistant, then add the integration under **Settings → Devices &
Services → Add integration → School Timetable**. There is nothing to configure
in the dialog; it only creates the entry that the panel and the calendars hang
off.

## Usage

Open **Stundenplan** in the sidebar.

1. **Add a kid.** A calendar entity named `Schule (<name>)` appears right away.
2. **Add a timetable.** Give it a label such as `2026/27` and a start date. It
   starts empty, with the default lesson times from Settings.
3. **Fill in the subjects.** The week is laid out like a calendar: click a slot
   to name the class, click an entry to rename or remove it. A class can run
   over two periods, for a Doppelstunde. Each dialog saves on its own, so there
   is nothing to save separately. Click a row's times to move, add or remove a
   period.

A kid's page has two views, switched with the toggle in the top right: the
timetable, and that kid's days off. Every view has a button in the bottom corner
that adds whatever that view holds, and the same action sits in the menu in the
top right.

Adding, renaming and deleting a kid or a timetable, and adding a day off, all
live in the menu in the top right. A timetable's label and date range are edited
there too, under *Stundenplan bearbeiten*.
4. **Add holidays** under Ferien, by hand, by loading them for your Bundesland,
   or by importing an ICS file from the menu in the top right.

Under Settings, the default lesson times decide what a new timetable starts
from.

### Timetables and dates

A kid can hold several timetables, each valid for a date range. Where two ranges
cover the same day, the one with the later start date wins. That covers both the
yearly rollover and the mid-year change:

```
Anna
  2025/26       2025-08-11 → 2026-07-10
  2026/27       2026-08-10 → 2026-11-06
  2026/27 neu   2026-11-09 → 2027-07-09   ← in force
```

Leaving `valid to` empty makes a timetable open-ended.

### Holidays

The holiday list is shared by every kid, since Ferien and Feiertage are set per
Bundesland. Anything that affects one kid only, such as a sick day or their
school's Pädagogischer Tag, goes in that kid's **freie Tage** instead. A day off
has a first and a last day, so a week of illness is one entry.

Rows can be ticked off in bulk to delete them together, or to run a search and
replace across their names, which is the quick way to fix up a batch of imported
entries.

*Ferien und Feiertage laden* fetches the school and public holidays of one
Bundesland from [OpenHolidays](https://www.openholidaysapi.org), from a year back
to two years ahead. Loading again updates those rows in place, so run it once a
year to pick up the next school year. Holidays of a single town, such as the
Augsburger Friedensfest, are left out and can be added by hand.

Importing an ICS file writes normal, editable rows. Importing the same feed
again matches on the iCal UID and updates those rows in place; rows you added by
hand are never touched. Recurring events are expanded, from a year back to three
years ahead.

## Automations

The calendar entity is a normal Home Assistant calendar, so the built-in trigger
does the work, offset included:

```yaml
automation:
  - alias: Wake Anna up an hour before school
    triggers:
      - trigger: calendar
        entity_id: calendar.schule_anna
        event: start
        offset: "-01:00:00"
    actions:
      - action: light.turn_on
        target:
          entity_id: light.anna_bedroom
```

<!-- ha-marketplace:exclude-start -->
## Development

```sh
make install   # create ./venv and install test dependencies
make test      # pytest
make lint      # ruff
make dev-up    # Home Assistant in Docker on :8123, with this repo mounted
```

See `AGENTS.md` for the design decisions behind the data model and the panel.
<!-- ha-marketplace:exclude-end -->
