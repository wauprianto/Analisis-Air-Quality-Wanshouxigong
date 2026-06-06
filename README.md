# Proyek Analisis Data: Air Quality Dataset
Penulis: Prianto Sanema Wau
Deskripsi Proyek:
Proyek ini melakukan analisis mendalam terhadap kualitas udara menggunakan dataset Air Quality. Tujuan utamanya adalah untuk memahami tren bulanan konsentrasi polutan (PM2.5), mencari korelasi antara curah hujan/angin dengan tingkat polusi, serta mengidentifikasi waktu puncak paparan polusi berbahaya bagi kesehatan.
Metodologi:
 Data Wrangling: Melakukan pembersihan data (data cleaning) dengan menangani missing values menggunakan teknik forward fill dan backward fill agar data runtun waktu (time series) tetap kontinu. Mengonversi data waktu terpecah menjadi satu kolom ⁠datetime⁠ yang terstandarisasi.
 Exploratory Data Analysis (EDA): Melakukan agregasi data untuk melihat tren bulanan, analisis korelasi Pearson untuk mengukur dampak cuaca (curah hujan dan kecepatan angin) terhadap konsentrasi polutan, serta pengelompokan (grouping) data harian untuk melihat pola paparan polusi.
Hasil Analisis:
 Ditemukan adanya pola musiman yang kuat, dengan konsentrasi PM2.5 tertinggi terjadi pada bulan Desember.
 Terbukti adanya korelasi negatif antara curah hujan/kecepatan angin dengan konsentrasi polutan (washout & dispersion effect).
 Analisis menunjukkan puncak konsentrasi NO2 terjadi pada malam hari (22:00), yang relevan bagi pola aktivitas harian.

Klik disini untuk melihat analisis lengkap:https://colab.research.google.com/drive/1_OGgTEizUh7ttB7DoOJLXF10K-tR9eWq 
