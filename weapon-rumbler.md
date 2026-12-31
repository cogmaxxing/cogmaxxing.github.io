# Rumbler: one mark (Darktide 1.14.3)

| Mark | Full name | Classes | Its page |
|---|---|---|---|
| Mk VI | Lorenz Mk VI Rumbler | Ogryn | https://cogmaxxing.github.io/weapons.html#w=lorenz-mk-vi-rumbler |

What the numbers count: every bar of the weapon at 80%, no talent, no blessing, no perk. Read in the code of the game, not tested in game. “The same”: less than 1% apart.

Special button, Bash: a melee hit, and another one if you press again.

Opens a Bulwark’s shield in one hit: shots from the hip and braced shots.

## Its shots

At short distance, on one enemy, every shot landing, the trigger held or pressed as fast as the weapon allows. Hip fire: the fire button alone. Braced or aimed shot: the fire button while you hold the aim button; the game has one or the other, by weapon. A shot that charges is at full charge. Recoil, spread and critical hits are not counted. A damage/s is the damage of a shot × the shots per second; a magazine, that damage × its shots. What a shot does beside its own hit, an explosion, an arc or an effect over time, is never in its damage/s: the row then says “without”, and that damage has its own rows.

### Hip fire

| Question | Mk VI |
|---|---|
| Shots per second, with the reloads | 0.444 |
| One explosion, in its center, Unarmoured, Maniac | 900 |
| One explosion, in its center, Infested | 675 |
| One explosion, in its center, Flak | 585 |
| One explosion, in its center, Unyielding | 1125 |
| One explosion, in its center, Carapace | 144 |
| Shots in a magazine | 1 |
| Damage/s without its explosion, with the reloads, Unarmoured, Infested, Unyielding, body | 176 |
| Damage/s without its explosion, with the reloads, Unarmoured, weakspot | 246 |
| Damage/s without its explosion, with the reloads, Infested, Unyielding, weakspot | 229 |
| Damage/s without its explosion, with the reloads, Flak, body | 146 |
| Damage/s without its explosion, with the reloads, Flak, weakspot | 190 |
| Damage/s without its explosion, with the reloads, Maniac, body | 160 |
| Damage/s without its explosion, with the reloads, Maniac, weakspot | 208 |
| Damage/s without its explosion, with the reloads, Carapace, body | 192 |
| Damage/s without its explosion, with the reloads, Carapace, weakspot | 249 |
| Critical chance added to that of the class, % | 5 |

Its explosion, for each shot. An enemy that the shot has hit is not spared: within the radius, it takes the explosion too.

- It explodes when it touches something again, 0.5 s or more after a first contact, or has flown for 1.5 s, or 1.5 s after its last contact: center 2.8 m, edge 9 m.

### Braced shot

The same numbers as Hip fire.

### Ammunition

|  | Mk VI |
|---|---|
| Magazine | 1 |
| Reserve | 27 |
| Ammunition of one shot from the hip | 1 |
| Reload from empty: magazine full, s | 1.46 |
| Reload from empty: next shot, s | 2.25 |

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

### Damage of one hit, up to 10 m: body/weakspot/critical

Some enemies take another share of every ranged hit in the body, not of an explosion, not counted here: ×0.75 Plague Ogryn, Chaos Spawn; ×0.6 Daemonhost. The numbers per second do not count it.

| Hit | Unarmoured | Infested | Flak | Maniac | Unyielding | Carapace |
|---|---|---|---|---|---|---|
| Hip fire, Braced shot | 396/554/514 | 396/514/514 | 328/427/427 | 360/468/468 | 396/514/514 | 431/561/561 |
| Hip fire, Braced shot: explosion, center (within 2.8 m) | 900/900/1170 | 675/675/878 | 585/585/760 | 900/900/1170 | 1125/1125/1462 | 144/144/292 |
| Hip fire, Braced shot: explosion, edge (just past 2.8 m) | 198/198/257 | 198/198/257 | 74/74/97 | 90/90/117 | 150/150/194 | 23/23/58 |
| Hip fire, Braced shot: explosion, edge (at 9 m) | 2.0/2.0/5.8 | 2.0/2.0/5.8 | 1.2/1.2/5.8 | 1.8/1.8/5.8 | 2.0/2.0/5.8 | 1.2/1.2/5.8 |
| Special, Special 2 | 60/69/69 | 60/69/69 | 45/52/52 | 30/34/34 | 60/69/69 | 0/0.9/17 |

