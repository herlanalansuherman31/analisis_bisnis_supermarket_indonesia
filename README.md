# Analisis Prediktif Keuntungan Supermarket Indonesia

Proyek ini membangun dan membandingkan tiga model machine learning untuk
memprediksi `keuntungan` transaksi supermarket di Indonesia menggunakan
[Orange Data Mining](https://orangedatamining.com/).

## Struktur Repository

```text
.
├── README.md
├── DATA_DICTIONARY.md
├── MODEL_CARD.md
├── model_tree.pkcls
├── data/
│   ├── raw/
│   │   └── synthetic_store_indonesia_sebelum.xlsx
│   └── processed/
│       └── synthetic_store_indonesia.xlsx
├── workflow/
│   └── analisis-prediktif-supermarket.ows
└── docs/
    ├── informasi_penjualan_super_market_indonesia.pdf
    └── url.txt
```

- `workflow/` berisi workflow Orange Data Mining.
- `model_tree.pkcls` berisi model Decision Tree yang disimpan dari Orange.
- `data/raw/` berisi workbook sebelum analisis lanjutan.
- `data/processed/` berisi workbook hasil analisis dan data sumber.
- `docs/` berisi dokumen pendukung dan tautan eksternal.
- `DATA_DICTIONARY.md` berisi ringkasan kolom data penting.
- `MODEL_CARD.md` berisi ringkasan model, fitur, metrik, dan keterbatasannya.

## Tujuan

Memprediksi nilai `keuntungan` dari transaksi berdasarkan atribut numerik dan
kategorikal, kemudian membandingkan performa beberapa model regresi.

## Metodologi

1. Memuat data transaksi melalui widget **File**.
2. Menentukan `keuntungan` sebagai target pada **Select Columns**.
   Fitur numerik yang digunakan adalah `diskon`, `kuantitas`, dan `penjualan`.
   Fitur kategorikal yang digunakan adalah `segmen`, `sub_kategori`, dan
   `metode_pengiriman`. Kolom identitas dan tanggal dijadikan meta atau dikeluarkan.
3. Melakukan continuization pada data kategorikal dan standardization pada data numerik.
4. Membagi data dengan **Data Sampler** menggunakan 70% data pelatihan dan
   30% data pengujian.
5. Melatih Linear Regression, Tree, dan Random Forest.
6. Mengevaluasi model menggunakan Test and Score serta Predictions.

## Hasil yang Tercatat

Hasil yang tersimpan pada metadata workflow adalah:

| Model | MSE | RMSE | MAE | sMAPE | R2 |
|---|---:|---:|---:|---:|---:|
| Linear Regression | 874.093.006.808,155 | 2.956.506,385 | 891.131,674 | 121,347 | 0,291 |
| Random Forest | 1.336.150.889.893,663 | 1.155.919,932 | 246.523,969 | 42,206 | 0,892 |
| Tree | 1.152.848.342.082,290 | 1.073.707,755 | 145.895,565 | 19,615 | 0,907 |

Berdasarkan hasil evaluasi pada Predictions, Tree adalah model terbaik karena
memiliki R2 tertinggi sebesar 0,907 dan MAE terendah dibanding Random Forest
(145.895,565 dibanding 246.523,969). Linear Regression memiliki R2 terendah
sebesar 0,291 dan MAE serta sMAPE paling tinggi.

> Angka tersebut merupakan hasil holdout/sampel pengujian yang tercatat pada
> workflow saat ini. Belum tersedia hasil uji ulang yang terpisah dari model
> final. Gunakan hasil ini sebagai eksperimen awal, bukan sebagai estimasi
> performa produksi yang definitif.

## Menjalankan Workflow

1. Pasang [Orange Data Mining](https://orangedatamining.com/) yang mendukung workflow ini.
2. Buka `workflow/analisis-prediktif-supermarket.ows`.
3. Pada widget **File**, pilih
   `data/processed/synthetic_store_indonesia.xlsx`.
4. Jalankan workflow.
5. Verifikasi fitur pada **Select Columns**:
   - Target: `keuntungan`
   - Numerik: `diskon`, `kuantitas`, `penjualan`
   - Kategorikal: `segmen`, `sub_kategori`, `metode_pengiriman`
6. Buka **Test and Score** untuk melihat metrik dan **Predictions** untuk
   memeriksa prediksi.

## Memuat Model Tersimpan

Model Decision Tree tersedia sebagai `model_tree.pkcls`. Model ini dapat dibuka
melalui widget **Save Model** atau dimuat kembali pada alur model Orange yang
sesuai. Model harus menerima versi dan representasi fitur yang sama dengan
workflow, termasuk preprocessing kategorikal dan standardisasi numerik.

## Catatan Data

- Dataset berada pada sheet `sources` pada workbook utama.
- Workbook berisi referensi provinsi-kota, kode pos, analisis dasar, query analisis,
  dan lima produk teratas.
- Field identitas pelanggan dan field teks identitas sebaiknya tidak digunakan
  sebagai fitur prediksi apabila workflow dipakai untuk model produksi.

## Visualisasi dan Sumber Eksternal

Tautan dashboard tersedia di `docs/url.txt`. Pastikan izin akses Google Sheets dan
Looker Studio sudah dipublikasikan sesuai kebutuhan repository.
