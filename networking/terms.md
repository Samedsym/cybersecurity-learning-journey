# Network Terms Notes

## Network Topologies

| Topology      | Low cost | Easy setup | Speed | Reliability | Scalability |
|---------------|----------|------------|-------|-------------|-------------|
| Bus (Yol)     | +        | +          | -     | -           | -           |
| Star (Yıldız) | ~        | +          | +     | ~ (center)  | +           |
| Ring (Halka)  | -        | ~          | ~     | -           | ~           |
| Tree (Ağaç)   | ~        | -          | +     | ~           | +           |
| Mesh (Örgü)   | -        | -          | +     | +           | ~           |

+ good   ~ medium   - weak

- Bus: tüm cihazlar tek kabloyu paylaşır.
- Star: tüm cihazlar merkezdeki bir switch'e bağlanır, merkez bozulursa ağ durur.
- Ring: her cihaz iki komşusuna bağlanır, halka oluşur.
- Tree: yıldız yapılarının hiyerarşik birleşimi.
- Mesh: cihazlar birçok (ya da tüm) diğer cihazla bağlanır, yedek yol çoktur ama maliyet yüksektir.

## Standards (IEEE)

IEEE standartları yayımlayan bir kuruluştur (Wi-Fi için 802.11, Ethernet için 802.3).
Standartlar, farklı üreticilerin cihazlarının birbiriyle uyumlu çalışmasını sağlar.

## Wi-Fi (IEEE 802.11)

802.11, kablosuz yerel ağlar (WLAN) için standart ailesidir.

| Standard | Name   | Band        |
|----------|--------|-------------|
| b        | -      | 2.4 GHz     |
| g        | -      | 2.4 GHz     |
| n        | Wi-Fi 4| 2.4 / 5 GHz |
| ac       | Wi-Fi 5| 5 GHz       |
| ax       | Wi-Fi 6| 2.4 / 5 GHz |

- Yeni standart genelde daha hızlıdır.
- 2.4 GHz: menzil uzun, daha yavaş, kalabalık.
- 5 GHz: menzil kısa, daha hızlı.

## Wi-Fi security

- WEP: eski ve kırılabilir, kullanma.
- WPA: zayıf, eski.
- WPA2: hâlâ yaygın.
- WPA3: en yeni ve en güçlü.
- Open network: şifresiz ağda trafik sniff edilebilir (izlenebilir).

## ISP (İSS)
İnternet Servis Sağlayıcı. İnternet bağlantısını ve genelde bir public IP adresini sağlar.
Örnek: Türk Telekom, Turkcell Superonline.

## Wan Topology

Point to Point: İki konum arasında doğrudan bağlantı kurar.
+ Güvenilir ve hızlı.
- Yüksek maliyet ve yalnızca iki noktayı bağlar.
Örn: Banka atm'siyle merkez sunucu arasındaki bağlantı.

Hub and Spoke
Bir Hub router'ı tüm spoke routerlara tek arayüz üzerinden bağlanır.
Spoke'lar yalnızca hub aracılığıyla iletişim kurar.
+ Maliyet düşük.
- Hub router arızalanırsa tüm hata düşer.

Dual homed
Bir ağ iki farklı servis sağlayıcısına bağlanır
+ Kesintisiz hizmet, yüksek erişebilirlik
- Yüksek maliyet ve karışıklık

Fully Meshed
Tüm site'lar birbirine bağlanır.

Partially Meshed
Site'lar seçici olarak bağlanır. Hepsi birbirine bağlı değildir.

Carrier
Servis sağlayıcı ve müşteri arasındaki fiziksel bağlantıyı yapan şirket.
(Fiber hat,kablolar...)

Single-Carrier
Tek ISS ile çalışır. Yedeklilik yok.
Dual-Carrier
İki farklı ISS var. Yedeklilik var. Karmaşık yönetim, daha fazla maliyet.


## İletişimin Temelleri
1. Gönderen / Kaynak 'Source'
2. Ortam Transmission Media
3. Alıcı / Heded 'Receiver'

Ön İletişim = Handshake

### Protokol Yığını

HTTP: Hypertext Transfer Protocol
Web sunucusu ile istemcisi arasındaki etkileşimi yönetir.

TCP: Bireysel veri alışverişlerini yönetir.

IP: Mesajların göndericiden alıcıya ulaştırılmasında sorumludur.

Ethernet: Aynı yerel ağ 'LAN' üzerindeki iki ağ kartı arasında mesaj iletimini sağlar

## OSI (Open System Interconnection)
### SENDER
7-Application/Uygulama: İşlemden işleme iletişim için kullanılan protokolleri içerir.
6-Presentation/Sunum: Uygulama katmanı servisleri arasında aktarılan verilerin ortak temsilini sağlar.
5-Session/Oturum: Sunum katmanına iletişim diyaloğunu organize etme ve veri değişimini yöentme servislerini sunar.
4-Transport/Taşıma: Uç cihazlar arasındaki bireysel iletişimler için veriyi segmentlere ayırma, aktarma ve yeniden birleştirme servislerini tanımlar.
3-Network/Ağ: Tanımlanmış uç cihazlar arasında veri parçalarının ağ üzerinden değişimini sunar
2-Data Link/Veri Bağı: Ortak bir medya üzerinden cihazlar arasında veri çerçevelerini değişim yöntemlerini tanımlar
1-Physical: Mekanik, elektriksel, işlevsel ve prosedürel yöntemlerle bit iletimini başlatma, sürdürme ve sondanlardırma için fiziksel bağlantıları tanımlar.

### RECEIVER
1-2-3-4-5-6-7


Üst katmanlar 7-6-5
Alt katmanlar 4-3-2-1

## OSI & TCP/IP Reference Models

| OSI Layer | OSI Name     | TCP/IP Layer        |
|-----------|--------------|---------------------|
| 7         | Application  |                     |
| 6         | Presentation | Application         |
| 5         | Session      |_____________________|
| 4         | Transport    | Transport __________|
| 3         | Network      | Internet  __________|
| 2         | Data Link    |                     |
| 1         | Physical     | Network Access      |

- OSI 7 katmanlı, TCP/IP 4 katmanlı bir modeldir.
- TCP/IP'de Application, OSI'nin üst 3 katmanını (7, 6, 5) tek başına karşılar.
- TCP/IP'de Network Access, OSI'nin alt 2 katmanını (2, 1) birlikte karşılar.
- OSI teorik referans modeldir, TCP/IP internetin gerçekte kullandığı modeldir.

