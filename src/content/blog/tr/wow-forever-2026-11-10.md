---
title: "WoW Forever notları: Enhancement ve Wrack yeniden ayarlandı, 48+ quest'lere altın (build 70888)"
seoTitle: "WoW Forever yama notları: Enhancement, Wrack ve quest altını"
date: 2026-11-10
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Enhancement Shaman'da Stormstrike, Mental Dexterity ve Maelstrom Weapon Windfury lehine değişti; Affliction'da Wrack artık DoT'ları hızlandırıyor; 48. seviye üstü quest'ler altın veriyor ve PvP'de faction dengesi sıkılaştı."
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

Build 70888 (10 Kasım) ile 9, 10 ve 11 Kasım hotfix'leri geldi. 5 Kasım'da duyurulan sınıf ayarları burada: Hunter pet'leri, Warlock pet'leri, Affliction'ın :tip[Wrack]{class=warlock}'i ve Enhancement Shaman. Enhancement değişiklikleri dağıtımdaki bir gecikme yüzünden 12 Kasım 10:45 PST'de yayına girdi.

## Karakter & Sınıf değişiklikleri

::class[Druid]

- Cooldown Manager artık Berserk'i göstermiyor, öğrenildiyse :tip[Lacerate]{class=druid}'i gösteriyor. Idol of Ferocity'nin indirim listesinde artık Mangle yok.
- Spec değiştirince :tip[Omen of Clarity]'nin tetiklenmemesi düzeltildi.
- **Feral:**
  - Feral Charge (Cat) Druid'i hemen savaşa sokuyor; Natural Instinct :tip[Lacerate]{class=druid} ve :tip[Pounce]'a doğru uygulanıyor; :tip[Pounce] stun debuff'ı düşmanın debuff'larında görünüyor.
  - :tip[Rend and Tear] artık :tip[Pounce] kanamasında da çalışıyor.
