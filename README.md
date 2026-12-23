# HerdTag-Vision

Görüntü İşleme dersi final projesi. Bu proje, mobil programlama dersi için geliştirdiğim **HerdTag QR** uygulamasının görüntü ön işleme/iyileştirme modülü olarak hazırlanmıştır.

## Proje Amacı
Ahır ve mera koşullarında hayvanların kulak küpelerindeki QR kodlar çamurlanma, toz ve düşük ışık nedeniyle standart kamera okuyucularıyla okunamamaktadır. Bu proje, kirli ve düşük kontrastlı QR görüntülerini okuyucuya vermeden önce görüntü işleme yöntemleriyle iyileştirip okunabilir hale getirmeyi amaçlar.

## Kullanılan Yöntemler
- **Veri Seti Üretimi (`01_dataset_generation.ipynb`):** 5 örnek hayvan küpesi için temiz QR kod üretildi. Düşük ışık/kontrast, tuz-biber gürültüsü, çamur lekeleri (elips) ve hafif Gaussian bulanıklığı eklenerek ahır koşulları simüle edildi.
- **İyileştirme ve Morfolojik Onarım (`02_morphological_restoration.ipynb`):** CLAHE ile bölgesel kontrast artırma, Median Blur, Adaptive Thresholding ve morfolojik açma/kapama (`MORPH_OPEN`, `MORPH_CLOSE`) adımları uygulandı.
- **Çoklu Yöntem ve Okuma Testi (`03_qr_okuma_testi.ipynb`):** 3 farklı filtre/eşikleme kombinasyonu (`otsu_3x3`, `otsu_only_blur`, `adaptive_3x3`) denenerek `cv2.QRCodeDetector()` ile okuma başarısı ve işlem süreleri ölçüldü.

## Sonuçlar
- **Ham Kirli Görüntü:** 0 / 5 (%0) okundu
- **İyileştirme Sonrası:** 2 / 5 (%40) okundu
  - `tag_03` (`TR-15-00103|MONTOFON|PADOK-B2`) — `otsu_3x3` (15.9 ms)
  - `tag_04` (`TR-15-00104|HOLSTEIN|PADOK-B2`) — `otsu_only_blur` (48.1 ms)

## Kullanılan Kütüphaneler
- Python
- OpenCV (`opencv-python`)
- NumPy
- Pandas
- Matplotlib
- qrcode