The critical number counts that a critical hit first raises what the armor lets through, to 25% at least. Points that the attacks add themselves (“crit mod”): nothing.

### The same from 20 m

Between the two distances, the damage is in between.

| Hit | Unarmoured | Infested | Flak | Maniac | Unyielding | Carapace |
|---|---|---|---|---|---|---|
| Hip fire, Braced shot | 396/554/514 | 396/514/514 | 328/427/427 | 360/468/468 | 396/514/514 | 431/561/561 |

### Which enemies each hit staggers

The game’s own function, one hit in the body of an enemy at rest: – none, L light, M medium, H heavy, X the stagger of an explosion.

| Enemies | Hip fire, Braced shot | Hip fire, Braced shot: explosion, center (within 2.8 m) | Hip fire, Braced shot: explosion, edge (just past 2.8 m) | Special, Special 2 |
|---|---|---|---|---|
| Mutated Poxwalker, Tentacled Poxwalker, Groaner, Poxwalker, Dreg Bruiser, Scab Shooter, Scab Sniper | M | X | L | H |
| Dreg Tox Flamer, Dreg Vanguard, Scab Stalker, Scab Flamer, Scab Bruiser, Scab Trapper, Scab Vanguard | M | X | L | M |
| Armoured Groaner | L | X | L | M |
| Dreg Rager, Scab Rager | M | X | – | M |
| Armoured Pox Hound, Pox Hound, Dreg Stalker, Dreg Gunner | L | H | L | M |
| Poxburster, Poxwalker Spewer | M | M | L | M |
| Dreg Tox Bomber, Scab Bomber | L | X | – | M |
| Rodin Karnak: shield down | M | H | M | – |
| Dreg Shotgunner | L | X | – | L |
| Scab Gunner, Scab Radio Operator, Scab Shotgunner | L | H | – | L |
| Scab Mauler, Scab Plasma Gunner | L | M | – | L |
| Reaper | – | M | – | L |
| Dreg Ritualist | L | L | – | L |
| Admonition Champion, Scab Captain, Rinda Karnak: shield down | – | M | – | – |
| Bulwark, Crusher | – | L | – | – |
| Beast of Nurgle, Daemonhost, Pack Master, Plague Ogryn, Chaos Spawn, Mutant | – | – | – | – |

While the void shield of a Captain, Champion or Karnak is up, nothing staggers them. When it breaks, they stagger for 4 s at Auric. Until it comes back, each hit has 11 times its strength against them: “shield down”. The two Karnaks start without it. Their stagger/s count neither.

## Mobility and stamina

This mark: dodges in a row 4; dodge distance, m 3.09; sprint speed bonus, m/s 0.27; full bar of stamina of the Ogryn (1.5 back per second, from 1 s after the last cost) 8; walking speed while aiming, % of the normal speed 75.

A dodge lasts 0.46 s. The 12th in a row still goes 68% as far as the first.

## Defense

It does not block. A hit does not stun you out of these, some attacks of the enemies excepted: Hip fire; Braced shot; Special; Special 2.

## Blessings, at rank IV

What each one adds to the damage was not measured for ranged weapons.

When the stacks go: Bleed (16 at most, whatever gives them) 1.5 s after the last hit that gives some, then one each 0.5 s.

