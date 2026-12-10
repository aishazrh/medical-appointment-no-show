# Prediksi Risiko No-Show Janji Temu Medis: Evaluasi Kronologis, Threshold Tuning, Kalibrasi Probabilitas, dan Simulasi Kapasitas Outreach

Repositori ini berisi eksperimen pembelajaran mesin untuk memprediksi ketidakdatangan pasien (*medical appointment no-show*) menggunakan skema evaluasi berorientasi operasional. Fokus utama proyek ini meliputi pembagian data secara kronologis (*chronological split*) untuk mencegah *data leakage*, penyesuaian ambang batas keputusan (*threshold tuning*), kalibrasi probabilitas (*Platt/Sigmoid* dan *Isotonic Regression*), serta simulasi prioritisasi pasien di bawah keterbatasan kapasitas pengingat (*Outreach@10%*).

---

## Ringkasan Eksperimen

* **Dataset:** `KaggleV2-May-2016.csv` — 110.527 catatan janji temu awal (62.299 pasien unik), menjadi **110.521 baris valid** setelah pembersihan anomali (`Age < 0` dan `LeadTime < 0`).
* **Prevalensi Kelas:** 20,19% kasus *No-show* (`Yes`) dan 79,81% hadir (`No`)[cite: 59].
* **Pembagian Data (*Chronological Split*):**
  * **Train (70%):** 77.364 baris (`2016-04-29` s/d `2016-05-30`, prevalensi *no-show* 21,22%)[cite: 59]
  * **Validation (15%):** 16.578 baris (`2016-05-30` s/d `2016-06-03`, prevalensi *no-show* 17,85%)[cite: 59]
  * **Test (15%):** 16.579 baris (`2016-06-03` s/d `2016-06-08`, prevalensi *no-show* 17,71%)[cite: 59]
* **Model Pembanding:** Logistic Regression dan Random Forest (`n_estimators=200`, `max_depth=12`, `min_samples_leaf=10`) dengan random seed terkunci pada `42`[cite: 59].

---

## Skenario Evaluasi

1. **Baseline (`t = 0.50`):** Evaluasi model mentah menggunakan ambang batas klasifikasi bawaan[cite: 59].
2. **Skenario A (*Threshold Tuning*):** Pencarian ambang batas optimal berbasis skor F1 tertinggi pada *validation set* (`LR = 0.2104`, `RF = 0.2381`) sebelum diuji pada *test set*[cite: 59].
3. **Skenario B (*Probability Calibration*):** Kalibrasi keluaran probabilitas menggunakan metode **Sigmoid (Platt)** dan **Isotonic Regression** pada *validation set* tanpa melatih ulang model dasar (`FrozenEstimator`), diikuti penyesuaian ulang ambang batas optimal[cite: 59].
4. **Skenario C (*Outreach@10% Simulation*):** Simulasi pemilihan 10% pasien dengan skor risiko tertinggi (1.658 dari 16.579 janji temu pada *test set*) dibandingkan dengan strategi pengiriman pengingat secara acak[cite: 59].

---

## Ringkasan Hasil Utama (Test Set)

### 1. Perbandingan Performa Model

| Skenario | Model | Threshold | PR-AUC | ROC-AUC | Brier Score | Precision | Recall | F1-Score |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (`t=0.5`) | Logistic Regression | 0.5000 | 0.3107 | 0.7197 | 0.1336 | 0.3830 | 0.0061 | 0.0121 |
| Baseline (`t=0.5`) | Random Forest | 0.5000 | 0.3242 | 0.7296 | 0.1327 | 0.0000 | 0.0000 | 0.0000 |
| Skenario A (Threshold Tuning) | Logistic Regression | 0.2104 | 0.3107 | 0.7197 | 0.1336 | 0.2704 | 0.8144 | 0.4059 |
| Skenario A (Threshold Tuning) | Random Forest | 0.2381 | 0.3242 | 0.7296 | 0.1327 | 0.2797 | 0.7609 | 0.4090 |
| Skenario B (Calib-Sigmoid) | Logistic Regression | 0.1859 | 0.3107 | 0.7197 | 0.1329 | 0.2704 | 0.8144 | 0.4059 |
| Skenario B (Calib-Isotonic) | Logistic Regression | 0.2089 | 0.3036 | 0.7189 | 0.1331 | 0.2704 | 0.8144 | 0.4059 |
| Skenario B (Calib-Sigmoid) | Random Forest | 0.1788 | 0.3242 | 0.7296 | 0.1321 | 0.2797 | 0.7609 | 0.4090 |
| Skenario B (Calib-Isotonic) | Random Forest | 0.2189 | 0.3166 | 0.7287 | **0.1319** | 0.2797 | 0.7609 | **0.4090** |

### 2. Simulasi Kapasitas Pengingat (`Outreach@10%`)

Dari total **16.579 janji temu** dan **2.936 kasus no-show aktual** pada *test set* (kuota pengingat 10% = **1.658 pasien**)[cite: 59]:

| Strategi Prioritisasi | Kuota (10%) | No-Show Tertangkap | Precision@10% | Recall@10% | Lift@10% |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Random Outreach (Acak 10%) | 1.658 | 294 | 17,71% | 10,01% | 1,00x |
| Logistic Regression (Raw) | 1.658 | 551 | 33,23% | 18,77% | 1,88x |
| Logistic Regression (Calib-Isotonic) | 1.658 | 548 | 33,05% | 18,66% | 1,87x |
| **Random Forest (Raw)** | **1.658** | **621** | **37,45%** | **21,15%** | **2,11x** |
| Random Forest (Calib-Isotonic) | 1.658 | 617 | 37,21% | 21,01% | 2,10x |

* **Temuan Kunci:** Ambang batas bawaan `0.50` gagal mendeteksi kasus *no-show* secara efektif karena ketidakseimbangan kelas (*Recall* 0,00% pada Random Forest dan 0,61% pada Logistic Regression)[cite: 59]. Penyesuaian ambang batas meningkatkan *F1-Score* hingga **0,4090**, kalibrasi *Isotonic* menurunkan *Brier Score* terbaik menjadi **0,1319**, dan prioritisasi berbasis peringkat risiko mampu menangkap lebih dari **2x lipat** kasus *no-show* dibandingkan pemilihan acak[cite: 59].
