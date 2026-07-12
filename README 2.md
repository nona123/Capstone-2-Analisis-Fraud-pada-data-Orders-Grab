# GrabFood Order Data Cleaning & Anomaly Analysis

Capstone Project Module 2 — analisis dan pembersihan data transaksi order GrabFood. Fokus pekerjaan ini ada pada tiga hal: menemukan masalah kualitas data (missing value, duplikat, format tidak konsisten, outlier), memperbaikinya sesuai aturan bisnis, lalu menarik insight dari hasilnya.

## Dataset

| File | Isi | Kolom |
|---|---|---|
| `orders.csv` | Transaksi order | order_id, merchant_id, user_id, order_status, promo_discount, cancel_reason, order_time, driver_arrived_time, completed_time |
| `merchant.csv` | Data merchant | merchant_id, merchant_name, cuisine_type, city |
| `users.csv` | Data user | user_id, is_grab_unlimited, account_age_days |

## Latar Belakang

Data order ini dipakai untuk melihat kondisi operasional layanan food delivery: seberapa sering order dibatalkan dan kenapa, apakah promo yang diberikan wajar, dan apakah proses pencatatan waktu (order masuk → driver sampai → order selesai) berjalan sebagaimana mestinya. Sebelum data ini bisa dipakai untuk analisis lanjutan, perlu dipastikan dulu datanya bersih dan konsisten.

## Yang Dikerjakan

**1. Cek kualitas data**
Missing value per kolom, baris duplikat, penulisan status yang tidak seragam (`Cancel`, `CANCELED`, dst), dan format tanggal yang gagal terbaca.

**2. Validasi terhadap aturan bisnis**
- Order dengan status *completed* seharusnya punya `driver_arrived_time` dan `completed_time`
- Order dengan status *canceled* seharusnya punya `cancel_reason`

Ditemukan sejumlah baris yang melanggar dua aturan ini — jadi dasar untuk langkah pembersihan berikutnya.

**3. Pembersihan data**
- `order_status` diseragamkan (lowercase, gabung variasi seperti cancel/canceled/batal/failed jadi satu kategori)
- `cancel_reason` yang kosong diisi `'Tidak diketahui'`
- `completed_time` yang kosong pada order completed diberi penanda `2100-01-01` sebagai flag, bukan tanggal asli

**4. Deteksi outlier**
`promo_discount` dicek pakai metode IQR. Ketemu dua hal janggal: ada nilai negatif (diskon minus, tidak masuk akal) dan nilai ekstrem sampai jutaan rupiah. Data outlier ini digabung dengan tabel merchant dan user supaya kelihatan pola-nya — apakah terkonsentrasi di kota, jenis kuliner, atau tipe user tertentu.

**5. Visualisasi**
Boxplot dan histogram untuk sebaran promo_discount, bar chart outlier per kota dan cuisine_type, distribusi status Grab Unlimited pada order bermasalah, histogram umur akun, heatmap missing value, dan distribusi order_status secara keseluruhan.

## Insight

- Nilai negatif dan ekstrem di `promo_discount` kemungkinan besar bukan variasi wajar, tapi kesalahan input atau bug sistem — perlu ada validasi di sisi input sebelum data ini dipercaya untuk perhitungan biaya promo.
- Kalau outlier promo terkonsentrasi di merchant atau user tertentu, ini pola yang lebih mengarah ke penyalahgunaan kode promo dibanding sekadar noise data.
- Missing `completed_time` pada order yang statusnya sudah completed menandakan ada celah di sistem pencatatan waktu, yang berpengaruh ke perhitungan SLA pengiriman.
- Alasan pembatalan yang paling sering muncul (misalnya "Resto Tutup") bisa jadi dasar untuk mengevaluasi ketersediaan merchant secara real-time.

## Tools

Python (pandas, numpy, matplotlib, seaborn), dijalankan di Jupyter Notebook.

## Cara Menjalankan

```bash
git clone [url-repo]
cd [nama-repo]
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## Struktur Folder

```
├── data/
│   ├── orders.csv
│   ├── merchant.csv
│   └── users.csv
├── notebooks/
│   └── analysis.ipynb
├── outputs/
│   └── outlier_promo_discount_report.csv
├── requirements.txt
└── README.md
```

## Catatan

Nilai `2100-01-01` di kolom `completed_time` bukan tanggal sebenarnya, melainkan penanda bahwa data pada baris tersebut tidak valid. Perlu difilter dulu kalau nanti dipakai untuk menghitung durasi pengiriman. Sebelum melakukan imputasi otomatis pada kolom manapun, sebaiknya dicek dulu konteksnya satu per satu — jangan langsung isi atau hapus tanpa tahu penyebabnya, supaya tidak kehilangan informasi yang sebenarnya penting.

---
[Nama] · Capstone Project Module 2
