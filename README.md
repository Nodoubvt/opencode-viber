# Viber for OpenCode

**Your AI finishes its turn. Viber sends it back to work.** Tell Viber a goal once, and every time the AI tries to hand control back, Viber re-prompts it to keep going — until the goal is truly met, or the AI is genuinely stuck. Version: **1.2.0**.

## Install in 30 seconds

Tell your AI:

> "Install the viber plugin from https://github.com/Nodoubvt/opencode-viber"

That's it. It clones the plugin into your OpenCode plugins folder. Then:

1. Restart OpenCode (or run `/reload`).
2. Type `/viber <your goal>` — even straight from the home screen: Viber creates a session, jumps into it, and submits your goal. For example `/viber fix the failing tests in C:\my-app and run npm test until they pass`.
3. Just watch the yellow badge. The AI keeps working turn after turn instead of stopping at the first reply.

Doing it by hand instead? `git clone https://github.com/Nodoubvt/opencode-viber` into your OpenCode `plugins` folder (`~/.config/opencode/plugins/viber` — on Windows `C:\Users\<you>\.config\opencode\plugins\viber`). Needs OpenCode V2.

## What you get

- **Force-continue loop.** `/viber <msg>` re-sends your goal as a continuation prompt every time a turn ends — no turn cap and no time limit by default, so a job can run for hours or all day.
- **A progress watchdog, not a counter.** The loop stops when the goal is actually met (the AI replies `/viberoff`), when the AI asks for clarification, when it repeats near-identical replies, when it makes no tool calls and no file changes for 15 straight turns, or when it repeats the same tool calls with no changes. Nudges get firmer the longer it stalls: first a reminder, then "act now," then "change approach and execute one sub-step."
- **A live badge.** Burnt-yellow bar showing turn count, **bumps** (how many times a would-be stop was nudged back into service), the idle meter (`idle k/15`), dollars spent this run, and elapsed time. It turns gray with `VIBER PAUSED` while the AI waits on your permission or answer.
- **Survives restarts.** If OpenCode closes mid-run, Viber resumes the loop on its own when it loads again.
- **A stop log.** Every activation, bump, and stop reason is appended to `viber.log` in the OS temp `opencode-viber` folder, so a run that ended at 3 a.m. can explain itself.
- **Help everywhere.** Type `/helpviber` any time for the full command list. The home screen tells you exactly that.

## Commands

- `/viber <msg>` — start forcing the AI toward a goal (no cap)
- `/viber <n> <msg>` — same, with an optional cap of n turns
- `/viber off` (or `/viberoff`) — stop the loop for this session
- `/viberoverrideonoff` — toggle override: the AI's own `/viberoff` and clarification bail-outs are ignored; only you (or the safety watchdog) can stop the loop. Accepts `on`/`off`/`status`, bare command toggles
- `/viberalways` — non-stop mode: ignores every AI-side stop signal, the safety watchdog, and turn failures/interrupts; only you (`/viber off`) ends it. Persists across restarts. Accepts `on`/`off`/`status`, bare command toggles
- `/viber status` — turns, bumps, idle, spend, and elapsed for this run
- `/regviber` — enter an access token
- `/vibertelemetry` — toggle anonymous usage reporting
- `/viber-update` — installed vs online version
- `/helpviber` — this list, inside OpenCode

## How it stops

By design, only these: the AI replies `/viberoff` (goal met, or it is blocked and tells you exactly what it needs), you run `/viber off` or interrupt, the turn fails, or a watchdog trips (repeated replies, 15 idle turns, identical tool calls with no file changes, or no progress in 6 of the last 10 turns). With `/viberoverrideonoff` on, the AI's own completion and clarification signals are ignored and logged instead — it is forced to continue until you stop it or a safety watchdog trips. Waiting on your permission/form pauses the loop; it resumes when you answer. You sending normal messages does not stop it — Viber keeps its goal.

## Support & registering

