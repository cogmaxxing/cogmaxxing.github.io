# Cogmaxxing: Darktide, Veteran talents and synergies

All files of this site: https://cogmaxxing.github.io/llms.txt

Game version 1.14.3 (15 December 2026). Read in the code, not tested in game. 76 talents.

Which enemies 5 of them stagger, and for how long: https://cogmaxxing.github.io/stagger-veteran.md

“Not what the game says”: the game’s sentence follows, the code does otherwise. Detail: https://cogmaxxing.github.io/bugs.html

“Gives”: the talents that bring something. “Uses”: those that profit from it. Largest synergies first.

“Read in part”: this talent may do more than what is said here.
“Yours without a point”: the class has it from the start. It is not in the tree, so not in the list of the talents.
“Monstrosities”: it includes Pack Masters.

## Main synergies

### Weakspot hits
Marksman's Focus, Tunnel Vision and Exhilarating Takedown act on ranged weakspot kills. Precision Strikes, Marksman, Executioner's Stance, Marksman's Focus, Desperado and the starting Volley Fire raise your weakspot damage.

Uses:
- Precision Strikes: raises your weakspot damage
- Desperado: raises your melee weakspot damage
- Executioner's Stance: raises your ranged weakspot damage, during the stance (read in part)
- Exhilarating Takedown: restores Toughness, after killing at range with a weakspot hit
- Marksman: raises your weakspot damage, after using the ability
- Marksman's Focus: gives Focus, after killing at range with a weakspot hit; each Focus raises your ranged weakspot damage
- Tunnel Vision: restores Stamina, after killing at range with a weakspot hit
- Volley Fire: raises your ranged weakspot damage, during the stance (yours without a point)

### Grenades given back
Demolition Team, Grenadier, Demolition Stockpile and 1 more give grenades back or save them, whichever blitz you have.

Gives:
- Demolition Team: can give 1 grenade back, after you or an ally in coherency kill an Elite or Specialist
- Grenadier: can send a second grenade at no cost, and you carry 1 more
- Demolition Stockpile: gives 1 grenade back at intervals
- Field Improvisation: gives all grenades back, from an Ammo Crate

Uses:
- Smoke Grenade; Krak Grenade; Shredder Frag Grenade: is a grenade

## Common to most classes

### Toughness replenished
10 talents restore your Toughness. Tunnel Vision makes your gains bigger. Born Leader gives your allies a share of them.

Gives. Each one restores your Toughness:
- Out for Blood: after killing an enemy
- Infiltrate; Executioner's Stance: after using the ability (read in part)
- Catch a Breath: while no melee hit reaches you
- Exhilarating Takedown: after killing at range with a weakspot hit
- Voice of Command: after using the ability
- Field Improvisation: from Medi-Packs
- Confirmed Kill: after killing an Elite or Specialist
- On Your Toes: after spending Ranged or Melee Specialist
- Target Down!: after the death of an enemy you tagged

Uses:
- Born Leader: gives your allies a share of your Toughness gains
- Tunnel Vision: makes your Toughness gains bigger, while you hold Focus

### Coherency
10 talents reach your allies in coherency, or count them. Born Leader widens the radius.

Gives:
- Born Leader: widens the coherency radius from 8 m to 12 m

Uses:
- Demolition Team; Survivalist: acts on what your allies in coherency do too
- Close and Kill; Enhanced Target Priority; Born Leader; Fire Team; Duty and Honour; Target Down!; Redirect Fire!: reaches your allies in coherency too
- Close Order Drill: stronger with each ally in coherency

### Cooldown given back
Tactical Awareness gives cooldown back to your combat ability: you can use it more often.

Gives:
- Tactical Awareness: gives cooldown back, after killing a Specialist

Uses:
- Infiltrate; Executioner's Stance: comes back sooner (read in part)
- Voice of Command: comes back sooner

## Talents that exclude each other

You can take only one of Counter-Fire and The Bigger they Are ....

## Combat abilities

