# Prediksi Nilai CO dari Data Sensor Gas Menggunakan Machine Learning

## Ringkasan Proyek

Proyek ini merupakan implementasi machine learning untuk memprediksi nilai `COValue` berdasarkan data pemantauan lingkungan dan pembacaan sensor gas. Proyek dikembangkan sebagai bagian dari tugas mata kuliah Pengantar Kecerdasan Buatan pada semester 4.

Dataset yang digunakan adalah *Single Elder Home Monitoring: Gas and Position*, yang terdiri dari 416.153 pengamatan selama periode November 2019 hingga Februari 2020.

Dalam proyek ini, dilakukan eksplorasi data dan pengujian dua algoritma regresi, yaitu Linear Regression dan Decision Tree Regression. Eksperimen juga mencakup analisis kualitas data, korelasi antarfitur, multikolinearitas, serta pengujian beberapa kombinasi fitur sensor untuk mengetahui pengaruhnya terhadap hasil prediksi.

Performa model dievaluasi menggunakan Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), dan R-squared (R²).

## Tujuan

- Memahami struktur, karakteristik, dan kualitas dataset sensor gas.
- Melakukan Exploratory Data Analysis (EDA) untuk mengidentifikasi pola dan hubungan antarvariabel.
- Menganalisis pengaruh kombinasi fitur sensor terhadap hasil prediksi.
- Mengimplementasikan Linear Regression dan Decision Tree Regression untuk memprediksi `COValue`.
- Melakukan evaluasi dan membandingkan hasil eksperimen kedua model menggunakan metrik regresi.
- Memahami performa dan keterbatasan model berdasarkan hasil pengujian.

## Dataset dan Fitur

Dataset yang digunakan dalam proyek ini adalah *Single Elder Home Monitoring: Gas and Position*, yang berisi data pemantauan lingkungan dan pembacaan sensor gas. Dataset terdiri dari 416.153 observasi dengan 10 kolom, mencakup periode 6 November 2019 hingga 13 Februari 2020.

Variabel target yang digunakan adalah `COValue`, sedangkan fitur prediktor terdiri dari:

- `temperature`: suhu lingkungan.
- `humidity`: kelembapan lingkungan.
- `CO2CosIRValue`: pembacaan sensor CO2.
- `CO2MG811Value`: pembacaan sensor CO2.
- `MOX1`, `MOX2`, `MOX3`, dan `MOX4`: pembacaan sensor gas MOX.

Sebelum pemodelan, dilakukan pemeriksaan kualitas data untuk mengetahui tipe data, nilai kosong, duplikasi, serta karakteristik statistik setiap variabel. Hasil pemeriksaan awal menunjukkan tidak terdapat nilai kosong maupun baris duplikat.

### Pengelompokan Fitur

Untuk mengetahui pengaruh kombinasi sensor terhadap hasil prediksi, eksperimen menggunakan lima kelompok fitur:

| Kelompok | Kombinasi Fitur |
|---|---|
| A - All Features | Seluruh delapan fitur prediktor |
| B - Base Sensors | Temperature, Humidity, CO2CosIRValue, CO2MG811Value, MOX1 |
| C - Base + MOX2 | Sensor dasar ditambah MOX2 |
| D - Base + MOX3 | Sensor dasar ditambah MOX3 |
| E - Base + MOX4 | Sensor dasar ditambah MOX4 |

Pengelompokan tersebut digunakan untuk menguji bagaimana penggunaan seluruh sensor maupun kombinasi sensor tertentu berkaitan dengan performa model regresi.

## Metode

### 1. Exploratory Data Analysis (EDA)

Exploratory Data Analysis dilakukan untuk memahami karakteristik dataset sebelum membangun model. Analisis meliputi pemeriksaan struktur data, statistik deskriptif, distribusi `COValue`, korelasi antarvariabel, serta perubahan nilai target berdasarkan waktu.

Selain itu, metode Interquartile Range (IQR) digunakan untuk mengidentifikasi calon outlier. Hasil analisis menunjukkan sebanyak 21.701 pengamatan atau sekitar 5,21% teridentifikasi sebagai calon outlier. Pengamatan tersebut tetap dipertahankan karena nilai ekstrem belum tentu menunjukkan kesalahan pencatatan.

### 2. Analisis Korelasi dan Multikolinearitas

Analisis korelasi Pearson dilakukan untuk mengetahui hubungan antara fitur prediktor dan variabel target `COValue`.

Selanjutnya, Variance Inflation Factor (VIF) digunakan untuk memeriksa multikolinearitas antarfitur. Analisis ini menjadi salah satu pertimbangan dalam mengeksplorasi kombinasi fitur, terutama karena beberapa sensor MOX menunjukkan hubungan yang kuat satu sama lain.

