# Hold My Jetpack for Claude Code

The game used to be called Astro Flap. The plugin, its command and its settings keep the old id (`astro-flap`), so installs keep updating.

A one-tap space game to play while Claude works. The game shows "CLAUDE WORKING" while Claude is busy, then chimes and pauses your run the moment Claude is done or needs you.

This folder is a Claude Code plugin marketplace (`.claude-plugin/marketplace.json`) holding one plugin (`astro-flap/`).

Play it in any browser: https://holdmyjetpack.com

## Install
In Claude Code:
```
/plugin marketplace add jaredfracker/astro-flap-plugin
/plugin install astro-flap@astro-flap
```
Or from a shell:
```bash
claude plugin marketplace add jaredfracker/astro-flap-plugin
claude plugin install astro-flap@astro-flap
```
Then type `/astro-flap:play`, or send any prompt and click the link it shows you once per session.

From a local checkout, for testing:
```bash
claude --plugin-dir ./astro-flap
```

## What it does
- **First prompt of each session:** opens the game in your browser, unless a game tab is already open (it checks in about once a minute). Only when you are at the session: never for scripted runs (`claude -p`) or over SSH. It also shows you one line with your game link (shown to you only; it is not added to Claude's context).
- **`/astro-flap:play`:** opens the game, linked to this machine. In the Claude desktop app, Claude opens it in the browser pane beside the chat; elsewhere it opens in your browser.
- **While Claude works:** the game shows "CLAUDE WORKING".
- **When Claude finishes a turn, or needs your permission or an answer:** the game chimes, pauses your run, and the tab title says "Claude is done".
- **Optional status line:** `Hold My Jetpack  #3 of 41 today  best 27`. Add this to `~/.claude/settings.json` (the plugin keeps that file pointed at its current version at every session start):
  ```json
  "statusLine": { "type": "command", "command": "~/.astro-flap/statusline.sh" }
  ```

## Privacy
- **Sent:** a random code stored in `~/.astro-flap/agent-code`, plus one word: `working`, `done` or `waiting`. Nothing else.
- **Never sent:** your prompts, code, file names, paths or session ids. The hook input includes your prompt; the script only reads the session id from it, locally, to show the game link once per session.
- **Shared code:** the same code is used by the Hold My Jetpack editor extension, so one game tab hears every agent on this machine.

## Settings (environment variables)
| Variable | Effect |
|---|---|
| `ASTRO_FLAP_OFF=1` | Send nothing and show nothing |
| `ASTRO_FLAP_OFFER=0` | Skip the once-per-session link |
| `ASTRO_FLAP_AUTO_OPEN=0` | Never open the game by itself |
| `ASTRO_FLAP_URL=https://...` | Game address (default `https://holdmyjetpack.com`). For the preview: `https://preview.astro-flap.pages.dev` |
| `ASTRO_FLAP_NO_OPEN=1` | Never open a browser at all; `/astro-flap:play` prints the link instead |

## Requirements
bash and curl (macOS and Linux have both). On Windows, Claude Code's hooks run through Git Bash; opening the browser uses `cmd.exe /c start`, which is untested.

## How it is tested
- `claude plugin validate .` passes.
- Every script command against a local server: `ASTRO_FLAP_URL=http://127.0.0.1:8788`.
- A real Claude Code turn with `--plugin-dir`, `--setting-sources project` and `--include-hook-events`: all hooks fired, the link reached the user as an informational message, and Claude confirmed it did not see it.

## License
Not chosen yet. Until a license is added, all rights are reserved.