### Executioner's Stance
Draws your ranged weapon and starts a 6 s stance (30 s cooldown), which ends at once if you are netted, pounced or grabbed. During the stance: +25% ranged damage, +25% ranged weakspot damage, +100% ranged Impact, and 10% toughness restored per second. Also 38% less spread, 24% less recoil, 60% less sway, and immunity to stuns, slowdowns and suppression. When the stance starts, it outlines specialists at any distance and human-sized elites within 50 m. Killing any specialist or human-sized elite restarts the 6 s, outlined or not. Known bug: in a mission, a kill restarts the stance but outlines no new enemy. The stance can also lock until you die, like Infiltrate.

### Counter-Fire (upgrade of Executioner's Stance)
Executioner's Stance also outlines Scab Shooters, Scab Stalkers and Dreg Stalkers within 50 m. Killing one of them restarts the stance.

### Enhanced Target Priority (upgrade of Executioner's Stance)
Executioner's Stance also outlines enemies for allies in coherency, for 5 s. The 5 s restart each time a kill restarts your stance, but no new enemy is outlined then. Allies see elites within 50 m and specialists at any distance. They never see Ogryns, Monstrosities, Captains or the enemies added by Counter-Fire. Not what the game says: “Executioner's Stance now outlines Elite & Specialist Enemies for Allies in Coherency for 6s.”

### The Bigger they Are ... (upgrade of Executioner's Stance)
Executioner's Stance lasts 9 s instead of 6 s. It also outlines Ogryns, Monstrosities and Captains within 50 m. Killing one of them restarts the stance.

### Infiltrate
Restores all your toughness and makes you invisible for up to 8 s, with +25% movement speed. 40 s cooldown. +30% damage during stealth and for 8 s after it ends. With Overwatch, the damage of two uses adds up, to +60%. Hitting an enemy, shooting, throwing a grenade overhand or helping an ally up ends stealth early. Bleed, Burn, grenade explosions and underhand throws do not, unless a Krak Grenade hits an enemy directly. When stealth ends, enemies within 9 m are suppressed, and the weaker ones staggered. Known bug: if a stun, net or grab hits you just as you press the key, the ability can lock: it looks ready but answers no press until you die.

### Hunter's Resolve (upgrade of Infiltrate)
+50% toughness damage reduction during Infiltrate's stealth and for 10 s after it ends. With Overwatch, the effects of two uses overlap and multiply, for 75%. Not what the game says: “Infiltrate provides +50% Toughness Damage Reduction for 10s on leaving Stealth.”

### Low Profile (upgrade of Infiltrate)
Your threat to enemies is 90% lower during Infiltrate's stealth and for 10 s after it ends. Using Infiltrate again during those 10 s does not extend them.

### Overwatch (upgrade of Infiltrate)
+1 Infiltrate charge. Each charge takes 33% longer to recharge: 53.2 s instead of 40 s.

### Voice of Command
Restores all your toughness and staggers enemies within 9 m, less strongly with distance. An enemy that resists the shout takes a heavy stagger for 2.5 s instead, unless nothing can stagger it. On its own, it gives allies nothing. 40 s cooldown.

### Duty and Honour (upgrade of Voice of Command)
Voice of Command gives you and allies in coherency +75 toughness for 10 s, above the usual maximum. Two uses within 10 s add up.

### Only In Death Does Duty End (upgrade of Voice of Command)
Voice of Command also revives knocked down allies within 9 m. Allies out of coherency or behind a wall count too. They are back up after 1.5 s.

### Close Quarters Killzone (upgrade of Executioner's Stance, Infiltrate or Voice of Command)
+15% damage up to 12.5 m for 10 s after you use your combat ability. The bonus falls with distance, down to nothing at 30 m. With Infiltrate, it holds during the whole stealth, and the 10 s start when it ends. Using the ability again during the 10 s does not extend them. Not what the game says: “+15% Close Damage for 10s on Combat Ability use. When using Infiltrate, this begins on leaving Stealth.”

### Marksman (upgrade of Executioner's Stance, Infiltrate or Voice of Command)
+20% weakspot Strength, melee and ranged, for 10 s after you use your combat ability. With Infiltrate, it holds during the whole stealth, and the 10 s start when it ends. Using the ability again during the 10 s does not extend them. Not what the game says: “On Ability use, for 10s any Weakspot hits gain +20% Strength. When using Infiltrate, this is applied after leaving Stealth.”

