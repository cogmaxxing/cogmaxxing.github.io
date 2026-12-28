# Bone Saw: one mark (Darktide 1.14.3)

| Mark | Full name | Classes | Its page |
|---|---|---|---|
| Mk IV | Chirurgeon's Mk IV Bone Saw | Hive Scum | https://cogmaxxing.github.io/weapons.html#w=chirurgeon-s-mk-iv-bone-saw |

What the numbers count: every bar of the weapon at 80%, no talent, no blessing, no perk. Read in the code of the game, not tested in game. Damage per second (/s), to the whole group: the combo repeated without end, each step at the first moment when the game accepts it, every hit on the body, the enemies all the same, alive and within reach, with their hit mass at Auric. Weakspots, critical hits, explosions, electric arcs, effects over time and the shield of a Bulwark are not in it; heat and Peril never stop the combo. A swing stops on the first Crusher or Scab Rager: the enemies behind take nothing. The best combo: of all those of 5 steps at most that repeat without end; one whose pushes cost more stamina than comes back is left out. “Stagger/s”: the staggers given each second; an enemy staggered twice counts twice. “The same”: less than 1% apart.

A combo is its steps: L1 = Light 1 (tap the attack button), H1 = Heavy 1 (hold it, then release), P = push (tap it while you block), PF = push follow-up (keep it held after the push), B = a short block, On = the special button, that turns the Weapon Special on; the other steps are in the table of the attacks. They repeat in order; those in parentheses are played once, before, and not counted. To open one: https://cogmaxxing.github.io/combos.html#w=chirurgeon-s-mk-iv-bone-saw&e=crusher&n=5&c=H1.H2 (the mark as at the end of the link of its page, the enemy’s name in small letters with “-”, how many, the steps).

Special button, Switch Mode: strengthens every swing until you turn it off.

Each hit of a swing puts 1 stack of Chem Toxin on the enemy (1 more on a critical hit). One stack alone does 233 damage to an Unarmoured enemy, 140 to a Flak one, 84 to a Carapace one; an enemy that you keep hitting takes far more, up to 30 stacks that do 875 every 0.35 s, 315 to Carapace. With the special on, a hit puts 7.5% Brittleness instead, for 5 s, up to 37.5%: the next hits, yours and those of allies, do more damage to its armor. The numbers here do not count the toxin or the Brittleness.

## Its best combos

| Question | Best combo |
|---|---|
| One Crusher (Carapace) | 266 `(On) H1 L2 P H-over` |
| One Dreg Rager (Maniac) | 424 `H1 L2 P H-over` |
| One Scab Mauler (Flak) | 355 `(On) H1 L2 P H-over` |
| One Plague Ogryn (Unyielding, a boss) | 360 `H1 L2 P H-over` |
| 5 Crushers (Carapace) | 266 `(On) H1 L2 P H-over` |
| 5 Dreg Ragers (Maniac) | 424 `H1 L2 P H-over` |
| 5 Scab Gunners (Flak) | 355 `(On) H1 L2 P H-over` |
| Horde: 5 Poxwalkers (Infested) | 424 `H1 L2 P H-over` |
| Horde: 12 Poxwalkers (Infested) | 424 `H1 L2 P H-over` |
| Horde: 12 Groaners (Unarmoured) | 489 `H1 L2` |
| Stagger, 12 Poxwalkers | 11.1 `L1 H2 P P PF` |
| Stagger, 5 Scab Gunners | 1.2 `H1 L2 L3 P L2` |
| Stagger, 5 Dreg Ragers | 1.7 `L1 L2 L3 H2` |
| Stagger, 5 Crushers | 0 |

## Mobility and stamina

This mark: dodges in a row 4; dodge distance, m 2.58; sprint speed bonus, m/s 0.27; full bar of stamina of the Hive Scum (2 back per second, from 0.5 s after the last cost) 7.5; stamina of a push 2; stamina of a blocked melee attack, from the front 0.75; light attacks per second 1.59; heavy attacks per second 0.88.

A dodge lasts 0.29 s. The 12th in a row still goes 68% as far as the first.

## Defense: what blocks, and what a hit cannot interrupt

From every side. Without stamina, a block stops one hit and breaks. Unblockable attacks go through. “Not interrupted”: a hit that goes through does not stun you out of it, some enemy attacks excepted. A blocked one does not stun you, unless it breaks the block. What is not in the table does neither. Some talents stop them, shots or stuns.

| Action | When | Blocks | Not interrupted |
|---|---|---|---|
| Block | – | melee attacks only | no |
| P, the attack itself | the first 0.50 s, after its windup | melee attacks only | no |

