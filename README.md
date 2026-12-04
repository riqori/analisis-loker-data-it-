# Analisis Pola Kombinasi Hard Skills dan Pengembangan Sistem Rekomendasi serta Chatbot Pencarian Lowongan Kerja Bidang Data dan IT Berbasis Data Mining dan NLP

Repositori ini memuat kode sumber, dataset hasil pemrosesan, serta dokumentasi penelitian yang disusun sebagai Project mata kuliah **Data Mining** pada **Program Studi S-1 Statistika, Jurusan Matematika, Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA), Universitas Riau** (Tahun Akademik 2026/2027).

Penelitian ini mengintegrasikan teknik *web scraping*, *Association Rule Mining* (algoritma Apriori), *word embedding* (FastText), dan *Natural Language Processing* (Sentence-BERT multilingual) untuk memetakan pola kebutuhan *hard skills* serta membangun sistem rekomendasi posisi pekerjaan dan *chatbot* pencarian lowongan kerja lintas bahasa.

---

## Rumusan Masalah

1. **Pola Kombinasi Keahlian (RM 1):** Kombinasi keahlian teknis (*hard skills*) dan *tools* apa saja yang memiliki tingkat asosiasi paling kuat ($\text{Lift} > 1,5$ dan $\text{Confidence} > 70\%$) pada lowongan kerja bidang Data dan Komputasi?
2. **Komparasi Jenjang Pengalaman (RM 2):** Bagaimana perbedaan pola kombinasi *skill* wajib yang disyaratkan pada lowongan tingkat *Entry-Level* dibandingkan dengan tingkat *Senior-Level*?
3. **Sistem Rekomendasi Posisi Pekerjaan (RM 3):** Posisi pekerjaan apa saja yang paling sesuai berdasarkan daftar *hard skills* yang dimiliki pencari kerja?
4. **Chatbot Pencarian Lowongan Multilingual (RM 4):** Bagaimana merancang sistem *chatbot* pencarian lowongan kerja berbasis NLP yang mampu memahami pertanyaan pencari kerja dalam berbagai bahasa (*multilingual*) serta menyajikan informasi lowongan secara relevan beserta tautan lamarannya?

---

## Data Penelitian dan Prapemrosesan

Data dikumpulkan melalui *web scraping* dan pemanggilan API publik dari enam portal rekrutmen global dan lokal:
* **Platform Global:** Jobicy, We Work Remotely (WWR), Greenhouse, The Muse, dan Arbeitnow.
* **Platform Lokal:** KitaLulus.

Tahapan pengolahan data meliputi:
1. **Integrasi dan Standardisasi:** Sebanyak 1.459 baris data mentah diselaraskan ke dalam sembilan atribut utama (`id_url`, `judul_pekerjaan`, `nama_perusahaan`, `sumber_platform`, `lokasi`, `is_remote`, `tingkat_pengalaman`, `skill_tags_clean`, dan `deskripsi_pekerjaan`), menghasilkan 1.104 lowongan unik setelah penggabungan lintas sumber.
2. **Pembersihan dan Kanonikalisasi:** Penghapusan *soft skills*, istilah administratif HR, artefak HTML/CSS, penyeragaman istilah dwibahasa (*alias mapping*), perlindungan token teknis spesifik (`C++`, `C#`, `Node.js`, `R`), serta eliminasi 244 baris tanpa atribut keahlian teknis.
3. **Dataset Induk Valid:** Diperoleh **860 lowongan kerja valid** ($N = 860$) dengan **2.189 *hard skills* unik** (rata-rata 7,53 keahlian per lowongan).

---

## Ringkasan Metodologi dan Hasil Evaluasi

### 1. Pola Keterkaitan Hard Skills Umum — Algoritma Apriori (RM 1)
Pemodelan pada seluruh transaksi ($N = 860$) menggunakan parameter `min_support = 0,02`, `min_confidence = 0,70`, `min_lift = 1,5`, dan `max_len = 3` (dengan *rule pruning* aktif) menghasilkan 334 *frequent itemsets* dan **77 aturan asosiasi non-redundan**. Secara individual, **Python (33,14%)** dan **SQL (20,70%)** memiliki frekuensi kemunculan tertinggi, sedangkan nilai *lift* tertinggi terbentuk pada klaster teknologi berikut:

| Klaster Teknologi | Contoh Aturan Asosiasi | Support | Confidence | Lift |
| :--- | :--- | :---: | :---: | :---: |
| **Deep Learning** | `TensorFlow` $\rightarrow$ `PyTorch` | 0,0209 | 0,9474 | 26,28 |
| **Multi-Database** | `PHP, PostgreSQL` $\rightarrow$ `MySQL` | 0,0221 | 0,9500 | 11,04 |
| **Deep Learning & ML** | `PyTorch` $\rightarrow$ `Machine Learning, Python` | 0,0256 | 0,7097 | 9,39 |
| **Multi-Cloud & Container** | `AWS, Azure` $\rightarrow$ `GCP` | 0,0640 | 0,8088 | 7,82 |

