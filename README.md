# UAS Pembelajaran Mesin — Kelompok 06

**Evaluasi Validitas Temuan SCC Menggunakan MLP Regularized, SHAP, dan LIME**  
*(SCC Finding Validity Evaluation Using Regularized MLP, SHAP, and LIME)*

* **Program Studi:** Informatika, Fakultas Teknologi Informasi, Universitas Nusa Mandiri
* **Mata Kuliah:** Pembelajaran Mesin (KG.043.10.A) — Kelas 12.8A.12
* **Dosen Pengampu:** Dr. Irwansyah Saputra, M.Kom.
* **Mitra Studi Kasus:** PT Teknologi Keamanan Siber
* **Anggota Kelompok 06:**
  1. Ramos Gabaliel Gultom (NIM: 12250140)
  2. Muhamad Fahrurozi (NIM: 12250135)

---

## Ringkasan Penelitian

Penelitian ini mengevaluasi sejauh mana metadata Google Cloud Security Command Center (SCC) mampu mendukung keputusan validitas temuan (*threat validity*) pada Security Operations Center (SOC). Dataset terdiri atas **636 temuan** dan **7 prediktor** (2 numerik, 5 kategorikal) dengan partisi uji tetap sebanyak **128 temuan** (21 label positif).

Sebanyak **15 konfigurasi model** dibandingkan pada ambang 0,50, meliputi model klasik, SMOTENC, XGBoost dengan Optuna, serta dua varian *multilayer perceptron* (MLP Baseline dan MLP Regularized).

* **Model F1-makro tertinggi:** Decision Tree tanpa SMOTENC (`F1-makro = 0,5365`, `recall kelas 1 = 0,1905`, `13 FP / 17 FN`).
* **MLP Regularized vs Baseline:** meningkatkan `F1-makro` dari `0,4553` menjadi `0,4943` (`+0,0389`), tetapi melewatkan 20 dari 21 temuan positif (`ROC-AUC = 0,3618`, `AP = 0,1799`).
* **Audit XAI (SHAP & LIME):** menelaah 4 kasus salah klasifikasi (`SOC-2659CCF`, `SOC-21478CF`, `SOC-142E165`, `SOC-1C27E1E`). Paket dan kategori mendominasi kontribusi fitur, namun kesetiaan lokal LIME terbatas (`R² = 0,297–0,322`).
* **Kesimpulan:** model belum layak untuk penutupan temuan otomatis; disarankan untuk evaluasi *shadow mode*, audit label, validasi temporal, dan penambahan konteks aset.

---

## Reproduksi Eksperimen

Lingkungan pengujian: **Python 3.12 (CPU)**. Instal dependensi dari `requirements.txt`, kemudian instal PyTorch versi CPU:

```bash
python -m pip install -r requirements.txt
python -m pip install torch==2.15.0+cpu --index-url https://download.pytorch.org/whl/cpu
```

### Cara Menjalankan
1. Buka notebook `Kode_Final_Tugas_13_Kelompok_06.ipynb` (atau `Kode_Final_UAS_Kelompok_06.ipynb`) pada runtime baru.
2. Pilih **Run All**, atau jalankan skrip utama dari folder repositori:
   ```bash
   python kode_final_uas_kelompok_06.py
   ```
   *(Jika sesi Python sudah berjalan dan terjadi konflik versi `scikit-learn` dengan artefak `1.6.1`, lakukan restart runtime setelah instalasi.)*

---

## Struktur Repositori

```text
ml-scc-finding-validity-kelompok06/
├── Kode_Final_Tugas_13_Kelompok_06.ipynb   # Notebook eksperimen & audit final
├── requirements.txt                        # Daftar pustaka Python
├── SHA256_INPUT.txt                        # Checksum integritas dataset input
├── SHA256_T13.txt                          # Checksum integritas artefak eksperimen
└── README.md                               # Dokumentasi repositori (file ini)
```

*(Catatan: Untuk pengumpulan Komponen 5 UAS pada OneDrive, arsip `.zip` disarankan langsung berisi file proyek yang sudah diekstrak tanpa menyertakan `.zip` bersarang di dalamnya.)*

---

## Bukti Publikasi & Verifikasi UAS

* **Jurnal Target (OJS SINTA):** *JUTI: Jurnal Ilmiah Teknologi Informasi*
  * **ID Submission:** `2133`
  * **URL Jurnal:** https://juti.if.its.ac.id/index.php/juti
  * **Dashboard Submission:** https://juti.if.its.ac.id/index.php/juti/authorDashboard/submission/2133
* **Repositori GitHub Publik:** https://github.com/moses2320/ml-scc-finding-validity-kelompok06 (branch `main`)
* **Uji Plagiasi (Turnitin):** 3% Similarity Index (`Submission ID: 7234303637`)
