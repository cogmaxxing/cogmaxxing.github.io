# Purgation Flamer: one mark (Darktide 1.14.3)

| Mark | Full name | Classes | Its page |
|---|---|---|---|
| Mk III | Artemia Mk III Purgation Flamer | Zealot, Sister Novitiate | https://cogmaxxing.github.io/weapons.html#w=artemia-mk-iii-purgation-flamer |

What the numbers count: every bar of the weapon at 80%, no talent, no blessing, no perk. Read in the code of the game, not tested in game. “The same”: less than 1% apart.

Special button, Bash: pushes the enemies in front of you.

With the trigger held, one critical shot makes the next 2 critical too. At 20% critical chance, about 43% of the shots are critical.

## Its shots

At short distance, on one enemy, every shot landing, the trigger held or pressed as fast as the weapon allows. Hip fire: the fire button alone. Braced or aimed shot: the fire button while you hold the aim button; the game has one or the other, by weapon. A shot that charges is at full charge. Recoil, spread and critical hits are not counted. A damage/s is the damage of a shot × the shots per second; a magazine, that damage × its shots. What a shot does beside its own hit, an explosion, an arc or an effect over time, is never in its damage/s: the row then says “without”, and that damage has its own rows.

### Hip fire

| Question | Mk III |
|---|---|
| Shots per second | 1.27 |
| Damage/s without its burn, Unarmoured, Unyielding, body or weakspot | 31.4 |
| Damage/s without its burn, Infested, Maniac, body or weakspot | 47.1 |
| Damage/s without its burn, Flak, body or weakspot | 54.9 |
| Damage/s without its burn, Carapace, body or weakspot | 7.85 |
| Damage/s without its burn from 15 m, Unarmoured, Flak, weakspot | 23.5 |
| Burn: stacks per second | 1.27 |
| Burn: stacks at most | 15 |
| Burn: its stacks go | 4 s after the last hit, then one each 0.5 s. Shots without a pause keep them all |
| Burn with every stack: damage/s, Unarmoured, Unyielding | 571 |
| Burn with every stack: damage/s, Infested | 476 |
| Burn with every stack: damage/s, Flak, Maniac | 381 |
| Burn with every stack: damage/s, Carapace | 76.1 |
| Shots in a magazine | 33 |
| Seconds to empty the magazine | 25.2 |
| Damage of a magazine without its burn, Unarmoured, weakspot | 817 |
| Damage of a magazine without its burn, Flak, weakspot | 1429 |
| Damage of a magazine without its burn, Carapace, weakspot | 204 |
| Critical chance added to that of the class, % | 0 |

What one shot touches: every enemy in a cone 15.6° wide (2.7 m across at 10 m) and 23 m long. No highest number. Each shot sends 8 rays, once: one straight ahead, 7 at random around it. A ray goes through every enemy on its way, whatever the hit mass, and stops at a wall, or at a shield turned to you. Each enemy touched takes the full damage and its own stack. An enemy between two rays takes nothing.

### Braced shot

