# Bugs of the game (Darktide 1.14.3)

Game version 1.14.3 (15 December 2026). 39 bugs of enemies, missions and other parts of the game. Most bugs of talents and of weapons are in other files, named at the end. Read in the code of the game. Each line says whether it was tested in game. “The game:” is the sentence of the game, “The code:” what the code does.

## Talents

- **Accusing Oratory with “Press Once”** (not tested in game). The game: “Double tagging an Enemy will Stagger and Taunt them, making them only attack you for 15s.” The code: With the setting “Companion Target Tag” on “Press Once”, every tag of an enemy counts as the double tag. If you have 25 Faith, one press spends it and taunts the enemy, even a sleeping Daemonhost, which wakes up. The text of the setting speaks of a companion only, but it acts on every class. On “Press Twice”, the default, one press only marks the enemy. https://cogmaxxing.github.io/bugs.html#accusing-oratory-with-press-once
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/128794
- **Auto-Broadcaster on a moving floor** (not tested in game). The game: “Deploy an Auto-Broadcaster where you stand.” The code: The broadcaster looks for a fixed floor only. Over a floor that can move, it does not hover and never settles. A player reports that it falls through the floor of a lift, even a lift that is not moving, and through a bridge that extends. https://cogmaxxing.github.io/bugs.html#auto-broadcaster-on-a-moving-floor
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/128633
- **Combat ability during the windup of a Heavy attack** (not tested in game). Voice of Command, Psykinetic’s Wrath, Venting Shriek, Voltaic Expander and Voltaic Emitter start the windup of a Heavy attack over. If you release the button soon after, a light attack leaves instead. On the Cruncher, any combat ability does it to the special Heavy attack. https://cogmaxxing.github.io/bugs.html#combat-ability-during-the-windup-of-a-heavy-attack
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/123067
- **Combat ability held while something disables you** (not tested in game). If a net, a Pox Hound or a stun gets you while you hold the key of your combat ability to aim it, the aim is not canceled. Let go of the key before you are free, and the ability fires by itself at the moment you are, and spends its charge. https://cogmaxxing.github.io/bugs.html#combat-ability-held-while-something-disables-you
- **Telekine Shield: you go back to the weapon, not to the Blitz** (not tested in game). If you place Telekine Shield with your Blitz in hand, you go back to your last weapon, not to the Blitz. Until 1.12.5 you went back to the Blitz. No text of the game promises it. https://cogmaxxing.github.io/bugs.html#telekine-shield-you-go-back-to-the-weapon-not-to-the-blitz
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/126466
- **Volley Fire (Veteran)** (not tested in game). The game: “When in Ranged Stance you instantly equip your ranged weapon, deal +25% Ranged Damage & +25% Ranged Weakspot Damage.” The code: It gives +15% ranged damage and +15% ranged weakspot damage. Only Executioner’s Stance adds the 10% that are missing from each. https://cogmaxxing.github.io/bugs.html#volley-fire-veteran

## Weapons

- **Spread: less precise crouched than standing** (not tested in game). Some weapons are less precise when you crouch than when you stand, both without moving. From the hip, the first shot of the Graia Mk IV Braced Autogun has a spread of 1.2 to 1.4 standing, and of 1.44 to 1.92 crouched. The Zarona Mk IIa Quickdraw Stub Revolver has 1.5 and 2.25. The Bolt Pistols do it too, and when you aim, the Combat Shotguns, the Needle Pistols and others. A braced Ripper Gun sways three times more when you walk crouched. https://cogmaxxing.github.io/bugs.html#spread-less-precise-crouched-than-standing
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/125177

## Enemies

