
# 📘 Wiki: Data Cleaning Proyek PAKAR2025

## 1. Pendahuluan  
**PAKAR2025 (Prediksi Awal Kerusakan ROTating EQuipment)** adalah sistem berbasis AI yang bertujuan untuk memprediksi kerusakan pompa injeksi air (Water Injection Pump – WIP) sebelum terjadi.  
Metode yang digunakan:  
- **Time Series Forecasting (ARIMA)**  
- **Survival Analysis berbasis sensor pompa**  

🎯 Tujuan:  
- Mengurangi downtime  
- Menekan biaya perawatan  
- Beralih dari reaktif → prediktif maintenance  

---

## 2. Dataset Awal  
Dataset utama: **EC_EQUIPMENT_DOWN**  
- Bersumber dari **Oracle**  
- Berisi informasi peralatan dalam kondisi *down* (tidak beroperasi/mengalami gangguan)  

---

## 3. Tahapan Pembersihan Data  

### 3.1. **Filter Berdasarkan Waktu**  
- Kolom acuan: `DAYTIME`  
- Action: **Only keep matching rows**  
- Filter: hanya data setelah **1 Januari 2023, 00:00:00 UTC**  
- Output: **EC_EQUIPMENT_DOWN_2021**

---

### 3.2. **Penghapusan Kolom Tidak Relevan**  
Kolom yang dihapus antara lain:  
- `PROACTIVE_REACTIVE`, `WORK_ORDER`, `OP_FCTY_1_CODE`,  
- `DESC_LEVEL_3`, `EVENT_SYSTEM`, `ASSET_TYPE`,  
- serta kolom administratif (`ASSET_ID`, `CREATED_DATE`, dll.)  

---

### 3.3. **Filter Berdasarkan EVENT_CATEGORY**  
- Hanya mempertahankan nilai: `PREV_MAINT_26`, `FAILURE_17`, `FAILURE_22`, dll.  
- Mode: **Complete Value** + **Exact (no transformation)**  
- Baris lain dihapus (tercatat **3669 baris terbuang**)  
- Output: **EC_EQUIPMENT_DOWN_2021_prepared**

---

### 3.4. **Filter Berdasarkan DESC_LEVEL_2**  
Nilai yang dipertahankan:  
- `541 Stand_by`, `146 Mechanical`, `145 Electrical`, `147 Vibration`, dll.  
- Mode: **Complete Value + Exact**  
- 506 baris dihapus  

---

### 3.5. **Hapus Baris Kosong di Kolom COMMENTS**  
- Jumlah baris kosong dihapus: **939**  
- Output: **EC_EQUIPMENT_DOWN_2021_prepared_prepared**

---

### 3.6. **Filter Tambahan pada Kolom COMMENTS**  
- Hapus baris dengan kata: `recloser`, `re closer`, `ndc`, `service`, `light on prevent to run`  
- Gunakan mode **Substring + Ignore case**  
- Tujuan: menghapus catatan tidak relevan  

---

### 3.7. **Normalisasi Teks (to_lower)**  
- Semua teks di kolom `COMMENTS` diubah menjadi huruf kecil  
- Jumlah baris yang terkena transformasi: **468**  
- Output: **EC_EQUIPMENT_DOWN_2021_1_prepared**

---

### 3.8. **Filter Berdasarkan Komentar Relevan**  
- **Hapus**: baris dengan komentar seperti `Check vib`, `by ICES`, `6M PM`, dll. (959 baris dihapus)  
- **Simpan**: baris dengan komentar relevan seperti `Trip overload`, `Electric Motor Short`, `Undercurrent Trip`, `High Vibration`, dll.  
- Mode: **Complete Value + Exact**  

---

### 3.9. **Filter Berdasarkan Rentang Waktu Terbaru**  
- Hanya simpan data **1 minggu terakhir**  
- Filter menggunakan **Relative Range → Last 1 Week**  
- 9.989 baris dihapus karena tidak sesuai kriteria waktu  
- Output: **EC_EQUIPMENT_DOWN_EDA_FILTERED_1_4_prepared**

---

## 4. Hasil Akhir  
Dataset akhir: **EC_EQUIPMENT_DOWN_EDA_FILTERED_1_4_prepared**  
✅ Data sudah:  
- Difilter berdasarkan waktu  
- Dibersihkan dari kolom/komentar tidak relevan  
- Dinormalisasi (lowercase)  
- Difokuskan pada event penting (*Trip, Failure, Maintenance*)  
Sehingga siap digunakan untuk **analisis prediktif** pada PAKAR2025  

---

## 5. Diagram Alur Pembersihan Data  
``` mermaid
graph TD
    A[Raw Data: EC_EQUIPMENT_DOWN] --> B[Cleaning & Filtering]
    B --> C[EC_EQUIPMENT_DOWN_2021]
    C --> D[Remove Columns + Null Handling]
    D --> E[EC_EQUIPMENT_DOWN_2021_prepared]
    E --> F[Additional Cleaning]
    F --> G[EC_EQUIPMENT_DOWN_2021_prepared_prepared]
    G --> H[Event Category Filter]
    H --> I[EC_EQUIPMENT_DOWN_2021_1]
    I --> J[Text Normalization & Filtering]
    J --> K[EC_EQUIPMENT_DOWN_2021_1_prepared]
    K --> L[EDA Filtering]
    L --> M[EC_EQUIPMENT_DOWN_EDA_FILTERED_1_4_prepared]
