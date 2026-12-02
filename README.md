# math-game

## Art assets

Unit sprites use Kenney's [Tiny Dungeon](https://kenney.nl/assets/tiny-dungeon) tileset.
The tileset is distributed under CC0; its included license is in
[`assets/tiny-dungeon/License.txt`](assets/tiny-dungeon/License.txt).

The battlefield grass, trees, ground, and castle tiles use Kenney's
[Tiny Town](https://kenney.nl/assets/tiny-town) tileset, also CC0; see
[`assets/tiny-town/License.txt`](assets/tiny-town/License.txt).

Regular enemies use the Rock Golem sprites in `assets/elemental/golem/`.
The folder includes a static sprite and horizontal sprite sheets for idle,
movement, attack, special-attack, and death animations.

Wind Elementals use the matching sprite sheets in `assets/elemental/wind/`.
They appear about once per four regular enemies and use a longer-range gust
attack that damages and knocks defenders back.
Every seventh attack pulls non-champion defenders close to the Wind Elemental,
then launches them in random directions. Defenders slow down as they approach,
and both effects weaken with their distance when the tornado starts.

Shadow Flames use the sprites in `assets/elemental/shadow/` and appear once
every two waves. Their powerful fireballs inflict a high-damage burn lasting 120
ticks on every seventh attack. Every sixth attack curses nearby defenders,
slowing their attack-cooldown recovery.
Burns use the four `Fogo` flame frames, and fireballs use a rotating
16-frame sprite sheet aimed in one of eight directions. Shadow Flames show a
mana bar, keep an archer-like distance from defenders, prioritize defenders who
are not already burning, and blink to a nearby position when at least four
defenders surround them and they have enough mana. Blinks have no separate
cooldown; they use the death animation to vanish and its reverse to reappear.

Mages can intercept a Shadow Flame fireball within 22 pixels, spending 20 mana
and redirecting it toward the nearest living enemy, which the redirected
fireball ignites. Each mage can do this once per 360 simulation ticks.

The simulation runs at 0.75x speed by default; the `speed` cheat can change it.
The cheat console can spawn enemies with `spawn golem`, `spawn wind_elemental`,
`spawn shadow_flame`, or `spawn enemy_champion`.
