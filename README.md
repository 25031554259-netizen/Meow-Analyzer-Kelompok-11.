# Meow Analyzer — Kelompok 11

**Meow Analyzer: Implementasi Pengolahan Sinyal Digital untuk Analisis Karakteristik Suara Kucing Menggunakan Filtering, Fundamental Frequency (F0), FFT, dan MFCC.**

Repositori ini berisi notebook proyek akhir mata kuliah **Pengolahan Sinyal Digital (PSD)** Kelompok 11. Proyek ini mengolah audio kucing untuk menganalisis karakteristik sinyal berdasarkan tiga kelas suara, yaitu **Meowing**, **Purring**, dan **Growling**.

## Anggota Kelompok

1. Salsabila Dwi Mastora (25031554043)
2. Neysa Maldy Amantha (25031554078)
3. Degizza Tamaurel Ramaesya Putri (25031554259)

## Tujuan Proyek

Menerapkan teknik pengolahan sinyal digital untuk mengamati dan membandingkan karakteristik suara kucing melalui proses preprocessing, filtering, dan ekstraksi fitur domain waktu serta frekuensi.

## Tahapan Pengolahan

1. **Identifikasi dataset dan eksplorasi awal** — membaca file audio, mengelompokkan sampel berdasarkan kelas, dan memeriksa karakteristik awal audio.
2. **Preprocessing audio** — menyamakan sampling rate menjadi 22.050 Hz, mengubah audio menjadi mono, serta menyeragamkan durasi menjadi 5 detik.
3. **Filtering** — menerapkan Butterworth Band-Pass Filter dengan batas frekuensi 20–8.000 Hz.
4. **Analisis Fundamental Frequency (F0)** — menghitung dan merangkum karakteristik frekuensi fundamental.
5. **Analisis FFT** — mengamati spektrum frekuensi dan menghitung fitur seperti frekuensi dominan, amplitudo puncak, spectral centroid, spectral bandwidth, spectral rolloff, dan spectral flatness.
6. **Ekstraksi MFCC** — mengekstraksi 13 koefisien MFCC beserta nilai mean dan standar deviasinya.
7. **Analisis dan visualisasi** — menyajikan waveform, spektrum FFT, visualisasi MFCC, boxplot, serta heatmap fitur.
8. **Penggabungan hasil** — menggabungkan fitur F0, FFT, dan MFCC ke dalam tabel hasil analisis.

## Akses File Kode Project

Untuk membuka dan mengakses file kode/notebook project, silakan gunakan folder Google Drive berikut:

**[Buka File Kode Meow Analyzer — Google Drive](https://drive.google.com/drive/folders/1TFq7R6Yccq78W8PnjQsMXrW4GpG2Q9ul?usp=drive_link)**

Buka tautan tersebut, kemudian pilih file notebook project yang tersedia. Jika diminta izin akses, pastikan akun Google yang digunakan sudah memiliki akses ke folder tersebut. Agar anggota kelompok dan dosen dapat membukanya, atur akses folder Google Drive menjadi **Anyone with the link / Siapa saja yang memiliki link — Viewer** jika memang diizinkan.

Notebook juga disediakan di repositori ini dengan nama `Meow_Analyzer_Kelompok_11.ipynb`.

## Struktur Repositori

```text
Meow_Analyzer_Kelompok_11/
├── README.md
├── Meow_Analyzer_Kelompok_11.ipynb
└── .gitignore
```

Dataset audio tidak disertakan dalam repositori ini. Siapkan dataset secara terpisah mengikuti struktur folder berikut.

## Struktur Folder Dataset

Notebook saat ini menggunakan Google Drive dengan direktori utama:

`/content/drive/MyDrive/PROJECT SMT 3/PSD`

Di dalam direktori tersebut, letakkan folder audio dengan nama yang sesuai persis seperti yang digunakan pada notebook:

```text
PSD/
├── 01. Meowing /
│   ├── file_audio_1.wav
│   └── ...
├── 02. Purring/
│   ├── file_audio_1.wav
│   └── ...
└── 03. Growling/
    ├── file_audio_1.wav
    └── ...
```

**Catatan:** Pada notebook, nama folder kelas pertama ditulis `01. Meowing ` dengan satu spasi di akhir. Samakan nama folder tersebut persis, atau sesuaikan nama folder pada dictionary `kelas_audio` di notebook. Format audio yang dibaca: WAV, MP3, FLAC, OGG, dan M4A.

## Cara Menjalankan

1. Buka [folder Google Drive project](https://drive.google.com/drive/folders/1TFq7R6Yccq78W8PnjQsMXrW4GpG2Q9ul?usp=drive_link) atau unduh notebook dari repositori ini.
2. Buka [Google Colab](https://colab.research.google.com/).
3. Buka notebook dari Google Drive atau upload file `Meow_Analyzer_Kelompok_11.ipynb` ke Google Colab.
4. Siapkan dataset audio di Google Drive sesuai struktur folder di atas.
5. Pastikan direktori `BASE_DIR` pada notebook mengarah ke folder dataset yang benar.
6. Jalankan setiap cell secara berurutan dari bagian paling atas hingga selesai.
7. Hasil tabel dan dokumentasi analisis akan disimpan pada folder `Dokumentasi/Hasil_Analisis_MFCC` di dalam direktori dataset Google Drive.

## Library yang Digunakan

Notebook memasang `librosa` dan `soundfile` pada tahap awal. Library lain yang digunakan:

- NumPy
- Pandas
- Matplotlib
- SciPy
- Seaborn
- Scikit-learn
- IPython
- Google Colab Drive

## Teknologi dan Metode

- Python
- Google Colab
- Digital Signal Processing (DSP)
- Butterworth Band-Pass Filtering
- Fundamental Frequency (F0)
- Fast Fourier Transform (FFT)
- Mel-Frequency Cepstral Coefficients (MFCC)
- StandardScaler untuk standardisasi fitur pada visualisasi heatmap

## Catatan

- Notebook dirancang untuk dijalankan di **Google Colab** karena menggunakan `google.colab.drive` untuk mengakses dataset di Google Drive.
- Jalankan cell secara berurutan agar variabel dan hasil dari tahap sebelumnya tersedia.
- Hasil analisis bergantung pada file audio yang disediakan. Repositori ini tidak menyertakan dataset audio.
- Pastikan kapasitas penyimpanan Google Drive mencukupi untuk file audio dan hasil dokumentasi.

---
**Proyek Akhir Pengolahan Sinyal Digital — Kelompok 11**
