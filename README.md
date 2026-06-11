# Project-PCD-Kelompok-7
# Casting Defect Detection Using HOG-LBP and Gabor-LBP with SVM

## Deskripsi Proyek

Proyek ini merupakan implementasi pengolahan citra digital untuk mengidentifikasi cacat pada produk casting menggunakan kombinasi fitur **Histogram of Oriented Gradients (HOG)**, **Local Binary Pattern (LBP)**, dan **Gabor Filter** dengan metode klasifikasi **Support Vector Machine (SVM)**.

Penelitian bertujuan membandingkan performa dua kombinasi fitur, yaitu **HOG-LBP** dan **Gabor-LBP**, dalam membedakan produk casting **Defective** dan **OK** berdasarkan karakteristik tekstur permukaan citra.

---

## Dataset

Dataset yang digunakan adalah **Casting Product Image Data for Quality Inspection** yang tersedia di Kaggle.

Kelas dataset:

* Defective (cacat)
* OK (normal)

Distribusi data:

| Dataset  | Defective |   OK | Total |
| -------- | --------: | ---: | ----: |
| Training |      3758 | 2875 |  6633 |
| Testing  |       452 |  261 |   713 |
| Total    |      4210 | 3136 |  7346 |

---

## Metodologi

### 1. Preprocessing

Tahap preprocessing dilakukan untuk meningkatkan kualitas citra sebelum ekstraksi fitur.

* Resize citra: 300×300 → 128×128 piksel
* Gaussian Filtering (kernel 5×5)
* Normalisasi nilai piksel ke rentang 0–1

### 2. Feature Extraction

#### Local Binary Pattern (LBP)

Digunakan untuk menangkap informasi tekstur lokal pada permukaan produk.

Parameter:

* Radius = 1
* Points = 8
* Method = Uniform

Output:

* 10 fitur per citra

#### Histogram of Oriented Gradients (HOG)

Digunakan untuk menangkap informasi gradien dan bentuk objek.

Parameter:

* Orientations = 9
* Pixels per Cell = (8,8)
* Cells per Block = (2,2)
* Block Normalization = L2-Hys

Output:

* 8100 fitur per citra

#### Gabor Filter

Digunakan untuk menangkap tekstur global berdasarkan orientasi dan frekuensi tertentu.

Parameter:

* Frequencies = 0.1, 0.3, 0.5
* Orientations = 0°, 45°, 90°, 135°

Output:

* 24 fitur per citra

---

## Feature Fusion

Dua kombinasi fitur yang dibandingkan:

### HOG-LBP

Penggabungan fitur:

* HOG (8100 fitur)
* LBP (10 fitur)

Total:

* 8110 fitur

### Gabor-LBP

Penggabungan fitur:

* Gabor (24 fitur)
* LBP (10 fitur)

Total:

* 34 fitur

Metode penggabungan dilakukan menggunakan **horizontal stacking**.

---

## Klasifikasi

Model klasifikasi menggunakan:

**Support Vector Machine (SVM)**

Parameter:

* Class Weight = Balanced

Sebelum klasifikasi dilakukan:

* Feature Scaling menggunakan StandardScaler

---

## Evaluasi

Performa model dievaluasi menggunakan:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Hasil

### HOG-LBP + SVM

Confusion Matrix:

|                  | Pred OK | Pred Defective |
| ---------------- | ------: | -------------: |
| Actual OK        |     257 |              4 |
| Actual Defective |      21 |            431 |

* Benar klasifikasi: 688 citra
* Salah klasifikasi: 25 citra
* Accuracy ≈ 96.49%

### Gabor-LBP + SVM

Confusion Matrix:

|                  | Pred OK | Pred Defective |
| ---------------- | ------: | -------------: |
| Actual OK        |     211 |             50 |
| Actual Defective |      65 |            387 |

* Benar klasifikasi: 598 citra
* Salah klasifikasi: 115 citra
* Accuracy ≈ 83.87%

---

## Kesimpulan

* Kombinasi fitur HOG-LBP dan Gabor-LBP berhasil digunakan untuk mendeteksi cacat produk casting.
* HOG-LBP memberikan performa yang lebih baik dibandingkan Gabor-LBP.
* HOG-LBP menghasilkan jumlah kesalahan klasifikasi yang lebih sedikit pada data uji.
* Kombinasi HOG-LBP dengan SVM merupakan metode yang lebih efektif untuk identifikasi cacat produk casting pada dataset yang digunakan.

---

## Tim Pengembang

* Putri Sofiyatus Salwa
* Adisti Eka Nabila
* Fajria Rasmi Ridha Rumkel

**Program Studi Sains Data**

**Universitas Negeri Surabaya (UNESA)**

**2026**
