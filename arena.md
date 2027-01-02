# Cogmaxxing: Darktide Arena, in text

The index of the site: https://cogmaxxing.github.io/llms.txt

Game version 1.14.3. Read in the code, not tested in game, except: who is hit, measured in game with two weapons; with one of them, the blade, the bodies and the places.

The page https://cogmaxxing.github.io/arena.html is a board seen from above. The player stands in the middle. You put enemies on the places that the game gives them around a player, choose one of 74 melee weapons and build a combo. The page shows, step by step, whom each swing hits, for how much, who dies, and who comes in. It computes in the browser, with JavaScript.

## What it answers, and what it does not

It answers: with this weapon, this combo and these enemies around me, whom do I hit, in which order, for how much, and who dies first? Is the head or the torso the better place for each attack? What changes when I turn?

Two weapons side by side: “Compare another weapon” keeps the one in hand with its combo, perks, blessings and talents, and puts another one beside it. For each of the two: when the enemy with the most health dies (the first one of its kind), how many are dead in 5 s, the damage in 5 s. An estimate: each combo again and again, on 24 boards where everyone stands a little elsewhere. The number is the middle one. “Ahead” means on 9 boards of 10.

The panel “Find a combo for this board” goes the other way: it searches a combo for the enemies as they are placed. Three questions: who hits the most enemies in 2 attacks, who kills one kind of enemy first, who has the most dead in 5 seconds. It compares the combos of 1 to 4 attacks of the weapon in hand, or of all the melee weapons of the class, plays the most promising ones, and shows three at most, each with its value and its range. One press puts a combo on the board. The answer is an estimate, without talents. For the weapon in hand it counts the perks and the blessings that the player chose; for all the weapons of a class it counts none. Often there is no clear winner, and the page says so; a combo that is not shown may do as much. It works in the page only: this file has no answer of it.

It does not answer:
- which weapon or combo does the most damage per second. The combo maker does, with every enemy within reach: https://cogmaxxing.github.io/combos.md
- anything with stamina, or with a talent that is not in the list below. None is counted.
- how often an attack is a critical hit. The player marks the critical ones himself; none is without a mark.
- a fight that moves: you do not step, and one enemy at a time strikes, once.
- ranged weapons.

## What the answer is worth

| The answer | How far to trust it |
|---|---|
| Whom one attack hits, and the total of its swing | Close. In the game, 97% of the enemies hit by an Assault Chainaxe were named (330 of 340), 88% with a Thunder Hammer (161 of 183). The hammer also had 22 hits named that the game did not give, of 456 enemies near by. No other weapon was measured |
| The order inside a swing, and the damage of each enemy | Likely: the rank is right for 2 hits of 3 |
| Head or body | Likely: right for 78 of 100. The page always gives both numbers |
| The second attack and all after it | An estimate, with the sign ≈: the first hit has thrown enemies aside, and others step in |

## What it assumes