- **Admonition Champion: not counted as a captain** (not tested in game). Several effects that name the captains forget the Admonition Champion. Killing him with a Blaze Force Greatsword gives 1 charge, and 10 for a Scab Captain. With the Improvised Shivs it gives back no throw, and the three for a Scab Captain. Enhanced Desperado does not highlight him. In the Expeditions, the time of the Valkyrie that you call goes on running while you fight him. https://cogmaxxing.github.io/bugs.html#admonition-champion-not-counted-as-a-captain
- **Admonition Champion: powered hits can go through him** (not tested in game). The powered Heavy attacks of the Ironhelm Mk IV Thunder Hammer can go through the Admonition Champion, the captain of the Dregs. The special then does not detonate: he takes the damage of a sweep, about a third. They always stop in the Scab Captain. It takes some Strength or Cleave: Headtaker at 5 stacks is enough, or Shock & Awe after a kill. https://cogmaxxing.github.io/bugs.html#admonition-champion-powered-hits-can-go-through-him
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/128176
- **Pack Master: his blows electrocute his own side** (not tested in game). A Heretic hit by a blow of the Pack Master counts as electrocuted for 10 s. Your talents and blessings against electrocuted enemies work on it. https://cogmaxxing.github.io/bugs.html#pack-master-his-blows-electrocute-his-own-side
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/123663
- **Pack Master: the charge against an Ogryn who blocks** (tested in game). An Ogryn who blocks the charge of a Pack Master is not pushed back at all. A human who blocks it is thrown back. https://cogmaxxing.github.io/bugs.html#pack-master-the-charge-against-an-ogryn-who-blocks
- **Scab Flamer and Dreg Tox Flamer: the tank that explodes** (not tested in game). When you shoot the tank of a Flamer and the tank kills it 5 s later, the kill is nobody's. No talent or blessing that waits for your kill gets it. During the 5 s, the Flamer shakes but can still walk and attack. https://cogmaxxing.github.io/bugs.html#scab-flamer-and-dreg-tox-flamer-the-tank-that-explodes
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/129517
- **Scab Mauler: when you stand higher, two blows look the same** (not tested in game). When you stand about 2 m higher than a Scab Mauler, his overhead, which goes through a plain block, has the same movement and the same timing as his ordinary blow, which does not. Dodge both. https://cogmaxxing.github.io/bugs.html#scab-mauler-when-you-stand-higher-two-blows-look-the-same
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/127166
- **Scab Trapper: the Skitarius and the Sister are chosen last** (not tested in game). The Scab Trapper prefers six classes to the Skitarius and to the Sister Novitiate. With a Sister at 10 m and a Veteran at 24 m, both free, it nets the Veteran. https://cogmaxxing.github.io/bugs.html#scab-trapper-the-skitarius-and-the-sister-are-chosen-last
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/129378

## Missions

