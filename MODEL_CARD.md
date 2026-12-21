# Model Card

## Ringkasan

Model ini memprediksi nilai `keuntungan` transaksi supermarket Indonesia.
Eksperimen membandingkan Linear Regression, Decision Tree, dan Random Forest
pada pembagian data 70% pelatihan dan 30% pengujian.

## Fitur

Fitur numerik:

- `diskon`
- `kuantitas`
- `penjualan`

Fitur kategorikal:

- `segmen`
- `sub_kategori`
- `metode_pengiriman`

Kolom identitas, tanggal, teks bebas, target, dan atribut turunan tidak
digunakan sebagai prediktor.

## Preprocessing

- Fitur kategorikal dikonversi menjadi representasi numerik.
- Fitur numerik distandardisasi.
- Pembagian pelatihan/pengujian menggunakan Data Sampler sebesar 70/30.
- `keuntungan` digunakan sebagai target kontinu.

## Konfigurasi

- Linear Regression
- Decision Tree dengan kedalaman maksimum 100, minimum 5 sampel pada split
  internal, dan minimum 2 sampel pada leaf.
- Random Forest dengan 150 pohon, kedalaman maksimum 10, dan minimum 5 sampel
  pada split internal.

## Performa

| Model | MSE | RMSE | MAE | sMAPE | R2 |
|---|---:|---:|---:|---:|---:|
| Linear Regression | 874.093.006.808,155 | 2.956.506,385 | 891.131,674 | 121,347 | 0,291 |
| Random Forest | 1.336.150.889.893,663 | 1.155.919,932 | 246.523,969 | 42,206 | 0,892 |
| Decision Tree | 1.152.848.342.082,290 | 1.073.707,755 | 145.895,565 | 19,615 | 0,907 |

Decision Tree dicatat sebagai model terbaik pada eksperimen ini berdasarkan
R2 dan MAE pada data pengujian. Model tidak boleh diperlakukan sebagai bukti
generalisasi final sebelum dilakukan validasi silang, pengujian ulang dengan
random seed yang terlaporkan, dan pemeriksaan outlier serta kebocoran data.

## Batasan

- Dataset bersifat sintetis.
- Kinerja bersifat sensitif terhadap pembagian data acak dan outlier.
- Metrik berasal dari satu holdout 30%, bukan estimasi lintas fold.
- Model tidak mencakup tren waktu atau informasi masa depan karena kolom
  tanggal tidak digunakan sebagai prediktor.
