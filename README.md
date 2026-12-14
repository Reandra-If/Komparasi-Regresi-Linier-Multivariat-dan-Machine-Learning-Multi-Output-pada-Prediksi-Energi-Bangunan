# Komparasi-Regresi-Linier-Multivariat-dan-Machine-Learning-Multi-Output-pada-Prediksi-Energi-Bangunan
Komparasi Regresi Linier Multivariat dan Random Forest Multi-Output untuk memprediksi beban pemanas (Heating Load) dan pendingin (Cooling Load) bangunan secara bersamaan. Menggunakan 768 data desain fisik bangunan (UCI Dataset) dengan evaluasi R², RMSE, dan MAE guna mendukung desain hemat energi.
# Komparasi Regresi Linier Multivariat dan Machine Learning Multi-Output pada Prediksi Energi Bangunan

Repositori ini berisi kode eksperimen dan analisis untuk memprediksi kebutuhan beban energi pemanas (**Heating Load**) dan pendingin (**Cooling Load**) bangunan secara simultan menggunakan pendekatan *multi-output*.

## Konteks Singkat
Simulasi energi bangunan konvensional memakan waktu dan membutuhkan perangkat lunak khusus. Pendekatan *machine learning* menawarkan estimasi beban termal yang jauh lebih cepat berdasarkan parameter desain fisik bangunan. Karena *Heating Load* dan *Cooling Load* berkorelasi sangat kuat (r = 0,9759), pemodelan dilakukan secara bersamaan dalam satu arsitektur *multi-output* daripada melatih dua model terpisah.

## Dataset
* **Sumber:** [UCI Energy Efficiency Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency) (768 sampel simulasi desain bangunan).
* **Fitur (8 variabel):** `Relative_Compactness`, `Surface_Area`, `Wall_Area`, `Roof_Area`, `Overall_Height`, `Orientation`, `Glazing_Area`, dan `Glazing_Area_Dist`.
* **Target (2 variabel):** `Heating_Load` (Y1) dan `Cooling_Load` (Y2).

## Alur Eksperimen
1. **Preprocessing (Split 80:20):**
   * **Regresi Linier Multivariat:** *One-Hot Encoding* untuk fitur kategorik, *StandardScaler*, serta eliminasi multikolinearitas (`Surface_Area` dan `Roof_Area` dihapus hingga seluruh VIF ≤ 10).
   * **Random Forest Multi-Output:** Menggunakan 8 fitur asli tanpa transformasi skala.
2. **Evaluasi & Validasi:** Pengujian dilakukan pada *test set* dan skema *10-Fold Cross-Validation*, dilanjutkan uji signifikansi perbedaan performa menggunakan *paired t-test* (alpha = 0,05).

## Ringkasan Hasil (Test Set)

| Metrik | Target | Regresi Linier Multivariat | Random Forest Multi-Output |
| :--- | :--- | :---: | :---: |
| **R²** | Heating Load | 0,9170 | **0,9976** |
| | Cooling Load | 0,8925 | **0,9608** |
| **RMSE** | Heating Load | 2,9419 | **0,4966** |
| | Cooling Load | 3,1560 | **1,9065** |
| **MAE** | Heating Load | 2,1966 | **0,3470** |
| | Cooling Load | 2,2289 | **1,1662** |

* **Performa Model:** **Random Forest Multi-Output** unggul signifikan secara statistik (p < 0,001) pada seluruh metrik karena mampu menangkap pola non-linier yang gagal dipenuhi oleh regresi linier.
* **Fitur Paling Berpengaruh:** Kelompok geometri bangunan mendominasi prediksi (>91% kontribusi *feature importance*), terutama `Relative_Compactness` dan `Overall_Height`, sedangkan orientasi bangunan (`Orientation`) hampir tidak berpengaruh.

## Tim Penyusun (Kelompok 2 Kelas 2025B)
* Abdullah Daffa Ad Dien Robbaanii 
* Dimas Prabowo Adi Nugroho 
* Reandra Ilham Firmansah 
