# Teensy 4.1 Anakart (ZMTAL)

Bu proje, **Teensy 4.1** mikrodenetleyici tabanlı, üzerinde **MPU-6050** ivme/jiroskop sensörü, **OLED Ekran (SH1106/SSD1306)** ve çevre birimler için çok sayıda **JST-XH** konnektör barındıran özel tasarım bir PCB (Anakart) çalışmasıdır. **EasyEDA** ortamında tasarlanmıştır.

---

## 📌 Motor ve Sürücü Düzeni

- **Motor Düzeni:** Önde 2 adet güçlü motor, arkada motor yok (serbest tekerlek) Ama Yedek Koydum.
- **Motor Özellikleri:** 12V, 120 RPM, 14 kg·cm redüktörlü DC motor.
- **Motor Sürücü:** 2 motoru bağımsız kontrol edebilen güçlü H-köprü sürücü kullanılacak.

---

## 🛒 Kullanılan Malzeme Listesi

* [L298 Çift Motor Sürücü Kartı (Yeşil PCB)](https://www.robotistan.com/l298-cift-motor-surucu-karti-dual-motor-driver-yesil-pcb)
* [JST-XH 2.54mm Düz 4-Pin Konnektör](https://www.robotistan.com/jstxh-254mm-duz-4pin-konnektor)
* [Metal DC Geared Motor 12V 100RPM 42kgcm - DFRobot](https://www.direnc.net/metal-dc-geared-motor-12v-100rpm-42kgcm-dfrobot-en)
* [8-Pin Dişi Header](https://www.robotistan.com/8-pin-disi-header)
* [Emax ES3005DE Su Geçirmez Servo](https://www.robotistan.com/emax-es3005de-su-gecirmez-servo)
* [LM2596-ADJ 3A Voltaj Regülatör Kartı (7-Segmentli)](https://www.robotistan.com/7-segmentli-ayarlanabilir-3a-voltaj-regulator-karti-lm2596-adj)
* [2-Pin 3.5 mm Yeşil Klemens](https://www.robotistan.com/2-pin-3-5-mm-yesil-klemens)
* [WS2812 8'li Şerit LED](https://www.robotistan.com/ws2812-8li-serit-led)
* [25V 100uF Kondansatör](https://www.robotistan.com/25v-100uf-kondansator)
* [16V 1000uF Kondansatör Paketi (5 Adet)](https://www.robotistan.com/16v-1000uf-kondansator-paketi-5-adet)
* [SMD 1206 470R (25 Adet)](https://www.robotistan.com/smd-1206-470r-25-adet)

---

## 📸 Proje Görselleri

### Ön Yüz (Top Layer)
Anakartın ön yüzünde Teensy 4.1 ana kontrolcü, MPU-6050 modülü, güç klemensleri ve çevre sensör/motor bağlantıları için JST soketleri yer almaktadır.

| Ön Sağ Açılı | Ön Alt Açılı | Ön Model |
| :---: | :---: | :---: |
| ![Ön Sağ](Fotolar/OnSagadan.png) | ![Ön Aşağı](Fotolar/OnAşagıdan.png) | ![Ön Model](Fotolar/OnModelli.png) |

> 📄 *Vektörel Ön Çizim:* [`Fotolar/On.svg`](Fotolar/On.svg)

---

### Arka Yüz (Bottom Layer)
Anakartın arka yüzünde durum takibi ve kullanıcı arayüzü için **OLED Ekran** soketi ve katman yolları bulunmaktadır.

| Arka Sağ Açılı | Arka Alt Açılı | Arka Model |
| :---: | :---: | :---: |
| ![Arka Sağ](Fotolar/ArkaSagadan.png) | ![Arka Aşağı](Fotolar/ArkaAşagıdan.png) | ![Arka Model](Fotolar/ArkaModelli.png) |

> 📄 *Vektörel Arka Çizim:* [`Fotolar/Arka.svg`](Fotolar/Arka.svg)

---

### 📐 Şematik ve Çizim
Devre şeması ve çizim detayları vektörel formatta projeye eklenmiştir:
* 🔗 [Çizim Şeması (SVG)](Fotolar/ÇizimŞeması.svg)
* 🔗 [Önemli (SVG)](Fotolar/PİN-Boyut.svg)
---

## 📁 Dosya Yapısı

```text
.
├── Fotolar/
│   ├── Arka.svg
│   ├── ArkaAşagıdan.png
│   ├── ArkaModelli.png
│   ├── ArkaSagadan.png
│   ├── ÇizimŞeması.svg
│   ├── On.svg
│   ├── OnAşagıdan.png
│   ├── OnModelli.png
│   └── OnSagadan.png
├── Teensy4.1_Anakart_2026-09-13.json   # EasyEDA Proje / Tasarım Dosyası
└── readme.md                          # Proje Dokümantasyonu
```

## Lisans ve izin

Telif hakkı (c) 2027 Muhammed Okbi. Bu proje [Muhammed Okbi Lisansı 1.0](LICENSE) ile paylaşılır.

- **Kişisel kullanım:** ticari olmayan, kendi başına kullanım serbesttir.
- **Okul, üniversite, araştırma ve kurumlar:** ya Muhammed Okbi adı görünür biçimde yazılır ya da önceden yazılı izin alınır.
- **Paylaşma:** değiştirilmiş olsa bile her kopyada lisans ve şu satır kalır:
  `Copyright (c) 2027 Muhammed Okbi (https://github.com/Muhammedokbi)`
- **Ticari kullanım:** para kazanmak için veya şirkette kullanmadan önce yazılı izin şarttır.
- **İzin için iletişim:** [https://muhammedokbi.github.io/profile/](https://muhammedokbi.github.io/profile/)
- Başkalarına ait kütüphane, model, görsel ve yazı tipleri bu lisansa girmez, kendi lisanslarında kalır.

**English:** Personal noncommercial use is free. Schools, universities, researchers and institutions must either visibly credit Muhammed Okbi or get prior written permission. Shared copies must keep the license and the copyright line above. Commercial use needs prior written permission: [contact](https://muhammedokbi.github.io/profile/). Third-party parts keep their own licenses.
