# Kamus Data Singkat

Kamus berikut merujuk pada sheet `sources` di
`synthetic_store_indonesia.xlsx`.

| Kolom | Tipe | Deskripsi |
|---|---|---|
| row_id | Numerik | ID baris transaksi |
| order_id | Teks | ID pesanan |
| tanggal_pemesanan | Tanggal | Tanggal pesanan dibuat |
| tanggal_pengiriman | Tanggal | Tanggal pengiriman asli |
| clean_tanggal_pengiriman | Tanggal | Tanggal pengiriman yang sudah dibersihkan |
| metode_pengiriman | Kategorikal | Metode pengiriman pesanan |
| customer_id | Teks | ID pelanggan |
| nama_pelanggan | Teks | Nama pelanggan |
| segmen | Kategorikal | Segmen pelanggan |
| negara | Kategorikal | Negara transaksi |
| kota / clean_kota | Kategorikal | Kota asli dan hasil normalisasi |
| provinsi | Kategorikal | Provinsi tujuan |
| kode_pos / clean_kode_pos | Numerik/Kategorikal | Kode pos asli dan hasil normalisasi |
| wilayah | Kategorikal | Wilayah geografis |
| product_id | Teks | ID produk |
| kategori | Kategorikal | Kategori utama produk |
| sub_kategori | Kategorikal | Subkategori produk |
| nama_produk | Teks | Nama produk |
| penjualan | Numerik | Nilai penjualan |
| kuantitas | Numerik | Jumlah unit yang dibeli |
| diskon | Numerik | Besaran diskon |
| keuntungan | Numerik | Target prediksi keuntungan |