- **Auspex: a climb during a scan leaves you slow** (not tested in game). If you climb a ledge while you hold the scan of the Auspex, and let go of the button during the climb, you keep the speed of the scan. You walk at 40% speed and cannot sprint until you scan again or put the Auspex away. https://cogmaxxing.github.io/bugs.html#auspex-a-climb-during-a-scan-leaves-you-slow
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/129412
- **Cartel's Favours: Pox Gas that the text does not name** (not tested in game). The game: “The Cartels have opened their vaults, granting access to enhanced stimms to help fight the rising tide. Packs of hounds reported in mission area.” The code: This version also has the Pox Gas. So do the versions “Expect heavy resistance” and “Elite enemy patrols sighted”. Only the version with the Pox Gas alone names it. https://cogmaxxing.github.io/bugs.html#cartel-s-favours-pox-gas-that-the-text-does-not-name
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Cranial Corruption: the kill counts for nobody** (not tested in game). When a ranged headshot leaves an enemy with Cranial Corruption at 30% health or less, its head bursts and it dies, but the kill is given to nobody. Your talents and blessings “on kill” do not start. https://cogmaxxing.github.io/bugs.html#cranial-corruption-the-kill-counts-for-nobody
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/123860
- **Havoc: the resistance to stagger of the high ranks** (not tested in game). From Havoc rank 16, the code makes many enemies harder to stagger, but the game never applies it: their stagger thresholds stay those of the other missions. The other effects of Havoc against stagger are not concerned. https://cogmaxxing.github.io/bugs.html#havoc-the-resistance-to-stagger-of-the-high-ranks
- **Heretical Disruption: no Corruption** (not tested in game). The game: “Take Corruption damage over time.” The code: Players take no Corruption from this modifier. Two modifiers have this name. One should make some enemies tougher, the other should give the Corruption. Neither is switched on. https://cogmaxxing.github.io/bugs.html#heretical-disruption-no-corruption
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Hunting Grounds: no hounds** (not tested in game). The game: “The enemy have let loose a pack of hounds in the area.” The code: Three other modifiers have the name and the text of Hunting Grounds: one sends Snipers, one Poxbursters, one Mutants. None of them adds hounds. https://cogmaxxing.github.io/bugs.html#hunting-grounds-no-hounds
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Maelstrom X-XI-XII-G-H: the text of another mission** (not tested in game). The game: “Players take Corruption Damage over time. Lower frequency of Roaming Enemies. No Hordes. Waves of Specialist Enemies. Players have 20% reduced Ability cooldown.” The code: Of these five effects, the mission holds one: the waves of Specialists. It also holds two that the text does not name: more patrols with elites, and a higher limit of elites and Ogryns among the roaming enemies. https://cogmaxxing.github.io/bugs.html#maelstrom-x-xi-xii-g-h-the-text-of-another-mission
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Maelstrom: three effects that never come** (not tested in game). The game: “Enhanced Blitz. … Players have 20% reduced Ability cooldown. … Nurgle's Blessing (Enemies have a chance to get a buff that makes them tougher).” The code: In the missions that announce them, the two bonuses never reach the players, and the blessing never reaches the enemies. Enhanced Blitz should give 2 more charges of the Blitz, and less Peril on Brain Burst, Brain Rupture and Assail. This was replayed outside the game, with the game's own code: a player gets the two bonuses in 1.12.5, and nothing in 1.13.0 and 1.14.3. https://cogmaxxing.github.io/bugs.html#maelstrom-three-effects-that-never-come
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/128836
- **Mission modifiers: the extra waves are held back** (not tested in game). The extra waves of a mission modifier (Pox Hounds, Scab Snipers, Mutants, Poxbursters) are held back with the normal hordes, although a setting tells them to come anyway. The longer the game holds back its hordes, the fewer waves come. How many are lost in a real mission is not known. https://cogmaxxing.github.io/bugs.html#mission-modifiers-the-extra-waves-are-held-back
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/125882
- **Mortis Trials: the bonus “Calm and Collected”** (not tested in game). This bonus says “Gain 2 Stamina. Increase Damage by 5% per full stamina bar.” It counts the bars that are missing. With full Stamina it gives no damage, and each bar spent gives 5%. https://cogmaxxing.github.io/bugs.html#mortis-trials-the-bonus-calm-and-collected
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Mortis Trials: the bonus “Coulda Swore That Was Empty”** (not tested in game). If you cut a reload to take your melee weapon, this bonus fills the magazine but leaves the reload half done. Your gun comes back with the movement of a reload, and the next reload starts from the middle. https://cogmaxxing.github.io/bugs.html#mortis-trials-the-bonus-coulda-swore-that-was-empty
- **Mortis Trials: the bonus “Grounding Discharge”** (not tested in game). The game: “Shock the closest enemy every 2 seconds.” The code: It shocks an enemy every 10 s. https://cogmaxxing.github.io/bugs.html#mortis-trials-the-bonus-grounding-discharge
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Mortis Trials: the bonus “Wind Up”** (not tested in game). This bonus says “Become uninterruptible while charging your heavy attack.” It does nothing on the Heavy attacks that also block while they charge. A hit that you do not block can still stop them. This concerns every Heavy attack of the Crucis MkI Novitiate Blade, and some of the Hallowed MkIa and MkIIb Novitiate Blade and Shield and of the Branx Mk VI Shock Maul and Suppression Shield. The Slab Shields need no bonus, their Heavy attacks cannot be stopped by a hit. https://cogmaxxing.github.io/bugs.html#mortis-trials-the-bonus-wind-up
- **Mortis Trials: “Coulda Swore That Was Empty” is slow** (not tested in game). The game: “While using a melee weapon your ranged weapon's magazine refills itself with +7% per second.” The code: It refills 7% of the magazine every 5 s, rounded up to a whole round. https://cogmaxxing.github.io/bugs.html#mortis-trials-coulda-swore-that-was-empty-is-slow
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Scabs in the hordes of a Dreg mission** (not tested in game). In a Dreg mission of a high difficulty, two of the big hordes can bring Scab Bruisers, and at some levels Scab Maulers, in place of Dregs. https://cogmaxxing.github.io/bugs.html#scabs-in-the-hordes-of-a-dreg-mission
- **The Final Toll: no more damage** (not tested in game). The game: “Elite enemies fall into rage under 50% HP left, increasing their attack speed, damage caused and rendering them immune to crowd control.” The code: The rage gives 40% more melee attack speed. It gives no damage. A hit of an enraged enemy deals the same damage as before. https://cogmaxxing.github.io/bugs.html#the-final-toll-no-more-damage
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **The Final Toll: one Dreg Vanguard out of ten** (not tested in game). The game: “Elite enemies fall into rage under 50% HP left, increasing their attack speed, damage caused and rendering them immune to crowd control.” The code: One Dreg Vanguard out of ten falls into rage too, and it is not an elite. The Scab Vanguard never does. https://cogmaxxing.github.io/bugs.html#the-final-toll-one-dreg-vanguard-out-of-ten
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/127395