- **Restoration:** :tip[Nature's Swiftness]{class=druid} artık :tip[Wild Growth]{class=druid}'u da anlık yapıyor.

::class[Hunter]

- Pet'ler hatalı şekilde normal canlarının %150'sine sahipti; bu %115'e düzeltildi.
- :tip[Arcane Shot]'ın mana maliyeti tüm rank'lerde temel mananın %11'i. Geliştirici notu: maliyet seviyeyle yavaşça artıyor; 6. ve 60. seviyede neredeyse aynı, aradaki seviyelerde biraz daha düşük.
- Uzaktaki düşmanları yalnızca hedef alarak çekme sorunu düzeltildi; Vulgara the Insatiable ve Shrieklings of Zephras doğru pet ailesinde.
- :tip[Volley] artık proc tetiklemiyor ve Hunter hareket edince channel'ı kesiliyor.
- **Beast Mastery:** Summon Hawk'ın mana maliyeti de temel mananın %11'i; Hawk pet'in yakın dövüş hasarı yaklaşık %80 arttı.

::class[Mage]

- Yerdeki :tip[Flamestrike] tikleri artık Clearcasting tüketmiyor.
- :tip[Arcane Concentration]'ın tetiklenme şansı artık büyünün kendisine ve her ok'a bölünüyor (önceden hem büyüde hem her ok'ta %10'du).

::class[Paladin]

- Judgement artık Ranged Attack sayılıyor: item ve efekt proc'larında yakın dövüş saldırısı olarak sayılmıyor ve Paladin'in ranged isabet şansını kullanıyor.
- :tip[Consecration]'ın, içindeki hedefler daha önce despawn olduysa artırılmış hasarı kesmesi düzeltildi. Cooldown Manager Seal'ları doğru gösteriyor; Redoubt da takip edilebiliyor.
- **Retribution:** Windfury Totem'in :tip[Holy Strike] ile tetiklenmesi düzeltildiği için Unsealed Fury artık Windfury Totem saldırılarından yankı üretmiyor.

::class[Priest]

- :tip[Fear Ward] artık :tip[Shadowform]{class=priest}'u bozmuyor; :tip[Power Infusion] müttefiklerde doğru kalıyor.
- Revelation büyüsünün :tip[Vampiric Embrace]{class=priest} iyileştirmesiyle tetiklenmesi düzeltildi.
- **Holy:** talent'tan çıkınca :tip[Holy Nova]'nın unutulmaması düzeltildi; Twilight Focus talent'ı :tip[Shadowform]{class=priest}'da çalışıyor.

::class[Shaman]

- Silah imbue'ları ve silah totemleri artık aynı anda kullanılabiliyor; örneğin :tip[Windfury Weapon] ve :tip[Windfury Totem] birlikte çalışıyor ve saldırılar ikisini de tetikleyebiliyor.
- :tip[Maelstrom Weapon] Cooldown Manager'da takip edilebiliyor. Lightning Mastery'nin görseli güncellendi; :tip[Lightning Overload] :tip[Lightning Bolt] için doğru hasarı veriyor. :tip[Flametongue Totem] Rank 2 yeniden çalışıyor.
- **Enhancement:**
  - :tip[Stormstrike]{class=shaman} silah hasarının %100'ünü vuruyor (önceden %150), bekleme süresi 8 saniye (önceden 6).
  - :tip[Mental Dexterity] Intellect'in %33/66/100'ü kadar attack power veriyor (önceden %50/100/150).
  - :tip[Maelstrom Weapon] her rank'te stack başına %20 daha kısa büyü süresi ve daha az mana veriyor (önceden %4/8/12/16/20). Tetiklenme dakikada 6/7/8/9/10 kez ve rank'le artıyor (önceden rank'ten bağımsız dakikada 20 kez). Tooltip artık ana el silahının hızına göre tetiklenme şansını gösteriyor (5 puanla 3,6 hızlı silahta %60, 2,0 hızlı silahta %33).
  - Geliştirici notu: beta değişiklikleri Enhancement'ı fazla Spell Power ve Intellect ekipmanına itmiş ve Windfury'den uzaklaştırmıştı. Blizzard bunu, raid'de çok rağbet görecek item'lar dağıtılmadan önce düzeltmek istedi; değişikliklerin çoğu Enhancement'a özel beta ayarlarını geri alıyor.

::class[Warlock]

- Imp'in Firebolt hasarı ilk 4 rank'te arttı; Imp, Voidwalker, Incubus ve Succubus'un temel canı yaklaşık %15 arttı. Succubus'un kırbaç sesinin çok sık çalması düzeltildi.
- "Summon Felsteed"i tamamlamak doğru binicilik becerisini veriyor; quest'i önceden bitirenler Felsteed'i bir kez çağırınca apprentice binicilik alıyor. :tip[Incinerate]{class=warlock} artık Destruction dışındaki spec'lerde görünmüyor.
- **Affliction:**
  - :tip[Wrack]{class=warlock}'in hasarı %30 azaldı ve artık hedefteki periyodik etkilerin hasarını artırmıyor. Bunun yerine channel sırasında :tip[Siphon Life], :tip[Corruption] ve :tip[Bane of Agony] %100 daha hızlı tik atıyor.
  - Geliştirici notu: Wrack DoT'ların süresini değil tik sıklığını hızlandırıyor; :tip[Bane of Agony] yine 24 saniye sürüyor ama Wrack sırasında iki kat sık vuruyor. Atlanan süre channel bitince de korunuyor; eski tasarımda tikten hemen önce channel'ı kesmek hiç fayda vermiyordu.
  - Soul Siphon :tip[Drain Life], :tip[Drain Soul] ve :tip[Wrack]{class=warlock}'i hedefteki her :tip[Corruption], :tip[Siphon Life] ve :tip[Bane of Agony] için %4/8/12 artırıyor, en fazla %36 (önceden herhangi bir Affliction büyüsü sayılıyordu).
- **Destruction:** Bane of Havoc'un global cooldown tetiklememesi düzeltildi.

::class[Warrior]

- :tip[Thunder Clap] Cooldown Manager'da artık yalnızca bekleme süresini gösteriyor.
- **Arms:** :tip[Sweeping Strikes] ikinci bir hedef vurulmazsa şarj kaybetmiyor.

## Irk değişiklikleri

::race[Gnome]

- Confounding Flash artık :tip[Shadowform]{class=priest}'dayken de kullanılabiliyor.

::race[Tauren]

- Cultivation artık yalnızca büyü tamamlanınca bekleme süresine giriyor.

## Meslek değişiklikleri

::profession[General]{id=general}

- Waylaid Crate ve Craftsman's Writ'lerin dungeon'larda düşmemesi düzeltildi.
- Leatherworking, Tailoring ve Blacksmithing'den gelen, kişinin kendisi için bir kez üretmesi düşünülen bazı bind-on-pickup zırhların satıcı fiyatı düşürüldü.

::profession[Alchemy]

- Minor Arcane Elixir'in satış değeri 5 bakır (önceden 25). "Recipe: Elixir of Greater Firepower"ın adı "Recipe: Elixir of Holy Power" oldu; iksirin aurası da Holy Power.

::profession[Blacksmithing]

- Coarse Grinding Stone 90'a kadar beceri puanı veriyor (önceden 75).

::profession[Cooking]

- Journeyman Campfire Kit'i yerleştirmek için Cooking 90 yetiyor (önceden 140), tarifin beceri şartıyla aynı.

::profession[Enchanting]

- Arcane Salvager artık Runed Golden Rod ile yapılıyor (önceden Runed Truesilver Rod) ve disenchant bonusunu düşük seviyeli enchanter'lara da doğru uyguluyor.
- Enchant Boots - Lesser Spirit ve Enchant Bracer - Lesser Spirit artık yazdığı gibi Spirit veriyor (önceden Resist All).

::profession[Engineering]

- Iron Grenade'in satıcı fiyatı 1 gümüş 25 bakır (önceden 5 gümüş).
- Swiftstrike Shot ve Swiftfeather Arrow artık bind-on-pickup değil. Bunlar raid'ler açılınca gelecek; Blizzard meslek seçimini etkileyebileceği için şimdiden duyurdu.

::profession[Fishing]

- Fishing Rack'in uygun oyunculara bazen yem vermemesine yol açan bir koşul hatası düzeltildi. Blizzard "There is no loot" hatası gibi başka Fishing Rack sorunlarının da farkında.

::profession[Tailoring]

- Olması gerekenden küçük kalan çantalar düzeltildi:
  - Red Mageweave Bag: 5 Bolt of Mageweave (önceden 4), 14 slot.
  - Green Silk Pack: 5 Bolt of Silk (önceden 4), 12 slot. Black Silk Pack: 6 Bolt of Silk (önceden 5), 12 slot.
  - Green Woolen Bag ve Red Woolen Bag: 5 Bolt of Woolen Cloth (önceden 4), 10 slot.

## Önemli bug fix'ler

- **Dungeon'lar:** Alcaz Prison'da Zarla Ober loot veriyor; Blackfathom Deeps'te ölünce release edememe düzeltildi; Blackrock Depths'te Emperor Thaurissan'da wipe sonrası taht odası kapıları açılıyor ve Heart of the Mountain birden fazla kez loot'lanabiliyor; The Drowned City'deki yaratıklar yaklaşık %30 fazla hasar veriyordu, düzeltildi; Deathless Marrow karşılaşması kolaylaştı (yaratık canı %25 az, Fireball %25 ve Charge %50 daha az hasar, Shield Slam yaklaşık yarı sıklıkta); The Shaper's Terrace'ta Vitrix, Snowtalon ve Cinder doğru loot veriyor; Stratholme'de binek kullanılamıyor.
- **Item'lar:** Pouch of Violet Dust artık Camp Benefits aurasına beklenen ek saati veriyor; Berdun's Trusty Rifle rastgele stat'sız ve bind-on-equip değil; Nifty Stopwatch artık Dash, Blink, Sprint gibi hareket yetenekleriyle bekleme süresi paylaşmıyor; Gloves of Holy Might ve Bloody Claws of Attack (+1 Fist/Unarmed) doğru çalışıyor; Earthen Silk Slippers fazla büyü hasarı vermiyor; Sparklance Wand Arcane hasarı veriyor (önceden Nature); Rage of the Storm 16 Strength veriyor (önceden 16 Intellect) ve hızı 3,6 (önceden 3,2).
- **Riverglades:** Twilight Enforcer'ın "Smash"ı ve Executioner Morg'un hasarı azaldı; Twilight Forgemaster'ın "Mark of Flames"i hasarı 50 artırıyor (önceden 1000).
- Warsong Gulch'ta Alliance üssünün çatısını kapatan görünmez duvar kaldırıldı.
- Ölünce yanlış mezarlığa gönderilme ve Pyrewood Village sakinlerinin şafak ve alacakaranlıkta doğmaması düzeltildi; Camp Taurajo – Thunder Bluff uçuşu artık nesnelerin içinden geçmiyor.
- Birçok quest düzeltmesi: grup içinde paylaşılan quest item'ları ("The Monster Surfaces", "Croaky's Head", "Elmpaw's Head"), "Jom-jom's Escape", "Unwelcome Guests", "Fetch 'n' Fletch", "Call of Water" zinciri, "Helping Hands", "Rescue OOX-22/FE!" ve "Feathers in Flight".
- Pazartesi yaşanan sunucu sorununda kaybolan Shaman totemleri çantalara geri verildi (çantada yer açıp yeniden giriş yapmak gerekiyor).

## Yeni geliştirmeler / sistem değişiklikleri

- **Quest altını:** 48. seviye ve üstü çoğu quest artık ek altın veriyor. WoW Forever'da 60. seviyede XP'nin altına dönüşmesi yok; Blizzard oyuncuların quest'leri 60'a kadar biriktirmesini istemiyor. Zaten değerli item veren, tekrarlanabilir ya da çok kolay quest'ler bu değişikliğe dahil değil.
- **Dungeon XP'si:** 8 Kasım hotfix'i dungeon kill XP'sini Classic Era değerlerinin %40'ından %60'ına çıkardı; Blizzard sonucu dengeli buluyor.
- **PvP faction dengesi:** karakter oluşturma artık her bölgenin PvP ruleset'lerindeki genel faction dengesine bakıyor. En uç durum yaklaşık 55/45; hedef 50/50'ye yaklaşmak. Kısa vadede kalabalık tarafta karakter açmak zorlaşacak (şu an Kuzey Amerika PvP'de Horde, EU Roleplay-PvP'de Alliance). Blizzard trial hesapların dengeye etkisi olmadığını da söyledi.
- Sıkışıklık yaşanan bölgelerde oyuncu nüfusu düşürüldü; PvP ruleset'te değişiklik daha büyük.
- Innkeeper'lar "Tell me about the dungeons I can explore" sorusuna daha iyi yanıt veriyor. Shatterspear trolleri artık XP vermiyor.
- Tüm ırk satıcısı binekleri bind-on-pickup oldu.
- Item Restoration hizmeti, kritik bir hatanın incelenmesi için geçici olarak kapatıldı.
- Auction House değişiklikleri hotfix listesinden çıkarıldı; 17 Kasım haftalık bakımıyla yayına girecek.
