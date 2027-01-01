# Metrobüs Simülatörü

İstanbul metrobüs hattının Windows için gerçekçi sürüş simülatörü. Beylikdüzü Sondurak, Avcılar ve Zincirlikuyu arasında 37 durak, tek yönde yaklaşık 39 km.

*A realistic simulator of the Istanbul Metrobüs (BRT) line for Windows. This repository only holds the installer and game files.*

![Şoför kokpiti](gorseller/kokpit.jpg)

## İndir ve kur

1. [Son sürüm sayfasından](https://github.com/cavitbagci/MetrobusSim-Surumler/releases/latest) yalnız `MetrobusKurulum.exe` dosyasını indir. Ötekileri program kendisi alır.
2. Programı çalıştır, kurulacak klasörü seç, **Kur**'a bas. Yaklaşık 1,5 GB indirir. Yönetici izni ya da GitHub hesabı istemez.
3. Windows "bilgisayarınızı korudu" derse: **Ek bilgi > Yine de çalıştır**. Dosya imzalı olmadığı için bu uyarı çıkar.

Oyunu her zaman kısayoldan aç. Yeni sürüm çıkınca **Güncelle** düğmesi görünür, yalnız değişen parçalar iner ve kayıtların korunur. Kurulu oyun internetsiz de çalışır.

## Bilgisayar

Windows 10/11 64 bit ve DirectX 12 destekli ekran kartı. RTX 3080 (10 GB), 32 GB bellek ve 1920×1080'de denendi; daha zayıf bilgisayarlarda denenmedi. Yavaşsa **Ayarlar > Görüntü kalitesi**'nden daha düşük bir profil seç.

## Oyunda neler var

- İki körüklü metrobüs, CapaCity ve Otokar KENT XL: ayrıntılı kokpit, retarder, havalı fren, kapı kameraları
- Kariyer, serbest sürüş ve adım adım eğitim
- Saate göre değişen yolcu yoğunluğu ve trafik
- Kalabalık duraklara gönderilen takviye metrobüsleri; görev sana da gelebilir
- Gündüz, gece, üç kademe yağmur, pus ve sis; hıza göre akan cam suyu ve beş kademeli silecek
- Beş görüntü profili; ilk açılışta bilgisayarına uygun olanı kendisi seçer
- Klavye, fareyle direksiyon, oyun kolu ya da direksiyon seti; tuş atama ve direksiyon hassasiyeti (oyun kolu ve direksiyon seti gerçek cihazla henüz denenmedi)

| | |
|---|---|
| ![Durakta iki metrobüs](gorseller/durak.jpg) | ![Takviye metrobüsü](gorseller/takviye.jpg) |
| ![KENT XL kokpiti, Zincirlikuyu](gorseller/kent-xl.jpg) | |

Oyunda **H** bütün tuşları gösterir.

## Emeği geçenler

Harita © [OpenStreetMap katkıcıları](https://www.openstreetmap.org/copyright), ODbL. Modeller, kaplamalar ve veri kaynakları [EMEGI-GECENLER.txt](EMEGI-GECENLER.txt) dosyasında.

Bu, hayran yapımı bir projedir. İETT, İstanbul Büyükşehir Belediyesi, Mercedes-Benz ya da adı geçen yapıların sahipleriyle bağlantısı yoktur. Adlar ve markalar sahiplerine aittir.
