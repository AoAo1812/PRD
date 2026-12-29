# Bagian 4 — Aturan Bisnis dan Alur

> Indeks: [Daftar Isi](../README.md) · Sebelumnya: [Bagian 3 — Kebutuhan Fungsional](../03-kebutuhan-fungsional/README.md) · Berikutnya: [Bagian 5 — Data, API, dan Keamanan](../05-data-api-dan-keamanan/README.md)

## 9. Status Laporan dan Aturan Bisnis

Status yang berlaku: **Menunggu Verifikasi**, **Diverifikasi**, **Dalam Proses**, **Selesai**, dan **Ditolak**.

| ID | Aturan |
| --- | --- |
| BR-01 | Status awal setiap laporan baru adalah Menunggu Verifikasi. |
| BR-02 | Hanya Admin yang dapat mengubah status atau menambahkan catatan tindak lanjut. |
| BR-03 | Penolakan wajib menyertakan alasan yang dapat dilihat pelapor. |
| BR-04 | Perubahan menjadi Selesai wajib menyertakan hasil penanganan. |
| BR-05 | Setiap perubahan status menambahkan satu baris riwayat; riwayat sebelumnya tidak ditimpa atau dihapus. |
| BR-06 | Catatan tindak lanjut disimpan terpisah dari riwayat status, kecuali Admin juga melakukan perubahan status pada saat yang sama. |
| BR-07 | Notifikasi dibuat untuk mahasiswa pemilik laporan pada saat laporan berubah status atau mendapat catatan tindak lanjut. |
| BR-08 | Mahasiswa hanya dapat membaca, mencari, atau membuka laporan miliknya sendiri. Admin dapat membuka seluruh laporan. |
| BR-09 | Semua aksi pengelolaan dicatat menggunakan akun Admin yang melakukan aksi; sistem tidak menyimpan perubahan seolah-olah dilakukan oleh petugas lain. |
| BR-10 | Kategori yang digunakan laporan tidak dapat dihapus. Admin dapat mengubah nama/deskripsi tanpa mengubah riwayat laporan. |

Transisi yang diizinkan harus mencakup alur normal Menunggu Verifikasi → Diverifikasi → Dalam Proses → Selesai. Admin dapat menolak laporan dari tahap verifikasi. Kebijakan transisi lain (misalnya membuka kembali laporan Selesai) belum ditetapkan dan memerlukan keputusan produk.

## 10. Alur Utama

### 10.1 Mahasiswa Mengirim Laporan

1. Mahasiswa login dan membuka Buat Laporan.
2. Mahasiswa mengisi judul, kategori, lokasi, dan deskripsi; foto dapat ditambahkan sebagai bukti.
3. Sistem memvalidasi data dan lampiran.
4. Sistem menyimpan laporan dengan status Menunggu Verifikasi, mencatat riwayat awal, dan membuat notifikasi untuk Admin.
5. Sistem menampilkan nomor laporan dan laporan muncul pada riwayat mahasiswa.

### 10.2 Admin Meninjau dan Menangani Laporan

1. Admin membuka Data Laporan dan memfilter atau mencari laporan.
2. Admin memeriksa deskripsi, lokasi, kategori, dan foto.
3. Admin memverifikasi laporan atau menolaknya dengan alasan.
4. Untuk laporan yang diterima, Admin mencatat tindak lanjut dan memperbarui status sesuai perkembangan.
5. Saat penanganan selesai, Admin mengisi hasil penanganan sebelum menyimpan status Selesai.
6. Sistem menyimpan riwayat dan mengirim notifikasi kepada mahasiswa.

### 10.3 Mahasiswa Memantau Perkembangan

1. Mahasiswa membuka Riwayat Laporan atau Notifikasi.
2. Mahasiswa memilih laporan terkait.
3. Sistem menampilkan status terkini, riwayat perubahan, tindak lanjut, alasan penolakan atau hasil penanganan.
