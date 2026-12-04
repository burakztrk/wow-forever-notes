---
title: "WoW Forever notes: Balance Druid talents and Alterac Valley rewards reworked (build 71139)"
seoTitle: "WoW Forever patch notes: Balance Druid and Alterac Valley"
date: 2026-11-25
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Balance Druid swaps Moonfury for Dreamstate, Improved Starfire drops to 2 points and Moonkin Form deals 10% more damage. In Alterac Valley rushing the General pays less and reputation comes from objectives; Rogue poisons are temporarily bind-on-pickup."
draft: false
build: "1.60.1.71139"
sources:
  - https://us.forums.blizzard.com/en/wow/t/balance-druid-adjustments-november-25/2429007/1
  - https://us.forums.blizzard.com/en/wow/t/alterac-valley-adjustments-november-25/2429074/1
  - https://us.forums.blizzard.com/en/wow/t/alterac-valley-adjustments-november-25/2429074/567
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/16
  - https://wowforever.wclbox.com/en/buding
---

Build 71139 (November 25) is the newest build so far. The same day brought Balance Druid talent changes, Alterac Valley adjustments and the November 25 hotfix list. The December 1 and 3 hotfixes are in a separate post.

## Character & Class changes

::class[Druid]

- :tip[Hurricane] now lands its final hit correctly.
- **Balance:**
  - Improved Wrath is renamed Starlight Wrath and also reduces :tip[Starfire]'s cast time by 0.1/0.2/0.3/0.4/0.5 seconds.
  - Improved Moonfire is renamed Moon and Stars and also gives :tip[Starfire] a 50/100% chance not to lose cast time when the Druid takes damage.
  - :tip[Improved Starfire] is now a 2-point talent (was 5) with an 8/15% chance at 1/2 points. Druids with 3 or more points in it had all their talent points reset.
  - Eclipse now also increases :tip[Wrath]'s critical strike chance by 7/13/20% at all times.
  - Moonfury is removed and replaced by Dreamstate: when the Druid casts Innervate on someone else, they also get 20/40/60/80/100% of its benefit.
  - :tip[Moonkin Form]{class=druid} now also increases Arcane and Nature damage by 10% while in the form.
  - Fixed :tip[Genesis] not increasing :tip[Hurricane] damage or :tip[Tranquility] healing.
  - Blizzard's aim: fewer points needed to make :tip[Starfire] viable, less reliance on Nature's Focus in Restoration, better flow through :tip[Wrath]'s higher critical strike chance, and a damage boost for :tip[Moonkin Form]{class=druid}. Balance Druids should have more points free for optional utility talents.

::class[Hunter]

- Fixed pets having 0% critical strike chance on melee basic attacks.
- **Beast Mastery:** Summoned Hawks attack the target they are summoned on even when the pet is set to Passive, and attack your current target if they have none; they can be dismissed with Dismiss Pet or by right-clicking their icon under the portrait. Fixed Hawks having about 5% less critical strike chance than intended.

::class[Paladin]

- Fixed Judgements on enemies not refreshing from attacks once below 20 seconds, and :tip[Exorcism] can critically strike.
- **Holy:** Oath of Light lasts 60 minutes.
- Forsaken Paladins get Journeyman Riding from "Justice and Retribution", Dwarf and Human Paladins from "Judgment and Redemption". Those who already finished can learn it for free from Danitha Morr (Bandarion Keep) or Lord Grayson Shadowbreaker (Stormwind Cathedral).

::class[Rogue]

- All Rogue poisons and Blinding Powder are temporarily bind-on-pickup while a bug is fixed.
- Fixed Poised not being removed when the Rogue casts Sap or Distract in Stealth.

::class[Shaman]

- Fixed :tip[Chain Lightning] not consuming Clearcasting when the Shaman had both Clearcasting and 5 stacks of :tip[Maelstrom Weapon].

::class[Warlock]

- Fixed pets having 0% critical strike chance on melee basic attacks; Succubus and Incubus had 5% more critical strike chance than intended, now fixed.
- All Warlocks get Journeyman Riding from "Dreadsteed of Xoroth". Those who already finished can learn it for free from Zevrost (Cleft of Shadow, Orgrimmar) or Ursula Deline (Slaughtered Lamb, Stormwind).

::class[Warrior]

- **Arms:** the Weaponmaster talent reapplies after dying in Battlegrounds.

## Profession changes

::profession[Enchanting]

- The Revelation weapon enchant rolls its proc chance once per wave instead of for every target hit by an area spell, and no longer affects the entire duration of channeled spells.

## Important bug fixes

- In Blackfathom Deeps the Altar of the Deeps becomes usable again after 3 seconds and grants the Blessing of Blackfathom correctly; in The Temple of Atal'Hakkar the Avatar of Hakkar no longer fails to spawn.
- Magram Village centaurs in Desolace respawn faster; the Lost Knight in Duskwood no longer spawns inside a tree; Clubtoe in Riverglades no longer flags players for PvP.
- Items: Totem of the Storm is renamed Totem of the Maelstrom; the Blackblade of Shahram's haste buff only applies to its wielder; Libram of Law affects Judgement of Command; Chained Essence of Eranikus no longer goes through immunities; Blackhand's Breadth can no longer be resisted; the Night Watchman's Torch can be used while mounted or casting again; Unerring Purpose sells for more than 2 copper.
- Legacy: PvP Legacy achievements give credit after Exalted; Lord Valthalak Laid to Rest gives Legacy credit; Reinforce correctly reduces durability loss by 8/16/24/32/40%; The Quick and the Dead makes :tip[Shadowform]{class=priest}, :tip[Moonkin Form]{class=druid}, :tip[Travel Form] and :tip[Trueshot Aura]{class=hunter} free.
- Quest fixes: Encrypted Twilight Texts drop again in Silithus (the repeatable Cenarion Circle quest is intentionally unavailable; "Still Believing" gives a chance at recipes through a later mail); the Horde "Saving the Best for Last" can be completed; the Scarlet Illusion from "Scarlet Subterfuge" lasts an hour (was 30 minutes).

## New features / system changes

- **Alterac Valley:** players were often finishing the battleground by rushing the General without taking objectives; Blizzard wants the focus on objectives. Honor should stay about the same, with more reputation per match.
  - Reputation and Honor for killing the enemy General are significantly lower; reputation from Towers, Graveyards and Mines is higher, and their Honor slightly higher.
  - Reputation from enemy NPCs and Lieutenants is higher. The "long match" bonus reputation threshold drops to 20 minutes (60 in Era and before), so holding Graveyards and Mines at the end of long matches gives much more reputation.
  - All enemy creatures in Alterac Valley have more health and damage. Warmasters/Marshals leash if they leave their rooms and aggro from further away.
  - Generals and Warmasters/Marshals are stronger while objectives stand: a 20-minute buff starting at 4 stacks, with each objective taken removing one. Generals deal more damage, defend better and have better stealth detection.
  - Storm Crystals and other lootable AV quest items are no longer mailed if left unlooted.
- Gnomes, Humans, Night Elves and Dwarves can no longer go to war with the Kirin Tor, and Dwarves can no longer go to war with the Wildhammer Clan.