## Ağ Medyası
Veri iletişimini sağlayan kablolu veya kablosuz ortam.

Bakır Kablolar: En sık kullanılan alan yerel ağlar(LAN).
Fiber Optik Kablolar: Işık hızına yakın bi hızda iletişim sağlar.
Kablosuz İletim:Verinin elektromanyetik dalgalar aracılığıyla iletilmesini sağlar.

### Terms Note 
Elektromanyetik Parazit = EMI

## Cat Cable Standards

| Category | Max speed               | Bandwidth | Max distance | Shielding       |
|----------|-------------------------|-----------|--------------|-----------------|
| Cat 3    | 10 Mbps                 | 16 MHz    | 100 m        | None (UTP)      |
| Cat 5    | 100 Mbps                | 100 MHz   | 100 m        | Mostly UTP      |
| Cat 5e   | 1 Gbps                  | 100 MHz   | 100 m        | UTP / STP       |
| Cat 6    | 1G (100 m) / 10G (55 m) | 250 MHz   | 100 m / 55 m | UTP or STP      |
| Cat 6a   | 10 Gbps                 | 500 MHz   | 100 m        | Mostly STP      |
| Cat 7    | 10 Gbps                 | 600 MHz   | 100 m        | Full (S/FTP)    |
| Cat 7a   | 10 Gbps (up to 40)      | 1000 MHz  | 100 m        | S/FTP           |
| Cat 8    | 25-40 Gbps              | 2000 MHz  | 30 m         | S/FTP           |

## Where each is used

- Cat 3: eski telefon ve 10Base-T ağları.
- Cat 5: eski Ethernet ağları (100Base-T).
- Cat 5e: günümüzde yaygın (Gigabit Ethernet).
- Cat 6: ofisler ve modern ağlar.
- Cat 6a: yoğun veri trafiği olan yapılar.
- Cat 7: veri merkezleri, endüstriyel ağlar.
- Cat 7a: yüksek hızlı profesyonel ortamlar.
- Cat 8: veri merkezleri, kısa mesafede yüksek hız.

## Key terms
- UTP (Unshielded Twisted Pair): ekransız bükümlü çift kablo.
- STP (Shielded Twisted Pair): ekranlı, parazite daha dayanıklı.
- S/FTP: hem çiftler hem tüm kablo ekranlı.
- Ekranlama, elektriksel parazite (girişim) karşı korur.

## Cabling (T568A / T568B)

| Pin | Signal | T568A          | T568B          |
|-----|--------|----------------|----------------|
| 1   | TX+    | White/Green    | White/Orange   |
| 2   | TX-    | Green          | Orange         |
| 3   | RX+    | White/Orange   | White/Green    |
| 4   |        | Blue           | Blue           |
| 5   |        | White/Blue     | White/Blue     |
| 6   | RX-    | Orange         | Green          |
| 7   |        | White/Brown    | White/Brown    |
| 8   |        | Brown          | Brown          |

Fark: yeşil ve turuncu çiftler yer değiştirir.

- Straight-through (düz): iki uç aynı standart (A-A veya B-B). Farklı cihazları bağlar (PC - switch).
- Crossover (çapraz): bir uç A, diğer uç B. Aynı cihazları bağlar (PC - PC, switch - switch).
- Auto-MDIX: modern cihazlar kablo türünü otomatik algılar.

## TX / RX
TX = Transmit (gönder), RX = Receive (al).
+ ve - : bir sinyali taşıyan çiftin iki teli (biri sinyal, biri ters sinyal).
Amaç: parazite (noise) karşı koruma. Bükümlü çift (twisted pair) de bunun için.

Throughput(Verim): Ağ tıkanıklığı, yönlendirme gecikemeleri veya donanım sınırlandırmaları nedeniyle gerçekleşen tüm olayları'da hesaplayarak gerçekte ağ üzerinden geçen veri miktarını gösterir.
Goodput(Net Veri Verimi): Throughput'dan TCP başlıkları gibi ek verileri çıkararak geriye kalan net veriyi gösterir.

## Ağ Bileşenleri
Cihazlar(Devices)
İletim Ortamı (Networking Media)
Services

### Üç Katmanlı Ağ Mimarisi (Three-Tier Architecture)
Acces Layer: Cihazların ağa fiziksel olarak bağlandığı ilk noktadır."Access switch"
Görevleri:
VLAN erişimis ağlamak. 
Son kullanıcıyı ağa bağlamak.
Port Güvenliği, MAC filtreleme vb. temel güvenlik kontrolleri

Distribution Layer:Access switch’leri toplar, aralarındaki trafiği yönlendirir, kuralları uygular. "Router, Layer 3 Switch"

Core Layer:	Ağın omurgası, en yüksek hızda ve kesintisiz taşır "Güçlü Core Switch, Router"

<<<<<<< HEAD
## OSI Reference Model

| No | Layer        | Görevi                                   | PDU                | Cihaz                  |
|----|--------------|------------------------------------------|--------------------|------------------------|
| 7  | Application  | Uygulamalara ağ servisi sağlar           | Data               | Default Gateway        |
| 6  | Presentation | Veri dönüşümü, şifreleme, sıkıştırma     | Data               | Default Gateway        |
| 5  | Session      | Oturum açar, yönetir, kapatır            | Data               | Default Gateway        |
| 4  | Transport    | Veriyi parçalar, uçtan uca taşır         | Segment / Datagram | Default Gateway        |
| 3  | Network      | IP adresleme ve yönlendirme              | Packet             | Router, L3 Switch      |
| 2  | Data Link    | MAC ile komşuya teslim, hata tespiti     | Frame              | Bridge, L2 Switch, NIC |
| 1  | Physical     | Bitleri sinyal olarak iletir             | Bit                | Repeater, Hub          |

- 7-5: host layers (ana bilgisayar katmanları), 4-1: media layers (ortam katmanları).
- PDU (Protocol Data Unit): verinin bir katmanda aldığı biçim ve ona verilen isim.
- Encapsulation: veri yukarıdan aşağıya inerken her katman kendi header'ını ekler.
- Decapsulation: alıcı tarafta her katman kendi header'ını çıkarır.
- Sıra: Data -> Segment -> Packet -> Frame -> Bit.
- Cihazlar: Router = Layer 3, Switch = Layer 2, Hub = Layer 1.
- Hafıza cümlesi (7 -> 1): All People Seem To Need Data Processing.