## The attacks

Times in seconds from the start of the windup. “Hits”: its first and last moment. “Next”: when the next attack of the chain can start. “Cleave”: hit mass that the damage goes through. “Then”: what light and heavy give after it. From rest, light gives L1 and heavy H1. “(code)”: the card of the game shows no type for this attack, or another one; this one is read in the name of its damage profile.

| Step | Attack | Type, direction | Hits | Next | Cleave | Then light / heavy |
|---|---|---|---|---|---|---|
| L1 | Light 1 | Vanguard, Diagonal | 0.38–0.46 | 0.62 | 3.00 | L2 / H2 |
| L2 | Light 2 | Strikedown, Overhead | 0.33–0.42 | 0.62 | 1.50 | L3 / H1 |
| L3 | Light 3 | Strikedown, Overhead | 0.42–0.54 | 0.62 | 1.65 | L4 / H2 |
| L4 | Light 4 | Vanguard, Diagonal | 0.48–0.58 | 0.67 | 3.30 | L1 / H-diag |
| H1 | Heavy 1 | Strikedown, Overhead | 0.81–0.94 | 1.12 | 0.00 | L2 / H2 |
| H2 | Heavy 2 | Vanguard, Diagonal | 0.73–0.85 | 1.10 | 4.50 | L1 / H1 |
| P | Push | – | – | 0.31 | – | L2 / H-over |
| PF | Push follow-up | Vanguard (code), Diagonal | 0.21–0.33 | 0.56 | 3.21 | L1 / H-diag |
| H-diag | Heavy diagonal | Vanguard (code), Diagonal | 0.79–0.94 | 1.13 | 4.50 | L2 / H2 |
| H-over | Heavy overhead | no type given, Overhead | 0.83–0.96 | 1.12 | 0.00 | L3 / H1 |

### Damage of one hit: body/weakspot/critical

Some enemies take another share of every melee hit, not counted here: ×3 Pox Hound, Poxburster, Poxwalker Spewer; ×2.5 Mutant; ×2 Admonition Champion, Dreg Tox Flamer, Dreg Tox Bomber, Scab Captain, Scab Flamer, Scab Bomber, Rodin Karnak, Rinda Karnak; ×1.5 Armoured Pox Hound; ×0.85 Plague Ogryn, Chaos Spawn; ×0.7 Daemonhost. The numbers per second count it.

Weakspots with an armor type of their own: Unarmoured: Armoured Groaner, Dreg Gunner, Dreg Shotgunner, Scab Bomber, Scab Bruiser, Scab Radio Operator; Infested: Armoured Pox Hound; Flak: Dreg Bruiser, Dreg Vanguard, Scab Rager; Unyielding: Reaper; Carapace: Pack Master, Rinda Karnak, Rodin Karnak, Scab Mauler, Scab Plasma Gunner.
There, read the column of that armor type, second number: for the head of a Scab Mauler, Carapace.

The first enemy of the swing. “Next enemies”: the second, the third and so on, body, Unarmoured; the last is for all after.

| Hit | Unarmoured | Infested | Flak | Maniac | Unyielding | Carapace | Next enemies |
|---|---|---|---|---|---|---|---|
| L1 | 103/172/195 | 95/157/181 | 28/47/71 | 95/157/181 | 76/126/149 | 7.1/20/39 | 68, 49, 25 |
| L1: special active | 96/159/185 | 96/159/185 | 80/132/159 | 74/124/150 | 74/124/150 | 37/62/72 | 62, 40, 21 |
| L2 | 207/343/390 | 190/315/362 | 114/189/236 | 190/315/362 | 190/315/362 | 48/79/97 | 72, 18 |
| L2: special active | 179/298/347 | 179/298/347 | 159/265/313 | 149/248/297 | 159/265/313 | 120/198/217 | 67, 15 |
| L3 | 228/378/429 | 209/346/398 | 125/208/259 | 209/346/398 | 209/346/398 | 52/87/106 | 79, 20 |
| L3: special active | 197/327/381 | 197/327/381 | 175/291/345 | 164/273/327 | 175/291/345 | 132/218/239 | 74, 16 |
| L4 | 114/189/214 | 104/173/199 | 31/52/78 | 104/173/199 | 83/139/164 | 7.8/22/43 | 75, 53, 28 |
| L4: special active | 105/175/204 | 105/175/204 | 88/146/174 | 82/136/165 | 82/136/165 | 41/68/79 | 69, 44, 23 |
| H1, H-over | 341/669/760 | 313/614/704 | 188/368/459 | 313/614/704 | 313/614/704 | 78/154/189 | 108, 54, 36 |
| H1, H-over: special active | 290/569/662 | 290/569/662 | 258/506/599 | 242/474/568 | 258/506/599 | 194/379/415 | 97, 45, 30 |
| H1, H-over: stuck in the enemy, last | 310/608/691 | 285/558/640 | 171/335/417 | 285/558/640 | 285/558/640 | 71/140/171 | – |
| H1, H-over: stuck in the enemy, last, special active | 273/536/624 | 273/536/624 | 243/476/564 | 228/446/534 | 243/476/564 | 182/357/391 | – |
| H2, H-diag | 186/365/414 | 171/335/384 | 51/100/150 | 171/335/384 | 137/268/317 | 13/46/84 | 126, 90, 66, 45, 29 |
| H2, H-diag: special active | 171/335/390 | 171/335/390 | 142/279/334 | 133/260/315 | 133/260/315 | 67/130/151 | 104, 74, 55, 37, 24 |
| PF | 111/184/209 | 102/169/193 | 30/51/75 | 102/169/193 | 81/135/160 | 7.6/21/42 | 73, 52, 27 |
| PF: special active | 102/170/198 | 102/170/198 | 85/142/170 | 80/132/160 | 80/132/160 | 40/66/77 | 67, 43, 22 |

