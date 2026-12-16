# Uygulama, Sunum ve Oturum Katmanları

Bu dosya: Kullanıcıya en yakın üç katman, web (HTTP/HTTPS), e-posta (SMTP/POP3/IMAP) ve dosya aktarımı (FTP).

## Üç katman, tek katman
- **OSI modelinde** üç ayrı katman var: **7 Uygulama, 6 Sunum, 5 Oturum**
- **TCP/IP modelinde** bu üçü **tek katman**: Uygulama katmanı
- Bu katmanın protokolleri: HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, SSH

### 7. Uygulama katmanı
- Kullanıcıyla **doğrudan** ilgilenen katman
- Kullanıcıların ağ hizmetlerine (web, e-posta, dosya aktarımı) eriştiği katman
- **Dikkat:** Tarayıcı ya da mail programı bu katmanın *kendisi* değil. Onlar, bu katmandaki protokolleri (HTTP, SMTP gibi) **kullanan uygulamalardır.**

### 6. Sunum katmanı
Verinin **biçimiyle** ilgilenir:
- **Biçimlendirme (formatting):** Verinin ortak bir biçime çevrilmesi
- **Sıkıştırma (compression):** Verinin küçültülmesi
- **Şifreleme / çözme (encryption / decryption)**
- Biçim örnekleri: video (MKV, MPG, MOV), görüntü (GIF, JPG, PNG)

### 5. Oturum katmanı
İletişimin **oturumunu** (konuşma süresini) yönetir:
- **Kurma** (establishment), **sürdürme** (maintenance), **sonlandırma** (termination)
- İki taraf arasında bilgi alışverişini koordine eder
- Hata durumunda oturumu kaldığı yerden sürdürmeye yardım eder
- Örnek: Zoom gibi bir uygulamada kullanıcılar arasındaki bağlantının kurulup yönetilmesi

### TCP/IP uygulama katmanının görevi
İnternet iletişimi için gerekli **kontrol ve biçim bilgilerini** tanımlar. Özellikleri:
- **Uyumluluk:** Farklı sistemler aynı protokolle anlaşabilir
- **Protokol bazlı çalışma:** Her hizmetin kendi protokolü var
- **Esneklik:** Yeni protokoller eklenebilir

## HTTP ve HTTPS (web)

### HTTP nedir?
**HTTP (Hypertext Transfer Protocol):** Tarayıcı ile web sunucusu arasında **web sayfalarını taşıyan** protokol. **Port 80** kullanır.
- **HTML (Hypertext Markup Language)** ise protokol değil, sayfanın **içeriğini yazmak için kullanılan biçim dilidir.** HTTP taşır, HTML içeriktir.

### Nasıl çalışır? (istek ve cevap)
1. İstemci (tarayıcı) sunucuya bir **istek (request)** gönderir: "Bu sayfayı ver."
2. Sunucu bir **cevap (response)** döner: sayfa içeriği + bir durum kodu

### Durumsuz (stateless) ne demek?
HTTP'de **her istek bağımsızdır**, sunucu önceki isteği hatırlamaz. Peki siteye giriş yaptığında neden hatırlıyor? Çünkü kullanıcıyı tanımak için **çerez (cookie)** ve **oturum (session)** kullanılır. Sunucu sana bir kimlik biletiyle gelirsin, her istekte onu gösterirsin.

### HTTP metotları (istek türleri)
- **GET:** Veri/sayfa **al**
- **POST:** Sunucuya veri **gönder** (form, giriş bilgisi)
- **PUT:** Bir kaynağı oluştur/güncelle (**yükle**)
- Diğerleri: **DELETE** (sil), **HEAD** (sadece başlıkları al)

### Sık durum kodları
- **200:** Başarılı
- **301:** Yönlendirme (sayfa taşınmış)
- **403:** Yasak (erişim izni yok)
- **404:** Bulunamadı
- **500:** Sunucu hatası

### HTTPS
**HTTPS = HTTP + şifreleme (SSL/TLS).** **Port 443** kullanır.
- Günümüzde kullanılan şifreleme **TLS**. SSL eski ve güvensiz sayılır.
- HTTP'de veri **düz metin** gider, ağı dinleyen (örn. Wireshark) içeriği okuyabilir. HTTPS'de şifreli olduğu için okunamaz.

## E-posta protokolleri

