# Cogmaxxing: Darktide combo maker, in text

The page https://cogmaxxing.github.io/combos.html builds a melee combo attack by attack, on one weapon, against one enemy or a group, and compares up to 12 combos. It computes in the browser, with JavaScript: this file has no number of a combo. It says what the page computes and what it leaves out, and how to write the link that opens a combo, so that a player can open it.

Game version 1.14.3. Read in the code, not tested in game, except the time of one turn: measured in version 1.14.3 on six combos, ten turns each, it is the one of this page.

## What the page computes

For one combo, repeated again and again: the time of one turn, the damage to the nearest enemy (“Damage, one enemy”) and to all the enemies hit, added (“Damage, group”), the damage per second, and the staggers per second (each enemy that each hit staggers, light or stronger). Each step comes at the first moment when the game accepts it. The special of some weapons uses charges: a combo starts with all of them, and repeats only when each turn gets back, by its hits and by time, at least what it takes. Some charges strengthen the swings while they are held: 5% for each one on the Branx Mk VI Mechanicus Power Sword, so 30% with its 6 charges. The damage and the stagger count the charges held just before the hit, the cleave those held just before the swing starts. A special has already taken its own by then. The numbers per second are those of a turn that repeats, with the charges it has left. Read in the code, not tested in game. For each attack that can follow, what it adds. Under it, the combos of the weapon in the order of one measure, and “Every weapon”: the best combo of each weapon on one measure, 20 weapons. “Which combo, and when” gives the highest combo of the weapon in a few situations: a horde, an armored group, Ragers, one Crusher, one Mauler, one boss, and to stagger a horde or Ragers, and the place of its number among all the melee weapons. The page can also search the combos of a weapon without some of its steps, as the highest damage per second on a Scab Mauler without Heavy 3: “Without”, above the combos in order, or `no` in the link.

“Your bonuses”: four boxes, in percent, for what the talents, blessings and perks of the player add. Strength: damage, staggers, and the enemies that a swing goes through. Damage: damage only. Impact: staggers only. Cleave: the enemies that a swing goes through. Empty, they count nothing. Filled, each one counts on every hit, all the time, in every number of the page. “Every weapon” and “Which combo, and when” keep the combos chosen without a bonus. Not there: a bonus of critical hits, of weakspots, of attack speed, or against one type of enemy.

Under “Damage, group”, the page says how many of the enemies within reach take damage, as “1 of 3 damaged”, and the damage of each, nearest first. A swing stops on the first Carapace Armoured enemy (Crusher, Scab Rager): the enemies behind it take nothing from that swing. A push or a shout still reaches them. Read in the game’s code, not tested in game.

Under the comparison, “A group that dies”: when each enemy of the group dies, for each combo of the comparison. The nearest enemy is always hit first.

“Breakpoints, attack by attack”: for each attack of the weapon, repeated alone, the enemies that a swing hits, the swing at which each one dies, and the smallest bonus of Strength, Damage or Cleave that changes one of them, up to +100%. It counts two perks and two blessings at rank IV, chosen there, with every hit on the body or on the head. A blessing follows its own rules from one swing to the next. At the first swing the player has all its stacks, or none. What it puts on an enemy starts from zero.

## What is not counted

