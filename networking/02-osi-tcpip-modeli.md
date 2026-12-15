# OSI ve TCP/IP Modelleri

## OSI (Open Systems Interconnection) referans modeli
- 7 katmanlı teorik referans modeldir
- Veri göndericide 7 → 1 yönünde (uygulamadan kabloya), alıcıda 1 → 7 yönünde (kabloda uygulamaya) ilerler
- Hafıza cümlesi (7 → 1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

### Katmanlar
- **7. Uygulama (Application):** Uygulamaların ağ hizmetlerine eriştiği, işlemler arası iletişim için kullanılan protokolleri içerir
  - PDU: Veri. Cihaz: uç cihazlar, ağ geçidi (gateway)
- **6. Sunum (Presentation):** Verinin ortak temsilini sağlar: biçimlendirme, sıkıştırma, şifreleme/çözme
  - PDU: Veri
- **5. Oturum (Session):** İletişim diyaloğunu organize eder, oturumu açar, yönetir, kapatır
  - PDU: Veri
- **4. Taşıma (Transport):** Uç cihazlar arasındaki iletişim için veriyi segmentlere ayırma, aktarma ve yeniden birleştirme (TCP/UDP)
  - PDU: Segment (TCP) / Datagram (UDP)
- **3. Ağ (Network):** Mantıksal adresleme (IP) ve ağlar arası yönlendirme
  - PDU: Paket (Packet). Cihaz: router, Layer 3 switch
- **2. Veri Bağı (Data Link):** Aynı ağdaki cihazlar arasında çerçeve (frame) iletimi, fiziksel adresleme (MAC), hata tespiti
  - PDU: Çerçeve (Frame). Cihaz: bridge, Layer 2 switch, NIC (ağ kartı)
- **1. Fiziksel (Physical):** Bitleri sinyal olarak (elektrik, ışık, radyo dalgası) ileten kablo, bağlantı ucu ve elektriksel özellikler
  - PDU: Bit. Cihaz: repeater, hub

### Katman grupları
- Üst katmanlar: 7, 6, 5 (uygulamayla ilgili)
- Alt katmanlar: 4, 3, 2, 1 (veri akışıyla ilgili)
- Bazı kaynaklar ana bilgisayar (host) katmanlarını 7-4, ortam (media) katmanlarını 3-1 olarak ayırır. Gruplama kaynağa göre değişir.

### PDU, encapsulation, decapsulation
- **PDU (Protocol Data Unit):** Verinin bir katmanda aldığı biçim ve ona verilen isim
- **Encapsulation (kapsülleme):** Veri yukarıdan aşağıya inerken her katman kendi header'ını ekler
- **Decapsulation:** Alıcı tarafta her katman kendi header'ını çıkarır
- Sıra: Veri (7-5) → Segment/Datagram (4) → Paket (3) → Çerçeve (2) → Bit (1)
- Aynı veri her katmanda farklı bir isimle sarılır

### Cihazlar ve katmanlar
- Router = Layer 3
- Switch = Layer 2 (Layer 3 switch ayrıca yönlendirme yapar)
- Hub = Layer 1

## TCP/IP modeli
- 4 katmanlı, internetin gerçekte kullandığı modeldir
- OSI ile karşılığı:
  - **Uygulama (Application):** OSI 7, 6, 5 (üç katman tek katmanda)
  - **Taşıma (Transport):** OSI 4
  - **İnternet (Internet):** OSI 3
  - **Ağ Erişimi (Network Access):** OSI 2, 1 (iki katman birlikte)
- OSI teorik referans modeldir, TCP/IP uygulamada kullanılan modeldir

Anahtar kelimeler: osi, tcp/ip, katmanlar, pdu, encapsulation, segment, paket, frame, bit, 7 katman
