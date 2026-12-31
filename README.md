[analisis_penjualan_resto.sql.txt](https://github.com/user-attachments/files/37049047/analisis_penjualan_resto.sql.txt)
# SQL-Retaurant-Sales-Analysis.

<img width="960" height="504" alt="Screenshot 2026-12-31 172016" src="https://github.com/user-attachments/assets/63333945-bdcc-4f1b-8b9d-17aa7158f3c5" />
<img width="960" height="504" alt="Screenshot 2026-12-31 172746" src="https://github.com/user-attachments/assets/3a6d74e1-bcc3-408f-9b22-33a95d16831c" />
<img width="960" height="504" alt="Screenshot 2026-12-31 172959" src="https://github.com/user-attachments/assets/b48aa1a7-e539-47b1-af15-aaabad9c51be" />
<img width="960" height="504" alt="Screenshot 2026-12-31 175028" src="https://github.com/user-attachments/assets/a789b7e2-950a-4564-88a0-a0f3fef14d13" />

Mini-project analisis data penjualan restoran untuk mengevaluasi omzet, profit bersih, performa tiap kategori dan menu, serta mendeteksi menu yang belum terjual pada periode **1–5 Desember 2026**.
## Tools & Tech Stack
- **Database:** MySQL (phpMyAdmin / XAMPP)
- **SQL Concepts:** `INNER JOIN`, `LEFT JOIN`, `GROUP BY`, `ORDER BY`, `LIMIT`, `CASE WHEN`, Aggregate Functions (`COUNT`, `SUM`)

## Struktur Database
- **`penjualan_resto`**: data transaksi harian (`tanggal`, `menu`, `kategori`, `harga`, `qty`)
- **`info_menu`**: data master menu (`menu`, `modal`, `status_menu`)

## Ringkasan Hasil Analisis

### 1. Performa per Kategori
| Kategori | Total Transaksi | Total Porsi | Total Omzet | Total Profit |
| :--- | :---: | :---: | :---: | :---: |
| **Makanan** | 5 | 62 | Rp2.762.000 | Rp1.250.000 |
| **Minuman** | 3 | 62 | Rp940.000 | Rp610.000 |
| **Side Dish** | 2 | 25 | Rp494.000 | Rp297.000 |

### 2. Top 3 Menu Paling Cuan
| Menu | Kategori | Total Porsi | Total Profit | Badge |
| :--- | :--- | :---: | :---: | :--- |
| **Beef Bowl Reguler** | Makanan | 30 | Rp600.000 | Bintang Utama |
| **Chicken Teriyaki** | Makanan | 15 | Rp270.000 | Andalan |
| **Ocha Dingin** | Minuman | 30 | Rp240.000 | Andalan |

### 3. Menu Belum Terjual
- **Salmon Teriyaki** (Modal: Rp35.000 | Status: Aktif)
- **Takoyaki** (Modal: Rp13.000 | Status: Aktif)

## Key Business Insights & Rekomendasi
1. **Fokus Profit, Bukan Hanya Volume:** Meskipun total porsi `Makanan` dan `Minuman` sama (**62 porsi**), kategori **Makanan** menghasilkan profit lebih dari 2x lipat dibanding **Minuman** (**Rp1.250.000** vs **Rp610.000**).
2. **Menu Andalan:** **Beef Bowl Reguler** menjadi kontributor profit terbesar (**Rp600.000**) dan satu-satunya menu dengan predikat *Bintang Utama*.
3. **Evaluasi Menu Tidak Laku:** Terdapat **2 menu aktif** (**Salmon Teriyaki** dan **Takoyaki**) yang belum mencatat transaksi sama sekali.
4. **Rekomendasi Aksi:**
   - **Pertahankan** stok dan kualitas untuk *Beef Bowl Reguler* dan *Chicken Teriyaki*.
   - **Tingkatkan penjualan** (misal melalui bundling atau upselling) untuk menu bervolume tinggi seperti *Ocha Dingin* dan *Lemon Tea*.
   - **Promosi / Evaluasi** *Salmon Teriyaki* dan *Takoyaki* melalui diskon perkenalan atau peninjauan ulang posisi menu.

## Dokumentasi
Semua file query dapat dilihat pada [analisis_penjualan_resto.sql.txt](.analisis_penjualan_resto.sql.tstx)beserta screenshot hasil eksekusi query di phpMyAdmin yang tersimpan di repository ini.
