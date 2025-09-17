# Analisis Faktor-Faktor yang Memengaruhi Gaji Pekerjaan AI
## Project overview
Proyek ini bertujuan untuk menganalisis dan mengidentifikasi faktor-faktor utama yang memengaruhi gaji di pasar kerja bidang AI dan machine learning. Menggunakan dataset simulasi yang komprehensif, saya mengeksplorasi hubungan antara gaji (salary_usd) dengan beberapa variabel kunci seperti tingkat pengalaman, lokasi perusahaan, ukuran perusahaan, dan tingkat pendidikan.

Analisis ini menggunakan metode visualisasi data, khususnya boxplot, untuk membandingkan distribusi gaji di berbagai kategori. Hasilnya memberikan wawasan berharga bagi para profesional AI yang ingin merencanakan karier, serta bagi perusahaan yang ingin memahami tren kompensasi di pasar global.

## Raw dataset link
Judul Dataset: Global AI Job Market & Salary Trends 2025 

Link: https://www.kaggle.com/datasets/bismasajjad/global-ai-job-market-and-salary-trends-2025?select=ai_job_dataset1.csv 

## Insight & findings
1. Tingkat Pengalaman
- Gaji meningkat seiring dengan tingkat pengalaman.
- Tingkat Executive (EX) memiliki gaji tertinggi.

2. Tingkat Pendidikan
- Gelar pendidikan yang lebih tinggi cenderung berkorelasi dengan gaji yang lebih tinggi.
- Gelar PhD memiliki gaji rata-rata tertinggi.

3. Lokasi Perusahaan
- Lokasi geografis memiliki pengaruh besar terhadap gaji.
- Gaji rata-rata tertinggi cenderung berada di negara-negara maju seperti Amerika Serikat dan Jepang.

4. Rasio Kerja Jarak Jauh
- Terdapat korelasi positif antara rasio kerja jarak jauh dan gaji.
- Pekerja fully remote (100%) cenderung memiliki gaji yang sedikit lebih tinggi daripada pekerja on-site.

5. Tipe Pekerjaan & Ukuran Perusahaan
- Pekerjaan full-time (FT) memiliki gaji median yang jauh lebih tinggi.
- Perusahaan Large (L) menawarkan gaji tertinggi, diikuti oleh Medium (M) dan Small (S).

## AI support explanation
- Automasi Analisis: Menggunakan langchain_experimental.agents.agent_toolkits.pandas.base untuk secara otomatis menghasilkan kode Python dan menjalankan analisis data.
- Generasi Kode: Model AI IBM Granite 3.3 8B Instruct (melalui Replicate) digunakan untuk menulis skrip pandas dan matplotlib yang diperlukan untuk eksplorasi data.
- Sintesis Wawasan: Model ini menginterpretasi hasil dari visualisasi dan statistik untuk menyimpulkan temuan dan merumuskan rekomendasi, yang sangat mempercepat proses analisis.
