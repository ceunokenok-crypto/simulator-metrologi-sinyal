<div align="center">

# 🌊 Metrologi Sinyal
### Simulasi Gelombang Kompleks & Ketidakpastian Pengukuran

Simulator interaktif berbasis web untuk melihat bagaimana **derau**, **harmonik**, dan **batas akurasi alat ukur** memengaruhi nilai tegangan efektif ($V_{rms}$) beserta ketidakpastiannya, mengikuti pedoman **ISO-GUM**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Tanpa instalasi](https://img.shields.io/badge/instalasi-tidak_diperlukan-2ea44f)
![Mata Kuliah](https://img.shields.io/badge/Fisika_Komputasi-UPI-blue)

**[▶ Coba Demo Langsung](https://USERNAME.github.io/NAMA-REPO/)** &nbsp;·&nbsp; **[📄 Baca Artikel Ilmiah](docs/Artikel_Metrologi_Sinyal.pdf)**

</div>

---

## 📌 Tentang Proyek

Sinyal tegangan di dunia nyata jarang berupa satu gelombang sinus yang bersih. Biasanya ia merupakan campuran gelombang utama, harmonik, dan derau acak. Karena itu, melaporkan satu angka hasil ukur saja belum cukup: hasil ukur perlu disertai **rentang ketidakpastian** (ISO-GUM, JCGM 100:2008).

Proyek ini membangun simulator yang berjalan **langsung di peramban (client-side)**, tanpa server dan tanpa instalasi. Pengguna dapat menggeser parameter sinyal lalu melihat langsung perubahan:

- bentuk gelombang di kawasan waktu,
- nilai $V_{rms}$ hasil hitung dibanding nilai ideal,
- komponen ketidakpastian Tipe A dan Tipe B,
- rentang ketidakpastian diperluas $U$ ($k=2$).

Proyek ini dikerjakan untuk mata kuliah **Fisika Komputasi**, Program Studi Fisika, FPMIPA, Universitas Pendidikan Indonesia.

## 🖼️ Tampilan

<table>
  <tr>
    <td align="center"><img src="docs/img/acuan-default.jpg" alt="Acuan default"><br><sub><b>Acuan Default</b></sub></td>
    <td align="center"><img src="docs/img/sensor-industri.jpg" alt="Sensor industri"><br><sub><b>Kasus 1 · Sensor Industri</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/img/harmonik-listrik.jpg" alt="Harmonik listrik"><br><sub><b>Kasus 2 · Jaringan Listrik (Harmonik)</b></sub></td>
    <td align="center"><img src="docs/img/telekomunikasi-rf.jpg" alt="Telekomunikasi RF"><br><sub><b>Kasus 3 · Telekomunikasi RF (Derau Tinggi)</b></sub></td>
  </tr>
</table>

## ✨ Fitur

| Menu | Isi |
|---|---|
| **Project** | Identitas proyek dan anggota kelompok |
| **Landasan Teori** | Dasar pengukuran, peran nilai pembanding, peran $\sigma$ dan $u_c$, serta acuan penilaian aman vs. tidak aman |
| **Permasalahan Matematis** | Diagram persamaan dan perambatan ketidakpastian |
| **Studi Kasus & Penerapan** | Tiga eksperimen lengkap dengan cerita pengukuran, penyelesaian manual, status aman/tidak aman, dan tombol **Muat ke Simulasi** |
| **Fitur Simulasi & Interaktif** | Slider $A_1, f_1, A_2, f_2, \varphi, \sigma$, pilihan $f_s$ dan $N$, tombol reset, ringkasan hasil ukur, dan tiga grafik |

Grafik pada menu simulasi: **gelombang kawasan waktu** (80 sampel awal), **spektrum frekuensi**, dan **sebaran probabilitas $V_{rms}$**.

## 🚀 Cara Menjalankan

**Opsi 1: lewat demo online.** Buka tautan demo di bagian atas halaman ini.

**Opsi 2: jalankan di komputer sendiri.**

```bash
git clone https://github.com/USERNAME/NAMA-REPO.git
cd NAMA-REPO
# buka index.html dengan peramban (klik dua kali, atau):
#   Windows: start index.html
#   macOS  : open index.html
#   Linux  : xdg-open index.html
```

> **Catatan:** Tailwind CSS, Chart.js, dan Google Fonts dimuat lewat CDN, jadi perlu koneksi internet saat membuka halaman.

## 🧮 Model Matematis

**Sinyal diskrit** (dua sinusoida + derau Gaussian):

$$x[n]=A_1\sin\left(2\pi f_1\frac{n}{f_s}\right)+A_2\sin\left(2\pi f_2\frac{n}{f_s}+\varphi\right)+w[n]$$

Derau $w[n]\sim\mathcal{N}(0,\sigma^2)$ dibangkitkan dengan transformasi **Box–Muller**:

$$w[n]=\sigma\sqrt{-2\ln u_1}\,\cos(2\pi u_2)$$

**Tegangan efektif dan nilai acuan:**

$$V_{rms}=\sqrt{\frac{1}{N}\sum_{n=0}^{N-1}x[n]^2}\qquad V_{ideal}=\sqrt{\frac{A_1^2+A_2^2}{2}}\qquad V_{teori}=\sqrt{V_{ideal}^2+\sigma^2}$$

**Ketidakpastian ISO-GUM:**

| Komponen | Rumus |
|---|---|
| Tipe A (derau acak) | $u_A=\dfrac{\sigma}{\sqrt{N}}$ |
| Tipe B, resolusi ($\delta=0{,}001$ V) | $u_{res}=\dfrac{\delta}{2\sqrt{3}}\approx 0{,}00029$ V |
| Tipe B, akurasi kalibrasi | $u_{akr}=\dfrac{0{,}005\,V_{rms}}{\sqrt{3}}$ |
| Gabungan | $u_c=\sqrt{u_A^2+u_{res}^2+u_{akr}^2}$ |
| Diperluas ($k=2$, ±95%) | $U=k\,u_c=2u_c$ |

Syarat pencuplikan Nyquist: $f_s>2f_{maks}$.

## 📊 Hasil Pengujian

Seluruh angka di bawah berasal dari laporan proyek (Bab IV).

### 1. Akurasi dan konvergensi

Konfigurasi acuan: $A_1=1{,}00$ V, $A_2=0{,}50$ V, $\sigma=0{,}05$ V, sehingga $V_{ideal}=0{,}79057$ V dan $V_{teori}=0{,}79215$ V.

| $N$ | $V_{rms}$ simulasi (V) | Galat relatif vs $V_{teori}$ | $u_A$ (V) |
|---:|---:|---:|---:|
| 100 | 0,79642 | 0,539 % | 0,00500 |
| 500 | 0,79361 | 0,184 % | 0,00224 |
| 1.000 | 0,79289 | 0,093 % | 0,00158 |
| 2.000 (acuan) | 0,79211 | 0,005 % | 0,00112 |
| 4.000 | 0,79218 | 0,004 % | 0,00079 |
| 10.000 | 0,79214 | 0,001 % | 0,00050 |

Menaikkan $N$ sebanyak 100× (100 → 10.000) menurunkan $u_A$ tepat 10×, sesuai laju $1/\sqrt{N}$.

<p align="center"><img src="docs/img/grafik-konvergensi.png" width="420" alt="Grafik konvergensi"></p>

### 2. Tiga skenario terapan

| Skenario | $V_{ideal}$ (V) | $V_{rms}$ (V) | $u_A$ (V) | $u_{akr}$ (V) | $u_c$ (V) | $U$ ($k=2$) | Penilaian |
|---|---:|---:|---:|---:|---:|---:|---|
| Acuan Default | 0,7906 | 0,7921 | 0,00112 | 0,00229 | 0,00256 | ±0,0051 V | Terkendali (0,64 %) |
| Kasus 1: Sensor Industri | 1,0701 | 1,0702 | 0,00063 | 0,00309 | 0,00317 | ±0,0063 V | Relatif aman (0,59 %) |
| Kasus 2: Jaringan Listrik | 1,5811 | 1,5832 | 0,00179 | 0,00457 | 0,00492 | ±0,0098 V | Waspada harmonik 150 Hz |
| Kasus 3: Telekomunikasi RF | 0,6325 | 0,6576 | 0,00360 | 0,00190 | 0,00408 | ±0,0082 V | Presisi rendah (1,25 %) |

**Cara membacanya:**

- **Derau rendah (Kasus 1)** → ketidakpastian dibatasi oleh akurasi alat ($u_{akr} > u_A$).
- **Derau tinggi (Kasus 3)** → fluktuasi acak mendominasi ($u_A > u_{akr}$); solusinya menambah $N$ atau menyaring sinyal.
- **Harmonik (Kasus 2)** → harmonik ke-3 pada 150 Hz menaikkan $V_{rms}$ dari 1,4142 V (fundamental murni) menjadi 1,5832 V.
- **Derau selalu menggeser $V_{rms}$ naik**, sesuai prinsip penjumlahan daya tak berkorelasi (Parseval): $V_{rms}^2\approx V_{ideal}^2+\sigma^2$.

### 3. Biaya komputasi

Loop perhitungan berskala linear, $O(N)$.

| $N$ | Hitung sinyal & RMS (ms) | Gambar grafik (ms) | Total (ms) | Per sampel (ns) |
|---:|---:|---:|---:|---:|
| 1.000 | 0,14 | 4,82 | 4,96 | 140 |
| 2.000 | 0,27 | 4,95 | 5,22 | 135 |
| 2.500 | 0,33 | 5,01 | 5,34 | 132 |
| 4.000 | 0,52 | 5,12 | 5,64 | 130 |
| 10.000 | 1,29 | 5,30 | 6,59 | 129 |
| 50.000 | 6,41 | 5,68 | 12,09 | 128 |

Pada $N$ standar simulator (1.000–4.000), perhitungan inti hanya 0,14–0,52 ms. Waktu terbesar terpakai untuk **menggambar grafik** (4,82–5,12 ms).

Pemantauan Manajer Tugas (Windows): menjalankan simulasi di **Microsoft Edge** memakai sekitar **389,0 MB** RAM, sedangkan **Visual Studio Code** memakai **886,4–1.570,5 MB**.

<p align="center"><img src="docs/img/grafik-waktu-eksekusi.png" width="420" alt="Grafik waktu eksekusi"></p>

## 🔬 Catatan Teknis

Agar tidak menimbulkan salah paham saat membaca kode `index.html`:

- **Spektrum frekuensi** digambar sebagai spektrum garis: amplitudo $A_1$ di $f_1$ dan $A_2$ di $f_2$ di atas dasar yang datar. Panel ini tidak menghitung transformasi Fourier dari sinyal yang dibangkitkan.
- **Sebaran probabilitas** digambar sebagai kurva Gaussian dengan rata-rata $V_{rms}$ dan simpangan baku $u_c$ (sesuai keterangan pada antarmuka: *Mean ≈ Vrms · Std ≈ uc*). Panel ini tidak mengulang pembangkitan sinyal sebanyak $M$ kali.
- **Grafik kawasan waktu** hanya menampilkan 80 sampel pertama, sedangkan $V_{rms}$ dihitung dari seluruh $N$ sampel.
- Nilai $V_{rms}$ berubah sedikit setiap kali simulasi dijalankan karena derau dibangkitkan secara acak.

## 🧭 Pengembangan Lanjutan

- Menambahkan fitur *windowing* (jendela Hanning atau Hamming) pada modul spektrum untuk menekan kebocoran spektral (*spectral leakage*) bila frekuensi komponen sinyal bukan kelipatan bulat dari resolusi frekuensi $\Delta f=f_s/N$.

## 📁 Struktur Repositori

```
.
├── index.html                  # Simulator (satu berkas, HTML + CSS + JavaScript)
├── README.md
└── docs/
    ├── Artikel_Metrologi_Sinyal.pdf
    └── img/                    # Tangkapan layar dan grafik hasil
```

## 👥 Tim Pengembang

**Kelompok 7 · Fisika Komputasi · Program Studi Fisika · FPMIPA UPI · 2026**

| No | Nama | NIM |
|:-:|---|---|
| 1 | Abel Indra Kusumah | 2415386 |
| 2 | Muhammad Alfaris | 2403586 |
| 3 | Muhammad Ilham Nur Hakim | 2404251 |

## 📚 Referensi

1. BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP, & OIML. (2008). *Evaluation of Measurement Data — Guide to the Expression of Uncertainty in Measurement* (JCGM 100:2008 / ISO-GUM). Joint Committee for Guides in Metrology.
2. BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP, & OIML. (2008). *Evaluation of Measurement Data — Supplement 1 to the "Guide to the Expression of Uncertainty in Measurement" — Propagation of Distributions Using a Monte Carlo Method* (JCGM 101:2008).
3. Box, G. E. P., & Muller, M. E. (1958). A Note on the Generation of Random Normal Deviates. *The Annals of Mathematical Statistics*, 29(2), 610–611.
4. Ferrero, A., & Salicone, S. (2006). Measurement Uncertainty. *IEEE Instrumentation & Measurement Magazine*, 9(3), 44–51.
5. Oppenheim, A. V., & Schafer, R. W. (2010). *Discrete-Time Signal Processing* (3rd ed.). Pearson Higher Education.
6. Proakis, J. G., & Manolakis, D. G. (2007). *Digital Signal Processing: Principles, Algorithms, and Applications* (4th ed.). Prentice Hall.

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE). Silakan gunakan dan kembangkan untuk keperluan belajar maupun pengajaran dengan mencantumkan sumber.
