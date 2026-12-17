---
title: "Rubbish calendar for Rapperswil"
date: 2026-12-17T21:35:07+01:00
draft: false
---

Rapperswil-Jona (or Rappi) has a mobile app that reminds you of the next rubbish
collection. While that's fine and all, I wanted an
[iCalendar](https://en.wikipedia.org/wiki/ICalendar) file, for a couple of
reasons:

- I want to show the next collection date on our family dashboard
- I'm too lazy to enter the dates into Google Calendar (or give a photo to Gemini
  and have it create the events)
- Since the city doesn't provide one, reverse engineering how their app works
  sounded like a fun weekend project

After a couple of hours with Antigravity and Claude, I've made a little website
that fetches upcoming collections from the city's internal API and serves them
as .ics files. Pick your collection district and the kinds of rubbish you care
about, and voilà. The tool is at
[entsorgung-rappi.coster.li](https://entsorgung-rappi.coster.li), and its source
code is on [acoster/entsorgung_rj](https://github.com/acoster/entsorgung_rj).

I also took the liberty of writing a tiny page to help you figure out which
district you're in, since all the city provides is a PDF with a map.
