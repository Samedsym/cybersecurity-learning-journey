# Ping, Traceroute, ICMP ve TTL

Bu dosya: Ağ sorunlarını anlamak için kullanılan temel araçlar, ICMP ve TTL ne demek, traceroute çıktısı nasıl okunur.

## ICMP nedir?
**ICMP (Internet Control Message Protocol, İnternet Kontrol Mesajı Protokolü):** Ağ cihazlarının birbirine **hata ve durum bilgisi** göndermesini sağlayan protokol. 3. katmanda (ağ katmanı) çalışır, kullanıcı verisi taşımaz.

Başlıca mesajlar:
- **Echo Request / Echo Reply:** "Orada mısın?" / "Buradayım". `ping` bununla çalışır.
- **Time Exceeded:** Paketin ömrü (TTL) bitti. `traceroute` bunu kullanır.
- **Destination Unreachable:** Hedefe ulaşılamadı.

Güvenlik notu: Birçok güvenlik duvarı ICMP'yi kapatır (keşfi zorlaştırmak için). Windows'un varsayılan olarak gelen ping'e cevap vermemesi bu yüzdendir. Ama bu, sorun gidermeyi de zorlaştırabilir.

## TTL (Time To Live)
İki farklı yerde geçer:

### IP paketindeki TTL
- Paketin ağda **kaç router'dan geçebileceğini** sınırlayan sayı
- Her router geçişte TTL'yi **1 azaltır**. 0 olunca paket **atılır**.
- Amaç: paketler bir yönlendirme döngüsüne girip sonsuza kadar dolaşmasın
- `ping` çıktısındaki `ttl=115` bu değerdir. Linux paketleri 64, Windows 128 ile başlatır, kalan değerden kaç router geçtiğini kabaca tahmin edebilirsin.

### DNS kaydındaki TTL
- Bir DNS kaydının **önbellekte kaç saniye saklanacağını** gösterir
- Süre dolunca kayıt yeniden sorulur
- Kısa TTL = değişiklikler hızlı yayılır, uzun TTL = daha az sorgu

## ping
Bir cihaza ulaşabildiğini ve ne kadar sürede ulaştığını test eder.
- `ping -c 3 hedef`: Linux'ta 3 paket gönder (`-c` sayı). `-c` yazmazsan sonsuza gider, `Ctrl+C` ile dur.
- Windows'ta varsayılan 4 paket, sayı için `-n 3`, sınırsız için `-t`
- Çıktıda bakılacaklar:
  - `time=` süre (ms). Düşükse bağlantı hızlı.
  - `packet loss`: Kayıp paket yüzdesi. %0 sağlıklı.
  - Cevap gelmiyorsa: hedef kapalı, ICMP engelli ya da ağ sorunu olabilir
- Tipik süreler: kendi router'ın 0,5 ms civarı, internet (8.8.8.8) 10-15 ms civarı. Uzaklaştıkça süre artar.
- Bir **IP adresine** ping atılır. Alt ağ maskesine (255.255.x.x) ping atmanın anlamı yok, o bir adres değil.

## traceroute
Paketin hedefe giderken **hangi router'lardan geçtiğini** ve her adımın gecikmesini gösterir. Windows'ta `tracert`.

### Nasıl çalışır?
1. Önce **TTL = 1** ile paket gönderir. İlk router TTL'yi 0'a düşürür, paketi atar ve "süre doldu" (ICMP Time Exceeded) mesajı yollar. Böylece ilk router'ın adresini öğrenir.
2. Sonra **TTL = 2** gönderir, ikinci router'ı öğrenir.
3. TTL'yi artıra artıra hedefe kadar gider.

### Komut ve seçenekler
- `traceroute hedef`
- `traceroute -n hedef`: IP adreslerini isme çevirmeye çalışmaz (DNS sorgusu yapmaz), **çok daha hızlı** çalışır

### Çıktıyı okumak
Her satır bir durak (hop):
- **İlk sütun:** Kaçıncı durak
- **İkinci sütun:** O durağın IP adresi (router)
- **Üç süre (ms):** O durağa gönderilen üç ayrı paketin gidiş-dönüş süresi. Üçü birbirine yakınsa sorun yok.

Örnek (ev ağından 8.8.8.8'e):
- 1. satır: Bilgisayarın hemen yanındaki ağ geçidi (WSL'de Windows'un sanal geçidi)
- 2. satır: Ev modemi
- 3. satır: İnternet sağlayıcının ilk cihazı (süre burada artar)
- Ortadaki satırlar: Sağlayıcının ve internetin omurga router'ları
- Son satır: Hedef (8.8.8.8)

### `* * *` ne demek?
O durak **cevap vermedi** demektir. Genelde o router ICMP yanıtlarını güvenlik nedeniyle kapatmıştır.
- Sonraki satırlarda cevap gelmeye devam ediyorsa **sorun yok**, paket yoluna devam ediyor
- Sonuna kadar `* * *` çıkıyor ve hedefe ulaşılamıyorsa, yol o noktada kopmuş olabilir
- Süre bir satırda aniden çok yükseliyorsa yavaşlama o durakta başlıyor demektir

### Ne için kullanılır?
- **Sorun giderme:** Bir siteye ulaşamıyorsan yolun nerede koptuğunu ya da yavaşladığını görürsün (kendi ağın mı, internet sağlayıcın mı, hedef mi)
- **Ağ haritası:** Hedefe giden yol hakkında fikir verir (ağ yöneticileri ve pentest keşfi)
- **Güvenlik duvarı ipucu:** `* * *` çıkan adımlar bir güvenlik duvarı olabileceğini düşündürür

Anahtar kelimeler: icmp, ping, ttl, traceroute, tracert, hop, time exceeded, echo request, packet loss
