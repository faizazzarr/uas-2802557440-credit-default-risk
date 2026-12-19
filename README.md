# final_project_enterprise_analytics
# Step 1. Business Case and Key Questions

## 1.1 Organisasi dan Stakeholder
**Organisasi:** bank penerbit kartu kredit di Taiwan.
**Stakeholder:** Head of Credit Risk & Collections, yang memutuskan nasabah mana yang ditindak lebih awal.

## 1.2 Problem Statement
Sekitar 22% nasabah kartu kredit dalam data gagal membayar pada bulan berikutnya. Tim penagihan memiliki kapasitas terbatas sehingga tidak bisa menghubungi semua nasabah. Bank perlu mengetahui siapa yang paling berisiko dan menentukan nasabah mana yang diprioritaskan untuk tindakan dini.

## 1.3 Key Questions
| Jenis | Pertanyaan |
|---|---|
| Descriptive | Kelompok nasabah mana (status pembayaran, limit, usia, pendidikan) yang tingkat gagal bayarnya paling tinggi? |
| Predictive | Berapa probabilitas nasabah gagal bayar bulan depan, dan fitur apa yang paling berpengaruh? |
| Prescriptive | Pada ambang probabilitas berapa nasabah sebaiknya ditandai untuk penagihan dini agar total biaya bank paling rendah? |

## 1.4 Kecocokan dan Keterbatasan Dataset
**Cocok karena:** 30.000 nasabah, target jelas (`default payment next month`), dan ada riwayat pembayaran 6 bulan.
**Keterbatasan:** data satu bank di Taiwan tahun 2005, hanya nasabah yang sudah disetujui, tidak ada data pendapatan, dan biaya penagihan tidak ada di data (dipakai asumsi).
