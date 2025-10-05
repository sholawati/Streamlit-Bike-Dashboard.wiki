
# 📘 Wiki: PAKAR 2025  


# Wiki: Time Series Forecasting — PAKAR 2025
_Diperbarui: 2025-10-05 22:31_

## Daftar Isi
1. [Gambaran Umum](#gambaran-umum)
2. [Konsep Dasar](#konsep-dasar)
3. [Alur Kerja Standar](#alur-kerja-standar)
4. [Model-Model Utama](#model-model-utama)
    - [ARIMA & SARIMA](#41-arima--sarima)
    - [Exponential Smoothing (Holt–Winters)](#42-exponential-smoothing-holtwinters)
    - [Prophet](#43-prophet)
    - [LSTM](#44-lstm)
    - [Transformer](#45-transformer)
5. [Strategi Fallback & Robustness](#strategi-fallback--robustness)
6. [Evaluasi & Metrik](#evaluasi--metrik)
7. [Fitur Eksternal & Multi-Sensor](#fitur-eksternal--multi-sensor)
8. [Deteksi Anomali (Singkat)](#deteksi-anomali-singkat)
9. [Checklist Implementasi](#checklist-implementasi)
10. [Tabel Ringkasan Pemilihan Model](#tabel-ringkasan-pemilihan-model)
11. [Istilah Penting](#istilah-penting)
12. [Template Output Standar](#template-output-standar)

---

## Gambaran Umum
Time series forecasting memprediksi nilai masa depan berdasarkan urutan observasi waktu. Di PAKAR 2025, pendekatan yang digunakan meliputi model statistik (ARIMA/SARIMA, Holt–Winters/Exponential Smoothing, Prophet) hingga deep learning (LSTM, Transformer). Output diseragamkan ke tabel waktu dengan kolom `ds` (timestamp), `yhat` (ramalan), serta `yhat_lower/yhat_upper` sebagai pita ketidakpastian.

---

## Konsep Dasar
- **Komponen deret**: level (rata-rata), **tren**, **musiman**, dan **noise** (acak).
- **Stasioneritas**: mean/varian konstan terhadap waktu; untuk ARIMA biasanya dicapai lewat **differencing**.
- **Prediksi beruntun**: satu-langkah (one-step ahead) atau multi-langkah (multi-step/autoregresif). Pada model neural (LSTM/Transformer) umum dipakai strategi autoregresif.

---

## Alur Kerja Standar
1. **Definisikan tujuan & horizon** (mis. 10/30/90 hari).
2. **Kumpulkan & bersihkan data**: konsistensi timestamp, atasi duplikat/NA/outlier, interpolasi bila wajar, normalisasi jika diperlukan.
3. **Eksplorasi**: plot tren/musiman, cek outlier & anomali.
4. **Uji stasioneritas** & transformasi (differencing, log/Box–Cox) bila perlu.
5. **Pilih model**: baseline cepat & mudah dijelaskan (ARIMA/Prophet), atau fleksibel untuk nonlinieritas & multi-sensor (LSTM/Transformer).
6. **Latih & validasi** menggunakan **walk-forward/backtesting**.
7. **Evaluasi**: metrik akurasi titik & probabilistik; tetapkan ambang operasional (threshold) terbaik.
8. **Produksi & monitoring**: simpan model, ramalan, dan log performa; siapkan **fallback** bila fitting gagal.

---

## Model-Model Utama

### 4.1 ARIMA & SARIMA
- **ARIMA(p,d,q)** menggabungkan komponen Autoregressive (AR), differencing untuk Integrasi (I), dan Moving Average (MA). Cocok untuk univariat dengan pola linear. **SARIMA** menambah musiman.
- Pemilihan orde dapat diautomasi (`auto_arima`). Keluaran: `ds, yhat, yhat_lower, yhat_upper`.
- Jika fitting gagal, gunakan **Exponential Smoothing** atau **tren linear teredam** sebagai fallback.

### 4.2 Exponential Smoothing (Holt–Winters)
- Menangkap level–tren–musiman dengan penghalusan eksponensial. Interval ketidakpastian dapat dibangun dari residual.

### 4.3 Prophet
- Format data `ds, y`. Andal untuk tren dengan **changepoints** (titik perubahan). Musiman dapat disetel harian/mingguan/bulanan sesuai data.

### 4.4 LSTM
- Menyusun data ke bentuk `[samples, timesteps, features]`. Dilatih dengan **early stopping**. Prediksi multi-langkah dilakukan **autoregresif** dan distabilkan (mis. clipping nilai/penanganan NaN).
- Jika data terlalu pendek, otomatis jatuh ke ramalan tren sederhana.

### 4.5 Transformer
- Arsitektur encoder–decoder berbasis **multi-head attention** untuk urutan waktu. Handal untuk banyak sensor/fitur eksogen, namun perlu kontrol kompleksitas agar tidak overfitting.

---

## Strategi Fallback & Robustness
Sistem mengutamakan ketersediaan ramalan: bila model utama gagal (mis. konvergensi buruk atau keluaran NaN), pipeline otomatis beralih ke metode lain (contoh: ARIMA → ETS → tren teredam; LSTM/Transformer → tren sederhana/konstan). Tujuannya memastikan **selalu ada prediksi** yang wajar untuk dipakai downstream/visualisasi.

---

## Evaluasi & Metrik
- **Klasik (biner/kejadian)**: _accuracy_, _precision_, _recall_, **F1**, serta Confusion Matrix (TP/FP/TN/FN). Threshold dipilih via pencarian grid untuk F1 terbaik.
- **Probabilistik**: MAE, **Brier score**, probabilistic accuracy (= 1 − MAE), dan **AUC** bila kelas bervariasi.
- **Backtesting**: gunakan **walk-forward/rolling** di beberapa tanggal evaluasi. Agregasikan hasil per-horizon (mean, std, min, max) agar stabil.

> **Tip**: Samakan format output lintas model (`ds, yhat, yhat_lower, yhat_upper`) agar mudah dibaca dashboard & dibandingan antarmodel.

---

## Fitur Eksternal & Multi-Sensor
Kinerja umumnya meningkat bila memasukkan variabel proses (mis. beban, suhu, tekanan, getaran) sebagai **exogenous features**—terutama pada LSTM/Transformer.

---

## Deteksi Anomali (Singkat)
Nilai ramalan dan residu dapat digabung dengan sinyal sensor untuk menyusun peringatan. Tandai anomali bila deviasi melewati ambang adaptif harian atau batas berbasis kuantil.

---

## Checklist Implementasi
- [ ] Tentukan horizon (10/30/90 hari) & KPI bisnis.
- [ ] Praproses: konsistensi waktu, tangani NA/outlier, normalisasi bila perlu.
- [ ] Baseline cepat: ARIMA/SARIMA atau Prophet.
- [ ] Lanjutkan ke LSTM/Transformer bila pola kompleks & data memadai.
- [ ] Backtesting walk-forward; pilih threshold/parameter dari data validasi.
- [ ] Standarkan format output & siapkan fallback ramalan.
- [ ] Monitoring performa & alarm bila degradasi.

---

## Tabel Ringkasan Pemilihan Model
| Situasi | Rekomendasi Awal |
|---|---|
| Univariatif, pola linear, musiman sederhana | ARIMA/SARIMA (auto_arima) → ETS bila gagal |
| Tren dengan titik perubahan (changepoints) | Prophet |
| Nonlinier, multi-sensor/fitur eksogen | LSTM; naik ke Transformer bila data besar |
| Data pendek/berisik | Fallback tren teredam/konstan |

---

## Istilah Penting
- **Horizon**: jangkauan waktu prediksi (mis. 10/30/90 hari).
- **Interval kepercayaan**: rentang ketidakpastian ramalan (umumnya ~95%).  
- **Walk-forward**: evaluasi bergulir yang meniru kondisi produksi.

---

## Template Output Standar
Gunakan struktur berikut agar konsisten lintas model/visualisasi:

```text
ds                yhat      yhat_lower   yhat_upper   model
2025-07-04 00:00  123.4     118.0        129.2        ARIMA
...
```

> **Catatan**: Mulai dari baseline statistik yang mudah dijelaskan, tingkatkan ke LSTM/Transformer bila pola kian kompleks, dan **wajib** sediakan jalur fallback agar sistem tetap andal di lapangan.