### Mail nasıl gider?
Mail gönderenden alıcıya tek hamlede gitmez, postane mantığıyla çalışır:
1. Sen maili yazıp gönderirsin, mail **kendi mail sunucuna** gider
2. Senin sunucun maili **alıcının mail sunucusuna** iletir
3. Alıcının sunucusu maili **kutuda bekletir**, alıcı bağlanıp alana kadar saklar
4. Alıcı mailini sunucudan **çeker**

Bu yönteme **store and forward** (sakla ve ilet) denir. Mailin bekletildiği kuyruk/alana **spool** denir.

### Üç protokol, üç iş
- **SMTP (Simple Mail Transfer Protocol):** Maili **gönderir** (adım 1 ve 2)
- **POP3:** Maili sunucudan **indirip alır** (adım 4), genelde sunucudan siler
- **IMAP:** Maili **sunucuda bırakıp** okutur (adım 4), telefon ve bilgisayar aynı kutuyu görür

### POP3 ile IMAP farkı
- **POP3:** Postadan mektubu **eve getirmek** gibi. Mektup artık sende, postanede kalmadı. Tek cihaz, internetsiz de okunur.
- **IMAP:** Postanede **kutuda okumak** gibi. İstediğin yerden bakarsın, mektup orada durur. Birden fazla cihaz senkron çalışır, klasör yapısı sunucudadır.

### SMTP akışı
Bir mail gönderilirken SMTP sunucusuyla şu konuşma geçer:
1. **Greeting:** Sunucu bağlantı kurulunca bir karşılama mesajı gönderir
2. `HELO` / `EHLO`: İstemci kendini tanıtır
3. `MAIL FROM`: Gönderen kim
4. `RCPT TO`: Alıcı (**recipient**) kim
5. `DATA`: Mail içeriği
6. `QUIT`: Bağlantıyı kapat

### Port numaraları
**Port**, sunucudaki bir hizmetin **kapı numarasıdır.** Her protokol kendi kapısını dinler:
- **SMTP:** 25 (sunucular arası). Kullanıcıdan sunucuya gönderimde **587** (kimlik doğrulamalı) ya da **465** (baştan şifreli).
- **POP3:** **110**. Şifreli sürümü (POP3S): **995**
- **IMAP:** **143**. Şifreli sürümü (IMAPS): **993**

**Neden iki kapı var?** Normal kapıdan (25, 110, 143) bağlanırsan kullanıcı adı ve parola **düz yazı** gider, ağı dinleyen okuyabilir. Şifreli kapıdan (587, 995, 993) gidersen veri şifrelenir. Mümkünse şifreli kapıyı kullan.

### Güvenlik (SOC)
Phishing ve sahte mail saldırıları bu protokoller üzerinden gelir. SOC'ta mail başlıklarına (header) ve gönderen sunucuya bakılır.

## FTP (dosya aktarımı)

### FTP nedir?
**FTP (File Transfer Protocol):** İstemci ile sunucu arasında **dosya aktarmak** için geliştirilmiş protokol.

### İki ayrı bağlantı kullanır
- **TCP 21:** **Kontrol** bağlantısı. Giriş yapma, komut gönderme (dosya listele, indir, yükle) buradan gider.
- **TCP 20:** **Veri** bağlantısı (aktif modda). Dosyanın kendisi buradan akar.

Telefon benzetmesi: 21 numaralı hat "konuşma" hattı (ne yapacağını söylersin), 20 numaralı hat "kargo" hattı (dosya buradan gider).

### Veri yönü
- **İndirme (download) = pull:** Sunucudan istemciye
- **Yükleme (upload) = push:** İstemciden sunucuya

### Aktif ve pasif mod
- **Aktif mod:** Veri bağlantısını **sunucu** başlatır (port 20). Güvenlik duvarı arkasındaki istemcilerde sorun çıkarabilir.
- **Pasif mod:** Veri bağlantısını **istemci** başlatır, sunucu rastgele yüksek numaralı bir port açar. Güvenlik duvarlarıyla daha uyumludur.

### Güvenlik
- FTP **şifresizdir**: kullanıcı adı, parola ve dosyalar **düz metin** gider, ağı dinleyen okuyabilir
- Güvenli alternatifler: **SFTP** (SSH üzerinden, port 22) ve **FTPS** (TLS ile)
- SOC açısından: FTP trafiği, **anonim giriş** (parolasız) ve brute force (parola deneme) saldırıları alarm konusu olabilir

Anahtar kelimeler: http, https, tls, stateless, cookie, get, post, put, smtp, pop3, imap, spool, store and forward, port 25, port 110, port 143, ftp, port 21, port 20, sftp, ftps