Kısacası: üstte uygulama, ortada taşıma ve adresleme, altta fiziksel iletim. Aynı veri her katmanda farklı bir PDU adıyla sarılır.

## PDU (Protocol Data Unit)
Verinin bir katmanda aldığı biçim ve ona verilen isimdir.
Encapsulation: yukarıdan aşağıya her katman kendi header'ını ekler.
Decapsulation: alıcı tarafta her katman kendi header'ını çıkarır.

Data (7-5) -> Segment/Datagram (4) -> Packet (3) -> Frame (2) -> Bit (1)

Kısacası: aynı veri, her katmanda farklı bir isimle sarılır.
=======
### Uç Cihaz Adreslemesi
IP Adresi: Cihazın ağ üzerindeki kimliğidir.Hostu tanımlar.
Alt Ağ Maskesi (Subnet Mask): Cihazın bağlı olduğu ağı tanımlar.
Varsayılan Ağ Geçidi (Default Gateway): Cihazın internete veya başka uzak ağlara erişmek için kullandığı yönlendirici cihazı tanımlar.
DNS: Domain Name System. Alan adlarını IP adreslerine çeviren sistemdir.

## Ethernet
### Kablolu Ağ Teknolojisi

Kablolu ağlar üzerinden veri alışverişi yapmasını sağlayan teknolojidir. 
OSI modelinin iki katmanında çalışır:
Fiziksel Katman(Layer 1): Elektrik sinyallerinin, kabloların, bağlantı uçlarının standartını belirler.
Veri Bağlantı Katmanı(Layer 2): Verinin frame halinde nasıl paketleneceğini ve hedef cihaza nasıl gönderileceğini tanımlar.

### Ethernet MAC Adresi
Cihazın fiziksel adresidir. 48 Bitlik adrestir. 16lık sayı sisteminde yazılmıştır. Ağ birim kartının üzerinde yazılıdır.

### MAC Address Format
48 bit = 12 hex digit (örnek: 00:60:2F:3D:32:1A).
- İlk yarı (24 bit): OUI, üretici firmayı gösterir (Cisco, Intel gibi).
- İkinci yarı (24 bit): üreticinin cihaza verdiği benzersiz numara.
- first half = vendor, second half = device.

## Unicast / Multicast / Broadcast
- Unicast: tek bir cihaza gönderilen mesaj (bire bir).
- Multicast: belirli bir gruba gönderilen mesaj (bire birkaç).
- Broadcast: aynı ağdaki herkese gönderilen mesaj (bire hepsi).
  MAC adresi: FF:FF:FF:FF:FF:FF
- Bir cihaz, bir grup ya da herkes.

## DHCP
Ağa bağlanan cihaza IP adresini otomatik verir (IP, subnet mask, gateway, DNS).
Kısacası: otomatik IP dağıtımı.

## ARP
IP adresinin MAC adresini bulur. Soru broadcast ile gider, cevap unicast ile döner.
Kısacası: "Bu IP kimde?" sorusu.

# IP
## OSI Referans Modeli

7 katmanlı modeldir. Her katmanın görevi, veri birimi (PDU) ve cihazı vardır.
### Katmanlar

- **7. Uygulama:** Kullanıcı uygulamalarına servis sağlar. PDU: Veri. Cihaz: Ağ Geçidi.
- **6. Sunum:** Veriyi dönüştürür, yeniden düzenler. PDU: Veri. Cihaz: Ağ Geçidi.
- **5. Oturum:** Oturum oluşturur, yönetir, durdurur. PDU: Veri. Cihaz: Ağ Geçidi.
- **4. Taşıma:** Veriyi paket boyutunda parçalara böler. PDU: Segment / Datagram. Cihaz: Ağ Geçidi.
- **3. Ağ:** Mantıksal adresleme (IP) ve yönlendirme. PDU: Paket. Cihaz: Router, L3 Switch.
- **2. Veri Bağı:** Çerçeveleme, fiziksel adresleme (MAC), hata tespiti. PDU: Çerçeve. Cihaz: Bridge, L2 Switch, NIC.
- **1. Fiziksel:** Veriyi bit olarak iletir (kablo/medya). PDU: Bit. Cihaz: Repeater, Hub.

## Notlar

