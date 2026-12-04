---
title: "WoW Forever notes: Windfury Totem fixes, Vampiric Embrace and a harder UBRS (build 70959)"
seoTitle: "WoW Forever patch notes: Windfury Totem, Vampiric Embrace"
date: 2026-11-17
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Windfury Totem no longer ignores armor and now generates Rage, Vampiric Embrace healing drops to 10%, Upper Blackrock Spire is back to its intended difficulty, and gold from the Blackmaw Hold exploit is being removed."
draft: false
build: "1.60.1.70959"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/11
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/12
  - https://us.forums.blizzard.com/en/wow/t/actions-for-blackmaw-hold-abuse-november-17/2419757/1
  - https://wowforever.wclbox.com/en/buding
---

Build 70959 (November 17) came with the November 16 and 17 hotfixes. The wclbox comparison shows :tip[Vampiric Embrace]{class=priest} (20% to 10%) and the weapon-speed chance in the :tip[Maelstrom Weapon] tooltip; both are in the official notes below.

## Character & Class changes

### General

- Might of Stormwind and Warchief's Blessing now always cancel on death and are no longer applied to non-players.

::class[Druid]

- Fixed ranks of :tip[Wild Growth]{class=druid} not going on cooldown.
- **Balance:** fixed :tip[Genesis] not increasing the damage of the :tip[Pounce] bleed.

::class[Paladin]

- Soulforge Armor (the upgraded dungeon set for tanks) now has Spell Power instead of Strength. Developer note: Paladin tanks lean more on Spell Power as their main stat for dealing damage.

::class[Priest]

- With the November 17 weekly maintenance, :tip[Vampiric Embrace]{class=priest} heals for 10% of the Priest's Shadow damage (was 20%), and the casting Priest receives 100% more healing from it. Developer note: no difference for solo play.
- Dark Inspiration no longer stacks with multiple Shadow Priests in the same party.
- Shadow Priests can now hold a Night Watchman's Torch.

::class[Rogue]

- Poison ranks can no longer go above the maximum rank.
- Fixed Shank on a target without your Combo Points removing your Combo Points on other targets, even without Boot Knife.

::class[Shaman]

- :tip[Windfury Totem] attacks no longer ignore armor and now have an internal cooldown; the extra attacks generate Rage.
- Fixed :tip[Mutilate]{class=rogue} and :tip[Execute] getting an extra attempt to activate Windfury Totem, and Shield Slam, :tip[Shield Bash] and Shieldsworn-empowered :tip[Holy Strike] trying to activate it.
- Fixed :tip[Flurry]{class=shaman} losing stacks when Windfury Totem attacks landed.
- **Enhancement:** fixed :tip[Maelstrom Weapon] benefiting two casts, and Thundering Strikes requiring an equipped weapon for its critical strike chance.

::class[Warrior]

- Fixed the Revered Champion not offering Legacy of Valor to qualified Warriors.
- **Fury:** :tip[Cleave] and :tip[Heroic Strike] now activate :tip[Unbridled Wrath] and Reckless Swings and no longer consume :tip[Flurry]{class=warrior} stacks. Reckless Swings was adjusted for tracking in the Cooldown Manager.

## Profession changes

::profession[Camping]

- The Fishing Rack now gives lures to everyone; Bloated Fish from it drop more often, with adjusted loot tables.
- You can no longer sleep on the Cozy Sleeping Bag while mounted; it can be placed in specific spots like Hunter traps and shows a Resting aura while you are in its area.

::profession[General]{id=general}

- Fixed some Waylaid Crate conversions giving an obsolete turn-in item; affected players can turn these crates in for the intended reward.

::profession[Blacksmithing]

- "The Old Ways" grants the Orcish War Leggings recipe as an item; players who missed or lost it can get a new one from Sumi in the nearby hut after the quest.
- Bronze Mace is now bind-on-equip (was unbound), so it can join the Transmog collection. Craftsman's Writ: Golden Scale Gauntlets points to the right turn-in NPC, and a UI bug with Master Swordsmith, Master Axesmith and Master Hammersmith was fixed.

::profession[Enchanting]

- Formula: Enchant Boots - Speed (reputation reward) is now bind-on-pickup.

::profession[Herbalism]

- Cultivation now works correctly on Mageroyal. Wildflowers for "Her World" are only tracked by Find Herb while you are on the quest.

::profession[Mining]

- Spectral Iron Ore can be tracked and spawns more often. "Step One: Rock" rockpiles are tracked with Find Minerals while on the quest (was Find Treasure).

::profession[Skinning]

- A few creatures that are normally not skinnable can no longer be skinned.

## Important bug fixes

- **Upper Blackrock Spire:** enemy health and damage were far lower than intended; fixed. Developer note: UBRS again needs a full group of diligent players.
- In The Drowned City, Captain Dreadrise is no longer immune to stuns, the Abyssal Bubble can no longer block, dodge or parry, and the rare "Pyromancer" Braxton responds to combat. In Sunken Temple, the Atal'alarion serpent statues no longer get stuck when activated in the wrong order.
- Dying in the Arathi Basin Gold Mine no longer sends you to a graveyard in Riverglades; you can no longer mount in the Warsong Gulch starting rooms; The Battle for Alterac Valley quests require level 58.
- Items: Outrider's Gloves work correctly; the Violet Tragan no longer breaks crowd control; Escape Plan has correct range and damage; Whiteout Staff and Crackling Staff share the same stats (25 Stamina, 25 Intellect, 74 Spell Power from weapon damage).
- Legacy: Reagent Economy no longer randomly stops working.
- Ignore lists now persist after logging out.
- Many quest fixes: higher drop rate for "Blood Red Bandanas", Mathias Shaw can give rogues the letter for "The Manor, Ravenholdt", "Agamaggan's Blood" is no longer a dungeon quest, pylon repairs and the Depleted Crystal Heart in the Shen'dralas quests are shared with the party, and "Water Pouch Bounty" no longer grants XP.

## New features / system changes

- **Blackmaw Hold exploit:** over the weekend a group of non-elite enemies was found dropping full elite loot, and a hotfix closed it. Players who ran the dungeon a few times and benefited naturally did nothing wrong. A couple hundred players worldwide who knowingly farmed only that group got an economy lock on their accounts; the gold earned this way (including from vendored drops) is being removed, and significant abusers are suspended.
