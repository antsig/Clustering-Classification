# Proyek Akhir: Membangun Machine Learning

Repositori ini memuat hasil pengerjaan revisi proyek akhir untuk kelas \"Membangun Machine Learning Pemula\" (BMLP). Terdapat dua bagian utama yang diselesaikan dalam proyek ini, yaitu **Klasifikasi** dan **Clustering**.

## Overview

Proyek ini mendemonstrasikan pemahaman dasar hingga penerapan praktis algoritma _Machine Learning_, baik untuk _Supervised Learning_ (Klasifikasi) maupun _Unsupervised Learning_ (Clustering). Di sini, seluruh alur kerja pembelajaran mesin dieksekusi secara lengkap; mulai dari pra-pemrosesan data (_data preprocessing_), eksplorasi algoritma (_decision tree, random forest, k-means, PCA_), proses _hyperparameter tuning_, hingga evaluasi model untuk melihat tingkat keandalannya dalam menyelesaikan masalah pada _dataset_ uji.

## 1. Proyek Klasifikasi

Proyek ini berfokus pada penyelesaian masalah klasifikasi data. Alur pengerjaan meliputi tahapan pemuatan data, eksplorasi data, pra-pemrosesan, perancangan beberapa model, pengujian (_hyperparameter tuning_), hingga evaluasi metrik kinerja model klasifikasi.

**File Utama:**

- `[Klasifikasi]_Submission_Akhir_BMLP_Antonius_Sigid_Priharsanto.ipynb`: Notebook eksperimen yang berisi seluruh kode dan penjelasan langkah-langkah pembuatan model klasifikasi.

**Model yang Dihasilkan:**

- `decision_tree_model.h5`: Model prediksi dasar menggunakan algoritma _Decision Tree_.
- `explore_randomforest_classification.h5`: Eksplorasi model klasifikasi menggunakan algoritma _Random Forest_.
- `tuning_classification.h5`: Model klasifikasi terbaik yang didapatkan setelah melakukan proses eksperimen _hyperparameter tuning_.

## 2. Proyek Clustering

Proyek ini bertujuan untuk menerapkan metode pembelajaran tanpa pengawasan (_unsupervised learning_) berupa _clustering_ terhadap suatu dataset. Tujuannya adalah memisahkan data ke dalam beberapa kelompok (klaster) dan menemukan pola tersembunyi berdasarkan karakteristik datanya. Proses ini juga melibatkan reduksi dimensi data.

**File Utama:**

- `[Clustering]_Submission_Akhir_BMLP_Antonius_Sigid_Ppriharpsanto.ipynb`: Notebook eksperimen yang berisi seluruh kode penambangan data kelompok (_clustering_).

**Dataset:**

- `data_clustering.csv`: Dataset utama yang digunakan untuk memproses pelatihan pembentukan kelompok data (_clustering_).
- `data_clustering_inverse.csv`: Dataset hasil akhir dari _clustering_ yang nilai fiturnya telah dikembalikan (_inverse transform_) ke skala orisinalnya. Hal ini bertujuan agar karakteristik dari masing-masing klaster dapat lebih mudah dikenali dan diinterpretasikan secara bisnis.

**Model yang Dihasilkan:**

- `model_clustering.h5`: Model _clustering_ utama yang dilatih untuk membentuk klaster pada data.
- `PCA_model_clustering.h5`: Model atau objek hasil transformasi PCA _(Principal Component Analysis)_ yang sebelumnya digunakan untuk melakukan reduksi dimensi fitur sebelum akhirnya data diproses di tahap _clustering_.
