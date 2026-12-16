# 🧱 BLOCKY AURAS!

A third-person blocky-avatar aura-rolling game on a classic green stud
baseplate — built to just work in any browser, on any device. No build
step, no libraries, no installs: open `index.html` and play.

## What's in this base build

- **You play as a blocky character in third person** — classic yellow
  head & arms, blue shirt, smiling face. He walks (with swinging arms and
  legs), sprints, jumps, and does a celebration spin when you roll.
- **The map is just green studs** — a 48×48 stud baseplate under a bright
  sky with blocky drifting clouds, exactly like classic blocky worlds.
- **One aura for now: Common** — the soft **white misty aura**, rarity
  **1 in 2**. Since it's the only aura in the game right now, every roll
  lands it (the 1-in-2 rarity takes effect naturally once rarer auras join
  the pool and share the rolls). Rolling again stacks up copies in your
  inventory, and the white mist swirls around your character everywhere
  you go once equipped.
- **Big green ROLL! button** (or press `R`) with a spin animation, light
  pillar, mist burst and a reveal banner. New auras auto-equip.
- **🎒 Inventory** — see your auras and how many of each you've rolled,
  equip/unequip them, rename your character, and change your shirt color.
- **🏆 Collection** — your aura catalogue with a discovered-progress bar
  (currently 1 of 1: Common).
- **📜 Daily Quests** — four working daily quests (roll 10×, walk 500
  studs, jump 25×, equip an aura). Finish one and hit **CLAIM!** to earn
  a free aura roll. Quests and claims reset at midnight.
- **Saves automatically** in your browser (rolls, auras, outfit, name,
  sound). There's a reset button in the Inventory if you ever want a
  fresh start.

## Controls (every device)

| Action | Desktop | Touch |
| --- | --- | --- |
| Move | `W A S D` or arrow keys | Left virtual joystick |
| Look around | Hold mouse & drag | Drag anywhere on screen |
| Zoom | Mouse wheel / pinch | Pinch |
| Jump | `Space` or the JUMP button | JUMP button |
| Roll aura | `R` or the ROLL! button | ROLL! button |
| Sprint | Hold `Shift` | Push joystick to the edge |
| Inventory / Collection / Quests | `I` / `C` / `J` | Top-right buttons |

## Tech notes

- Single self-contained `index.html` — a small custom 3D renderer on
  Canvas 2D (perspective projection, painter-sorted faces, projected
  studs). Nothing to download, so it works offline and loads instantly.
- Frame-rate independent movement (delta-time based), DPR-aware
  rendering with automatic quality scaling on weaker devices, reduced
  particle counts on touch devices, safe-area insets for notched phones.
- Sound effects are synthesized live with the Web Audio API — no audio
  files needed. Toggle with the 🔊 button.

## Adding more auras later

Everything is data-driven: add an entry to the `AURAS` array at the top
of the script in `index.html` (name, rarity, `odds`, description) and it
automatically appears in rolling, the Inventory, and the Collection.
Rolls pick from the pool weighted by `1/odds`, so rarer auras (bigger
`odds`) naturally show up less often as the pool grows.
