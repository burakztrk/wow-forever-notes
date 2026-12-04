---
title: "WoW Forever notes: Enhancement and Wrack reworked, gold for 48+ quests (build 70888)"
seoTitle: "WoW Forever patch notes: Enhancement, Wrack and quest gold"
date: 2026-11-10
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Enhancement Shaman's Stormstrike, Mental Dexterity and Maelstrom Weapon shift toward Windfury; Affliction's Wrack now speeds up DoTs; quests of level 48+ give gold, and PvP faction balance gets stricter."
draft: false
build: "1.60.1.70888"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/5
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/6
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/8
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/9
  - https://us.forums.blizzard.com/en/wow/t/pvp-faction-balance-updates-november-10/2408781/1
  - https://us.forums.blizzard.com/en/wow/t/gold-at-60-for-quests/2405161/165
  - https://us.forums.blizzard.com/en/wow/t/the-majority-wants-increased-dungeon-xp/2406555/254
  - https://us.forums.blizzard.com/en/wow/t/buggedmissing-shaman-totems-since-mondays-server-chaos/2409772/2
  - https://wowforever.wclbox.com/en/buding
---

Build 70888 (November 10) came with the November 9, 10 and 11 hotfixes. The class tuning announced on November 5 is here: Hunter pets, Warlock pets, Affliction's :tip[Wrack]{class=warlock} and Enhancement Shaman. Because of a deployment delay, the Enhancement changes went live on November 12 at 10:45 a.m. PST.

## Character & Class changes

::class[Druid]

- The Cooldown Manager no longer shows Berserk and shows :tip[Lacerate]{class=druid} when learned. Idol of Ferocity no longer lists Mangle as a discounted ability.
- Fixed :tip[Omen of Clarity] not activating after swapping specializations.
- **Feral:**
  - Feral Charge (Cat) puts the Druid in combat right away; Natural Instinct applies correctly to :tip[Lacerate]{class=druid} and :tip[Pounce]; the :tip[Pounce] stun debuff shows on the enemy.
  - :tip[Rend and Tear] now works on the :tip[Pounce] bleed.
