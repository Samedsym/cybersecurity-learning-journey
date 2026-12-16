# IP Adresleme (IPv4)

Bu dosya: IP adresi nedir, nasıl yazılır, özel ve genel IP farkı, NAT, sınıflar, özel adresler.

## IP nedir?
**IP (Internet Protocol)**, ağ katmanında (3. katman) verilerin hedefe ulaşmasını sağlayan protokoldür. IP adresi, bir cihazın ağ üzerindeki **posta adresi** gibidir.

IP'nin yaptığı:
- Veriyi küçük **paketlere** böler
- Her paketin başlığına **kaynak ve hedef IP adresini** yazar
- Paketler ağlar arasında **router'lar** aracılığıyla iletilir

### IP'nin özellikleri
- **Connectionless (bağlantısız):** Veri göndermeden önce hedefle bağlantı kurulmaz. Mektubu direkt postaya atmak gibi, "alıcı hazır mı?" diye sormaz.
- **Best effort (elinden geleni yapar):** Paketin ulaşacağını **garanti etmez**. Güvenilirlik TCP gibi üst katmanlara bırakılır.
- **Media independent (ortamdan bağımsız):** Kablo, fiber, Wi-Fi fark etmez, hepsinde çalışır. Düşük ek yükle (az ekstra bilgiyle) tasarlanmıştır.

## IPv4 adresi nasıl yazılır?
- 32 bittir, 4 parçaya (**oktet**) bölünür. 1 oktet = 8 bit.
- Her oktet **0 ile 255** arasındadır (2⁸ = 256 değer).
- Örnek: `192.168.1.25` → 1. oktet 192, 2. oktet 168, 3. oktet 1, 4. oktet 25
- IPv4'ün adres sayısı yaklaşık 4,3 milyardır, bu yüzden tükeniyor ve IPv6 geliyor ([IPv6](07-ipv6.md)).

### IP adresinin iki parçası
Her IP adresi iki kısımdan oluşur:
- **Network kısmı:** Hangi ağda olduğunu gösterir (sokak adı gibi). O ağdaki tüm cihazlarda aynıdır.
- **Host kısmı:** O ağdaki hangi cihaz olduğunu gösterir (kapı numarası gibi). Her cihazda farklıdır.

Hangi kısmın network, hangisinin host olduğunu **subnet mask** belirler ([Subnetting](06-subnetting.md)).

### Bir cihazın ağ ayarları
Bir cihazın internete çıkabilmesi için dört bilgiye ihtiyacı vardır:
- **IP adresi:** Cihazın ağdaki kimliği
- **Alt ağ maskesi (subnet mask):** Hangi ağda olduğunu tanımlar
- **Varsayılan ağ geçidi (default gateway):** Başka ağlara (internete) çıkmak için kullanılan router'ın adresi
- **DNS sunucusu:** Alan adlarını (google.com) IP adreslerine çeviren sistem

Linux'ta kendi IP bilgilerini görmek için: `ip a`

### Neden ikili (binary) sayı sistemi?
Bilgisayarlar sadece **0 ve 1** ile çalışır, çünkü:
- Donanım elektrikle çalışır (açık/kapalı iki durum)
- Basit ve güvenilirdir, hata ihtimali azdır
- Hesaplamak hızlıdır, mantık (Boolean) işlemleri ikili sistemle yapılır
- Evrensel standarttır
IP adresleri de aslında bitlerle çalışır, noktalı onluk gösterim (192.168.1.1) sadece okumayı kolaylaştırır.

## MTU ve MSS
Ağda gönderilen paketlerin **boyut sınırı** vardır:
- **MTU (Maximum Transmission Unit):** Bir bağlantıdan tek seferde gönderilebilecek **en büyük paket boyutu** (bayt). IP başlığı dahildir. Ethernet'te standart **1500 bayt**.
- **MSS (Maximum Segment Size):** TCP'nin tek segmentte taşıyabileceği **veri** boyutu. Yaklaşık MTU − 40 bayt (20 bayt IP başlığı + 20 bayt TCP başlığı), yani Ethernet'te **1460 bayt**.

Kutu benzetmesi: MTU kamyonun alabileceği en büyük koli, MSS ise o kolinin içine koyabildiğin eşya (koli etiketi çıkınca).

## IP adres sınıfları
Eskiden IP adresleri **sınıflara** bölünürdü. Sınıfı IP'nin **ilk sayısı** belirler.
- **A:** 1-126, varsayılan /8, 16.777.214 cihaz. Çok büyük ağlar.
- **B:** 128-191, varsayılan /16, 65.534 cihaz. Orta büyüklükte ağlar.
- **C:** 192-223, varsayılan /24, 254 cihaz. Küçük ağlar.
- **D:** 224-239, **multicast** (grup yayını).
- **E:** 240-255, deneysel, kullanılmaz.
- **127.x.x.x:** **Loopback**, cihazın kendisi (örn. 127.0.0.1).