| Question | Mk III |
|---|---|
| Seconds between two ticks on one enemy | 0.288 at first, 0.442 from tick 7, which comes after 2.44 s |
| Damage of the first tick, Unarmoured, Unyielding | 42.4 |
| Damage of the first tick, Infested | 31.8 |
| Damage of the first tick, Flak | 21.2 |
| Damage of the first tick, Maniac | 53 |
| Damage of the first tick, Carapace | 2.12 |
| Damage of a tick from tick 7, Unarmoured, Unyielding | 172 |
| Damage of a tick from tick 7, Infested | 129 |
| Damage of a tick from tick 7, Flak | 86 |
| Damage of a tick from tick 7, Maniac | 215 |
| Damage of a tick from tick 7, Carapace | 8.6 |
| Damage/s without its burn, on each enemy held in the flame, from tick 7, Unarmoured, Unyielding | 389 |
| Damage/s without its burn, on each enemy held in the flame, from tick 7, Infested | 292 |
| Damage/s without its burn, on each enemy held in the flame, from tick 7, Flak | 194 |
| Damage/s without its burn, on each enemy held in the flame, from tick 7, Maniac | 486 |
| Damage/s without its burn, on each enemy held in the flame, from tick 7, Carapace | 19.4 |
| Burn: stacks per second while the flame is held on the enemy | 2.89 |
| Burn: stacks at most | 15 |
| Burn: its stacks go | 4 s after the last hit, then one each 0.5 s. The flame held keeps them all |
| Burn with every stack: damage/s, Unarmoured, Unyielding | 571 |
| Burn with every stack: damage/s, Infested | 476 |
| Burn with every stack: damage/s, Flak, Maniac | 381 |
| Burn with every stack: damage/s, Carapace | 76.1 |
| The flame from tick 7 and the burn with every stack, together: damage/s, Unarmoured, Unyielding | 960 |
| The flame from tick 7 and the burn with every stack, together: damage/s, Infested | 767 |
| The flame from tick 7 and the burn with every stack, together: damage/s, Flak | 575 |
| The flame from tick 7 and the burn with every stack, together: damage/s, Maniac | 867 |
| The flame from tick 7 and the burn with every stack, together: damage/s, Carapace | 95.6 |
| Seconds to empty the magazine | 8 |
| Critical chance added to that of the class, % | 0 |

What the flame touches: every enemy in a cone 18° wide (3.2 m across at 10 m) and 23 m long. No highest number. 52 times a second, 8 rays leave: one straight ahead, 7 at random around it. A ray goes through every enemy on its way, whatever the hit mass, and stops at a wall, or at a shield turned to you. Each enemy touched takes the full damage and its own stack. Each has its own ticks, and takes one when the rays touched it during more than a third of the wait; with less, it goes back one tick.

### Ammunition

|  | Mk III |
|---|---|
| Magazine | 33 |
| Reserve | 158 |
| Ammunition of one shot from the hip | 1 |
| Reload from empty: magazine full, s | 2.75 |

## The hits

### The armor type of each enemy

Of its torso, then its health at Auric. Most of the body has another type on some enemies: Unyielding on the Reaper and Flak on the Scab Rager.

| Armor type | Enemies |
|---|---|
| Unarmoured | Dreg Bruiser 687.5, Dreg Ritualist 2500, Dreg Stalker 500, Dreg Tox Bomber 1000, Dreg Vanguard 1450, Groaner 300, Scab Sniper 500 |
| Infested | Mutated Poxwalker 400, Pox Hound 1400, Poxburster 1400, Poxwalker 375, Poxwalker Spewer 1600, Tentacled Poxwalker 450 |
| Flak | Admonition Champion 50000 and a shield, Armoured Groaner 625, Armoured Pox Hound 2200, Dreg Gunner 1400, Dreg Shotgunner 1000, Reaper 4000, Rinda Karnak 72000 and a shield, Rodin Karnak 72000 and a shield, Scab Bomber 750, Scab Bruiser 815, Scab Captain 50000 and a shield, Scab Gunner 1700, Scab Mauler 3700, Scab Plasma Gunner 1800, Scab Radio Operator 2000, Scab Shooter 500, Scab Shotgunner 1500, Scab Stalker 625, Scab Vanguard 1675 |
| Maniac | Dreg Rager 2000, Dreg Tox Flamer 1400, Mutant 4000, Scab Flamer 1400, Scab Trapper 900 |
| Unyielding | Beast of Nurgle 52500, Bulwark 4800, Chaos Spawn 47250, Daemonhost 40000, Pack Master 66000, Plague Ogryn 60000 |
| Carapace | Crusher 6500, Scab Rager 2500 |

Weakspots with an armor type of their own: Unarmoured: Armoured Groaner, Dreg Gunner, Dreg Shotgunner, Scab Bomber, Scab Bruiser, Scab Radio Operator; Infested: Armoured Pox Hound; Flak: Dreg Bruiser, Dreg Vanguard, Scab Rager; Unyielding: Reaper; Carapace: Pack Master, Rinda Karnak, Rodin Karnak, Scab Mauler, Scab Plasma Gunner.
There, read the column of that armor type, second number: for the head of a Scab Mauler, Carapace.

