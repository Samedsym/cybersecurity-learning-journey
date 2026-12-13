# Linux Temel Komutlar (Linux 101)

Linux 101 komut referansı. Her komut için açıklama, önemli parametreler ve örnek kullanım var.
Bir komutun ayrıntısı için `man komut` veya `komut --help`.

---

## Gezinme
- `pwd`: Bulunduğum dizini göster.
- `ls`: Dosyaları listele.
  - `ls -l` ayrıntılı (izin, sahip, boyut, tarih)
  - `ls -a` gizli dosyalar dahil (adı `.` ile başlayanlar)
  - `ls -la` ikisi birden, `ls -lh` boyutlar okunaklı (KB/MB)
  - `ls -ld klasör` klasörün kendi bilgisi (içindekileri değil)
- `cd klasör`: Klasöre gir.
  - `cd ..` bir üst klasör, `cd ~` veya `cd` ev dizini, `cd -` önceki dizin
- `tree`: Klasör yapısını ağaç olarak göster (yoksa `sudo apt install tree`).
- Yol türleri:
  - Mutlak yol `/` ile başlar: `/home/kali/Desktop`
  - Göreli yol bulunduğun yerden başlar: `linux/networking`
  - `~` ev dizini, `.` bulunduğum dizin, `..` üst dizin
- Anahtar kelimeler: gezinme, cd, ls, pwd, mutlak yol, göreli yol, gizli dosya

## Dosya ve klasör işlemleri
- `mkdir klasör`: Klasör oluştur. `mkdir -p a/b/c` ara klasörlerle birlikte.
- `touch dosya`: Boş dosya oluştur (varsa zaman damgasını günceller).
- `cp kaynak hedef`: Kopyala. Klasör için `cp -r klasör hedef`.
- `mv kaynak hedef`: Taşı veya yeniden adlandır.
  - Hedef yoksa yeniden adlandırır: `mv eski.txt yeni.txt`
  - Hedef klasörse içine taşır: `mv dosya klasör/`
  - Dikkat: hedefin başına yanlışlıkla `/` koyma, kök dizine gider.
- `rm dosya`: Sil. Çöp kutusu yok, geri dönüş yok.
  - `rm -f` sormadan sil, hata verme (force)
  - `rm -r klasör` klasörü ve içindekileri sil (recursive)
  - `rm -d klasör` sadece boş klasörü sil
  - `rm -rf klasör` sormadan, klasörü ve içini sil
  - `rm -rf zeek*` adı `zeek` ile başlayan her şeyi sil (`*` joker karakter)
  - `rm -i dosya` silmeden önce sorar (emin değilsen)
- `rmdir klasör`: Sadece boş klasörü siler (daha güvenli).
- `ln -s hedef kısayol`: Sembolik bağlantı (kısayol) oluştur.
- Anahtar kelimeler: mkdir, touch, cp, mv, rm, rmdir, taşı, kopyala, sil, yeniden adlandır, ln

## Dosya içeriğini görme ve düzenleme
- `cat dosya`: İçeriğin tamamını yazdır. `cat -n dosya` satır numarasıyla.
- `less dosya`: Sayfa sayfa oku, geri de gidilir.
  - `q` çık, `Space` sonraki sayfa, `/kelime` ara, `n` sonraki eşleşme
- `more dosya`: Sayfa sayfa oku (sadece ileri). Dosya adı `more`'dan sonra yazılır.
- `head -n 10 dosya`: İlk 10 satır (varsayılan 10).
- `tail -n 10 dosya`: Son 10 satır.
  - `tail -f dosya` dosyayı canlı izler (log takibi, `Ctrl+C` ile çık)
- `wc dosya`: Satır, sözcük, bayt sayısı.
  - `wc -l` satır, `wc -w` sözcük, `wc -c` bayt
