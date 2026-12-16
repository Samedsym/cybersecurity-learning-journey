# Kablolama ve Ethernet

Bu dosya: Ağda hangi kablolar kullanılır, hangisi ne zaman seçilir, kablo uçları nasıl bağlanır, Ethernet ve MAC adresi nedir.

## Ağ medyası (veri hangi yoldan gider?)
- **Bakır kablolar:** Elektrik sinyaliyle veri taşır. Yerel ağlarda (LAN) en çok kullanılan ortam. Ucuzdur, ama mesafe sınırı vardır (genelde 100 m).
- **Fiber optik kablolar:** **Işıkla** veri taşır. Işık hızına yakın hızda ve uzun mesafede çalışır. Pahalıdır, parazitten etkilenmez.
- **Kablosuz iletim:** Veri **elektromanyetik dalgalarla** havadan gider (Wi-Fi). Kablo gerektirmez, güvenliği ayrıca düşünmek gerekir.

### EMI nedir?
**EMI (Elektromanyetik Parazit):** Çevredeki elektrikli cihazların (motor, floresan lamba) bakır kablodaki sinyali bozmasıdır. Bunu azaltmak için kablolar bükümlü (twisted) yapılır, bazılarına ekran (koruma) eklenir.

## Bükümlü çift kablo terimleri
- **UTP (Unshielded Twisted Pair):** Ekransız bükümlü çift. Ucuz, ev ve ofiste en yaygın.
- **STP (Shielded Twisted Pair):** Ekranlı. Parazite daha dayanıklı, biraz daha pahalı.
- **S/FTP:** Hem **her çift** hem **tüm kablo** ekranlı, en iyi korumalı.

## Cat kablo standartları
"Cat" kategori demektir. Sayı büyüdükçe hız ve kalite artar.
- **Cat 3:** 10 Mbps, 16 MHz, 100 m, ekransız. Eski telefon ve 10Base-T ağları.
- **Cat 5:** 100 Mbps, 100 MHz, 100 m. Eski Ethernet ağları (100Base-T).
- **Cat 5e:** 1 Gbps, 100 MHz, 100 m. Günümüzde yaygın (Gigabit Ethernet).
- **Cat 6:** 1 Gbps (100 m) veya 10 Gbps (en çok 55 m), 250 MHz. Ofisler ve modern ağlar.
- **Cat 6a:** 10 Gbps, 500 MHz, 100 m, çoğunlukla ekranlı. Yoğun veri trafiği olan yerler.
- **Cat 7:** 10 Gbps, 600 MHz, 100 m, tam ekranlı (S/FTP). Veri merkezleri, endüstriyel ağlar.
- **Cat 7a:** 10 Gbps (40 Gbps'e kadar), 1000 MHz, S/FTP. Yüksek hızlı profesyonel ortamlar.
- **Cat 8:** 25-40 Gbps, 2000 MHz, **sadece 30 m**, S/FTP. Veri merkezlerinde kısa mesafede çok yüksek hız.

Pratik özet: Evde ve ofiste **Cat 5e ya da Cat 6** yeter. Daha yüksek kategoriler veri merkezleri gibi özel yerlerde kullanılır.

## RJ-45 uç bağlantısı (T568A / T568B)
Ağ kablosunun ucundaki RJ-45 konnektörde **8 pin (tel)** vardır. Tellerin hangi renkle hangi pine gireceğini iki standart belirler: **T568A** ve **T568B**. İkisi arasındaki tek fark: **yeşil ve turuncu çiftler yer değiştirir.**

Pin pin renkler:
- Pin 1 (TX+): T568A beyaz/yeşil, T568B beyaz/turuncu
- Pin 2 (TX-): T568A yeşil, T568B turuncu
- Pin 3 (RX+): T568A beyaz/turuncu, T568B beyaz/yeşil
- Pin 4: mavi (ikisinde de aynı)
- Pin 5: beyaz/mavi (ikisinde de aynı)
- Pin 6 (RX-): T568A turuncu, T568B yeşil
- Pin 7: beyaz/kahverengi (ikisinde de aynı)
- Pin 8: kahverengi (ikisinde de aynı)

### TX ve RX nedir?
- **TX = Transmit** (gönder), **RX = Receive** (al)
- **+ ve −:** Bir sinyali taşıyan çiftin iki teli. Biri sinyali, biri onun tersini taşır. Amaç, parazite (noise) karşı korumaktır. Bükümlü çift de aynı amaçla kullanılır.

### Kablo türleri
- **Straight-through (düz):** İki uç **aynı standart** (A-A ya da B-B). **Farklı türdeki** cihazları bağlar (PC - switch).
- **Crossover (çapraz):** Bir uç A, diğer uç B. **Aynı türdeki** cihazları bağlar (PC - PC, switch - switch).
- **Auto-MDIX:** Modern cihazlar kablonun türünü **otomatik algılar**, bu yüzden bugün çoğu durumda düz kablo yeterlidir.

## Ethernet
Ethernet, kablolu ağlarda cihazların veri alışverişini sağlayan teknolojidir. OSI'nin **iki katmanında** çalışır:
- **Fiziksel katman (1):** Elektrik sinyallerini, kabloları, bağlantı uçlarını tanımlar
- **Veri bağı katmanı (2):** Verinin **frame (çerçeve)** halinde nasıl paketleneceğini ve hedef cihaza nasıl gönderileceğini tanımlar

## MAC adresi
Her ağ kartının (NIC) üzerinde yazılı, dünyada benzersiz olması hedeflenen **fiziksel adres**.
- 48 bit uzunluğundadır, 16'lık (hex) sistemde yazılır: 12 hex karakter. Örnek: `00:60:2F:3D:32:1A`
- **İlk yarı (24 bit): OUI.** Üreticiyi gösterir (Cisco, Intel gibi).
- **İkinci yarı (24 bit):** Üreticinin o karta verdiği benzersiz numara.
- 2. katmanda, yerel ağın içinde kullanılır. Router'dan sonra (başka ağda) değişir.

Benzetme: MAC adresi cihazın **seri numarası/kimliği**, IP adresi ise **şu an kaldığı adres** gibidir.

## Unicast, multicast, broadcast
Bir mesajın kime gideceğine göre üç tür vardır:
- **Unicast:** **Tek bir** cihaza (bire bir). Telefonla birini aramak gibi.
- **Multicast:** **Belirli bir gruba** (bire birkaç). Sadece bir WhatsApp grubuna mesaj atmak gibi.
- **Broadcast:** Aynı ağdaki **herkese** (bire hepsi). Hoparlörden herkese duyuru yapmak gibi. MAC adresi: `FF:FF:FF:FF:FF:FF`

Anahtar kelimeler: cat5e, cat6, utp, stp, fiber, rj45, t568a, t568b, straight-through, crossover, auto-mdix, mac adresi, oui, ethernet, emi, unicast, multicast, broadcast
