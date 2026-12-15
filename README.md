# Thread vs Process vs Async: Evaluasi Model Konkurensi Python pada Studi Kasus Log-Audit

Proyek UAS mata kuliah **Arsitektur Komputer dan Sistem Operasi** (Semester Gasal 2026/2027), Program Studi S1 Sains Data, Universitas Negeri Surabaya.

## Identitas pengembang

**Kelompok 4** · Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya · 2026

| No | Nama | NIM |
|---|---|---|
| 1 | Dinda Anastasia Simarmata | 26031554006 |
| 2 | Cinta Shafa Salsabila | 26031554068 |
| 3 | Muhammad Khasan Nasrullah | 26031554138 |

## Deskripsi proyek

Proyek ini membangun sistem kecil berbasis **thread, process, dan asyncio** di Python, lalu mengukur pengaruh tiap model konkurensi terhadap kecepatan pemrosesan data. Dua pekerjaan (workload) diuji dengan empat cara menjalankan, pada jumlah worker 1 sampai 64. Hasilnya diukur dengan waktu total, speedup, pemakaian CPU per core, memori puncak, dan context switch.

## Latar belakang

Layanan e-learning kampus menjalankan dua job malam: mengunduh ratusan file tugas dari server penyimpanan, dan mengolah ratusan gambar hasil pindaian lembar jawaban. Tim TI ingin tahu model konkurensi mana yang paling cepat untuk tiap job pada server 4 core.

| Workload | Pekerjaan | Jenis |
|---|---|---|
| W1 | Mengunduh file dari server HTTP lokal yang sengaja menunda respons | I/O-bound (banyak menunggu) |
| W2 | Mengolah gambar sintetis: grayscale, blur rata-rata 3x3, threshold, dengan loop Python murni (tanpa Pillow atau NumPy) | CPU-bound (banyak menghitung) |

## Tujuan proyek

1. Mengukur waktu, speedup, pemakaian CPU, memori, dan context switch setiap varian.
2. Menentukan model konkurensi yang paling sesuai untuk W1 dan W2.
3. Menjelaskan hasil dengan konsep sistem operasi (GIL, thread vs process, event loop) dan membandingkannya dengan hipotesis awal kelompok.

## Fitur program

- Server HTTP lokal dengan jeda respons acak.
- Empat varian:
  - **V1**: sekuensial (baseline)
  - **V2**: `ThreadPoolExecutor`
  - **V3**: `ProcessPoolExecutor` (metode start `spawn`, `chunksize = 1`)
  - **V4**: asyncio (`aiohttp` untuk W1; untuk W2 ada **V4a** coroutine biasa dan **V4b** `run_in_executor` ke process pool). Pada V4, jumlah worker adalah batas konkurensi lewat `asyncio.Semaphore`.
- Alat ukur dengan process pemantau terpisah untuk CPU per core dan memori puncak (disampel setiap 0,2 detik), serta context switch dari `getrusage()`.
- Eksperimen penuh 255 pengukuran (5 ulangan, urutan varian diacak, hasil divalidasi terhadap hash keluaran V1).
- Hipotesis awal yang dikunci dengan sidik (hash) dan waktu sebelum eksperimen dijalankan.
- Tiga grafik analisis: speedup, CPU per core, dan context switch.

## Teknologi yang digunakan

- Python 3.14.4 (minimal 3.12)
- `threading`, `multiprocessing`, `concurrent.futures`, `asyncio`
- `aiohttp`, `psutil`, `pandas`, `matplotlib`
- Jupyter Notebook (VS Code)
- WSL2 Ubuntu (Linux) di Windows

## Struktur repositori

```
.
├── Repositori Kode GitHub/
│   ├── Proyek_Arsitektur_Komputer_SO (1).ipynb      # notebook utama (eksperimen dan analisis)
│   ├── tugas.py                     # fungsi tugas W1 dan W2
│   ├── server_lokal.py              # server HTTP lokal
│   ├── pemantau_lokal.py            # process pemantau CPU dan memori
│   ├── hasil_mentah.csv             # seluruh hasil pengukuran
│   ├── hipotesis.json               # hipotesis awal yang terkunci
│   ├── konfig_kelompok.json         # konfigurasi dan spesifikasi mesin
│   ├── referensi_0a214dd1.json      # hash referensi (uji coba)
│   ├── referensi_1644f360.json      # hash referensi (final)
│   ├── grafik1_speedup.png
│   ├── grafik2_cpu_per_core.png
│   └── grafik3_context_switch.png
├── LAPORAN HASIL PROYEK AKHIR AKSO_Kelompok 4.pdf        # laporan akhir
└── README.md
```

## Persyaratan instalasi

- Linux (di Windows: WSL2 dengan Ubuntu). Notebook memakai modul `resource` yang hanya ada di Linux dan macOS.
- Python 3.12 atau lebih baru.
- Pustaka: `aiohttp`, `psutil`, `pandas`, `matplotlib`, `jupyter`, `ipykernel`.
- RAM yang cukup untuk sampai 64 process. Pada 64 worker, V3 memakai sekitar 2 GB memori puncak; eksperimen kami memakai 8,2 GB untuk WSL.

## Cara menjalankan program

1. Di Windows, pasang WSL2 Ubuntu: buka PowerShell sebagai Administrator, jalankan `wsl --install`, lalu restart.

