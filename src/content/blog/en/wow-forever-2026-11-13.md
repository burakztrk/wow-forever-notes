---
title: "WoW Forever notes: stun diminishing returns, Wild Growth and a new dungeon XP rule (build 70938)"
seoTitle: "WoW Forever patch notes: stun DR, Wild Growth, dungeon XP"
date: 2026-11-13
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Diminishing returns on creature stuns work again, Wild Growth's healing coefficient doubles, and trivial enemies give no XP when a high-level player is grouped (relaxed to a 12-level gap on November 14)."
draft: false
build: "1.60.1.70938"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/10
  - https://us.forums.blizzard.com/en/wow/t/player-level-dungeon-xp-adjustment-november-14/2416343/1
  - https://us.forums.blizzard.com/en/wow/t/lost-training-purchase-refunds-november-13/2415068/1
  - https://wowforever.wclbox.com/en/buding
---

wclbox shows no class or race differences for build 70938 (November 13). The changes come from the November 13 hotfixes and the November 14 dungeon XP fix.

## Character & Class changes

### General

- Fixed players having no diminishing returns against creature stuns, and none when using stuns on creatures.

::class[Druid]

- **Restoration:** :tip[Wild Growth]{class=druid} can no longer be cast while moving; its spell healing coefficient is 6.6% (was 3.3%).

::class[Mage]

- :tip[Frost Nova] is now correctly broken by damage from procs and from :tip[Blizzard]{class=mage}.

::class[Paladin]

- Judgement of Command now activates on-hit effects and counts as a melee attack. Developer note: all other Judgements stay Ranged attacks; Command was the only Judgement that counted as melee.

::class[Priest]

- The Legacy perk The Quick and the Dead now correctly reduces the Mana cost of :tip[Divine Spirit].

::class[Shaman]

- :tip[Windfury Totem] is now activated by all melee abilities, even ones that do not use your main-hand weapon. Developer note: the off-hand strike of abilities like :tip[Whirlwind] or :tip[Mutilate]{class=rogue} cannot activate Windfury; their main-hand strike still can.

::class[Warlock]

- :tip[Siphon Life] Rank 1 can no longer be cast while silenced.

::class[Warrior]

- Fixed :tip[Berserker Rage] not removing Sap.

## Important bug fixes

- In The Deadmines, Sneed now ejects properly if Sneed's Shredder is stunned at 0% health. Defeating Balnazzar in Stratholme counts toward the Master Spelunker Legacy challenge.
- Fixed enemies in Eastern Plaguelands and Stratholme sometimes aggroing unexpectedly, especially on resurrection.
- Item fixes: Gloves of Holy Might only activate from harmful spells and abilities that deal damage; the Glimmering Mithril Insignia no longer requires Mail; Taran Icebreaker behaves as a two-handed Mace; Darkspear signet rings have Mp5 matching their Alliance counterparts; Everstaring Abomination Eye, The Bad Hat and Souvenir Sea Shell have corrected stats.
- Blessed Band of Light lost its Hit stat, and Channeler's Ring has Spell Power instead of Spirit. Until raids open, owners of a Blessed Band of Light can swap it for a Channeler's Ring at the top of Pix Xizzix's vendor list (not reversible).
- Pix Xizzix's weekly dungeon quests are now removed from the quest log at the weekly reset, and many quest items now drop for everyone in the party (Deadwood Key, Drop of Stolen Life, Ring of the Fallen Soldier, Blackthorne Intelligence and others).
- Fixed action bar settings resetting on every logout for players with Secondary Talents.

## New features / system changes

- **Dungeon XP rule:** enemies that are trivial to one party member now give zero XP to the whole party. On November 14 the rule was relaxed: XP is only removed when the high-level player is more than 12 levels above the enemies (instances already in progress at the time were not affected).
- Non-boss enemies in The Drowned City respawn after 2 hours (was 1 hour).
- Spawn tuning in several zones: Techbot in Gnomeregan respawns faster; Lesser Rock Elementals in Badlands and tigers, panthers and raptors in Stranglethorn Vale appear more often; Quillboar and Venture Co. in the Mulgore starting area spawn less and are less aggressive. Nethergarde Keep guards no longer drop loot.
- On Zephras Isle, Nyalah Brightfire in Valanaar sells a wider range of cooking supplies.
- Stranglethorn Fishing Extravaganza: many more players per ruleset can win; more performance fixes are coming in the following weeks.
- Training purchases lost during the server issues on November 9 between 1:17 and 2:17 p.m. PST were refunded by in-game mail.
