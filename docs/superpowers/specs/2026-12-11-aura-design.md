# `!aura` — Paladin aura spreader (design)

## Why
Paladins forget to apply Aura of Protection / Aura of Warding to allies, and
every time the paladin moves it takes many commands to drop the aura from
allies who left range and add it to allies who entered. One command should do
the whole refresh.

## Goals
- `!aura` — refresh: drop the aura effects from every combatant, then apply
  them to every ally within range of the paladin on the OTFBM map.
- `!aura add <names...>` — apply to specific combatants (no range check).
- `!aura drop <names...>` / `!aura drop all` — remove from specific / all combatants.
- Applying uses the paladin's **provided actions** (`!a "Aura of Protection"`,
  `!a "Aura of Warding"`), so bonuses and effect text stay whatever those actions define.

## Non-goals
- Automating spell-damage resistance (Avrae can't distinguish spell damage).
- Re-implementing the aura math in the alias.

## Approaches considered
- A. Wrap the actions, names typed by hand — still requires knowing who's in range.
- B. Alias creates effects itself — duplicates the actions; user wants the actions used.
- **C (chosen): map-based refresh via maplib, applying through the provided actions.**

## How it works
- Multiline alias: a `<drac2>` block does the removal and target selection,
  then emits one `!a "Aura of X" -t A -t B ...` line per aura the paladin has.
- Removal: loop over `combat().combatants`, `remove_effect(<aura effect name>)`.
- Range: `maplib.open_map().distance(paladin, ally, reach=True)`; 10 ft,
  30 ft at Paladin level 18+.
- Auras offered: only those the character actually has as actions
  (Warding only for Oath of the Ancients).

## Builder's calls (flag for review)
- "Ally" = any PC (no `monster_name`), plus any combatant whose `controller` is a
  player who controls a PC in this combat (catches player-added companions like
  "Vorn (Griffon)"; at this table players add their own companions).
- `-x <name>` excludes a combatant from the refresh; `!aura add` covers misses.
- Combatants with no token on the map are skipped and listed in a warning.
- Outside initiative: error with usage text.
- Lives at `collections/character-helpers/aura/aura.alias` + `aura.md`.

## Effect names (confirmed from the actions' output)
- `Aura of Protection` (Save Bonus: CHA mod; has a "Leave" button)
- `Aura of Warding` (has a "Leave" button)
- Both actions target companions too (e.g. "Vorn (Griffon)"), so allies are not only PCs.
