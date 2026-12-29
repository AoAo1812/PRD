# Bagian 6 — Non-Fungsional dan Notifikasi

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 5 — Data, API, dan Keamanan](../05-data-api-dan-keamanan/README.md) · Berikutnya: [Bagian 7 — Acceptance Criteria, Pengujian, dan Definition of Done](../07-ac-pengujian-dan-dod/README.md)

## 15. Kebutuhan Non-Fungsional

| ID | Kebutuhan |
| --- | --- |
| NFR-01 | Antarmuka berbahasa Indonesia, responsif pada ponsel dan desktop, dan memberi umpan balik untuk loading, sukses, serta gagal. |
| NFR-02 | Halaman utama, dashboard, formulir, tabel, dan detail dapat digunakan dengan navigasi keyboard dasar serta label form yang jelas. |
| NFR-03 | Sistem tidak menampilkan error mentah, stack trace, hash password, atau token reset yang sudah tidak diperlukan. |
| NFR-04 | Operasi laporan, status, riwayat, tindak lanjut, dan notifikasi konsisten; penyimpanan transaksi tidak meninggalkan status parsial. |
| NFR-05 | Foto dikompresi atau disajikan sesuai kebijakan penyimpanan agar waktu muat tetap wajar, tanpa mengubah bukti asli secara tidak terduga. |
| NFR-06 | Penyimpanan, pencadangan, retensi, dan pemulihan data ditentukan sebelum produksi. |
| NFR-07 | Arsitektur memisahkan antarmuka mahasiswa, antarmuka Admin, API/server actions, autentikasi, dan lapisan data. |

## 16. Notifikasi, Statistik, dan Rekap

- Sistem membuat notifikasi Admin ketika laporan baru diterima.
- Sistem membuat notifikasi mahasiswa saat status berubah dan saat Admin menambahkan tindak lanjut.
- Statistik landing dan dashboard dihitung dari data yang tersimpan, bukan angka statis.
- Rekap Admin menyediakan filter periode dan kategori serta jumlah menurut setiap status.
- Ekspor/cetak mengikuti filter aktif. Format ekspor final (CSV, PDF, atau keduanya) perlu disepakati.
