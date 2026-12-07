# Text-Processing-Project 
---
Judul Penelitian: "Analisis Faktor Penurunan Rating Game Growtopia Berdasarkan Opini Pengguna di Google Play dan Youtube"

Author: "Dwi Ferianto Hamzah, Ivan Andika Setyawan, Arya Bintang Fauzildan, Naufal Shalih"

---
## Gambaran Umum Proyek
Proyek ini menelusuri faktor di balik penurunan rating game Growtopia melalui ulasan pengguna di Google Play dan komentar di YouTube. Data teks dikumpulkan dengan scraping, lalu dianalisis menggunakan Latent Dirichlet Allocation (LDA) untuk menemukan topik yang banyak dibicarakan. Analisis deret waktu digunakan untuk mengidentifikasi periode yang disoroti, yaitu Juli 2023.

## Alur Penelitian
| No. | Tahap            | Google Play                           | YouTube                   |
|:---:|:-----------------|:--------------------------------------|:--------------------------|
|  1  | Pengumpulan data | Scraping ulasan                       | Scraping komentar         |
|  2  | Pra-pemrosesan   | Text preprocessing                    | Text preprocessing        |
|  3  | Penyaringan      | Analisis deret waktu, filter rating 1 | Filter periode Juli 2023  |
|  4  | Pemodelan        | LDA (6 topik)                         | LDA                       |
|  5  | Visualisasi      | Visualisasi topik                     | Visualisasi topik         |
|  6  | Analisis         | Perbandingan kedua sumber             | Perbandingan kedua sumber |
|  7  | Hasil akhir      | Insight dan rekomendasi               | Insight dan rekomendasi   |

Hasil kedua sumber kemudian dianalisis dan dibandingkan untuk menyusun insight serta rekomendasi.

## Tujuan Penelitian
- Mengidentifikasi periode terjadinya penurunan rating Growtopia.
- Menemukan topik keluhan utama pengguna dengan pemodelan LDA.
- Membandingkan opini pengguna di Google Play dan YouTube.
- Menyusun rekomendasi perbaikan berdasarkan temuan analisis.

## Struktur Repository
```text
├── dataset/          # Data hasil scraping dan data hasil pra-pemrosesan
├── code/             # Notebook scraping, preprocessing, dan LDA
└── README.md
```

## Lisensi

Proyek ini dikembangkan untuk tujuan pendidikan dan penelitian.
