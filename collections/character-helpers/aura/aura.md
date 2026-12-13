Spread a paladin's auras to allies with one command: Aura of Protection, Aura of Courage, Aura of Devotion, Aura of Warding and Aura of the Sentinel. The alias uses whichever of these the character has as an action (exact name) and skips the rest. The auras are applied through the paladin's own actions; the alias removes your aura from allies who leave it and works out who is in range on the OTFBM map, using justhalf's [maplib](https://avrae-maplib.justhalf.page/).

**Usage**
- `!aura` - after moving: apply your auras to every ally in range and remove them from allies who left it.
- `!aura -x Vaelin` - refresh, but leave Vaelin out.
- `!aura add Vaelin "Vorn (Griffon)"` - apply the auras to named combatants (no range check).
- `!aura drop Vaelin` / `!aura drop all` - remove your auras.

Allies are player characters, plus anything controlled by a player who has a character in the fight (companions they added). Combatants the DM adds with `!i add` (a Lair, custom enemies) are never allies. If the DM also has a character in the fight, their monsters count as allies too; leave them out with `-x <name>`.

**No double bonuses:** the paladin running `!aura` never gets the effect, since their sheet already gives them the aura. Nor does anyone who already has that aura: Paladin 6+ for Aura of Protection, Paladin 10+ for Aura of Courage, or anyone with the aura as an attack. A second paladin's oath aura set up as an action can't be detected.

**Several paladins:** each paladin's alias only removes the auras it applied, and never takes an aura off a creature that is still inside another paladin's aura. Auras applied with `!a` directly instead of this alias aren't tracked, so `!aura` won't remove them on a refresh; use `!aura drop <name>` for those.

Aura of Warding's resistance to spell damage isn't applied automatically; players still apply it themselves.

**Range:** set `auraRange` to choose how range is measured. The player's uvar wins, then the server's svar, then `grid`.
- `grid` (default): grid distance from the paladin's closest occupied square, including height.
- `circle` (house rule, e.g. `!svar auraRange circle`): the aura is a circle centred on the paladin's token, with radius = aura range (10 ft., 30 ft. at Paladin 18) plus half the token's width rounded down: Medium 12 ft., Large 15 ft., Huge 17 ft., Gargantuan 20 ft. A creature is in the aura when at least half of one of its squares is inside the circle. Height is ignored.