- **Ana Bilgisayar katmanları:** 5-7
- **Ortam katmanları:** 1-4 (slayttaki gruplama; bazı kaynaklar Taşıma'yı ana bilgisayar katmanına dahil eder)
- **Veri birimi sırası (1 → 7):** Bit → Çerçeve → Paket → Segment/Datagram → Veri

## Network Layer 3
IP bilgisayar ağlarında verilen iletimini sağlayan temel protokollerden biridir.

-IP verileri küçük paketlere ayırır
-Her paketin header'ında kaynak ve hedefin IP adresi bulunur.
-Paketler ağlar arasında router aracılığıyla iletilir.

## Protokol
IPv4: Taşıma katmanından gelen ileti parçalarını alır, bu iletiler paketler haline getirilir, paketleri adresler ve ağ üzerinde uçtan uca teslimat için yönlendirir. 32 bitlik adres yapısı kullanır

IPv6: IPv4'e benzer ama 128 bitlik adres yapısına sahiptir.IPsec desteği, Multicast desteği.
Genişletilmiş Adres Alanı: 128 Bit adresler
Dahili Güvenlik: IPsec
Daha İyi Çoklu Yayın: Multicast

NAT(Ağ adresi çevirici): private bir ağdaki IPv4 adreslerini global olarak benzersiz olan public IPv4 adreslerine çevirir.

## IP Özellikleri
Düşük ek yükle tasarlanmış bir protokoldür.

Connectionless: Veri paketlerini göndermeden önce hedefle bağlantı kurulmaz.
Best Effort: IP doğası gereği güvenilmezdir çünkü paket teslimi garanti edilmez. TCP gibi üst katmanlara bırakır.
Media Independent: Veriyi taşıyan ortamdan bağımsızdır. Esnek ve uyumludur.

MTU(Maximum Transmission Unit): Bir ağ bağlantısından tek seferde gönderilebilecek en büyük paket boyutudur, bayt cinsinden ölçülür.Ethernette standard MTU 1500 bayttır. IP paketinin header dahil alabileceği en büyük boyuttur.

MTU: IP paketinin en büyük boyutu (Layer3).
MSS: TCP'nin tek segmentte taşıyabileceği veri boyutu. Yaklaşık olarak MTU -40bayt (20 bayt IP+20 bayt TCP başlığı), yani ethernette 1460 bayt.

CIDR: Classes Inter Domain Routing

# IP Adres Sınıfları

> Kaynak: BTK Akademi, Bilgisayar Ağlarına Giriş

## Oktet
- IPv4 adresi 32 bittir, 4 oktete bölünür. Oktet = 8 bit.
- Her oktet 0-255 arasındadır (2^8 = 256 değer).
- Örnek: `192.168.1.25` → 1. oktet 192, 4. oktet 25.

## Sınıflar
Sınıfı IP'nin **ilk sayısı (ilk oktet)** belirler. CIDR belirlemez.

- **A:** 1-126, varsayılan /8, 16.777.214 cihaz, çok büyük ağlar
- **B:** 128-191, varsayılan /16, 65.534 cihaz, orta büyük ağlar
- **C:** 192-223, varsayılan /24, 254 cihaz, küçük ağlar
- **D:** 224-239, multicast (grup yayını)
- **E:** 240-255, deneysel, kullanılmaz
- **127.x.x.x:** loopback (cihazın kendisi), örn. 127.0.0.1

## Sabit bit deseni
İlk 0'a kadar kaç tane 1 varsa sınıf odur:
- A: `0xxxxxxx`
- B: `10xxxxxx`
- C: `110xxxxx`
- D: `1110xxxx`

## Özel (private) aralıklar
İç ağlarda kullanılır, internete doğrudan çıkmaz. Sınıftan bağımsız bir konudur.
- `10.0.0.0/8` (A)
- `172.16.0.0/12` (B)
- `192.168.0.0/16` (C)

Bunların dışındaki adresler genel (public) adrestir.

## Not
- Sınıf sistemi artık kullanılmıyor, yerini CIDR aldı. Sınavlarda ve terimlerde hâlâ geçiyor.
- Sınıf = IP'nin ilk sayısı. Özel/genel = ayrı bir konu.

# CIDR ve Subnetting

## CIDR nedir?
- IP adresi ve ağ büyüklüğünü birlikte yazma yöntemi: `192.168.1.0/24`
- `/24` = ilk 24 bit ağ kısmı, kalan bitler cihaz (host) kısmı.
- `/24` ile `255.255.255.0` (subnet mask) aynı şeydir.
- CIDR 0-32 arası her değer olabilir, 8'in katları zorunlu değil.

## Cihaz sayısı
- Host biti = 32 - CIDR
- Cihaz sayısı = 2^(host biti) - 2
- 2 adres ayrılmıştır: ağ adresi (ilk) ve broadcast (son).
- IP'nin değeri cihaz sayısını etkilemez, sadece CIDR belirler.
- Örnek: `/8` → 24 bit → 2^24 - 2 = 16.777.214

## Sık kullanılan CIDR'lar
- /24: mask 255.255.255.0, 254 cihaz
- /25: mask 255.255.255.128, 126 cihaz
- /26: mask 255.255.255.192, 62 cihaz
- /27: mask 255.255.255.224, 30 cihaz
- /28: mask 255.255.255.240, 14 cihaz
- /29: mask 255.255.255.248, 6 cihaz
- /30: mask 255.255.255.252, 2 cihaz

## Mask nasıl bulunur?
Son oktette soldan her ağ biti şunu ekler: 128, 64, 32, 16, 8, 4, 2, 1
- /26 → 128 + 64 = 192
- /27 → 128 + 64 + 32 = 224
## Mask mantığı
- Mask: ağ bitleri 1, cihaz bitleri 0 olarak yazılır.
- /26 → 11111111.11111111.11111111.11000000 → 255.255.255.192

## Blok boyutu (atlama miktarı)
- Blok boyutu = 256 - mask
- /26 → 256 - 192 = 64 → bloklar: 0, 64, 128, 192
- /27 → 256 - 224 = 32 → bloklar: 0, 32, 64, 96...

## Hangi oktette bölünür?
- /1-/8: 1. oktet
- /9-/16: 2. oktet
- /17-/24: 3. oktet

- /25-/32: 4. oktet
- Cihaz biti 8'den fazlaysa cihaz kısmı bir önceki oktete de taşar.

## Örnek: 192.168.1.72/26
- 72, .64-.127 bloğunda
- Ağ adresi: 192.168.1.64
- Kullanılabilir: 192.168.1.65 - 192.168.1.126
- Broadcast: 192.168.1.127
- Cihaz sayısı: 62

## Neden CIDR?
Sınıf sistemi çok israfa yol açıyordu (300 cihaz için C yetmiyor, B çok fazla). CIDR ile ağ ihtiyaca göre boyutlandırılır.

## Alt Ağ Maskesi(Subnet Mask)
IP adresi , network, host kısımlardan oluşmaktadır.
Network adresi, belirli bir ağa ait olan tüm cihazların grup adresidir.
Host adresi ise o ağdaki belirli bir cihaza ait benzersiz adrestir.

### Not: 
/30 iki network'ün birbiri ile point to point konuştuğu (özellikle WAN servislerinde) aynı networke sadece 2 tane IP adresine ihtiyaç duyulur.

P2P için kullanılabilecek en verimli IP maskesi CIDR gösterimi = /30

## Private IP - Public IP
IANA (Internet Assign Numbers Authority) Dünyayı 5 bölgeye ayırarak Regional Internet Registry (RIR) firmaları aracılığı ile IP adreslerini dağıtmıştır. RIR olarak bilinen kuruluşlar:
ARIN: Kuzey Amerika
LACNIC: Latin Amerika
RIPE: Avrupa
AFRINIC: Afrika
APNIC: Asya Pasifik

### 127.0.0.1 - Loopback Adress
Cihazın kendi ağ arabirim kartı üzerinden döner. TCP/IP protokolleri üzeirnden iç yolun çalıştığını doğrulamak için test amacıyla kullanılır.

### APIPA - Automatic Private IP Addressing
169.254.x.y
255.255.0.0 subnet mask
Yönlendirelemez
Link Localde kalmayı sağlar.

# Özel (Private) ve Genel (Public) IP

## Özel IP (LAN, iç arayüz)
- Yerel ağın içinde kullanılır, örnek: 192.168.1.1
- Aralıklar: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- Benzersiz olmak zorunda değil, farklı ağlarda aynı olabilir.
- İnternette doğrudan kullanılamaz.
!! 10.0.0.0 - 10.255.255.255
172.16.0.0 - 172.31.255.255
192.168.0.0 - 192.168.255.255

## Genel IP (WAN, dış arayüz)
- İnternette kullanılır, örnek: 84.15.186.115
- ISP verir.
- Dünyada benzersizdir.
- İnternetten ulaşılabilir.

## Diyagram
- Üç ağın da iç adresi aynı (192.168.1.1), ama WAN tarafında farklı genel IP'leri var.
- Özel IP'ler çakışmaz, çünkü her biri kendi ağının içinde kalır.

## Interface (Arayüz)
- Router'ın ağa bağlandığı bağlantı noktası. Her arayüzün kendi IP'si olur.
- **Internal interface (iç arayüz):** Router'ın LAN'a bakan tarafı, özel IP taşır.
- **External interface (dış arayüz):** Router'ın internete (WAN) bakan tarafı, genel IP taşır.

## LAN ve WAN
- LAN (Local Area Network): Yerel ağ, evin ya da iş yerinin iç ağı.
- WAN (Wide Area Network): Geniş ağ, internet tarafı.

## Note
- Özel IP: farklı ağlarda aynı olabilir (herkesin kendi ağı var).
- Genel IP: dünyada benzersiz, her ağın (evin) bir tane, o ağdaki tüm cihazlar internete bu IP ile çıkar.

# IPv6 Adresleme Temelleri
### 16lık Sistem
A=10, B=11, C=12, D=13, E=14, F=15

## Yazma Kuralları
Baştaki sıfırları atla > 0db8 = db8, 0000 = 0

Çift İki Nokta > tamamı sıfırlardan oluşan bir  veya daha fazla 16 bitlik hextet'lik ardışık bir diziyi temsil etmek için kullanılabilir.(Sadece bir kere kullanılabilir)
2001:db8:cafe:1:0:0:0:1 = 2001:db8:cafe:1::1

## IPv6 Adres Tipleri
Unicast: one to one
Multicast: one to many
Anycast: En yakın cihaza yönlendirir.
IPv6'da broadcast yoktur. Multicast broadcast'le benzer işlev görür.

## IPv6 Prefix Length
IPv6 önek uzunluğu 0 ile 128 arasında bir değere sahip olabilir.
Önerilen önek uzunluğu /64'tür.

### Global Unicast Addres (GUA)
Genel IPv4 adreslerine benzer. İnternette yönlendirilebilen, kürsel olarak bnezersiz adreslerdir.
### Link-Local Adress (LLA)
APIPA'ya benzer. Her IPv6 destekli cihaz için gereklidir ve aynı yerel bağlantı üzerindeki diğer cihazlarla iletişim kurmak için kullanılır. LLAs (Yerel Bağlantı Adresleri) yönlendirilemez ve yalnızca bulundukları link ile sınırlıdır.

### GUA
İlk üç biti 001 olan.2000::/3 
IPv4'teki public adreslere benzer, dışarıya açık, benzersiz ve internette yönlendirilir.
### LLA
Prefix'i fe80::/10
Sadece aynı fiziksel ağ segmenti içinde geçerlidir yani bir switch veya Wi-Fi ağı gibi yerel bağlantıda.
Otomatik olarka oluşturulur.Genellikle MAC adresinden türetilir, EUI-64 yöntemiyle. Routerlar tarafından yönlendirilemez.
### EUI-64
48 Bitlik MAC adresini ortadan ikiye böl.
Araya FF:FE ekle (64 bit olur)
İlk baytın 7.bitini ters çevir.4 

### Loopback (::1/128)
Cihazın kendini test etmesi veya kendi servislerine erişmesi için kullanılır. Trafik cihazdan dışarı çıkmaz, kendi kendine döner. Her IPv6 cihazında zorunludur.

### Unspecified Address (::/128)
Tüm bitler sıfır.
IPv4'teki 0.0.0.0'a benzer.
Amaç: Adresin henüz atanmadığını veya bilinmediğini belirtir. Bir cihaz IP isteği yaparken kaynak adres olarak kullanır. Gerçek iletişimde kullanlmaz.

### Unique Local (ULA -Unique Local Adresses)
IPv6'nın private adresi.IPv4'teki 10.x / 192.168.x gibi.
fc00::/7 - fdff::/7 arası.
Organizasyonlar arası benzersiz yerel adresler için tasarlanmış. Rastgele oluşturulur.(40-bit global ID ile) internette yönlendirilmez, ama farklı siteler arasında çakışma olmaz.(Global uniqueness sağlar).

### Neden /3, /7, /10?

Prefix uzunluğu, adresin türünü baştaki sabit bitlerle belirler. Böylece router'lar ve cihazlar adresi hızlıca sınıflandırır.

- **/3 → GUA (Global Unicast Address)**
  - İlk 3 bit `001` olmak zorunda.
  - Aralık: `2000::/3` – `3fff::/3`

- **/7 → ULA (Unique Local Address)**
  - İlk 7 bit `1111110`.
  - Aralık: `fc00::/7` – `fdff::/7`

- **/10 → LLA (Link-Local Address)**
  - İlk 10 bit `1111 1110 10`.
  - Aralık: `fe80::/10` – `febf::/10`

- Kısaca: prefix uzunluğu büyüdükçe daha fazla bit sabit olur, adres türü daha dar bir aralığa iner (/3 geniş, /10 dar).

### IPv4 ve IPv6 Geçiş Yöntemleri

IPv4'ten IPv6'ya geçiş bir anda olmadığı için üç yöntem kullanılır:

- **Çift Yığın (Dual Stack):** Cihaz hem IPv4 hem IPv6 protokol yığınını aynı anda çalıştırır.
- **Tünelleme (Tunneling):** IPv6 paketi, bir IPv4 paketinin içine kapsüllenerek IPv4 ağı üzerinden taşınır.
- **Çeviri (Translation):** NAT64 ile IPv6 cihazlar IPv4 cihazlarla iletişim kurar. IPv4'teki NAT'a benzer bir çeviri yapılır.

### Embedded IPv4
IPv6'ya IPv4 adreslerini gömmek için kullanılan geçiş mekanizmalarıdır. Artık kullanılmıyor.

## Dinamik Adresleme
IPv4 adresleri, Dinamik Bilgisayar Yapılandırma Protokolü (DCHP) olarak bilinen uygulama protokolü aracılığıyla uç cihazlara dinamik olarak atanabilir.
DHCP IPv4, adresi, alt ağ maskesi, varsayılan ağ geçidi ve diğer yapılandırma bilgileri gibi adresleme bilgilerini otomatik olarak atar.Bir ana bilgisayara kalıcı olarak atanmaz, yalnızca belirli bir süre için kiralanır.

### DHCP Sunucuları ve Relay
- DHCP istemcisi IP isterken broadcast gönderir. Router'lar broadcast'i geçirmez.
- DHCP sunucusu LAN dışındaysa **DHCP Relay Agent** gerekir.
- Relay Agent (genelde router), istemcinin broadcast'ini sunucuya unicast olarak iletir ve cevabı geri taşır.

### DHCPv4 Operasyonu
İstemci, broadcast mesajı kullanarak bir DHCPDISCOVER mesajı gönderir.
DHCP Client      DHCP Server
1-DHCP Discover  2-DHCP OFFER
3-DHCP Request   4-DHCP Acknowledgement

## Sayı Sistemleri
### Binary
Donanımın Elektriksel Yapısı
Ağ Adreslemesi (IP Adresleri)
Basitlik ve Güvenilirlik
Hesaplama Verimliliği
Boolean Mantığı
Evrensel Standart
Veri Depolama ve İşleme

## Ağlar Arası İletişim

### İntranet ve Extranet
- İntranet: kuruluşun iç ağı, sadece yetkili kullanıcılar (çalışanlar) erişir.
- Extranet: kuruluşun dış paydaşlara (ortak, tedarikçi, müşteri) kontrollü erişim verdiği ağ.
- İnternet: herkese açık.

### Fiziksel ve Mantıksal Topolojiler
- Fiziksel topoloji: cihaz ve kabloların yerleşimi/bağlantı şekli.
- Mantıksal topoloji: verinin ağda akış yolu, kablolamadan bağımsız.

### Fiziksel ve Mantıksal Adresler
- Fiziksel adres = MAC (48 bit, 2. katman, yerel ağda, kartın üzerinde).
- Mantıksal adres = IP (3. katman, ağlar arası, değiştirilebilir).
- MAC ve IP arasındaki eşleşmeyi ARP sağlar (5.2).

### İnternet Bağlantıları
- Ev ve küçük ofis: DSL, kablo, fiber, mobil, uydu (genelde modem/router ile).
- Kurumsal ortam: kiralık/özel hat, yüksek hızlı fiber, daha yüksek hız ve hizmet garantisi (SLA).

### Bütünleşik (Converged) Ağlar
- Öncesi: telefon ağı, genel yayın ağı (TV/radyo) ve bilgisayar ağı ayrı ayrı çalışırdı.
- Converged network: ses, video ve veri tek bir ağ altyapısı üzerinden taşınır.

### Yerel Ağın Bölünmesi Kriterleri
- Broadcast trafiğini sınırlama
- Güvenlik
- Lokasyon
- Mantıksal gruplama (departman/işlev)

### Ağlar Arası İletişim ve ARP
- PC-A, PC-C'ye paket göndereceğinde hedefin MAC adresi bilinmiyorsa ARP devreye girer.
- ARP, IP adresinden MAC adresini bulur.
- Hedef farklı ağdaysa PC, hedefin değil ağ geçidinin (router) MAC adresini sorar.
- IP'den MAC bulur, hedef MAC bilinmiyorsa devreye girer.

### Network Trafiğinde Hangi Zamanlarda Karşımıza Çıkar
- ARP protokolünü ilk gördüğümüz an, bilgisayara statik IP atadığımız andır.
- ARP Request: Sen 192.x.x.x misin diye tüm cihazlara sorar.
- APIPA adresi var mı dediğimizde

### ARP (Address Resolution Protocol)
- Amaç: bilinen IP adresinden MAC adresini bulmak (aynı ağda).

**ARP Request (Broadcast)**
- Source MAC: gönderenin MAC'i
- Destination MAC: FFFF.FFFF.FFFF (broadcast, herkese)
- Source IP: gönderenin IP'si (192.168.10.10)
- Destination IP: aranan IP (192.168.10.12)
- "Bu IP kimde, MAC'ini söyle."

**ARP Reply (Unicast)**
- Source MAC: cevap verenin MAC'i (PC2)
- Destination MAC: isteği yapanın MAC'i (PC0)
- Source IP: 192.168.10.12
- Destination IP: 192.168.10.10
- Sadece isteği yapana gider.

- Öğrenilen IP-MAC eşleşmesi ARP tablosunda tutulur.

### Note
- Bir uç cihazın başka bir uç cihaz ile unicast olarak iletişim kurabilmesi için bilimesi gerekenler:
1.Source MAC
2.Destination MAC
3.Source IP
4.Destination IP

- IP Adresleri yol boyunca kaynak cihazdan hedef cihaza varana kadar değişmez.
- MAC adresler, iç network'te haberleşme için kullanıldığından network değiştirdikçe değişime uğrar.
- MAC adres başlığı yönlendirici cihazlar tarafından sökülüp çöpe atılır. Yönlendirici cihaz, bilgileri yeniden yazar sonra paketi tekrar ağa bırakır.


# Yönlendirme Kavramları
- Yönlendirme, bir ağdaki veri trafiğini organize eder. Verilerin hangi yollar üzerinden gitmesi gerektiğine karar verilir.

## Temel Kavramlar
- Router: Farklı ağları birbirine bağlayan cihazdır. OSI Referans modelinin 3.katmanında çalışır. Gelen veri paketlerini hedeflerine ulaştırmak için en iyi yolu seçer.(Best Effort)

- Routing Table: Her Router, hangi IP adreslerine hangi yol üzerinden ulaşulabileceğini bu tabloda tutar.

### Default Gateway:
Bilgisayarın kendi ağı dışındaki hedeflere paket göndermek için kullandığı router'ın IP adresi (router'ın o ağa bakan arayüzü).

