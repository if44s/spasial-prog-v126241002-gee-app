# Forest Aboveground Biomass Density (AGBD) – East Java 2020

**Nama:** [Nama Lengkap]  
**NIM:** [NIM]  
**Mata Kuliah:** Pemrograman Spasial  
**Tahun:** 2026

---

## 1. Project Links

- **GEE Application:** (https://pemograman-spasial2.projects.earthengine.app/view/forest-agbd-mapper)
- **GEE Script:** (https://code.earthengine.google.com/012a83d66a31c6a96622c5d3f029e843)
- **Source Analysis Repository (Tugas 1/2):** https://github.com/if44s/Klasifikasi-Penutup-Lahan_Kota-Surabaya_V126241002

## 2. Latar Belakang

Hutan memiliki peran penting dalam menyerap dan menyimpan karbon, sehingga informasi mengenai biomassa atas permukaan tanah (Aboveground Biomass Density/AGBD) diperlukan untuk memahami kondisi dan potensi penyimpanan karbon pada kawasan hutan.

Aplikasi ini dikembangkan untuk mengestimasi distribusi Aboveground Biomass Density (AGBD) pada kawasan hutan di Provinsi Jawa Timur tahun 2020 menggunakan Google Earth Engine (GEE).

Pemodelan dilakukan menggunakan metode Random Forest Regression dengan menggabungkan data Google Satellite Embedding V1 sebagai variabel prediktor dan GEDI L4B sebagai data referensi. Identifikasi kawasan hutan dilakukan menggunakan data MODIS MCD12Q1.061.

Aplikasi dilengkapi dengan antarmuka interaktif yang memungkinkan pengguna mengamati hasil estimasi, mengatur tampilan layer, memeriksa nilai piksel, serta melihat statistik dan performa model tanpa perlu mengubah kode program.

## 3. Tujuan Aplikasi

1. Menghasilkan estimasi distribusi AGBD pada kawasan hutan di Provinsi Jawa Timur.
2. Mengintegrasikan data penginderaan jauh dan data referensi GEDI dalam pemodelan biomassa.
3. Menerapkan metode Random Forest Regression untuk estimasi AGBD.
4. Menyediakan visualisasi hasil analisis dalam bentuk aplikasi web geospasial interaktif.
5. Mempermudah pengguna dalam mengeksplorasi informasi spasial dan mengevaluasi hasil pemodelan.

## 4. Wilayah Kajian

Wilayah kajian berada di Provinsi Jawa Timur, Indonesia.

Area of Interest (AOI) diperoleh dari FAO GAUL 2015 Level 1 dengan melakukan penyaringan berdasarkan nama provinsi Jawa Timur.

Identifikasi kawasan hutan dilakukan menggunakan klasifikasi MODIS Land Cover IGBP kelas 1–5.

## 5. Sumber Data

| Data | Sumber | Kegunaan |
|---|---|---|
| Batas administrasi | FAO GAUL 2015 Level 1 | Menentukan AOI |
| Land Cover 2020 | MODIS MCD12Q1.061 | Identifikasi kawasan hutan |
| AGBD | GEDI L4B v002 | Data referensi biomassa |
| Satellite Embedding | Google Satellite Embedding V1 Annual | Variabel prediktor |

**Periode analisis:** 1 Januari 2020 – 1 Januari 2021.

**Resolusi analisis:** Mengikuti proyeksi dan skala nominal data GEDI yang digunakan, sekitar 1.000 meter.

## 6. Metode Analisis

Tahapan analisis yang diterapkan dalam aplikasi adalah sebagai berikut:

1. **Penentuan AOI:** Mengambil batas administrasi Provinsi Jawa Timur dari FAO GAUL.
2. **Identifikasi kawasan hutan:** Menggunakan MODIS MCD12Q1.061 dengan kelas IGBP 1–5.
3. **Pembuatan Forest Mask:** Memisahkan kawasan hutan dari area non-hutan.
4. **Pengolahan data GEDI:** Menggunakan band MU dari GEDI L4B sebagai variabel target AGBD.
5. **Pengolahan Satellite Embedding:** Mengambil data Google Satellite Embedding V1 Annual tahun 2020.
6. **Penyamaan resolusi dan proyeksi:** Menyesuaikan data prediktor dengan proyeksi data referensi GEDI.
7. **Pengambilan sampel:** Mengambil 10.000 sampel dengan pembagian 70% data training dan 30% data testing.
8. **Pemodelan:** Menggunakan Random Forest Regression dengan 500 decision trees.
9. **Evaluasi model:** Menggunakan R², RMSE, dan Pearson Correlation.
10. **Spatial inference:** Menerapkan model untuk menghasilkan peta estimasi AGBD.
11. **Analisis statistik:** Menghitung mean, median, standar deviasi, nilai minimum, dan maksimum.

## 7. Fitur dan Komponen Aplikasi

Aplikasi memiliki dua panel utama yang mengapit peta interaktif.

### 7.1 Panel Kiri (Left Sidebar)

| Komponen | Fungsi |
|---|---|
| Identitas aplikasi | Menampilkan judul, wilayah, tahun, dan informasi pengembang |
| Layer Control | Mengaktifkan dan menonaktifkan layer peta |
| Legenda AGBD | Menjelaskan rentang nilai biomassa hasil estimasi |
| Legenda GEDI | Menjelaskan rentang nilai biomassa referensi GEDI |
| Opacity Slider | Mengatur transparansi layer estimasi dan GEDI |
| Pixel Inspector | Mengidentifikasi koordinat dan nilai piksel pada lokasi yang diklik |

### 7.2 Peta Utama (Main Map)

| Komponen | Fungsi |
|---|---|
| Peta interaktif | Menampilkan wilayah kajian dan hasil analisis |
| Forest Mask | Menampilkan kawasan hutan hasil klasifikasi MODIS |
| GEDI AGBD | Menampilkan data referensi biomassa |
| Satellite Embedding | Menampilkan visualisasi citra embedding |
| AGBD Estimate | Menampilkan hasil estimasi biomassa menggunakan Random Forest |

### 7.3 Panel Kanan (Right Sidebar)

| Komponen | Fungsi |
|---|---|
| AGBD Statistics | Menampilkan mean, median, standar deviasi, minimum, dan maksimum |
| Model Evaluation | Menampilkan R², RMSE, dan Pearson Correlation |
| Training Information | Menampilkan jumlah pohon, variabel prediktor, dan jumlah sampel |
| Observed vs Predicted | Menampilkan grafik hubungan nilai aktual dan prediksi |
| Feature Importance | Menampilkan 10 variabel prediktor paling berpengaruh |
| Data Information | Menampilkan informasi sumber dan resolusi data |

### 7.4 Komponen Minimal Praktikum

Komponen antarmuka yang telah diterapkan meliputi:

- [x] Peta utama.
- [x] Panel kontrol.
- [x] Widget interaktif.
- [x] Layer hasil analisis.
- [x] Legenda.
- [x] Pengaturan tampilan layer.

### 7.5 Fitur Tambahan

- Pixel Inspector untuk memeriksa nilai piksel berdasarkan lokasi klik.
- Slider transparansi untuk mengatur opacity layer.
- Statistik distribusi AGBD.
- Grafik Observed vs Predicted.
- Grafik Feature Importance.
- Informasi evaluasi performa model.

## 8. Cara Menggunakan Aplikasi

1. Buka link GEE Application melalui browser.
2. Tunggu hingga seluruh layer dan informasi statistik selesai dimuat.
3. Gunakan panel kiri untuk mengatur layer yang ingin ditampilkan.
4. Atur transparansi layer menggunakan slider opacity.
5. Klik lokasi tertentu pada peta untuk menggunakan Pixel Inspector.
6. Amati koordinat, nilai estimasi AGBD, nilai GEDI, dan nilai band Satellite Embedding.
7. Gunakan panel kanan untuk melihat statistik distribusi biomassa.
8. Amati hasil evaluasi model dan grafik yang tersedia.

### 8.1 Tampilan Utama

![Tampilan Utama Aplikasi](gambar/01_tampilan_utama.png)

### 8.2 Panel Kontrol

![Panel Kontrol](gambar/02_panel_kontrol.png)

### 8.3 Contoh Hasil Interaksi

![Hasil Interaksi Pixel Inspector](gambar/03_contoh_hasil_interaksi.png)

### 8.4 Legenda

![Legenda AGBD dan GEDI](gambar/04_legenda.png)

## 9. Cara Kerja Aplikasi

Aplikasi menggunakan Google Earth Engine JavaScript API dan komponen UI untuk menghubungkan hasil analisis dengan interaksi pengguna.

Data hasil analisis dimuat sebagai objek citra Earth Engine, kemudian ditambahkan ke peta menggunakan komponen Map Layer.

Widget pada panel kiri terhubung dengan fungsi pengaturan layer, opacity, dan Pixel Inspector. Ketika pengguna mengklik peta, aplikasi mengambil koordinat lokasi dan menjalankan reduceRegion untuk memperoleh nilai piksel dari citra yang digunakan.

Sementara itu, panel kanan mengambil hasil perhitungan statistik dan evaluasi model menggunakan mekanisme evaluate() untuk menampilkan informasi secara dinamis pada antarmuka.

## 10. Hasil dan Interpretasi

Aplikasi menghasilkan peta distribusi estimasi Aboveground Biomass Density (AGBD) pada kawasan hutan di Provinsi Jawa Timur tahun 2020.

Nilai estimasi ditampilkan dalam satuan Mg/ha dengan gradasi warna yang menunjukkan perbedaan tingkat biomassa. Pengguna dapat membandingkan hasil estimasi dengan data referensi GEDI serta memeriksa nilai pada lokasi tertentu melalui Pixel Inspector.

Evaluasi model ditampilkan menggunakan nilai R², RMSE, dan Pearson Correlation. Feature Importance digunakan untuk mengidentifikasi variabel Satellite Embedding yang memiliki kontribusi relatif terbesar dalam pemodelan.

**Hasil evaluasi model:**

- R²: 0.7818
- RMSE: 46.196 Mg/ha
- Pearson Correlation: 0.8896
- Mean AGBD: 200.80 Mg/ha
- Median AGBD: 86.97 Mg/ha

## 11. Keterbatasan dan Rencana Pengembangan

### Keterbatasan

1. Resolusi spasial estimasi mengikuti resolusi data referensi GEDI yang digunakan.
2. Hasil estimasi dipengaruhi oleh kualitas data prediktor dan data referensi.
3. Pembagian sampel secara acak belum mempertimbangkan pemisahan spasial antara data training dan testing.
4. Aplikasi difokuskan pada periode analisis tahun 2020 sehingga belum menyediakan pemantauan perubahan AGBD antarperiode.

### Rencana Pengembangan

1. Menambahkan pemilih tahun untuk membandingkan distribusi AGBD antarperiode.
2. Menambahkan fitur unduh hasil estimasi dalam format GeoTIFF.
3. Menambahkan grafik perubahan biomassa berdasarkan waktu.
4. Mengembangkan evaluasi model menggunakan spatial cross-validation.
5. Menambahkan informasi estimasi cadangan karbon berdasarkan asumsi konversi yang jelas.

## 12. Kesimpulan

Aplikasi Forest Aboveground Biomass Density (AGBD) berhasil mengintegrasikan data penginderaan jauh, data referensi GEDI, dan metode Random Forest Regression ke dalam sebuah aplikasi web geospasial interaktif berbasis Google Earth Engine.

Aplikasi menyediakan visualisasi distribusi biomassa, pengaturan layer, pemeriksaan nilai piksel, statistik spasial, serta evaluasi model. Dengan adanya antarmuka tersebut, pengguna dapat mengeksplorasi hasil analisis geospasial tanpa perlu mengakses atau mengubah kode program.

## 13. Referensi

1. Google Earth Engine. Google Satellite Embedding V1 Annual.
2. NASA LP DAAC. MODIS MCD12Q1.061 Land Cover Type.
3. NASA LP DAAC. GEDI L4B Gridded Aboveground Biomass Density.
4. FAO. Global Administrative Unit Layers (GAUL) 2015.
5. Google Earth Engine Documentation. https://developers.google.com/earth-engine/
:::