### 3. Data Splitting

Dataset diurutkan berdasarkan waktu sebelum dilakukan pembagian data. Pendekatan ini digunakan agar data pengujian berasal dari periode yang lebih baru dibandingkan data pelatihan.

Pembagian data dilakukan secara kronologis dengan komposisi:

| Data | Jumlah Observasi | Proporsi |
|---|---:|---:|
| Training | 266.337 | 64% |
| Validation | 66.585 | 16% |
| Testing | 83.231 | 20% |
| **Total** | **416.153** | **100%** |

Data training dan validation digunakan dalam proses pengembangan serta pemilihan konfigurasi model, sedangkan data testing digunakan untuk mengevaluasi performa konfigurasi terpilih pada periode pengujian.

### 4. Model Development

Dua algoritma regresi digunakan dalam proyek ini, yaitu:

**a. Linear Regression**

Linear Regression digunakan untuk memodelkan hubungan antara variabel prediktor dan target `COValue`. Eksperimen dilakukan dengan lima kelompok fitur yang telah ditentukan untuk mengetahui kombinasi fitur yang memberikan performa terbaik pada data validation.

**b. Decision Tree Regression**

Decision Tree Regression digunakan sebagai model pembanding untuk mempelajari hubungan antara fitur sensor dan nilai target melalui struktur pohon keputusan. Eksperimen dilakukan menggunakan kelompok fitur yang sama, kemudian dilanjutkan dengan hyperparameter tuning untuk mengevaluasi konfigurasi model dan menentukan parameter yang memberikan performa terbaik pada validation.

### 5. Model Evaluation

Evaluasi performa model dilakukan menggunakan empat metrik regresi:

- **Mean Absolute Error (MAE):** mengukur rata-rata nilai absolut kesalahan prediksi.
- **Mean Squared Error (MSE):** mengukur rata-rata kuadrat kesalahan prediksi.
- **Root Mean Squared Error (RMSE):** mengukur akar dari rata-rata kuadrat kesalahan prediksi.
- **R-squared (R²):** mengukur proporsi variasi target yang dapat dijelaskan oleh model.

Pemilihan konfigurasi model dilakukan berdasarkan hasil validation, dengan RMSE sebagai metrik utama. Setelah konfigurasi terpilih, model dievaluasi menggunakan data testing untuk mengetahui performa prediksi pada periode yang tidak digunakan dalam proses pelatihan.

Selain evaluasi numerik, visualisasi Actual vs Predicted dan residual digunakan untuk membantu memahami pola kesalahan prediksi masing-masing model.

## Hasil Eksperimen

### 1. Hasil Linear Regression

Berdasarkan lima kombinasi fitur yang diuji, konfigurasi sensor dasar dengan penambahan `MOX3` memperoleh hasil validation terbaik. Model menghasilkan MAE sebesar 16,8619, MSE sebesar 496,4452, RMSE sebesar 22,2810, dan R² sebesar 0,1656.

Hasil ini menunjukkan bahwa penambahan `MOX3` pada kelompok sensor dasar memberikan performa terbaik di antara kombinasi fitur Linear Regression yang diuji.

### 2. Hasil Decision Tree Regression

Pada eksperimen Decision Tree Regression, dilakukan pengujian kombinasi fitur dan hyperparameter tuning untuk menentukan konfigurasi model terbaik berdasarkan RMSE validation.

Konfigurasi terbaik diperoleh menggunakan seluruh fitur sensor (All Features) dengan `max_depth=5`, menghasilkan RMSE sebesar 18,9050 dan R² sebesar 0,3993.

### 3. Perbandingan Hasil Validation

Berdasarkan hasil pemilihan konfigurasi terbaik masing-masing model, diperoleh perbandingan berikut:

| Algoritma | Kombinasi Fitur | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| Linear Regression | Base + MOX3 | 16,8619 | 22,2810 | 0,1656 |
| Decision Tree | All Features | 17,8420* | 18,9050 | 0,3993 |

*Catatan: MAE Decision Tree perlu dipastikan berasal dari konfigurasi setelah tuning sebelum angka ini dijadikan hasil final.*

Kedua model menghasilkan kombinasi fitur terbaik yang berbeda. Oleh karena itu, perbandingan ini menggambarkan performa konfigurasi terpilih masing-masing model, bukan pengaruh algoritma secara terpisah.

### 4. Evaluasi pada Data Testing

Setelah konfigurasi terbaik ditentukan berdasarkan data validation, kedua model dievaluasi menggunakan data testing yang terdiri dari 83.231 observasi.

| Algoritma | Kombinasi Fitur | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| Linear Regression | Base + MOX3 | 21,8612 | 28,2595 | -0,5688 |
| Decision Tree | All Features | 10,2291 | 16,7667 | 0,4478 |

