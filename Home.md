
# 📘 Wiki: PAKAR 2025  

## 1. Pendahuluan  
**PAKAR 2025 (Prediksi Awal Kerusakan ROTEQ/ROTating EQuipment)** adalah sistem berbasis AI untuk **prediksi kerusakan pompa injeksi air (WIP)**.  

🎯 **Tujuan:**  
- Mengurangi downtime.  
- Menekan biaya perawatan.  
- Mendukung *predictive maintenance*.  

---

## 2. Dataset Awal  
Dataset: **EC_EQUIPMENT_DOWN**  
- Sumber: **Oracle Database**  
- Isi: catatan kejadian *equipment down*  

---

## 3. Alur Pembersihan Data  
Data diproses dalam beberapa tahap:  
1. Filter waktu → hanya data setelah **1 Januari 2023**.  
2. Hapus kolom tidak relevan.  
3. Filter berdasarkan kategori event (`PREV_MAINT_26`, `FAILURE_17`, dll).  
4. Filter `DESC_LEVEL_2` (hanya mechanical, electrical, vibration, standby).  
5. Hapus baris kosong pada kolom `COMMENTS`.  
6. Filter substring (hapus kata tidak relevan seperti *service, light on prevent to run*).  
7. Normalisasi teks ke **lowercase**.  
8. Filter komentar → simpan yang berhubungan dengan trip/kerusakan.  
9. Ambil data **1 minggu terakhir**.  

📌 **Output akhir:** `EC_EQUIPMENT_DOWN_EDA_FILTERED_1_4_prepared`  

---

## 4. Data Pipeline Forecasting  

### 4.1 Input Data  
- **BKS_PAKAR_OFF**  
- **PMT_PAKAR_OFF**  
- **PTN_PAKAR_OFF**  

### 4.2 Preprocessing  
- Nilai error seperti `"Comm Fail", "Arc Off-line", "Not Connect", "OFF", "Tag not found", "ON", "AccessDenied"` diubah menjadi **NaN**.  
- Missing values diisi dengan **moving average** (window=5).  
- Jika masih kosong → diisi dengan nilai terdekat dari bawah (*forward fill*).  

### 4.3 Model Forecasting  

#### 🔹 ARIMA (AutoRegressive Integrated Moving Average)  
- Algoritma klasik untuk forecasting data time series.  
- Digunakan pada dataset:  
  - **BK_EOR_BN_VIB_P01_P_DEH (ARIMA)**  
  - **BK_EOR_BN_TEMP_P01_P_DE (ARIMA)**  
- Beberapa versi model dihasilkan (v1–v5).  
- Evaluasi dengan **MAPE (Mean Absolute Percentage Error)** → versi terbaik dipilih.  

#### 🔹 Prophet (Meta/Facebook)  
- Model time series dari Meta, handal untuk tren jangka panjang & musiman.  
- Dipakai untuk dataset hasil split (BKS/PMT/PTN).  

#### 🔹 LSTM (Long Short-Term Memory)  
- Neural network khusus time series.  
- Cocok untuk pola kompleks non-linear.  

---

## 5. Evaluasi Model  
- **Metrik**: MAPE, akurasi prediksi, confidence interval.  
- **Hasil**:  
  - Model ARIMA menunjukkan error rendah (~2%–8% pada versi terbaik).  
  - Prophet mampu menangkap pola musiman.  
  - LSTM diuji sebagai alternatif untuk pola non-linear.  

---

## 6. Flowchart Pipeline  

![Flowchart PAKAR 2025](PAKAR2025_Flowchart.png)  

---

## 7. Kesimpulan  

✅ Sistem **PAKAR 2025** berhasil membangun pipeline **end-to-end**:  
- Dari **raw data → cleaning → imputasi → join → forecasting (ARIMA/Prophet/LSTM)**.  
- Mendukung pengambilan keputusan lebih cepat untuk **maintenance prediktif**.  
- Potensi mengurangi downtime & biaya perawatan secara signifikan.  
