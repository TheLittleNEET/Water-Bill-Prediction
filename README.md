**Indonesia** | [English](README.en.md)

# Water-Bill-Prediction

Prediksi volume pemakaian air dan estimasi tagihan PDAM menggunakan **Regresi Linear Multivariat**, lalu dijalankan secara offline di **ESP32** (Edge AI / TinyML) sebagai *early warning system* pemborosan air.

Proyek mata kuliah Pattern Recognition (CCE60314), Program Studi Teknik Komputer, Fakultas Ilmu Komputer, Universitas Brawijaya, 2026.

## Author

- Irham Dzaki Alfaruq / 235150307111025

Dosen pengampu: Rekyan Regasari Mardi Putri, S.T., M.T., Ph.D

## Latar Belakang

Konsumsi air domestik yang tidak terkontrol dapat membengkakkan tagihan bulanan PDAM, sehingga dibutuhkan deteksi dini. Regresi linear dipilih karena:

- Targetnya kontinu (volume air dalam m³).
- Hubungan antara fitur dan target bersifat linier-progresif.
- Mudah diinterpretasikan (bobot koefisien jelas).
- Komputasinya ringan, cocok untuk mikrokontroler.

## Dataset

Dataset **disimulasikan** di dalam notebook (`np.random.seed(42)`), bukan data pelanggan PDAM asli. Notebook menghasilkan file `data_tagihan_air_natural.csv`.

| Item | Keterangan |
| --- | --- |
| Ukuran | 1.200 baris (100 rumah × 12 bulan) |
| Target | `Volume_m3` |
| Fitur input | `Musim`, `Jml_Anggota`, `Jml_Keran`, `Ada_Taman`, `Ada_Toko` |
| Fitur dibuang | `No_Rumah`, `Bulan` (tidak berpengaruh kausal langsung terhadap volume dan bukan input numerik/biner) |

Encoding fitur:

| Fitur | Nilai |
| --- | --- |
| `Musim` | 0 = Hujan (Jan–Mar, Okt–Des), 1 = Kemarau (Apr–Sep) |
| `Jml_Anggota` | 2–6 orang |
| `Jml_Keran` | jumlah anggota + 1 sampai 3 keran |
| `Ada_Taman` | 0 = Tidak, 1 = Ya (kemungkinan 30%) |
| `Ada_Toko` | 0 = Tidak, 1 = Ya (kemungkinan 15%) |

Dalam simulasi, rumah dengan taman mendapat tambahan sekitar 6 m³, rumah dengan toko sekitar 10 m³, ditambah musim kemarau dan *noise* acak (-3 s/d 3 m³). Volume minimal dibatasi 2 m³.

## Alur Kerja

```mermaid
flowchart LR
    A[Generate dataset] --> B[Split 80/20]
    B --> C[StandardScaler]
    C --> D[Latih Linear Regression]
    D --> E[Evaluasi R2, MAE, RMSE]
    B --> F[Latih ulang tanpa scaling]
    F --> G[Konversi dengan m2cgen]
    G --> H[model_regresi.h]
    H --> I[ESP32: pattern.ino]
```

1. Pembagian data 80% latih dan 20% uji (`random_state=42`).
2. Model dievaluasi menggunakan data yang di-*scale* dengan `StandardScaler`.
3. Untuk ESP32, model **dilatih ulang tanpa scaling** sehingga data mentah bisa langsung diproses tanpa rumus transformasi tambahan. Akurasi tetap sama (R² 83,08%).
4. Model diekspor ke C++ memakai pustaka `m2cgen` menjadi `model_regresi.h` (sekitar 807 byte).

## Hasil Evaluasi

| Metrik | Nilai |
| --- | --- |
| R-Squared | 83,08% |
| MAE | 3,44 m³ |
| RMSE | 4,26 m³ |

Grafik aktual vs prediksi menunjukkan titik data merapat ke garis ideal, dan distribusi residual berbentuk lonceng simetris di sekitar 0.

> Evaluasi ini dilakukan pada data simulasi. Performa pada data pelanggan nyata belum diuji.

## Formula Model

```
Volume (m³) = -0,66
            + 3,35 × Musim
            + 5,28 × Jml_Anggota
            + 0,22 × Jml_Keran
            + 5,82 × Ada_Taman
            + 10,59 × Ada_Toko
```

Pengaruh terbesar: **Toko** (+10,59), **Taman** (+5,82), dan **Jumlah anggota keluarga** (+5,28).

## Implementasi di ESP32

`pattern/pattern.ino` memanggil fungsi `score()` dari `model_regresi.h`, lalu menghitung tagihan:

```
Tagihan = (Volume × Rp 4.500) + Rp 20.000
```

Tarif per m³ (Rp 4.500) dan beban tetap (Rp 20.000) adalah nilai statis di kode dan dapat diubah di `pattern.ino`.

Urutan array input harus persis seperti ini:

```cpp
double input[5] = {Musim, Jml_Anggota, Jml_Keran, Ada_Taman, Ada_Toko};
double volume = score(input);
```

### Contoh Hasil (Serial Monitor, 115200 baud)

| Rumah | Profil | Input | Volume | Tagihan |
| --- | --- | --- | --- | --- |
| A | Kemarau, 4 orang, 5 keran, ada taman | `{1, 4, 5, 1, 0}` | 30,78 m³ | Rp 158.505,60 |
| B | Hujan, 2 orang, 3 keran, rumah standar | `{0, 2, 3, 0, 0}` | 10,59 m³ | Rp 67.632,80 |

## Struktur Repositori

```
.
├── realpattern.ipynb          # Notebook: dataset, pelatihan, evaluasi, ekspor model
├── pattern/
│   ├── pattern.ino            # Program ESP32
│   └── model_regresi.h        # Model hasil konversi m2cgen
├── README.md                  # Dokumentasi (Indonesia)
└── README.en.md               # Dokumentasi (English)
```

## Cara Menjalankan

### 1. Latih dan ekspor model (opsional)

```bash
pip install numpy pandas matplotlib seaborn scikit-learn m2cgen jupyter
jupyter notebook realpattern.ipynb
```

Jalankan semua sel. Notebook akan menghasilkan `data_tagihan_air_natural.csv` dan `model_regresi.h`. Salin `model_regresi.h` ke folder `pattern/` bila ingin memakai model hasil latih ulang.

### 2. Jalankan di ESP32

1. Pasang Arduino IDE dan dukungan board ESP32.
2. Buka `pattern/pattern.ino` (pastikan `model_regresi.h` berada di folder yang sama).
3. Pilih board ESP32 dan port, lalu klik **Upload**.
4. Buka Serial Monitor dengan baud rate **115200** untuk melihat hasil prediksi.

Untuk mencoba kasus lain, ubah array `rumah_A` atau `rumah_B` di `pattern.ino`.

## Demo
https://youtu.be/AxyXa5LsmZ4

## Catatan

- Data bersifat simulasi, sehingga koefisien model mencerminkan aturan yang dipakai saat membuat dataset, bukan pola pemakaian air nyata.
- Tarif Rp 4.500/m³ dan beban tetap Rp 20.000 hanyalah contoh, bukan tarif PDAM resmi.
- Model linear tidak membatasi hasil prediksi, jadi nilai di luar rentang data latih sebaiknya diperlakukan dengan hati-hati.
