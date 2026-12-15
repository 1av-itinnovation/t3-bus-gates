# NAIA Terminal 3 – Bus Gate Flights

Display board for Cebu Pacific departures from the Terminal 3 bus gates
(131, 132, 133A, 133B, 134A, 134B).

**Live board:** https://1av-itinnovation.github.io/t3-bus-gates/

> Ongoing development. The board currently shows test flight data.

## What's in this repository

| File | Purpose |
|---|---|
| `index.html` | The board page |
| `data.json` | Current flights, updated automatically |
| `assets/` | Logo |
| `.github/workflows/pages.yml` | Publishes the board to GitHub Pages |

## How the board works

- The page reads `data.json` every 30 seconds and updates itself.
- Flight details are shown as plain text only.
- The page loads nothing from other sites except Google Fonts for the lettering.
- All times are Manila local time.

## Data shown

Flight number, destination, gate, departure time and status.
No passenger or personal data is used.

---
Maintained by 1Aviation IT Innovation.