- Measured in the game (December 27 and 28, 2026) with an Assault Chainaxe: the way of the blade, who is hit, the size of the bodies, the places around the player. Then who is hit with a Thunder Hammer. The other weapons are read in the same files of the game, and were not measured.
- You look at the head of the enemy in front, or at its torso when its head has more armor. That is an assumption: “Aim” changes it, and the look decides whom the blade passes over.
- Head or body: when a swing meets both at once, the game counts the head. The page names the likely part, right for about 78 of 100 measured hits: so both numbers are always there. An arm or a leg counts as the body.
- The order inside a swing is right for about 2 hits of 3, and it sets the damage of each one. The total of the swing is safer than the damage of one enemy.
- The enemies stand still on their places. In the game they step closer or further to strike. When one dies, the next one comes in at once, at its running speed: its damage is counted apart.
- A medium or a heavy stagger throws an enemy. The side is a rule of the game, one for each attack. The distance was measured on Poxwalkers: 1.6 m after one second for a medium stagger, about 4 m for a heavy one (3 to 5 m). The other kinds go as far here, and that was not measured. A light stagger moves nobody. A blade that stays in an enemy (chain weapons, Bone Saw) holds it in place, then its last blow may throw it.
- An enemy thrown further than 3 m loses its place to the one behind it. It comes back when its stagger ends. A blessing can make a stagger stronger: the enemy then goes out of your reach, and may die later than without it.
- A hit finds an enemy as the hits before left it: still staggered, or closer to the next stagger. The game draws how long a stagger lasts: here, the shortest time.
- One enemy strikes: the one that you choose under “His blow”. He starts at 0 s, he does not step, and a stagger is worked out against the attack that he makes. The other enemies do not strike. A stagger stops his blow up to the moment when it lands. In the game, a push also blocks for a short time: that is not counted.
- You do not step, and turn only between two attacks. Your eye is at the height of your class, for a character of the middle size: 1.65 m (Arbitrator, Hive Scum, Psyker, Sister Novitiate, Veteran, Zealot), 1.96 m (Skitarius), 2.20 m (Ogryn).
- A body is a circle. An enemy that the blade reaches only by an arm or a leg is marked “maybe”: it is not counted. One enemy of each kind was measured; their sizes vary.
- An attack that the page cannot show says so: psychic hits, shouts, blasts and throws, two blades at once, most attacks of the Shivs. Explosions and electric arcs are left out too. Stamina is not shown.
- Talents: those that are always on, or that your attacks start by themselves. Not those of an ability, a block, a dodge, a shot or an ally, nor those that grow with what you hold (Faith, Peril, Martyrdom…): they are not in the list. An aura counts for you, alone or not. Radiance counts the enemies that the combo staggers.
- Perks and blessings: only those that you choose under “Your weapon”, at rank IV. They were read in the code of the game, and few of them were tried in the game. The list says which ones change no hit, and which ones wait for a word from you. No attack is a critical hit until you mark it.
- Bleeding, burning, Soulblaze and Sanctification count, tick by tick, until the last one. An enemy that bleeds carries a drop with his stacks.
- What a weapon does by itself counts: the Chem Toxin and the Brittleness of the Bone Saw, the Brittleness of the special of a Heavy Sword, the damage taken after the special of a Pickaxe, the shock of the Arc Maul. Left out: the Burn of the Mace of the Righteous, the shock of the special of the Arbites Shock Maul, the toxin of a thrown shiv, and the enemy that any shock maul electrocutes when it staggers him.
- Havoc 40 changes the health of the Elites, and the health and the hit mass of the horde. What staggers an enemy stays the same. Read in the files of the game, not tried at rank 40. The two circumstances that each mission draws are not counted.

## The link of a board

`https://cogmaxxing.github.io/arena.html#w=WEAPON&n=PLACES&m=PLACES&l=PLACES&c=STEPS`

- `w`: the address of a weapon, in the table below.
- `c`: the steps, with “.” between them, from the steps of the weapon below. L1 is Light 1, H1 Heavy 1, P the push, PF the push follow-up, S the special attack, B the block, On and Off turn the weapon special on and off. “-on” at the end: the attack with the special active. `t20` turns the player 20° to the right, `t-20` to the left. A step that cannot follow the one before ends the combo there, and the page says so.
- `n`, `m`, `l`: who stands around the player, one letter for each place, “.” for an empty one. The first place is in front, the next ones go around to the right. Each kind of enemy has its own ring of places:

| Ring | Places | Between two | From the player | Who waits behind |
|---|---|---|---|---|
| `n` | 9 | 40° | 1.85 m | `nw` |
| `m` | 8 | 45° | 2.20 m | `mw` |
| `l` | 5 | 72° | 2.25 m | `lw` |

| Letter | Enemy | Health, Auric | Health, Havoc 40 | Ring |
|---|---|---|---|---|
| p | Poxwalker | 375 | 487.5 | `n` |
| g | Groaner | 300 | 390 | `n` |
| r | Dreg Rager | 2,000 | 3,000 | `m` |
| m | Scab Mauler | 3,700 | 5,550 | `m` |
| c | Crusher | 6,500 | 9,750 | `l` |

