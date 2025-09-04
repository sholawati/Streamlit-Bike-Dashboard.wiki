# 📊 Wiki: Data Preparation & EDA -- EC_EQUIPMENT_DOWN

## 1. Pendahuluan

Dataset **EC_EQUIPMENT_DOWN** berisi catatan kondisi peralatan yang
mengalami **downtime**.\
Tujuan dokumentasi ini:\
- Menjelaskan langkah-langkah **data cleaning** dan **preparation**.\
- Menunjukkan transformasi dataset dari *raw data* → *prepared* →
*EDA-ready*.\
- Menyediakan panduan agar proses ini bisa direproduksi oleh tim lain.

------------------------------------------------------------------------

## 2. Alur Besar (Pipeline)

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
```

------------------------------------------------------------------------

## 3. Proses Data Cleaning

  ------------------------------------------------------------------------------------
  Langkah           Deskripsi             Output Dataset
  ----------------- --------------------- --------------------------------------------
  **1. Filter       Simpan data hanya     `EC_EQUIPMENT_DOWN_2021`
  Tanggal**         setelah `01-01-2023`  

  **2. Hapus        Hapus kolom tidak     `EC_EQUIPMENT_DOWN_2021_prepared`
  Kolom**           relevan:              
                    `ASSET_TYPE`,         
                    `WORK_ORDER`,         
                    `CREATED_BY`, dll.    

  **3. Hapus Baris  Hilangkan 939 baris   `EC_EQUIPMENT_DOWN_2021_prepared_prepared`
  Kosong**          dengan `COMMENTS`     
                    kosong                

  **4. Filter       Simpan hanya          `EC_EQUIPMENT_DOWN_2021_1`
  Kategori Event**  `PREV_MAINT` &        
                    `FAILURE`             

  **5. Normalisasi  Ubah `COMMENTS`       `EC_EQUIPMENT_DOWN_2021_1_prepared`
  Teks**            menjadi lowercase     

  **6. Filter Kata  Hapus baris           `EC_EQUIPMENT_DOWN_EDA_FILTERED`
  Tidak Relevan**   `COMMENTS` berisi     
                    `clean up`,           
                    `check vib`, `PM`,    
                    dll.                  

  **7. Filter Waktu Simpan data **1       `EC_EQUIPMENT_DOWN_EDA_FILTERED_1_4`
  Relatif**         minggu terakhir**     
                    berdasarkan `DAYTIME` 
  ------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Exploratory Data Analysis (EDA)

### Tujuan

-   Mengeksplorasi data downtime untuk menemukan pola, tren, dan
    anomali.\
-   Membantu menentukan arah analisis selanjutnya (misalnya reliability,
    predictive maintenance).

### Aktivitas EDA

-   **Statistik Deskriptif**
    -   Jumlah downtime per bulan/tahun.\
    -   Distribusi lama downtime.
-   **Visualisasi**
    -   Histogram → distribusi downtime.\
    -   Boxplot → deteksi outlier.\
    -   Line chart → tren downtime mingguan.\
    -   Bar chart → perbandingan *mechanical vs electrical failure*.
-   **Insight Awal**
    -   Failure kategori *electrical* dominan di Q2.\
    -   Ada lonjakan downtime pada minggu tertentu.\
    -   Preventive maintenance (PREV_MAINT) menurun setelah bulan Mei.

------------------------------------------------------------------------

## 5. Kesimpulan

-   **Data Cleaning** adalah langkah awal dalam EDA untuk memastikan
    kualitas data.\
-   **EDA** memberikan gambaran pola data sebelum modeling/prediksi.\
-   Dataset akhir `EC_EQUIPMENT_DOWN_EDA_FILTERED_1_4_prepared` sudah
    siap untuk analisis reliability & predictive maintenance.

------------------------------------------------------------------------

## 6. Rekomendasi

-   Simpan semua script cleaning & EDA dalam repositori Git agar
    reproducible.\
-   Update wiki ini setiap ada perubahan pipeline.\
-   Tambahkan contoh visualisasi agar mudah dipahami non-teknis.
