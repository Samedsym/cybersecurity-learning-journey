# DHCP ve ARP

Bu dosya: Cihazlar IP adresini nasıl otomatik alır (DHCP), IP adresinden MAC adresini nasıl bulurlar (ARP), IP ve MAC yolculuk boyunca nasıl değişir.

## DHCP (Dynamic Host Configuration Protocol)
**Ne işe yarar?** Ağa bağlanan bir cihaza adresleme bilgilerini **otomatik** verir: IP adresi, subnet mask, varsayılan ağ geçidi, DNS ve diğer ayarlar. Her cihaza elle IP yazmak zorunda kalmazsın.

- Adres cihaza **kalıcı verilmez**, belirli bir süre için **kiralanır** (lease). Süre dolunca yenilenir.
- Uygulama katmanı protokolüdür. UDP kullanır: sunucu **67**, istemci **68** numaralı port.
- Evde bu işi modem/router yapar.

### DHCP nasıl çalışır? (DORA)
Bir cihaz ağa bağlandığında dört adım olur. Adların baş harfleri DORA:
1. **Discover:** İstemci, **broadcast** ile "Burada DHCP sunucusu var mı?" diye herkese sorar
2. **Offer:** Sunucu bir IP teklif eder: "Sana şu adresi verebilirim."
3. **Request:** İstemci teklifi kabul ettiğini bildirir: "Tamam, bunu istiyorum."
4. **Acknowledgement (ACK):** Sunucu onaylar: "Adres artık senin, şu süreliğine."

Benzetme: Otele giriş. "Boş oda var mı?" (Discover) → "206 numara boş" (Offer) → "206'yı alıyorum" (Request) → "Anahtar burada, 3 gün geçerli" (ACK).

### DHCP relay (sunucu farklı ağdaysa)
- İstemci IP isterken **broadcast** gönderir, ama **router'lar broadcast'i geçirmez**
- DHCP sunucusu farklı bir ağdaysa istek ona ulaşmaz
- Çözüm: **DHCP Relay Agent** (genelde router). İstemcinin broadcast'ini alıp sunucuya **unicast** olarak iletir, cevabı da geri taşır.

## Ağlar arası iletişim: MAC mi IP mi?
Bir cihaz başka bir cihaza paket göndereceği zaman iki adres türü devrededir:
- **Fiziksel adres = MAC:** 48 bit, 2. katman, **yerel ağda** geçerli, ağ kartının üzerinde
- **Mantıksal adres = IP:** 3. katman, **ağlar arası** geçerli, değiştirilebilir
- İkisini birbirine bağlayan protokol: **ARP**

Kural:
- Hedef **aynı ağdaysa** paket doğrudan hedefe gider
- Hedef **farklı bir ağdaysa** PC, hedefin değil **ağ geçidinin (router) MAC adresini** sorar, çünkü paketi önce router'a verir

## ARP (Address Resolution Protocol)
**Ne işe yarar?** Bilinen bir **IP adresinden MAC adresini bulur** (aynı ağda). Kısacası: "Bu IP kimde?" sorusu.

### ARP Request (soru, broadcast)
Herkese gider, çünkü hedefin MAC'ini henüz bilmiyoruz.
- Source MAC: gönderenin MAC'i
- Destination MAC: `FFFF.FFFF.FFFF` (broadcast, herkese)
- Source IP: gönderenin IP'si (örn. 192.168.10.10)
- Destination IP: aranan IP (örn. 192.168.10.12)
- Anlamı: "192.168.10.12 kimse, MAC adresini söylesin."

### ARP Reply (cevap, unicast)
Sadece soruyu soran cihaza gider.
- Source MAC: cevap verenin MAC'i
- Destination MAC: soruyu soranın MAC'i
- Source IP: 192.168.10.12, Destination IP: 192.168.10.10
- Anlamı: "192.168.10.12 benim, MAC adresim bu."

### ARP tablosu
- Öğrenilen IP-MAC eşleşmesi **ARP tablosunda** saklanır, her seferinde sorulmaz
- Linux'ta görmek için: `arp -a` veya `ip neigh`
- Bir cihaza IP atandığında, cihaz o adresin başkasında olup olmadığını anlamak için ARP sorgusu gönderebilir (adres çakışması tespiti)

### Unicast iletişim için gerekli dört bilgi
Bir cihazın başka bir cihazla bire bir iletişim kurabilmesi için bunları bilmesi gerekir:
1. Source MAC (kendi MAC'i)
2. Destination MAC (hedefin ya da ağ geçidinin MAC'i)
3. Source IP
4. Destination IP

### IP ve MAC yol boyunca nasıl değişir?
- **IP adresleri** kaynaktan hedefe varana kadar **değişmez** (NAT olmadığı sürece). Mektubun üstündeki asıl alıcı adresi gibi.
- **MAC adresleri** sadece yerel ağdaki sıçrama (hop) için geçerli olduğundan, **her router'dan geçişte değişir**. Her durakta değişen "bir sonraki teslim noktası" gibi.
- Router gelen çerçevenin **MAC başlığını söker**, atar, yeni ağ için yeniden yazar ve paketi tekrar ağa bırakır.

Örnek: PC-A, başka bir ağdaki PC-C'ye paket gönderir. Hedef IP = PC-C'nin IP'si. Hedef MAC = **router'ın MAC'i** (çünkü paket önce router'a gider). Router paketi alınca MAC'i yeniden yazar, hedef ağda PC-C'nin MAC'ini kullanarak teslim eder. IP'ler hiç değişmedi.

Anahtar kelimeler: dhcp, dora, discover, offer, request, ack, lease, relay, arp, arp request, arp reply, arp tablosu, mac adresi, broadcast