- `nano dosya`: Basit editör (kaydet `Ctrl+O`, çık `Ctrl+X`).
- `vim dosya`: Güçlü editör.
  - `i` yazma moduna geç, `Esc` komut moduna dön
  - `:wq` kaydet ve çık, `:q!` kaydetmeden çık, `:w` sadece kaydet
  - `/kelime` ara, `dd` satır sil, `u` geri al
  - Metin yapıştırırken girinti bozulursa önce `:set paste` yaz
- Anahtar kelimeler: cat, less, more, head, tail, wc, nano, vim, içerik görüntüleme

## Arama
- `grep "kelime" dosya`: Dosyada kelime geçen satırları göster.
  - `-i` büyük/küçük harf fark etmez
  - `-r` klasörün altındaki tüm dosyalarda ara (recursive)
  - `-n` satır numarası göster
  - `-v` kelimeyi **içermeyen** satırları göster
  - `-c` kaç satır eşleşti
  - `-E` genişletilmiş regex (örn. `grep -E "ssh|ftp" dosya`)
  - Örnek: `grep -i -r "password" .` bulunduğun klasörde ara
- `find nereden -şartlar`: Klasörleri gezerek arar (yavaş ama güncel).
  - `-name "ad"` ada göre (`-iname` büyük/küçük harf fark etmez)
  - `-type f` dosya, `-type d` klasör
  - `-size 1033c` boyuta göre (`c` bayt, `k` KB, `M` MB)
  - `-user kullanıcı`, `-group grup` sahibine göre
  - `-perm -4000` izne göre (SUID dosyalar)
  - `-executable` çalıştırılabilir, başına `!` koyarsan tersi (`! -executable`)
  - Şartlar arka arkaya yazılınca **hepsine** uyanlar çıkar
  - Örnek: `find / -type f -user kullanıcı -size 33c 2>/dev/null`
  - `2>/dev/null` hata mesajlarını (Permission denied) gizler
- `locate dosya`: Dosya adını bir veritabanından hızlıca arar.
  - Veritabanı eski olabilir: `sudo updatedb` ile yenile
- `which komut`: Komutun hangi yolda olduğunu göster. `whereis komut` benzeri.
- `*` joker karakteri **gizli dosyaları (nokta ile başlayanları) göstermez**, `find` ve `ls -a` gösterir.
- Anahtar kelimeler: grep, find, locate, which, arama, bul, joker karakter

## Pipe, yönlendirme, metin işleme
- `komut1 | komut2`: Birinin **çıktısını** diğerine **girdi** yapar.
  - Pipe iki komutu sırayla çalıştırmaz, veriyi aktarır. Sırayla çalıştırmak için `komut1 ; komut2`.
  - Pipe'ın başındaki komut veri üretmeli (`cat`, `grep dosya`, `strings dosya`).
  - Örnek: `ls -l | grep ".md"`
  - Örnek: `cat /var/log/auth.log | grep "Failed" | wc -l`
- `>`: Çıktıyı dosyaya yaz (üzerine yazar). `>>` sonuna ekler.
  - `echo "merhaba" > not.txt` (aynı adda klasör varsa hata verir: "Is a directory")
- `2>`: Hata çıktısını yönlendir. `2>/dev/null` hataları çöpe at. `&>` ikisini birden.
- `sort dosya`: Satırları sırala. `-n` sayısal, `-r` tersten, `-u` tekrarları atar.
- `uniq`: Tekrarlayan satırlarla ilgilenir, ama sadece **yan yana** olanları görür, bu yüzden önce `sort` gerekir.
  - `sort dosya | uniq` tekrarları teke indir
  - `sort dosya | uniq -u` sadece **bir kez geçen** satırlar
  - `sort dosya | uniq -d` birden fazla geçenler
  - `sort dosya | uniq -c` her satırın kaç kez geçtiğini say
- `cut`: Satırdan alan seç.
  - `-d " "` ayırıcı karakter, `-f 1` hangi alan, `-f 1,3` birden fazla alan
  - Örnek: `cut -d ":" -f 1 /etc/passwd` kullanıcı adlarını listeler
