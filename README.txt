Prediksi Customer Churn Berbasis Segmentasi RFM dengan Optimasi Threshold pada E-Commerce

1. Deskripsi Proyek

Proyek ini merupakan studi kasus sains data pada dataset Online Retail
II dari UCI Machine Learning Repository. Penelitian menggabungkan
segmentasi pelanggan berbasis Recency, Frequency, Monetary (RFM) dengan
prediksi customer churn dan optimasi keputusan retensi berdasarkan
estimasi Expected Net Retention Value (ENRV).

Tujuan utamanya adalah: 
1. Mengidentifikasi karakteristik pelanggan dan
perbedaan risiko churn pada setiap segmen RFM. 
2. Membangun model untuk memprediksi customer churn. 
3. Membandingkan keputusan retensiberdasarkan threshold klasifikasi dan estimasi nilai ekonomi retensi.

2. Informasi Dataset
-   Nama dataset: Online Retail II
-   Sumber: UCI Machine Learning Repository https://archive.ics.uci.edu/dataset/502/online+retail+ii
-   Sheet yang digunakan: Year 2009-2010 dan Year 2010-2011
-   Dataset hasil rekayasa fitur: customer_rfm_churn_dataset.csv
-   File dataset untuk notebook pemodelan:customer_rfm_churn_dataset.csv

Notebook EDA menggabungkan dua sheet, melakukan pemeriksaan dan
pembersihan data, kemudian membentuk fitur RFM serta label churn.
Notebook pemodelan membaca dataset hasil tersebut.

3. Metodologi

3.1 Data preparation, EDA, dan feature engineering
Dikerjakan pada 01_Data_EDA.ipynb: 
- Membaca dan menggabungkan kedua sheet Online Retail II. 
- Memeriksa kualitas data, missing values,duplikasi, pembatalan transaksi, dan retur. 
- Melakukan exploratory data analysis (EDA). 
- Membentuk fitur Recency, Frequency, dan Monetary. 
- Membuat label churn untuk horizon 60, 90, dan 120 hari; horizon 90 hari menjadi definisi utama. 
- Membentuk snapshot observasi bergeser dan melakukan pembagian data secara temporal dengan pemeriksaan potensi data leakage. 
- Menyimpan dataset RFM dan hasil audit ke folder
output_data_eda/.

3.2 Segmentasi dan prediksi churn
Dikerjakan pada 02_Modeling_Churn.ipynb: 
- Melakukan segmentasi pelanggan menggunakan K
- Means berdasarkan fitur RFM yang ditransformasi dan distandardisasi. 
- Membandingkan fitur RFM dengan RFM+Segmen. 
- Membandingkan Logistic Regression, Random Forest, dan XGBoost. 
- Melakukan tuning dan validasi temporal. 
- Memilih model berdasarkan PR-AUC validation. 
- Mengevaluasi kalibrasi probabilitas dan menggunakan SHAP untuk interpretasi model. 
- Mengevaluasi performa pada data test, melakukan robustness check untuk horizon churn 60 dan 120 hari, serta menganalisis temporal drift. 
- Mengoptimalkan keputusan retensi menggunakan threshold default, threshold berbasis F1, threshold global
berbasis ENRV, dan aturan ENRV individual.

4. Struktur Folder
Struktur berikut disarankan agar kedua notebook dapat dijalankan secara
berurutan:

    Proyek Segmentasi RFM dan Prediksi Churn/
    ├── online_retail_II.xlsx
    ├── 01_Data_EDA.ipynb
    ├── 02_Modeling_Churn.ipynb
    ├── output_data_eda/
    │   ├── customer_rfm_churn_dataset.csv
    ├── output_modeling/
    ├── requirements.txt
    └── README.md

Folder dan file di dalam output_data_eda/ serta output_modeling/ dibuat
oleh notebook ketika dijalankan.

5. Cara Menjalankan Proyek
5.1 Persiapan

1.  Pastikan Python tersedia. Notebook yang disediakan mencatat kernel Python 3.12.2.
2.  Letakkan online_retail_II.xlsx di folder yang sama dengan notebook 01.
3.  Instal library yang tercantum di requirements.txt.
    python -m pip install -r requirements.txt

4.  Jalankan Jupyter Notebook/Vscode:
    jupyter notebook / Vscode

5.2 Urutan menjalankan notebook
1.  Buka dan jalankan seluruh sel 01_Data_EDA.ipynb dari atas ke bawah.
3.  Buka dan jalankan seluruh sel 02_Modeling_Churn.ipynb dari atas ke
    bawah. 
Jika notebook dijalankan dari direktori berbeda, sesuaikan DATA_PATH
agar menunjuk ke lokasi file yang benar.