### Damage of one hit, up to 5 m: body/weakspot/critical

Some enemies take another share of every ranged hit in the body, not of an explosion, not counted here: ×0.75 Plague Ogryn, Chaos Spawn; ×0.6 Daemonhost. The numbers per second do not count it.

| Hit | Unarmoured | Infested | Flak | Maniac | Unyielding | Carapace |
|---|---|---|---|---|---|---|
| Hip fire: cloud | 25/25/32 | 37/37/48 | 43/43/56 | 37/37/48 | 25/25/32 | 6.2/6.2/8.0 |
| Braced shot: cloud, tick | 42/42/55 | 32/32/41 | 21/21/28 | 53/53/69 | 42/42/55 | 2.1/2.1/6.9 |
| Special push: push, center | 24 | 30 | 9.0 | 18 | 15 | 0 |
| Special push: push, sides | 0 | 10 | 0 | 0 | 0 | 0 |

The critical number counts that a critical hit first raises what the armor lets through, to 25% at least. Points that the attacks add themselves (“crit mod”): nothing.

### The same from 15 m

Between the two distances, the damage is in between.

| Hit | Unarmoured | Infested | Flak | Maniac | Unyielding | Carapace |
|---|---|---|---|---|---|---|
| Hip fire: cloud | 19/19/24 | 17/17/23 | 19/19/24 | 25/25/32 | 12/12/16 | 0/0/8.0 |
| Braced shot: cloud, tick | 21/21/28 | 15/15/19 | 11/11/14 | 21/21/28 | 21/21/28 | 0/0/6.9 |

### Which enemies each hit staggers

The game’s own function, one hit in the body of an enemy at rest: – none, L light, M medium, H heavy.

| Enemies | Hip fire: cloud | Braced shot: cloud, tick | Special push: push, center | Special push: push, sides |
|---|---|---|---|---|
| Mutated Poxwalker, Tentacled Poxwalker, Poxwalker, Scab Shooter | M | – | M | M |
| Groaner, Dreg Bruiser, Dreg Vanguard, Scab Stalker, Scab Bruiser, Scab Sniper, Scab Vanguard | M | – | M | L |
| Poxburster, Poxwalker Spewer, Dreg Stalker, Dreg Tox Bomber, Scab Rager | L | – | M | L |
| Dreg Tox Flamer, Scab Flamer, Scab Trapper | M | – | L | L |
| Armoured Pox Hound, Armoured Groaner, Pox Hound, Dreg Gunner, Dreg Ritualist, Dreg Shotgunner, Scab Mauler, Scab Bomber, Scab Shotgunner | L | – | L | L |
| Dreg Rager, Scab Gunner, Scab Radio Operator | L | – | L | – |
| Rodin Karnak: shield down | M | – | – | – |
| Scab Plasma Gunner | – | – | L | – |
| Beast of Nurgle, Daemonhost, Bulwark, Crusher, Reaper, Pack Master, Plague Ogryn, Chaos Spawn, Mutant | – | – | – | – |
| Admonition Champion, Scab Captain, Rinda Karnak: shield down | – | – | – | – |

While the void shield of a Captain, Champion or Karnak is up, nothing staggers them. When it breaks, they stagger for 4 s at Auric. Until it comes back, each hit has 11 times its strength against them: “shield down”. The two Karnaks start without it. Their stagger/s count neither.

## Mobility and stamina

This mark: dodges in a row 2; dodge distance, m 1.79; sprint speed bonus, m/s 0.016; full bar of stamina of the Zealot (1.5 back per second, from 0.75 s after the last cost) 7; full bar of stamina of the Sister Novitiate (1 back per second, from 0.75 s after the last cost) 6; walking speed while aiming, % of the normal speed 49; stamina of a push 2.

A dodge lasts 0.31 s (Zealot), 0.35 s (Sister Novitiate). The 12th in a row still goes 66% as far as the first.

## Defense

It does not block, and a hit can stun you out of every attack.

## What its hits leave on an enemy

The damage of an effect over time, on the body, beside that of the hit. “Stacks”: what one hit gives. The last two columns: the damage of one tick with one stack, and with as many as the column “At most”, against Unarmoured / Infested / Flak / Maniac / Unyielding / Carapace.

