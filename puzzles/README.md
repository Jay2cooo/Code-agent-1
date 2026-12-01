# Agent Z — The relay vault

A visual puzzle for testing planning, backtracking, and state tracking. Open
`relay-vault.html` in Safari, Chrome, or Firefox. Everything on the page works
offline; there is no installation, server, API key, or Docker requirement for the
puzzle itself. Your separate Agent Z model still needs its normal setup.

## Mac quick start

If you have already cloned Code-agent-1, run these inside that repository:

```bash
git pull --ff-only
open puzzles/relay-vault.html
```

Or download `relay-vault.html` and double-click it in Finder.

## Let your agent attempt it

1. Click **Copy agent prompt**. This copies the map and every rule as ONE line,
   compatible with the `input()` prompt in your current `agent_z.py`.
2. Paste it at Agent Z's **You:** prompt. Do not paste it at the normal shell prompt.
3. Paste the returned route into **Agent's route**, then click **Check route**.
   Compact UDLR, direction words, JSON `{"moves":"DDRR..."}`, and JSON direction
   arrays are supported. Copy the actual moves, not explanatory prose.
4. Click **Replay checked route** to watch its valid moves. The check stops at the
   first violation and reports its step, position, and reason.
5. Click **Copy feedback** and paste that into Agent Z for a revised complete
   route from the start. The feedback includes the original puzzle again.
6. After a verified success, the feedback asks Agent Z to propose a short lesson
   for `puzzle_lessons.md` and request your approval to save it. In the next
   session, explicitly ask the agent to read that file.

If clipboard access is blocked, the page selects the text under **Prompt /
feedback text**. Press Command+C to copy it manually.

This page does not call Ollama, control your existing agent, write notes, or
train model weights. It is an environment and a deterministic verifier. Saved
lessons can inform later attempts; improved general reasoning is not guaranteed.
Test other, unseen puzzles to measure generalization. Your current text model
receives a complete text representation of the visual board.

## Rules

- Start at S. Move one cell with U, D, L, or R; no diagonal moves or waiting.
- Walls (#) cannot be entered. A blocked move changes nothing.
- Collect lowercase a and b to pass uppercase A and B. Keys are not consumed.
- Each entry onto EITHER T toggles ONE shared relay. It begins OFF.
- Gate X is open only when the relay is ON; gate Y only when it is OFF.
- Collect cores 1, 2, and 3, then enter E. Exit entry is blocked until all are held.
- Collected key/core cells become ordinary floor. Switches keep working.
- Finish in at most 140 successful moves. Extra moves after entering E invalidate
  a submitted route; stop the route at the exit.
- Coordinates include wall borders and are zero-based: (column, row).

## Human and reference modes

Use the on-screen direction buttons, or click a direction button and then use
arrow keys/WASD. Reset restarts the board. Keyboard movement is disabled while
you type into a text box or a route is replaying. Replay supports Pause/Resume
and respects the browser's reduced-motion preference.

The spoiler section runs breadth-first search over position, key inventory,
relay state, and collected cores. It is a deterministic reference solver, not an
AI result. The shortest valid solution is 104 moves. The solver's result is
explicitly labeled when checked, so it should not be counted as an agent success.
There are two switches, two locked doors, two relay gates, and three cores.

No attempts or scores persist in the browser. Copy feedback if you want to keep
an attempt. A single solved board does not establish that an agent has learned.

## Verification

The map was checked with independent Python state-space search and the browser's
JavaScript solver. Both find a 104-move shortest route. Legal/blocked moves, keys, relay states, core/exit requirements, the move limit,
route parsing, feedback, reset and playback callbacks were checked with Node.js
and a minimal DOM adapter. Generated board graphics were inspected at wide and
narrow widths. A full browser test could not run in this environment because its
browser download was blocked. No live Ollama run was performed.
