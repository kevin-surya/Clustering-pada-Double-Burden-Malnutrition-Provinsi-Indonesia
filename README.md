# Clustering-pada-Double-Burden-Malnutrition-Provinsi-Indonesia

---
**Daftar Berkas:**
- `Tugas PDM hierarki Average Linkage.Rmd`: Analisis klastering (judul dokumen: "Analisis Klastering Obesitas, PoU, dan Kerawanan Pangan"). Meliputi import data, eksplorasi, penanganan outlier (winsorizing), PCA, hierarchical clustering menggunakan metode average linkage, visualisasi klaster (PC1 vs PC2), silhouette, dan elbow.
- `Tugas PDM hierarki Complete Linkage.Rmd`: Hierarchical clustering dengan metode complete linkage. Berisi standar preprocessing (scaling), perhitungan matriks jarak, dendrogram, identifikasi lonjakan (jump) untuk pemilihan k, dan profiling klaster.
- `Tugas PDM hierarki single linkage.Rmd`: Hierarchical clustering dengan metode single linkage. Mencakup preprocessing (robust scaling, trimming), perhitungan jarak, big-jump untuk memilih k optimal, silhouette, serta hasil klaster dan profil rata-rata tiap klaster.
- `Tugas PDM hierarki Ward's Method.Rmd`: Clustering menggunakan Ward's method. Mencakup eksplorasi data, handling outlier, PCA, pembuatan dendrogram Ward, pemotongan klaster (contoh k = 3) dan rata-rata karakteristik tiap klaster.
- `Tugas PDM K-Means.Rmd`: Preprocessing lengkap untuk K-Means (winsorizing, robust scaling), PCA, Elbow & Silhouette untuk memilih k, implementasi K-Means, visualisasi, dan ringkasan profil klaster.
- `Tugas PDM K-Medoids.Rmd`: Implementasi K-Medoids (PAM). Meliputi PCA, pemilihan k dengan silhouette, menjalankan `pam()`, menampilkan medoids, visualisasi dan profil klaster.

**Prasyarat (R):**
- Versi R yang direkomendasikan: R >= 4.0 (RStudio disarankan untuk kenyamanan kerja dengan `.Rmd`).
- Paket-paket yang sering digunakan di file-file ini antara lain: `readxl`, `dplyr`, `ggplot2`, `tidyr`, `corrplot`, `factoextra`, `cluster`, `dendextend`, `GGally`, `scales`, `psych`, `DescTools`, `tibble`, `DT`.

Contoh perintah instalasi paket (jalankan di R/RStudio):

```r
install.packages(c(
  "readxl", "dplyr", "ggplot2", "tidyr", "corrplot",
  "factoextra", "cluster", "dendextend", "GGally", "scales",
  "psych", "DescTools", "tibble", "DT"
))
```

**Cara menjalankan setiap tugas (.Rmd):**
- Buka file `.Rmd` di RStudio.
- Pastikan path file data Excel yang ditetapkan di chunk awal (`file_path` atau `read_excel(...)`) mengarah ke lokasi data di komputer Anda. Banyak file menggunakan path absolut; ganti dengan path relatif atau path lokal Anda.
- Knit dokumen ke HTML atau PDF (tombol `Knit`) untuk mengeksekusi seluruh chunk dan menghasilkan laporan.
- Jika hanya ingin menjalankan analisis sebagian, jalankan chunk-chunk yang relevan (Run Current Chunk / Run All Chunks di atas/bawah sesuai kebutuhan).

**Catatan penting:**
- Data sumber (file Excel) tidak ada dalam folder ini — setiap `.Rmd` mereferensikan lokasi file Excel di mesin pembuatnya. Anda harus menyediakan file data dan memperbarui variabel `file_path` atau argumen `read_excel()` pada masing-masing dokumen agar analisis berjalan.
- Beberapa skrip memanggil fungsi atau variabel yang diasumsikan sudah tersedia (mis. `Data_clustering_obesitas_PoU_Kerawanan_makanan`, `dataward3`); periksa awal skrip untuk menyesuaikan nama dataset atau menjalankan sel pendahulu yang memuat data.

**Saran cepat:**
- Untuk konsistensi, simpan file data ke folder yang sama dengan `.Rmd` lalu gunakan path relatif, mis. `read_excel("data_tugas.xlsx")`.
- Jika Anda menemukan error terkait paket yang hilang, jalankan perintah `install.packages()` seperti contoh di atas, lalu restart R session.

Jika mau, saya bisa:
- Menyesuaikan semua path data dalam `.Rmd` menjadi path relatif, atau
- Menambahkan file `requirements.R` yang menginstal paket-paket yang diperlukan.

---
