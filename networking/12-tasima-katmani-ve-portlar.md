# Taşıma Katmanı, Portlar ve netstat

Bu dosya: Taşıma katmanı (TCP/UDP) ne yapar, port numaraları ne demek, hangi port hangi hizmete ait, netstat ile bağlantılar nasıl görülür.

## Taşıma katmanı nedir?
- OSI'de **4. katman** (Transport), TCP/IP'de **Taşıma** katmanı
- Veri birimi: **Segment** (TCP) / **Datagram** (UDP)
- Ana görevi: gönderilen verinin **tamamının** kaynak bilgisayardan hedef bilgisayara **güvenilir şekilde** ulaşmasını sağlamak

Nasıl çalışır:
1. Üst katmandan (oturum/uygulama) gelen büyük veriyi alır
2. Alt katmana göndermeden önce **parçalara (segment)** böler. Bu işe **segmentasyon** denir.
3. Hedefte parçalar birleştirilir

Kargo benzetmesi: Büyük bir eşyayı tek kolide gönderemezsin, parçalara bölüp numaralandırırsın. Karşıda numaralara bakıp birleştirirler, eksik koli varsa tekrar istenir.

### Taşıma katmanının işleri
- **Segmentasyon:** Veriyi parçalara bölmek ve hedefte birleştirmek
- **Akış kontrolü (flow control):** Gönderen, alıcının kaldırabileceğinden hızlı veri yollamasın
- **Hata kontrolü (error control):** Kaybolan ya da bozulan parçaları fark edip yeniden istemek
- **Multiplexing:** Aynı anda birçok uygulamanın aynı ağ bağlantısını kullanabilmesi. Portlar sayesinde olur.

### Taşıma katmanı protokolleri
- **TCP:** Güvenilir, bağlantı kurar, kayıp parçayı tekrar yollar. Web, mail, dosya aktarımı.
- **UDP:** Hızlı, bağlantı kurmaz, garanti vermez. DNS sorguları, DHCP, canlı yayın, oyun gibi hızın önemli olduğu işler.
- SPX: Eski Novell ağlarında kullanılan, bugün pratikte karşına çıkmayan protokol.

### Hangi protokol hangisinin üstünde çalışır?
- **HTTP, FTP, SMTP, DNS** → TCP → IP → LAN/WAN
- **DNS, TFTP** → UDP → IP → LAN/WAN
- DNS ikisini de kullanabilir (normal sorgu UDP, büyük cevaplar TCP)

## Port numarası nedir?
IP adresi cihazı bulur, **port ise cihazın içindeki hangi uygulamaya gideceğini** söyler. Bina adresi ve daire numarası gibi. Bilgisayarında aynı anda tarayıcı, mail ve oyun açıkken verilerin karışmamasının nedeni portlardır (multiplexing).

### Port aralıkları
- **Well Known Ports (iyi bilinen): 0-1023.** Standart hizmetler için ayrılmış. **Hedef (destination)** port olarak kullanılır.
- **Registered Ports (kayıtlı): 1024-49151.** Uygulamalara kayıtlı. Hem kaynak hem hedef olabilir.
- **Private / Dynamic Ports (özel): 49152-65535.** İstemci taraf geçici olarak seçer. **Kaynak (source)** port olarak kullanılır.

Örnek: Tarayıcın bir siteye bağlanırken kaynak port rastgele (örn. 51234), hedef port 443 olur.

### Socket
**IP adresi + port = socket.** Örnek: `192.168.1.10:443`. Bir bağlantı, iki socket arasındaki ilişkidir.

## İyi bilinen portlar
- **20:** FTP veri (TCP)
- **21:** FTP kontrol (TCP)
- **22:** SSH, güvenli uzaktan bağlantı, SFTP (TCP)
- **23:** Telnet, şifresiz uzaktan bağlantı, eski ve güvensiz (TCP)
- **25:** SMTP, mail gönderme (TCP)
- **53:** DNS, alan adı çözümleme (UDP, büyük cevaplarda TCP)
- **67:** DHCP sunucu (UDP)
- **68:** DHCP istemci (UDP)
- **69:** TFTP, basit dosya aktarımı (UDP)
- **80:** HTTP (TCP)
- **110:** POP3, mail indirme (TCP)
- **143:** IMAP, mail okuma (TCP)
- **161:** SNMP, ağ cihazlarını izleme (UDP)
- **443:** HTTPS, şifreli web (TCP)

SOC bakışı: Bu portların dışında beklenmedik açık bir port şüphelidir. 22, 23 gibi uzaktan erişim portlarının internete açık olması brute force saldırılarını çeker. Telnet (23) hiç kullanılmamalı.

## netstat
Bilgisayarın **ağ bağlantılarını** görmeye yarayan komut satırı aracı:
- Aktif bağlantıları gösterir
- Dinleyen portları gösterir
- Ağ istatistiklerini sağlar
- Yönlendirme tablosunu ve ağ arayüzlerini analiz etmeye yarar

### Seçenekler
- `netstat -a`: Tüm aktif bağlantıları **ve dinleyen portları** gösterir
- `netstat -n`: Adresleri isme çevirmeden **sayısal** gösterir, daha hızlıdır
- `netstat -t`: Sadece TCP bağlantıları (Linux)
- `netstat -u`: Sadece UDP bağlantıları (Linux)
- `netstat -p`: Linux'ta bağlantıyı hangi programın kullandığını gösterir. Windows'ta bir protokolü filtreler (örn. `netstat -p tcp`).
- `netstat -r`: Yönlendirme tablosunu gösterir
- `netstat -ano` (Windows): Bağlantılar + her birinin işlem numarası (PID)

Modern Linux'ta netstat yerine **`ss`** kullanılır, mantık aynıdır: `ss -tuln`

### Dinleyen port (LISTENING) ne demek?
Bir uygulamanın o portta **gelen bağlantıyı beklemesi**. Kapıyı açıp "kim gelirse karşılarım" diye beklemek gibi. Örnek: Web sunucusu 80 ve 443'ü dinler. Bir bilgisayarda dinleyen portlar, dışarıdan ulaşılabilecek kapılardır.

### Bağlantı durumları (State)
- **LISTENING:** Port açık, bağlantı bekliyor
- **ESTABLISHED:** Bağlantı kurulmuş, veri akışı **aktif olarak sürüyor**
- Diğerleri: TIME_WAIT (bağlantı kapandı, kısa süre bekleniyor), CLOSE_WAIT, SYN_SENT (bağlantı isteği gönderildi, cevap bekleniyor)

SOC bakışı: Bilinmeyen bir dış IP'ye giden ESTABLISHED bağlantı ya da kimsenin tanımadığı bir dinleyen port (örn. 4444) incelenmesi gereken bir işarettir.

Anahtar kelimeler: transport, tcp, udp, segment, datagram, segmentasyon, akış kontrolü, hata kontrolü, multiplexing, port, well known ports, socket, netstat, ss, listening, established, ftp, ssh, telnet, smtp, dns, dhcp, tftp, http, pop3, imap, snmp, https
