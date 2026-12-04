A potion management alias for using potions in D&D 5e with Avrae. Based on justhalf's potion alias, modified to use DMG 2024 potions as the default.

## Usage

`!potion <potion name>` - Drink the named potion
`!potion <potion name> -t <target>` - Administer potion to a target
`!potion list` - List all available potions
`!potion info <potion name>` - Get detailed info about a potion
`!potion setup <potion name> <args>` - Set default arguments for a potion

## Options

- `-t <target>` - Target a combatant (can specify multiple)
- `-choice <option>` - Configure potion options (e.g., `-choice grease` for Oil of Slipperiness)
- `-rr <n>` - Use the potion multiple times
- `nobag` - Don't manage bag inventory
- `-bag <bagName>` - Prioritize a specific bag
- `-dur <duration>` - Override default duration
- `max` or `gift` - Maximize healing/damage rolls
- `sadv` / `sdis` - Advantage/disadvantage on saving throws
- `-d <dice>` - Add extra damage or healing
- `nomap` - Don't update OTFBM map tokens

## Examples

- `!potion heal -rr 3` - Drink 3 Potions of Healing
- `!potion grow -t Alex` - Feed Potion of Growth to Alex
- `!potion slip -choice freedom` - Use Oil of Slipperiness for Freedom of Movement
- `!potion info invisibility` - Read about Potion of Invisibility

## Subscriptions

Use `!potion sub` and `!potion unsub` to manage which potion sources you're subscribed to. The default subscription is DMG 2024 Potions.

## Credits

Original alias by [justhalf](https://github.com/justhalf/avrae_justhalf_collection). Modified by Triboar Guildhall to use DMG 2024 rules as the default.