The critical number counts that a critical hit first raises what the armor lets through, to 25% at least. Points that the attacks add themselves (“crit mod”): Unarmoured +15, Infested +15, Flak +15, Maniac +15, Unyielding +15, Carapace +6.

### Which enemies each hit staggers

The game’s own function, one hit in the body of an enemy at rest, on the first enemy of the swing (the next ones get less). A name without a mark: the same on every mark that has it: – none, L light, M medium, H heavy.

| Enemies | L1, PF; L1, PF: special active | L2, H2, H-diag; L2, H2, H-diag: special active | L3; L3: special active | L4; L4: special active | H1, H-over; H1, H-over: special active | H1, H-over: stuck in the enemy, last; H1, H-over: stuck in the enemy, last, special active | P: push, center | P: push, sides |
|---|---|---|---|---|---|---|---|---|
| Mutated Poxwalker, Tentacled Poxwalker, Poxwalker | L | M | M | M | H | M | M | L |
| Scab Shooter | L | M | M | L | H | M | M | L |
| Groaner, Dreg Tox Flamer, Dreg Bruiser, Scab Flamer, Scab Trapper, Scab Sniper | L | M | M | L | H | M | L | L |
| Scab Rager | L | L | M | L | H | M | L | L |
| Dreg Vanguard, Scab Stalker, Scab Bruiser, Scab Vanguard | L | L | L | L | H | M | L | L |
| Armoured Pox Hound, Armoured Groaner, Pox Hound, Dreg Stalker, Dreg Tox Bomber, Dreg Gunner, Dreg Ritualist, Scab Bomber | L | L | L | L | H | L | L | L |
| Dreg Rager | L | L | M | L | H | M | – | – |
| Poxburster, Poxwalker Spewer | L | L | M | L | – | M | L | L |
| Dreg Shotgunner, Scab Shotgunner | – | L | L | L | H | L | L | – |
| Scab Mauler | – | L | L | – | H | L | L | – |
| Scab Gunner, Scab Radio Operator | – | L | L | – | H | L | – | – |
| Bulwark, Reaper | – | – | – | – | H | – | – | – |
| Rodin Karnak: shield down | – | – | – | – | – | M | – | – |
| Scab Plasma Gunner | – | – | – | – | – | L | – | – |
| Beast of Nurgle, Daemonhost, Crusher, Pack Master, Plague Ogryn, Chaos Spawn, Mutant | – | – | – | – | – | – | – | – |
| Admonition Champion, Scab Captain, Rinda Karnak: shield down | – | – | – | – | – | – | – | – |

While the void shield of a Captain, Champion or Karnak is up, nothing staggers them. When it breaks, they stagger, for 4 to 7 s. Until it comes back, each hit has 11 times its strength against them: “shield down”. The two Karnaks start without it. Their stagger/s count neither.

## The best combo against every enemy

Damage/s, then stagger/s on 12. “As 5”: the same as on 5.