- `nw`, `mw`, `lw`, optional: who waits behind each place, written the same way.
- `pk`, optional: the points of “Packed horde”, one letter for each, the nearest first, “.” for an empty one. Only the kinds that stand on the places of `n`.
- `s`, optional: the blow of “His blow” that is played, `ENEMY.ATTACK`. Without it: one that cannot be blocked, or the slowest.
- `a`, optional: `head` or `torso`, where the player aims. Without it: the head, or the torso when the head has more armor.
- `p`, optional: the class, one of `veteran`, `zealot`, `psyker`, `ogryn`, `arbitrator`, `hive-scum`, `skitarius`, `sister-novitiate`. Without it, the first class that has the weapon. It changes the height of the eye, for the Ogryn and the Skitarius.
- `r=1`, optional: the combo again and again.
- `k`, optional: two perks at most, with “.” between them, at rank IV: `critical_strike_chance`, `critical_strike_damage`, `damage_vs_elites`, `damage_vs_horde`, `damage_vs_specials`, `weakspot_damage`, `armored_damage`, `berserker_damage`, `disgustingly_resilient_damage`, `resistant_damage`, `super_armor_damage`, `unarmored_damage`.
- `t`, optional: the talents of the class that count, in lower case, with “-” for each space or sign, and “.” between them: Arbitrator: `breaking-dissent`, `cleave-boost-arbitrator`, `drive-them-back`, `forceful`, `impact-boost-arbitrator`, `justified-measures`, `lone-wolf`, `melee-damage-boost-arbitrator`, `monstrosity-hunter`, `no-escape`, `soulguilt-scan`, `strike-down`, `target-priority`, `target-the-weak`, `the-emperor-s-fist`, `weight-of-the-lex`; Hive Scum: `a-tertium-welcome`, `battering-momentum`, `battering-strikes`, `cheap-shots`, `coated-weaponry`, `melee-damage-boost-hive-scum`, `punching-above-one-s-weight`, `ruffian`, `the-sweet-spot`; Skitarius: `foe-render-creed`, `hydraulic-impact`, `shockline-breach-protocol`, `sureshot-cogitator-sync`, `sustained-assault-doctrine`, `weakness-analysis-doctrine`; Sister Novitiate: `auto-chastise`, `divine-weapon`, `driven-by-faith`, `hammer-blows`, `lethal-proximity`, `might-of-the-ecclesiarchy`, `press-the-advantage`, `punishing-strike`, `purifying-flame`, `righteous-fury`, `sanctified-punishment`, `zealous-focus`; Ogryn: `batter`, `beat-them-back`, `bonebreaker-s-aura`, `brutish-strength`, `dominate`, `furious`, `great-cleaver`, `hard-knocks`, `heavy-hitter`, `heavyweight`, `impactful`, `lucky-streak`, `slam`, `soften-them-up`, `strike-true`; Psyker: `focused-warp`, `kinetic-presence`, `vulnerable-minds`; Veteran: `bring-it-down`, `desperado`, `exploit-weakness`, `fire-team`, `melee-damage-boost-veteran`, `precision-strikes`, `rending-strikes`, `serrated-blade`, `superiority-complex`; Zealot: `abolish-blasphemers`, `disdain`, `holy-tools`, `melee-damage-boost-zealot`, `melee-damage-boost-zealot-2`, `prime-target`, `purge-the-unclean`, `purifying-hatred`, `scourge`, `sustained-assault`. Each one acts from the attacks of the combo alone. Two keystones exclude each other.
- `b`, optional: two blessings at most that this weapon can have, at rank IV: the name in lower case, with “-” for each space or sign, and “.” between the two. A “!” after a name says yes to what the page asks about it, such as “I just dodged an attack” for `precognition!`.
- `x`, optional: the attacks of the combo that are critical hits, by their place: `x=2` is the second step.
- `h=40`, optional: the enemies of Havoc 40. Without it: Auric.
- `w2`, `c2`, `k2`, `b2`, `x2`, `a2`, `p2`, optional: a second weapon, written as the first one. The page shows the two side by side on the same board.
- A big enemy closes the small places beside it. The page moves whoever cannot stand where the link says.

Example, three Scab Maulers in front, Heavy 1 then Heavy 2 of the Orestes Mk IV Assault Chainaxe, at the torso: https://cogmaxxing.github.io/arena.html#w=orestes-mk-iv-assault-chainaxe&m=mm.....m&c=H1.H2&a=torso

The ready groups of the page:
- Horde: 12 Poxwalkers
- Escorted Crusher: 1 Crusher, 8 Poxwalkers
- Rager pack: 5 Dreg Ragers
- Mauler patrol: 3 Scab Maulers, 6 Groaners
- Packed horde: 14 Poxwalkers

“Packed horde” is the fullest moment recorded in the game (Psykhanium, December 28, 2026): 14 Poxwalkers where they stood, 7 of them in front of you within 2.6 m. Nine times out of ten, 3 or fewer were there. Nobody takes the place of a dead one here.

## Each attack on a horde

12 Poxwalkers of the group “Horde”, on their places: 9 around the player, the others behind. Each attack as the first blow, aimed at the head of the one in front. What a weapon leaves on the enemies, such as a toxin, is not in these numbers. “H1 2: 581”: Heavy 1 hits 2 enemies, for 581 damage in total, all on the health of the enemies. Auric. How far to trust it: “Close”, above. A push does no damage: it is not in the table. A weapon that hits few here may reach more in a denser crowd, or with another aim.