- Talents, blessings and perks, but for the four bonuses that you type under “Your bonuses”, and the perks and blessings that you choose under “Breakpoints, attack by attack”, counted there only. Bonuses of attack speed. Every bar of the weapon is at 80%.
- Weakspots and critical hits. Every hit is on the body. Under “Breakpoints, attack by attack”, you can choose the head. Only the psychic push follow-up of a Force Sword aims by itself, at a weakspot when the enemy has one. Some enemies take more or less melee damage than their armor says: ×3 on the torso of a Pox Hound, ×0.7 on the one of a Daemonhost. The damage here counts it, for the torso.
- Distance. A shockwave, a throw and a psychic push follow-up are counted on an enemy close to you.
- When a bonus is there. One that you type counts on every hit, all the time, against every enemy, even if in the game it comes and goes, or is for one type of enemy.
- The lower hit mass of an enemy that is already staggered, and what a second stagger changes. Each stagger is the one of an enemy at rest.
- Death, outside “A group that dies”: an enemy keeps taking hits and keeps its hit mass, whatever it has taken.
- Explosions, electric arcs, burning and bleeding. What a weapon does while it stays in the enemy is counted.
- What some weapons gain when you keep an attack held: the combo lets go of it as soon as it is ready. The line under such a weapon says how much, and what to type to see it.
- The heat and the Peril of a special. The combo always has enough.
- The charges that only kills give back: those of the Shivs and of the Blaze Force Greatswords. The combo always has enough. On the other weapons, what gives charges besides hits and time: a hit stopped by a Suppression Shield, blessings, talents and ammunition.
- What else moves the stamina: a hit that a block stops uses some, a sprint too. Talents and curios change the bar, its cost and how fast it comes back.
- What the Blessed Blade and the Blessed Shield give once they are blessed. Their time is counted.
- Your movement and the distance. All the enemies are the same and within reach, and the first one is in the center of a push.
- Hit mass and health are those of Auric. At Havoc 40 the enemies of the horde have more hit mass, so a swing hits fewer of them.
- Melee weapons only. Content that is not in the game yet is left out.

## The link of a combo

`https://cogmaxxing.github.io/combos.html#w=WEAPON&e=ENEMY&n=SIZE&c=STEPS`

