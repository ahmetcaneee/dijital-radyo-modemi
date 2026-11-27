# Aşama 0: Proje Planı

## Proje nedir?
Bir fotoğrafı bitlere çevirip radyo sinyaliyle gönderen, gürültülü ve kusurlu bir
kanaldan geçtikten sonra alıcıda hatasız geri oluşturan bir dijital radyo modemi.
Önce Python'da simüle edilir, sonra gömülü C'ye ve Verilog ile donanıma taşınır.

## Neden bu proje?
- RF / dijital haberleşme, gömülü DSP ve çip tasarımı alanlarında tek projeyle uygulamalı deneyim
- Python modeli → C → Verilog zinciriyle sektördeki gerçek geliştirme akışını yaşamak
- TÜBİTAK başvuruları, staj ve yüksek lisans için güçlü bir portföy

## Çalışma şekli
- Tek başına, haftalık hedeflerle (~20 hafta)
- Her hafta kod + grafik + kısa not GitHub'a yüklenir
- İlerleme `GELISIM.md` dosyasına yazılır

---

## Aşama 1: Sinyal temelleri (1–3. hafta) 📡 RF
**Araç:** Python + NumPy (Google Colab)
- [ ] Sinüs üret, örnekle, FFT ile frekanslarına ayır
- [ ] AM ve FM modülasyonu yap, grafiklerini çiz
- [ ] Karmaşık sayıları ve I/Q sinyallerini anla

## Aşama 2: Dijital modülasyon (4–7. hafta) 📡 RF
- [ ] Önce metni, sonra fotoğrafı bitlere çevir
- [ ] Bitleri BPSK, sonra QPSK ile sinyale dönüştür
- [ ] Raised cosine filtresiyle darbe şekillendirme yap
- [ ] Kanala AWGN gürültüsü ekle, alıcıda çöz ve fotoğrafı geri oluştur
- [ ] BER–SNR eğrisini çiz ve teorik eğriyle karşılaştır

## Aşama 3: Gerçek dünya sorunları (8–10. hafta) 📡 RF
- [ ] Kanala frekans kayması ve zamanlama hatası ekle
- [ ] Senkronizasyon: preamble + korelasyonla paket tespiti
- [ ] Frekans kaymasını Costas döngüsüyle düzelt
- [ ] Hata düzeltme: Hamming kodu ve CRC; fotoğraf gürültüye rağmen hatasız gelsin

## Aşama 4: Gömülü sisteme taşıma (11–14. hafta) 🔧 Gömülü
**Araç:** Wokwi, ESP32 / Raspberry Pi Pico simülasyonu
- [ ] Modülatör, FIR filtresi, CRC ve Hamming kodunu C ile yeniden yaz
- [ ] Kayan nokta yerine sabit noktalı (fixed-point) aritmetik kullan
- [ ] Her adımın süresini mikrosaniye cinsinden ölç ve kodu hızlandır

## Aşama 5: Donanım ve çip tasarımı (15–19. hafta) 💾 Çip
**Araç:** Verilog, EDA Playground / Icarus Verilog
- [ ] QPSK eşleyici, FIR filtresi, CRC ve NCO/CORDIC sinüs üretecini donanım olarak tasarla
- [ ] Python çıktılarını referans alan testbench yaz, donanımın aynı sonucu verdiğini doğrula (verification)

## Aşama 6: Paketleme (20. hafta)
- [ ] Grafiklerle zengin bir README yaz
- [ ] Kısa bir demo videosu çek

---

## Kaynaklar
- **PySDR** (pysdr.org): Python ile SDR ve dijital haberleşme. Aşama 1–3 için ana kaynak
- **HDLBits**: Verilog alıştırmaları. Aşama 5'ten önce
- **Wokwi**: Tarayıcıda mikrodenetleyici simülasyonu
- **EDA Playground**: Tarayıcıda Verilog simülasyonu

## Proje sonrası hedefler
- **RTL-SDR:** USB alıcıyla gerçek radyo sinyalleri üzerinde deneme
- **Tiny Tapeout:** Verilog tasarımını gerçek bir çipe bastırma

## Not
Aşama 2–3'teki matematik (karmaşık sayılar, konvolüsyon, FFT) normalde ileriki
sınıflarda görülüyor. Takılmak sürecin parçası; zorlandığım yerleri de `GELISIM.md`'ye yazıyorum.
