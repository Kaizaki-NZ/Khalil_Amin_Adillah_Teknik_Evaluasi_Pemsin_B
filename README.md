# Praktikum PM: Teknik Evaluasi Regresi dengan MAE, MSE, dan RMSE

**Nama:** Khalil Amin Adillah  
**NIM:** 202431059

Repositori ini berisi praktikum evaluasi model regresi. Model **Linear Regression** memprediksi penjualan berdasarkan promosi, lalu kesalahan prediksinya diukur dengan **MAE**, **MSE**, dan **RMSE** pada data latih dan data uji.

## Isi Repositori

| File | Deskripsi |
| --- | --- |
| `Teknik_Evaluasi.ipynb` | Notebook utama: pelatihan model, evaluasi, dan visualisasi error |
| `data-penjualan.xls` | Data promosi dan penjualan (15 baris, teks dengan pemisah `;`) |
| `images/` | Grafik keluaran notebook |
| `requirements.txt` | Daftar pustaka Python yang dibutuhkan |
| `.gitignore` | Mengabaikan `.ipynb_checkpoints/` dan virtual environment |

Meski berekstensi `.xls`, file data sebenarnya berformat teks, sehingga dibaca dengan `pd.read_csv(..., sep=";")`.

## Dataset

| Data | Jumlah | Keterangan |
| --- | --- | --- |
| Latih | 15 baris | Dari `data-penjualan.xls`, promosi 25 sampai 80 |
| Uji | 5 baris | Ditulis langsung di notebook, promosi 62 sampai 100 |

## Metode

1. **Memuat data** dengan `pandas`.
2. **Melatih model** `LinearRegression` dengan promosi sebagai fitur dan penjualan sebagai target.
3. **Mengevaluasi data latih** dengan tabel error per baris, lalu MAE, MSE, dan RMSE.
4. **Mengevaluasi data uji** dengan metrik yang sama.
5. **Memvisualisasikan** garis regresi dan error setiap titik.

### Metrik

| Metrik | Rumus | Arti |
| --- | --- | --- |
| MAE | rata-rata \|asli − prediksi\| | Rata-rata besar kesalahan, dalam satuan penjualan |
| MSE | rata-rata (asli − prediksi)² | Kesalahan besar diberi bobot lebih tinggi |
| RMSE | √MSE | Seperti MSE, tetapi kembali ke satuan penjualan |

Semakin kecil nilainya, semakin baik prediksinya.

## Hasil

Persamaan regresi yang diperoleh:

> penjualan = 66,99 + 1,42 × promosi

![Garis regresi pada data latih](images/regresi-data-latih.png)

| Metrik | Data latih | Data uji |
| --- | --- | --- |
| MAE | 2,46 | 4,55 |
| MSE | 9,26 | 27,97 |
| RMSE | 3,04 | 5,29 |

![Error pada data uji](images/error-data-uji.png)

Error data uji lebih besar daripada data latih. Kesalahan terbesar ada pada promosi 100 (asli 200, prediksi 208,96). Tiga dari lima titik uji (82, 90, dan 100) berada di luar rentang data latih, dan pada ketiganya prediksi model terlalu tinggi.

## Cara Menjalankan

```bash
git clone https://github.com/Kaizaki-NZ/Khalil_Amin_Adillah_Teknik_Evaluasi_Pemsin_B.git
cd Khalil_Amin_Adillah_Teknik_Evaluasi_Pemsin_B
pip install -r requirements.txt
jupyter notebook Teknik_Evaluasi.ipynb
```

Jalankan semua sel secara berurutan dari atas ke bawah.
