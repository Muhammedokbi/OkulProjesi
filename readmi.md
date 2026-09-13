# Teensy 4.1 Anakart (ZMTAL)

Bu proje, **Teensy 4.1** mikrodenetleyici tabanlı, üzerinde **MPU-6050** ivme/jiroskop sensörü, **OLED Ekran (SH1106/SSD1306)** ve çevre birimler için çok sayıda **JST-XH** konnektör barındıran özel tasarım bir PCB (Anakart) çalışmasıdır. **EasyEDA** ortamında tasarlanmıştır.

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

---

## 🛠️ Donanım Özellikleri

- **Ana İşlemci:** Teensy 4.1 Dev Board Soketi
- **IMU Sensörü:** MPU-6050 (I2C haberleşmeli 6 eksen ivme ve jiroskop)
- **Ekran Desteği:** SH1106 / SSD1306 OLED Ekran Desteği (Arka Yüzde)
- **Güç Girişi:** 2-Pin klemens ve filtreleme kondansatörleri
- **Giriş/Çıkış Portları:** 
  - Çok sayıda JST-XH (2.54mm) konnektör yuvası (Sensörler, encoder'lar ve motor sürücüler için)
  - Direnç korumalı sinyal hatları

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