# IP Adresleme (IPv4)

## Ağ katmanı (Layer 3) ve IP
IP, bilgisayar ağlarında veri iletimini sağlayan temel protokollerden biridir.
- IP verileri küçük paketlere ayırır
- Her paketin header'ında kaynak ve hedef IP adresi bulunur
- Paketler ağlar arasında router aracılığıyla iletilir

### IP özellikleri
- Düşük ek yükle tasarlanmış bir protokoldür
- **Connectionless:** Veri göndermeden önce hedefle bağlantı kurulmaz
- **Best effort:** Paket teslimi garanti edilmez (güvenilmezdir). Güvenilirlik TCP gibi üst katmanlara bırakılır.
- **Media independent:** Veriyi taşıyan ortamdan bağımsızdır (esnek ve uyumlu)

### IPv4 ve IPv6
- **IPv4:** Taşıma katmanından gelen parçaları paketler hâline getirir, adresler, uçtan uca teslimat için yönlendirir. 32 bitlik adres.
- **IPv6:** IPv4'e benzer, 128 bitlik adres. Genişletilmiş adres alanı, yerleşik IPsec desteği, multicast desteği (ayrıntı: [IPv6](07-ipv6.md))

### MTU ve MSS
- **MTU (Maximum Transmission Unit):** Bir ağ bağlantısından tek seferde gönderilebilecek en büyük paket boyutu (bayt). IP header dahil. Ethernet'te standart MTU 1500 bayt.
- **MSS (Maximum Segment Size):** TCP'nin tek segmentte taşıyabileceği veri boyutu. Yaklaşık MTU − 40 bayt (20 bayt IP + 20 bayt TCP başlığı), Ethernet'te 1460 bayt.

## IP adresi yapısı
- IPv4 adresi 32 bittir, 4 oktete bölünür. Oktet = 8 bit.
- Her oktet 0-255 arasındadır (2⁸ = 256 değer)
- Örnek: `192.168.1.25` → 1. oktet 192, 4. oktet 25
- IP adresi, network ve host kısmından oluşur:
  - Network adresi: belirli bir ağa ait tüm cihazların grup adresi
  - Host adresi: o ağdaki belirli bir cihaza ait benzersiz adres

### Uç cihaz adreslemesi
- **IP adresi:** Cihazın ağ üzerindeki kimliği, host'u tanımlar
- **Alt ağ maskesi (subnet mask):** Cihazın bağlı olduğu ağı tanımlar
- **Varsayılan ağ geçidi (default gateway):** Cihazın internete ya da başka ağlara erişmek için kullandığı router
- **DNS:** Alan adlarını IP adreslerine çeviren sistem

### Neden ikili (binary) sayı sistemi?
- Donanımın elektriksel yapısı (açık/kapalı)
- Ağ adreslemesi (IP adresleri bitlerle çalışır)
- Basitlik ve güvenilirlik
- Hesaplama verimliliği ve Boolean mantığı
- Evrensel standart, veri depolama ve işleme

## IP adres sınıfları
Sınıfı IP'nin **ilk sayısı (ilk oktet)** belirler, CIDR belirlemez.

- **A:** 1-126, varsayılan /8, 16.777.214 cihaz, çok büyük ağlar
- **B:** 128-191, varsayılan /16, 65.534 cihaz, orta büyüklükte ağlar
- **C:** 192-223, varsayılan /24, 254 cihaz, küçük ağlar
- **D:** 224-239, multicast (grup yayını)
- **E:** 240-255, deneysel, kullanılmaz
- **127.x.x.x:** Loopback (cihazın kendisi), örn. 127.0.0.1

### Sabit bit deseni
İlk 0'a kadar kaç tane 1 varsa sınıf odur:
- A: `0xxxxxxx`
- B: `10xxxxxx`
- C: `110xxxxx`
- D: `1110xxxx`

### Not
- Sınıf sistemi artık kullanılmıyor, yerini CIDR aldı ([Subnetting](06-subnetting.md)). Terimlerde ve sınavlarda hâlâ geçiyor.
- Sınıf = IP'nin ilk sayısı. Özel/genel ayrımı ayrı bir konudur.

## Özel (private) ve genel (public) IP

### Özel IP (LAN, iç arayüz)
- Yerel ağın içinde kullanılır, örnek: `192.168.1.1`
- Aralıklar (sınıftan bağımsız):
  - `10.0.0.0/8` → 10.0.0.0 - 10.255.255.255
  - `172.16.0.0/12` → 172.16.0.0 - 172.31.255.255
  - `192.168.0.0/16` → 192.168.0.0 - 192.168.255.255
- Benzersiz olmak zorunda değil, farklı ağlarda aynı olabilir
- İnternette doğrudan kullanılamaz (yönlendirilmez)

### Genel IP (WAN, dış arayüz)
- İnternette kullanılır, örnek: `84.15.186.115`
- ISP verir
- Dünyada benzersizdir, internetten ulaşılabilir
- Bir ağdaki (evdeki) tüm cihazlar internete genelde tek bir genel IP ile çıkar ([NAT](#nat))

### Örnek
- Üç ayrı ağın iç adresi aynı olabilir (192.168.1.1), ama WAN tarafında farklı genel IP'leri vardır. Özel IP'ler çakışmaz, çünkü her biri kendi ağının içinde kalır.

### Arayüz (interface)
- Router'ın ağa bağlandığı bağlantı noktası. Her arayüzün kendi IP'si olur.
- **İç arayüz (internal):** Router'ın LAN'a bakan tarafı, özel IP taşır
- **Dış arayüz (external):** Router'ın internete (WAN) bakan tarafı, genel IP taşır

## NAT
- **NAT (Network Address Translation, ağ adresi çevirisi):** Özel ağdaki IPv4 adreslerini, global olarak benzersiz genel IPv4 adreslerine çevirir
- Çok sayıda iç cihazın tek bir genel IP ile internete çıkmasını sağlar (bu biçimine PAT denir)
- Anahtar kelimeler: nat, pat, private ip, public ip

## Özel kullanımlı adresler
### 127.0.0.1 - Loopback
- Cihazın kendi ağ arayüzü üzerinden döner
- TCP/IP protokollerinin iç yolunun çalıştığını doğrulamak için test amacıyla kullanılır

### APIPA (Automatic Private IP Addressing)
- Adres aralığı: `169.254.x.y`, maske `255.255.0.0`
- DHCP sunucusundan adres alınamazsa cihazın kendine atadığı adres
- Yönlendirilemez, link-local'de kalmayı sağlar
- Bir cihazda 169.254.x.x görüyorsan DHCP'ye ulaşılamıyor demektir

## IP adresi dağıtımı
- **IANA** (Internet Assigned Numbers Authority) dünyayı bölgelere ayırarak **RIR** (Regional Internet Registry) kuruluşları aracılığıyla IP adreslerini dağıtır:
  - ARIN: Kuzey Amerika
  - LACNIC: Latin Amerika
  - RIPE: Avrupa
  - AFRINIC: Afrika
  - APNIC: Asya Pasifik

Anahtar kelimeler: ip adresi, ipv4, oktet, ip sınıfları, private ip, public ip, nat, apipa, loopback, mtu, mss
