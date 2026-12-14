# ThruSonic

ThruSonic; internet, Wi-Fi veya Bluetooth gibi standart ağ bağlantılarına ihtiyaç duymadan, iki Linux bilgisayar arasında ses dalgaları üzerinden veri aktarımı sağlayan C tabanlı bir araçtır. Temel amacı, yüksek frekanslı (ultrasonik) sesleri kullanarak gizli ve izole bir veri transferi gerçekleştirmektir.

## Nasıl Çalışır?

Sistem, veriyi sese dönüştüren bir verici ve bu sesi tekrar veriye çeviren bir alıcı mantığıyla çalışır:

* **Verici (`tsonic-send`):** Gönderilmek istenen dosyayı ikili (binary) formata çevirir. Frekans Kaydırmalı Anahtarlama (FSK) yöntemini kullanarak `0` bitlerini düşük, `1` bitlerini ise yüksek frekanslı ses sinyallerine dönüştürür ve Linux ALSA altyapısı üzerinden hoparlörden yayınlar.
* **Alıcı (`tsonic-recv`):** Ortam sesini mikrofon aracılığıyla dinler. Hızlı Fourier Dönüşümü (FFT) algoritmaları kullanarak sinyallerin anlık frekans analizini yapar, yakaladığı frekansları tekrar ikili koda ve ardından orijinal dosyaya dönüştürür.

## Ultrasonik Mod ve Donanım Sınırları

Projenin nihai hedefi, insan kulağının duyma sınırının üzerindeki **18.000 Hz (`0` biti)** ve **19.000 Hz (`1` biti)** frekanslarını kullanarak tamamen sessiz bir aktarım yapmaktır.

Ancak geliştirme sürecindeki testlerde, standart dizüstü bilgisayarların dahili mikrofon ve hoparlörlerinin bu yüksek frekanslarda yeterli performansı veremediği görülmüştür. Bu durum yazılımsal bir hatadan ziyade donanımsal bir sınırdır. Tam anlamıyla ultrasonik bir aktarım için şu donanımlara ihtiyaç duyulmaktadır:

* 20 kHz'e kadar düz frekans tepkisi verebilen harici bir USB mikrofon
* Tweeter (tiz hoparlör) barındıran harici bir ses sistemi

Bu donanımlar sağlandığında kod içerisinde `FREQ_0 = 18000` ve `FREQ_1 = 19000` değerlerini tanımlamak yeterlidir.

## Proje Yapısı

* `tsonic-send.c` – FSK verici (dosyayı ses sinyallerine dönüştürüp yayınlar)
* `tsonic-recv.c` – FSK alıcı (kaydedilen sesi analiz edip dosyaya çevirir)
* `tsonic-rec.c` – Mikrofon üzerinden ham ses kaydı alan modül
* `tsonic-fft.c` – FFT frekans analizi test modülü
* `encoder.c` – Dosyaları ikili (binary) formata çeviren modül
* `generator.c` – 440 Hz test sinyali üreteci

## Kurulum ve Kullanım

Projeyi derlemek ve temel testleri çalıştırmak için terminalde şu adımları izleyebilirsiniz:

```bash
# Derleme işlemi
gcc tsonic-send.c -o tsonic-send -lasound -lm
gcc tsonic-recv.c -o tsonic-recv -lfftw3 -lm
gcc tsonic-rec.c -o tsonic-rec -lasound

# Metin transferi testi
echo "Merhaba ThruSonic!" > test_mesaj.txt
./tsonic-rec & sleep 2 && ./tsonic-send test_mesaj.txt && sleep 2 && ./tsonic-recv recorded.raw cikti.txt
cat cikti.txt

# Binary dosya transferi testi
head -c 32 /dev/urandom > binary_test.bin
./tsonic-rec & sleep 2 && ./tsonic-send binary_test.bin && sleep 2 && ./tsonic-recv recorded.raw cikti.bin
cmp binary_test.bin cikti.bin
```

## Geliştirme Durumu ve Yol Haritası

**Tamamlananlar:**
* Proje altyapısı ve Git kurulumu
* Binary encoder modülü (`encoder.c`)
* ALSA üzerinden FSK ses üretimi (`generator.c`)
* Mikrofon kayıt ve FFT analiz modülleri
* Preamble senkronizasyonu (`0xD5` sync byte) ve SECDED(13,8) hata düzeltme algoritması
* Temel metin transferi testleri

**Üzerinde Çalışılanlar:**
* Ortam gürültüsüne göre otomatik ayarlanan adaptif eşik (threshold) değeri
* Binary dosya aktarım hızının ve kararlılığının iyileştirilmesi

**Gelecek Planları:**
* Harici donanımlarla 18 kHz / 19 kHz ultrasonik testlerin tamamlanması
* Daha güçlü hata düzeltme için Reed-Solomon algoritmasının entegrasyonu
* Sadece hedef frekansları geçiren bandpass filtre eklenmesi
* Kayıt beklemeden anlık (real-time) veri aktarımı
* Çoklu dosya transferi, AES şifreleme ve basit bir grafik arayüz (GUI)

---

