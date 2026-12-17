# OverTheWire Bandit Notları

Bandit wargame'i (Linux komut satırı pratiği) için notlar. Her seviyede kullanılan komut ve ne işe yaradığı yazıyor.

Bağlantı: `ssh bandit0@bandit.labs.overthewire.org -p 2220`

Port 2220 kullanılır, varsayılan SSH portu 22 değildir.

## Level 0

```
ssh bandit0@bandit.labs.overthewire.org -p 2220
```
SSH, uzak bir makinede şifreli bağlantı üzerinden komut çalıştırmayı sağlar.

## Level 0 -> 1

```
cat readme
```
`cat` dosyanın içeriğini ekrana yazar.

## Level 1 -> 2

```
cat ./-
```
`-` adlı dosyayı `cat` "standard input" sanır. Başına `./` koyunca dosya yolu olarak okunur.

## Level 2 -> 3

```
cat "spaces in this filename"
```
Boşluk komutu ayrı kelimelere böler. Ad tırnak içine alınmalı (ya da her boşluktan önce `\`). Tab ile tamamlama da bunu halleder.

## Level 3 -> 4

```
ls -a
cat .hidden
```
Nokta ile başlayan dosyalar gizlidir. `ls` göstermez, `ls -a` gösterir.

## Level 4 -> 5

```
file ./*
cat ./<"ASCII text" yazan dosya>
```
Dosyaların çoğu binary veridir. `file` komutu, dosyayı açmadan gerçek türünü söyler.

## Level 5 -> 6

```
find . -type f -size 1033c ! -executable
```
`find` özelliklere göre arar:
- `-type f`: sadece dosya
- `-size 1033c`: boyut (`c` = bayt)
- `! -executable`: çalıştırılabilir olmayan

## Level 6 -> 7

```
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
Tüm sistemi `/` dizininden başlayarak sahip, grup ve boyuta göre arar. `2>/dev/null` "Permission denied" hatalarını çöpe atar.

## Level 7 -> 8

```
grep millionth data.txt
```
`grep` sadece verilen kelimeyi içeren satırları gösterir.

## Level 8 -> 9

```
sort data.txt | uniq -u
```
`sort` aynı satırları ardışık hale getirir, `uniq -u` sadece bir kez geçen satırı gösterir. Pipe `|` bir komutun çıktısını sonraki komuta verir.

## Level 9 -> 10

```
strings data.txt | grep "=="
```
`strings` binary veriden okunabilir metni çıkarır. `grep` de ihtiyaç duyulan satırları süzer.

## Level 10 -> 11

```
base64 -d data.txt
```
Base64 bir encoding'dir, encryption değildir. Anahtar gerekmeden herkes çözebilir.

## Level 11 -> 12

```
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```
Metin ROT13 ile kodlanmış, yani her harf 13 harf kaydırılmış. `tr`, ilk kümedeki her harfi ikinci kümede aynı sıradaki harfle değiştirir.

## Level 12 -> 13

```
xxd -r data.txt > data.bin
file data.bin
```
Dosya, birkaç kez sıkıştırılmış bir hexdump. `xxd -r` hexdump'ı tekrar binary'ye çevirir. `file` biçimi söyler, uygun araç açar (`gzip -d`, `bzip2 -d`, `tar -xf`). Okunabilir metin çıkana kadar tekrar edilir. Çalışmak için `/tmp` altında geçici bir klasör kullanılır.

## Level 13 -> 14

```
ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
```
Bu seviye parola yerine bir SSH private key verir, sunucu anahtarı kontrol eder. Anahtar dosyasının izni sıkı olmalı (`chmod 600`) ve sonunda yeni satır olmalı, yoksa SSH `error in libcrypto` hatası verir.

## Öğrenilen komutlar

ssh (-i, -p), scp, ls (-a, -l), cat, cd, file, find, grep, sort, uniq, strings, base64, tr, xxd, gzip, bzip2, tar, chmod, pipe (|), redirect (>, <), 2>/dev/null
