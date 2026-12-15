# CIDR ve Subnetting

## CIDR (Classless Inter-Domain Routing)
- IP adresi ve ağ büyüklüğünü birlikte yazma yöntemi: `192.168.1.0/24`
- `/24` = ilk 24 bit ağ kısmı, kalan bitler cihaz (host) kısmı
- `/24` ile `255.255.255.0` (subnet mask) aynı şeydir
- CIDR 0-32 arası her değer olabilir, 8'in katları zorunlu değil
- Neden CIDR? Sınıf sistemi çok israfa yol açıyordu (300 cihaz için C yetmiyor, B çok fazla). CIDR ile ağ ihtiyaca göre boyutlandırılır.

### Cihaz sayısı
- Host biti = 32 − CIDR
- Cihaz sayısı = 2^(host biti) − 2
- 2 adres ayrılmıştır: ağ adresi (ilk) ve broadcast (son)
- IP'nin değeri cihaz sayısını etkilemez, sadece CIDR belirler
- Örnek: `/8` → 24 host biti → 2²⁴ − 2 = 16.777.214

### Sık kullanılan CIDR değerleri
- /24: mask 255.255.255.0, 254 cihaz
- /25: mask 255.255.255.128, 126 cihaz
- /26: mask 255.255.255.192, 62 cihaz
- /27: mask 255.255.255.224, 30 cihaz
- /28: mask 255.255.255.240, 14 cihaz
- /29: mask 255.255.255.248, 6 cihaz
- /30: mask 255.255.255.252, 2 cihaz

### Mask nasıl bulunur?
Son oktette soldan her ağ biti şu değeri ekler: 128, 64, 32, 16, 8, 4, 2, 1
- /26 → 128 + 64 = 192
- /27 → 128 + 64 + 32 = 224
- Mask mantığı: ağ bitleri 1, cihaz bitleri 0 yazılır
- /26 → `11111111.11111111.11111111.11000000` → `255.255.255.192`

### Blok boyutu (atlama miktarı)
- Blok boyutu = 256 − mask'ın son oktetindeki değer
- /26 → 256 − 192 = 64 → bloklar: 0, 64, 128, 192
- /27 → 256 − 224 = 32 → bloklar: 0, 32, 64, 96, ...

### Hangi oktette bölünür?
- /1-/8: 1. oktet
- /9-/16: 2. oktet
- /17-/24: 3. oktet
- /25-/32: 4. oktet
- /8, /16, /24 oktet sınırlarıdır. Cihaz biti 8'den fazlaysa cihaz kısmı bir önceki oktete de taşar.

### Örnek: 192.168.1.72/26
- 72, .64-.127 bloğunda
- Ağ adresi: 192.168.1.64
- Kullanılabilir adresler: 192.168.1.65 - 192.168.1.126
- Broadcast: 192.168.1.127
- Cihaz sayısı: 62

### Point-to-point bağlantılar için /30
- İki ağın birbiriyle point-to-point konuştuğu bağlantılarda (özellikle WAN servislerinde) aynı ağda sadece 2 IP'ye ihtiyaç vardır
- Bu iş için en verimli maske: **/30** (2 kullanılabilir adres)

## Subnetting (alt ağlara bölme)
Büyük bir IP adres alanını daha küçük alt ağlara (subnet) bölme işlemidir.
- Neden: Broadcast alanını küçültmek, güvenlik/düzen, IP israfını azaltmak
- Anahtar kelimeler: subnetting, alt ağ, subnet, ödünç bit, cidr, flsm, vlsm

### Formüller
- Host sayısı: 2^h − 2 (h = host bit sayısı, 32 − prefix). −2: ağ adresi ve broadcast adresi.
- Subnet sayısı: 2^n (n = ödünç alınan bit)
- Blok boyutu: 256 − mask'ın son oktetindeki değer