- **Restoration:** :tip[Nature's Swiftness]{class=druid} now also makes :tip[Wild Growth]{class=druid} instant.

::class[Hunter]

- Pets wrongly had 150% of their normal health; this is corrected to 115%.
- :tip[Arcane Shot] costs 11% of base Mana at all ranks. Developer note: the cost rises gradually with level; it is nearly the same at levels 6 and 60 and slightly lower in between.
- Fixed Hunters sometimes pulling enemies from very far away just by targeting them; Vulgara the Insatiable and the Shrieklings of Zephras belong to the correct pet families.
- :tip[Volley] no longer activates procs and stops channeling when the Hunter moves.
- **Beast Mastery:** Summon Hawk also costs 11% of base Mana, and the Hawk pet's melee damage is up about 80%.

::class[Mage]

- :tip[Flamestrike] ground ticks no longer consume Clearcasting.
- :tip[Arcane Concentration]'s activation chance is now split across the cast and every bolt (it was 10% on the cast and on each bolt).

::class[Paladin]

- Judgement now counts as a Ranged Attack: it no longer counts as a melee attack for item and effect procs and uses the Paladin's ranged hit chance.
- Fixed :tip[Consecration] losing its increased damage if targets inside it had despawned earlier. The Cooldown Manager shows Seals correctly, and Redoubt can be tracked.
- **Retribution:** with the fix to Windfury Totem activating from :tip[Holy Strike], Unsealed Fury no longer generates echoes from Windfury Totem attacks.

::class[Priest]

- :tip[Fear Ward] no longer breaks :tip[Shadowform]{class=priest}, and :tip[Power Infusion] persists correctly on allies.
- Fixed the Revelation enchant activating from :tip[Vampiric Embrace]{class=priest} healing.
- **Holy:** :tip[Holy Nova] is now unlearned correctly when you untalent it, and the Twilight Focus talent works in :tip[Shadowform]{class=priest}.

::class[Shaman]

- Weapon imbues and weapon totems can now be used together; for example :tip[Windfury Weapon] and :tip[Windfury Totem] both work, and attacks can activate both.
- :tip[Maelstrom Weapon] can be tracked in the Cooldown Manager. Lightning Mastery has a new visual, :tip[Lightning Overload] deals the correct damage for :tip[Lightning Bolt], and :tip[Flametongue Totem] Rank 2 works again.
- **Enhancement:**
  - :tip[Stormstrike]{class=shaman} deals 100% weapon damage (was 150%) with an 8 second cooldown (was 6).
  - :tip[Mental Dexterity] converts 33/66/100% of Intellect to attack power (was 50/100/150%).
  - :tip[Maelstrom Weapon] gives 20% less cast time and Mana cost per stack at every rank (was 4/8/12/16/20%). It activates 6/7/8/9/10 times per minute, rising with rank (was 20 per minute at any rank). Its tooltip now shows the chance per swing for your main-hand speed (60% with 5 points and a 3.6 speed weapon, 33% with a 2.0 speed weapon).
  - Developer note: beta changes pushed Enhancement too far toward Spell Power and Intellect gear and away from Windfury. Blizzard wanted to fix this before contested raid items are handed out; most of these changes undo the beta adjustments aimed at Enhancement.

::class[Warlock]

- Imp Firebolt base damage increased for the first 4 ranks; Imp, Voidwalker, Incubus and Succubus base health increased by about 15%. The Succubus whip sound no longer plays too often.
- Completing "Summon Felsteed" grants the right riding skill; players who finished it earlier get apprentice riding by summoning the Felsteed once. :tip[Incinerate]{class=warlock} is no longer available to non-Destruction specializations.
- **Affliction:**
  - :tip[Wrack]{class=warlock} damage reduced by 30%, and it no longer increases the damage of your periodic effects on the target. Instead, while channeling, :tip[Siphon Life], :tip[Corruption] and :tip[Bane of Agony] tick 100% faster.
  - Developer note: Wrack speeds up how often DoTs tick, not how long they last; :tip[Bane of Agony] still lasts 24 seconds but ticks twice as often during Wrack. The skipped time is kept after the channel ends; under the old design, stopping just before a tick gave no benefit.
  - Soul Siphon increases :tip[Drain Life], :tip[Drain Soul] and :tip[Wrack]{class=warlock} by 4/8/12% for each of your :tip[Corruption], :tip[Siphon Life] and :tip[Bane of Agony] on the target, up to 36% (it used to count any Affliction spell).
- **Destruction:** Bane of Havoc now triggers the global cooldown.

::class[Warrior]

- :tip[Thunder Clap] now only shows its cooldown in the Cooldown Manager.
- **Arms:** :tip[Sweeping Strikes] no longer loses charges when no second target is hit.

## Race changes

::race[Gnome]

- Confounding Flash can now be used in :tip[Shadowform]{class=priest}.

::race[Tauren]

- Cultivation now only goes on cooldown once the cast completes.

## Profession changes

::profession[General]{id=general}

- Fixed Waylaid Crates and Craftsman's Writs not dropping inside dungeons.
- Vendor prices were lowered for some bind-on-pickup armor from Leatherworking, Tailoring and Blacksmithing that players are meant to craft once for themselves.

::profession[Alchemy]

- Minor Arcane Elixir sells for 5 copper (was 25). "Recipe: Elixir of Greater Firepower" is renamed "Recipe: Elixir of Holy Power", and the elixir's aura is called Holy Power.

::profession[Blacksmithing]

- Coarse Grinding Stone gives skill-ups up to 90 (was 75).

::profession[Cooking]

- Placing a Journeyman Campfire Kit needs Cooking 90 (was 140), matching the recipe.

::profession[Enchanting]

- Arcane Salvager is now crafted with the Runed Golden Rod (was Runed Truesilver Rod) and applies its disenchanting bonus correctly to lower-level enchanters.
- Enchant Boots - Lesser Spirit and Enchant Bracer - Lesser Spirit now give Spirit as stated (was Resist All).

::profession[Engineering]

- Iron Grenade vendor price is 1 silver 25 copper (was 5 silver).
- Swiftstrike Shot and Swiftfeather Arrow are no longer bind-on-pickup. They arrive when raids unlock; Blizzard announced it early because it may affect profession choice.

::profession[Fishing]

- Fixed a condition mismatch that sometimes kept Fishing Racks from giving lures to eligible players. Blizzard is aware of other Fishing Rack issues, such as "There is no loot" errors.

::profession[Tailoring]

- Bags that were smaller than intended were fixed:
  - Red Mageweave Bag: 5 Bolts of Mageweave (was 4), 14 slots.
  - Green Silk Pack: 5 Bolts of Silk (was 4), 12 slots. Black Silk Pack: 6 Bolts of Silk (was 5), 12 slots.
  - Green Woolen Bag and Red Woolen Bag: 5 Bolts of Woolen Cloth (was 4), 10 slots.

## Important bug fixes

- **Dungeons:** Zarla Ober in Alcaz Prison drops loot; players can release after dying in Blackfathom Deeps; the Blackrock Depths throne room doors open after a wipe on Emperor Thaurissan and Heart of the Mountain can be looted more than once; creatures in The Drowned City did about 30% more damage than intended, now fixed; the Deathless Marrow encounter is easier (creature health 25% lower, Fireball 25% and Charge 50% less damage, Shield Slam about half as often); Vitrix, Snowtalon and Cinder in The Shaper's Terrace drop correct loot; mounting inside Stratholme is no longer possible.
- **Items:** the Pouch of Violet Dust now gives the extra hour of Camp Benefits as intended; Berdun's Trusty Rifle has no random stats and is not bind-on-equip; Nifty Stopwatch no longer shares a cooldown with Dash, Blink, Sprint and other movement abilities; Gloves of Holy Might and Bloody Claws of Attack (+1 Fist/Unarmed) work correctly; Earthen Silk Slippers no longer give too much spell damage; Sparklance Wand deals Arcane damage (was Nature); Rage of the Storm has 16 Strength (was 16 Intellect) and 3.6 speed (was 3.2).
- **Riverglades:** the Twilight Enforcer's "Smash" and Executioner Morg deal less damage; the Twilight Forgemaster's "Mark of Flames" raises damage by 50 (was 1000).
- An invisible wall blocking the roof of the Alliance base in Warsong Gulch was removed.
- Fixed players being sent to the wrong graveyard and Pyrewood Village's residents not spawning around dawn and dusk; the Camp Taurajo to Thunder Bluff flight no longer passes through objects.
- Many quest fixes: party-shared quest items ("The Monster Surfaces", "Croaky's Head", "Elmpaw's Head"), "Jom-jom's Escape", "Unwelcome Guests", "Fetch 'n' Fletch", the "Call of Water" chain, "Helping Hands", "Rescue OOX-22/FE!" and "Feathers in Flight".
- Shaman totems lost in Monday's server crash were restored to bags (make bag space and log back in).

## New features / system changes

- **Quest gold:** most quests of level 48 and higher now also reward gold. WoW Forever has no XP-to-gold conversion at level 60, and Blizzard does not want players to hoard quests until 60. Quests that already give valuable items, repeatable quests and very easy quests are not included.
- **Dungeon XP:** the November 8 hotfix raised dungeon kill XP from 40% to 60% of the Classic Era values; Blizzard says it is working well.
- **PvP faction balance:** character creation now looks at the overall faction balance of each region's PvP rulesets. The most extreme case is about 55/45, and the goal is to get closer to 50/50. In the short term it gets harder to create characters on the larger faction (currently Horde on North American PvP and Alliance on EU Roleplay-PvP). Blizzard also said trial accounts had no effect on the balance.
- The player population was lowered in congested zones, with a bigger change on the PvP ruleset.
- Innkeepers give better answers to "Tell me about the dungeons I can explore". Shatterspear Trolls no longer give XP.
- All racial vendor mounts are now bind-on-pickup.
- The Item Restoration service was disabled while a critical bug is investigated.
- Auction House changes were taken out of the hotfix list; they go live with the November 17 weekly maintenance.
