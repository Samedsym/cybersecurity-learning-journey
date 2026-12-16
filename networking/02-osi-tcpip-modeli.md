# OSI ve TCP/IP Modelleri

Bu dosya: Ağ iletişimini **katmanlara** bölen iki model (OSI ve TCP/IP), her katmanın görevi, verinin yolculuğu.

## Neden katman var?
Bir bilgisayardan başka bir bilgisayara veri göndermek karmaşık bir iştir. Bu işi **adımlara (katmanlara)** bölerek her adımı ayrı ele alırız. Kargo göndermeye benzer: mektubu yazarsın, zarfa koyarsın, adres yazarsın, postacı taşır. Her adımı ayrı kişi yapar, birbirinin işine karışmaz.

Katmanlar sayesinde:
- Bir sorun çıkınca **hangi katmanda** olduğunu bulup orada ararsın
- Farklı üreticilerin cihazları birlikte çalışır
- Bir katmanı değiştirmek diğerlerini bozmaz

## OSI modeli (7 katman)
OSI (Open Systems Interconnection), ağ iletişimini 7 katmana bölen **teorik referans modeldir**.

Veri **gönderen** tarafta 7 → 1 yönünde (uygulamadan kabloya) iner, **alıcı** tarafta 1 → 7 yönünde (kabloda uygulamaya) çıkar.

Hafıza cümlesi (7 → 1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
(Application, Presentation, Session, Transport, Network, Data Link, Physical)

### Katmanlar
- **7. Uygulama (Application):** Kullanıcının uygulamalarının ağ hizmetlerine eriştiği katman. Örnek protokoller: HTTP, SMTP, DNS. Veri birimi: **Veri (Data)**.
- **6. Sunum (Presentation):** Verinin **biçimini** ayarlar: biçimlendirme, sıkıştırma, şifreleme/çözme. Veri birimi: Veri.
- **5. Oturum (Session):** İletişim **oturumunu** açar, yönetir, kapatır. Veri birimi: Veri.
- **4. Taşıma (Transport):** Uçtan uca iletişim. Veriyi **parçalara (segment)** böler, hedefte birleştirir. Protokoller: **TCP** ve **UDP**. Veri birimi: **Segment** (TCP) / **Datagram** (UDP).
- **3. Ağ (Network):** **IP adresleme** ve ağlar arası **yönlendirme**. Cihaz: **router**, Layer 3 switch. Veri birimi: **Paket (Packet)**.
- **2. Veri Bağı (Data Link):** Aynı ağdaki cihazlar arasında **MAC adresiyle** teslimat, hata tespiti. Cihaz: **switch**, bridge, ağ kartı (NIC). Veri birimi: **Çerçeve (Frame)**.
- **1. Fiziksel (Physical):** Bitleri **sinyal** olarak (elektrik, ışık, radyo dalgası) taşır. Kablolar, bağlantı uçları. Cihaz: **hub**, repeater. Veri birimi: **Bit**.

### Hangi sorun hangi katmanda?
Sorun giderirken işe yarayan pratik bir bakış:
- Kablo takılı değil, kablo bozuk → **1. katman**
- Switch, MAC adresi, aynı ağdaki cihaz konuşmuyor → **2. katman**
- IP adresi, router, gateway, ping gitmiyor → **3. katman**
- Port, TCP/UDP, güvenlik duvarı bir portu kapatmış → **4. katman**
- Uygulamanın kendisi (web sayfası açılmıyor, mail gelmiyor) → **5-7. katman**

### Katman grupları
- **Üst katmanlar:** 7, 6, 5 (uygulamayla ilgili)
- **Alt katmanlar:** 4, 3, 2, 1 (verinin taşınmasıyla ilgili)
- Bazı kaynaklar ana bilgisayar (host) katmanlarını 7-4, ortam (media) katmanlarını 3-1 olarak ayırır. Gruplama kaynağa göre değişir.

## Veri katmanlardan geçerken ne olur? (Encapsulation)
- **PDU (Protocol Data Unit):** Verinin bir katmanda aldığı **biçim ve ismidir** (segment, paket, çerçeve...).
- **Encapsulation (kapsülleme):** Veri yukarıdan aşağıya inerken her katman kendi **başlık bilgisini (header)** ekler. Mektubu önce zarfa, sonra kargo kutusuna koymaya benzer.
- **Decapsulation:** Alıcı tarafta her katman kendi başlığını **çıkarır**, veri yukarı çıkar. Kutuyu ve zarfı açıp mektubu okumak gibi.

Verinin aldığı biçimler (yukarıdan aşağıya):
- Veri (7-5) → **Segment/Datagram** (4) → **Paket** (3) → **Çerçeve** (2) → **Bit** (1)

### Cihazlar ve katmanlar
- **Router:** Layer 3 (IP adresine bakar)
- **Switch:** Layer 2 (MAC adresine bakar). Layer 3 switch ayrıca yönlendirme yapabilir.
- **Hub:** Layer 1 (gelen sinyali herkese çoğaltır, akıllı değildir)

## TCP/IP modeli (4 katman)
TCP/IP, internetin **gerçekte kullandığı** modeldir. OSI teori, TCP/IP uygulamadır.

OSI ile karşılığı:
- **Uygulama (Application):** OSI 7 + 6 + 5 (üç katman tek katmanda)
- **Taşıma (Transport):** OSI 4
- **İnternet (Internet):** OSI 3
- **Ağ Erişimi (Network Access):** OSI 2 + 1 (iki katman birlikte)

Pratik fark: OSI "ders kitabı" modeli, TCP/IP internetin çalışma şekli. İş görüşmelerinde ve sorun gidermede genelde OSI katman numaralarıyla konuşulur ("3. katman sorunu" gibi).

Anahtar kelimeler: osi, tcp/ip, 7 katman, pdu, encapsulation, decapsulation, segment, paket, frame, bit, katmanlar