A “–” is an attack that the Arena does not show: a blast, not a swing; a psychic hit on one enemy; a throw; the way of its blade is not known well enough; two blades at once.

| Address | Weapon | Each attack: enemies hit, total damage |
|---|---|---|
| `branx-mk-iii-arbites-shock-maul` | Branx Mk III Arbites Shock Maul | L1 1: 375 · H1 1: 375 · S 1: 209 · L2 1: 375 · H2 3: 678 · S2 1: 209 · PF 3: 514 · L3 2: 324 · S3 2: 166 · H-horiz 3: 773 · L4 3: 475 · S4 2: 194 |
| `branx-mk-iii-arc-maul` | Branx Mk III Arc Maul | L1 2: 238 · H1 1: 375 · L2 3: 391 · H4 3: 656 · H2 1: 375 · PF 2: 426 · L3 1: 317 · H3 3: 656 · L4 2: 351 |
| `orestes-mk-iv-assault-chainaxe` | Orestes Mk IV Assault Chainaxe | L1 1: 375 · H1 2: 581 · L2 1: 375 · H2 2: 516 · PF 3: 429 · L3 1: 375 · L4 1: 375 · H-horiz 3: 834 · H-over-on 1: 375 |
| `orestes-mk-xii-assault-chainaxe` | Orestes Mk XII Assault Chainaxe | L1 3: 495 · H1 1: 375 · L2 2: 383 · H2 1: 375 · PF 1: 375 |
| `cadia-mk-iv-assault-chainsword` | Cadia Mk IV Assault Chainsword | L1 1: 375 · H1 2: 540 · L2 2: 466 · H-over 1: 375 · H2 3: 871 · PF 1: 375 · L3 3: 719 · L4 1: 375 · H-diag 2: 540 |
| `cadia-mk-xiiig-assault-chainsword` | Cadia Mk XIIIg Assault Chainsword | L1 1: 375 · H1 1: 375 · L2 1: 375 · H2 1: 375 · PF 2: 511 · L3 2: 466 · H3 2: 540 · L4 2: 511 |
| `gromm-mk-i-mk-v-battle-maul-slab-shield` | Gromm Mk I & Mk V Battle Maul & Slab Shield | L1 3: 298 · H1 3: 872 · L2 1: 319 · H2 7: 528 · PF 1: 319 · L3 1: 319 · L4 3: 483 |
| `orox-mk-ii-mk-iii-battle-maul-slab-shield` | Orox Mk II & Mk III Battle Maul & Slab Shield | L1 3: 298 · H1 3: 872 · L2 3: 281 · H2 7: 528 · L3 4: 367 · PF 1: 319 · L4 3: 341 · L5 4: 404 · L6 3: 376 |
| `covenant-mk-vi-blaze-force-greatsword` | Covenant Mk VI Blaze Force Greatsword | L1 2: 458 · H1 1: 375 · L2 2: 458 · H2 1: 375 · L4 1: 375 · L-horiz 3: 600 · PF-psy – · L3 3: 555 · H-diag 5: 1,077 · L-horiz-on 3: 620 · H-horiz-on 3: 852 |
| `covenant-mk-viii-blaze-force-greatsword` | Covenant Mk VIII Blaze Force Greatsword | L1 3: 600 · H1 3: 830 · L2 3: 430 · H2 1: 375 · PF-psy – · L3 3: 530 · H3 1: 375 · L-stab 1: 375 · H-stab 1: 375 · L4 3: 530 · L-horiz-on 3: 620 · H-horiz-on 3: 852 |
| `deimos-mk-iv-blaze-force-sword` | Deimos Mk IV Blaze Force Sword | L1 1: 375 · H1 2: 474 · L2 2: 362 · H2 1: 375 · L4 1: 280 · PF-psy – · L3 2: 362 |
| `illisi-mk-v-blaze-force-sword` | Illisi Mk V Blaze Force Sword | L1 2: 362 · H1 3: 584 · L2 3: 434 · H2 2: 474 · PF-psy – · L3 2: 225 · L4 2: 225 |
| `obscurus-mk-ii-blaze-force-sword` | Obscurus Mk II Blaze Force Sword | L1 2: 362 · H1 1: 375 · L2 1: 157 · H2 2: 474 · PF-psy – · L3 1: 375 · L-diagup 2: 362 |
| `chirurgeon-s-mk-iv-bone-saw` | Chirurgeon's Mk IV Bone Saw | L1 2: 220 · H1 1: 375 · L2 1: 315 · H2 2: 450 · H-over 1: 375 · PF 2: 236 · L3 1: 346 · H-diag 2: 450 · L4 3: 259 |
| `brunt-special-mk-i-bully-club` | Brunt Special Mk I Bully Club | L1 3: 414 · H1 2: 546 · S 3: 135 · L2 3: 414 · H-horiz 4: 560 · H2 2: 524 · PF 3: 457 · S2 4: 162 · L3 2: 442 |
| `brunt-s-basher-mk-iiib-bully-club` | Brunt's Basher Mk IIIb Bully Club | L1 4: 390 · H1 3: 459 · S 3: 135 · L2 4: 384 · H2 4: 551 · PF 1: 375 · L-diagup 3: 409 · S2 4: 162 · L3 2: 453 · L4 3: 414 · H-over 2: 524 |
| `brunt-s-pride-mk-ii-bully-club` | Brunt's Pride Mk II Bully Club | L1 3: 414 · H1 5: 573 · S 3: 135 · L2 3: 414 · H2 2: 524 · L4 2: 455 · PF 3: 457 · L-stab 2: 391 · S2 4: 162 · L3 4: 390 |
| `bull-butcher-mk-iii-cleaver` | Bull Butcher Mk III Cleaver | L1 3: 543 · H1 1: 375 · S 2: 452 · L2 4: 538 · H2 4: 779 · PF 1: 268 · L3 2: 333 · L-stab 2: 376 |
| `krourk-mk-iv-cleaver` | Krourk Mk IV Cleaver | L1 1: 296 · H1 1: 375 · S 2: 452 · L2 1: 296 · H2 4: 779 · PF 3: 553 · L3 3: 543 |
| `krourk-mk-vi-cleaver` | Krourk Mk VI Cleaver | L1 2: 401 · H1 3: 695 · S 2: 452 · L2 4: 582 · H2 3: 707 · H-over 1: 375 · PF 3: 527 · L3 1: 296 |
| `achlys-mk-viii-combat-axe` | Achlys Mk VIII Combat Axe | L1 1: 375 · H1 1: 375 · S 1: 321 · L2 1: 375 · H2 1: 375 · PF 3: 395 · L4 1: 375 · L3 1: 266 · H3 1: 375 |
| `antax-mk-v-combat-axe` | Antax Mk V Combat Axe | L1 2: 540 · H1 1: 375 · S 1: 108 · L2 2: 540 · H2 1: 375 · PF 3: 377 · L3 2: 609 |
| `rashad-mk-iii-combat-axe` | Rashad Mk III Combat Axe | L1 1: 375 · H1 1: 375 · S 1: 134 · L2 1: 375 · H2 1: 375 · PF 3: 227 · L3 1: 375 |
| `catachan-mk-iii-combat-blade` | Catachan Mk III Combat Blade | L1 2: 78 · H1 1: 375 · S 1: 35 · L2 2: 86 · H2 1: 375 · L4 2: 86 · PF 1: 375 · LH-over 1: 375 · L3 1: 226 |
| `catachan-mk-vi-combat-blade` | Catachan Mk VI Combat Blade | L1 2: 180 · H1 3: 558 · S 1: 35 · L2 2: 86 · H2 2: 478 · PF 1: 375 · LH-over 1: 362 · L3 2: 86 · H3 1: 137 · L4 2: 86 |
| `enginseer-s-mk-vi-crowbar` | Enginseer's Mk VI Crowbar | L1 2: 327 · H1 3: 520 · L2 1: 263 · H2 3: 518 · PF 3: 310 · L3 3: 270 · L4 2: 213 · L-over-on 1: 375 · H-diag-on 1: 375 · L2-on 1: 375 · H2-on 1: 375 · L-over 1: 289 · H-horiz 3: 569 · L1-on 1: 375 · H1-on 1: 375 |
| `krourk-mk-iia-cruncher` | Krourk Mk IIa Cruncher | L1 1: 375 · H1 3: 851 · H1-on 1: 375 · L2 4: 535 · H2 3: 851 · L4 1: 375 · H2-on 1: 375 · PF 3: 542 · L3 2: 404 |
| `indignatus-mk-ive-crusher` | Indignatus Mk IVe Crusher | L1 3: 405 · H1 2: 466 · L2 1: 375 · H2 3: 750 · PF 3: 339 · L3 3: 394 · L4 3: 405 |
| `krourk-mk-vii-crusher` | Krourk Mk VII Crusher | L1 1: 375 · H1 3: 750 · L2 3: 405 · H2 2: 475 · PF 3: 358 · L3 3: 395 · H3 2: 478 · L4 2: 299 |
| `borovian-mk-iii-delver-s-pickaxe` | Borovian Mk III Delver's Pickaxe | L1 3: 545 · H1 3: 789 · S 2: 26 · L2 1: 360 · H2 1: 375 · L-diag 4: 625 · PF 3: 373 · L3 1: 375 |
| `branx-mk-ia-delver-s-pickaxe` | Branx Mk Ia Delver's Pickaxe | L1 1: 375 · H1 1: 375 · S 3: 241 · L2 1: 375 · H2 5: 1,093 · PF 3: 727 · L3 1: 375 · L-horiz 3: 591 |
| `karsolas-mk-ii-delver-s-pickaxe` | Karsolas Mk II Delver's Pickaxe | L1 3: 509 · H1 3: 813 · S 2: 25 · L2 4: 539 · H2 3: 813 · L3 3: 517 · PF 1: 136 · L-over 1: 332 · H-over 1: 375 · L4 1: 332 |
| `catachan-mk-i-devil-s-claw-sword` | Catachan Mk I Devil's Claw Sword | L1 3: 457 · H1 3: 705 · L2 3: 457 · H2 3: 705 · L3 1: 375 · PF 3: 488 · H-over 1: 375 |
| `catachan-mk-iv-devil-s-claw-sword` | Catachan Mk IV Devil's Claw Sword | L1 3: 457 · H1 1: 375 · L2 3: 365 · H2 3: 705 · PF 1: 352 · L3 3: 513 · L4 3: 464 |
| `catachan-mk-vii-devil-s-claw-sword` | Catachan Mk VII Devil's Claw Sword | L1 3: 457 · H1 3: 705 · L2 3: 365 · H2 1: 375 · PF 1: 370 · L3 1: 375 |
| `maccabian-mk-ii-duelling-sword` | Maccabian Mk II Duelling Sword | L1 2: 245 · H1 1: 375 · L2 1: 200 · H2 2: 510 · PF 2: 245 · L3 2: 126 · L4 2: 245 |
| `maccabian-mk-iv-duelling-sword` | Maccabian Mk IV Duelling Sword | L1 2: 126 · H1 1: 375 · L2 2: 245 · H2 1: 375 · PF 1: 200 · L3 2: 245 |
| `maccabian-mk-v-duelling-sword` | Maccabian Mk V Duelling Sword | L1 1: 61 · H1 1: 375 · L2 1: 182 · H2 1: 375 · PF 2: 223 · L3 1: 321 |
| `tigrus-mk-iii-heavy-eviscerator` | Tigrus Mk III Heavy Eviscerator | L1 1: 375 · H1 3: 862 · L2 2: 581 · H2 1: 375 · L4 1: 375 · PF 3: 831 · L3 3: 854 |
| `tigrus-mk-xv-heavy-eviscerator` | Tigrus Mk XV Heavy Eviscerator | L1 3: 825 · H1 1: 375 · L2 3: 825 · H2 1: 375 · PF 1: 375 · L3 3: 825 · L4 3: 765 |
| `turtolsky-mk-vi-heavy-sword` | Turtolsky Mk VI Heavy Sword | L1 3: 289 · H1 1: 375 · S 2: 378 · L2 3: 289 · H2 1: 375 · L4 2: 276 · PF 1: 375 · L-horiz 3: 413 · L3 2: 276 |
| `turtolsky-mk-vii-heavy-sword` | Turtolsky Mk VII Heavy Sword | L1 2: 276 · H1 2: 750 · S 2: 378 · L2 3: 289 · H2 1: 375 · PF 1: 375 · L-horiz 3: 413 · L3 3: 289 · L4 2: 276 |
| `turtolsky-mk-ix-heavy-sword` | Turtolsky Mk IX Heavy Sword | L1 2: 276 · H1 1: 375 · S 2: 378 · L2 2: 276 · H2 3: 705 · PF 1: 375 · L-horiz 3: 413 · L3 2: 216 · H3 2: 520 · L4 3: 318 |
| `brute-brainer-mk-iii-latrine-shovel` | Brute-Brainer Mk III Latrine Shovel | L1 3: 325 · H1 2: 480 · S 1: 247 · L2 3: 295 · H2 3: 601 · L-diag 2: 351 · PF 4: 413 · L3 2: 380 |
| `brute-brainer-mk-v-latrine-shovel` | Brute-Brainer Mk V Latrine Shovel | L1 3: 325 · H1 4: 687 · L2 2: 351 · H2 3: 601 · PF 3: 358 · L3 1: 278 · L4 2: 351 · L-over-on 2: 501 · H-over-on 1: 375 |
| `brute-brainer-mk-xix-latrine-shovel` | Brute-Brainer Mk XIX Latrine Shovel | L1 4: 507 · H1 2: 465 · L2 3: 457 · H2 2: 471 · PF 2: 351 · L3 3: 345 · L4 3: 313 · L-over-on 2: 501 · H-over-on 1: 375 |
| `sanctified-mkii-mace-of-the-righteous` | Sanctified Mk II Mace of the Righteous | L1 3: 394 · H1 3: 675 · S – · L2 1: 375 · H2 3: 675 · L3 3: 405 · PF 1: 375 · S2 – · H-over 1: 375 · H-diag 2: 485 · S3 – |
| `branx-mk-vi-mechanicus-power-sword` | Branx Mk VI Mechanicus Power Sword | L1 1: 375 · H1 1: 375 · L1-on 1: 375 · H1-on 1: 375 · L2 1: 375 · H2 2: 556 · L2-on 1: 375 · H2-on 2: 700 · L3 1: 375 · L3-on 1: 375 · PF 2: 332 · L4 2: 332 · H3 1: 375 · L4-on 2: 590 · H3-on 1: 375 · L5 2: 332 · L5-on 2: 590 |
| `crucis-mki-novitiate-blade` | Crucis Mk I Novitiate Blade | L1 2: 311 · H1 2: 507 · H1-on 1: 375 · L2 2: 311 · H2 2: 507 · H2-on 1: 375 · L4 1: 369 · PF 1: 369 · H-over-on 1: 375 · L3 1: 248 |
| `hallowed-mkia-novitiate-blade-and-shield` | Hallowed Mk Ia Novitiate Blade and Shield | L1 2: 303 · H1 3: 611 · L2 2: 303 · H2 2: 590 · PF 1: 375 · L-over 1: 349 · H-stab 1: 375 |
| `hallowed-mkiib-novitiate-blade-and-shield` | Hallowed Mk IIb Novitiate Blade and Shield | L1 2: 221 · H1 3: 611 · L2 2: 303 · H2 3: 702 · PF 1: 375 · L3 1: 349 · H3 3: 702 · H-stab 1: 375 |
| `branx-mk-xi-paired-transonic-blades` | Branx Mk XI Paired Transonic Blades | L1 2: 315 · H1 2: 578 · L2 2: 315 · H2 – · PF 1: 339 · L3 2: 423 · L-over 1: 339 · L1-on 1: 260 · H1-on – · L2-on 1: 280 · H2-on 1: 375 · L3-on 1: 280 |
| `gloriana-mkiii-penitent-eviscerator` | Gloriana Mk III Penitent Eviscerator | L1 1: 375 · H1 3: 884 · S 2: 625 · L2 1: 375 · H2 3: 884 · S2 3: 911 · PF 3: 825 |
| `aridin-mk-i-power-falchion` | Aridin Mk I Power Falchion | L1 2: 232 · H1 1: 375 · L2 3: 304 · H2 1: 375 · PF 1: 375 · L3 1: 375 · H3 3: 574 |
| `lawbringer-mk-iib-power-falchion` | Lawbringer Mk IIb Power Falchion | L1 1: 375 · H1 3: 634 · L2 3: 310 · H2 1: 375 · L-over 1: 375 · PF 3: 279 · L3 3: 327 · L4 1: 189 |
| `achlys-mk-i-power-maul` | Achlys Mk I Power Maul | L1 1: 290 · H1 3: 616 · L2 1: 290 · H2 3: 694 · L-diag 2: 255 · H-over 1: 375 · PF 3: 311 · L3 3: 311 · L4 4: 339 · L5 3: 327 · L6 4: 373 |
| `achlys-mk-vi-power-sword` | Achlys Mk VI Power Sword | L1 3: 324 · H1 2: 338 · L2 3: 324 · H2 2: 271 · PF 1: 181 · L3 2: 246 · L4 1: 339 |
| `scandar-mk-iii-power-sword` | Scandar Mk III Power Sword | L1 2: 246 · H1 3: 412 · L2 2: 246 · H2 3: 412 · PF 1: 339 · L3 2: 246 |
| `munitorum-mk-ii-relic-blade` | Munitorum Mk II Relic Blade | L1 1: 375 · H1 4: 993 · L2 1: 375 · H4 1: 375 · H2 4: 948 · PF 3: 696 · L3 3: 594 · H3 2: 587 |
| `munitorum-mk-x-relic-blade` | Munitorum Mk X Relic Blade | L1 3: 696 · H1 1: 375 · L2 3: 696 · H2 1: 375 · H4 4: 948 · PF 1: 375 · L3 1: 375 · H3 4: 993 |
| `munitorum-mk-i-sapper-shovel` | Munitorum Mk I Sapper Shovel | L1 2: 326 · H1 3: 608 · S 1: 108 · L2 2: 326 · H2 3: 608 · PF 1: 375 · L3 2: 338 |
| `munitorum-mk-iii-sapper-shovel` | Munitorum Mk III Sapper Shovel | L1 3: 303 · H1 3: 582 · L2 3: 310 · H2 1: 363 · PF 3: 310 · L3 3: 310 · L4 2: 358 · L-over-on 1: 375 · H-over-on 1: 375 |
| `munitorum-mk-vii-sapper-shovel` | Munitorum Mk VII Sapper Shovel | L1 3: 310 · H1 3: 608 · L2 3: 310 · H2 3: 608 · PF 1: 375 · L3 2: 370 · L4 1: 275 · L-over-on 1: 375 · H-diag-on 2: 750 |
| `improvised-mk-i-shivs` | Improvised Mk I Shivs | L1 – · H1 – · S – · L2 – · L-H1 1: 326 · H2 – · PF – · L3 1: 103 · L-diag – · L4 1: 285 |
| `improvised-mk-iii-shivs` | Improvised Mk III Shivs | L1 1: 82 · H1 3: 361 · S – · L2 – · H2 3: 361 · PF – · L3 2: 344 · L-diagup 1: 326 · H-stab – · L4 – · L-diag – |
| `agni-mk-ia-shock-maul` | Agni Mk Ia Shock Maul | L1 3: 518 · H1 1: 375 · S 1: 297 · L2 1: 269 · H2 2: 529 · PF 2: 224 · L3 1: 285 · L4 1: 296 |
| `munitorum-mk-iii-shock-maul` | Munitorum Mk III Shock Maul | L1 3: 475 · H1 3: 785 · S 1: 297 · L2 1: 269 · H2 1: 375 · L4 3: 438 · PF 2: 313 · L3 1: 296 · H3 1: 375 |
| `branx-mk-vi-shock-maul-and-suppression-shield` | Branx Mk VI Shock Maul and Suppression Shield | L1 1: 375 · H1 3: 685 · S – · L2 3: 513 · H2 1: 375 · PF 3: 493 · L3 2: 401 · L4 1: 375 |
| `branx-mk-xi-shock-maul-and-suppression-shield` | Branx Mk XI Shock Maul and Suppression Shield | L1 3: 493 · H1 3: 599 · S – · L2 3: 493 · H2 2: 590 · PF 1: 375 · L3 1: 375 · H3 1: 375 · L4 1: 375 |
| `atrox-mk-ii-tactical-axe` | Atrox Mk II Tactical Axe | L1 1: 230 · H1 2: 427 · S 1: 217 · L2 2: 273 · H2 2: 427 · PF 2: 427 · S2 1: 217 · L3 1: 237 |
| `atrox-mk-iv-tactical-axe` | Atrox Mk IV Tactical Axe | L1 2: 263 · H1 1: 375 · S 1: 230 · L2 2: 273 · H2 1: 375 · PF 2: 442 · S2 1: 230 · L3 2: 165 · S3 1: 197 |
| `atrox-mk-vii-tactical-axe` | Atrox Mk VII Tactical Axe | L1 1: 253 · H1 2: 427 · S 1: 230 · L2 3: 255 · H2 1: 375 · PF 2: 442 · L3 2: 309 · S2 1: 197 |
| `crucis-mk-ii-thunder-hammer` | Crucis Mk II Thunder Hammer | L1 1: 375 · H1 3: 745 · L2 1: 375 · H2 3: 745 · PF 3: 309 · L3 3: 403 · H3 3: 745 · H-over-on 1: 375 |
| `ironhelm-mk-iv-thunder-hammer` | Ironhelm Mk IV Thunder Hammer | L1 3: 483 · H1 3: 745 · L2 1: 375 · H2 3: 745 · L-over 1: 375 · H3 1: 375 · PF 3: 490 · L-diag 2: 460 |

Model of the default player: [Reginald](https://www.youtube.com/@reginald-sc9tk).

This page is not made or approved by Fatshark.