## Other

- **Auric Storm Survivor: 5 missions, not 10** (not tested in game). The game: “Earned by completing 10 consecutive Auric Maelstrom missions without dying.” The code: Five missions are enough. The penance itself says 5, and only the text of its reward says 10. https://cogmaxxing.github.io/bugs.html#auric-storm-survivor-5-missions-not-10
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/125291
- **Blitzes Used, at the end of a mission: not the Boom Bringer** (not tested in game). In the statistics at the end of a mission, Blitzes Used does not count the shots of Boom Bringer. https://cogmaxxing.github.io/bugs.html#blitzes-used-at-the-end-of-a-mission-not-the-boom-bringer
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/126432
- **Curio: Damage Resistance (Poxbursters)** (not tested in game). The game: “+20% Damage Resistance (Poxbursters)” The code: It works only when the Poxburster ends its own jump and explodes by itself. When a player kills it, or staggers it during its jump, the explosion deals its full damage to you. https://cogmaxxing.github.io/bugs.html#curio-damage-resistance-poxbursters
  - Found by FR34K: https://github.com/TheRealFR34K/darktide-build-calculator
- **Disable Non-Forward Jumps and Dodge on Diagonal Forward** (not tested in game). With Disable Non-Forward Jumps and Dodge on Diagonal Forward on, and jump and dodge on the same key, a press while moving diagonally forward jumps instead of dodging. The game says of the first option: “Disables jumping in any direction that isn't forward. With Dodge and Jump on the same input, this guarantees a Dodge when pressing the input with sideways or backwards movement.” And of the second: “When disabled, prevents Dodges being triggered during a diagonal forward input.” https://cogmaxxing.github.io/bugs.html#disable-non-forward-jumps-and-dodge-on-diagonal-forward
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/128604
- **Penance Mind’s Aegis: nothing counts with Bolstered Shield** (not tested in game). With Bolstered Shield, the damage that your Telekine Shield takes does not count for the penance Mind’s Aegis. It counts without this talent, and with Telekine Dome. https://cogmaxxing.github.io/bugs.html#penance-mind-s-aegis-nothing-counts-with-bolstered-shield
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/125279
- **Revives, at the end of a mission: only those by hand** (not tested in game). In the statistics at the end of a mission, Revives counts only the allies that you help up by hand. Those that you raise with Voice of Command (Only In Death Does Duty End), with Chirurgeon’s Tools or with the Medicae Servo-Skull are not in the number. https://cogmaxxing.github.io/bugs.html#revives-at-the-end-of-a-mission-only-those-by-hand
  - Reported on the Fatshark forum: https://forums.fatsharkgames.com/t/126086
- **Stagger build-up** (not tested in game). When a hit does not stagger an enemy, part of its Stagger stays on the enemy for a moment and helps the next hit. The game counts the armor twice in that part: against an armor type that halves your Stagger, only half of what should stay is there. https://cogmaxxing.github.io/bugs.html#stagger-build-up
- **TAB screen: three effects with the name of another talent** (tested in game). The TAB screen gives some effects the name and the text of another talent. While Low Profile is active, it says Hide in Plain Sight. While Pious Cut-Throat is active, it says Invocation of Death. Exploit Weakness can show as Agile Engagement. The effects are the right ones. https://cogmaxxing.github.io/bugs.html#tab-screen-three-effects-with-the-name-of-another-talent

## Where the other bugs are

The bugs of a talent are with the talent, in the file of its class: look for “Not what the game says” and for “bug”.

- Veteran: https://cogmaxxing.github.io/talents-veteran.md
- Zealot: https://cogmaxxing.github.io/talents-zealot.md
- Psyker: https://cogmaxxing.github.io/talents-psyker.md
- Ogryn: https://cogmaxxing.github.io/talents-ogryn.md
- Arbitrator: https://cogmaxxing.github.io/talents-arbitrator.md
- Hive Scum: https://cogmaxxing.github.io/talents-hive-scum.md
- Skitarius: https://cogmaxxing.github.io/talents-skitarius.md
- Sister Novitiate: https://cogmaxxing.github.io/talents-sister-novitiate.md

The bugs of a weapon and of its blessings are in the file of its family, under “Its bugs”: https://cogmaxxing.github.io/weapon-FAMILY.md, for example https://cogmaxxing.github.io/weapon-power-sword.md. The address of each file is in https://cogmaxxing.github.io/weapons.md

More: https://cogmaxxing.github.io/llms.txt (the index). This site is not made or approved by Fatshark.