### 2. Perbandingan Pola Keahlian Entry-Level dan Senior-Level (RM 2)
Segmentasi transaksi menggunakan parameter `min_support = 0,04`, `min_confidence = 0,50`, `min_lift = 1,5`, dan `max_len = 3` menunjukkan perbedaan domain kompetensi antara jenjang pemula dan senior:

| Indikator Perbandingan | Entry-Level ($N = 106$) | Senior-Level ($N = 354$) |
| :--- | :--- | :--- |
| **Jumlah Aturan Non-Redundan** | 46 aturan | 77 aturan |
| **Dominasi Domain** | 54,3% Pengembangan Web & Backend | 63,6% Cloud, Kontainer & Infrastruktur |
| **Keahlian Utama** | `PHP`, `MySQL`, `Vue.js`, `React` | `AWS`, `Azure`, `GCP`, `Docker`, `Kubernetes`, `Terraform` |
| **Pasangan Ekosistem SQL** | Perangkat BI (`Tableau`, `Power BI`) | Ekosistem Data Engineering (`Databricks`, `Apache Airflow`, `dbt`) |

### 3. Sistem Rekomendasi Posisi Pekerjaan (RM 3)
Sistem dibangun menggunakan pendekatan *hybrid* yang dilengkapi penyaringan *soft skill*, penerjemahan istilah dwibahasa, dan koreksi ejaan (*typo*) berbasis **RapidFuzz** terhadap kamus baku 2.052 *hard skills*:
* **Jalur Semantik (Bobot 0,70):** Model **FastText Skip-Gram** (100 dimensi, `window = 5`, `epochs = 25`) yang diboboti menggunakan **Sublinear TF-IDF** pada 7.900 token kosakata.
* **Jalur Eksak (Bobot 0,30):** Kombinasi metrik **Jaccard Similarity** dan **Coverage**.
* **Hasil Validasi & Pengujian:** Konfigurasi bobot `0,70 : 0,30` mencapai **Precision Top-5 sebesar 85,0%**, **rata-rata Coverage 85,50%**, dan **rata-rata Skor Top-5 sebesar 0,7730**. Pengujian pada lima profil bidang kerja menghasilkan rekomendasi posisi yang relevan dengan rentang skor **0,6835 hingga 0,8148**.

### 4. Chatbot Pencarian Lowongan Kerja Multilingual (RM 4)
Arsitektur **Hybrid Retrieval** diterapkan pada tujuh variabel lowongan terbobot dan **3.430 potongan deskripsi (*chunks*)** berukuran 180 kata per potongan:
* **Pencarian Leksikal (35%):** Pembobotan TF-IDF (`ngram_range = (1, 2)`, `sublinear_tf = True`).
* **Pencarian Semantik (65%):** Model Sentence-BERT multilingual (`paraphrase-multilingual-MiniLM-L12-v2`) yang mendukung kueri dalam bahasa Indonesia, Inggris, Prancis, dan Jerman.
* **Penyesuaian Skor & Ekstraksi Jawaban:** *Metadata boosting* untuk kecocokan *hard skills* (+0,20), status *remote* (+0,15), dan tingkat pengalaman (+0,15), disertai ekstraksi kalimat deskripsi paling relevan menggunakan tokenisasi NLTK.

---

## Struktur Repositori

```text
├── PAKE DATA INI.xlsx                                             # Dataset bersih (860 lowongan valid)
├── RM_1_dan_2.ipynb                                                 # Pemodelan Apriori (RM 1 & RM 2)
├── RM3_AKHIRR.ipynb                                               # Sistem rekomendasi posisi (RM 3)
├── RM 4.ipynb                                                     # Chatbot pencarian lowongan (RM 4)
├── Laporan Project UAS DATA MINING_Analisis Loker IT finally.pdf  # Dokumen laporan akhir
└── README.md                                                      # Dokumentasi utama repositori
```

---

## Panduan Instalasi dan Penggunaan

1. **Salin repositori ke direktori lokal:**
   ```bash
   git clone [https://github.com/riqori/analisis-loker-data-it-.git](https://github.com/riqori/analisis-loker-data-it-.git)
   cd analisis-loker-data-it-
   ```
   
2. **Instal pustaka Python yang diperlukan:**
   ```bash
   pip install pandas numpy scikit-learn mlxtend gensim rapidfuzz sentence-transformers nltk Sastrawi openpyxl matplotlib
   ```

3. **Jalankan kode pemodelan:**
   Buka berkas pada direktori `notebooks/` menggunakan Jupyter Notebook atau Google Colaboratory dan jalankan secara berurutan dari tahap `01` hingga `04`.

---

## Tim Penyusun (Kelompok 4)

**Program Studi S-1 Statistika, FMIPA, Universitas Riau**  
**Dosen Pengampu:** Chairun Nas, S.Kom., M.Kom

1. **Hanna Toula Sinaga** — NIM. 2403113999
2. **Laurent Vania Silalahi** — NIM. 2403114213
3. **M. Alqori Wutsqo** — NIM. 2403113639
4. **Muhammad Abdurrahman Rais** — NIM. 2403126013
5. **Nadya Destriani** — NIM. 2403113644
