# CIDR ve Subnetting

Bu dosya: Bir ağı küçük parçalara bölmek (subnetting), CIDR gösterimi, mask hesabı, FLSM ve VLSM örnekleri.

## Neden subnetting?
Büyük bir ağı olduğu gibi kullanırsan şu sorunlar çıkar:
- **Broadcast** (herkese gönderilen mesaj) tüm cihazlara ulaşır, ağ yavaşlar
- Departmanlar birbirinden ayrılamaz (güvenlik)
- IP adresleri **israf** olur

Çözüm: Büyük ağı **alt ağlara (subnet)** bölmek. Pasta dilimlemek gibi: bir adres alanını ihtiyaca göre dilimlere ayırırsın.

## CIDR nedir?
**CIDR (Classless Inter-Domain Routing):** IP adresini ve **ağ büyüklüğünü birlikte** yazma yöntemi. Örnek: `192.168.1.0/24`
- `/24` demek: adresin **ilk 24 biti ağ kısmı**, kalan bitler **cihaz (host) kısmı**
- `/24` ile `255.255.255.0` (subnet mask) **aynı şeydir**, iki farklı yazım
- CIDR 0 ile 32 arasında her değer olabilir, 8'in katı olmak zorunda değil

Neden CIDR geldi? Eski sınıf sistemi çok israfa yol açıyordu. 300 cihazlı bir ağ için C sınıfı (254) yetmez, B sınıfı (65.534) çok fazla gelir. CIDR ile ağ **tam ihtiyaca göre** boyutlandırılır.

## Temel hesaplar

### Kaç cihaz sığar?
- **Host biti = 32 − CIDR**
- **Cihaz sayısı = 2^(host biti) − 2**
- **−2'nin nedeni:** İki adres kullanılamaz: ilk adres **ağ adresi**, son adres **broadcast** adresi
- IP'nin değeri cihaz sayısını etkilemez, sadece CIDR belirler
- Örnek: `/8` → 24 host biti → 2²⁴ − 2 = 16.777.214

### Sık kullanılan CIDR değerleri
- **/24:** mask 255.255.255.0 → 254 cihaz
- **/25:** mask 255.255.255.128 → 126 cihaz
- **/26:** mask 255.255.255.192 → 62 cihaz
- **/27:** mask 255.255.255.224 → 30 cihaz
- **/28:** mask 255.255.255.240 → 14 cihaz
- **/29:** mask 255.255.255.248 → 6 cihaz
- **/30:** mask 255.255.255.252 → 2 cihaz

### /30 neden özel?
İki router'ı birbirine bağlayan bir hatta (point-to-point, özellikle WAN'larda) sadece **2 IP** gerekir. Bu iş için en verimli maske **/30**'dur (2 kullanılabilir adres).

### Mask nasıl bulunur?
Mask'ta ağ bitleri **1**, cihaz bitleri **0** yazılır. Son oktetteki her ağ biti soldan şu değeri ekler: **128, 64, 32, 16, 8, 4, 2, 1**
- /26 → son oktette 2 ağ biti → 128 + 64 = **192** → mask 255.255.255.192
- /27 → 3 ağ biti → 128 + 64 + 32 = **224** → mask 255.255.255.224
- Bit gösterimi: /26 → `11111111.11111111.11111111.11000000`

### Blok boyutu (atlama miktarı)
- **Blok boyutu = 256 − mask'ın son oktetindeki değer**
- /26 → 256 − 192 = **64** → ağlar: 0, 64, 128, 192
- /27 → 256 − 224 = **32** → ağlar: 0, 32, 64, 96, 128, ...

Bu çok işe yarar: Blok boyutunu bildiğinde bir IP'nin hangi ağda olduğunu hemen bulursun.

### Hangi oktette bölünür?
- /1-/8: 1. oktet
- /9-/16: 2. oktet
- /17-/24: 3. oktet
- /25-/32: 4. oktet
- /8, /16, /24 oktet sınırlarıdır. Cihaz kısmı 8 bitten büyükse, bir önceki oktete de taşar.

## Adım adım: Verilen bir IP'den ağ bilgisini bulmak
Soru: `192.168.1.72/26` hangi ağda, aralığı ne?
1. /26 → host biti 6 → blok boyutu 256 − 192 = **64**
2. Ağlar: .0, .64, .128, .192
3. 72, **.64** ile **.127** arasında kalır
4. **Ağ adresi:** 192.168.1.64
5. **Kullanılabilir adresler:** 192.168.1.65 - 192.168.1.126
6. **Broadcast:** 192.168.1.127
7. **Cihaz sayısı:** 62

