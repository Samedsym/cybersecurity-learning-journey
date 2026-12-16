# Yönlendirme (Routing)

Bu dosya: Router ne yapar, paket hedefe nasıl ulaşır, default gateway, statik ve dinamik yönlendirme, routing tablosu.

## Yönlendirme nedir?
Farklı ağlar arasında veri trafiğinin **hangi yoldan gideceğine karar verme** işidir. Şehirler arası yol seçen bir navigasyon gibi düşün.

## Temel kavramlar
- **Router:** Farklı ağları birbirine bağlayan cihaz. OSI'nin **3. katmanında** çalışır, IP adresine bakar. Gelen paketi hedefine ulaştırmak için **en iyi yolu seçer**.
- **Yönlendirme tablosu (routing table):** Her router'da bulunan, "şu IP adreslerine şu yoldan gidilir" bilgisini tutan tablo. Router paket gelince buna bakar.

## Default gateway (varsayılan ağ geçidi)
Bilgisayarın **kendi ağının dışındaki** hedeflere paket göndermek için kullandığı router'ın IP adresidir (router'ın o ağa bakan arayüzü).

Nasıl çalışır:
- Hedef **kendi ağındaysa:** paket doğrudan hedefe gider
- Hedef **başka bir ağdaysa:** paket **ağ geçidine** gönderilir, router iletir
- Pakette **hedef IP değişmez**, ama hedef MAC adresi **ağ geçidinin MAC'i** olur

Ağ geçidi yoksa ya da yanlışsa: **yerel ağ çalışır, ama internete ve diğer ağlara çıkılmaz.** Bu klasik bir sorun gidermedir: "Aynı ağdaki cihazlara ping gidiyor ama internet yok" → default gateway'i kontrol et.

Linux'ta default gateway'i görmek için: `ip route` (`default via ...` satırı)

## Statik yönlendirme
Yolları **elle (manuel)** sen yazarsın. Küçük ve değişmeyen ağlarda kullanışlıdır, ama ağ büyüdükçe yönetmesi zorlaşır. Türleri:
1. **Standart statik rota:** Belli bir ağa giden yol
2. **Varsayılan statik rota (default):** "Bilmediğin her yere şuradan git"
3. **Yedek statik rota (floating):** Ana yol bozulunca devreye giren yedek yol
4. **Özel statik rota (summary):** Birden fazla ağı tek satırda özetleyen rota

## Dinamik yönlendirme
Yollar, router'lar arasında **protokollerle otomatik** öğrenilir. Bir yol bozulursa router'lar bunu birbirine bildirir, yeni yol bulunur. Büyük ağlarda bu kullanılır.
- Protokol örnekleri: **RIP, OSPF, EIGRP, BGP**
- **Connected** (doğrudan bağlı) ve **static** rotalar dinamik **değildir**

## Yönlendirme tablosunu okumak (Cisco `show ip route`)
Satırın **başındaki harf**, yolun nasıl öğrenildiğini gösterir:
- **C:** Connected, router'a **doğrudan bağlı** ağ
- **L:** Local, router arayüzünün kendi adresi
- **S:** Static, elle yazılmış yol
- **R:** RIP ile öğrenilmiş
- **O:** OSPF ile öğrenilmiş
- **D:** EIGRP ile öğrenilmiş
- **EX:** EIGRP external
- **B:** BGP ile öğrenilmiş
- **\*:** Candidate default, varsayılan yol adayı

Anahtar kelimeler: router, routing table, default gateway, statik rota, dinamik rota, rip, ospf, eigrp, bgp, show ip route, ip route
