---
title: "WoW Forever notları: Balance Druid talent'ları ve Alterac Valley ödülleri yenilendi (build 71139)"
seoTitle: "WoW Forever yama notları: Balance Druid ve Alterac Valley"
date: 2026-11-25
tags: [wow-forever, patch-notes]
accent: warning
excerpt: "Balance Druid'de Moonfury yerine Dreamstate geldi, Improved Starfire 2 puana indi ve Moonkin Form %10 hasar veriyor. Alterac Valley'de General'e koşmak az ödüllü, itibar hedeflerden geliyor; Rogue poison'ları geçici olarak bind-on-pickup."
draft: false
build: "1.60.1.71139"
sources:
  - https://us.forums.blizzard.com/en/wow/t/balance-druid-adjustments-november-25/2429007/1
  - https://us.forums.blizzard.com/en/wow/t/alterac-valley-adjustments-november-25/2429074/1
  - https://us.forums.blizzard.com/en/wow/t/alterac-valley-adjustments-november-25/2429074/567
  - https://us.forums.blizzard.com/en/wow/t/wow-forever-hotfixes-december-3-2026/2403040/16
  - https://wowforever.wclbox.com/en/buding
---

Build 71139 (25 Kasım) şu ana kadarki en yeni build. Aynı gün Balance Druid talent ayarları, Alterac Valley değişiklikleri ve 25 Kasım hotfix listesi yayınlandı. 1 ve 3 Aralık hotfix'leri ayrı yazıda.

## Karakter & Sınıf değişiklikleri

::class[Druid]

- :tip[Hurricane] son vuruşunu artık doğru şekilde indiriyor.
- **Balance:**
  - Improved Wrath'ın adı Starlight Wrath oldu ve :tip[Starfire]'ın büyü süresini de 0,1/0,2/0,3/0,4/0,5 saniye kısaltıyor.
  - Improved Moonfire'ın adı Moon and Stars oldu; ayrıca Druid hasar alınca :tip[Starfire]'a %50/100 şansla büyü süresi kaybetmeme veriyor.
  - :tip[Improved Starfire] 2 puanlık talent oldu (önceden 5) ve 1/2 puanla %8/15 şans veriyor. Bu talent'a 3 ya da daha fazla puan vermiş Druid'lerin tüm talent puanları sıfırlandı.
  - Eclipse artık :tip[Wrath]'ın kritik vuruş şansını her zaman %7/13/20 artırıyor.
  - Moonfury kaldırıldı, yerine Dreamstate geldi: Innervate'i başkasına atınca Druid Innervate'in faydasının %20/40/60/80/100'ünü kendisi de alıyor.
  - :tip[Moonkin Form]{class=druid} artık formdayken Arcane ve Nature hasarını %10 artırıyor.
  - :tip[Genesis]'in :tip[Hurricane] hasarını ve :tip[Tranquility] iyileştirmesini artırmaması düzeltildi.
  - Blizzard'ın amacı: :tip[Starfire]'ı işe yarar kılmak için gereken puanı azaltmak, Restoration'daki Nature's Focus'a bağımlılığı düşürmek, :tip[Wrath]'ın kritik şansıyla akışı iyileştirmek ve :tip[Moonkin Form]{class=druid}'a hasar artışı vermek. Balance Druid'lere isteğe bağlı yardımcı talent'lar için daha fazla puan kalıyor.

::class[Hunter]

- Pet'lerin yakın dövüş temel saldırılarında kritik şansının %0 olması düzeltildi.
- **Beast Mastery:** Summoned Hawk'lar pet Passive'deyken de çağrıldıkları hedefe saldırıyor, aktif bir hedefleri yoksa mevcut hedefine saldırıyor; Dismiss Pet ile ya da portrenin altındaki ikona sağ tıklayarak gönderilebiliyor. Hawk'ların kritik şansının yaklaşık %5 düşük olması düzeltildi.

::class[Paladin]

- Düşmanlardaki Judgement'ların süre 20 saniyenin altına inince saldırılarla yenilenmemesi düzeltildi; :tip[Exorcism] kritik vurabiliyor.
- **Holy:** Oath of Light 60 dakika sürüyor.
- Forsaken Paladin'ler "Justice and Retribution", Dwarf ve Human Paladin'ler "Judgment and Redemption" quest'ini bitirince Journeyman Riding alıyor. Quest'i önceden bitirenler Danitha Morr (Bandarion Keep) ya da Lord Grayson Shadowbreaker'dan (Stormwind Cathedral) ücretsiz öğrenebiliyor.

::class[Rogue]

- Bir hata düzeltilene kadar tüm Rogue poison'ları ve Blinding Powder geçici olarak bind-on-pickup.
- Stealth'teyken Sap ya da Distract kullanınca Poised'ın kalkmaması düzeltildi.

