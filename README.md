# NBA Live

A one-file NBA app: live scores, schedule, standings, team pages, player profiles (current and retired), career and playoff history with game-by-game logs, MVP voting history, and an unofficial MVP leaderboard.

## How to use

Download **`NBA Live.html`** and double-click it. It opens in your browser (Chrome, Edge or Firefox). No install and no API key are needed.

- Live data comes from ESPN's public feed and refreshes automatically (every 20 seconds while games are live).
- MVP voting results (2003-04 to 2025-26) and Rookie of the Year winners come from Basketball-Reference and are built into the file.
- `index.html` is the same file, named so it can be hosted with GitHub Pages.

## Ask AI

The **Ask AI** tab opens *NBA AI*, a chat page hosted on claude.ai that answers NBA questions and searches the web when needed. You need to be signed in to Claude to use it. Its source is in `nba-ai/index.html`; it only works when hosted on claude.ai.

## Notes

- Unofficial app, not affiliated with the NBA or ESPN.
- ESPN's feed is undocumented and could change; if data stops loading, the app shows a "Data unavailable" message.