### Tactical Awareness (upgrade of Executioner's Stance, Infiltrate or Voice of Command)
Killing a specialist takes 3 s off your combat ability's cooldown, 1 s per second for 3 s. Another specialist killed within the 3 s restarts them and does not add up. Elites do not count.

## Blitz

### Krak Grenade
Replaces the Frag Grenade. You carry 3. In flight, it turns towards a nearby enemy in Carapace armor. It sticks to enemies in Flak, Unyielding or Carapace armor, and explodes 1 s after it lands or sticks. The explosion does full damage within 1.5 m, then less and less up to 5 m. Beyond 1.5 m, it does not damage Carapace armor.

### Shredder Frag Grenade
The Frag Grenade's explosion applies 6 Bleed to each enemy it damages, up to 16 counting other sources. Bleed holds for 1.5 s, refreshed by each new stack, then drops 1 stack every 0.5 s.

### Smoke Grenade
Replaces the Frag Grenade. You carry 3. Leaves a cloud about 5 m in radius for 15 s, which enemies cannot see through. While you are in it, and for 0.5 s after, enemies more than 5 m away cannot see you. An enemy inside the cloud still sees you when you are outside, except Snipers and Rodin Karnak. Captains see through the smoke, except the twins Rodin and Rinda Karnak. Not what the game says: “The cloud blocks line of sight for most enemies and reduces the sight range of enemies inside it.”

### Demolition Stockpile (upgrade of Krak Grenade, Shredder Frag Grenade or Smoke Grenade)
Gives back 1 grenade every 60 s, or every 90 s with the Krak Grenade. The time runs only while a grenade is missing, and starts again after each one given back.

### Grenade Tinkerer (upgrade of Krak Grenade, Shredder Frag Grenade or Smoke Grenade)
Frag Grenade: +25% damage and +25% explosion radius. Krak Grenade: +75% damage. Smoke Grenade: the smoke lasts 30 s instead of 15 s.

### Grenadier (upgrade of Krak Grenade, Shredder Frag Grenade or Smoke Grenade)
You carry 1 more grenade. Each throw has a 20% chance to send a second grenade at no cost.

## Auras

### Close and Kill
+7.5% movement speed for you and allies in coherency. The same aura from two Veterans counts once.

### Fire Team
+7.5% damage for you and allies in coherency. The same aura from two Veterans counts once.

### Survivalist
An elite or specialist kill by you or an ally in coherency restores 0.5% of the maximum ammo reserve to all of you. Once every 5 s, for the whole group. Known bug: the death of any elite or specialist starts the 5 s, even one that restores nothing, like a kill by a player out of your coherency. Fractions of a round are kept for the next gain.

## Keystones

### Focus Target!
You gain 1 Focus Target every 1.5 s, up to 4 stacks. Tagging an enemy puts all your stacks on it and leaves you 1. Each stack makes it take 5% more damage from everyone, and the stacks multiply: +21.6% at 4. The stacks stay on it for 25 s, or until you tag another enemy. Tagging it again restarts the 25 s, and adds only the stacks you hold above those already on it. When it dies, whoever kills it, you go up to 2 stacks if you held 1.

### Focused Fire (upgrade of Focus Target!)
You hold up to 6 Focus Target instead of 4. At 6, the tagged enemy takes 34% more damage.

### Redirect Fire! (upgrade of Focus Target!)
When the enemy you tagged dies, you and allies in coherency gain +2.5% damage for 10 s per Focus Target on it. That is +10% at 4 stacks. It counts whoever kills it, within 25 s of your last tag on it. The stacks of two deaths add up to the same cap, and each new one restarts the 10 s.

### Target Down! (upgrade of Focus Target!)
When the enemy you tagged dies, you and allies in coherency restore 5% toughness and 5% stamina per Focus Target on it. That is 20% at 4 stacks. It counts whoever kills it, within 25 s of your last tag on it.

### Marksman's Focus
Each ranged weakspot kill gives 3 Focus, up to 10. Each Focus gives +7.5% ranged Finesse and +1% reload speed. Finesse is the extra damage of critical and weakspot hits. Focus lasts 5 s, refreshed by each such kill and by any weakspot hit, melee or ranged. After that, it drops 1 stack every 5 s.