- `w`: the address of a weapon, in the list below.
- `e`: the address of an enemy, in the list below.
- `n`: the enemies within reach: 1, 2, 3, 5, 8, 12. Without it, 3.
- `c`: the steps, with “.” between them, from the steps of the weapon below. L1 is Light 1, H1 Heavy 1, P the push, PF the push follow-up, S the special attack, B the block, On and Off turn the weapon special on and off. “-on” at the end: the attack with the special active. An attack without a number takes its name from the movement of the swing: H-stab is Heavy stab. A step that cannot follow the one before, or that lacks charges, ends the combo there, and the page says so.
- The Arena, a board seen from above, reads the same `w` and `c`: `https://cogmaxxing.github.io/arena.html#w=WEAPON&c=STEPS` shows which enemies around the player each attack hits.
- `f`, optional: the step from which the combo repeats, its number from 1. Without it the page chooses.
- `cmp`, optional: up to 12 combos to compare against the same `e` and `n`, each “weapon~steps”, with “_” between them, and “~3” after the steps to repeat from step 3.
- `o`, optional: the order of the lists, `first_s` (Damage / s, one enemy), `group_s` (Damage / s, group) or `stagger_s` (Staggers / s). Without it, `group_s` when `n` is 2 or more, `first_s` when `n` is 1. A group of one has no `group_s`: the list is then in the order of `first_s`.
- `no`, optional: the steps that the combos in order never play, with “.” between them. The names are those of `c`, and here “-on” is for every attack when it hits with the special active: `no=H3` takes out Heavy 3 without the special, `no=H3.H3-on` both. `special` is everything that the special button gives, in the place of S, On and Off. The combo of `c` does not change, and a step that the weapon does not have is left aside.
- `vs`, optional: two to 12 weapons side by side, by their addresses with “_” between them. The page shows for each one its highest combo in the situations of “Which combo, and when”.
- The link opens on what it holds: the comparison (`cmp`), else the weapons side by side (`vs`), else the combos in order (`no`, `min`), else the breakpoints (`k`, `b`, `aim`, `cold`, `bp`), else the combo (`c`).
- `min`, optional: the least staggers / s of the combos in order, as `min=2.5`: the highest damage among the combos that stagger so often.
- `plus`, optional: the bonuses of the player in percent, four numbers from 0 to 300 with “,” between them, in the order Strength, Damage, Impact, Cleave: `plus=25,0,0,50`.
- `k`, `b`, optional: two perks and two blessings at most, for the breakpoints, with “.” between them, written as in the link of the Arena (https://cogmaxxing.github.io/arena.md). Perks: `critical_strike_damage`, `damage_vs_elites`, `damage_vs_horde`, `damage_vs_specials`, `weakspot_damage`, `armored_damage`, `berserker_damage`, `disgustingly_resilient_damage`, `resistant_damage`, `super_armor_damage`, `unarmored_damage`. A blessing: its name in lower case, with “-” for each space or sign.
- `aim=head`, optional: for the breakpoints, every hit is on the head. `cold=1`, optional: no stack of a blessing before the first swing. Without it, all of them. `bp`, optional: the attack that is open there, as `bp=H1`.

Example, Mk IIb, Heavy 1 and block, against a group: https://cogmaxxing.github.io/combos.html#w=hallowed-mkiib-novitiate-blade-and-shield&e=dreg-rager&n=3&c=H1.B

Example, the combos of the Ironhelm Mk IV Thunder Hammer against one Scab Mauler, without Heavy 3: https://cogmaxxing.github.io/combos.html#w=ironhelm-mk-iv-thunder-hammer&e=scab-mauler&n=1&c=H1&no=H3.H3-on

“Every weapon” has no address of its own: open the link of a weapon, an enemy and a size, then choose “Every weapon” and a measure above the combos in order.

## Weapons

| Address | Weapon | Steps |
|---|---|---|
| branx-mk-iii-arbites-shock-maul | Branx Mk III Arbites Shock Maul | S S2 S3 S4 P PF H-horiz H2 H1 L2 L3 L4 L1 B |
| branx-mk-iii-arc-maul | Branx Mk III Arc Maul | P H4 H3 L4 H1 H2 L3 L2 L1 PF-on PF B On Off |
| orestes-mk-iv-assault-chainaxe | Orestes Mk IV Assault Chainaxe | P PF H1 H2 H-over-on L2 L3 H-horiz L1 L4 B On Off |
| orestes-mk-xii-assault-chainaxe | Orestes Mk XII Assault Chainaxe | P PF H1 H2 L1 L2 B On Off |
| cadia-mk-iv-assault-chainsword | Cadia Mk IV Assault Chainsword | P PF H-diag H1 H2 L3 L4 L1 H-over L2 B On Off |
| cadia-mk-xiiig-assault-chainsword | Cadia Mk XIIIg Assault Chainsword | P PF H1 H2 H3 L3 L4 L1 L2 B On Off |
| gromm-mk-i-mk-v-battle-maul-slab-shield | Gromm Mk I & Mk V Battle Maul & Slab Shield | P PF H2 H1 L2 L3 L4 L1 B |
| orox-mk-ii-mk-iii-battle-maul-slab-shield | Orox Mk II & Mk III Battle Maul & Slab Shield | P PF H1 H2 L1 L2 L3 L4 L5 L6 B |
| covenant-mk-vi-blaze-force-greatsword | Covenant Mk VI Blaze Force Greatsword | P PF-psy H-horiz-on H2 H1 L4 L1 L2 L3 H-diag L-horiz-on L-horiz B On Off |
| covenant-mk-viii-blaze-force-greatsword | Covenant Mk VIII Blaze Force Greatsword | P PF-psy H-horiz-on H2 H3 L4 H1 L2 L3 L-horiz-on L1 H-stab L-stab B On Off |
| deimos-mk-iv-blaze-force-sword | Deimos Mk IV Blaze Force Sword | P PF-psy H2 H1 L2 L3 L4 L1 B On Off |
| illisi-mk-v-blaze-force-sword | Illisi Mk V Blaze Force Sword | P PF-psy H2 H1 L2 L3 L4 L1 B On Off |
| obscurus-mk-ii-blaze-force-sword | Obscurus Mk II Blaze Force Sword | P PF-psy H1 H2 L-diagup L2 L3 L1 B On Off |
| chirurgeon-s-mk-iv-bone-saw | Chirurgeon's Mk IV Bone Saw | P PF H-diag H2 H1 L2 L3 L4 L1 H-over B On Off |
| brunt-special-mk-i-bully-club | Brunt Special Mk I Bully Club | S S2 P PF H1 H2 L3 L1 H-horiz L2 B |
| brunt-s-basher-mk-iiib-bully-club | Brunt's Basher Mk IIIb Bully Club | S S2 P PF H1 H2 L3 H-over L1 L2 L4 L-diagup B |
| brunt-s-pride-mk-ii-bully-club | Brunt's Pride Mk II Bully Club | S S2 P PF H1 H2 L3 L4 L1 L2 L-stab B |
| bull-butcher-mk-iii-cleaver | Bull Butcher Mk III Cleaver | S P PF H2 H1 L2 L3 L1 L-stab B |
| krourk-mk-iv-cleaver | Krourk Mk IV Cleaver | S P PF H2 H1 L1 L2 L3 B |
| krourk-mk-vi-cleaver | Krourk Mk VI Cleaver | S P PF H2 H1 L2 L3 L1 H-over B |
| achlys-mk-viii-combat-axe | Achlys Mk VIII Combat Axe | S P PF H1 H2 H3 L4 L1 L2 L3 B |
| antax-mk-v-combat-axe | Antax Mk V Combat Axe | S P PF H1 H2 L3 L1 L2 B |
| rashad-mk-iii-combat-axe | Rashad Mk III Combat Axe | S P PF H1 H2 L3 L1 L2 B |
| catachan-mk-iii-combat-blade | Catachan Mk III Combat Blade | S P PF H2 H1 L4 L1 L2 L3 LH-over B |
| catachan-mk-vi-combat-blade | Catachan Mk VI Combat Blade | S P PF H2 H3 H1 L2 L3 L4 L1 LH-over B |
| enginseer-s-mk-vi-crowbar | Enginseer's Mk VI Crowbar | P PF-on H1-on H2-on L1-on L2-on H1 H2 L3 L4 L1 L2 PF H-over-on L-over2-on H-horiz L-over H-diag-on L-over-on H-diagup L-diagup B On Off |
| krourk-mk-iia-cruncher | Krourk Mk IIa Cruncher | P PF H2-on H1-on L4 H1 H2 L1 L2 L3 B |
| indignatus-mk-ive-crusher | Indignatus Mk IVe Crusher | P PF H2 H1 L2 L3 L4 L1 B On Off |
| krourk-mk-vii-crusher | Krourk Mk VII Crusher | P PF H2 H3 L2 H1 L3 L4 L1 B On Off |
| borovian-mk-iii-delver-s-pickaxe | Borovian Mk III Delver's Pickaxe | S P PF H1 H2 L3 L1 L2 L-diag B |
| branx-mk-ia-delver-s-pickaxe | Branx Mk Ia Delver's Pickaxe | S P PF H2 H1 L2 L3 L1 L-horiz B |
| karsolas-mk-ii-delver-s-pickaxe | Karsolas Mk II Delver's Pickaxe | S P PF H-over H2 H1 L2 L3 L4 L1 L-over B |
| catachan-mk-i-devil-s-claw-sword | Catachan Mk I Devil's Claw Sword | P PF H1 H2 L3 H-over L1 L2 B |
| catachan-mk-iv-devil-s-claw-sword | Catachan Mk IV Devil's Claw Sword | P PF H1 H2 L3 L4 L1 L2 B |
| catachan-mk-vii-devil-s-claw-sword | Catachan Mk VII Devil's Claw Sword | P PF H1 H2 L3 L1 L2 B |
| maccabian-mk-ii-duelling-sword | Maccabian Mk II Duelling Sword | P PF H1 H2 L3 L4 L1 L2 B |
| maccabian-mk-iv-duelling-sword | Maccabian Mk IV Duelling Sword | P PF H1 H2 L3 L2 L1 B |
| maccabian-mk-v-duelling-sword | Maccabian Mk V Duelling Sword | P PF H2 H1 L2 L3 L1 B |
| tigrus-mk-iii-heavy-eviscerator | Tigrus Mk III Heavy Eviscerator | P PF H1 H2 L3 L4 L1 L2 B On Off |
| tigrus-mk-xv-heavy-eviscerator | Tigrus Mk XV Heavy Eviscerator | P PF H2 H1 L2 L3 L4 L1 B On Off |
| turtolsky-mk-vi-heavy-sword | Turtolsky Mk VI Heavy Sword | S P PF H2 H1 L2 L3 L4 L1 L-horiz B |
| turtolsky-mk-vii-heavy-sword | Turtolsky Mk VII Heavy Sword | S P PF H2 H1 L2 L3 L4 L1 L-horiz B |
| turtolsky-mk-ix-heavy-sword | Turtolsky Mk IX Heavy Sword | S P PF H2 H3 L2 L3 L4 H1 L1 L-horiz B |
| brute-brainer-mk-iii-latrine-shovel | Brute-Brainer Mk III Latrine Shovel | S P PF H1 H2 L1 L2 L3 L-diag B |
| brute-brainer-mk-v-latrine-shovel | Brute-Brainer Mk V Latrine Shovel | P H-over-on L-over-on H2 H1 L2 L3 L4 L1 PF B On Off |
| brute-brainer-mk-xix-latrine-shovel | Brute-Brainer Mk XIX Latrine Shovel | P H-over-on L-over-on H2 H1 L2 L3 L4 L1 PF B On Off |
| sanctified-mkii-mace-of-the-righteous | Sanctified Mk II Mace of the Righteous | S S2 S3 P PF H-diag H-over H2 H1 L2 L3 L1 B |
| branx-mk-vi-mechanicus-power-sword | Branx Mk VI Mechanicus Power Sword | P PF H3-on H1-on H2-on L4-on L5-on H3 L1-on L2-on L3-on L4 H2 L5 L3 L2 H1 L1 B |
| crucis-mki-novitiate-blade | Crucis Mk I Novitiate Blade | Bless P PF H2 H1 H2-on H1-on L4 H-over-on L2 L3 L1 B |
| hallowed-mkia-novitiate-blade-and-shield | Hallowed Mk Ia Novitiate Blade and Shield | Bless P PF H-stab H1 H2 L-over L2 L1 B |
| hallowed-mkiib-novitiate-blade-and-shield | Hallowed Mk IIb Novitiate Blade and Shield | Bless P PF H-stab H3 H2 L3 L1 L2 H1 B |
| branx-mk-xi-paired-transonic-blades | Branx Mk XI Paired Transonic Blades | P H-turnoff H-turnon H2-on H1-on L2-on L3-on L1-on L-turnon H1 H2 L3 L1 L2 L-turnoff PF-on L-diag-on PF L-over B On Off |
| gloriana-mkiii-penitent-eviscerator | Gloriana Mk III Penitent Eviscerator | S S2 P PF H1 H2 L1 L2 B |
| aridin-mk-i-power-falchion | Aridin Mk I Power Falchion | P H2 H3 L2 L3 H1 L1 PF B On Off |
| lawbringer-mk-iib-power-falchion | Lawbringer Mk IIb Power Falchion | P H2 H1 L2 L3 L4 L1 L-over PF B On Off |
| achlys-mk-i-power-maul | Achlys Mk I Power Maul | P PF H1 H2 L3 L4 L5 L6 H-over L1 L2 L-diag B On Off |
| achlys-mk-vi-power-sword | Achlys Mk VI Power Sword | P PF H2 H1 L2 L3 L4 L1 H-diag B On Off |
| scandar-mk-iii-power-sword | Scandar Mk III Power Sword | P PF H1 H2 L1 L2 L3 B On Off |
| munitorum-mk-ii-relic-blade | Munitorum Mk II Relic Blade | P H2 H3 H4 L1 L2 L3 PF H1 B On Off |
| munitorum-mk-x-relic-blade | Munitorum Mk X Relic Blade | P H4 H3 L2 L3 H1 H2 L1 PF B On Off |
| munitorum-mk-i-sapper-shovel | Munitorum Mk I Sapper Shovel | S P PF H1 H2 L3 L1 L2 B |
| munitorum-mk-iii-sapper-shovel | Munitorum Mk III Sapper Shovel | P H-over-on L-over-on H1 H2 L3 L4 L1 L2 PF B On Off |
| munitorum-mk-vii-sapper-shovel | Munitorum Mk VII Sapper Shovel | P H-diag-on L-over-on H1 H2 L3 L4 L1 L2 PF B On Off |
| improvised-mk-i-shivs | Improvised Mk I Shivs | S P PF H2 H1 L-H1 L-diag L3 L4 L1 L2 B |
| improvised-mk-iii-shivs | Improvised Mk III Shivs | S P PF H-stab H1 H2 L1 L2 L3 L4 L-diagup L-diag B |
| agni-mk-ia-shock-maul | Agni Mk Ia Shock Maul | S P PF H2 H1 L2 L3 L4 L1 B |
| munitorum-mk-iii-shock-maul | Munitorum Mk III Shock Maul | S P PF H2 H3 L2 L3 L4 H1 L1 B |
| branx-mk-vi-shock-maul-and-suppression-shield | Branx Mk VI Shock Maul and Suppression Shield | S P PF H2 H1 L2 L3 L4 L1 B |
| branx-mk-xi-shock-maul-and-suppression-shield | Branx Mk XI Shock Maul and Suppression Shield | S P PF H2 H3 L3 L4 H1 L2 L1 B |
| atrox-mk-ii-tactical-axe | Atrox Mk II Tactical Axe | S S2 P PF H2 H1 L2 L3 L1 B |
| atrox-mk-iv-tactical-axe | Atrox Mk IV Tactical Axe | S S2 S3 P PF H2 H1 L2 L3 L1 B |
| atrox-mk-vii-tactical-axe | Atrox Mk VII Tactical Axe | S S2 P PF H1 H2 L3 L1 L2 B |
| crucis-mk-ii-thunder-hammer | Crucis Mk II Thunder Hammer | P PF H2 H3 L2 L3 L1 H-over-on H1 B On Off |
| ironhelm-mk-iv-thunder-hammer | Ironhelm Mk IV Thunder Hammer | P PF H2 H3 H1 L2 L1 L-diag L-over B On Off |

## Enemies

| Address | Enemy | Type |
|---|---|---|
| armoured-groaner | Armoured Groaner | Horde |
| groaner | Groaner | Horde |
| mutated-poxwalker | Mutated Poxwalker | Horde |
| poxwalker | Poxwalker | Horde |
| tentacled-poxwalker | Tentacled Poxwalker | Horde |
| dreg-bruiser | Dreg Bruiser | Roamer |
| dreg-stalker | Dreg Stalker | Roamer |
| dreg-vanguard | Dreg Vanguard | Roamer |
| scab-bruiser | Scab Bruiser | Roamer |
| scab-shooter | Scab Shooter | Roamer |
| scab-stalker | Scab Stalker | Roamer |
| scab-vanguard | Scab Vanguard | Roamer |
| bulwark | Bulwark | Elite |
| crusher | Crusher | Elite |
| dreg-gunner | Dreg Gunner | Elite |
| dreg-rager | Dreg Rager | Elite |
| dreg-shotgunner | Dreg Shotgunner | Elite |
| reaper | Reaper | Elite |
| scab-gunner | Scab Gunner | Elite |
| scab-mauler | Scab Mauler | Elite |
| scab-plasma-gunner | Scab Plasma Gunner | Elite |
| scab-radio-operator | Scab Radio Operator | Elite |
| scab-rager | Scab Rager | Elite |
| scab-shotgunner | Scab Shotgunner | Elite |
| armoured-pox-hound | Armoured Pox Hound | Specialist |
| dreg-tox-bomber | Dreg Tox Bomber | Specialist |
| dreg-tox-flamer | Dreg Tox Flamer | Specialist |
| mutant | Mutant | Specialist |
| pox-hound | Pox Hound | Specialist |
| poxburster | Poxburster | Specialist |
| poxwalker-spewer | Poxwalker Spewer | Specialist |
| scab-bomber | Scab Bomber | Specialist |
| scab-flamer | Scab Flamer | Specialist |
| scab-sniper | Scab Sniper | Specialist |
| scab-trapper | Scab Trapper | Specialist |
| beast-of-nurgle | Beast of Nurgle | Monstrosity |
| chaos-spawn | Chaos Spawn | Monstrosity |
| daemonhost | Daemonhost | Monstrosity |
| pack-master | Pack Master | Monstrosity |
| plague-ogryn | Plague Ogryn | Monstrosity |
| admonition-champion | Admonition Champion | Captain |
| rinda-karnak | Rinda Karnak | Captain |
| rodin-karnak | Rodin Karnak | Captain |
| scab-captain | Scab Captain | Captain |
| dreg-ritualist | Dreg Ritualist | Ritualist |
