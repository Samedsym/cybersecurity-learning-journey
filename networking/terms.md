# Terimler ve Kısaltmalar

Hızlı bakış sözlüğü. Her satır: kısaltma, açılımı, tek cümlelik anlamı. Ayrıntı için ilgili konu dosyasına bak.

## Protokoller
- **ARP:** Address Resolution Protocol. IP adresinden MAC adresini bulur.
- **BGP:** Border Gateway Protocol. İnternetteki büyük ağlar arası yönlendirme protokolü.
- **DHCP:** Dynamic Host Configuration Protocol. Cihaza otomatik IP ve ağ ayarı verir.
- **DNS:** Domain Name System. Alan adını (google.com) IP adresine çevirir.
- **EIGRP:** Enhanced Interior Gateway Routing Protocol. Cisco'nun dinamik yönlendirme protokolü.
- **FTP:** File Transfer Protocol. Dosya aktarımı, şifresiz.
- **FTPS:** FTP over TLS. Şifreli FTP.
- **HTTP:** Hypertext Transfer Protocol. Web sayfalarını taşır, şifresiz.
- **HTTPS:** HTTP Secure. HTTP + TLS şifreleme.
- **ICMP:** Internet Control Message Protocol. Hata ve durum mesajları, ping ve traceroute bunu kullanır.
- **IMAP:** Internet Message Access Protocol. Maili sunucuda bırakıp okutur.
- **IP:** Internet Protocol. Adresleme ve paket yönlendirme.
- **OSPF:** Open Shortest Path First. Dinamik yönlendirme protokolü.
- **POP3:** Post Office Protocol v3. Maili sunucudan indirir.
- **RIP:** Routing Information Protocol. Eski, basit dinamik yönlendirme protokolü.
- **SFTP:** SSH File Transfer Protocol. SSH üzerinden güvenli dosya aktarımı.
- **SMB:** Server Message Block. Windows dosya paylaşımı.
- **SMTP:** Simple Mail Transfer Protocol. Mail gönderir.
- **SNMP:** Simple Network Management Protocol. Ağ cihazlarını izleme ve yönetme.
- **SSH:** Secure Shell. Şifreli uzaktan bağlantı.
- **TCP:** Transmission Control Protocol. Güvenilir, bağlantılı taşıma protokolü.
- **Telnet:** Şifresiz uzaktan bağlantı, eski ve güvensiz.
- **TFTP:** Trivial File Transfer Protocol. Basit, kimlik doğrulamasız dosya aktarımı.
- **TLS:** Transport Layer Security. Şifreleme katmanı (SSL'in yeni hali).
- **UDP:** User Datagram Protocol. Hızlı, bağlantısız, garanti vermeyen taşıma protokolü.
- **RDP:** Remote Desktop Protocol. Windows uzak masaüstü.

## Port numaraları
- **20:** FTP veri
- **21:** FTP kontrol
- **22:** SSH, SFTP
- **23:** Telnet
- **25:** SMTP
- **43:** WHOIS (alan adı sahibi sorgulama)
- **53:** DNS
- **67:** DHCP sunucu
- **68:** DHCP istemci
- **69:** TFTP
- **80:** HTTP
- **110:** POP3
- **143:** IMAP
- **161:** SNMP
- **443:** HTTPS
- **445:** SMB
- **465:** SMTP (baştan şifreli)
- **587:** SMTP (kullanıcıdan sunucuya gönderim)
- **993:** IMAP (şifreli)
- **995:** POP3 (şifreli)
- **3389:** RDP

## Ağ ve adresleme terimleri
- **APIPA:** Automatic Private IP Addressing. DHCP bulunamazsa cihazın kendine verdiği 169.254.x.x adresi.
- **CIDR:** Classless Inter-Domain Routing. IP/prefix yazımı (192.168.1.0/24).
- **FLSM:** Fixed Length Subnet Mask. Tüm alt ağlar aynı büyüklükte.
- **VLSM:** Variable Length Subnet Mask. Alt ağlar farklı büyüklükte.
- **GUA:** Global Unicast Address. IPv6'nın internette geçerli adresi.
- **LLA:** Link-Local Address. IPv6'nın yalnızca aynı bağlantıda geçerli adresi (fe80::).
- **ULA:** Unique Local Address. IPv6'nın özel adresi (fc00::/7).
- **EUI-64:** MAC adresinden IPv6 arayüz kimliği üretme yöntemi.
- **NAT:** Network Address Translation. Özel IP'yi genel IP'ye çevirir.
- **PAT:** Port Address Translation. Birçok cihazı tek genel IP ile çıkarır.
- **MAC:** Media Access Control. Ağ kartının fiziksel adresi.
- **OUI:** Organizationally Unique Identifier. MAC'in ilk yarısı, üreticiyi gösterir.
- **MTU:** Maximum Transmission Unit. En büyük paket boyutu (Ethernet'te 1500 bayt).
- **MSS:** Maximum Segment Size. TCP'nin tek segmentte taşıyabileceği veri boyutu.
- **TTL:** Time To Live. Paketin geçebileceği router sayısı ya da DNS kaydının önbellek süresi.
- **RIR:** Regional Internet Registry. Bölgesel IP dağıtım kuruluşu (RIPE, ARIN...).
- **IANA:** Internet Assigned Numbers Authority. IP ve port numaralarını koordine eden kuruluş.
- **ISP:** Internet Service Provider. İnternet servis sağlayıcı.
- **LAN:** Local Area Network. Yerel ağ.
- **WAN:** Wide Area Network. Geniş ağ.
- **WLAN:** Wireless LAN. Kablosuz yerel ağ.
- **NIC:** Network Interface Card. Ağ kartı.
- **SLA:** Service Level Agreement. Hizmet seviyesi sözleşmesi.
- **VLAN:** Virtual LAN. Fiziksel ağı mantıksal olarak bölme.
- **PDU:** Protocol Data Unit. Bir katmandaki veri birimi (segment, paket, çerçeve).
- **MX:** Mail Exchange. Alan adının mail sunucusunu gösteren DNS kaydı.
- **NS:** Name Server. Alan adının DNS sunucusunu gösteren kayıt.
- **EMI:** Electromagnetic Interference. Elektromanyetik parazit.
- **UTP:** Unshielded Twisted Pair. Ekransız bükümlü çift kablo.
- **STP:** Shielded Twisted Pair. Ekranlı bükümlü çift kablo.
- **TX / RX:** Transmit / Receive. Gönderme / alma.
- **PID:** Process ID. İşlem numarası.

## Güvenlik ve SOC terimleri
- **SOC:** Security Operations Center. Güvenlik operasyon merkezi.
- **SIEM:** Security Information and Event Management. Logları toplayıp analiz eden platform.
- **EDR:** Endpoint Detection and Response. Uç nokta tespit ve müdahale aracı.
- **IDS / IPS:** Intrusion Detection / Prevention System. Saldırı tespit / önleme sistemi.
- **IOC:** Indicator of Compromise. Ele geçirilme belirtisi (şüpheli IP, hash...).
- **TTP:** Tactics, Techniques and Procedures. Saldırganın çalışma yöntemi.
- **MITRE ATT&CK:** Saldırı taktik ve tekniklerinin bilgi tabanı.
- **OSINT:** Open Source Intelligence. Açık kaynak istihbaratı.
- **CTF:** Capture The Flag. Güvenlik yarışması.
- **PTES:** Penetration Testing Execution Standard. Sızma testi standardı.
- **OWASP:** Open Worldwide Application Security Project. Web güvenliği topluluğu ve standartları.
- **CVE:** Common Vulnerabilities and Exposures. Açık kimlik numarası (CVE-2024-1234).
- **Brute force:** Parola deneme saldırısı.
- **Phishing:** Sahte mail ya da sayfayla bilgi çalma.
- **Sniffing:** Ağ trafiğini dinleme.
- **Honeypot:** Saldırganı çekmek için kurulan sahte hedef.

## Modeller
- **OSI:** Open Systems Interconnection. 7 katmanlı referans model.
- **TCP/IP:** İnternetin kullandığı 4 katmanlı model.
- **T568A / T568B:** RJ-45 kablo uç renk standartları.