| Hit | Effect | Stacks | At most | Its stacks go | Between two ticks | A tick, 1 stack | A tick, at most |
|---|---|---|---|---|---|---|---|
| Hip fire | Burn | 1, 2 when critical | 15 | 4 s after the last hit, then one each 0.5 s | 0.5 s | 1.83 / 1.53 / 1.22 / 1.22 / 1.83 / 0.244 | 285 / 238 / 190 / 190 / 285 / 38.1 |
| Braced shot | Burn | 1 each 0.346 s, 2 when critical | 15 | 4 s after the last hit, then one each 0.5 s | 0.5 s | 1.83 / 1.53 / 1.22 / 1.22 / 1.83 / 0.244 | 285 / 238 / 190 / 190 / 285 / 38.1 |

## Blessings, at rank IV

What each one adds to the damage was not measured for ranged weapons.

- **Blaze Away**. The game: “+8% Strength for every 10% of magazine spent during continuous fire. Stacks 5 times.” When: One stack for every 10% of the magazine already fired in the salvo, rounded down to whole shots. The first shots have less. The stacks are gone when the salvo ends, and while you reload.
- **Everlasting Flame**. The game: “Critical Hits spend Ammo from your Reserve instead of your current fuel tank.” When: Make a critical attack. Never more than the tank can hold. The sentence says that the shot spends the reserve and not the tank. The code moves ammunition from the reserve to the tank, always the same amount.
- **Fan the Flames**. The game: “Primary Attack ignores 70% Stagger Resistance on Burning Enemies, as well as dealing +45% Impact.” When: Hit an enemy with the primary attack. The stagger reduction counts on a burning enemy only. More stagger. The “Stagger Resistance” of the sentence is the stagger reduction in the code.
- **Inspiring Barrage**. The game: “+4% Toughness for every 10% of magazine spent during continuous fire. Stacks 5 times.” When: Each time the salvo has fired 10% more of the magazine, rounded down to whole shots. It gives one step the first time, two the second time, and five from the fifth time on.
- **Overpressure**. The game: “Up to +5% Strength, scaling with remaining Ammunition. Stacks 5 times.” When: One stack for each 18% of the tank that is spent. Full when a tenth of the tank is left. A full tank has nothing. The sentence says that the bonus grows with the ammunition left. In the code it grows as the tank empties.
- **Penetrating Flame**. The game: “Direct hits apply 4 Stacks of 1% Brittleness for 5s. Stacks 20 times” When: Hit an enemy with the flame of the weapon. The stacks are on the enemy: every player gains, and other sources fill the same stacks.
- **Quickflame**. The game: “+36% Reload Speed if empty.” When: Reload an empty magazine.
- **Showstopper**. The game: “20% chance Elite and Special enemies Explode on kill.” When: Kill a burning Elite or Specialist with the weapon, or with the fire that it left. The explosion does its own damage.

## Its bugs, on the Bugs page

- **Purgation Flamer and Hand Flamer: Everlasting Flame** (not tested in game). The code: A critical shot spends the tank like any other shot. Then up to 5 rounds go from the reserve to the tank at rank IV, never more than the tank can hold. So the tank goes up on a critical shot. The reserve pays more than the shot: 5 rounds, not 1. https://cogmaxxing.github.io/bugs.html#purgation-flamer-and-hand-flamer-everlasting-flame
- **Purgation Flamer and Hand Flamer: Overpressure** (not tested in game). The code: The bonus goes up as the tank empties. A full tank gives nothing. At rank IV it gives +5% Strength for each 18% of the tank that is spent, and +25% from a tenth of the tank left. https://cogmaxxing.github.io/bugs.html#purgation-flamer-and-hand-flamer-overpressure

## What 1.14 changed

The 1.14 page has no line on this family alone. https://cogmaxxing.github.io/1.14.html

More: https://cogmaxxing.github.io/llms.txt (the index), https://cogmaxxing.github.io/weapons.md (every weapon). This site is not made or approved by Fatshark.
