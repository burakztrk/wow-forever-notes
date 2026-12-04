---
title: "WoW Forever notları: Windfury Totem düzeltmeleri, Vampiric Embrace ve zorlaşan UBRS (build 70959)"
seoTitle: "WoW Forever yama notları: Windfury Totem, Vampiric Embrace"
date: 2026-11-17
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Windfury Totem artık zırhı yok saymıyor ve Rage üretiyor, Vampiric Embrace iyileştirmesi %10'a indi, Upper Blackrock Spire eski zorluğuna döndü ve Blackmaw Hold istismarcılarının altını siliniyor."
draft: false
build: "1.60.1.70959"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/11
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/12
  - https://us.forums.blizzard.com/en/wow/t/actions-for-blackmaw-hold-abuse-november-17/2419757/1
  - https://wowforever.wclbox.com/en/buding
---

Build 70959 (17 Kasım) ile 16 ve 17 Kasım hotfix'leri geldi. wclbox karşılaştırması :tip[Vampiric Embrace]{class=priest} (%20'den %10'a) ve :tip[Maelstrom Weapon] tooltip'indeki silah hızına bağlı şansı gösteriyor; ikisi de aşağıdaki resmi notlarda var.

## Karakter & Sınıf değişiklikleri

### Genel

- Might of Stormwind ve Warchief's Blessing ölünce her zaman doğru şekilde kalkıyor ve artık oyuncu olmayanlara uygulanmıyor.

::class[Druid]

- :tip[Wild Growth]{class=druid} rank'lerinin bekleme süresine girmemesi düzeltildi.
- **Balance:** :tip[Genesis]'in :tip[Pounce] kanamasının hasarını artırmaması düzeltildi.

::class[Paladin]

