---
title: "WoW Forever notları: Stamina başına 15 can, %25 güçlü yemek ve iksirler, raid'ler 9 Aralık'ta (build 71139)"
seoTitle: "WoW Forever yama notları: Stamina 15 can, raid'ler 9 Aralık"
date: 2026-12-04
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Stamina puanı başına 15 can veriyor, yemek, iksir ve bandajlar %25 fazla yeniliyor, açık dünya düşmanları %20 daha fazla vuruyor. Barrow Deeps, Hyjal Summit ve Onyxia's Lair 9 Aralık'ta açılıyor."
draft: false
build: "1.60.1.71139"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/17
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/18
  - https://us.forums.blizzard.com/en/wow/t/world-of-warcraft-forever-raids-go-live-december-9/2437911/1
  - https://wowforever.wclbox.com/en/buding
---

Yeni bir build yok; en yeni build hâlâ 71139 (25 Kasım). Bu yazı 1 ve 3 Aralık hotfix'lerini ve raid'lerin açılış tarihini topluyor. 1 Aralık'taki can ve hasar değişiklikleri lansmandan bu yana gelen en geniş kapsamlı ayar.

## Karakter & Sınıf değişiklikleri

### Genel

- 20 Stamina'nın üzerindeki her Stamina puanı 15 can veriyor (önceden 10).
- Bandaj, yemek ve iyileştirme iksirlerinin (rejuvenation ve discolored iksirler dahil) verdiği can %25, içeceklerden gelen mana %25 arttı.
- Geliştirici notu: tipik bir seviye atlayan karakterin canı sınıfa ve ekipmana göre yaklaşık %25 artıyor; dungeon ya da Honor ekipmanlı 60. seviye oyuncularda artış yaklaşık %35. Blizzard bunu dengelemek için açık dünya ve yüksek seviye dungeon düşmanlarının hasarını artırdı (aşağıda). PvP'de amaç, ani patlama hasarının çok hızlı öldürmesini azaltmak; daha fazla PvP ayarı bekleniyor.
- Dire Maul Tribute buff'larının ölümden sonra da kalması düzeltildi.

::class[Druid]

- :tip[Demoralizing Roar] artık atıldığında hedefleri Druid'e tap'liyor.
- **Feral:** Feral Charge (Cat) "No Path Available" ya da "No Line of Sight" ile sonuçlanınca :tip[Prowl]{class=druid}'un bozulması düzeltildi.

::class[Mage]

- Frostfire Bolt'un :tip[Arcane Blast]{class=mage} stack'lerinden iki kat fayda alması düzeltildi.
- :tip[Blizzard]{class=mage}'ın düşük rank'lerde hâlâ Clearcasting için şans denemesi ve maksimum rank'te iki kez denemesi düzeltildi.
- **Fire:** arka arkaya atılan ikinci :tip[Pyroblast]'ın aktif Heating Up stack'lerinin bir eksiğinden faydalanması düzeltildi.
- **Frost:** :tip[Fingers of Frost] artık alan etkisinde vurulan her hedef için değil, :tip[Blizzard]{class=mage}'ın her dalgası için bir kez şans deniyor. Geliştirici notu: tüm Blizzard channel'ı boyunca tetiklenme ihtimali yine yüksek, ama channel sırasında proc yağmuru önleniyor.
- **PvP:** Frigid Power artık Magic sayılıyor ve dispel edilebiliyor.

::class[Paladin]

- **Retribution:**
  - :tip[Eye for an Eye] artık Paladin'in mevcut hedefine değil, ona vuran hedefe hasar veriyor; zamanla iyileştirme kritik vurduğunda hasar vermesi de düzeltildi.
  - Benediction alınmışken :tip[Sanctified Judgement]'ın fazla mana geri vermesi düzeltildi.

::class[Priest]

- :tip[Spirit of Redemption]'ı olan Priest'te Soulstone'un tetiklenmemesi düzeltildi; Spirit of Redemption bitince Soulstone ile dirilme mümkün.
- :tip[Shadow Focus] artık :tip[Mana Burn]'ün isabet şansını da artırıyor.

::class[Rogue]

- Hack and Slash talent'ının battleground'da diriltilince yeniden uygulanmaması düzeltildi.
- :tip[Sap] artık silah becerisini artırma şansı vermiyor. Geliştirici notu: WoW Forever'da Sap, Classic Era'daki gibi stealth'i bozmuyor.
- **Assassination:** :tip[Relentless Strikes]'ın her zaman 5/5 gibi davranması düzeltildi.
- **Subtlety:** Shank'in bekleme süresinin :tip[Preparation] ile sıfırlanmaması düzeltildi.

::class[Shaman]