Pada data testing, konfigurasi Decision Tree menghasilkan nilai RMSE yang lebih rendah dibandingkan konfigurasi Linear Regression. Hasil ini menunjukkan bahwa konfigurasi Decision Tree terpilih memberikan hasil prediksi yang lebih baik pada periode pengujian dalam eksperimen ini.

Sementara itu, nilai R² negatif pada Linear Regression menunjukkan bahwa prediksinya pada data testing lebih buruk dibandingkan baseline konstan yang menggunakan rata-rata nilai aktual testing.

Perlu diperhatikan bahwa kedua konfigurasi menggunakan kombinasi fitur berbeda, sehingga hasil tersebut tidak dapat digunakan untuk menyimpulkan keunggulan algoritma secara universal.

## Kesimpulan

Berdasarkan eksperimen yang telah dilakukan, Linear Regression dan Decision Tree Regression menunjukkan hasil prediksi yang berbeda dalam memperkirakan nilai `COValue` berdasarkan data sensor gas.

Pada Linear Regression, kombinasi fitur sensor dasar dengan penambahan `MOX3` menghasilkan performa validation terbaik, dengan RMSE sebesar 22,2810 dan R² sebesar 0,1656. Namun, pada data testing, model memperoleh RMSE sebesar 28,2595 dan R² sebesar -0,5688. Hasil ini menunjukkan bahwa kemampuan prediksi Linear Regression masih terbatas pada periode pengujian.

Sementara itu, Decision Tree Regression memperoleh performa validation terbaik menggunakan seluruh fitur sensor dengan `max_depth=5`, menghasilkan RMSE sebesar 18,9050 dan R² sebesar 0,3993. Pada data testing, model menghasilkan RMSE sebesar 16,7667 dan R² sebesar 0,4478.

Berdasarkan hasil pengujian tersebut, konfigurasi Decision Tree Regression memberikan performa prediksi yang lebih baik dibandingkan konfigurasi Linear Regression terpilih pada data testing yang digunakan. Namun, kedua model menggunakan kombinasi fitur yang berbeda, sehingga hasil ini menggambarkan perbandingan konfigurasi eksperimen dan bukan kesimpulan bahwa Decision Tree selalu lebih unggul dalam semua kondisi.

Melalui proyek ini, diperoleh pemahaman mengenai proses eksplorasi data, analisis hubungan antarfitur, pemilihan kombinasi fitur, penerapan algoritma regresi, hyperparameter tuning, serta evaluasi performa model machine learning.

## Limitations and Future Improvements

Beberapa keterbatasan yang ditemukan selama pengerjaan proyek ini antara lain:

1. **Keterbatasan performa model:** Hasil Linear Regression pada data testing menunjukkan nilai R² negatif, sedangkan performa kedua model masih bergantung pada karakteristik data yang digunakan.

2. **Perbedaan kombinasi fitur:** Kedua algoritma menghasilkan kombinasi fitur terbaik yang berbeda. Oleh karena itu, perbandingan performa model belum sepenuhnya mengisolasi pengaruh algoritma terhadap hasil prediksi.

3. **Keterbatasan pembagian data:** Evaluasi menggunakan satu pembagian data berdasarkan urutan waktu. Pengujian pada beberapa periode waktu lain diperlukan untuk mengetahui konsistensi performa model.

4. **Analisis fitur:** Analisis korelasi dan multikolinearitas masih memiliki keterbatasan karena sebagian proses eksplorasi menggunakan data di luar training internal. Pemilihan fitur pada eksperimen berikutnya dapat dilakukan dengan prosedur yang lebih ketat untuk menghindari potensi data leakage.

5. **Keterbatasan dataset:** Eksperimen menggunakan dataset pemantauan lingkungan tertentu, sehingga hasilnya belum dapat digeneralisasikan ke perangkat sensor dan kondisi lingkungan yang berbeda. Satuan serta kalibrasi fisik `COValue` juga masih perlu dikonfirmasi dari dokumentasi sumber dataset.

### Future Improvements

Beberapa pengembangan yang dapat dilakukan pada penelitian selanjutnya meliputi:

- Mengeksplorasi kombinasi fitur dan karakteristik sensor yang berbeda.
- Melakukan evaluasi menggunakan beberapa pembagian data berdasarkan waktu.
- Menerapkan pendekatan validasi yang lebih ketat untuk proses pemilihan fitur dan model.
- Mengeksplorasi algoritma regresi lain sebagai pengembangan dari eksperimen awal.
- Melakukan analisis lebih lanjut terhadap kesalahan prediksi, khususnya pada nilai target yang ekstrem.