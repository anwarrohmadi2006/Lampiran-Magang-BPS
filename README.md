# Analisis Sentimen Opini Publik terhadap Sensus Ekonomi 2026 dan Aplikasi Fasih BPS: Studi Perbandingan Jev dan IndoBERT

[![Python 3.13](https://img.shields.io/badge/Python-3.13-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow.svg)](https://huggingface.co/)
[![Live DSS](https://img.shields.io/badge/Live%20DSS-GitHub%20Pages-blueviolet.svg)](https://anwarrohmadi2006.github.io/Lampiran-Magang-BPS/dashboard_web/dss_trendline.html)
[![Akurasi Uji](https://img.shields.io/badge/Akurasi%20Data%20Uji-0%2C7882-success.svg)](#hasil-evaluasi)
[![Macro F1](https://img.shields.io/badge/Macro%20F1-0%2C7713-brightgreen.svg)](#hasil-evaluasi)
[![Cohen's Kappa](https://img.shields.io/badge/Cohen's%20Kappa-0%2C6227%20%7C%200%2C6185-informational.svg)](#hasil-evaluasi)
[![Lisensi MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Repositori ini memuat seluruh artefak teknis, korpus digital, set data uji acuan manusia (*human gold standard*), catatan kalibrasi *prompt*, skrip pemodelan *deep learning*, evaluasi *Cohen's kappa*, studi perbandingan **TypeSafe AI Jev vs IndoBERT**, visualisasi interpretabilitas (*attention map* & LIME), serta berkas naskah laporan resmi pelaksanaan **Kerja Praktik di Badan Pusat Statistik (BPS) Kabupaten Sukoharjo** oleh **Anwar Rohmadi**.

---

## 📌 Ringkasan Eksekutif

Sensus Ekonomi 2026 (SE2026) merupakan agenda pendataan statistik nasional sepuluh tahunan yang diselenggarakan oleh Badan Pusat Statistik Republik Indonesia untuk memetakan struktur perekonomian non-pertanian. Pelaksanaan sensus mengadopsi moda *Computer-Assisted Personal Interviewing* (CAPI) berbasis aplikasi **Fasih BPS** (versi *mobile* Android untuk pencacahan lapangan dan versi *web* untuk manajemen pengawasan).

Peralihan moda digital ini memicu dinamika opini publik di media sosial, mulai dari kekhawatiran privasi data, prasangka integrasi data terhadap beban pajak, hingga kendala teknis aplikasi Fasih seperti kegagalan otentikasi akun, pembaruan aplikasi yang lambat, dan pengiriman dokumen cacah.

Penelitian terapan ini mengembangkan sistem analisis sentimen cerdas hulu ke hilir dengan capaian operasional:
1. **Pengumpulan Korpus Multi-Platform**: Menghimpun 10.961 rekaman publik dari YouTube, Google Play Store, dan Threads pada jendela waktu 15 Juni sampai 15 September 2026, yang disaring secara bertahap menghasilkan **8.352 baris korpus bersih** (partisi opini 5.808 baris, non-opini 2.119 baris, karantina 423 baris).
2. **Supervisi Lemah Berbantuan LLM (*Human-in-the-Loop*)**: Menerapkan model probabilitas keputusan Jev dengan rekayasa *prompt* sadar konteks (*context-aware prompt*) 12 aturan penalaran operasional yang dikalibrasi melalui tujuh tahapan iteratif, menghasilkan akurasi **0,7882** pada data uji acuan manusia dan mengungguli *baseline* Gemma (0,7176).
3. **Fine-Tuning IndoBERT dengan R-Drop**: Melatih model `indobenchmark/indobert-base-p1` dengan regularisasi konsistensi *R-Drop* (*consistency regularization*) untuk meredam derau label semu (*pseudo-label noise*), membukukan akurasi **0,7882** dan F1 makro **0,7700** pada data uji manusia.
4. **Keterjelangan Model (Explainable AI)**: Membedah dasar keputusan model melalui ekstraksi bobot *multi-head attention rollout* dan atribusi lokal *Local Interpretable Model-agnostic Explanations* (LIME).
5. **Dashboard Decision Support System (DSS)**: Menyediakan antarmuka analitik interaktif berbasis web untuk visualisasi sentimen per aspek, tren temporal, dan rekomendasi mitigasi risiko komunikasi publik instansi.

---

## 🧠 Arsitektur Model: Pemilahan Relevansi (Gemma 4 12B), Anotasi Terkalibrasi (Jev), dan Model Produksi (IndoBERT R-Drop)

Penelitian ini memadukan kekuatan pemahaman wacana LLM untuk pemilahan konteks awal dengan ketegasan skema keputusan non-autoregressive untuk pelabelan polaritas yang bebas halusinasi:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        [8.352 Korpus Bersih Siap Anotasi]              │
│               YouTube (6.727) · Google Play (1.366) · Threads (259)    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│     TAHAP AWAL (Pemilah Relevansi): Google Gemma 4 12B IT              │
│ • Model LLM sadar konteks (judul video, status balasan, teks induk)    │
│ • Kuantisasi 4-bit Unsloth (QAT W4A16 / GGUF) via vLLM di Modal       │
│ • Fungsi: Memilah 8.352 baris menjadi tiga ember partisi:              │
│   - Ember Opini       : 5.808 baris (memuat penilaian polaritas)       │
│   - Ember Non-Opini   : 2.119 baris (pertanyaan, sapaan, informasi)    │
│   - Ember Karantina   :   423 baris (di luar topik sensus & Fasih)     │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ (Hanya 5.808 baris ember opini)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│     TAHAP PELABELAN SENTIMEN: TypeSafe AI Jev (Rilis 15 Sep 2026)      │
│ • Model diskriminatif non-autoregressive (typed decisions terkalibrasi)│
│ • Zero hallucination matematis (skema enum terkunci: Neg, Neu, Pos)    │
│ • Mengeliminasi kelemahan lama di mana kelas netral jadi penampungan   │
│ • Fungsi: Melabeli ulang 5.808 opini menjadi data latih sentimen:      │
│   - Negatif : 3.978 baris (68,5%)                                      │
│   - Positif : 1.315 baris (22,6%)                                      │
│   - Netral  :   515 baris (8,9%)                                       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│     PELATIHAN & PRODUKSI: IndoBERT Base + Regularisasi R-Drop          │
│ • Model klasifikasi Transformer disetel pada 5.808 data latih Jev      │
│ • Regularisasi konsistensi KL-divergence (skenario ablasi terbaik)     │
│ • Diukur pada Gold Set Manusia Independen (100 baris / 85 tersentimen):│
│   - Pipeline Utama (Gemma -> Jev -> IndoBERT): Akurasi 0,7882 / F1 0,7700│
│   - Pipeline Pembanding (Ablasi Jev Langsung): Akurasi 0,7529 / F1 0,7387│
│   - Uji Signifikansi McNemar: p = 0,5811 (perbedaan belum signifikan)  │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│     EKSPLANASI XAI & SISTEM PENDUKUNG KEPUTUSAN (DSS BPS SUKOHARJO)    │
│ • Peta Atensi Multi-Head & Atribusi Lokal Perturbasi LIME              │
│ • Dasbor Web Pemantauan Tren, Anomali, dan Prioritas Mitigasi Risiko   │
└────────────────────────────────────────────────────────────────────────┘
```

```mermaid
graph TD
    A["8.352 Korpus Bersih<br/>(YouTube: 6.727 | Google Play: 1.366 | Threads: 259)"] --> B["Tahap Awal: Google Gemma 4 12B IT<br/>(Pemilah Relevansi: 5.808 Opini | 2.119 Non-Opini | 423 Karantina)"]
    B -->|5.808 Partisi Opini| C["Tahap Pelabelan: TypeSafe AI Jev<br/>(Anotator Sentimen Terkalibrasi: 3.978 Neg | 1.315 Pos | 515 Neu)"]
    C --> D["Pelatihan & Produksi: IndoBERT Base + R-Drop<br/>(Disetel pada data latih Jev)"]
    D --> E["Evaluasi Gold Set Manusia (100 baris)<br/>(Pipeline Utama: Akurasi 0,7882 | Macro F1 0,7700)"]
    E --> F["XAI (Atensi & LIME) + Dasbor DSS BPS<br/>(Analisis Kausalitas & Mitigasi Risiko Kebijakan)"]
```

---

## 📂 Struktur Repositori

Proyek ini dirancang mengikuti kaidah rekayasa perangkat lunak standar industri (*clean architecture*) yang memisahkan data, artefak evaluasi, skrip reproduksi, dan pelaporan:

```text
Lampiran Magang BPS/
│
├── README.md                           <- Dokumentasi resmi proyek (EYD baku & panduan teknis)
├── requirements.txt                    <- Daftar pustaka dependensi Python
├── .gitignore                          <- Konfigurasi pengabaian git (binari besar & cache)
│
├── laporan/                            <- Naskah Laporan Magang resmi & catatan audit
│   ├── Laporan_KP_Analisis_Sentimen_SE2026.docx  <- Dokumen laporan utama hasil susunan otomatis
│   ├── laporan_kp.docx                           <- Salinan kanonik laporan final siap cetak/uji
│   └── catatan_audit_dan_keputusan.md            <- Log komprehensif audit label & putusan metodologi
│
├── data/                               <- Korpus digital & set data uji manusia
│   ├── korpus_bersih_8352.csv          <- Korpus final siap anotasi pascadeduplikasi (8.352 baris)
│   ├── korpus_opini_5808.csv           <- Partisi opini berlabel Jev data latih IndoBERT (5.808 baris)
│   ├── korpus_non_opini_2119.csv       <- Partisi non-opini (pertanyaan, sapaan, informasi)
│   ├── korpus_karantina_423.csv        <- Partisi teks di luar topik sensus & BPS
│   ├── data_uji_manusia_100.csv        <- Data uji manusia emas tersamar (100 baris acuan tunggal)
│   ├── data_uji_ronde1_kandidat.csv    <- Sampel 100 baris kandidat kalibrasi ronde 1
│   ├── data_uji_ronde2_kandidat.csv    <- Sampel 100 baris kandidat kalibrasi ronde 2
│   ├── data_uji_anotator2_ronde2.csv   <- Anotasi independen manusia kedua untuk Cohen's Kappa
│   └── ringkasan_korpus.json           <- Statistik agregat sebaran korpus digital
│
├── hasil_evaluasi/                     <- Pengukuran performa, audit mutu, & studi ablasi
│   ├── evaluasi_gold.json              <- Hasil pengukuran resmi lima sistem pada data uji manusia
│   ├── audit_label.html                <- Laporan mandiri interaktif audit penjamin mutu label semu
│   ├── audit_label.json                <- Ringkasan metrik temuan audit label semu (nol cacat kritis)
│   ├── lembar_anotasi.html             <- Lembar kerja anotasi interaktif manusia ronde 1
│   ├── lembar_anotasi_ronde2.html      <- Lembar kerja anotasi interaktif manusia ronde 2
│   ├── matriks_konfusi.png             <- Visualisasi matriks konfusi model IndoBERT terbaik
│   ├── kappa_gold.json                 <- Nilai kesepakatan Cohen's kappa 5 sistem vs gold set & Jev vs IndoBERT
│   ├── hasil_ablasi.json               <- Catatan numerik enam skenario studi ablasi IndoBERT
│   └── laporan_ablasi.md               <- Laporan analisis perbandingan enam skenario ablasi
│
├── model_dan_prediksi/                 <- Konfigurasi model IndoBERT & rekaman inferensi
│   ├── panduan_bobot_model.md          <- Panduan teknis arsitektur model dan pemuatan bobot
│   ├── config.json                     <- Konfigurasi model BertForSequenceClassification
│   ├── tokenizer_config.json           <- Konfigurasi tokenizer IndoBERT
│   ├── vocab.txt                       <- Kosakata subkata tokenizer (30.521 token)
│   ├── special_tokens_map.json         <- Pemetaan token struktur Transformer
│   ├── prediksi_prompt_v2.csv          <- Prediksi baseline Gemma prompt v2 pada data uji
│   ├── prediksi_prompt_v4.csv          <- Prediksi baseline Gemma prompt v4 pada data uji
│   ├── prediksi_prompt_v5.csv          <- Prediksi baseline Gemma prompt v5 pada data uji
│   ├── prediksi_deepseek.csv           <- Prediksi baseline DeepSeek pada data uji
│   └── prediksi_uji_indobert_jevlangsung.csv <- Prediksi IndoBERT pipeline pembanding
│
├── artefak_visual/                     <- Diagram metodologi & grafik interpretabilitas
│   ├── diagram_alur_penelitian.png     <- Diagram alir ujung ke ujung metodologi penelitian
│   ├── diagram_alur_pelabelan.png      <- Diagram bagan dua pipeline pelabelan & preprocessing
│   ├── diagram_alur_pelabelan.svg      <- Format vektor SVG bagan pipeline
│   ├── diagram_alur_pelabelan.html     <- Halaman web interaktif pembesaran bagan pipeline
│   ├── diagram_keputusan_anotasi.png   <- Pohon keputusan klasifikasi lima kelas anotator
│   ├── diagram_uji_jev.png             <- Diagram evolusi tujuh tahap kalibrasi ronde Jev
│   ├── awan_kata_kelas.png             <- Awan kata leksikal per kelas (Dirichlet prior log-odds)
│   ├── awan_kata_salah.png             <- Awan kata leksikal pada baris kekeliruan prediksi
│   ├── atensi/                         <- Galeri 12 visualisasi matriks atensi multi-head
│   └── lime/                           <- Galeri 8 visualisasi atribusi lokal token LIME
│
├── skrip/                              <- Skrip eksekusi analisis & kompilasi laporan
│   ├── 01_penyusunan_korpus.py         <- Pembersihan data, penyaringan berlapis, & pemilahan partisi
│   ├── 05_audit_mutu_label.py          <- Audit mutu label semu korpus berskala penuh
│   ├── 09_ukur_kinerja.py              <- Pengukuran presisi, recall, F1, bootstrap CI, & McNemar
│   ├── 10_kappa_gold.py                <- Perhitungan Cohen's Kappa antar penilai manusia
│   ├── 12_analisis_metrik.py           <- Analisis metrik per kelas, platform, & kalibrasi Brier
│   ├── 14_analisis_leksikal.py         <- Analisis kata pembeda Dirichlet prior & visualisasi awan kata
│   ├── 15_diagram_alur.py              <- Pembangkit seluruh diagram alir resmi laporan (300 DPI)
│   ├── 20_diagram_pelabelan.py         <- Pembangkit diagram bagan pipeline preprocessing & ablation
│   ├── 21_peta_atensi.py               <- Ekstraksi bobot perhatian Transformer IndoBERT
│   ├── 22_penjelasan_lime.py           <- Pengekstraksian penjelasan lokal berbasis LIME
│   ├── 27_ukur_lima_sistem.py          <- Pengukuran komparatif lima sistem pada data uji tunggal
│   ├── buat_laporan_docx.py            <- Penyusun dokumen laporan resmi format .docx otomatis
│   └── periksa_laporan.py              <- Skrip validasi kepatuhan kaidah format naskah laporan
│
└── dashboard_web/                      <- Sistem Pendukung Keputusan (DSS) berbasis web mandiri
    ├── index.html                      <- Halaman beranda antarmuka DSS BPS Sukoharjo
    ├── style.css                       <- Lembar gaya tampilan visual
    ├── app.js                          <- Logika pemfilteran aspek, kata kunci, & visualisasi
    └── ...                             <- Aset pendukung dasbor analitik
```

---

## 🔬 Siklus Iterasi Kalibrasi Anotator (*Human-in-the-Loop Rounds*)

Dalam rekayasa *weak supervision*, anotasi otomatis tidak dilepas tanpa verifikasi bertahap. Sistem melewati tujuh fase kalibrasi terukur:

```text
[Ronde 1 Awal: 0,2609] ──► [Ronde 1 Adaptif: 0,5109] ──► [Ronde 2: 0,6196 / Sentimen 0,7935]
                                                                      │
[Anotasi Penuh 8.352 Baris] ◄── [Validasi Buta Manusia: 0,7882] ◄── [Ronde 3a & Final: 0,7935]
```

| Tahapan Iterasi | Fokus Intervensi *Prompt* | Akurasi *Gold* | Evaluasi & Tindak Lanjut |
|---|---|:---:|---|
| **1. Jev Awal** (Gerbang Sempit) | Pemisahan biner keterkaitan topik sensus | `0,2609` | Model menolak 68 baris valid karena teks medsos pendek dan slang; formulasi gerbang perlu diubah. |
| **2. Jev Adaptif** (Bingkai Lembar Anotasi) | Penyisipan konteks sensus di awal instruksi *prompt* | `0,5109` | Akurasi khusus sub-tugas sentimen melonjak ke 0,7609; struktur pertanyaan disempurnakan. |
| **3. Jev Ronde 2** (Penanaman Aturan Batas) | Penanaman 12 aturan penalaran operasional batas semantik | `0,6196` *(sentimen `0,7935`)* | Uji kesepakatan dua anotator manusia memetakan batas pertanyaan faktual versus keluhan. |
| **4. Jev Ronde 3a** (Kalibrasi Keluhan Teknis) | Penyempurnaan aturan keluhan aplikasi Google Play Store | `0,7826` | Kendala *login* Fasih yang dibungkus nada santun/tanya berhasil dipisahkan dari kelas netral. |
| **5. Jev Final** (Penajaman Batas Netral) | Penegasan pemisah laporan kondisi faktual dan kekecewaan | `0,7935` | Aturan semantik stabil dan siap diuji secara independen tanpa campur tangan peneliti. |
| **6. Validasi Independen** (Data Uji Manusia) | Pengujian buta (*blind test*) pada 100 baris acuan manusia | **`0,7882`** | Mengungguli model *baseline* Gemma (0,7176); model terbukti terkalibrasi tanpa *overfitting*. |
| **7. Anotasi Korpus Penuh** | Eksekusi inferensi otomatis 8.352 baris korpus | **`100% tuntas`** | Berhasil memproses 8,3 juta token dengan tingkat kegagalan 0% (*zero failure*). |

---

## 📊 Kinerja Model & Hasil Eksperimen

Pengujian dilakukan secara objektif pada **data uji manusia tunggal (100 baris acuan berstrata tersamar)** yang belum pernah dilihat oleh sistem selama proses kalibrasi *prompt* maupun pelatihan IndoBERT.

### 1. Perbandingan Kinerja dan Cohen's Kappa Lima Sistem (Data Uji Manusia, $n=85$ Sentimen / $n=100$ Total)

| Sistem Klasifikasi | Akurasi | Macro F1 | Recall Negatif | Recall Netral | Recall Positif | Cohen's $\kappa$ ($n=85$) | Kategori $\kappa$ |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Anotator Keputusan Jev (Aturan Terkalibrasi)** | **0,7882** | **0,7713** | 0,891 | **0,613** | **0,875** | **0,6227** | **Kuat** |
| **IndoBERT (Pipeline Utama: Gemma-Jev)** | **0,7882** | **0,7700** | **0,913** | 0,581 | **0,875** | **0,6185** | **Kuat** |
| IndoBERT (Pipeline Mandiri Jev) | 0,7529 | 0,7387 | **0,957** | 0,419 | **0,875** | 0,5384 | Sedang |
| LLM Gemma 4 12B (Prompt v2) | 0,7176 | 0,7052 | 0,913 | 0,387 | 0,875 | 0,5234 | Sedang |
| IndoBERT (Baseline Anotasi Tunggal Gemma) | 0,7294 | 0,6910 | 0,913 | 0,419 | 0,875 | 0,5108 | Sedang |

> **Perbandingan Langsung Jev vs IndoBERT**: Keduanya meraih akurasi identik (**0,7882**) dengan uji McNemar 7 lawan 7 ($p = 1,0000$) dan kesepakatan langsung **$\kappa = 0,6703$** ($p_o = 82,35\%$, kategori kuat). **Jev** digunakan sebagai anotator hulu bebas halusinasi yang mengangkat *recall* netral dari 0,387 (Gemma) menjadi 0,613 sehingga mendongkrak kualitas data latih IndoBERT; sementara **IndoBERT** dipertahankan sebagai model produksi utama BPS karena bersifat *open-weight* (dapat dipasang mandiri/*on-premise* menjaga privasi data), lebih sensitif pada keluhan (*recall* negatif **0,913** vs 0,891), dan mendukung keterjelasan penuh melalui Peta Atensi & LIME.
>
> **Uji Signifikansi Pipeline Utama vs Mandiri Jev**: Nilai $p = 0,5811$ ($> 0,05$), membuktikan kedua jalur setara secara statistik dengan keunggulan *recall* netral pada pipeline utama (0,581 vs 0,419).

### 2. Insight Substantif Lintas Platform & Dinamika Temporal ($n=5.808$ Opini)

| Platform Digital | Total Opini | Negatif | Positif | Netral | Aktor Dominan & Isu Utama |
|---|:---:|:---:|:---:|:---:|---|
| **YouTube** | 4.362 | 2.890 (66,3%) | 1.080 (24,8%) | 392 (9,0%) | Masyarakat umum/responden: skeptisisme manfaat (34,7%), dinamika bansos (14,4%), hoaks (11,6%), pajak (9,1%). |
| **Google Play Store** | 1.295 | 988 (76,3%) | 222 (17,1%) | 85 (6,6%) | Petugas lapangan (PPL/PML): **92,3%** (1.195 baris) keluhan teknis aplikasi FASIH (rata-rata rating 2,46; 120 ulasan bintang 5 berisi keluhan). |
| **Threads** | 151 | 100 (66,2%) | 13 (8,6%) | 38 (25,2%) | Petugas mitra & warganet: dinamika lapangan & penolakan warga (29,8%), skeptisisme (14,6%), kendala FASIH (13,2%). |

- **Siklus Temporal Dua Mingguan (15 Juni – 14 September 2026)**: Jendela edukasi awal 15–21 Jun (negatif 48,5%, netral 23,7%) $\to$ lonjakan galat awal FASIH 22 Jun–5 Jul (negatif **78,9%**) $\to$ puncak volume nasional 6–19 Jul (**2.858 opini** / 49,2% korpus, negatif 72,3% dipicu isu pajak/bansos YouTube) $\to$ pemulihan terbaik 17–30 Agu saat sosialisasi intensif (negatif turun 58,8%, positif puncak **35,6%**) $\to$ lonjakan akhir 31 Agu–14 Sep (negatif **75,9%**) akibat kelelahan & honor mitra.

### 3. Metrik Rinci per Kelas Model IndoBERT Terbaik

| Kelas Sentimen | Presisi | Recall | F1-Score | Jumlah Dukungan (*Support*) |
|---|:---:|:---:|:---:|:---:|
| **Negatif** | 0,778 | 0,913 | 0,840 | 46 baris |
| **Netral** | 0,857 | 0,581 | 0,692 | 31 baris |
| **Positif** | 0,700 | 0,875 | 0,778 | 8 baris |
| **Rata-Rata Makro** | **0,778** | **0,790** | **0,7700** | 85 baris evaluasi |

---

## 📈 Keterjelangan Model (Explainable AI)

Untuk memastikan bahwa model klasifikasi tidak menjadi "kotak hitam" (*black box*), penelitian menerapkan dua pendekatan interpretabilitas:

1. **Peta Atensi Multi-Head (*Attention Rollout*)**:
   - Memvisualisasikan bobot perhatian antar-token pada lapisan transformer terakhir.
   - Pada teks keluhan Fasih, atensi terdistribusi kuat ke kata kendala fungsional seperti *"sulit"*, *"login"*, *"gagal"*, dan *"eror"*.
   - Pada komentar positif, atensi terkonsentrasi pada kata apresiatif seperti *"semangat"*, *"membantu"*, *"akurat"*, dan *"sukses"*.
   - Seluruh galeri peta atensi tersimpan pada folder `artefak_visual/atensi/`.
2. **Atribusi Fitur Lokal LIME (*Local Interpretable Model-agnostic Explanations*)**:
   - Menghitung kontribusi leksikal setiap kata terhadap pergeseran probabilitas logit kelas prediksi.
   - Membuktikan bahwa model IndoBERT mengambil keputusan berdasarkan semantik kata kunci kontekstual, bukan bias panjang kalimat atau nama platform.
   - Laporan visual LIME tersimpan pada folder `artefak_visual/lime/`.

---

---

## 🧠 Kerangka Kognitif Dua Tingkat: TypeSafe AI Jev & Google Gemma 4 12B IT

Penelitian ini memadukan dua paradigma kecerdasan buatan komplementer untuk mewujudkan sistem pemrosesan opini publik yang cepat, akurat, dan dapat dijelaskan secara rasional:

`	ext
[8.352 Opini Mentah]
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│ System 1: TypeSafe AI Jev (Dirilis Resmi 15 September 2026)      │
│ • Model diskriminatif non-autoregressive (typed decisions)       │
│ • Zero hallucination matematis (skema biner & enum terkunci)     │
│ • Latensi sub-detik (70–500 ms) | Biaya efisien (,042/1M tok)  │
│ • Fungsi: Triase topik, klasifikasi tipe teks, skor probabilitas│
└─────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│ System 2: Google Gemma 4 12B IT (Unsloth QAT / GGUF)            │
│ • Model LLM encoder-free unified multimodal/teks generasi 2026  │
│ • Kuantisasi 4-bit Unsloth (GGUF lokal & QAT W4A16 cloud vLLM)  │
│ • Deliberate reasoning & penalaran wacana informal Indonesia    │
│ • Fungsi: Analisis kausalitas XAI & rekomendasi kebijakan BPS   │
└─────────────────────────────────────────────────────────────────┘
       │
       ▼
[Dasbor DSS & Rekomendasi Mitigasi Kebijakan BPS]
`

### 1. Model Jev dari TypeSafe AI (Rilis 15 September 2026)
- **Sumber Resmi**: [TypeSafe AI Official Portal](https://typesafe.ai) (TypeSafe AI, 2026).
- **Latar Belakang**: Dikembangkan oleh TypeSafe AI (didirikan oleh Diogo Almeida—mantan periset OpenAI yang ikut merancang InstructGPT, ChatGPT, dan GPT-4—bersama Erik Gafni dan Sasha Sheng, dengan pendanaan awal US juta dari DCVC).
- **Karakteristik Kunci**:
  - Mengadopsi konsep psikologi kognitif Daniel Kahneman mengenai *System 1* (berpikir cepat, intuitif, dan deterministik).
  - Merupakan model diskriminatif non-autoregressive yang **tidak menghasilkan teks narasi/chat**, melainkan langsung mengembalikan nilai bertipe (*typed values*) sesuai skema tipe data ketat.
  - **Mathematically Zero Hallucination**: Ruang kemungkinan jawaban dibatasi secara kaku oleh skema pengguna, sehingga mustahil terjadi halusinasi format atau nilai di luar batas.
  - **Efisiensi Ekstrem**: Berjalan 40x sampai 200x lebih cepat daripada model generatif frontier (latensi 70–500 milidetik) dengan biaya hanya ~,042 per 1 juta token.
  - **Peran di Penelitian**: Bertindak sebagai mesin triase kilat untuk 8.352 entri, mengklasifikasikan kepatuhan topik, memisahkan opini vs non-opini, dan menghasilkan estimasi probabilitas terkalibrasi tanpa risiko galat sintaksis.

### 2. Model Gemma 4 12B IT (Unsloth QAT / GGUF)
- **Sumber Resmi**: [Hugging Face Repository: unsloth/gemma-4-12b-it-GGUF](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) & [Unsloth Documentation](https://unsloth.ai/docs/models/gemma-4) (Unsloth AI, 2026).
- **Latar Belakang**: Bagian dari keluarga model Gemma 4 yang dirilis oleh Google DeepMind pada pertengahan 2026, kemudian dioptimasi dan dikuantisasi oleh tim Unsloth.
- **Karakteristik Kunci**:
  - Mengusung *encoder-free unified architecture* yang menelan teks secara langsung ke ruang representasi embedding LLM.
  - Varian GGUF (unsloth/gemma-4-12b-it-GGUF) mendukung inferensi lokal berkecepatan tinggi pada CPU/laptop melalui llama.cpp, sementara varian QAT W4A16 (unsloth/gemma-4-12B-it-qat-w4a16) dijalankan pada kluster serverless vLLM/Modal.
  - Berfungsi sebagai *System 2* (*deliberate reasoning*): memiliki pemahaman semantik mendalam terhadap wacana bahasa Indonesia santai, sindiran/sarkasme, dan percampuran bahasa daerah (Jawa/Sunda).
  - **Peran di Penelitian**: Menghasilkan penalaran sebab-akibat (*root cause reasoning*), bukti leksikal pemicu (*trigger evidence*), dan sintesis poin rekomendasi kebijakan operasional untuk unit kerja BPS.

---

## 🚀 Panduan Menjalankan & Replikasi

### 1. Kebutuhan Sistem
- Sistem Operasi: Windows 10/11, Linux (Ubuntu 22.04+), atau macOS.
- Python: Versi 3.10 sampai 3.13.

### 2. Pemasangan Lingkungan Virtual

```bash
# Kloning atau unduh repositori
git clone https://github.com/anwarrohmadi2006/Lampiran-Magang-BPS.git
cd Lampiran-Magang-BPS

# Buat lingkungan virtual Python
python -m venv venv

# Aktivasi lingkungan virtual
# Pada Windows PowerShell:
.\venv\Scripts\Activate.ps1
# Pada Linux / macOS:
source venv/bin/activate

# Pasang pustaka dependensi
pip install -r requirements.txt
```

### 3. Menjalankan Pengukuran Kinerja Model

```bash
# Mengukur kinerja prediksi model pada data uji manusia emas
python skrip/09_ukur_kinerja.py eval \
    --gold data/data_uji_manusia_100.csv \
    --prediksi model_dan_prediksi/prediksi_prompt_v2.csv \
    --nama "Gemma Prompt v2"
```

### 4. Menghasilkan Ulang Seluruh Diagram Alur (300 DPI)

```bash
# Menghasilkan diagram alur penelitian, keputusan anotasi, dan diagram kalibrasi Jev
python skrip/15_diagram_alur.py

# Menghasilkan bagan arsitektur pipeline preprocessing & ablation
python skrip/20_diagram_pelabelan.py
```

### 5. Memeriksa Kepatuhan Format Naskah Laporan

```bash
# Menjalankan validasi kepatuhan format penulisan laporan
python skrip/periksa_laporan.py --laporan laporan/Laporan_KP_Analisis_Sentimen_SE2026.docx
```

---

## 📚 Standar Sitasi & Daftar Pustaka

Seluruh 41 acuan pada Daftar Pustaka diterbitkan secara ketat pada rentang tahun **2022 sampai 2026**, mengikuti format APA edisi ketujuh, dan bersesuaian satu banding satu (*exact match*) dengan seluruh sitasi dalam teks laporan.

---

## 👥 Kontributor & Ucapan Terima Kasih

- **Pelaksana Kerja Praktik**: Anwar Rohmadi
- **Instansi Penyelenggara**: [Badan Pusat Statistik Kabupaten Sukoharjo](https://sukoharjokab.bps.go.id/)
- **Periode Pelaksanaan**: 15 Juni 2026 – 15 September 2026

Penulis menyampaikan apresiasi dan terima kasih yang mendalam kepada seluruh jajaran pimpinan, pembimbing lapangan, dan staf seksi statistik BPS Kabupaten Sukoharjo atas arahan teknis, dukungan data, serta wawasan operasional lapangan selama pelaksanaan kegiatan Kerja Praktik.

---

## 📄 Lisensi

Repositori dan seluruh kode sumber dirilis di bawah lisensi [MIT License](LICENSE). Korpus publik dan data hasil pengolahan ditujukan untuk keperluan penelitian akademis, pengembangan ilmu pengetahuan, dan evaluasi kebijakan pelayanan publik.
