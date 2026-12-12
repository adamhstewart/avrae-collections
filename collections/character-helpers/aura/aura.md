Spread a paladin's Aura of Protection and Aura of Warding to allies with one command. The auras are applied through the paladin's own actions; the alias removes stale aura effects and works out who is in range on the OTFBM map (10 ft., 30 ft. at Paladin 18), using justhalf's [maplib](https://avrae-maplib.justhalf.page/).

**Usage**
- `!aura` - after moving: drop the auras from everyone, then apply them to every ally in range.
- `!aura -x Vaelin` - refresh, but leave Vaelin out.
- `!aura add Vaelin "Vorn (Griffon)"` - apply the auras to named combatants (no range check).
- `!aura drop Vaelin` / `!aura drop all` - remove the auras.

Allies are PCs, plus anything controlled by a player who has a PC in the fight (companions they added). Aura of Warding's resistance to spell damage isn't applied automatically; players still apply it themselves.