| Enemy | Armor type | 1 enemy | 5 | 12 | Stagger/s, 12 |
|---|---|---|---|---|---|
| Groaner | Unarmoured | 462 `H1 L2 P H-over` | 489 `H1 L2` | as 5 | 11.8 `L1 H2 P P PF` |
| Dreg Stalker, Scab Sniper | Unarmoured | 462 `H1 L2 P H-over` | 462 `H1 L2 P H-over` | as 5 | 10.7 `L1 H2 P P PF` |
| Dreg Tox Bomber | Unarmoured | 924 `H1 L2 P H-over` | 924 `H1 L2 P H-over` | as 5 | 10.3 `P L2 L3 H2 P` |
| Dreg Bruiser | Unarmoured | 462 `H1 L2 P H-over` | 462 `H1 L2 P H-over` | as 5 | 10.4 `L1 H2 P P PF` |
| Dreg Ritualist | Unarmoured | 462 `H1 L2 P H-over` | 462 `H1 L2 P H-over` | as 5 | 9.9 `P L2 L3 H2 P` |
| Dreg Vanguard | Unarmoured | 462 `H1 L2 P H-over` | 462 `H1 L2 P H-over` | as 5 | 9.6 `P L2 L3 H2 P` |
| Mutated Poxwalker, Poxwalker, Tentacled Poxwalker | Infested | 424 `H1 L2 P H-over` | 424 `H1 L2 P H-over` | as 5 | 11.1 `L1 H2 P P PF` |
| Poxwalker Spewer | Infested | 1271 `H1 L2 P H-over` | 1271 `H1 L2 P H-over` | as 5 | 10.4 `L1 H2 P P PF` |
| Pox Hound | Infested | 1271 `H1 L2 P H-over` | 1271 `H1 L2 P H-over` | as 5 | 9.9 `P L2 L3 H2 P` |
| Poxburster | Infested | 1271 `H1 L2 P H-over` | 1271 `H1 L2 P H-over` | as 5 | 9.6 `P L2 L3 H2 P` |
| Armoured Groaner, Scab Stalker | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 11.1 `L1 H2 P P PF` |
| Scab Shooter | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 10.7 `L1 H2 P P PF` |
| Scab Bomber | Flak | 710 `(On) H1 L2 P H-over` | 710 `(On) H1 L2 P H-over` | as 5 | 10.3 `P L2 L3 H2 P` |
| Scab Bruiser, Dreg Gunner | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 9.9 `P L2 L3 H2 P` |
| Dreg Shotgunner, Scab Shotgunner | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 1.9 `P L2 L3 L4` |
| Rinda Karnak, Rodin Karnak, Admonition Champion, Scab Captain | Flak | 710 `(On) H1 L2 P H-over` | 710 `(On) H1 L2 P H-over` | as 5 | 0 |
| Scab Plasma Gunner | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 0 |
| Scab Gunner, Scab Radio Operator | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 1.2 `H1 L2 L3 P L2` |
| Armoured Pox Hound | Flak | 533 `(On) H1 L2 P H-over` | 533 `(On) H1 L2 P H-over` | as 5 | 9.6 `P L2 L3 H2 P` |
| Scab Mauler | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 1.8 `P L2 L3 H2 P` |
| Scab Vanguard | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 9.6 `P L2 L3 H2 P` |
| Reaper | Flak | 355 `(On) H1 L2 P H-over` | 355 `(On) H1 L2 P H-over` | as 5 | 0.7 `(On) H1 P H-over` |
| Dreg Tox Flamer, Scab Flamer | Maniac | 847 `H1 L2 P H-over` | 847 `H1 L2 P H-over` | as 5 | 10.7 `L1 H2 P P PF` |
| Scab Trapper | Maniac | 424 `H1 L2 P H-over` | 424 `H1 L2 P H-over` | as 5 | 10.1 `L1 H2 P P PF` |
| Dreg Rager | Maniac | 424 `H1 L2 P H-over` | 424 `H1 L2 P H-over` | as 5 | 1.7 `L1 L2 L3 H2` |
| Mutant | Maniac | 1059 `H1 L2 P H-over` | 1059 `H1 L2 P H-over` | as 5 | 0 |
| Bulwark | Unyielding | 424 `H1 L2 P H-over` | 424 `H1 L2 P H-over` | as 5 | 0.7 `(On) H1 P H-over` |
| Beast of Nurgle, Pack Master | Unyielding | 424 `H1 L2 P H-over` | 424 `H1 L2 P H-over` | as 5 | 0 |
| Chaos Spawn, Plague Ogryn | Unyielding | 360 `H1 L2 P H-over` | 360 `H1 L2 P H-over` | as 5 | 0 |
| Daemonhost | Unyielding | 297 `H1 L2 P H-over` | 297 `H1 L2 P H-over` | as 5 | 0 |
| Scab Rager | Carapace | 266 `(On) H1 L2 P H-over` | 266 `(On) H1 L2 P H-over` | as 5 | 9.6 `P L2 L3 H2 P` |
| Crusher | Carapace | 266 `(On) H1 L2 P H-over` | 266 `(On) H1 L2 P H-over` | as 5 | 0 |