## FLSM (Fixed Length Subnet Mask)
- Tüm alt ağlarda **aynı** subnet mask kullanılır, yani her subnette kullanılabilir host sayısı eşittir
- Zıttı: VLSM (alt ağlar farklı büyüklükte olabilir)
- Anahtar kelimeler: flsm, sabit uzunluklu subnet mask, eşit bölme

### Örnek: 192.168.1.0/24'ü en az 3 subnete bölmek
- /24 → host biti: 32 − 24 = 8 → 2⁸ − 2 = 254 host
- 2^n ≥ 3 → n = 2 (2 bit ödünç alınır, 4 subnet çıkar, 1 tanesi boş kalır)
- Yeni prefix: /26, mask: 255.255.255.192
- Her subnette host: host biti = 6 → 2⁶ − 2 = 62
- Blok boyutu: 256 − 192 = 64

Son oktetin ilk 2 biti (ödünç bit) subneti belirler:
- `00 000000` → 192.168.1.0/26 (host: .1-.62, broadcast: .63)
- `01 000000` → 192.168.1.64/26 (host: .65-.126, broadcast: .127)
- `10 000000` → 192.168.1.128/26 (host: .129-.190, broadcast: .191)
- `11 000000` → 192.168.1.192/26 (host: .193-.254, broadcast: .255)

## VLSM (Variable Length Subnet Mask)
- Her alt ağa ihtiyacına göre **farklı uzunlukta** subnet mask verilir
- FLSM'de hepsi aynı büyüklükte olduğu için IP israfı olur, VLSM'de israf azalır
- **Kural:** Her zaman en büyük ihtiyaçtan en küçüğe doğru adres dağıt
- Formül: 2^n − 2 ≥ ihtiyaç duyulan host (n = host bit sayısı), CIDR = 32 − n
- Anahtar kelimeler: vlsm, değişken uzunluklu subnet mask, router linki, /30

### Örnek: 192.168.1.0/24 ağını bölme
İhtiyaç: Pazarlama 40 PC, Muhasebe 30 PC, İK 20 PC, Teknik Destek 10 PC, router linkleri (iki router arası 2 IP).

**1) Pazarlama (40 PC)**
- 2⁶ − 2 = 62 ≥ 40 → n = 6, CIDR /26, mask 255.255.255.192
- Ağ: 192.168.1.0/26, host: .1 - .62, broadcast: .63

**2) Muhasebe (30 PC)**
- 2⁵ − 2 = 30 ≥ 30 → n = 5, CIDR /27, mask 255.255.255.224
- Kalan alandan (.64'ten itibaren): 192.168.1.64/27, host: .65 - .94, broadcast: .95

**3) İK (20 PC)**
- 2⁵ − 2 = 30 ≥ 20 → n = 5, CIDR /27
- Sonraki boş blok: 192.168.1.96/27, host: .97 - .126, broadcast: .127

**4) Teknik Destek (10 PC)**
- 2⁴ − 2 = 14 ≥ 10 → n = 4, CIDR /28, mask 255.255.255.240
- Sonraki boş blok: 192.168.1.128/28, host: .129 - .142, broadcast: .143

**5) Router linkleri (her biri 2 IP)**
- 2² − 2 = 2 ≥ 2 → n = 2, CIDR /30, mask 255.255.255.252
- İlk link: 192.168.1.144/30 (host .145 - .146, broadcast .147)
- Sonraki linkler: .148/30, .152/30, ... (her biri 4 IP'lik blok)

**Özet**
- Pazarlama: 192.168.1.0/26 (62 host)
- Muhasebe: 192.168.1.64/27 (30 host)
- İK: 192.168.1.96/27 (30 host)
- Teknik Destek: 192.168.1.128/28 (14 host)
- Router linkleri: 192.168.1.144/30 ve sonrası

**Not:** FLSM ile hepsine /26 verseydik 4 × 64 = 256 IP'nin hepsi gitmiş olurdu, router linklerine yer kalmazdı. VLSM'de .144'ten sonrası boş kaldı. Gerçek hayatta büyüme payı da bırakılır (Muhasebe'de boş host kalmadı).