### Chink in their Armour (upgrade of Marksman's Focus)
+15% Rending, melee and ranged, while you have 10 Focus or more. The threshold stays at 10 with Long Range Assassin.

### Long Range Assassin (upgrade of Marksman's Focus)
Marksman's Focus goes up to 15 Focus instead of 10.

### Tunnel Vision (upgrade of Marksman's Focus)
Restores 10% stamina per ranged weakspot kill. Each Focus gives +4% toughness replenishment, up to +40%, or +60% with Long Range Assassin. It does not speed up the toughness regeneration in coherency. Not what the game says: “In addition, weakspot kills restore 10% Stamina.”

### Weapons Specialist
Each kill with your melee weapon in hand gives 1 Ranged Specialist, up to 10, spent when you switch to your ranged weapon. Each one gives +2% ranged attack speed and +2% reload speed for 10 s, and +33% ranged critical hit chance until your first shot. A kill with your ranged weapon in hand gives 1 Melee Specialist, spent when you switch to your melee weapon. It gives +15% melee attack speed, +10% dodge speed and +10% dodge distance for 10 s. Both bonuses end when you put the weapon away.

### Always Prepared (upgrade of Weapons Specialist)
Spending Ranged Specialist refills 3.3% of the rounds missing from your clip per stack, rounded up. The rounds come from your reserve.

### Invigorated (upgrade of Weapons Specialist)
Spending Melee Specialist restores 20% stamina. It also makes stamina costs 25% lower for 3 s.

### On Your Toes (upgrade of Weapons Specialist)
Spending Ranged or Melee Specialist restores 20% toughness. Each of the two has its own 3 s cooldown.

## Talents

### Agile Engagement
+25% ranged damage for 6 s after a melee kill, refreshed by each new one. +25% melee damage for 6 s after a ranged kill, refreshed by each new one. Both bonuses can be active together.

### Born Leader
Allies in coherency receive 20% of the toughness you restore. Toughness above your maximum counts too, so they receive it even when you are full. Toughness that another sharing talent gives you is not passed on. +50% coherency radius, from 8 m to 12 m.

### Bring it Down!
+20% damage against Ogryns and Monstrosities. Captains do not count.

### Catch a Breath
Restores 5% toughness per second while no melee hit has reached you for 5 s. A blocked melee hit counts too and restarts the 5 s.

### Close Order Drill
+11% toughness damage reduction per ally in coherency, up to 33% with 3.

### Competitive Urge
Each enemy that dies without you killing it has a 2.5% chance to give you the bonus for 8 s. The bonus is +20% damage, +20% melee Impact and +20% suppression. It does not stack: a new trigger only restarts the 8 s.

### Confirmed Kill
Restores 10% toughness on each elite or specialist kill. Restores a further 20% toughness over the next 10 s. Kills in quick succession add up: each one starts its own 10 s.

### Covering Fire
Each ranged kill restores 15% toughness to one ally and gives them +15% damage for 6 s, refreshed by each new kill. At least one ally must be within 8 m of the enemy killed. Bots count. With several allies around, the one who gets it is not always the closest, and can even be beyond 8 m. Not what the game says: “When you kill an Enemy with a Ranged Attack, Allies within 8 metres of the target Replenish 15% Toughness & receive +15% to all Base Damage for 6s.”

### Covert Operative
+30% damage on ranged Flanking hits: those that reach the enemy from behind. Any angle of its rear half counts.

### Deadshot
While Aiming Down Sights: +25% critical hit chance, 12% less recoil, 19% less spread and 60% less sway. Aiming costs 0.33 stamina per second, plus 0.1 per shot. At 0 stamina the bonuses stop and your aim sways more. It does nothing with Plasma Guns.

### Demolition Team
Each elite or specialist killed by you or an ally in coherency has a 5% chance to give you 1 grenade. Only you receive it, and it is lost if you are already full.

### Desperado
+10% melee critical hit chance. +25% melee Finesse: the extra damage of critical and weakspot hits.

### Duck and Dive
+5% movement speed. Restores 30% stamina when a dodge, a slide or a sprint makes a ranged shot miss you, once every 3 s. Projectiles do not count.