- `tr 'a-z' 'A-Z'`: Karakterleri çevir/sil. Örnek: `echo selam | tr 'a-z' 'A-Z'`
- `tee dosya`: Çıktıyı hem ekrana hem dosyaya yazar. `komut | tee dosya`
- Log analizi örneği: `more /var/log/Xorg.0.log | grep "EventToCore" | cut -d " " -f 1`
  - Logu oku, "EventToCore" içeren satırları süz, her satırın ilk sözcüğünü al
- Anahtar kelimeler: pipe, yönlendirme, redirect, sort, uniq, cut, tr, tee, wc

## Dosya türü ve veri kodlama
- `file dosya`: Dosyanın gerçek türünü söyler (ASCII text, data, ELF, zip...). Uzantıya güvenme.
  - Birden fazla dosyaya: `file ./*`
- `strings dosya`: İkili (binary) dosyadaki okunabilir metinleri çıkarır.
  - Örnek: `strings program.bin | grep "http"`
- `base64 dosya`: Base64 ile kodla. `base64 -d dosya` **çöz** (decode).
  - Base64 şifreleme değil, kodlamadır, geri çevrilebilir.
- `xxd dosya`: Hex (onaltılık) dökümü. `xxd -r` hex dökümünü ikili dosyaya çevirir.
- Anahtar kelimeler: file, strings, base64, xxd, hex, binary, decode

## Hash ve bütünlük
- `md5sum dosya`: MD5 özeti. `sha256sum dosya`: SHA-256 özeti (daha güvenli).
  - İki dosyanın özeti aynıysa içerikleri aynıdır
  - İndirilen dosyanın (ISO gibi) bozulmadığını/değiştirilmediğini doğrulamak için
  - `sha256sum -c liste.sha256` listedeki özetlerle toplu doğrulama
- Hash nedir:
  - Veriyi (parola, dosya) sabit uzunlukta bir parmak izine çeviren **tek yönlü** işlem
  - Geri çevrilemez, sadece tahmin edip karşılaştırarak kırılır
  - Şifrelemeden farkı: şifreleme anahtarla geri çözülür, hash çözülmez
- Hash tipi = hangi algoritmayla üretildiği (MD5, SHA-1, SHA-256, bcrypt, NTLM...)
  - Uzunluktan tahmin edilir: MD5 32, SHA-1 40, SHA-256 64 karakter
  - `/etc/shadow` içinde başındaki işaret: `$1$` MD5, `$5$` SHA-256, `$6$` SHA-512, `$y$` yescrypt
  - Parolalara "salt" (rastgele ek) katılır, aynı parola farklı hash verir
  - Araçlar: `hash-identifier`, `hashid` (tip bulma), `john`, `hashcat` (kırma)
- Anahtar kelimeler: hash, md5sum, sha256sum, bütünlük, integrity, salt, hash tipi

## Sistem bilgisi ve disk
- `uptime`: Sistem ne kadardır açık, yük ortalaması.
- `date`: Tarih ve saat.
- `uname -a`: Çekirdek ve sistem bilgisi (`-r` sadece çekirdek sürümü).
- `hostname`: Makine adı.
- `df -h`: Disk doluluğu. `du -sh klasör` klasör boyutu.
- `free -h`: RAM kullanımı.
- `sudo reboot`, `sudo poweroff`: Yeniden başlat, kapat.
- Anahtar kelimeler: uptime, date, uname, df, du, free, disk, ram

## Kullanıcı ve yetki
- Kim olduğum:
  - `whoami` kullanıcı adım, `id` UID/GID ve gruplar, `groups [kullanıcı]` gruplar
  - `who` / `w` oturum açmış kullanıcılar, `last` son girişler, `lastlog` son giriş zamanları
- `sudo komut`: Komutu yönetici (root) yetkisiyle çalıştır.
  - `sudo -i` root kabuğuna geç
  - `sudo -u kullanıcı komut` başka kullanıcı olarak çalıştır
  - `sudo -l` hangi komutları sudo ile çalıştırabileceğini listeler (yetki yükseltmede ilk bakılan yer)
  - `sudo !!` bir önceki komutu sudo ile tekrar çalıştırır
  - `visudo` `/etc/sudoers` dosyasını güvenli düzenler
