# Yönlendirme (Routing)

Yönlendirme, bir ağdaki veri trafiğini organize eder: verilerin hangi yollar üzerinden gideceğine karar verilir.

## Temel kavramlar
- **Router:** Farklı ağları birbirine bağlayan cihaz. OSI'nin 3. katmanında çalışır. Gelen paketleri hedeflerine ulaştırmak için en iyi yolu seçer.
- **Yönlendirme tablosu (routing table):** Her router'ın, hangi IP adreslerine hangi yol üzerinden ulaşılacağını tuttuğu tablo

## Default gateway (varsayılan ağ geçidi)
Bilgisayarın kendi ağı dışındaki hedeflere paket göndermek için kullandığı router'ın IP adresi (router'ın o ağa bakan arayüzü).
- Hedef kendi ağındaysa paket doğrudan hedefe gider
- Hedef başka ağdaysa paket ağ geçidine gönderilir, router iletir
- Pakette hedef IP değişmez, hedef MAC ağ geçidinin MAC'i olur
- Ağ geçidi yoksa ya da yanlışsa: yerel ağ çalışır, internet ve diğer ağlar çalışmaz
- Anahtar kelimeler: default gateway, varsayılan ağ geçidi, router ip, uzak ağ

## Statik yönlendirme
Yönlendirme yolları **manuel** olarak belirlenir. Türleri:
1. Standart statik rota
2. Varsayılan statik rota (default)
3. Yedek statik rota (floating static)
4. Özel statik rota (summary)

## Dinamik yönlendirme
Yollar, router'lar arasında protokollerle **otomatik** öğrenilir (RIP, OSPF, EIGRP, BGP).
Connected ve static rotalar dinamik değildir.

## Yönlendirme tablosu kodları (`show ip route`, Cisco)
Satırın başındaki harf, yolun nasıl öğrenildiğini gösterir:
- **C:** Connected (router'a doğrudan bağlı ağ)
- **L:** Local (router arayüzünün kendi adresi)
- **S:** Static (elle yazılmış yol)
- **R:** RIP
- **O:** OSPF
- **D:** EIGRP
- **EX:** EIGRP external
- **B:** BGP
- **\*:** Candidate default (varsayılan yol adayı)

Anahtar kelimeler: router, routing table, default gateway, statik rota, dinamik rota, rip, ospf, eigrp, bgp, show ip route
