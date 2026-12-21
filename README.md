# Early-Warning Credit Card Default Prediction and Cost-Based Collection Prioritization for a Taiwanese Bank

## 1. Identitas
- **Nama:** Faiza Rasyid
- **NIM:** 2802557440
- **Kelas:** LA18
- **Mata kuliah:** Enterprise Analytics - ISYS6933003

## 2. Ringkasan Kasus
Sebuah bank penerbit kartu kredit di Taiwan memiliki tim penagihan dengan kapasitas terbatas, sehingga tidak dapat menghubungi semua nasabah, sementara sekitar 22% nasabah gagal membayar pada bulan berikutnya. Project ini memakai data 30.000 nasabah (April-September 2005) untuk (1) menunjukkan kelompok nasabah yang paling berisiko, (2) memprediksi risiko gagal bayar dengan Logistic Regression (baseline) dan Random Forest (pembanding), dan (3) menentukan ambang skor risiko yang membuat total biaya penagihan paling rendah. Pada data uji (6.000 nasabah), Logistic Regression dengan ambang skor 0,5 menandai 1.594 nasabah dan mendeteksi 56,2% nasabah yang gagal bayar, dengan penghematan biaya 32,2% dibanding tidak menindak siapa pun (asumsi biaya kerugian : kontak = 5 : 1, dengan uji sensitivitas pada rasio 3 dan 10). Hasilnya disajikan dalam dashboard Tableau Public.

## 3. Dataset dan Lisensi
- **Dataset:** Default of Credit Card Clients (I-Cheng Yeh), UCI Machine Learning Repository
- **URL:** https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Sitasi:** Yeh, I. (2009). *Default of Credit Card Clients* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H
- **Berkas di repo:** `data/raw/default_of_credit_card_clients.xls` (tidak diubah). Data bersih dan hasil prediksi ada di `data/processed/`.

## 4. Key Questions
| Jenis | Pertanyaan |
|---|---|
| Descriptive | Kelompok nasabah mana (status pembayaran, limit, usia, pendidikan) yang tingkat gagal bayarnya paling tinggi? |
| Predictive | Berapa probabilitas nasabah gagal bayar bulan depan, dan fitur apa yang paling berpengaruh? |
| Prescriptive | Pada ambang skor risiko berapa nasabah sebaiknya ditandai untuk penagihan dini agar total biaya bank paling rendah? |

**Temuan utama**
- **Descriptive:** Nasabah yang terlambat 2 bulan atau lebih pada pembayaran terakhir gagal bayar sekitar 69-72%, sekitar 3 kali rata-rata (22,1%).
- **Predictive:** ROC-AUC Logistic Regression 0,744 dan Random Forest 0,760. Fitur terkait keterlambatan paling berpengaruh. Logistic Regression dipilih sebagai model final.
- **Prescriptive:** Ambang skor 0,5 memberi biaya terendah (hemat 32,2% dibanding tidak menindak dan 25,0% dibanding menindak semua nasabah).

## 5. Dashboard
**Link:** https://public.tableau.com/app/profile/faiza.rasyid/viz/Early-WarningCreditCardDefaultDashboard/Dashboard

![Dashboard](dashboard/screenshots/Dashboard_Default_Credit.png)

## 6. Struktur Repo dan Cara Menjalankan Notebook
```
├── README.md
├── report/                      laporan akhir
├── notebook/2802557440_analysis.ipynb
├── dashboard/screenshots/
├── data/raw/                    data mentah
├── data/processed/              data bersih dan hasil prediksi
├── pipeline/data_pipeline.png
└── requirements.txt
```

**Cara menjalankan (disarankan di Google Colab):**
1. Klik tombol berikut: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/faizazzarr/uas-2802557440-credit-default-risk/blob/main/notebook/2802557440_analysis.ipynb)
2. Pilih **Runtime → Run all**. Sel pertama meng-clone repo ini, sehingga data terbaca lewat path relatif (`../data/raw/...`).
3. Random seed ditetapkan (`random_state=42`). Versi library ada di `requirements.txt`.

## 7. Penggunaan AI
Saya menggunakan **Claude (Anthropic)** untuk: membantu merancang langkah analisis dan memilih metode, menulis dan memperbaiki kode (pandas, scikit-learn, matplotlib), menyusun draf teks penjelasan di notebook dan README, serta memandu pembuatan dashboard Tableau. Semua kode saya jalankan sendiri dan seluruh angka berasal dari output notebook.

**Prompt:**
1. "Bantu aku mengerjakan project ini dari awal sampai selesai. Aku ingin dipandu step by step supaya lebih mudah memahami apa yang harus dikerjakan di setiap tahap. Pastikan juga semua pengerjaan tetap sesuai dengan instruksi dan ketentuan dari dosen."
2. "Bantu aku menggunakan GitHub untuk mengelola project ini, mulai dari upload file, membuat folder, mengedit atau mengganti file, sampai melakukan commit dan push. Jelaskan langkah-langkahnya dengan sederhana dan sesuaikan dengan tampilan GitHub yang aku kirim lewat screenshot."
3. Bantu aku membuat dan memperbaiki coding Python di Google Colab. Berikan kode yang lengkap, bisa langsung dijalankan, dan jelaskan bagian-bagian pentingnya dengan bahasa yang mudah dipahami. Pastikan juga kodenya tetap nyambung dengan proses dan variabel yang sudah digunakan sebelumnya.
4. Bantu aku mengecek dan memperbaiki dashboard yang sedang aku buat di Tableau. Berikan saran mengenai pemilihan chart, KPI, filter, tata letak, warna, dan hal-hal lain yang perlu diperbaiki supaya dashboard terlihat lebih rapi, menarik, mudah dipahami, dan profesional saat dipresentasikan.

**Yang saya ubah dari output AI:** 
1. Saya menjalankan seluruh kode sendiri di Google Colab dan memeriksa angka pada teks dengan output notebook.
2. Saya memutuskan sendiri untuk mempertahankan baris duplikat dan tagihan negatif
3. Memilih Logistic Regression sebagai model final berdasarkan total biaya terendah
4. Menyederhanakan cakupan project
