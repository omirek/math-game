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
movement, attack, special-attack, and death animations. Golems move 20% slower
than their previous speed.

Wind Elementals use the matching sprite sheets in `assets/elemental/wind/`.
Their share of each wave increases with difficulty. Regular attacks use
`sounds/wind_attack.mp3` and knock defenders back. Every seventh attack summons
a tornado that deals damage inversely proportional to distance to all living
defenders, pulls non-champion defenders close, then
launches them in random directions. Defenders slow down as they approach, and
the tornado's damage and effects weaken with their distance when it starts.
Mages take 20% damage and are affected by only 20% of Wind Elemental knockback
and tornado pull/launch force.

Shadow Flames use the sprites in `assets/elemental/shadow/` and appear every
other wave, with their numbers increasing at the highest difficulty. Their
powerful fireballs have a 20% chance to inflict a high-damage burn lasting 120
ticks. Every sixth attack curses nearby defenders,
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

Mages keep healing the same ally for at least two seconds before selecting a
different healing target, and prioritize reaching that ally over fleeing nearby
enemies. Adaptive difficulty changes once per wave based on answer accuracy and
speed, with very fast, accurate rounds increasing it more quickly. It scales
math problems, enemy numbers, and enemy composition, with
harder waves containing somewhat more Wind Elementals and Shadow Flames.
The Champion's subdued golden War Cry aura lasts five seconds; its damage buff
lasts about 8.3 game seconds.

The enlarged math challenge appears in the panel to the left of the battlefield
and shows the current problem's gold reward as a coin icon and count.
Recruitment controls are stacked vertically on the right. While the game is
running, number keys enter an answer and Enter submits it, even when the answer
field is not focused. The top bar emphasizes the current wave and gold, with
the score shown more compactly.

The simulation runs at 0.75x speed by default; the `speed` cheat can change it.
The cheat console can spawn enemies with `spawn golem`, `spawn wind_elemental`,
`spawn shadow_flame`, or `spawn enemy_champion`.
