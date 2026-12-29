# LocalExile Bug Reports

Dedicated issue tracker for bug reports submitted via LocalExile's in-game `/bug` command and the Waypoint launcher Bug Reports window.

## How reports land here

1. Players submit a bug report in-game (`/bug <message>` -> `/bug confirm <id>`) or from **Waypoint -> Bug Reports**.
2. The `LocalExile/bug-relay` Cloudflare Worker validates and redacts the payload and opens an issue in this repository labeled `in-game-bug`.
3. Players receive the created issue URL so they can follow up or attach screenshots directly on GitHub.

## Triage & Label Taxonomy

New reports are automatically triaged by `.github/workflows/bug-triage.yml`:

| Prefix / Label | Meaning |
| --- | --- |
| `component:core` | Stock/vanilla LocalExile server (no non-core mods, no LECE/Waypoint signals) |
| `component:modded` | Active non-core mods detected (`Active Mods` row present) |
| `component:lece` | LECE / ClientExtender / overlay / shader-node signals detected |
| `component:waypoint` | Launcher / Waypoint-originated report |
| `mod:<slug>` | Individual active mod(s) reported (up to first 5 per issue) |
| `category:<name>` | `gameplay`, `combat`, `quest`, `ui`, `crash`, `other` |
| `source:<name>` | `in-game`, `waypoint`, `crash` |
| `area:<id>` | World area ID (e.g. `area:2_9_town`) |
| `status:needs-triage` | Awaiting maintainer review (replace with `status:confirmed`, `status:needs-repro`, `status:moved-to-*`, or `status:wontfix`) |
| `possible-duplicate` | Similar open report found automatically |

> Please do not open pull requests here. Code fixes belong in [`LocalExile/LocalExile`](https://github.com/LocalExile/LocalExile), [`LocalExile/Waypoint`](https://github.com/LocalExile/Waypoint), or [`LocalExile/LocalExile-ClientExtender`](https://github.com/LocalExile/LocalExile-ClientExtender).
