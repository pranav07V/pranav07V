<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-dark.svg">
  <img src="card-light.svg" width="760" alt="Pranav Valaboju. B.Tech Computer Science, GITAM, 2026. Builds bots, automation and desktop apps in Python, SQL and JavaScript.">
</picture>

Most of what I build checks something that is tedious to check by hand.

**[agent-scout](https://github.com/pranav07V/agent-scout)** checks whether an AI agent skill is safe to install. Every six hours it looks for new skills and MCP servers, runs them through three security checks, and opens a pull request for up to three a day. A weekly job reads which ones I merged or closed and adjusts what it looks for.<br>
`Python` `GitHub Actions` `SQLite` `LLM APIs`

**[walk-guard](https://github.com/pranav07V/walk-guard)** checks whether I really got up. It is a Windows 11 app that asks for a walk every 30 minutes, then watches for keyboard and mouse activity to see if the walk happened.<br>
`Python` `Tkinter` `SQLite` `Win32 API`

**An inspection app** (private) replaces a department's paper registers. Records used to arrive in different formats, often with totals that disagreed. Now staff enter them in one place, and the app generates the reports. The department uses it today.<br>
`JavaScript`

**GitHub Dev Card Generator** (private) turns a GitHub profile into a card you can share. Type a username, and an AI agent reads that person's repos and languages and makes the card. I started it at a GeeksforGeeks and Google workshop.<br>
`Python` `FastAPI` `Google ADK` `Gemini` `MCP` `Docker`
