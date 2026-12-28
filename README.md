# Cron Builder

**Live:** https://shimrana00-ux.github.io/cron-builder/

Cron expressions are write-only for most of us. This page builds them visually:
pick from quick options or type each field yourself, read the schedule back in
plain English, and check the next five times it will actually fire in your
local timezone before you ship it to a server.

## Highlights

- Five field editors (minute, hour, day of month, month, day of week) with
  quick-pick dropdowns and free-text entry
- Full field syntax: `*`, steps like `*/15`, ranges like `1-5`, lists like
  `1,15,30`, and stepped ranges like `2-10/2`
- Plain-English translation, e.g. "At 9:00 AM, Monday through Friday"
- Next 5 run times with relative labels ("in 3.5 hours")
- Correct handling of the classic cron quirk: when both day-of-month and
  day-of-week are restricted, the job fires when either one matches
- Presets for the schedules everyone actually uses, plus a copy button

## Running it

Single file, no dependencies: open `index.html` in a browser.

## License

[MIT](LICENSE)
