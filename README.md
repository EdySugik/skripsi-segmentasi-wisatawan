# skripsi-segmentasi-wisatawan
**Nama:** I Made Edy Sugiartha  
**NIM:** 2301010298  

## Deskripsi Singkat
Penelitian ini bertujuan membandingkan kinerja algoritma **K-Means** dan **K-Medoids** (implementasi *Partitioning Around Medoids*/PAM) dengan jarak **Euclidean** dalam mengelompokkan produk tour berdasarkan data historis pemesanan sebuah **tour operator** di Bali pada periode 2023–2026 (mencakup 4.531 transaksi dari 244 produk). 
Data pemesanan diagregasi per produk menjadi enam fitur perilaku dan keuangan—meliputi jumlah pemesanan, tingkat pembatalan, rata-rata jumlah peserta (**pax**), waktu tunggu pemesanan (**lead time**), harga per peserta, dan margin keuntungan—yang kemudian melalui tahapan transformasi logaritma serta standardisasi **Z-Score**. Penentuan jumlah klaster optimal diuji pada rentang $K = 2$ hingga $K = 8$ menggunakan metode **Elbow**, sementara kualitas dan konsistensi kedua algoritma dievaluasi melalui **Silhouette Score**, **Davies-Bouldin Index (DBI)**, **Calinski-Harabasz Index (CH)**, serta uji stabilitas klaster (**Adjusted Rand Index**) untuk menghasilkan segmentasi produk yang akurat sebagai dasar pengambilan keputusan bisnis.

## Struktur Folder
- `Raw/` : Dataset asli sebelum preprocessing
- `Process/` : Dataset bersih setelah preprocessing
- `Notebook/` : Kode program pemodelan (Python / Google Colab)
- `Reference/` : Kumpulan jurnal acuan penelitian terdahulu

## Tautan Penting
- [Draf Laporan Skripsi (Google Docs/Drive)](belum diisi)