- **Adhesive Charge**. The game: “Your Grenades stick to Ogryns and Monstrosities. +15% Damage vs Ogryns and Monstrosities” When: The enemy is an Ogryn or a Monstrosity. The other half is not a number: the grenades stick to it.
- **Blast Zone**. The game: “+6% Explosion Radius for every shot fired during continuous fire. Stacks 5 times.” When: One stack for each shot of the chain. A braced shot counts itself, since its grenade lands after it is counted. The first shots have less. The stacks are gone when the chain ends. A reload does not end it if you fire again at once.
- **Blaze Away**. The game: “+9% Strength for every shot fired during continuous fire. Stacks 5 times.” When: One stack for each shot of the chain. A braced shot counts itself, since its grenade lands after it is counted. The first shots have less. The stacks are gone when the chain ends. A reload does not end it if you fire again at once.
- **Gloryhunter**. The game: “+35% Toughness on Elite Kill.” When: Kill an Elite with the weapon. A Specialist that is not an Elite gives nothing.
- **Marksman's Reflex**. The game: “+30% Reload Speed for 3 on Projectile Weakspot Hit.” When: Hit an enemy in the weakspot. Each hit renews the time. The sentence says “Projectile”. In the code any weakspot hit counts, with any weapon.
- **Pierce**. The game: “Special Attacks gain +25% Stagger and ignore Hit Mass Bonus from Armour.” When: Hit an enemy with the special attack. The attack goes through more enemies. The sentence speaks of the special attack only. In the code the shots go through more enemies too, with or without armor.
- **Shattering Impact**. The game: “Target receives 4 Stacks of 2.5% Brittleness on direct projectile hit. Debuff lasts for 5 seconds and can have a maximum of 16 stacks.” When: Hit an enemy with a grenade or with its explosion: 8 stacks when both hit it. The stacks are on the enemy: every player gains, and other sources fill the same stacks. The sentence says a direct hit. In the code the explosion counts too.
- **Shrapnel**. The game: “4 Bleed Stacks from close range explosions.” When: An enemy is close to the center of the explosion of a grenade. The bleed does its own damage over time.

## Its bugs, on the Bugs page

- **Kickback, Rumbler and Thugshot: Pierce** (not tested in game). The code: It is not only for the special attack: the shots of the Kickback and of the Thugshot go through more enemies too. It is not only for armor: every enemy counts for a quarter of its hit mass, with or without armor. https://cogmaxxing.github.io/bugs.html#kickback-rumbler-and-thugshot-pierce
- **Rumbler and Grenadier Gauntlet: Shattering Impact** (not tested in game). The code: The explosion gives the 4 stacks too, to every enemy that it hits. An enemy hit by the grenade and by its explosion has 8. https://cogmaxxing.github.io/bugs.html#rumbler-and-grenadier-gauntlet-shattering-impact
- **Rumbler, shots from the hip: Blaze Away and Blast Zone** (not tested in game). On the Lorenz Mk VI Rumbler, a shot from the hip counts for Blaze Away and Blast Zone only when you press the button before the reload has ended. The first shot never counts, so a series from the hip is always one stack late. A shot pressed just after the reload loses every stack: at rank IV, up to 45% Strength or 30% Explosion Radius. Braced shots all count, and so do the shots of the Kickback. This was replayed outside the game, with the game’s own code. https://cogmaxxing.github.io/bugs.html#rumbler-shots-from-the-hip-blaze-away-and-blast-zone
- **Rumbler: Marksman’s Reflex** (not tested in game). The code: Any weakspot hit gives the +30% Reload Speed, a melee hit too, and with any weapon. Each new one starts the 3 s again. https://cogmaxxing.github.io/bugs.html#rumbler-marksman-s-reflex

## What 1.14 changed

The 1.14 page has no line on this family alone. https://cogmaxxing.github.io/1.14.html

More: https://cogmaxxing.github.io/llms.txt (the index), https://cogmaxxing.github.io/weapons.md (every weapon). This site is not made or approved by Fatshark.
