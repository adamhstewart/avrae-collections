Spread a paladin's Aura of Protection and Aura of Warding to allies with one command. The auras are applied through the paladin's own actions; the alias removes stale aura effects and works out who is in range on the OTFBM map (10 ft., 30 ft. at Paladin 18), using justhalf's [maplib](https://avrae-maplib.justhalf.page/).

**Usage**
- `!aura` - after moving: drop the auras from everyone, then apply them to every ally in range.
- `!aura -x Vaelin` - refresh, but leave Vaelin out.
- `!aura add Vaelin "Vorn (Griffon)"` - apply the auras to named combatants (no range check).
- `!aura drop Vaelin` / `!aura drop all` - remove the auras.

Allies are player characters, plus anything controlled by a player who has a character in the fight (companions they added). Combatants the DM adds with `!i add` (a Lair, custom enemies) are never allies.

**Several paladins:** each paladin's alias only removes the auras it applied, and never takes an aura off a creature that is still inside another paladin's aura. Auras applied with `!a` directly instead of this alias aren't tracked, so `!aura` won't remove them on a refresh; use `!aura drop <name>` for those. Aura of Warding's resistance to spell damage isn't applied automatically; players still apply it themselves.