- `su - kullanıcı`: Başka kullanıcıya geç (`-` o kullanıcının ortamını yükler).
- `passwd`: Parolayı değiştir. `sudo passwd kullanıcı` başkasının.
  - `sudo passwd -l kullanıcı` hesabı kilitle, `-u` kilidi aç
- Kullanıcı ekleme/silme:
  - `sudo adduser kullanıcı` soru sorarak ekler (Debian/Kali'de kolay yol)
  - `sudo useradd -m -s /bin/bash -G grup1,grup2 kullanıcı` (`-m` ev dizini, `-s` kabuk, `-G` ek gruplar)
  - `sudo usermod -aG grup kullanıcı` gruba ekle. **`-a` şart**, yoksa diğer gruplardan çıkarır.
  - Birden fazla grup: `sudo usermod -aG sudo,docker,wireshark kullanıcı` (virgülle, boşluksuz)
  - `sudo usermod -s /bin/bash kullanıcı` kabuğu değiştir
  - `sudo userdel -r kullanıcı` sil (`-r` ev dizinini de siler), `sudo deluser kullanıcı` benzeri
  - Değişiklik kullanıcı **çıkış yapıp tekrar girince** geçerli olur
  - Kontrol: `groups kullanıcı` veya `id kullanıcı`
- Grup yönetimi:
  - `sudo groupadd grup` grup oluştur
  - `sudo gpasswd -d kullanıcı grup` kullanıcıyı gruptan çıkar
- `sudo chage -l kullanıcı`: Parola yaşlanma bilgisi.
- Anahtar kelimeler: sudo, root, whoami, id, passwd, adduser, useradd, usermod, grup, kullanıcı yönetimi

## İzinler ve sahiplik
- `ls -l` çıktısını okuma: `drwxr-xr-x`
  - **İlk karakter dosya türü**: `d` klasör, `-` normal dosya, `l` sembolik bağlantı, `c`/`b` aygıt, `s` soket, `p` pipe
  - Sonraki 9 karakter 3'lü gruplar: sahip (rwx), grup (r-x), diğerleri (r-x)
  - Örnek: `drwxrwxr-x` = klasör, sahip ve grup her şey yapar, diğerleri okur/girer
- İzin sayıları: `r=4` (2²), `w=2` (2¹), `x=1` (2⁰). Her hane toplanır.
  - `rwx`=7, `rw-`=6, `r-x`=5, `r--`=4, `-wx`=3, `-w-`=2, `--x`=1
  - `754` = rwx r-x r-- (sahip her şey, grup oku+çalıştır, diğerleri sadece oku)
  - Sık kullanılanlar: `755` programlar/klasörler, `644` normal dosyalar, `600` gizli dosyalar (SSH anahtarı), `777` herkes her şey (**tehlikeli, kullanma**)
- `chmod`: İzinleri değiştir.
  - Sayıyla: `chmod 755 dosya`
  - Harfle: `chmod u+x dosya` (sahibe çalıştırma ekle), `g-w` (gruptan yazmayı al), `o=r` (diğerleri sadece okusun), `a+r` (herkese okuma)
  - `u` sahip, `g` grup, `o` diğerleri, `a` hepsi
  - `chmod +x script.sh` çalıştırılabilir yap
  - `-R` klasör ve içindekilerle birlikte (dikkatli kullan)
- `chown`: Sahibi değiştir.
  - `sudo chown kullanıcı dosya`, `sudo chown kullanıcı:grup dosya`, `sudo chown :grup dosya`
  - `-R` klasör ve içindekilerle birlikte
  - `chgrp grup dosya` sadece grubu değiştirir
- Özel izinler:
  - SUID (`chmod u+s` / `4755`): dosya, **sahibinin** yetkisiyle çalışır
  - SGID (`chmod g+s` / `2755`): **grubun** yetkisiyle çalışır
  - Sticky bit (`chmod +t` / `1777`): klasörde herkes sadece kendi dosyasını silebilir (`/tmp`)
- Bilgi almak:
  - `stat dosya` izin, sahip, erişim/değişiklik zamanları
  - `umask` yeni dosyaların varsayılan izin maskesi (022 → dosya 644, klasör 755)
  - `find / -perm -4000 2>/dev/null` sistemdeki SUID dosyaları bul (güvenlik kontrolü)
- Anahtar kelimeler: chmod, chown, chgrp, izin, permission, rwx, sahiplik, suid, sticky bit, umask

## Önemli dosyalar
- `/etc/passwd`: Kullanıcı listesi (herkes okuyabilir).
  - Biçim: `kullanıcı:x:UID:GID:açıklama:ev dizini:kabuk`. `x` parolanın `shadow`'da olduğunu gösterir.
- `/etc/shadow`: Parola hash'leri (sadece root okur).
- `/etc/group`: Gruplar.
- `/etc/sudoers`: sudo yetkileri (sadece `visudo` ile düzenle).
- `/var/log/auth.log`: Giriş ve sudo kayıtları (SOC'ta sık bakılır).
- `/var/log/syslog`: Genel sistem logu.
- Anahtar kelimeler: passwd, shadow, sudoers, auth.log, log, syslog

## Süreçler
- `ps -ef`: Tüm süreçler (`-e` hepsi, `-f` ayrıntı: kullanıcı, PID, PPID, komut). `ps aux` benzeri.
  - Belirli süreci bul: `ps -ef | grep apache`
- `top`: Canlı süreç listesi ve CPU/bellek kullanımı (çıkış `q`). `htop` daha okunaklı (`sudo apt install htop`).
- `kill PID`: Sürece kapanma isteği gönder.
  - `kill -15 PID` nazikçe kapat (varsayılan), `kill -9 PID` zorla öldür (son çare)
- `pkill ad`: Adıyla sonlandır (`pkill firefox`). `killall ad` benzeri.
- İş kontrolü: `Ctrl+C` durdur, `Ctrl+Z` askıya al, `bg` arka plana, `fg` ön plana, `jobs` listele.
- Anahtar kelimeler: ps, top, htop, kill, pkill, pid, süreç, process

## Servisler
- Eski: `service apache2 status | start | stop | restart`
- Yeni: `sudo systemctl status|start|stop|restart servis`
  - `enable` açılışta otomatik başlat, `disable` kapat
  - Örnek: `sudo systemctl start apache2`
- Anahtar kelimeler: service, systemctl, servis, apache2

## Ağ
- `ip a`: IP adresleri ve arayüzler (`ip addr` de olur). `ip route` yönlendirme tablosu (varsayılan ağ geçidi), `ip link` arayüz durumu.
- `ifconfig`: Eski yöntem, aynı bilgi (`net-tools` paketi, yeni sistemlerde olmayabilir).
- `ping -c 3 hedef`: Bağlantıyı test et. Linux'ta `-c` yazmazsan sonsuza gider (`Ctrl+C`). Windows'ta tersi: varsayılan 4 paket, `-n 3` ile sayı verilir.
- `ss -tulnp`: Dinleyen portlar. `-t` TCP, `-u` UDP, `-l` dinleyen, `-n` sayısal port, `-p` hangi program.
- `netstat`: `ss`'in eskisi, açık bağlantılar ve portlar.
- `arp -a`: ARP tablosu (IP ↔ MAC eşleşmeleri, ağdaki cihazlar).
- `traceroute hedef`: Paketin geçtiği yönlendiriciler (Windows'ta `tracert`). `-n` DNS çözümlemesi yapmaz, hızlı.
- `nslookup alanadı` / `dig alanadı`: DNS sorgusu.
- `curl URL`: Web'den veri al. `curl -I URL` sadece HTTP başlıkları.
- `wget URL`: Dosya indir.
- `ssh kullanıcı@ip`: Uzak makineye bağlan. `-p 2220` farklı port.
  - İlk bağlanışta "Are you sure…?" sorusuna `yes` yaz
  - Parola yazarken ekranda hiçbir şey görünmez, bu normal
- Anahtar kelimeler: ip a, ifconfig, ping, ss, netstat, arp, traceroute, dig, curl, wget, ssh, ağ komutları

## Paket yönetimi (Debian/Kali)
- `sudo apt update`: Paket listesini yenile.
- `sudo apt full-upgrade -y`: Sistemi güncelle (`-y` her soruya evet).
- `sudo apt install paket`: Paket kur. `sudo apt remove paket` kaldır.
- `sudo apt autoremove`: Gereksiz paketleri temizle.
- `sudo apt install -f`: Bozuk/eksik bağımlılıkları düzelt.
- `dpkg -i paket.deb`: Elle indirilen .deb paketini kur.
  - `dpkg -l` kurulu paketler, `dpkg -r paket` kaldır
- Anahtar kelimeler: apt, dpkg, update, upgrade, install, paket yönetimi, deb

## Arşivleme
- `tar -czvf arsiv.tar.gz klasör`: Sıkıştırıp arşivle (`c` oluştur, `z` gzip, `v` ayrıntı, `f` dosya adı).
- `tar -xzvf arsiv.tar.gz`: Arşivi aç (`x` çıkar).
- `gzip dosya` / `gzip -d dosya.gz`: gzip sıkıştır / aç.
- `bzip2 dosya` / `bzip2 -d dosya.bz2`: bzip2 sıkıştır / aç.
- `unzip dosya.zip`, `7z x dosya.7z`: Zip ve 7z aç.
- Anahtar kelimeler: tar, gzip, bzip2, zip, 7z, arşiv, sıkıştırma

## Kabuk, kısayol, geçmiş
- `Tab`: Otomatik tamamla (dosya adı yazmaktan hızlı ve hatasız). `↑`: önceki komut.
- `Ctrl+C` komutu durdur, `Ctrl+L` ekranı temizle, `Ctrl+R` geçmişte ara, `Ctrl+A` satır başı, `Ctrl+E` satır sonu.
- `history`: Komut geçmişi. `!123` listeden 123 numaralı komutu çalıştır. `history | grep "kelime"` geçmişte ara.
- `alias ll='ls -la'`: Komuta takma ad ver. Tek başına `alias` tanımlıları listeler, `unalias ll` kaldırır.
  - Kalıcı olması için `~/.zshrc` (Kali) veya `~/.bashrc` dosyasına ekle
- `clear`: Ekranı temizle.
- Joker karakterler: `*` her şey, `?` tek karakter, `[a-c]` aralıktan bir karakter. Gizli dosyaları kapsamaz.
- Tırnak: Boşluklu dosya adı tırnak içine alınır: `cat "spaces in name"` (veya `\` ile: `spaces\ in\ name`).
- Anahtar kelimeler: kısayol, tab, history, alias, man, help, joker karakter, tırnak

## Sık hatalar
- `rm -rf /` ve `rm -rf /*` sistemi siler. Araya boşluk kaçarsa (`rm -rf klasör *`) `*` her şeyi kapsar. Enter'dan önce tekrar bak.
- `usermod -G grup kullanıcı` (`-a` olmadan) kullanıcıyı eski gruplarından çıkarır. Hep `-aG`.
- `-` ile başlayan dosya adı (`-file1`) seçenek sanılır. Başına `./` koy: `cat ./-file1`.
- Pipe'ı `more | grep ...` diye başlatma. `more`'a dosya ver ya da `grep ... dosya | ...` yaz.
- `uniq` tek başına çalışmaz, önce `sort` ile alt alta getir.
- `chmod 777` ve gereksiz `-R` kullanma.
- Yeni dosya adı olarak var olan bir **klasörün** adını verirsen `Is a directory` hatası alırsın.
- `find` ile tüm sistemi tararken sonuna `2>/dev/null` ekle, yoksa hata mesajları sonucu gizler.
- Parolalar, token'lar, gizli anahtarlar GitHub'a ve notlara yazılmaz.