- Hedef kendi ağındaysa paket doğrudan hedefe gider.
- Hedef başka ağdaysa paket ağ geçidine gönderilir, router iletir.
- Pakette hedef IP değişmez, hedef MAC ağ geçidinin MAC'i olur.
- Ağ geçidi yoksa/yanlışsa: yerel ağ çalışır, internet ve diğer ağlar çalışmaz.
- Anahtar kelimeler: default gateway, varsayılan ağ geçidi, router IP, uzak ağ

### Statik Yönlendirme:
- Yönlendirme yolları manuel olarak belirlenir
1.Standart statik rota
2.Varsayılan statik rota (Default)
3.Yedek statik rota (Floating)
4.Özel statik rota (Summary)

### Dinamik Yönlendirme:
Yollar, yönlendiriciler arasında otomatik olarak belirlenir.(RIP,OSPF,BGP gibi protokollerle)
## Routing Tablosu Kodları (show ip route, Cisco)
**Kısaca:** Satırın başındaki harf, yolun nasıl öğrenildiğini gösterir.

- C = Connected (router'a doğrudan bağlı ağ)
- S = Static (elle yazılmış yol)
- R = RIP
- O = OSPF
- D = EIGRP
- EX = EIGRP external
- B = BGP
- * = candidate default (varsayılan yol adayı)

**Dinamik yönlendirme:** Yollar router'lar arasında protokollerle otomatik öğrenilir (RIP, OSPF, EIGRP, BGP). Connected ve static dinamik değildir.

# Subnetting
Bir IP adres alanını birdenf azla alt ağa bölme işlemidir.

## Subnetting (Alt Ağlara Bölme)
**Kısaca:** Büyük bir ağı daha küçük alt ağlara (subnet) bölmek.
- Neden: broadcast alanını küçültmek, güvenlik/düzen, IP israfını azaltmak.
- Anahtar kelimeler: subnetting, alt ağ, subnet, ödünç bit, cidr, flsm, vlsm

## FLSM (Fixed Length Subnet Mask)
Tüm alt ağlarda aynı subnet mask kullanılır, yani her subnette kullanılabilir host sayısı eşittir.
- Zıttı: VLSM (alt ağlar farklı büyüklükte olabilir).
- Anahtar kelimeler: flsm, sabit uzunluklu subnet mask, eşit bölme

## Formüller
- Host sayısı: 2^h - 2 (h = host bit sayısı, 32 - prefix). -2: ağ adresi ve broadcast adresi.
- Subnet sayısı: 2^n (n = ödünç alınan bit).
- Blok boyutu: 256 - mask'ın son octeti.

## Örnek: 192.168.1.0/24'ü en az 3 subnete bölmek
- /24 → host bit: 32 - 24 = 8 → 2^8 - 2 = 254 host.
- 2^n >= 3 → n = 2 (2 bit ödünç alınır, 4 subnet çıkar, 1 tanesi boş kalır).
- Yeni prefix: /26, mask: 255.255.255.192.
- Her subnette host: host bit = 6 → 2^6 - 2 = 62.
- Blok boyutu: 256 - 192 = 64.

Son octetin ilk 2 biti (ödünç bit) subneti belirler:
    00 000000 → 192.168.1.0/26    (host: .1-.62,    broadcast: .63)
    01 000000 → 192.168.1.64/26   (host: .65-.126,  broadcast: .127)
    10 000000 → 192.168.1.128/26  (host: .129-.190, broadcast: .191)
    11 000000 → 192.168.1.192/26  (host: .193-.254, broadcast: .255)
- Anahtar kelimeler: ödünç bit, /26, 255.255.255.192, blok boyutu, broadcast adresi, 62 host



## VLSM (Variable Length Subnet Mask)
**Kısaca:** Her alt ağa ihtiyacına göre farklı uzunlukta subnet mask verilir. FLSM'de hepsi aynı büyüklükte olduğu için IP israfı olur, VLSM'de israf azalır.
- Kural: Her zaman en büyük ihtiyaçtan en küçüğe doğru adres dağıt.
- Formül: 2^n - 2 >= ihtiyaç duyulan host (n = host bit sayısı), CIDR = 32 - n.
- Anahtar kelimeler: vlsm, flsm, değişken uzunluklu subnet mask, subnetting, cidr, router linki, /30

## Örnek: 192.168.1.0/24 ağını bölme
İhtiyaç: Pazarlama 40 PC, Muhasebe 30 PC, İK 20 PC, Teknik Destek 10 PC, router linkleri (iki router arası 2 IP).

**1) Pazarlama (40 PC)**
- 2^6 - 2 = 62 >= 40 → n = 6, CIDR /26, mask 255.255.255.192
- Ağ: 192.168.1.0/26, host: .1 - .62, broadcast: .63
- Son octetin ilk 2 biti subneti belirler:
    00 000000 → .0   (Pazarlama bunu aldı)
    01 000000 → .64
    10 000000 → .128
    11 000000 → .192

