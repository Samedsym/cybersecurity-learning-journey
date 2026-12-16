# Ağ Temelleri

Bu dosya: Bilgisayar ağı nedir, hangi türleri vardır, ağlar nasıl şekillenir (topoloji), şirketler ağı nasıl kurar.

## Ağ nedir, iletişim nasıl kurulur?
Ağ, birbirine bağlı cihazların veri paylaşmasıdır. Her iletişimde üç parça vardır:
- **Gönderen (kaynak, source):** Veriyi üreten cihaz
- **Ortam (transmission media):** Verinin taşındığı yol (kablo, Wi-Fi, fiber)
- **Alıcı (hedef, receiver):** Veriyi alan cihaz

İletişim başlamadan önce taraflar "hazır mısın?" diye anlaşır. Buna **handshake** (el sıkışma) denir.

### Protokol nedir?
Protokol, iki cihazın anlaşabilmesi için uyulan **kurallar** (ortak dil) demektir. Bir iletişimde birden fazla protokol birlikte çalışır, buna **protokol yığını** (protocol stack) denir.

Örnek: Tarayıcıdan bir web sayfası açtığında:
- **HTTP:** Tarayıcı ile web sunucusu ne konuşacak, onu belirler
- **TCP:** Veriyi parçalara böler, doğru ulaştığından emin olur
- **IP:** Paketin hangi adrese gideceğine bakar
- **Ethernet:** Aynı yerel ağdaki iki ağ kartı arasında veriyi taşır

## Ağ bileşenleri
Bir ağ üç şeyden oluşur:
- **Cihazlar (devices):** Bilgisayar, telefon, switch, router, sunucu
- **İletim ortamı (media):** Kablo, fiber, kablosuz dalga
- **Hizmetler (services):** Ağ üzerinden sunulan işler (web, mail, dosya paylaşımı)

## Ağ türleri (kapsamına göre)
- **LAN (Local Area Network, yerel ağ):** Tek bir yerdeki ağ. Evin ya da ofisin iç ağı.
- **WAN (Wide Area Network, geniş ağ):** Farklı şehirleri, ülkeleri bağlayan geniş ağ. İnternet de büyük bir WAN gibidir.
- **İntranet:** Bir kuruluşun **iç ağı**. Sadece yetkili kullanıcılar (çalışanlar) erişir.
- **Extranet:** Kuruluşun **dış paydaşlara** (ortak, tedarikçi, müşteri) kontrollü erişim verdiği ağ.
- **İnternet:** Herkese açık küresel ağ.
- **Bütünleşik ağ (converged network):** Ses, video ve veri **tek altyapıdan** taşınır. Eskiden telefon, TV/radyo ve bilgisayar ağı ayrı ayrı kurulurdu, artık hepsi aynı ağ üzerinden gider.

## ISP (İnternet Servis Sağlayıcı)
İnternet bağlantını sağlayan şirket. Genelde sana bir **public IP** adresi de verir.
- Örnek: Türk Telekom, Turkcell Superonline

### İnternet bağlantı türleri
- **Ev ve küçük ofis:** DSL, kablo, fiber, mobil, uydu (genelde bir modem/router ile)
- **Kurumsal:** Kiralık/özel hat, yüksek hızlı fiber. Hız ve kesintisizlik için **SLA** (hizmet seviyesi sözleşmesi) verilir.

## Topolojiler (ağın şekli)
Topoloji, cihazların birbirine **nasıl bağlandığını** gösterir.
- **Fiziksel topoloji:** Cihazların ve kabloların gerçekten nasıl yerleştirildiği
- **Mantıksal topoloji:** Verinin ağda hangi yoldan aktığı. Kablolamadan bağımsız olabilir.

### Topoloji türleri
- **Bus (yol):** Tüm cihazlar **tek bir kabloyu** paylaşır.
  - Artısı: ucuz, kurması kolay
  - Eksisi: yavaş, kablo kopunca ağ çöker, büyümesi zor
  - Eski bir yapıdır
- **Star (yıldız):** Tüm cihazlar **ortadaki bir switch'e** bağlanır.
  - Artısı: kurması kolay, hızlı, yeni cihaz eklemek kolay
  - Eksisi: ortadaki switch bozulursa tüm ağ durur
  - Bugün ev ve ofis ağlarının neredeyse hepsi böyledir
