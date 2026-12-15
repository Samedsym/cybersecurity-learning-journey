# DHCP ve ARP

## DHCP (Dynamic Host Configuration Protocol)
Ağa bağlanan cihaza adresleme bilgilerini **otomatik** verir: IP adresi, subnet mask, default gateway, DNS ve diğer yapılandırma bilgileri.
- Adres cihaza kalıcı atanmaz, belirli bir süre için **kiralanır** (lease)
- Uygulama katmanı protokolüdür (UDP 67 sunucu, UDP 68 istemci)

### DHCPv4 çalışması (DORA)
1. **Discover:** İstemci, broadcast ile "DHCP sunucusu var mı?" mesajı gönderir
2. **Offer:** Sunucu bir IP teklif eder
3. **Request:** İstemci teklifi kabul ettiğini bildirir
4. **Acknowledgement (ACK):** Sunucu onaylar, adres kiralanır

### DHCP relay
- İstemci IP isterken broadcast gönderir, router'lar broadcast'i geçirmez
- DHCP sunucusu farklı bir ağdaysa **DHCP Relay Agent** gerekir
- Relay Agent (genelde router), istemcinin broadcast'ini sunucuya unicast olarak iletir ve cevabı geri taşır

## Ağlar arası iletişim
- **Fiziksel adres = MAC:** 48 bit, 2. katman, yerel ağda geçerli, kartın üzerinde
- **Mantıksal adres = IP:** 3. katman, ağlar arası, değiştirilebilir
- MAC ile IP arasındaki eşleşmeyi **ARP** sağlar
- Hedef aynı ağdaysa paket doğrudan hedefe gider
- Hedef farklı bir ağdaysa PC, hedefin değil **ağ geçidinin (router) MAC adresini** sorar

## ARP (Address Resolution Protocol)
- Amaç: Bilinen IP adresinden MAC adresini bulmak (aynı ağda)
- Kısacası: "Bu IP kimde?" sorusu

### ARP Request (broadcast)
- Source MAC: gönderenin MAC'i
- Destination MAC: `FFFF.FFFF.FFFF` (broadcast, herkese)
- Source IP: gönderenin IP'si (örn. 192.168.10.10)
- Destination IP: aranan IP (örn. 192.168.10.12)
- Mesaj: "Bu IP kimde, MAC'ini söyle."

### ARP Reply (unicast)
- Source MAC: cevap verenin MAC'i
- Destination MAC: isteği yapanın MAC'i
- Source IP: 192.168.10.12, Destination IP: 192.168.10.10
- Sadece isteği yapana gider

- Öğrenilen IP-MAC eşleşmesi **ARP tablosunda** tutulur (Linux'ta `arp -a` ya da `ip neigh`)
- Bir cihaza IP atandığında, cihaz o adresin başkasında olup olmadığını kontrol etmek için ARP sorgusu gönderebilir (adres çakışması tespiti)

### Unicast iletişim için gerekli bilgiler
Bir uç cihazın başka bir uç cihazla unicast iletişim kurabilmesi için şunları bilmesi gerekir:
1. Source MAC
2. Destination MAC
3. Source IP
4. Destination IP

### IP ve MAC adresleri yol boyunca nasıl değişir?
- **IP adresleri** kaynaktan hedefe varana kadar değişmez (NAT olmadığı sürece)
- **MAC adresleri** yerel ağ içindeki haberleşme için kullanıldığından, her ağ değiştirdikçe değişir
- Router, gelen çerçevenin MAC başlığını söker, atar, yeni ağ için yeniden yazar ve paketi tekrar ağa bırakır

Anahtar kelimeler: dhcp, dora, lease, relay, arp, arp request, arp reply, arp tablosu, broadcast, mac adresi
