Hotel Booking Cancellation Prediction
📌 Latar Belakang

Industri perhotelan global menghadapi tantangan serius dari tingginya tingkat pembatalan reservasi (18%–42% secara global).
Pada kasus hotel di Portugal, tingkat pembatalan historis mencapai 37%, bahkan naik hingga 41% saat high season.

Dampak bisnis dari pembatalan tinggi:

1. Finansial: revenue hilang karena kamar kosong.
2. Operasional: stok makanan terbuang, jadwal housekeeping tidak efisien.
3. Strategis: penalti dari OTA → ranking turun → visibilitas berkurang.

Model prediksi ini bertujuan membantu Revenue Manager membuat keputusan berbasis data untuk menekan tingkat pembatalan.

🎯 Problem Statement

Bagaimana hotel dapat mengidentifikasi faktor-faktor utama yang memengaruhi pembatalan reservasi serta mengenali karakteristik pelanggan, sehingga strategi bisnis dapat diarahkan untuk:

Menekan cancellation rate,

Meningkatkan occupancy rate,

Mengoptimalkan revenue.

Target bisnis:

Menurunkan cancel rate dari 37% → ≤20%

Potensi tambahan revenue >2 juta USD/tahun

📊 Dataset

Sumber: Hotel Booking Demand Dataset – Kaggle

Jumlah data: ~119 ribu reservasi

Jumlah variabel: 32 fitur

Target: is_canceled (1 = cancel, 0 = tidak cancel)

Beberapa fitur penting:

hotel (City / Resort)

lead_time (hari antara booking–check-in)

market_segment, distribution_channel

deposit_type, previous_cancellations

adr (Average Daily Rate)

total_of_special_requests

🔎 Analytic Approach

Data Preprocessing

Cleaning: duplikasi, missing values, data leakage

Feature engineering: stay_length, party_size

Transformasi: imputasi, scaling, one-hot encoding

Exploratory Data Analysis (EDA)

Descriptive analysis: pola pembatalan per hotel, segmen, musim

Inferential analysis: uji statistik (t-test, chi-square)

Modeling

Logistic Regression

Decision Tree

Random Forest

Cross-validation, hyperparameter tuning, benchmarking

Evaluation Metrics

Confusion Matrix, Recall, Precision, F1-score, ROC-AUC

Fokus: minimalkan False Negative (FN) karena berdampak langsung ke revenue

Interpretation & Insights

Feature importance (Random Forest)

Coefficient analysis (Logistic Regression)

Business Recommendation

Kebijakan deposit dinamis

Strategi overbooking terkendali

Targeted marketing berdasarkan segmentasi risiko

📈 Hasil Utama

Model Random Forest memberikan performa terbaik (ROC-AUC & Recall tertinggi).

Fitur paling berpengaruh terhadap pembatalan:

lead_time

deposit_type

previous_cancellations

adr

market_segment

👤 Stakeholder Utama

Revenue Manager → memanfaatkan model prediksi untuk mengelola:

Pricing strategy

Kebijakan deposit

Overbooking level

Hubungan dengan OTA

Link Tableau : https://public.tableau.com/app/profile/syahida.salsabila/viz/InsightPembatalanReservasiHoteluntukStrategiMitigasi-KelompokBetaFinalProjectJCDSOL-202/Dashboard1?publish=yes


⚠️ Limitasi

Data hanya mencakup Portugal (2015–2017).

Belum mempertimbangkan faktor eksternal (kompetitor, event, cuaca).

Model belum di-deploy real-time (masih analisis offline).
