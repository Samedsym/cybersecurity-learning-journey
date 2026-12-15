# Kablolama ve Ethernet

## Ağ medyası
Veri iletişimini sağlayan kablolu ya da kablosuz ortam.
- **Bakır kablolar:** Yerel ağlarda (LAN) en sık kullanılan ortam
- **Fiber optik kablolar:** Işık hızına yakın hızda iletişim sağlar
- **Kablosuz iletim:** Veri elektromanyetik dalgalarla iletilir
- **EMI (Elektromanyetik Parazit):** Bakır kablolarda sinyali bozan dış girişim

## Bükümlü çift (twisted pair) terimleri
- **UTP (Unshielded Twisted Pair):** Ekransız bükümlü çift kablo
- **STP (Shielded Twisted Pair):** Ekranlı, parazite daha dayanıklı
- **S/FTP:** Hem çiftler hem tüm kablo ekranlı
- Ekranlama, elektriksel parazite (girişim) karşı korur

## Cat kablo standartları
- **Cat 3:** 10 Mbps, 16 MHz, 100 m, ekransız (UTP). Eski telefon ve 10Base-T ağları.
- **Cat 5:** 100 Mbps, 100 MHz, 100 m, çoğunlukla UTP. Eski Ethernet ağları (100Base-T).
- **Cat 5e:** 1 Gbps, 100 MHz, 100 m, UTP/STP. Günümüzde yaygın (Gigabit Ethernet).
- **Cat 6:** 1 Gbps (100 m) / 10 Gbps (55 m), 250 MHz, UTP veya STP. Ofisler ve modern ağlar.
- **Cat 6a:** 10 Gbps, 500 MHz, 100 m, çoğunlukla STP. Yoğun veri trafiği olan yapılar.
- **Cat 7:** 10 Gbps, 600 MHz, 100 m, tam ekranlı (S/FTP). Veri merkezleri, endüstriyel ağlar.
- **Cat 7a:** 10 Gbps (40 Gbps'e kadar), 1000 MHz, 100 m, S/FTP. Yüksek hızlı profesyonel ortamlar.
- **Cat 8:** 25-40 Gbps, 2000 MHz, 30 m, S/FTP. Veri merkezlerinde kısa mesafede yüksek hız.

## T568A / T568B kablolama
RJ-45 uçta 8 pin vardır. Fark: yeşil ve turuncu çiftler yer değiştirir.

- Pin 1 (TX+): T568A beyaz/yeşil, T568B beyaz/turuncu
- Pin 2 (TX-): T568A yeşil, T568B turuncu
- Pin 3 (RX+): T568A beyaz/turuncu, T568B beyaz/yeşil
- Pin 4: mavi (ikisinde de)
- Pin 5: beyaz/mavi (ikisinde de)
- Pin 6 (RX-): T568A turuncu, T568B yeşil
- Pin 7: beyaz/kahverengi (ikisinde de)
- Pin 8: kahverengi (ikisinde de)

### Kablo türleri
- **Straight-through (düz):** İki uç aynı standart (A-A veya B-B). Farklı türdeki cihazları bağlar (PC - switch).
- **Crossover (çapraz):** Bir uç A, diğer uç B. Aynı türdeki cihazları bağlar (PC - PC, switch - switch).
- **Auto-MDIX:** Modern cihazlar kablo türünü otomatik algılar, çoğu durumda düz kablo yeterlidir.

### TX / RX
- TX = Transmit (gönder), RX = Receive (al)
- + ve -: Bir sinyali taşıyan çiftin iki teli (biri sinyal, biri ters sinyal)
- Amaç: parazite (noise) karşı koruma. Bükümlü çift de bu amaçla kullanılır.

## Ethernet
Kablolu ağlarda veri alışverişini sağlayan teknolojidir. OSI'nin iki katmanında çalışır:
- **Fiziksel katman (Layer 1):** Elektrik sinyallerinin, kabloların ve bağlantı uçlarının standardını belirler
- **Veri bağı katmanı (Layer 2):** Verinin frame halinde nasıl paketleneceğini ve hedef cihaza nasıl gönderileceğini tanımlar

### MAC adresi
- Cihazın fiziksel adresi, ağ kartı (NIC) üzerinde yazılıdır
- 48 bit, 16'lık (hex) sayı sisteminde yazılır: 12 hex karakter (örnek: `00:60:2F:3D:32:1A`)
- İlk yarı (24 bit): **OUI**, üretici firmayı gösterir (Cisco, Intel gibi)
- İkinci yarı (24 bit): Üreticinin cihaza verdiği benzersiz numara
- Katman 2'de, yerel ağ içinde kullanılır

### Unicast, multicast, broadcast
- **Unicast:** Tek bir cihaza (bire bir)
- **Multicast:** Belirli bir gruba (bire birkaç)
- **Broadcast:** Aynı ağdaki herkese (bire hepsi). MAC adresi: `FF:FF:FF:FF:FF:FF`

Anahtar kelimeler: cat5e, cat6, utp, stp, rj45, t568a, t568b, straight-through, crossover, mac adresi, oui, ethernet, emi, fiber