2. Di terminal Ubuntu:

   ```bash
   sudo apt update
   sudo apt install -y python3 python3-pip python3-venv git
   git clone https://github.com/CintaShafa/Proyek-Akhir-Akso-Kelompok-4-2026E.git
   cd "Proyek-Akhir-Akso-Kelompok-4-2026E/Repositori Kode GitHub"
   python3 -m venv .venv
   source .venv/bin/activate
   pip install aiohttp psutil pandas matplotlib jupyter ipykernel
   ```

3. Buka folder itu di VS Code (`code .`), buka notebook, dan pilih kernel `.venv`.

4. Jalankan sel dari atas ke bawah. Untuk hasil akhir, pastikan `"mode_uji_cepat": False` di sel `KONFIG`. Eksperimen penuh berjalan sekitar 40 menit. Jangan memakai laptop untuk pekerjaan lain selama eksperimen dan tutup aplikasi lain. Disarankan memasang charger; eksperimen kami sendiri dijalankan dengan baterai (lihat bagian Spesifikasi mesin eksperimen).

### Uji coba cepat (untuk demo)

Untuk melihat program berjalan tanpa menunggu 45 menit, ubah `"mode_uji_cepat": True` di sel `KONFIG`, lalu kecilkan beban, misalnya `n_file` dan `n_gambar` menjadi 20, `sisi_gambar` menjadi 64, dan `ulangan` menjadi 1. Daftar worker tetap harus memuat 1, 2, 4, 8, 16.

> **Perhatian:** sel validasi menimpa `konfig_kelompok.json`. Jalankan uji coba di **salinan folder**, bukan di folder final. Baris hasil dari konfigurasi lain diabaikan oleh analisis, tetapi tetap ditambahkan ke `hasil_mentah.csv`.

### Konfigurasi yang dipakai

| Parameter | Nilai |
|---|---|
| Seed | 4417 (`4 * 1000 + 417`) |
| W1 | 300 file, jeda server 40 sampai 140 ms, ukuran file 20 sampai 90 KB |
| W2 | 400 gambar, sisi 160 piksel, ambang 120 |
| Worker | 1, 2, 4, 8, 16, 32, 64 |
| Ulangan | 5 |
| Metode start | `spawn` |
| ID konfigurasi final | `1644f360` |

Metode `forkserver` (default Linux sejak Python 3.14) sengaja tidak dipakai karena context switch milik worker-nya tidak bisa dihitung dengan alat ukur kami.

### Spesifikasi mesin eksperimen

Python 3.14.4 (GIL aktif) pada WSL2 Ubuntu, Intel Core Ultra 5 125H, 18 CPU logis, 14 core fisik menurut Task Manager Windows (psutil di WSL membaca 9), RAM WSL 8,2 GB. Eksperimen dijalankan dengan laptop memakai baterai (tanpa charger); mode daya, suhu, dan frekuensi CPU tidak dicatat, sehingga bisa memengaruhi waktu absolut dan variasi antarulangan. Server di studi kasus berinti 4, jadi perbandingan utama kami dilakukan pada **4 worker**. Hasil dengan worker lebih banyak dipakai untuk melihat perilaku pada mesin yang lebih besar.
## Dokumentasi program

- **Laporan lengkap**: `LAPORAN HASIL PROYEK AKHIR AKSO_Kelompok 4.pdf` (metodologi, hasil, dan jawaban enam pertanyaan studi kasus).
- **Grafik**: `grafik1_speedup.png`, `grafik2_cpu_per_core.png`, `grafik3_context_switch.png`.
- **Data**: `hasil_mentah.csv` berisi seluruh pengukuran. Analisis hanya memakai baris dengan ID konfigurasi final (`1644f360`); baris uji coba diabaikan.

## Ringkasan hasil

Speedup pada 4 worker (waktu V1 dibagi waktu varian; median 5 ulangan):

| Workload | V2 threading | V3 multiprocessing | V4 asyncio |
|---|---|---|---|
| W1 (unduh) | 3,98 | 3,88 | 3,98 |
| W2 (olah gambar) | 1,02 | 2,79 | 0,99 (V4a) dan 2,76 (V4b) |

Waktu V1: W1 sekitar 28,0 detik dan W2 sekitar 11,7 detik.

Speedup pada jumlah worker yang lebih besar:

| Workload dan varian | 16 worker | 64 worker |
|---|---|---|
| W1 V2 threading | 15,4 | 49,7 |
| W1 V3 multiprocessing | 12,7 | 14,6 |
| W1 V4 asyncio | 15,4 | 51,2 |
| W2 V3 multiprocessing | 4,41 | 3,11 |
| W2 V4b run_in_executor | 4,36 | 3,23 |

Temuan utama:

- **W1 (I/O-bound):** thread dan asyncio hampir sama sampai 64 worker, dan V4 sedikit lebih unggul pada 64 (0,547 detik berbanding 0,563 detik). V3 tertinggal karena biaya membuat process; pada 64 worker memorinya sekitar 1,96 GB (V2 dan V4 sekitar 210 MB) dan context switch nonvoluntary-nya melonjak.
- **W2 (CPU-bound):** V2 dan V4a tidak lebih cepat dari V1 karena GIL dan karena coroutine tidak pernah `await` saat menghitung. V3 dan V4b naik sampai sekitar 16 worker lalu turun ketika jumlah worker melewati jumlah core, karena process saling berebut CPU (context switch nonvoluntary dan memori ikut membengkak).
- **Hipotesis:** 7 dari 7 prediksi arah (lebih cepat, sama, atau lebih lambat) sesuai hasil. Angka speedup yang meleset paling jauh adalah W1 V3 (prediksi 3,0; hasil 3,88).
