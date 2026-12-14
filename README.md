# Thread vs Process vs Async: Evaluasi Model Konkurensi Python pada Studi Kasus Log-Audit

Proyek UAS mata kuliah **Arsitektur Komputer dan Sistem Operasi** (Semester Gasal 2026/2027), Program Studi S1 Sains Data, Universitas Negeri Surabaya.

## Deskripsi proyek

Proyek ini membangun sistem kecil berbasis **thread, process, dan asyncio** di Python, lalu mengukur pengaruh tiap model konkurensi terhadap kecepatan pemrosesan data. Dua pekerjaan (workload) diuji dengan empat cara menjalankan, pada jumlah worker 1 sampai 64. Hasilnya diukur dengan waktu total, speedup, pemakaian CPU per core, memori puncak, dan context switch.

## Latar belakang

Layanan e-learning kampus menjalankan dua job malam: mengunduh ratusan file tugas dari server penyimpanan, dan mengolah ratusan gambar hasil pindaian lembar jawaban. Tim TI ingin tahu model konkurensi mana yang paling cepat untuk tiap job pada server 4 core.

| Workload | Pekerjaan | Jenis |
|---|---|---|
| W1 | Mengunduh file dari server HTTP lokal yang sengaja menunda respons | I/O-bound (banyak menunggu) |
| W2 | Mengolah gambar sintetis: grayscale, blur rata-rata 3x3, threshold, dengan loop Python murni | CPU-bound (banyak menghitung) |

## Tujuan proyek

1. Mengukur waktu, speedup, pemakaian CPU, memori, dan context switch setiap varian.
2. Menentukan model konkurensi yang paling sesuai untuk W1 dan W2.
3. Menjelaskan hasil dengan konsep sistem operasi (GIL, thread vs process, event loop) dan membandingkannya dengan hipotesis awal kelompok.

## Fitur program

- Server HTTP lokal dengan jeda respons acak.
- Empat varian: **V1** sekuensial, **V2** `ThreadPoolExecutor`, **V3** `ProcessPoolExecutor` (metode start `spawn`, `chunksize = 1`), **V4** asyncio (`aiohttp` untuk W1; untuk W2 ada V4a coroutine biasa dan V4b `run_in_executor` ke process pool).
- Alat ukur dengan process pemantau terpisah untuk CPU per core dan memori puncak.
- Eksperimen penuh 255 pengukuran (5 ulangan, urutan varian diacak, hasil divalidasi terhadap V1).
- Hipotesis awal yang dikunci dengan sidik (hash) dan waktu.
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
├── LAPORAN HASIL PROYEK AKHIR AKSO FIKS.pdf        # laporan akhir
└── README.md
```

## Persyaratan instalasi

- Linux (di Windows: WSL2 dengan Ubuntu). Notebook memakai modul `resource` yang hanya ada di Linux dan macOS.
- Python 3.12 atau lebih baru.
- Pustaka: `aiohttp`, `psutil`, `pandas`, `matplotlib`, `jupyter`, `ipykernel`.
- RAM yang cukup untuk sampai 64 process (eksperimen kami memakai 8,2 GB untuk WSL).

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
4. Jalankan sel dari atas ke bawah. Untuk hasil akhir, pastikan `"mode_uji_cepat": False` di sel `KONFIG`. Eksperimen penuh berjalan sekitar 41 menit. Jangan memakai laptop untuk pekerjaan lain selama eksperimen, colok charger, dan tutup aplikasi lain.

Konfigurasi yang kami pakai: seed 4417; W1 300 file, jeda 40 sampai 140 ms; W2 400 gambar, sisi 160 piksel, ambang 120; worker 1, 2, 4, 8, 16, 32, 64; 5 ulangan; metode start `spawn`.

## Dokumentasi program

- **Laporan lengkap**: `LAPORAN HASIL PROYEK AKHIR AKSO FIKS.pdf` (metodologi, hasil, dan jawaban enam pertanyaan studi kasus).
- **Grafik**: `grafik1_speedup.png`, `grafik2_cpu_per_core.png`, `grafik3_context_switch.png`.
- **Data**: `hasil_mentah.csv` berisi seluruh pengukuran. Analisis hanya memakai baris dengan ID konfigurasi final; baris uji coba diabaikan.

Ringkasan speedup pada 4 worker (waktu V1 dibagi waktu varian):

| Workload | V2 threading | V3 multiprocessing | V4 asyncio |
|---|---|---|---|
| W1 (unduh) | 3,98 | 3,88 | 3,98 |
| W2 (olah gambar) | 1,02 | 2,79 | 0,99 (V4a) dan 2,76 (V4b) |

## Identitas pengembang

**Kelompok 4** · Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya · 2026

| No | Nama | NIM |
|---|---|---|
| 1 | Dinda Anastasia Simarmata | 26031554006 |
| 2 | Cinta Shafa Salsabila | 26031554068 |
| 3 | Muhammad Khasan Nasrullah | 26031554138 |