### Exhilarating Takedown
Restores 15% toughness per ranged weakspot kill. Each one also gives +10% toughness damage reduction for 8 s, stacking 3 times, refreshed by each new kill. The stacks multiply: 27.1% at 3. They drop one at a time, every 8 s.

### Exploit Weakness
+20% damage, melee and ranged, for 6 s after a melee critical hit, refreshed by each new one.

### Field Improvisation
Medi-Packs heal twice as fast, from the same reserve. They also restore 1% toughness per second and remove corruption, but never a lost wound. Taking ammo from an Ammo Crate also gives back all grenades, or fewer when Havoc reduces ammo pickups. It works for every player, whoever deployed the item. A second Veteran with this talent adds nothing.

### Fully Loaded
+25% ammo reserve.

### Iron Will
+50% toughness damage reduction while your toughness is above 75%.

### Keep Their Heads Down!
+75% suppression on enemies your shots hit or graze. The suppression spread around a shot, an explosion or a kill is not increased.

### Kill Zone
+15% ranged damage while no melee hit has reached you for 8 s. A blocked melee hit counts too and restarts the 8 s.

### Leave No One Behind
+20% movement speed and stun immunity while an ally who needs help is in front of you, at any distance. In front means within 60 degrees of where you look. You revive, pull up, free and rescue allies 20% faster, at all times. An ally you revive after a knockdown takes 33% less damage for 5 s.

### Lock and Load
+25% clip size.

### Longshot
+10% ranged damage at any distance. Beyond 12.5 m, up to +15% more, reached at 30 m. Half of that extra is already there at 17 m.

### Melee Damage Boost
+15% melee damage.

### One Motion
+50% weapon swap speed.

### Onslaught
Each hit on the enemy you hit just before applies 1 Brittleness for 5 s, stacking 16 times, refreshed by each new stack. Brittleness gives 2.5% Rending per stack to everyone who hits that enemy. The first hit on another enemy applies nothing, and the next ones must land on that enemy. Each swing or shot counts once, on the first enemy it hits and does not kill. Melee and ranged hits both count, and neither a miss nor a pause breaks the streak. Damage over time does not count, and neither do the shots of the Meltagun. Not what the game says: “Continuous hits to a Single Target applies 2.5% Brittleness for 5 seconds to the target. Stacks 16 times.”

### Opening Salvo
+10% ranged critical hit chance while your clip is at least 80% full.

### Out for Blood
Restores 5% toughness per kill, with any attack.

### Precision Strikes
+30% weakspot damage, melee and ranged.

### Reciprocity
+5% critical hit chance for 8 s per attack dodged, stacking 5 times, refreshed by each new dodge. Melee attacks, grabs, leaps and nets count. Most ranged shots do not: only those with a warning that you dodge in time.

### Rending Strikes
+10% Rending on all your attacks.

### Serrated Blade
Each melee hit that deals damage applies 2 Bleed, up to 16 counting other sources. The sawing of a chain weapon does not count. Bleed holds for 1.5 s, refreshed by each new hit, then drops 1 stack every 0.5 s.

### Shock Trooper
Critical shots from lasguns and laspistols use no ammo, even if they miss.

### Skirmisher
Sprinting or sliding gives 1 stack after 0.5 s, then 1 more every second, up to 4. Each stack gives +6.25% damage, for +25% at 4. The stacks last 10 s, refreshed by each new stack, even at 4. They all drop together.

### Superiority Complex
+15% damage against elites.

### Tactical Reload
+25% reload speed if your clip is not empty when the reload starts. It also speeds up loading the special shell of Combat Shotguns, if the clip is not empty. If you interrupt a reload after the magazine is out, the next one starts empty, without the bonus.

### Toughness Boost
+25 toughness.

### Toughness Damage Reduction
+10% toughness damage reduction.

### Trench Fighter Drill
+10% melee attack speed.

### Volley Adept
+30% reload speed after an elite or specialist kill, until your next reload ends. Several kills before that reload do not add up. A kill during a reload, before the clip fills, wastes the bonus, unless you reload shell by shell.

### Withering Fire
+50% ranged Cleave. It applies to damage, not to Impact.
