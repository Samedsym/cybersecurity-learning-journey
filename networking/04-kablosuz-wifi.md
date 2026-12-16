# Kablosuz Ağlar (Wi-Fi)

Bu dosya: Wi-Fi'ın dayandığı standart, hızlar, frekanslar ve güvenlik seviyeleri.

## IEEE standartları nedir?
**IEEE**, teknoloji standartlarını yayımlayan bir kuruluştur. Standart, "bu teknoloji şu kurallara göre çalışacak" demektir.
- Wi-Fi için **802.11**
- Ethernet için **802.3**

Standartlar sayesinde farklı üreticilerin cihazları (telefon, router, laptop) birbiriyle uyumlu çalışır.

## Wi-Fi (IEEE 802.11)
Kablosuz yerel ağ (**WLAN**) standartları ailesidir. Sonundaki harf nesli gösterir:
- **802.11b:** 2.4 GHz
- **802.11g:** 2.4 GHz
- **802.11n (Wi-Fi 4):** 2.4 ve 5 GHz
- **802.11ac (Wi-Fi 5):** 5 GHz
- **802.11ax (Wi-Fi 6):** 2.4 ve 5 GHz (Wi-Fi 6E ile 6 GHz bandı da gelir)

Genel kural: **Yeni standart genelde daha hızlıdır.**

### 2.4 GHz mi, 5 GHz mi?
- **2.4 GHz:** Menzili **uzun**, duvarları iyi geçer ama **daha yavaş**. Çok kalabalıktır (komşuların Wi-Fi'ları, mikrodalga, Bluetooth aynı bandı kullanır).
- **5 GHz:** Menzili **kısa**, ama **daha hızlı** ve daha az kalabalık.

Pratik: Router'a yakınsan 5 GHz, uzaksan 2.4 GHz.

## Wi-Fi güvenliği
Wi-Fi'da veri havadan gittiği için şifreleme önemlidir. Güvenlik protokolleri, eskiden yeniye:
- **WEP:** Çok eski, kolayca kırılır. **Kullanma.**
- **WPA:** Zayıf, eski.
- **WPA2:** Hâlâ çok yaygın, çoğu ağda yeterli.
- **WPA3:** En yeni ve en güçlü.
- **Açık (open) ağ:** Şifresiz. Havadaki trafik **dinlenebilir** (sniff). Kafelerdeki şifresiz Wi-Fi'da hassas işlem yapma.

SOC bakışı: Şifresiz ya da WEP kullanan bir Wi-Fi, kurumsal bir ağda ciddi bir güvenlik açığıdır.

Anahtar kelimeler: wifi, 802.11, wlan, ieee, 2.4 ghz, 5 ghz, wpa2, wpa3, wep, sniff
