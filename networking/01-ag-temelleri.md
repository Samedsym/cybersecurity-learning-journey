# Ağ Temelleri

Temel kavramlar, ağ türleri, topolojiler ve WAN yapıları.

## İletişimin temelleri
- Üç bileşen:
  1. Gönderen / kaynak (source)
  2. Ortam (transmission media)
  3. Alıcı / hedef (receiver)
- Ön iletişim = handshake (iletişim başlamadan önce tarafların anlaşması)

### Protokol yığını (örnek)
- HTTP: web sunucusu ile istemci arasındaki etkileşimi yönetir
- TCP: bireysel veri alışverişlerini yönetir
- IP: mesajların göndericiden alıcıya ulaşmasından sorumludur
- Ethernet: aynı yerel ağdaki (LAN) iki ağ kartı arasında mesaj iletimini sağlar

## Ağ bileşenleri
- Cihazlar (devices)
- İletim ortamı (networking media)
- Hizmetler (services)

## Ağ türleri ve kapsamı
- **LAN (Local Area Network):** Yerel ağ, evin ya da iş yerinin iç ağı
- **WAN (Wide Area Network):** Geniş ağ, internet tarafı
- **İntranet:** Kuruluşun iç ağı, yalnızca yetkili kullanıcılar (çalışanlar) erişir
- **Extranet:** Kuruluşun dış paydaşlara (ortak, tedarikçi, müşteri) kontrollü erişim verdiği ağ
- **İnternet:** Herkese açık küresel ağ
- **Bütünleşik (converged) ağ:** Ses, video ve veri tek bir ağ altyapısı üzerinden taşınır (eskiden telefon, TV/radyo ve bilgisayar ağı ayrıydı)

## ISP (İnternet Servis Sağlayıcı)
- İnternet bağlantısını ve genelde bir public IP adresini sağlar
- Örnek: Türk Telekom, Turkcell Superonline

### İnternet bağlantı türleri
- Ev ve küçük ofis: DSL, kablo, fiber, mobil, uydu (genelde modem/router ile)
- Kurumsal: kiralık/özel hat, yüksek hızlı fiber, daha yüksek hız ve hizmet garantisi (SLA)

## Topolojiler
- **Fiziksel topoloji:** Cihaz ve kabloların yerleşimi, bağlantı şekli
- **Mantıksal topoloji:** Verinin ağda akış yolu, kablolamadan bağımsız

### Topoloji türleri
- **Bus (yol):** Tüm cihazlar tek kabloyu paylaşır
  - Ucuz, kurulumu kolay. Yavaş, güvenilirliği ve ölçeklenebilirliği düşük.
- **Star (yıldız):** Tüm cihazlar merkezdeki bir switch'e bağlanır
  - Kurulumu kolay, hızlı, ölçeklenebilir, maliyet orta. Merkez bozulursa ağ durur.
- **Ring (halka):** Her cihaz iki komşusuna bağlanır, halka oluşur
  - Maliyeti yüksek, güvenilirliği düşük, hız ve ölçeklenebilirlik orta.
- **Tree (ağaç):** Yıldız yapılarının hiyerarşik birleşimi
  - Hızlı ve ölçeklenebilir, kurulumu zor, maliyet orta.
- **Mesh (örgü):** Cihazlar birçok (ya da tüm) diğer cihazla bağlanır
  - Hızlı ve güvenilir, yedek yol çoktur. Maliyeti yüksek, kurulumu zor.

## WAN topolojileri
- **Point to Point:** İki konum arasında doğrudan bağlantı
  - Artısı: güvenilir ve hızlı. Eksisi: yüksek maliyet, yalnızca iki noktayı bağlar.
  - Örnek: Banka ATM'si ile merkez sunucu arasındaki bağlantı
- **Hub and Spoke:** Bir hub router, tüm spoke router'lara tek arayüz üzerinden bağlanır. Spoke'lar yalnızca hub aracılığıyla iletişim kurar.
  - Artısı: maliyeti düşük. Eksisi: hub arızalanırsa tüm iletişim durur.
- **Dual Homed:** Bir ağ iki farklı servis sağlayıcısına bağlanır
  - Artısı: kesintisiz hizmet, yüksek erişilebilirlik. Eksisi: maliyet ve karmaşıklık.
- **Fully Meshed:** Tüm site'lar birbirine bağlanır
- **Partially Meshed:** Site'lar seçici olarak bağlanır, hepsi birbirine bağlı değildir
- **Carrier:** Servis sağlayıcı ile müşteri arasındaki fiziksel bağlantıyı yapan şirket (fiber hat, kablolar)
  - **Single-Carrier:** Tek ISS ile çalışır, yedeklilik yok
  - **Dual-Carrier:** İki farklı ISS, yedeklilik var. Yönetim karmaşık, maliyet daha yüksek.

## Üç katmanlı ağ mimarisi (Three-Tier)
- **Access (erişim) katmanı:** Cihazların ağa fiziksel olarak bağlandığı ilk nokta ("access switch")
  - Görevleri: VLAN erişimini sağlamak, son kullanıcıyı ağa bağlamak, port güvenliği ve MAC filtreleme gibi temel güvenlik kontrolleri
- **Distribution (dağıtım) katmanı:** Access switch'leri toplar, aralarındaki trafiği yönlendirir, kuralları uygular (router, Layer 3 switch)
- **Core (çekirdek) katmanı:** Ağın omurgası, trafiği en yüksek hızda ve kesintisiz taşır (güçlü core switch, router)

## Yerel ağın bölünme kriterleri
- Broadcast trafiğini sınırlama
- Güvenlik
- Lokasyon
- Mantıksal gruplama (departman/işlev)

## Performans terimleri
- **Bant genişliği (bandwidth):** Bir bağlantının teorik maksimum kapasitesi
- **Throughput (verim):** Ağ tıkanıklığı, yönlendirme gecikmeleri ve donanım sınırlamaları gibi etkenler dahil, gerçekte ağ üzerinden geçen veri miktarı
- **Goodput (net veri verimi):** Throughput'tan TCP başlıkları gibi ek verileri çıkarınca kalan, kullanıcının işine yarayan net veri

Anahtar kelimeler: topoloji, bus, star, ring, mesh, wan, lan, hub and spoke, dual homed, three-tier, access, distribution, core, throughput, goodput
