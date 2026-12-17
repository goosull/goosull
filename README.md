<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sheet-dark.svg">
  <img alt="goosull: a hand-drawn survey sheet. A dotted route climbs contour lines from camp to the edge of the map, marked terra incognita." src="assets/sheet-light.svg" width="100%">
</picture>

I follow a question until it turns into something I can build, then build it to find out where I was wrong.
This page is the map so far. Most of it is still blank, which is the point.

## Legend

| | |
|:--|:--|
| **surveyed** | Rust ownership and lifetimes · SQLite as the file format of an app |
| **surveying** | how software agents hand work to each other · MCP |
| **unmapped** | formal methods · what a proof really buys a program |

## Camp

**[loomboard](https://github.com/goosull/loomboard)**: a shared context board for agents that work together.
Status, context and handoffs live in SQLite and are served over HTTP, so an agent can read the shared work, claim a card and signal the next one.
Rust, pre-release, built in the open.

## Field notes

- `2026-12` started loomboard: what does an agent need to know before it picks up someone else's work?
- `2026-11` read how SQLite locks a WAL file until it finally made sense
- `2026-10` rewrote the same borrow-checker fight three times; the third one was a design problem

<sub>Know a path I have not found? Open an issue on any repo and draw it in.</sub>