**2) Muhasebe (30 PC)**
- 2^5 - 2 = 30 >= 30 → n = 5, CIDR /27, mask 255.255.255.224
- Kalan alandan (.64'ten itibaren): 192.168.1.64/27, host: .65 - .94, broadcast: .95

**3) İK (20 PC)**
- 2^5 - 2 = 30 >= 20 → n = 5, CIDR /27, mask 255.255.255.224
- Sonraki boş blok: 192.168.1.96/27, host: .97 - .126, broadcast: .127

**4) Teknik Destek (10 PC)**
- 2^4 - 2 = 14 >= 10 → n = 4, CIDR /28, mask 255.255.255.240
- Sonraki boş blok: 192.168.1.128/28, host: .129 - .142, broadcast: .143

**5) Router linkleri (her biri 2 IP)**
- 2^2 - 2 = 2 >= 2 → n = 2, CIDR /30, mask 255.255.255.252
- İlk link: 192.168.1.144/30 (host .145 - .146, broadcast .147)
- Sonraki linkler: .148/30, .152/30 ... (her biri 4 IP'lik blok)

**Özet**
- Pazarlama: 192.168.1.0/26 (62 host)
- Muhasebe: 192.168.1.64/27 (30 host)
- İK: 192.168.1.96/27 (30 host)
- Teknik Destek: 192.168.1.128/28 (14 host)
- Router linkleri: 192.168.1.144/30 ve sonrası

**Not:** FLSM ile hepsine /26 verseydik 4 x 64 = 256 IP'nin hepsi gitmiş olurdu, router linklerine yer kalmazdı. VLSM'de .144'ten sonrası boş kaldı. Gerçek hayatta büyüme payı da bırakılır (Muhasebe'de 0 boş host var).

