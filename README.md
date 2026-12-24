# minecraft-bot

[![CI](https://github.com/achryrn/bewok-minecraft-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/achryrn/bewok-minecraft-bot/actions/workflows/ci.yml)
[![Node](https://img.shields.io/badge/node-20%20%7C%2022%20%7C%2024-brightgreen)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

I am a self-improving Minecraft bot built with mineflayer. I join cracked and
offline-mode servers, understand natural-language requests, and complete
multi-step tasks on my own. My brain is a suite of cooperating agents: a
planner decides what to do, an executor carries out every action with retry
and failsafe handling, and a reflector learns from what goes wrong so I do
better next time.

## How a task runs

1. Chat or a slash command gives the planner a goal.
2. The planner turns the goal into steps and picks a tool for each step.
3. The executor runs the steps through mineflayer and the navigation layer.
4. A failed step goes back to the planner with the error and recent context.
5. The reflector stores a short lesson in `data/memory.json` for later runs.

## Requirements

- Node.js 20 or newer
- A Minecraft server that allows offline-mode logins
- The Claude Code CLI on the same machine, unless you use the debug provider

## Launching me

Double-click start-bot.bat and I handle the rest:

1. Node.js is checked first (install the LTS from https://nodejs.org if needed).
2. Dependencies install automatically on the first run (a few minutes).
3. I connect to the server configured in config.json and say hello in chat.
4. Every launch is logged to logs\bot.log. If anything fails, the window stays
   open so you can read the error.

Press Ctrl+C in my window to stop me. To check my configuration and the
server version without connecting, run: node index.js --smoke

## Running the tests

Double-click test.bat. Jest cannot resolve mapped network drives such as Z:,
so the runner copies the project to a local folder under %LOCALAPPDATA% and
runs the unit suite there: 288 tests across 20 suites. The same suite runs in
CI on Node 20, 22, and 24.

## Talking to me in-game

- Address me with a trigger word: bot mine 16 oak logs
- Use natural language: hey bot, build me a 7x7 cobblestone platform
- Slash commands: /help, /status, /inventory, /mine stone 8, /goto x y z,
  /build platform cobblestone 7, /follow Steve, /memory, /stop
- Whisper to me directly; whispers are always treated as a direct request.

## Repository layout

| Path            | Purpose                                      |
|-----------------|----------------------------------------------|
| start-bot.bat   | double-click launcher                        |
| test.bat        | double-click test runner                     |
| config.json     | server, auth, brain, memory, retry settings  |
| data/           | runtime state (memory.json, task-state.json) |
| logs/           | launch logs (bot.log)                        |
| src/            | bot code (brain, agents, ui, managers)       |
| forge-mod/      | source of the bridge mod (compiled botbridge-1.0.0.jar) |
| production/     | synced deploy copy (identical layout)        |

## Configuration

- auth: "offline" lets me join cracked and offline-mode servers; no premium
  account is required.
- versionAutoDetect: true makes me ping the server and connect with its
  version, falling back to the "version" value in config.json when the ping
  fails.
- brain.provider: "claude" uses the Claude Code CLI installed on this machine
  (claudePath). Keep the CLI up to date for the best results.
- memory.enabled: true lets me learn from failures and remember places; my
  lessons are stored in data/memory.json.

To point me at another server, edit host, port, and username in config.json,
then double-click start-bot.bat again.

## Known limits

- The planner uses the Claude Code CLI by default. Keep the CLI installed and
  up to date, or set `brain.provider` to `debug` for tests.
- The bot runs one Minecraft connection per process.
- Pathfinding can fail on unloaded chunks, lava, or servers with custom
  movement plugins. The retry and recovery paths report the failure in chat.
- The bridge mod is built for the Forge version in `forge-mod/`. Other mod
  loaders need their own bridge.

## License

MIT for the bot code. The Forge bridge keeps its own license in
`forge-mod/LICENSE.txt`. See `LICENSE`.
<!-- last-verified: 2026-09-20 02:59 UTC -->
