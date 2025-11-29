# California Housing - Median Income Prediction

## Kelompok

1. Rajendra Fawwaz Nartin (23051130036)
2. Muhammad Bayu Suma Pratama (23051130056)
3. Ridwandanu Maulana (23051130057)

## Project Introduction

### Business Problem Understanding

**Context**

California merupakan salah satu wilayah dengan pertumbuhan ekonomi paling dinamis di Amerika Serikat, ditandai dengan tingginya mobilitas penduduk, perkembangan industri, serta perbedaan tingkat penghasilan antarwilayah yang cukup signifikan. Variasi pendapatan masyarakat di berbagai kota dan distrik di California berdampak besar terhadap sejumlah aspek strategis, seperti harga properti, kualitas fasilitas umum, tingkat pendidikan, hingga potensi investasi.

Dataset California Housing menyediakan informasi demografis dan karakteristik lingkungan yang mencerminkan kondisi sosial-ekonomi suatu wilayah, seperti jumlah penduduk, usia median bangunan, jumlah rumah tangga, total kamar, hingga kedekatan lokasi dengan laut (ocean proximity). Salah satu variabel terpenting dalam dataset ini adalah Median Income, yang menjadi indikator fundamental dalam memahami daya beli dan kesejahteraan masyarakat pada suatu area.

Memahami serta memprediksi nilai Median Income dapat membantu berbagai pihak, seperti pemerintah, perusahaan real estate, institusi keuangan, dan peneliti dalam membuat keputusan berbasis data yang lebih akurat.

**Problem Statement**

Dalam perencanaan pembangunan wilayah dan analisis ekonomi lokal, informasi mengenai distribusi pendapatan sangat dibutuhkan. Namun, pengumpulan data pendapatan seringkali memakan biaya besar, memerlukan survei langsung, dan tidak dapat dilakukan pada skala luas secara cepat.

Oleh karena itu, muncul pertanyaan utama:

- **Apakah mungkin membangun model machine learning yang mampu memprediksi Median Income berdasarkan variabel demografis dan geografis yang tersedia?**

Apakah fitur-fitur dalam dataset seperti total kamar, jumlah penduduk, jumlah rumah tangga, usia rumah, hingga faktor geografis bisa digunakan untuk menghasilkan estimasi pendapatan yang akurat?

**Goals**

Tujuan dari proyek ini adalah:

1. Membangun model prediksi MedianIncome menggunakan teknik machine learning berbasis regresi.
2. Mengidentifikasi fitur apa saja yang paling memengaruhi prediksi pendapatan.
3. Menghasilkan model terbaik yang dapat memberikan estimasi akurat untuk keperluan analisis ekonomi dan perencanaan wilayah.
4. Menyediakan insight berbasis data mengenai hubungan antara kondisi lingkungan dan tingkat pendapatan masyarakat.

**Analytic Approach**

Pendekatan analitik yang digunakan meliputi beberapa tahapan utama:

1. **Data Understanding**  
   Melakukan eksplorasi data (EDA), memahami distribusi variabel, korelasi antar fitur, serta mempelajari potensi pola awal dalam data.

2. **Data Preprocessing**  
   Meliputi penanganan missing value, outlier, encoding variabel kategorikal, scaling fitur numerik, dan pembagian data menjadi train-test split.

3. **Modeling**  
   Mengembangkan beberapa model regresi seperti Linear Regression dan Random Forest untuk memprediksi Median Income.

4. **Model Evaluation & Analytics**  
   Menilai performa model menggunakan metrik regresi dan melakukan interpretasi terhadap perilaku model melalui feature importance, residual analysis, dan komparasi model.

Dengan pendekatan tersebut, proyek ini diharapkan dapat menghasilkan model prediksi yang robust, terukur, dan memberikan insight interpretatif.

## Struktur Proyek

Proyek ini mencakup beberapa tahapan utama:

- **Data Understanding**: Eksplorasi awal dataset
- **Preprocessing**: Data cleaning, feature selection, dan feature engineering
- **Modeling**: Linear Regression dan Random Forest Regressor
- **Analytics**: Evaluasi model menggunakan MAE, RMSE, R² Score
- **Conclusion**: Kesimpulan dari hasil analisis
- **Recommendation**: Saran pengembangan lebih lanjut

## Dataset

Dataset yang digunakan adalah **California Housing Dataset** yang berisi informasi demografis dan geografis wilayah di California, dengan target prediksi **Median Income**.

### Fitur Utama:

- `longitude`, `latitude`: Koordinat geografis
- `housing_median_age`: Usia median bangunan
- `total_rooms`, `total_bedrooms`: Jumlah ruangan
- `population`: Jumlah penduduk
- `households`: Jumlah rumah tangga
- `ocean_proximity`: Kedekatan dengan laut (kategorikal)
- `median_income`: Target prediksi (pendapatan median)

## Hasil Utama

- Model **Random Forest Regressor** memberikan performa terbaik dengan **R² Score ~0.80**
- Fitur paling berpengaruh: `bedrooms_per_room`
- Model berhasil memprediksi median income dengan akurasi tinggi dan stabil

## File Output

- `best_model_random_forest.pkl`: Model terbaik yang telah disimpan untuk deployment

## Cara Menjalankan

1. Clone repository ini
2. Install dependencies yang diperlukan
3. Jalankan notebook `Capstone_Project_Kelompok_1.ipynb`
4. Model yang telah disimpan dapat di-load menggunakan `pickle`

## Teknologi yang Digunakan

- Python 3.x
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Pickle (untuk menyimpan model)