# Uygulama, Sunum ve Oturum Katmanları

## OSI ve TCP/IP karşılaştırması
- OSI'de üç ayrı katman: 7 Uygulama, 6 Sunum, 5 Oturum
- TCP/IP modelinde bu üçü **tek katman**: Uygulama katmanı
- Protokol örnekleri: HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, SSH
- Anahtar kelimeler: osi, tcp/ip, uygulama katmanı, sunum, oturum

## Uygulama katmanı (OSI 7)
- Kullanıcıyla **doğrudan** iletişim kuran katman
- Son kullanıcıların ağ hizmetlerine erişim sağladığı katman (web, e-posta, dosya aktarımı)
- Örnek protokoller: HTTP, SMTP, FTP, IMAP
- Not: Tarayıcı ya da mail programı bu katmanın kendisi değil, bu katmandaki protokolleri kullanan uygulamalardır

## Sunum katmanı (OSI 6)
- Verinin biçimlendirilmesi, sıkıştırılması, şifrelenmesi ve çözülmesi
  - Veri biçimlendirme (formatting)
  - Veri sıkıştırma (compression)
  - Şifreleme / çözme (encryption / decryption)
- Biçim örnekleri:
  - Video: MKV, MPG, MOV
  - Görüntü: GIF, JPG, PNG

