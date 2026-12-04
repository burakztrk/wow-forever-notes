---
title: "WoW Forever notları: lansmanın ilk günü, ilk hotfix'ler ve bilinen sorunlar (build 70790)"
seoTitle: "WoW Forever yama notları: lansman sonrası ilk hotfix'ler"
date: 2026-11-05
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Lansmanın ilk gününde Invite-a-Friend kısıtlaması düzeltildi, kaybolan gemi ve zeplinler için geçici portallar kondu, Plainsrunning battleground'da sınırlandı. Blizzard 10 Kasım'da Hunter pet, Affliction ve Enhancement ayarı geleceğini duyurdu."
draft: false
build: "1.60.1.70790"
sources:
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/1
  - https://us.forums.blizzard.com/en/wow/t/issues-resolved-for-invite-a-friend-players/2401646/1
  - https://us.forums.blizzard.com/en/wow/t/zeppelins-broken/2401777/15
  - https://us.forums.blizzard.com/en/wow/t/why-do-i-see-maybe-8-people-inside-the-main-city/2401806/27
  - https://us.forums.blizzard.com/en/wow/t/known-issues-wow-forever-updated-nov-5/2402363/1
  - https://us.forums.blizzard.com/en/wow/t/phasing-issues-with-group-still-persist-from-beta/2402367/2
  - https://us.forums.blizzard.com/en/wow/t/set-your-campfire-ablaze-with-the-pouch-of-violet-dust/2401461/1
  - https://us.forums.blizzard.com/en/wow/t/class-tuning-incoming-november-10/2404092/1
  - https://wowforever.wclbox.com/en/buding
---

WoW Forever 4 Kasım akşamı açıldı ve build 70790 (5 Kasım) lansmanın ilk build'i. Blizzard aynı gün ilk hotfix'leri, bilinen sorunlar listesini ve 10 Kasım'a planlanan sınıf ayarlarının ön duyurusunu yayınladı.

## Karakter & Sınıf değişiklikleri

### Genel

- Blizzard 10 Kasım Salı günü hotfix ile sınıf ayarı yapacağını duyurdu (ayrıntılar 10 Kasım yazısında):
  - Hunter pet'leri ve Warlock Voidwalker'ları tank olarak istenen kadar dayanıklı değil; hedef Classic Era'daki etkinliklerine yaklaşmak.
  - Affliction Warlock'larda sürekli :tip[Wrack]{class=warlock} channel etmek, :tip[Siphon Life], :tip[Corruption] ve :tip[Bane of Agony] kullanmaktan daha iyi çıkıyor. Toplam hasarı değiştirmeden bu büyülerin her zaman değerli olması sağlanacak.
  - Enhancement Shaman'lar için Intellect ve Spell Power, Strength ve Attack Power'dan daha değerli. Hedef Strength'in her zaman en güçlü stat olması; seviye atlayan Enhancement oyuncularına şimdiden Strength ve Attack Power ekipmanı toplamaları öneriliyor.
  - Sınıf dengesi değişiklikleri gerekirse sonraki Salı günlerinde de gelecek.

::class[Rogue]

- **Subtlety:** wclbox karşılaştırmasına göre Death Mark, :tip[Garrote] ve :tip[Rupture] hasarından iki kat pay depoluyor.

::class[Warrior]

- **Arms:** wclbox karşılaştırmasında :tip[Improved Slam]'in açıklaması yeniden yazıldı (:tip[Slam] bekleme süresi 5 saniye kısalıyor, büyü süresi ve global cooldown 0,5 saniye kısalıyor, :tip[Slam] yakın dövüş vuruş zamanlayıcısını durdurmuyor).

## Irk değişiklikleri

::race[Tauren]

- :tip[Plainsrunning] artık battleground hazırlık aşamasında stack'lenemiyor.
- Battleground'da bayrak taşırken :tip[Plainsrunning] stack'lenmiyor ve mevcut stack'ler iptal ediliyor.

## Önemli bug fix'ler

- Invite-a-Friend koduyla gelen oyuncuların bazı sohbet kanallarını kullanamaması, 10. seviyeyi geçememesi, guild'e girememesi, grup kuramaması ve ticaret yapamaması düzeltildi. Etkilenenler çıkış yapıp tekrar girebilir.
- Gemi ve zeplinlerin uzun süre "kaybolması" için iskelelerin ve zeplin kulelerinin yakınına geçici portallar kondu. Kalıcı düzeltme ertesi sabah geldi; doğrulandıktan sonra portallar kaldırılacak.
- Zephras Isle'daki meslek malzemesi satıcıları artık apprentice meslek çantalarını satıyor; Lotheluum Starbreeze Druid'lere eğitim veriyor.
- Durotar'da Yarrog Baneshadow'un yavaş, Dustwallow Marsh'taki bazı murloc'ların hızlı respawn olması düzeltildi; Swamp of Sorrows'ta Pelluk'un bazen hiç doğmaması giderildi.
- Mild Spices satıcıya 1 bakıra satılıyor (önceden 2).
- "The Sisterhood of Elune" quest metni düzeltildi; "Escorting Erland" için Deathstalker Erland çok daha hızlı respawn oluyor.

## Yeni geliştirmeler / sistem değişiklikleri

- Blizzard, bazı bölgelerin olması gerektiği kadar kalabalık görünmediğini biliyor ve ertesi gün daha canlı hissettirmek için bazı sayıları ayarlayacağını söyledi.
- Lansman haftasında Twitch'te uygun bir World of Warcraft yayınını 4 saat izleyenler Pouch of Violet Dust oyuncağını alıyor.

## Bilinen sorunlar

- Razorfen Kraul'da Roogug yakınındaki bir kazana düşen oyuncular sıkışabiliyor.
- Gamepad: birden fazla rare ya da epic item silmeye çalışınca hata çıkabiliyor; ses kanalına girince push-to-talk klavye talimatı yanlışlıkla görünebiliyor.
- PvP satıcıları Orgrimmar, Stormwind ve Dalaran'da geçici olarak kullanılamıyor.
- Stormwind muhafızları Transmogrification için yanlış isim veriyor; doğru NPC Fyrenz Vishonar.
- Ashenvale'deki "Vorsha the Lasher" quest'i bir çökme düzeltilene kadar kapalı.
- Banka sekmeleri pencerenin dışında listeleniyor; Stormwind Keep girişinde yanıp sönen dokular görülebiliyor.
- Gruba girince takım arkadaşlarını görememe (phasing): Blizzard oyunculara sağ alttaki mavi mesajdan "Refresh Now" seçeneğinin sorunu çözüp çözmediğini soruyor.
