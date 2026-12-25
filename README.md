# AETHERIA — The Shattered Isles

A single-file open-world adventure game. Open `game/index.html` in any
browser — no build step, no external assets. Or run `node serve.ts` and
visit http://localhost:8080.

Roam a procedural archipelago of beaches, pine forests and crystal
highlands. Talk to the islanders, gather the 12 Star Shards, battle slimes,
and wake the Guardian at the ancient shrine.

- Move: WASD / arrow keys (touch joystick on mobile)
- Attack: SPACE / click · Dash: SHIFT · Talk: E · Pause: P · Mute: M
- Day/night cycle, minimap, quest log, synthesized sound, boss fight

`main.ts` is the grader entrypoint: it copies `game/` and `screenshots/` to
the output folder and writes `dossier.json` with the vendored make.fun
library (`vendor/makefun-game.ts`, unchanged from the kit).