## Blessings, at rank IV

“Damage at full”: what every stack adds to one turn of the light and of the heavy chain, over the armor types, body and weakspot. A blessing without it changes no damage of a hit, or only against some enemies.

- **Decapitator**. The game: “+20% Finesse for 5s on Enemy One-Shot. Stacks 5 times.” When: One stack for each enemy killed by a hit that deals at least its whole maximum health. It can already have lost up to 20%. The stacks fall one at a time. Damage at full: light chain +10 to +46%, heavy chain +14 to +54%.
- **Decimator**. The game: “Continuously chaining more than 2 attacks gives +5% Power. Stacks 10 times.” When: One stack at the end of each attack that hits. An attack that hits nobody, or the end of the time, removes them all. The first attacks have less: ten attacks that hit in a row come before the full bonus. The sentence says “Power” and “more than 2 attacks”. The code gives Strength, from the first attack that hits. Damage at full: light and heavy chain +50%.
- **Limbsplitter**. The game: “+60% Strength on your First Attack every 3.5 seconds.” When: The first melee hit after 3.5 s without any. One hit, not the whole loop: every melee hit starts the wait again, so a player who keeps attacking never has it again. The sentence reads as a bonus that comes back while you fight. In the code every melee hit starts the wait again. Damage at full: light and heavy chain +60%.
- **Refined Lethality**. The game: “Increased weakspot damage by +60% against enemies afflicted with Chem Toxin.” When: The enemy has Chem Toxin, and you hit its weakspot.
- **Relentless Strikes**. The game: “+10% Strength for 2s on Hit (Same Enemy). Stacks 5 times.” When: One stack for each hit on the same enemy, from the second one. Hitting another enemy starts again from zero. Damage at full: light and heavy chain +50%.
- **Shock & Awe**. The game: “-60% Enemy Hit Mass for 3s on Kill.” When: Kill an enemy. The attack goes through more enemies.
- **Shred**. The game: “+4% Bonus Critical Chance on Chained Hit. Stacks 5 times.” When: One stack at the end of each attack that hits. An attack that hits nobody, or the end of the time, removes them all. The first attacks have less: five attacks that hit in a row come before the full bonus. Damage at full: light chain +8 to +24%, heavy chain +9 to +27%.
- **Wrath**. The game: “+25% Cleave on Hit. Stacks 5 times.” When: One stack at the end of each attack that hits. An attack that hits nobody, or the end of the time, removes them all. The attack goes through more enemies.

## Its bugs, on the Bugs page

- **Decimator, on every weapon that has it** (not tested in game). The code: The bonus does not wait for more than two attacks. Each attack that hits gives a stack when it ends, from the first one. At rank IV, the second attack of a chain already has +5% Strength, the third one +10%, and the eleventh one the full +50%. https://cogmaxxing.github.io/bugs.html#decimator-on-every-weapon-that-has-it
- **Limbsplitter, on every weapon that has it** (not tested in game). The code: The bonus comes back only after 3.5 s without any melee hit: each hit starts the wait again. A player who keeps hitting gets it once, on the first attack. On the Cruncher the same rule applies, with +25% Strength and 2 s. https://cogmaxxing.github.io/bugs.html#limbsplitter-on-every-weapon-that-has-it
- **Relentless Strikes, on every weapon that has it** (not tested in game). The code: A hit on another enemy takes all the stacks away at once, even in the same swing. If each of your swings goes through the same two enemies, you hit the same enemy every time and the stacks never build up. A push that touches two enemies does the same. On one enemy alone, the first hit gives no stack and the sixth one brings the fifth. https://cogmaxxing.github.io/bugs.html#relentless-strikes-on-every-weapon-that-has-it

## What 1.14 changed

- **Blessing Shock & Awe** (1.14.0). Shock & Awe makes your hits use up 30% to 60% less cleave for 3 s after a kill, depending on the rank. On the Bone Saw, the last cut of the two Heavy attacks that stay stuck in the enemy was not reported as a hit, so its kill did not count. The Blessing now reacts to the kill itself, so every kill made with the saw counts.

https://cogmaxxing.github.io/1.14.html#v1.14.0-shock-awe For all the melee weapons: https://cogmaxxing.github.io/1.14.html#v1.14.0-all-melee-weapons

More: https://cogmaxxing.github.io/llms.txt (the index), https://cogmaxxing.github.io/weapons.md (every weapon). This site is not made or approved by Fatshark.