- Soulforge Armor (tank'lar için yükseltilmiş dungeon seti) artık Strength yerine Spell Power veriyor. Geliştirici notu: Paladin tank'larında hasar için ana stat olarak Spell Power'a daha çok yaslanılıyor.

::class[Priest]

- 17 Kasım haftalık bakımıyla :tip[Vampiric Embrace]{class=priest} iyileştirmesi Priest'in Shadow hasarının %10'u (önceden %20); büyüyü atan Priest bu etkiden %100 daha fazla iyileşme alıyor. Geliştirici notu: solo oyunda fark yok.
- Aynı gruptaki birden fazla Shadow Priest'in Dark Inspiration'ı üst üste binmiyor.
- Shadow Priest'ler artık Night Watchman's Torch tutabiliyor.

::class[Rogue]

- Poison rank'leri artık maksimum rank'in üzerine çıkamıyor.
- Combo Point'lerin olmadığı bir hedefe Shank atınca, Boot Knife alınmamış olsa bile diğer hedeflerdeki Combo Point'lerin silinmesi düzeltildi.

::class[Shaman]

- :tip[Windfury Totem] saldırıları artık zırhı yok saymıyor ve internal cooldown'a sahip; ek saldırılar Rage üretiyor.
- :tip[Mutilate]{class=rogue} ve :tip[Execute]'un Windfury Totem için ek tetiklenme denemesi, Shield Slam, :tip[Shield Bash] ve Shieldsworn ile güçlenen :tip[Holy Strike]'ların Windfury Totem tetiklemeye çalışması düzeltildi.
- Windfury Totem saldırıları vurunca :tip[Flurry]{class=shaman} stack'lerinin yanlışlıkla düşmesi düzeltildi.
- **Enhancement:** :tip[Maelstrom Weapon]'ın iki büyüye birden fayda sağlaması ve Thundering Strikes'ın kritik şansı için silah kuşanmayı şart koşması düzeltildi.

::class[Warrior]

- Revered Champion'ın uygun Warrior'lara Legacy of Valor sunmaması düzeltildi.
- **Fury:** :tip[Cleave] ve :tip[Heroic Strike] artık :tip[Unbridled Wrath] ve Reckless Swings'i tetikliyor ve :tip[Flurry]{class=warrior} stack'lerini tüketmiyor. Reckless Swings Cooldown Manager'da takip için ayarlandı.

## Meslek değişiklikleri

::profession[Camping]

- Fishing Rack artık herkese yem veriyor; ondan çıkan Bloated Fish'in düşme şansı arttı ve loot tabloları buna göre ayarlandı.
- Cozy Sleeping Bag'in üstünde binekliyken uyunamıyor; çanta, Hunter tuzakları gibi belirli yerlere konabiliyor ve etki alanındayken Resting aurası gösteriyor.

::profession[General]{id=general}

- Bazı Waylaid Crate dönüşümlerinin eski bir teslim item'ı vermesi düzeltildi; etkilenenler bu sandıkları doğru ödül için teslim edebiliyor.

::profession[Blacksmithing]

- "The Old Ways" quest'i Orcish War Leggings tarifini item olarak veriyor; almayanlar ya da kaybedenler quest sonrası yakındaki kulübedeki Sumi'den yenisini alabiliyor.
- Bronze Mace artık bind-on-equip (önceden bağsızdı), böylece Transmog koleksiyonuna eklenebiliyor. Craftsman's Writ: Golden Scale Gauntlets teslim NPC'sini doğru gösteriyor; Master Swordsmith, Master Axesmith ve Master Hammersmith arayüz hatası giderildi.

::profession[Enchanting]

- Formula: Enchant Boots - Speed (itibar ödülü) artık bind-on-pickup.

::profession[Herbalism]

- Cultivation artık Mageroyal'de doğru çalışıyor. "Her World" quest'inin Wildflowers'ı yalnızca quest'teyken Find Herb ile görünüyor.

::profession[Mining]

- Spectral Iron Ore artık izlenebiliyor ve daha sık doğuyor. "Step One: Rock" kaya yığınları quest'teyken Find Minerals ile izleniyor (önceden Find Treasure).

::profession[Skinning]

- Normalde yüzülemeyen birkaç yaratık artık yüzülemiyor.

## Önemli bug fix'ler

- **Upper Blackrock Spire:** düşman canı ve hasarının olması gerekenden çok düşük olması düzeltildi. Geliştirici notu: UBRS yeniden tam ve dikkatli bir ekip istiyor.
- The Drowned City'de Captain Dreadrise artık stun'a bağışık değil, Abyssal Bubble blok, dodge ya da parry yapamıyor ve nadir "Pyromancer" Braxton savaşa karşılık veriyor. Sunken Temple'da Atal'alarion yılan heykellerinin yanlış sırayla etkinleştirilince takılması düzeltildi.
- Arathi Basin Gold Mine'da ölünce Riverglades'teki bir mezarlığa ışınlanma düzeltildi; Warsong Gulch başlangıç odalarında binek kullanılamıyor; The Battle for Alterac Valley quest'leri 58. seviye istiyor.
- Item'lar: Outrider's Gloves doğru çalışıyor; Violet Tragan crowd control'ü bozmuyor; Escape Plan'in menzil ve hasarı düzeltildi; Whiteout Staff ve Crackling Staff aynı stat'lara sahip (25 Stamina, 25 Intellect, silah hasarından 74 Spell Power).
- Legacy: Reagent Economy'nin rastgele çalışmayı bırakması düzeltildi.
- Ignore listesi artık çıkış yapınca korunuyor.
- Birçok quest düzeltmesi: "Blood Red Bandanas" düşme şansı arttı, "The Manor, Ravenholdt" mektubu Mathias Shaw'dan alınabiliyor, "Agamaggan's Blood" artık dungeon quest'i değil, Shen'dralas quest'lerinde pylon onarımı ve Depleted Crystal Heart grupla paylaşılıyor; "Water Pouch Bounty" artık XP vermiyor.

## Yeni geliştirmeler / sistem değişiklikleri

- **Blackmaw Hold istismarı:** hafta sonu bir grup elit olmayan düşmanın elit kadar loot düşürdüğü bulundu ve hotfix ile kapatıldı. Birkaç kez girip doğal yoldan fayda gören oyuncular bir şey yapmış sayılmıyor. Bunun bilinçli olarak istismar edildiğini bilip yalnızca o grubu farm eden dünya genelinde birkaç yüz oyuncunun hesaplarına ekonomi kilidi kondu; bu yolla kazanılan altın (satılan item'lar dahil) siliniyor ve ağır vakalara hesap askıya alma uygulanıyor.