- :tip[Windfury Totem]'in saldırıda attack power artışı vermemesi düzeltildi.

::class[Warlock]

- Succubus ve Incubus'un büyü kritik şansı düzeltildi.
- **Affliction:** :tip[Wrack]{class=warlock}'in her öğrenildiğinde ya da spec değiştirildiğinde action bar'a eklenmesi düzeltildi.
- **Demonology:** Demonic Pact'ten pet'i aktifken giriş yapınca :tip[Demonic Sacrifice] buff'ının kaybolması düzeltildi. Demonic Aegis'in instance'a girip çıkınca :tip[Demon Skin] ve :tip[Demon Armor]{class=warlock}'ı düşürmesi düzeltildi.
- **Destruction:** Bane of Havoc'un hedef değiştirince ya da asıl hedef despawn olunca çalışmayı bırakması düzeltildi.

## Irk değişiklikleri

::race[Undead]

- :tip[Touch of the Grave] artık kırılabilen crowd control ya da root altındaki hedeflerde (örneğin :tip[Frost Nova]) tetiklenmiyor.

## Meslek değişiklikleri

::profession[Cooking]

- Pincer Bites ve Skywall Souffle artık Simple Flour yerine Mild Spices istiyor; Skywall Souffle tek bir Small Egg ile yapılıyor.

::profession[Engineering]

- SAF-T Tabs ve SAF-T Copper Bomb tarifleri artık doğru şekilde Linen Cloth istiyor (yanlışlıkla Linen Cloak'tı).

::profession[Fishing]

- Stranglethorn Fishing Extravaganza'da tüm kazananlar açıklandıktan sonra da Tastyfish sürüleri etkinlik bitene kadar doğmaya devam ediyor.

## Önemli bug fix'ler

- **Dungeon'lar:** Blackmaw Hold'un dış kısmındaki Blackmaw ve Legashi yaratıkları makul mesafede geri dönüyor; City of Dalaran'a giren Sewer Grate kolu uzun süre kullanılamaz kalmıyor; Dire Maul'da Immol'thar ve Tsu'zee, Scholomance'ta Rattlegore, Stratholme'de Timmy the Cruel ve Ramstein the Gorger sıfırlanınca yeniden doğuyor; Excavation Site: Wetlands'te Muculet Rot etkisi azaldı.
- **Stratholme:** Baron Rivendare ölünce ya da sıfırlanınca dış parmaklık kapısını açıyor; içerideki kapılar Baron savaşa girip çıkınca doğru açılıp kapanıyor; Jarien ve Sothos'un loot'u artık sandığı açana değil gruba veriliyor.
- **Item'lar:** Undermine Reals ile alınan Magician's Cord Priest ve Warlock'lara da açık; Don Rodrigo's Band artık sınıf kısıtlı değil ve Don Julio's Band ile aynı anda kuşanılamıyor; Plated Armorfish'in zırhı artık :tip[Bear Form] ve :tip[Dire Bear Form] ile çarpılmıyor; Barman Shanker gibi item'lardaki bazı kanama etkileri artık kısmen zırhtan etkilenmiyor; Discombobulator Ray hedefleri binekten indiriyor.
- Summit of Eternity'deki Blackthorne Cultist'lerin Blackthorne's Ward'ı artık sıradan dispel'le kaldırılamıyor ve alınan hasarı doğru azaltıyor; Executor Asharell öldürülünce hemen kaybolmuyor; Furze ile savaşa girilemiyor (Timbermaw Hold'da Friendly olanlara quest veriyor).
- Quest düzeltmeleri: "Tanaris Field Sampling" sonrası Model 4711-FTZ Power Source çantadan temizleniyor; "The Return of the King?"da Jaina'yı gözetleme başarısız olmuyor; "A Crumpled-Up Note" artık Horde oyunculara Blackrock Depths'te düşmüyor.

## Yeni geliştirmeler / sistem değişiklikleri

- **Raid'ler:** Barrow Deeps, Hyjal Summit ve Onyxia's Lair 9 Aralık'ta 15:00 PST'de (Türkiye saatiyle 10 Aralık 02:00) tüm bölgelerde açılıyor. Onyxia's Lair'e girmek için Drakefire Amulet gerekiyor.
- **Düşman hasarı:** tüm açık dünya düşmanlarının hasarı %20, yüksek seviye (50+) dungeon düşmanlarının hasarı %10 arttı. Düşük seviyeli dungeon'lar değişmedi.
- Stormwind'de bir Crier, Alliance kahramanlarının Rend Blackhand'i öldürdüğünü duyuruyor; Major Mattingly de bir kara ejderhanın ölümüyle ilgili haberi vermeye hazırlanıyor.