## FLSM (Fixed Length Subnet Mask)
**Tüm alt ağlarda aynı** subnet mask kullanılır. Yani her subnet'in büyüklüğü eşittir. Pastayı eşit dilimlere kesmek gibi.
- Zıttı: VLSM (alt ağlar farklı büyüklükte olabilir)
- Dezavantaj: Küçük bir ihtiyaç için de büyük bir dilim ayrılır, adres israfı olur

### Formüller
- Subnet sayısı: **2^n** (n = ödünç alınan bit)
- Host sayısı: **2^h − 2** (h = kalan host biti)
- Blok boyutu: **256 − mask'ın son oktetindeki değer**

### Örnek: 192.168.1.0/24'ü en az 3 subnete bölmek
1. /24 → host biti 8 → 2⁸ − 2 = 254 host
2. 2^n ≥ 3 koşulu için n = 2 (2 bit **ödünç alınır**, 4 subnet çıkar, 1'i boş kalır)
3. Yeni prefix: /26 (24 + 2), mask **255.255.255.192**
4. Her subnet'te host: host biti 6 → 2⁶ − 2 = **62**
5. Blok boyutu: 256 − 192 = **64**

Son oktetin ilk 2 biti (ödünç bitler) subnet'i belirler:
- `00 000000` → **192.168.1.0/26** (host: .1-.62, broadcast: .63)
- `01 000000` → **192.168.1.64/26** (host: .65-.126, broadcast: .127)
- `10 000000` → **192.168.1.128/26** (host: .129-.190, broadcast: .191)
- `11 000000` → **192.168.1.192/26** (host: .193-.254, broadcast: .255)

## VLSM (Variable Length Subnet Mask)
Her alt ağa **ihtiyacına göre farklı büyüklükte** mask verilir. Pastayı herkesin iştahına göre farklı boyda dilimlemek gibi. FLSM'de hepsi aynı olduğu için adres boşa gidiyordu, VLSM'de israf azalır.

**Kural: Her zaman en büyük ihtiyaçtan en küçüğe doğru adres dağıt.**
**Formül:** 2^n − 2 ≥ ihtiyaç duyulan host sayısı (n = host bit sayısı). **CIDR = 32 − n.**

### Örnek: 192.168.1.0/24 ağını bölmek
İhtiyaç: Pazarlama 40 PC, Muhasebe 30 PC, İK 20 PC, Teknik Destek 10 PC, ayrıca router bağlantıları (iki router arası 2 IP).

**1) Pazarlama (40 PC), en büyük olan ilk**
- 2⁶ − 2 = 62 ≥ 40 → n = 6 → **/26**, mask 255.255.255.192
- Ağ: **192.168.1.0/26**, host: .1 - .62, broadcast: .63

**2) Muhasebe (30 PC)**
- 2⁵ − 2 = 30 ≥ 30 → n = 5 → **/27**, mask 255.255.255.224
- Kalan alanın başından (.64): **192.168.1.64/27**, host: .65 - .94, broadcast: .95

**3) İK (20 PC)**
- 2⁵ − 2 = 30 ≥ 20 → n = 5 → **/27**
- Sonraki boş blok: **192.168.1.96/27**, host: .97 - .126, broadcast: .127

**4) Teknik Destek (10 PC)**
- 2⁴ − 2 = 14 ≥ 10 → n = 4 → **/28**, mask 255.255.255.240
- Sonraki boş blok: **192.168.1.128/28**, host: .129 - .142, broadcast: .143

**5) Router bağlantıları (her biri 2 IP)**
- 2² − 2 = 2 ≥ 2 → n = 2 → **/30**, mask 255.255.255.252
- İlk bağlantı: **192.168.1.144/30** (host .145 - .146, broadcast .147)
- Sonrakiler: .148/30, .152/30, ... (her biri 4 IP'lik blok)

**Özet:**
- Pazarlama: 192.168.1.0/26 (62 host)
- Muhasebe: 192.168.1.64/27 (30 host)
- İK: 192.168.1.96/27 (30 host)
- Teknik Destek: 192.168.1.128/28 (14 host)
- Router bağlantıları: 192.168.1.144/30 ve sonrası

**Neden VLSM daha iyi?** FLSM ile hepsine /26 verseydik 4 × 64 = 256 IP'nin hepsi gitmiş olurdu, router bağlantılarına yer kalmazdı. VLSM'de .144'ten sonrası boş kaldı. Gerçek hayatta büyüme payı da bırakılır (burada Muhasebe'de boş host kalmadı, bu riskli).

Anahtar kelimeler: subnetting, alt ağ, subnet mask, cidr, flsm, vlsm, ödünç bit, blok boyutu, broadcast adresi, ağ adresi, /30