## Oturum katmanı (OSI 5)
- İletişim oturumlarını **kurar, sürdürür, sonlandırır**
- Görevleri:
  - İletişim koordinasyonu (iki taraf arasında bilgi değişimi)
  - Oturum kontrolü: kurma (establishment), sürdürme (maintenance), sonlandırma (termination)
  - Hata giderme (kesilen oturumu kaldığı yerden sürdürme)
- Örnek (hoca): Zoom, kullanıcılar arası bağlantıyı kurar ve yönetir

## TCP/IP uygulama katmanı
- İnternet iletişimi için gerekli **kontrol ve biçim bilgilerini** tanımlar
- Özellikleri:
  - Uyumluluk gereksinimi: farklı sistemlerin aynı protokolle anlaşabilmesi
  - Protokol bazlı çalışma: her hizmetin kendi protokolü var
  - Esneklik: yeni protokoller eklenebilir

## HTTP ve HTTPS
- HTTP (Hypertext Transfer Protocol): web sayfalarını taşıyan protokol, **port 80**
- HTML (Hypertext Markup Language): sayfanın **içeriğini** yazan biçim dili, protokol değil
- Çalışma mantığı: İstemci (client) istek yollar → ağ üzerinden → HTTP sunucusu cevap verir
- **Durumsuz (stateless):** Her istek bağımsızdır, sunucu önceki isteği hatırlamaz
  - Kullanıcıyı tanımak için çerez (cookie) ve oturum (session) kullanılır
- HTTPS: HTTP'nin **SSL/TLS ile şifrelenmiş** hâli, **port 443**
  - Günümüzde kullanılan şifreleme TLS, SSL eski ve güvensiz kabul edilir
- HTTP metotları (istek türleri):
  - `GET`: veri/sayfa al
  - `POST`: sunucuya veri gönder (form, giriş)
  - `PUT`: kaynağı oluştur/güncelle (yükle)
  - Diğerleri: `DELETE` sil, `HEAD` sadece başlıkları al
- Sık durum kodları: 200 başarılı, 301 yönlendirme, 403 yasak, 404 bulunamadı, 500 sunucu hatası
- Güvenlik: HTTP düz metin gider, ağı dinleyen (Wireshark) içeriği okuyabilir
- Anahtar kelimeler: http, https, tls, stateless, get, post, put, cookie

## E-posta protokolleri
- Mantık: **Store and forward** (sakla ve ilet). Mail alıcı hazır olana kadar sunucuda saklanır.
- **SMTP** (Simple Mail Transfer Protocol): Mail **gönderme**, sunucudan sunucuya iletme
  - Port **25** (sunucular arası), 587 (kullanıcı gönderimi, kimlik doğrulamalı), 465 (SMTPS)
  - Temel akış: greeting (sunucunun karşılama mesajı) → gönderen bilgisi → **recipient** (alıcı bilgisi) → mail içeriği → bitiş
  - Komutlar: `HELO/EHLO`, `MAIL FROM`, `RCPT TO` (alıcı), `DATA`, `QUIT`
- **Spool:** Gelen mailin teslim edilene ya da alınana kadar sunucuda bekletildiği kuyruk/alan
- **POP3:** Mail **alma**, **port 110** (güvenli: 995)
  - Mailleri sunucudan istemciye **indirir**, genelde sunucudan siler
  - Aynı mail tek cihazda kalır
- **IMAP:** Mail alma, **port 143** (güvenli: 993)
  - Mailler sunucuda **kalır**, cihazlar senkronize olur
  - Birden fazla cihazdan aynı kutuya erişmek için uygun
- POP3 ile IMAP farkı:
  - POP3: indir, (çoğunlukla) sunucudan sil, tek cihaz, internetsiz de okunur
  - IMAP: sunucuda tut, çok cihaz, klasör yapısı sunucuda, senkron
- Güvenlik: Şifresiz SMTP/POP3/IMAP trafiği düz metin gider. Phishing ve sahte mail saldırıları bu hizmetler üzerinden gelir.
- Anahtar kelimeler: smtp, pop3, imap, port 25, 110, 143, spool, store and forward

## FTP (File Transfer Protocol)
- İstemci ile sunucu arasında **dosya aktarımı** için geliştirildi
- İki ayrı bağlantı kullanır:
  - **TCP 21:** kontrol trafiği (komutlar, giriş)
  - **TCP 20:** veri aktarım trafiği (aktif modda)
- Veri yönü:
  - İndirme (download) = **pull** (sunucudan istemciye)
  - Yükleme (upload) = **push** (istemciden sunucuya)
- Modlar: Aktif modda veri bağlantısını sunucu başlatır (port 20), pasif modda istemci başlatır (sunucu rastgele yüksek port açar)
- Güvenlik: FTP **şifresiz**, kullanıcı adı ve parola düz metin gider. Güvenli alternatifler: SFTP (SSH üzerinden, port 22), FTPS (TLS ile)
- SOC açısından: FTP trafiği ve anonim giriş, brute force denemeleri alarm konusu olabilir
- Anahtar kelimeler: ftp, port 20, port 21, pull, push, sftp, ftps

