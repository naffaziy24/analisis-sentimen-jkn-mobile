# Analisis Sentimen Ulasan Pengguna Aplikasi Mobile JKN di Google Play Store

Proyek ini bertujuan untuk menganalisis sentimen pengguna aplikasi **Mobile JKN (BPJS Kesehatan)** berdasarkan ulasan di Google Play Store. Proyek ini mencakup alur *end-to-end Data Science*, mulai dari pengambilan data (*scraping*), pembersihan data (*preprocessing* & *NLP*), hingga pemodelan klasifikasi menggunakan **Naive Bayes** dan **Support Vector Machine (SVM)**.

---

## 📌 1. Ringkasan Proyek

* **Dataset:** 5.000 ulasan pengguna yang di-scrape dari Google Play Store (`app.bpjs.mobile`).
* **Metode NLP:** Cleaning (hapus emoji, simbol, angka), Case Folding, Normalisasi Kata Tidak Baku, Tokenisasi, Stopword Removal, dan Stemming (Sastrawi).
* **Ekstraksi Fitur:** TF-IDF Vectorizer (max features: 5.000).
* **Model Klasifikasi:** Multinomial Naive Bayes & Support Vector Machine (LinearSVC).
* **Performa Terbaik:** **Multinomial Naive Bayes** dengan akurasi mencapai **89.00%**.

---

## 🛠️ 2. Alur Kerja & Metodologi

### 📥 A. Scraping Data
Data diambil secara otomatis menggunakan library `google-play-scraper` pada kategori ulasan terbaru pengguna di Indonesia (`lang='id'`, `country='id'`).

### 🧹 B. Pra-pemrosesan Data (Text Preprocessing)
1. **Data Cleaning:** Menghapus emoji, simbol non-alfabet, angka, dan memperbaiki format spasi.
2. **Case Folding:** Mengubah seluruh teks menjadi huruf kecil (*lowercase*).
3. **Word Normalization:** Mengubah kata-kata tidak baku/gaul menjadi kata baku berdasarkan kamus khusus.
4. **Tokenization:** Memecah kalimat menjadi daftar kata (*tokens*).
5. **Stopword Removal:** Menghapus kata-kata umum yang tidak memuat informasi penting (menggunakan `NLTK`).
6. **Stemming:** Mengubah kata ke bentuk dasarnya menggunakan pustaka **Sastrawi**.

### 🏷️ C. Pelabelan Sentimen (Labeling)
Sentimen dikategorikan berdasarkan skala *rating score* ulasan pengguna:
* **Positive:** Rating 4 dan 5
* **Neutral:** Rating 3
* **Negative:** Rating 1 dan 2

---

## 📊 3. Hasil & Evaluasi Model

Data dibagi menjadi **80% Data Latih (Training)** dan **20% Data Uji (Testing)** (total 1.000 data uji).

### Perbandingan Kinerja Model

| Model Klasifikasi | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Multinomial Naive Bayes** | **89.00%** | **86.10%** | **89.00%** | **87.48%** |
| **LinearSVC (SVM)** | 88.40% | 86.23% | 88.40% | 86.98% |

### Detail Performa Naive Bayes
```text
              precision    recall  f1-score   support

    negative       0.79      0.88      0.84       297
     neutral       0.00      0.00      0.00        36
    positive       0.94      0.94      0.94       667

    accuracy                           0.89      1000
