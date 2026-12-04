---
title: "WoW Forever notes: 15 health per Stamina, 25% stronger food and potions, raids on December 9 (build 71139)"
seoTitle: "WoW Forever patch notes: 15 health per Stamina, raids Dec 9"
date: 2026-12-04
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Stamina gives 15 health per point, food, potions and bandages restore 25% more, and outdoor enemies hit 20% harder. Barrow Deeps, Hyjal Summit and Onyxia's Lair open on December 9."
draft: false
build: "1.60.1.71139"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/17
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/18
  - https://us.forums.blizzard.com/en/wow/t/world-of-warcraft-forever-raids-go-live-december-9/2437911/1
  - https://wowforever.wclbox.com/en/buding
---

There is no new build; the newest is still 71139 (November 25). This post collects the December 1 and 3 hotfixes and the raid opening date. The December 1 health and damage changes are the broadest tuning since launch.

## Character & Class changes

### General

- Each point of Stamina above 20 gives 15 health (was 10).
- Health from bandages, food and healing potions (including rejuvenation and discolored potions) is up 25%, and Mana from drinks is up 25%.
- Developer note: a typical leveling character gains about 25% health, depending on class and gear; typical level 60 players in dungeon or Honor gear gain about 35%. To balance it, Blizzard raised the damage of outdoor and high-level dungeon enemies (below). In PvP the goal is to reduce how quickly burst damage kills; more PvP changes are expected.
- Fixed Dire Maul Tribute buffs persisting through death.

::class[Druid]

- :tip[Demoralizing Roar] now taps targets to the Druid when cast.
- **Feral:** fixed Feral Charge (Cat) breaking :tip[Prowl]{class=druid} when the result was "No Path Available" or "No Line of Sight".

::class[Mage]

- Fixed Frostfire Bolt getting twice the normal benefit from :tip[Arcane Blast]{class=mage} stacks.
- Fixed :tip[Blizzard]{class=mage} still rolling for Clearcasting at lower ranks and rolling twice at max rank.
- **Fire:** fixed a second back-to-back :tip[Pyroblast] still benefiting from your active Heating Up stacks minus 1.
- **Frost:** :tip[Fingers of Frost] now rolls once per wave of :tip[Blizzard]{class=mage} instead of once for every target hit. Developer note: it is still very likely to activate during a full Blizzard channel, but this stops proc spamming while channeling.
- **PvP:** Frigid Power is now Magic and can be dispelled.

::class[Paladin]

- **Retribution:**
  - :tip[Eye for an Eye] now damages the target that struck the Paladin, not the Paladin's current target; it also no longer deals damage when a heal over time critically heals the Paladin.
  - Fixed :tip[Sanctified Judgement] restoring more Mana than intended with Benediction talented.

::class[Priest]

- Fixed Soulstone not triggering for a Priest with :tip[Spirit of Redemption]; Soulstone resurrection is available after Spirit of Redemption ends.
- :tip[Shadow Focus] now also increases the chance that :tip[Mana Burn] lands.

::class[Rogue]

- Fixed the Hack and Slash talent not reapplying after resurrecting in a battleground.
- :tip[Sap] no longer has a chance to raise your weapon skill. Developer note: in WoW Forever Sap does not break stealth the way it does in Classic Era.
- **Assassination:** fixed :tip[Relentless Strikes] acting as if it were always 5/5.
- **Subtlety:** fixed Shank's cooldown not being reset by :tip[Preparation].

::class[Shaman]

- Fixed :tip[Windfury Totem] not granting its attack power increase on the attack.

::class[Warlock]

- Fixed the Succubus and Incubus spell critical strike chance.
- **Affliction:** fixed :tip[Wrack]{class=warlock} being pushed to action bars every time it was learned or specializations changed.
- **Demonology:** fixed the :tip[Demonic Sacrifice] buff being lost on login with a pet from Demonic Pact active. Fixed Demonic Aegis making :tip[Demon Skin] and :tip[Demon Armor]{class=warlock} fall off when entering and leaving instances.
- **Destruction:** fixed Bane of Havoc stopping when you changed its target while the first target lived, or when the original target despawned.

## Race changes

::race[Undead]

- :tip[Touch of the Grave] can no longer activate on targets under breakable crowd control or roots, such as :tip[Frost Nova].

## Profession changes

::profession[Cooking]

- Pincer Bites and Skywall Souffle now need Mild Spices instead of Simple Flour, and Skywall Souffle needs only one Small Egg.

::profession[Engineering]

- The SAF-T Tabs and SAF-T Copper Bomb patterns now correctly require Linen Cloth (was a Linen Cloak by mistake).

::profession[Fishing]

- In the Stranglethorn Fishing Extravaganza, Tastyfish schools keep spawning for the rest of the event after all winners are declared.

## Important bug fixes

- **Dungeons:** Blackmaw and Legashi creatures outside Blackmaw Hold leash at a reasonable distance; the Sewer Grate lever into City of Dalaran no longer stays inactive for long periods; Immol'thar and Tsu'zee in Dire Maul, Rattlegore in Scholomance, and Timmy the Cruel and Ramstein the Gorger in Stratholme respawn on reset; the Muculet Rot effect in Excavation Site: Wetlands is reduced.
- **Stratholme:** Baron Rivendare opens the outer portcullis on death or reset; the inner gates open and close properly as the Baron enters and leaves combat; loot from Jarien and Sothos goes to the party instead of the player who opened the chest.
- **Items:** the Magician's Cord bought with Undermine Reals is available to priests and warlocks; Don Rodrigo's Band is no longer class restricted and cannot be worn together with Don Julio's Band; the Plated Armorfish's Armor is no longer multiplied by :tip[Bear Form] and :tip[Dire Bear Form]; some bleed effects on items like the Barman Shanker no longer partly interact with armor; the Discombobulator Ray dismounts targets.
- The Blackthorne's Ward cast by Blackthorne Cultists on the Summit of Eternity can no longer be purged by ordinary dispels and now reduces damage taken correctly; Executor Asharell no longer despawns right after being slain; Furze can no longer be attacked (he has a quest for those Friendly with Timbermaw Hold).
- Quest fixes: the Model 4711-FTZ Power Source is cleaned out of bags after "Tanaris Field Sampling"; spying on Jaina in "The Return of the King?" no longer fails; "A Crumpled-Up Note" no longer drops for Horde players in Blackrock Depths.

## New features / system changes

- **Raids:** Barrow Deeps, Hyjal Summit and Onyxia's Lair unlock in all regions on December 9 at 3:00 p.m. PST (December 10, 02:00 in Turkey). Entering Onyxia's Lair requires the Drakefire Amulet.
- **Enemy damage:** all outdoor world enemies deal 20% more damage, and enemies in high-level (50+) dungeons deal 10% more. Lower-level dungeons are unchanged.
- In Stormwind, a Crier announces that Alliance heroes have slain Rend Blackhand, as Major Mattingly prepares to deliver news about a certain black dragon's demise.
