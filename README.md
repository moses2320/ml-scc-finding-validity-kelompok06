# Tugas 13 — Kelompok 06
Ramos Gabaliel Gultom dan Muhamad Fahrurozi — PT Teknologi Keamanan Siber.

## Reproduksi
Python 3.12, CPU; instal requirements.txt, kemudian PyTorch CPU:
```
python -m pip install -r requirements.txt
python -m pip install torch==2.15.0+cpu --index-url https://download.pytorch.org/whl/cpu
```
Buka notebook dan Run all pada runtime baru, atau jalankan python skrip_sumber/eksperimen_tugas12.py dari folder ini. Seluruh 7 sel awal kode dan sel QA akhir telah dieksekusi lokal. Notebook Colab yang diserahkan anggota telah diverifikasi dari output tersimpan (6 sel), sedangkan dua sel QA tambahan hanya diuji lokal. Instalasi versi sesuai menyelesaikan konflik scikit-learn 1.8 dengan artefak 1.6.1. Jika sesi sudah berjalan, restart runtime.

## Bukti
- results/: keluaran eksekusi ulang lokal (15 konfigurasi; latensi bergantung mesin).
- hasil_rujukan_artikel/: snapshot tetap yang dirujuk artikel.
- arsip_t12/: snapshot historis yang dipertahankan.
- qa/: metrik lengkap dan log audit.
- grafik_t13/: delapan grafik 350 DPI.
- t10/ dan t11/: dataset, partisi, checkpoint dan artefak penjelasan.
- skrip_sumber/audit_qa.py: inferensi independen NumPy dan pemeriksaan partisi/metrik.
- skrip_sumber/audit_classic.py: pelatihan ulang 13 konfigurasi klasik.

MLP Regularized yang dievaluasi menggunakan checkpoint T11; model regularisasi juga dilatih ulang sebagai bagian eksperimen. SHAP diperiksa aditivitas dan integritas, bukan dihitung ulang. Dua LIME dihitung ulang, dua dari arsip T11. Data mitra untuk evaluasi akademik; pastikan izin sebelum publikasi atau unggah eksternal. Similarity alternatif Plagiarism.Free: 0%; laporan tersedia, bukan Turnitin.

## Paket pengumpulan
Notebook utama Kode_Final_Tugas_13_Kelompok_06.ipynb adalah salinan byte-identik notebook yang dijalankan anggota di Google Colab. Notebook QA lokal, yang memiliki dua sel tambahan, disimpan terpisah dengan sufiks QA_Lokal. Hasil klasifikasi yang tampil konsisten; latensi Colab berbeda dari latensi lokal pada artikel. Folder colab_actual berisi bukti dan ekspor Python asli dari anggota.

## Struktur pengumpulan
- docs/: artikel Word/PDF dan laporan similarity.
- referensi_tugas/: RIS, panduan dan evaluasi T12.
- template_jurnal/: template SNATi dan template dosen.
- skrip_sumber/: eksperimen, visualisasi dan audit.
- tests/: pengujian integritas paket, jalankan python tests/test_package.py.
- data/: indeks dataset asli; t10/ dan t11/ tetap pada path asli agar notebook dan skrip kompatibel.
- qa/: notebook audit lokal dan log asli.
