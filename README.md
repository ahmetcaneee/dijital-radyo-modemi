# Dijital Radyo Modemi (Simülasyon Tabanlı)

Bir fotoğrafı bitlere çevirip radyo sinyali olarak gönderen ve gürültülü kanaldan
hatasız geri alan bir dijital radyo modemi. Proje Python simülasyonuyla başlıyor,
sonra gömülü C'ye (ESP32 / Raspberry Pi Pico) ve Verilog ile donanım tasarımına taşınıyor.

Bu repo projenin **tüm sürecini** gösterir: her aşamanın kodu, grafikleri ve notları burada.

## Yol haritası

| Aşama | Hafta | Konu | Alan | Durum |
|---|---|---|---|---|
| 0 | — | Proje planı ve repo kurulumu | — | ✅ Tamamlandı |
| 1 | 1–3 | Sinyal temelleri: sinüs, örnekleme, FFT, AM/FM, I/Q | 📡 RF | 🔄 Devam ediyor |
| 2 | 4–7 | Dijital modülasyon: BPSK/QPSK, raised cosine, AWGN, BER–SNR | 📡 RF | ⏳ |
| 3 | 8–10 | Gerçek dünya sorunları: senkronizasyon, Costas döngüsü, Hamming + CRC | 📡 RF | ⏳ |
| 4 | 11–14 | Gömülü sisteme taşıma: C, fixed-point, performans ölçümü | 🔧 Gömülü | ⏳ |
| 5 | 15–19 | Donanım tasarımı: Verilog ile QPSK, FIR, CRC, NCO/CORDIC + testbench | 💾 Çip | ⏳ |
| 6 | 20 | Paketleme: README, grafikler, demo videosu | — | ⏳ |

Ayrıntılı plan: [docs/asama-0-plan.md](docs/asama-0-plan.md) · İlerleme: [GELISIM.md](GELISIM.md)

## Klasör yapısı

```
docs/                       Plan ve notlar
asama-1-sinyal-temelleri/   Aşama 1 notebook'ları ve grafikleri
(her aşama başladıkça yeni klasör eklenir)
GELISIM.md                  Haftalık ilerleme günlüğü
```

## Araçlar

- **Simülasyon:** Python, NumPy, Matplotlib, SciPy (Google Colab)
- **Gömülü:** C, Wokwi (ESP32 / Raspberry Pi Pico simülasyonu)
- **Donanım:** Verilog, EDA Playground / Icarus Verilog

## Yazar

Elektrik-Elektronik Mühendisliği öğrencisi.
