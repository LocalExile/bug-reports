# LocalExile Bug Reports

Dedicated issue tracker for bug reports submitted via LocalExile's in-game `/bug` command and the Waypoint launcher Bug Reports window.

## How reports land here

1. Players submit a bug report in-game (`/bug <message>` -> `/bug confirm <id>`) or from **Waypoint -> Bug Reports**.
2. The `LocalExile/bug-relay` Cloudflare Worker validates and redacts the payload and opens an issue in this repository labeled `in-game-bug`.
3. Players receive the created issue URL so they can follow up or attach screenshots directly on GitHub.

> Please do not open pull requests here. Code fixes belong in [`LocalExile/LocalExile`](https://github.com/LocalExile/LocalExile), [`LocalExile/Waypoint`](https://github.com/LocalExile/Waypoint), or [`LocalExile/LocalExile-ClientExtender`](https://github.com/LocalExile/LocalExile-ClientExtender).
