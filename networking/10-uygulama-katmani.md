# Uygulama, Sunum ve Oturum Katmanları

## OSI ve TCP/IP karşılaştırması
- OSI'de üç ayrı katman: 7 Uygulama, 6 Sunum, 5 Oturum
- TCP/IP modelinde bu üçü **tek katman**: Uygulama katmanı
- Protokol örnekleri: HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, SSH
- Anahtar kelimeler: osi, tcp/ip, uygulama katmanı, sunum, oturum

## Uygulama katmanı (OSI 7)
- Kullanıcıyla **doğrudan** iletişim kuran katman
- Son kullanıcıların ağ hizmetlerine erişim sağladığı katman (web, e-posta, dosya aktarımı)
- Örnek protokoller: HTTP, SMTP, FTP, IMAP
- Not: Tarayıcı ya da mail programı bu katmanın kendisi değil, bu katmandaki protokolleri kullanan uygulamalardır

## Sunum katmanı (OSI 6)
- Verinin biçimlendirilmesi, sıkıştırılması, şifrelenmesi ve çözülmesi
  - Veri biçimlendirme (formatting)
  - Veri sıkıştırma (compression)
  - Şifreleme / çözme (encryption / decryption)
- Biçim örnekleri:
  - Video: MKV, MPG, MOV
  - Görüntü: GIF, JPG, PNG

## Oturum katmanı (OSI 5)
- İletişim oturumlarını **kurar, sürdürür, sonlandırır**
- Görevleri:
  - İletişim koordinasyonu (iki taraf arasında bilgi değişimi)
  - Oturum kontrolü: kurma (establishment), sürdürme (maintenance), sonlandırma (termination)
  - Hata giderme (kesilen oturumu kaldığı yerden sürdürme)
- Örnek: Zoom gibi bir uygulamada kullanıcılar arası bağlantının kurulması ve yönetilmesi

## TCP/IP uygulama katmanı
- İnternet iletişimi için gerekli **kontrol ve biçim bilgilerini** tanımlar
- Özellikleri:
  - Uyumluluk gereksinimi: farklı sistemlerin aynı protokolle anlaşabilmesi
  - Protokol bazlı çalışma: her hizmetin kendi protokolü var
  - Esneklik: yeni protokoller eklenebilir

## HTTP ve HTTPS
- **HTTP (Hypertext Transfer Protocol):** Web sayfalarını taşıyan protokol, **port 80**
- **HTML (Hypertext Markup Language):** Sayfanın **içeriğini** yazan biçim dili, protokol değil
- Çalışma mantığı: İstemci (client) istek yollar → ağ üzerinden → HTTP sunucusu cevap verir
- **Durumsuz (stateless):** Her istek bağımsızdır, sunucu önceki isteği hatırlamaz
  - Kullanıcıyı tanımak için çerez (cookie) ve oturum (session) kullanılır
- **HTTPS:** HTTP'nin **SSL/TLS ile şifrelenmiş** hâli, **port 443**
  - Günümüzde kullanılan şifreleme TLS, SSL eski ve güvensiz kabul edilir
- HTTP metotları (istek türleri):
  - `GET`: veri/sayfa al
  - `POST`: sunucuya veri gönder (form, giriş)
  - `PUT`: kaynağı oluştur/güncelle (yükle)
  - Diğerleri: `DELETE` sil, `HEAD` sadece başlıkları al
- Sık durum kodları: 200 başarılı, 301 yönlendirme, 403 yasak, 404 bulunamadı, 500 sunucu hatası
- Güvenlik: HTTP düz metin gider, ağı dinleyen (Wireshark gibi) içeriği okuyabilir
- Anahtar kelimeler: http, https, tls, stateless, get, post, put, cookie

## E-posta protokolleri
- Mantık: **Store and forward** (sakla ve ilet). Mail alıcı hazır olana kadar sunucuda saklanır.
- **SMTP (Simple Mail Transfer Protocol):** Mail **gönderme**, sunucudan sunucuya iletme
  - Port **25** (sunucular arası), 587 (kullanıcı gönderimi, kimlik doğrulamalı), 465 (SMTPS)
  - Temel akış: greeting (sunucunun karşılama mesajı) → gönderen bilgisi → **recipient** (alıcı bilgisi) → mail içeriği → bitiş
  - Komutlar: `HELO/EHLO`, `MAIL FROM`, `RCPT TO` (alıcı), `DATA`, `QUIT`
- **Spool:** Gelen mailin teslim edilene ya da alınana kadar sunucuda bekletildiği kuyruk/alan
- **POP3:** Mail **alma**, **port 110** (güvenli: 995)
  - Mailleri sunucudan istemciye **indirir**, genelde sunucudan siler
  - Mail tek cihazda kalır
- **IMAP:** Mail alma, **port 143** (güvenli: 993)
  - Mailler sunucuda **kalır**, cihazlar senkronize olur
  - Birden fazla cihazdan aynı kutuya erişmek için uygun
- POP3 ile IMAP farkı:
  - POP3: indir, (çoğunlukla) sunucudan sil, tek cihaz, internetsiz de okunur
  - IMAP: sunucuda tut, çok cihaz, klasör yapısı sunucuda, senkron
- Güvenlik: Şifresiz SMTP/POP3/IMAP trafiği düz metin gider. Phishing ve sahte mail saldırıları bu hizmetler üzerinden gelir.
- Anahtar kelimeler: smtp, pop3, imap, port 25, 110, 143, spool, store and forward

## FTP (File Transfer Protocol)
- İstemci ile sunucu arasında **dosya aktarımı** için geliştirildi
- İki ayrı bağlantı kullanır:
  - **TCP 21:** kontrol trafiği (komutlar, giriş)
  - **TCP 20:** veri aktarım trafiği (aktif modda)
- Veri yönü:
  - İndirme (download) = **pull** (sunucudan istemciye)
  - Yükleme (upload) = **push** (istemciden sunucuya)
- Modlar: Aktif modda veri bağlantısını sunucu başlatır (port 20), pasif modda istemci başlatır (sunucu rastgele yüksek port açar)
- Güvenlik: FTP **şifresiz**, kullanıcı adı ve parola düz metin gider. Güvenli alternatifler: SFTP (SSH üzerinden, port 22), FTPS (TLS ile)
- SOC açısından: FTP trafiği, anonim giriş ve brute force denemeleri alarm konusu olabilir
- Anahtar kelimeler: ftp, port 20, port 21, pull, push, sftp, ftps