- **Ring (halka):** Her cihaz **iki komşusuna** bağlanır, halka oluşur.
  - Eksisi: bir bağlantı kopunca sorun çıkabilir, maliyeti yüksek
- **Tree (ağaç):** Yıldız yapılarının **hiyerarşik** birleşimi.
  - Artısı: büyük ağlar için ölçeklenebilir. Eksisi: kurulumu karmaşık.
- **Mesh (örgü):** Cihazlar **birçok (ya da tüm)** diğer cihazla bağlanır.
  - Artısı: bir yol bozulsa başka yol var, çok güvenilir
  - Eksisi: çok kablo, çok maliyet

## WAN topolojileri
Farklı şehirlerdeki ofislerin birbirine bağlanma yolları:
- **Point to Point:** İki konum arasında **doğrudan** bağlantı. Güvenilir ve hızlı ama pahalı, sadece iki noktayı bağlar. Örnek: Banka ATM'si ile merkez sunucu.
- **Hub and Spoke:** Merkezde bir **hub router**, diğer şubeler (**spoke**) ona bağlanır. Şubeler birbirleriyle hub üzerinden konuşur. Ucuzdur ama hub bozulursa tüm iletişim durur.
- **Dual Homed:** Bir ağ **iki farklı servis sağlayıcısına** bağlanır. Biri kopsa diğeri çalışır (yedeklilik). Maliyet ve karmaşıklık artar.
- **Fully Meshed:** Tüm ofisler (site) birbirine doğrudan bağlı.
- **Partially Meshed:** Ofisler sadece seçilen yerlerle bağlı, hepsi birbirine bağlı değil.
- **Carrier:** Servis sağlayıcı ile müşteri arasındaki **fiziksel bağlantıyı** (fiber hat, kablolar) sağlayan şirket.
  - **Single-Carrier:** Tek servis sağlayıcı, yedek yok
  - **Dual-Carrier:** İki servis sağlayıcı, yedek var. Yönetimi zor ve maliyetli.

## Üç katmanlı ağ mimarisi (Three-Tier)
Büyük şirket ağları üç kata ayrılır. Şehir yollarına benzetilebilir:
- **Access (erişim) katmanı:** Kullanıcıların ağa bağlandığı ilk nokta, **access switch**'ler. Mahalle sokakları gibi.
  - Görevleri: son kullanıcıyı ağa bağlamak, VLAN erişimi, port güvenliği ve MAC filtreleme gibi temel güvenlik
- **Distribution (dağıtım) katmanı:** Access switch'leri toplar, aralarındaki trafiği yönlendirir, kuralları uygular. Router ya da Layer 3 switch. Ana caddeler gibi.
- **Core (çekirdek) katmanı:** Ağın **omurgası**. Trafiği en yüksek hızda ve kesintisiz taşır. Otoyol gibi.

## Yerel ağı neden bölerler?
Büyük bir yerel ağı alt ağlara bölmenin nedenleri:
- **Broadcast trafiğini sınırlamak:** Herkese yayılan mesajlar ağı yavaşlatmasın
- **Güvenlik:** Bir bölüm ele geçirilse diğerleri etkilenmesin
- **Lokasyon:** Farklı binalar ya da katlar ayrı olsun
- **Mantıksal gruplama:** Departmanlar (muhasebe, IK) ayrı olsun

## Performans terimleri
Ağın "ne kadar hızlı" olduğunu anlatan üç kavram:
- **Bant genişliği (bandwidth):** Bağlantının **teorik** en yüksek kapasitesi. Yolun genişliği gibi.
- **Throughput (verim):** **Gerçekte** geçen veri miktarı. Tıkanıklık, gecikme, donanım sınırı gibi etkenler yüzünden bant genişliğinden düşük olur.
- **Goodput (net veri verimi):** Throughput'tan başlık bilgileri (TCP başlığı gibi ek veriler) çıkarılınca kalan, **kullanıcının asıl işine yarayan** veri.

Sıralama: bant genişliği ≥ throughput ≥ goodput.

Anahtar kelimeler: topoloji, bus, star, ring, tree, mesh, lan, wan, intranet, extranet, isp, hub and spoke, dual homed, three-tier, access, distribution, core, bandwidth, throughput, goodput