::class[Shaman]

- Shaman'da hem Clearcasting hem 5 stack :tip[Maelstrom Weapon] varken :tip[Chain Lightning]'in Clearcasting'i tüketmemesi düzeltildi.

::class[Warlock]

- Pet'lerin yakın dövüş temel saldırılarında kritik şansının %0 olması düzeltildi; Succubus ve Incubus'un kritik şansı %5 fazlaydı, düzeltildi.
- Tüm Warlock'lar "Dreadsteed of Xoroth" quest'ini bitirince Journeyman Riding alıyor. Önceden bitirenler Zevrost (Orgrimmar, Cleft of Shadow) ya da Ursula Deline'dan (Stormwind, Slaughtered Lamb) ücretsiz öğrenebiliyor.

::class[Warrior]

- **Arms:** Weaponmaster talent'ı Battleground'da ölünce yeniden uygulanıyor.

## Meslek değişiklikleri

::profession[Enchanting]

- Revelation silah büyüsü artık alan etkili büyülerde vurulan her hedef için değil, dalga başına bir kez şans deniyor ve channel büyülerin tüm süresini etkilemiyor.

## Önemli bug fix'ler

- Blackfathom Deeps'te Altar of the Deeps 3 saniye sonra yeniden kullanılabiliyor ve Blessing of Blackfathom'u doğru veriyor; Temple of Atal'Hakkar'da Avatar of Hakkar artık doğmazlık yapmıyor.
- Desolace'ta Magram Village centaur'ları daha hızlı respawn oluyor; Duskwood'da Lost Knight ağacın içinde doğmuyor; Riverglades'te Clubtoe oyuncuları PvP'ye sokmuyor.
- Item'lar: Totem of the Storm'un adı Totem of the Maelstrom oldu; Blackblade of Shahram'ın hız buff'ı yalnızca taşıyana uygulanıyor; Libram of Law Judgement of Command'ı etkiliyor; Chained Essence of Eranikus bağışıklıkları delmiyor; Blackhand's Breadth direnilemiyor; Night Watchman's Torch binekliyken ve büyü yaparken yeniden kullanılabiliyor; Unerring Purpose satıcıya 2 bakırdan fazlaya satılıyor.
- Legacy: PvP Legacy başarıları Exalted sonrasında da sayılıyor; Lord Valthalak Laid to Rest Legacy kredisi veriyor; Reinforce dayanıklılık kaybını doğru şekilde %8/16/24/32/40 azaltıyor; The Quick and the Dead, :tip[Shadowform]{class=priest}, :tip[Moonkin Form]{class=druid}, :tip[Travel Form] ve :tip[Trueshot Aura]{class=hunter}'yı bedava yapıyor.
- Quest düzeltmeleri: Silithus'ta Encrypted Twilight Texts yeniden düşüyor (tekrarlanabilir Cenarion Circle quest'i bilerek kapalı; "Still Believing" sonra gelen postayla tarif şansı veriyor); Horde "Saving the Best for Last" tamamlanabiliyor; "Scarlet Subterfuge"un Scarlet Illusion'ı 1 saat sürüyor (önceden 30 dakika).

## Yeni geliştirmeler / sistem değişiklikleri

- **Alterac Valley:** oyuncular hedefleri almadan General'e koşup maçı bitiriyordu; Blizzard odağı hedeflere çekmek istiyor. Honor kazancı benzer kalacak, maç başına itibar artacak.
  - Rakip General'i öldürmenin itibarı ve Honor'ı belirgin şekilde düştü; Tower, Graveyard ve Mine'lardan gelen itibar arttı, Honor'ları biraz arttı.
  - Düşman NPC öldürmekten ve Lieutenant'lardan gelen itibar arttı. "Uzun maç" bonus itibarının eşiği 20 dakikaya indi (Era'da ve öncesinde 60 dakika); uzun maçların sonunda tutulan Graveyard ve Mine'lar çok daha fazla itibar veriyor.
  - Alterac Valley'deki tüm düşman yaratıkların canı ve hasarı arttı. Warmaster/Marshal'lar odalarından çıkınca geri dönüyor ve daha uzaktan saldırıyor.
  - General'ler ve Warmaster/Marshal'lar hedefler ayaktayken daha güçlü: 20 dakikalık, 4 stack'le başlayan buff; alınan her hedef bir stack siliyor. General'ler daha fazla hasar veriyor, daha iyi savunuyor ve stealth'i daha iyi görüyor.
  - Storm Crystal ve diğer loot'lanabilir AV quest item'ları alınmazsa artık postayla gönderilmiyor.
- Gnome, Human, Night Elf ve Dwarf artık Kirin Tor ile savaşa giremiyor; Dwarf'lar Wildhammer Clan ile de savaşa giremiyor.
