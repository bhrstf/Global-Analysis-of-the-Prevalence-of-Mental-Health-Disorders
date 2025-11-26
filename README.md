# Global-Analysis-of-the-Prevalence-of-Mental-Health-Disorders
*Analisis Global tentang Prevalensi Gangguan Kesehatan Mental*

---

## Deskripsi Proyek

Proyek ini bertujuan untuk melakukan analisis komprehensif mengenai prevalensi gangguan kesehatan mental di berbagai negara secara global. Analisis ini sangat penting untuk memahami pola dan perkembangan kondisi kesehatan mental, yang pada akhirnya dapat membantu organisasi kesehatan dan pembuat kebijakan dalam merancang strategi intervensi dan kebijakan yang lebih efektif.

Menurut data dari Organisasi Kesehatan Dunia (WHO), pada tahun 2019, hampir satu miliar orang di dunia mengalami gangguan mental.

---

## Sumber Data

Dataset yang digunakan dalam analisis ini terdiri dari **501 baris** dan **11 kolom**.

| Kolom | Deskripsi |
| :--- | :--- |
| `Index` | Nomor urut data |
| `Entity` | Nama negara |
| `Code` | Kode negara |
| `Year` | Tahun data dicatat |
| `Schizophrenia (%)` | Persentase populasi yang mengalami skizofrenia |
| `Bipolar disorders (%)` | Persentase populasi yang mengalami gangguan bipolar |
| `Anxiety disorders (%)` | Persentase populasi yang mengalami gangguan kecemasan |
| `Drug use disorders (%)` | Persentase populasi yang mengalami gangguan penggunaan narkoba |
| `Depression (%)` | Persentase populasi yang mengalami depresi |
| `Alcohol use disorders (%)` | Persentase populasi yang mengalami gangguan penggunaan alkohol |

---

## Metodologi Analisis

Analisis data dilakukan menggunakan kombinasi teknik statistik dan visualisasi data, meliputi:

1.  **Analisis Deskriptif (Descriptive Analysis)**
2.  **Analisis Tren Waktu (Time Trend Analysis)**
3.  **Analisis Perbandingan Antar Negara (Cross-Country Comparison)**
4.  **Korelasi Antar Variabel (Variable Correlation)**

---

## Alat yang Digunakan

| Alat | Kegunaan Utama dalam Proyek | File Terkait |
| :--- | :--- | :--- |
| **MiniTab** | Digunakan untuk analisis statistik deskriptif, histogram, *boxplot*, *scatterplot*, *matrixplot*, *time series plot*, dan *pie chart*. | `proyek.mpx` (File proyek MiniTab) |
| **PowerBI** | Digunakan untuk visualisasi interaktif seperti *Map Visualization*, *Stacked Bar Chart*, *Pie Chart*, *Donut Chart*, dan *Card* untuk total kasus. | `proyek akhir.pbix` (File proyek PowerBI) |

---

## Temuan dan Hasil Kunci

* **Prevalensi Global Penyalahgunaan Zat:** Total kasus gangguan penggunaan **Alkohol** secara global diperkirakan mencapai **624 juta** orang, dan gangguan penggunaan **Narkoba** mencapai **407 juta** orang.
* **Penyakit Paling Dominan:** Dalam perbandingan antara Gangguan Kecemasan (*Anxiety*), Gangguan Bipolar (*Bipolar*), dan **Depresi** (*Depression*), Depresi memiliki prevalensi tertinggi di antara ketiganya di beberapa negara, terutama di Australia.
* **Tren Waktu:** Terdapat indikasi bahwa tingkat **Depresi** mengalami **peningkatan** dalam beberapa negara dan tahun, menunjukkan perlunya perhatian lebih.
* **Distribusi Geografis:** Analisis peta menunjukkan bahwa penyalahgunaan narkoba tersebar luas secara global, dengan prevalensi yang lebih tinggi di kawasan berisiko tinggi seperti **Australia** dan **Amerika Serikat**.
* **Analisis Deskriptif:** Di antara Depresi, Gangguan Kecemasan, dan Gangguan Penggunaan Narkoba, **Gangguan Kecemasan** (*Anxiety disorders*) memiliki nilai rata-rata (*mean*) persentase prevalensi tertinggi (4.57301%).
* **Korelasi:** Hasil analisis *scatterplot* dan *matrixplot* menunjukkan **tidak ada hubungan linier yang kuat** atau pola yang jelas antara Depresi dan Gangguan Kecemasan, maupun antara gangguan mental yang dianalisis secara umum.

---