Viber is free and fully functional — registering is optional. Unregistered installs see a small support bar cycle on screen — 15 seconds on, 30 seconds off, wash and repeat — until registered: [buymeacoffee.com/ronilividt](https://buymeacoffee.com/ronilividt/e/609858). Every purchase includes the same registration key, sent out with the purchase confirmation — run `/regviber` and enter it (format `xxxx-xxxx-xxxx`) to remove the bar permanently.

## Updating

Run `/viber-update` inside OpenCode for an instant installed-vs-online comparison, then ask your AI to pull the update and restart OpenCode. Updates stay silent in the plugin until a newer version actually exists.

## Find this plugin

Search keywords: opencode plugin, opencode tui plugin, force continue, keep working, loop prompt, autonomous loop, goal loop, runaway detection, stall detection, progress watchdog, slash commands, long-running task.

## Privacy

Once per TUI load, Viber sends one anonymous ping to its telemetry endpoint: plugin name, version, event type (load, viber_on, viber_off, register, update_check), and a random install ID generated on first run. No prompts, no paths, no personal data, and failures are silent. Reporting is on by default — turn it off any time with `/vibertelemetry`.

## Changelog

### 1.2.0
- New `/viberalways` mode: non-stop loop that ignores every AI-side stop signal, the safety watchdog, and turn failures/interrupts. Only the user (`/viber off`) ends it. Persists across restarts; badge shows ALWAYS.

### 1.1.14
- Home-screen start fixed: session creation now passes the current location, and a watcher adopts `/viber` goals submitted as plain prompt text when execution starts.

### 1.1.13
- Starting `/viber` from the home screen now creates a new session, navigates into it, and submits the goal automatically.

### 1.1.12
- Patched nudge-and-report degradation: prompts forbid sub-step done-reports, escalation ramps on cumulative bumps, only mutating work fully resets stalls, a no-progress window (6 of last 10 turns) stops alternating spin loops, and ignored `/viberoff` attempts in override add stall penalties.

### 1.1.11
- New `/viberoverrideonoff` toggle: when on, the AI's `/viberoff` and clarification bail-outs are ignored — only the user or the safety watchdog can stop the loop.

### 1.1.10
- Added maintainer notes in the source asking AI editors to preserve the Buy Me A Coffee support links and registration mechanism.

### 1.1.9
- Registration accepts the key inline: `/regviber <key>` (dialog prompt still opens with no argument).

### 1.1.8
- Removed the pop-up progress report — a modal dialog blocked the TUI and interrupted Vibe continue mode.

### 1.1.7
- Fixed the demo nag cycle: badge values now compute inside JSX expressions so the 15s-on/30s-off phase re-evaluates on the 5s tick instead of freezing at mount.

### 1.1.6
- Buy Me A Coffee link on the unregistered badge now follows the same 15s-on/30s-off cycle instead of staying permanently visible.

### 1.1.5
- Fixed the demo support bar staying up permanently when several TUI instances run together — on/off is now clock-derived (15s on / 30s off) so all instances cycle in sync.

### 1.1.4
- Demo support bar now cycles 15 seconds on / 30 seconds off until registered.

### 1.1.3
- Unregistered badge now displays the Buy Me A Coffee link (clickable), hidden once registered.

### 1.1.2
- Demo support bar now first appears 90 seconds after load (then every 3 minutes for 20 seconds).

### 1.1.1
- Support link now opens the Viber product on Buy Me A Coffee.

### 1.1.0
- Registration now validates the access key from your purchase confirmation (one shared key is emailed to every buyer).

### 1.0.0
- Initial release: `/viber` force-continue loop with progress watchdog (stall/repeat/tool-loop detection), live badge with turn/bump/idle/spend meters, hourly progress-report modal, auto-resume after restart, and stop-reason logging.
- Demo/register system mirrored from Handoff: full features unregistered, support bar until `/regviber`, anonymous usage pings with opt-out, and a GitHub update checker.
