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

Notebook juga disediakan di repositori ini dengan nama `Meow_Analyzer_Kelompok_11.ipynb`.

## Struktur Repositori

```text
Meow_Analyzer_Kelompok_11/
├── README.md
├── Meow_Analyzer_Kelompok_11.ipynb
└── .gitignore
```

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
---
**Proyek Akhir Pengolahan Sinyal Digital — Kelompok 11**