### Sabit bit deseni (sınıfı bitlerden bulmak)
İlk 0'a kadar kaç tane 1 varsa sınıf odur:
- A: `0xxxxxxx` (ilk bit 0)
- B: `10xxxxxx`
- C: `110xxxxx`
- D: `1110xxxx`

### Not
- Sınıf sistemi **artık kullanılmıyor**, yerini CIDR aldı ([Subnetting](06-subnetting.md)). Ama terim ve sınavlarda hâlâ geçiyor.
- Sınıf = IP'nin ilk sayısına göre. **Özel/genel** ayrımı ayrı bir konudur.

## Özel (private) ve genel (public) IP

### Özel IP (iç ağda kullanılır)
- Yerel ağın **içinde** kullanılır. Örnek: `192.168.1.1`
- Aralıklar (sınıftan bağımsız):
  - `10.0.0.0/8` → 10.0.0.0 - 10.255.255.255
  - `172.16.0.0/12` → 172.16.0.0 - 172.31.255.255
  - `192.168.0.0/16` → 192.168.0.0 - 192.168.255.255
- **Benzersiz olmak zorunda değil**, farklı ağlarda aynı adres olabilir
- İnternette doğrudan **kullanılamaz** (yönlendirilmez)

### Genel IP (internette kullanılır)
- İnternetten erişilebilen adres. Örnek: `84.15.186.115`
- **ISP verir**
- **Dünyada benzersizdir**

Benzetme: Özel IP, apartmanın **iç kapı numarası** (Daire 5 çok apartmanda var). Genel IP ise **apartmanın sokak adresi** (dünyada tek).

Evdeki tüm cihazlar (telefon, bilgisayar, TV) internete **tek bir genel IP** ile çıkar. Bu iş NAT sayesinde olur.

### Router'ın iki yüzü (arayüz)
Router'ın ağa bağlandığı noktaya **arayüz (interface)** denir. Her arayüzün kendi IP'si vardır.
- **İç arayüz (internal):** Router'ın **LAN'a** bakan tarafı, özel IP taşır
- **Dış arayüz (external):** Router'ın **internete (WAN)** bakan tarafı, genel IP taşır

## NAT
**NAT (Network Address Translation, ağ adresi çevirisi):** Router'ın, iç ağdaki **özel IP'leri** internete çıkarken **genel IP'ye çevirmesidir**.

Nasıl çalışır (apartman benzetmesi): Dairelerden birinde oturan kişi dışarıya mektup gönderir. Zarfa **apartmanın genel adresi** yazılır, iç daire numarası bir yere not edilir. Cevap gelince postacı apartmana bırakır, kapıcı (router) not defterine bakıp doğru daireye verir.

- Özel adres alanı milyonlarca cihaza yeter ama genel IP sayısı sınırlıdır, NAT bu yüzden var
- Çok sayıda iç cihazın tek genel IP ile çıkmasını sağlayan biçime **PAT** (port adres çevirisi) denir, ev ve ofislerde bu kullanılır
- Yan etki: dışarıdan bir cihaz iç ağdaki cihaza doğrudan ulaşamaz (bir tür koruma)

## Özel kullanımlı adresler

### 127.0.0.1 (loopback)
Cihazın **kendi kendine** konuşma adresi. Paket ağa çıkmaz, kendi ağ kartının üzerinden geri döner. TCP/IP yığınının cihazda düzgün çalıştığını test etmek için kullanılır (`ping 127.0.0.1`).

### APIPA (169.254.x.y)
**APIPA (Automatic Private IP Addressing):** Bir cihaz ağa bağlanıp DHCP sunucusundan adres **alamazsa**, kendine otomatik olarak `169.254.x.y` aralığından bir adres verir (maske `255.255.0.0`).
- Yönlendirilemez, sadece aynı yerel bağlantıda kalır
- **Teşhis ipucu:** Bir cihazda 169.254.x.x görüyorsan, DHCP sunucusuna ulaşamıyor demektir

## IP adresleri kim dağıtır?
**IANA** (Internet Assigned Numbers Authority) dünyayı bölgelere ayırır, her bölgede bir **RIR (Regional Internet Registry)** kuruluşu IP adreslerini dağıtır:
- **ARIN:** Kuzey Amerika
- **LACNIC:** Latin Amerika
- **RIPE:** Avrupa
- **AFRINIC:** Afrika
- **APNIC:** Asya Pasifik

Anahtar kelimeler: ip adresi, ipv4, oktet, ip sınıfları, private ip, public ip, nat, pat, apipa, loopback, mtu, mss, default gateway, rir, iana
