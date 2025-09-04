# 📊 Wiki: Data Preparation & EDA -- `EC_EQUIPMENT_DOWN`

## 1. Pendahuluan

Dataset **EC_EQUIPMENT_DOWN** berisi catatan downtime peralatan.\
Tujuan:\
- Membersihkan data agar rapi.\
- Menyaring data agar fokus ke kategori/komentar yang relevan.\
- Menyiapkan dataset untuk analisis **EDA**.

------------------------------------------------------------------------

## 2. Proses Data Cleaning (dengan kode Python)

### **1. Filter Tanggal (\>= 01-01-2023)**

``` python
import pandas as pd

df = pd.read_csv("EC_EQUIPMENT_DOWN.csv", parse_dates=["DAYTIME"])
df = df[df["DAYTIME"] >= "2023-01-01"]
```

------------------------------------------------------------------------

### **2. Hapus Kolom Tidak Relevan**

``` python
drop_cols = ["ASSET_TYPE", "WORK_ORDER", "CREATED_BY", "EVENT_SYSTEM"]
df = df.drop(columns=[c for c in drop_cols if c in df.columns])
```

------------------------------------------------------------------------

### **3. Hapus Baris dengan `COMMENTS` Kosong**

``` python
df = df[df["COMMENTS"].notna() & (df["COMMENTS"].str.strip() != "")]
```

------------------------------------------------------------------------

### **4. Filter Kategori Event (hanya PREV_MAINT & FAILURE)**

``` python
df = df[df["EVENT_CATEGORY"].isin(["PREV_MAINT", "FAILURE"])]
```

------------------------------------------------------------------------

### **5. Normalisasi Teks pada Kolom `COMMENTS`**

``` python
df["COMMENTS"] = df["COMMENTS"].str.lower()
```

------------------------------------------------------------------------

### **6. Hapus Baris `COMMENTS` dengan Kata Tidak Relevan**

``` python
irrelevant_words = ["clean up", "check vib", "pm", "ndc", "recloser"]
pattern = "|".join(irrelevant_words)
df = df[~df["COMMENTS"].str.contains(pattern, case=False, na=False)]
```

------------------------------------------------------------------------

### **7. Filter Data Hanya 1 Minggu Terakhir**

``` python
last_week = df["DAYTIME"].max() - pd.Timedelta(days=7)
df = df[df["DAYTIME"] >= last_week]
```

------------------------------------------------------------------------

## 3. Exploratory Data Analysis (EDA)

### Statistik Deskriptif

``` python
print(df.describe(include="all"))
```

### Histogram Jumlah Downtime per Hari

``` python
import matplotlib.pyplot as plt

df["DATE"] = df["DAYTIME"].dt.date
df.groupby("DATE").size().plot(kind="bar", figsize=(12,4))
plt.title("Jumlah downtime per hari")
plt.show()
```

### Bar Chart Perbandingan Failure

``` python
df["EVENT_CATEGORY"].value_counts().plot(kind="bar")
plt.title("Perbandingan PREV_MAINT vs FAILURE")
plt.show()
```

------------------------------------------------------------------------

## 4. Kesimpulan

-   Setiap langkah *klik* di Dataiku bisa ditulis dalam kode Python
    sederhana.\
-   Dataset akhir sudah lebih bersih, fokus, dan siap dianalisis dengan
    EDA.
