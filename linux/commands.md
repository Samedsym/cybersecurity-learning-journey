# Linux Temel Komutlar

## Gezinme
- `pwd`: Bulunduğum dizini göster.
- `ls`: Dosyaları listele. `ls -l` ayrıntılı (izinler, sahip), `ls -a` gizli dosyalar dahil, `ls -la` ikisi birden.
- `cd klasör`: Klasöre gir. `cd ..` bir üst, `cd ~` veya `cd` ev dizini, `cd -` önceki dizin.
- `tree`: Klasör yapısını ağaç olarak göster.
- Yol türleri: Mutlak yol `/` ile başlar (`/home/kali`), göreli yol bulunduğun yerden başlar (`linux/networking`). `~` ev dizini, `.` bulunduğum dizin.
- Anahtar kelimeler: gezinme, cd, ls, pwd, mutlak yol, göreli yol

## Dosya ve klasör işlemleri
- `mkdir klasör`: Klasör oluştur. `mkdir -p a/b/c` ara klasörlerle birlikte.
- `touch dosya`: Boş dosya oluştur (veya zaman damgasını güncelle).
- `cp kaynak hedef`: Kopyala. Klasör için `cp -r`.
- `mv kaynak hedef`: Taşı veya yeniden adlandır. Hedef yoksa yeniden adlandırır.
- `rm dosya`: Sil. `rm -r klasör` klasörü içiyle sil, `rm -rf` zorla, DİKKAT: geri dönüşü yok.
- `rmdir klasör`: Sadece boş klasörü siler (daha güvenli).
- Anahtar kelimeler: mkdir, touch, cp, mv, rm, taşı, kopyala, sil, yeniden adlandır

## Dosya içeriğini görme
- `cat dosya`: İçeriğin tamamını yazdır.
- `less dosya`: Sayfa sayfa oku (çıkış `q`, arama `/kelime`).
- `head -n 10 dosya`: İlk 10 satır. `tail -n 10 dosya` son 10 satır, `tail -f` canlı takip (log için).
- `wc -l dosya`: Satır sayısı.
- `nano dosya` / `vim dosya`: Metin düzenleme (vim'den çıkış `:q!`, kaydet-çık `:wq`).
- Anahtar kelimeler: cat, less, head, tail, wc, nano, vim, içerik görüntüleme

## Arama
- `grep "kelime" dosya`: Dosyada kelime ara. `-i` büyük/küçük harf fark etmez, `-n` satır no, `-r` klasörde özyinelemeli.
- `find / -name "dosya"`: Dosya adına göre ara.
- `locate dosya`: Hızlı dosya arama (veritabanından).
- `which komut`: Komutun nerede olduğunu göster.
- Anahtar kelimeler: grep, find, locate, which, arama

## Pipe ve yönlendirme
- `komut1 | komut2`: Birinin çıktısını diğerine girdi yap (örn. `ls -l | grep ".md"`).
- `>`: Çıktıyı dosyaya yaz (üzerine yazar). `>>` sonuna ekler.
- `2>`: Hata çıktısını yönlendir.
- `sort`, `uniq`, `cut`: Sırala, tekrarları ayıkla, sütun seç.
- Anahtar kelimeler: pipe, yönlendirme, redirect, sort, uniq, cut

## İzinler ve sahiplik
- `ls -l` çıktısı: `-rwxr-xr--` = tür + sahip(rwx) + grup(r-x) + diğerleri(r--).
- r=oku(4), w=yaz(2), x=çalıştır(1). Örn. 755 = rwxr-xr-x.
- `chmod 755 dosya`: İzinleri sayıyla ayarla. `chmod +x dosya` çalıştırılabilir yap.
- `chown kullanıcı:grup dosya`: Sahibi değiştir.
- Anahtar kelimeler: chmod, chown, izin, permission, rwx, sahiplik

## Kullanıcı ve yetki
- `whoami`: Kullanıcı adım. `id`: kullanıcı ve grup bilgisi.
- `sudo komut`: Komutu yönetici (root) yetkisiyle çalıştır.
- `su - kullanıcı`: Başka kullanıcıya geç.
- `passwd`: Parolayı değiştir.
- `adduser`, `usermod`, `deluser`: Kullanıcı ekle, düzenle, sil.
- Anahtar kelimeler: sudo, root, whoami, passwd, kullanıcı yönetimi

## Süreçler
- `ps aux`: Çalışan tüm süreçler.
- `top` / `htop`: Canlı süreç ve kaynak kullanımı (çıkış `q`).
- `kill PID`: Süreci sonlandır. `kill -9 PID` zorla.
- `systemctl status/start/stop/restart servis`: Servisleri yönet.
- Anahtar kelimeler: ps, top, kill, pid, systemctl, süreç, servis

## Ağ
- `ip a`: IP adresleri ve arayüzler. (`ifconfig` eski)
- `ping hedef`: Bağlantıyı test et (Linux'ta sürekli gider, durdurmak için Ctrl+C).
- `ss -tuln`: Dinleyen portlar.
- `traceroute hedef`: Paketin geçtiği router'lar.
- `nslookup alanadı` / `dig alanadı`: DNS sorgusu.
- `curl URL`, `wget URL`: Web'den veri/dosya al.
- `ssh kullanıcı@ip`: Uzak makineye bağlan.
- Anahtar kelimeler: ip a, ping, ss, traceroute, dig, curl, ssh, ağ komutları

## Paket yönetimi (Debian/Kali)
- `sudo apt update`: Paket listesini yenile.
- `sudo apt full-upgrade -y`: Sistemi güncelle.
- `sudo apt install paket`: Paket kur. `sudo apt remove paket` kaldır.
- `sudo apt autoremove`: Gereksiz paketleri temizle.
- Anahtar kelimeler: apt, update, upgrade, install, paket yönetimi

## Disk ve sistem
- `df -h`: Disk doluluğu. `du -sh klasör` klasör boyutu.
- `free -h`: RAM kullanımı. `uname -a` çekirdek ve sistem bilgisi.
- `sudo reboot`, `sudo poweroff`: Yeniden başlat, kapat.
- Anahtar kelimeler: df, du, free, uname, disk, ram

## Arşivleme
- `tar -czvf arsiv.tar.gz klasör`: Sıkıştırıp arşivle.
- `tar -xzvf arsiv.tar.gz`: Arşivi aç.
- `unzip dosya.zip`, `7z x dosya.7z`: Zip ve 7z aç.
- Anahtar kelimeler: tar, zip, 7z, arşiv

## Faydalı kısayollar
- `Tab`: Otomatik tamamla. `↑`: önceki komut. `Ctrl+C`: komutu durdur. `Ctrl+L`: ekranı temizle.
- `history`: Komut geçmişi. `man komut`: kılavuz, `komut --help` kısa yardım.
- Anahtar kelimeler: kısayol, tab, history, man, help
