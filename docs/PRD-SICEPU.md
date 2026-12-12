# PRD SICEPU

## Sistem Informasi Pelaporan Kerusakan Fasilitas Kampus

Dokumen ini menetapkan kebutuhan produk SICEPU untuk pelaporan dan pengelolaan kerusakan fasilitas kampus. Mahasiswa mengirim serta memantau laporan; Admin memverifikasi dan mencatat seluruh tindak lanjut sampai laporan selesai atau ditolak. Tidak ada peran petugas penanganan yang terpisah.

## 1. Informasi Dokumen

| Item | Isi |
| --- | --- |
| ID | PRD-SICEPU |
| Versi | 0.2.0 |
| Status | Draf untuk ditinjau |
| Tanggal | 2026-12-12 |
| Pemilik produk | Belum ditentukan |
| Pengguna utama | Mahasiswa dan Admin |
| Produk | Sistem Informasi Pelaporan Kerusakan Fasilitas Kampus |
| Dokumen sumber | PRD SICEPU; PRD-001 Billing Account Ledger Camaba; PRD-002 Feature-Dependent Integration Gating |

### 1.1 Riwayat Revisi

| Versi | Tanggal | Perubahan |
| --- | --- | --- |
| 0.1.0 | Sebelumnya | Kebutuhan awal SICEPU: halaman mahasiswa, admin, laporan, kategori, status, dan notifikasi. |
| 0.2.0 | 2026-12-12 | Disusun ulang dengan informasi dokumen, tujuan terukur, scope, kebutuhan ber-ID, aturan bisnis, alur, skema data, acceptance criteria, Definition of Done, dan pertanyaan terbuka. Ruang lingkup dan dua peran utama dipertahankan. |

## 2. Ringkasan

SICEPU menyediakan satu alur terpusat untuk melaporkan kerusakan fasilitas kampus dan mengikuti penanganannya. Mahasiswa membuat akun, mengirim laporan beserta foto, lalu melihat status, riwayat, dan catatan Admin. Admin mengelola kategori, memverifikasi laporan, mencatat tindak lanjut, memperbarui status, dan memasukkan alasan penolakan atau hasil penanganan.

Setiap laporan memiliki identitas, pelapor, kategori, lokasi, status terkini, riwayat perubahan, dan catatan penanganan. Perubahan status yang dilakukan Admin tercatat dan memicu notifikasi kepada mahasiswa yang membuat laporan.

## 3. Latar Belakang dan Masalah

Pelaporan kerusakan yang disampaikan secara terpisah menyulitkan mahasiswa mengetahui apakah laporan sudah diterima dan menyulitkan kampus menelusuri tindak lanjutnya. Informasi lokasi, bukti foto, kategori, keputusan, dan hasil penanganan dapat tersebar di banyak kanal.

SICEPU menyatukan data tersebut dalam satu sistem. Mahasiswa dapat melihat perkembangan laporan miliknya. Admin memiliki satu ruang kerja untuk meninjau laporan dan mencatat hasil penanganan. Sistem tidak menetapkan akun petugas terpisah; koordinasi yang dicatat untuk pelapor dilakukan oleh Admin.

## 4. Tujuan dan Ukuran Keberhasilan

| ID | Tujuan | Ukuran keberhasilan |
| --- | --- | --- |
| G-01 | Laporan dapat dikirim dengan informasi yang cukup untuk ditinjau. | Laporan menyimpan judul, kategori, lokasi, deskripsi, pelapor, waktu, dan foto opsional. |
| G-02 | Mahasiswa dapat memantau laporan miliknya. | Daftar dan detail laporan menampilkan status terbaru, riwayat, serta catatan yang tersedia. |
| G-03 | Admin dapat mengelola siklus laporan secara tertelusur. | Verifikasi, penolakan, tindak lanjut, dan penyelesaian tercatat beserta waktu dan Admin pelaksana. |
| G-04 | Perubahan yang relevan sampai kepada pelapor. | Perubahan status dan tindak lanjut menghasilkan notifikasi untuk mahasiswa pemilik laporan. |
| G-05 | Admin dapat memahami beban laporan. | Dashboard dan rekap menampilkan total laporan menurut status, kategori, dan periode yang dipilih. |

## 5. Ruang Lingkup

### 5.1 Termasuk

- Landing page SICEPU, informasi fitur, FAQ, statistik, alur penggunaan, dan formulir kontak.
- Pendaftaran mahasiswa, login berdasarkan peran, pemulihan password, logout, dan pengelolaan profil.
- Dashboard mahasiswa, pengiriman laporan, foto bukti, pencarian dan filter riwayat, detail, serta notifikasi.
- Login dan dashboard Admin.
- Verifikasi atau penolakan laporan, pencatatan tindak lanjut, perubahan status, hasil penanganan, dan notifikasi.
- CRUD kategori fasilitas, daftar mahasiswa, arsip riwayat laporan, dan rekapitulasi.
- Validasi sisi server, pembatasan tipe dan ukuran foto, proteksi halaman/aksi berbasis peran, dan pesan kesalahan yang dapat dipahami.

### 5.2 Tidak Termasuk pada Rilis Ini

- Akun atau dashboard petugas penanganan yang terpisah dari Admin.
- Aplikasi native Android/iOS.
- Penugasan otomatis kepada unit atau teknisi.
- Integrasi email/SMS/push pihak ketiga, kecuali kemudian disetujui sebagai kebutuhan tersendiri.
- Penentuan SLA atau tenggat penyelesaian yang mengikat.

## 6. Pengguna dan Hak Akses

| Peran | Tujuan | Hak utama |
| --- | --- | --- |
| Mahasiswa | Melaporkan kerusakan dan mengikuti perkembangannya. | Mengelola profil sendiri, mengirim laporan, melihat hanya laporan milik sendiri, membaca notifikasi sendiri, dan mengubah password. |
| Admin | Mengelola laporan dan data pendukung SICEPU. | Melihat seluruh laporan, mengubah status, mencatat tindak lanjut, mengelola kategori, melihat daftar mahasiswa, mengakses rekap, dan mengelola profil Admin. |

Tidak ada peran Petugas. Semua perubahan status, catatan tindak lanjut, alasan penolakan, dan hasil penanganan yang terlihat pelapor dicatat dengan identitas Admin yang melakukan perubahan.

## 7. User Story

- **US-01** Sebagai mahasiswa, saya ingin membuat akun agar dapat melaporkan kerusakan atas nama saya.
- **US-02** Sebagai mahasiswa, saya ingin menyertakan kategori, lokasi, deskripsi, dan foto agar Admin memahami kerusakan.
- **US-03** Sebagai mahasiswa, saya ingin mencari laporan dan melihat detailnya agar dapat mengetahui status dan tindak lanjut.
- **US-04** Sebagai mahasiswa, saya ingin menerima notifikasi ketika laporan berubah agar tidak perlu memeriksa sistem berulang kali.
- **US-05** Sebagai Admin, saya ingin memverifikasi atau menolak laporan dengan alasan agar keputusan dapat dipahami dan ditelusuri.
- **US-06** Sebagai Admin, saya ingin mencatat koordinasi dan perkembangan agar pelapor memperoleh informasi yang akurat.
- **US-07** Sebagai Admin, saya ingin mencatat hasil sebelum menandai laporan selesai agar hasil penanganan tidak kosong.
- **US-08** Sebagai Admin, saya ingin mengelola kategori, melihat data mahasiswa, dan memfilter rekap agar informasi laporan dapat dikelola dan ditinjau.

## 8. Kebutuhan Fungsional

### 8.1 Informasi Publik dan Kontak

| ID | Kebutuhan |
| --- | --- |
| FR-001 | Sistem menampilkan nama dan identitas SICEPU, Home, Features, FAQ, Contact, serta tombol Login dan Register. |
| FR-002 | Landing page menjelaskan fitur pelaporan, pemantauan, analitik, keamanan, unggah foto, dan akses perangkat mobile. |
| FR-003 | Landing page menampilkan statistik, alur penggunaan, testimoni, FAQ, dan footer. Nilai statistik bersumber dari data sistem. |
| FR-004 | Form kontak menerima nama, email, subjek, pesan, dan waktu pengiriman, lalu menyimpan pesan ke `pesan_kontak`. |

### 8.2 Autentikasi dan Profil

| ID | Kebutuhan |
| --- | --- |
| FR-005 | Mahasiswa dapat mendaftar dengan nama, NIM, email, email cadangan, password, dan konfirmasi password. Sistem memvalidasi kelengkapan, format, keunikan email/NIM, dan kesesuaian password. |
| FR-006 | Mahasiswa dapat login menggunakan email dan password. Opsi Remember Me memperpanjang masa sesi sesuai kebijakan sesi yang ditetapkan. |
| FR-007 | Admin dapat login dengan email dan password. Sistem menolak akun yang bukan berperan Admin pada halaman login Admin. |
| FR-008 | Sistem menyediakan Forgot Password dan reset password melalui token terbatas masa berlaku. Token hanya dapat digunakan satu kali. Pengiriman token melalui email memerlukan konfigurasi layanan email. |
| FR-009 | Pengguna dapat logout dengan konfirmasi. Sesi dihapus setelah logout. |
| FR-010 | Mahasiswa dan Admin dapat melihat serta mengubah data profil yang diizinkan, dan mengubah password setelah memverifikasi password saat ini. |

### 8.3 Fitur Mahasiswa

| ID | Kebutuhan |
| --- | --- |
| FR-011 | Dashboard mahasiswa menampilkan nama pengguna, jumlah seluruh laporan, jumlah Menunggu Verifikasi, Dalam Proses, dan Selesai, laporan terbaru, serta akses Buat Laporan. |
| FR-012 | Form laporan menerima judul, kategori fasilitas, lokasi, deskripsi, dan maksimal empat foto bukti opsional. Kategori berasal dari data kategori aktif. |
| FR-013 | Sistem memvalidasi foto berdasarkan tipe JPG, PNG, atau WEBP dan ukuran maksimal 5 MB per foto. Sistem menampilkan pratinjau sebelum pengiriman. |
| FR-014 | Laporan yang berhasil dikirim memperoleh nomor laporan, waktu pengiriman, status awal Menunggu Verifikasi, satu catatan awal pada riwayat status, dan notifikasi untuk Admin. |
| FR-015 | Riwayat mahasiswa hanya menampilkan laporan milik akun tersebut dan menyediakan pencarian, filter status, kategori, serta akses Detail. |
| FR-016 | Detail laporan menampilkan seluruh data laporan, foto, status terkini, riwayat status, catatan tindak lanjut, alasan penolakan jika ada, dan hasil penanganan jika selesai. |
| FR-017 | Halaman Notifikasi menampilkan judul/nomor laporan, pesan, waktu, status dibaca, dan tautan ke detail. Mahasiswa dapat menandai notifikasi sebagai dibaca. |

### 8.4 Fitur Admin

| ID | Kebutuhan |
| --- | --- |
| FR-018 | Dashboard Admin menampilkan seluruh laporan dan jumlah menurut Menunggu Verifikasi, Diverifikasi, Dalam Proses, Selesai, dan Ditolak, serta daftar laporan terbaru. |
| FR-019 | Data Laporan menyediakan pencarian, filter status dan kategori, tabel hasil, detail, serta pagination. |
| FR-020 | Untuk laporan Menunggu Verifikasi, Admin dapat memverifikasi menjadi Diverifikasi atau menolak dengan alasan yang wajib diisi. |
| FR-021 | Admin dapat menambahkan catatan tindak lanjut dan tanggal pencatatannya. Catatan ditampilkan pada detail laporan dan menghasilkan notifikasi kepada mahasiswa. |
| FR-022 | Admin dapat memperbarui status laporan. Setiap perubahan mencatat Admin, status, keterangan, dan waktu pada `riwayat_status`, kemudian mengirim notifikasi kepada mahasiswa. |
| FR-023 | Status Selesai hanya dapat disimpan jika hasil penanganan telah diisi. Hasil ditampilkan kepada mahasiswa. |
| FR-024 | Admin dapat mengelola kategori dengan menambah, mengubah, dan menghapus. Sistem mencegah penghapusan kategori yang masih dipakai laporan. |
| FR-025 | Data Mahasiswa menyediakan pencarian nama/NIM, daftar akun, jumlah mahasiswa, dan tanggal pendaftaran. |
| FR-026 | Riwayat Laporan Admin menyediakan pencarian serta filter status, kategori, dan rentang tanggal untuk laporan yang telah dikelola. |
| FR-027 | Rekapitulasi menyediakan filter periode dan kategori, jumlah keseluruhan, jumlah per status, grafik distribusi per kategori, tabel laporan, dan ekspor/cetak. |
| FR-028 | Halaman Notifikasi Admin menampilkan laporan baru, badge belum dibaca, tautan ke detail, dan tindakan tandai dibaca. |
| FR-029 | Dashboard Admin menyediakan halaman Profil Admin, edit profil, ubah password, dan logout. |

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

## 11. Data dan Relasi

| Entitas | Atribut utama | Relasi dan kegunaan |
| --- | --- | --- |
| `pengguna` | `id_pengguna`, `nama`, `nim`, `email`, `email_cadangan`, `password`, `nomor_telepon`, `foto_profil`, `role`, `created_at` | Mahasiswa membuat laporan; Admin membuat riwayat status dan tindak lanjut. `role` bernilai `mahasiswa` atau `admin`. Password disimpan dalam bentuk hash. |
| `reset_password` | `id_reset`, `id_pengguna`, `token`, `kedaluwarsa_at`, `sudah_dipakai` | Token terhubung ke pengguna dan hanya berlaku dalam masa yang ditentukan. |
| `kategori` | `id_kategori`, `nama_kategori`, `deskripsi` | Satu kategori dapat digunakan banyak laporan. |
| `laporan` | `id_laporan`, `id_pengguna`, `id_kategori`, `judul`, `lokasi`, `deskripsi`, `status`, `tanggal_lapor`, `diperbarui_at` | Terhubung ke pelapor dan kategori. Menjadi induk foto, riwayat status, tindak lanjut, dan notifikasi. |
| `foto_laporan` | `id_foto`, `id_laporan`, `file_path` | Satu laporan dapat memiliki nol sampai empat foto. |
| `riwayat_status` | `id_riwayat`, `id_laporan`, `id_pengguna`, `status`, `keterangan`, `waktu` | Catatan perubahan status; `id_pengguna` menunjuk Admin, dan dapat kosong untuk status awal sistem. |
| `tindak_lanjut` | `id_tindak_lanjut`, `id_laporan`, `id_pengguna`, `catatan`, `tanggal` | Catatan perkembangan yang ditambahkan Admin. |
| `notifikasi` | `id_notifikasi`, `id_pengguna`, `id_laporan`, `pesan`, `sudah_dibaca`, `waktu` | Notifikasi ditujukan ke Admin atau mahasiswa terkait laporan. |
| `pesan_kontak` | `id_pesan`, `nama`, `email`, `subjek`, `pesan`, `dikirim_at` | Data mandiri dari formulir Contact. |

Semua relasi menggunakan foreign key. Penghapusan kategori yang direferensikan laporan ditolak. Kebijakan retensi dan penghapusan akun/laporan masih perlu diputuskan sebelum implementasi produksi.

## 12. API dan Kontrak Sistem

Nama path berikut bersifat rancangan kebutuhan dan dapat disesuaikan dengan konvensi stack yang dipilih.

| Area | Operasi yang diperlukan | Otorisasi |
| --- | --- | --- |
| Autentikasi | Register, login mahasiswa/Admin, logout, permintaan reset, penggunaan token reset | Publik atau akun sesuai operasi |
| Profil | Baca/perbarui profil, ubah password | Pengguna terautentikasi; hanya profil sendiri |
| Kategori publik | Daftar kategori aktif | Publik atau mahasiswa |
| Laporan | Buat, daftar, detail, pencarian, filter, pagination | Mahasiswa hanya data sendiri; Admin semua data |
| Pengelolaan laporan | Verifikasi/tolak, tambah tindak lanjut, ubah status, hasil penanganan | Admin |
| Notifikasi | Daftar, tandai dibaca, tandai semua dibaca | Pemilik notifikasi |
| Kategori Admin | Daftar, tambah, ubah, hapus | Admin |
| Data mahasiswa | Daftar, cari, detail | Admin |
| Rekap | Filter periode/kategori, metrik dan tabel | Admin |
| Kontak | Kirim pesan kontak | Publik |

Kegagalan validasi dan otorisasi harus menghasilkan respons terstruktur dengan pesan yang dapat dipahami pengguna. Stack dan format kontrak HTTP final ditentukan pada tahap keputusan teknis.

## 13. Validasi dan Penanganan Tidak Normal

- Judul, kategori, lokasi, dan deskripsi wajib diisi; panjang minimum/maksimum ditetapkan dan divalidasi di klien serta server.
- Format email, keunikan email/NIM, kecocokan password, dan izin role divalidasi di server.
- Foto dibatasi JPG/PNG/WEBP, maksimal 5 MB per foto, paling banyak empat berkas. Berkas yang ditolak tidak disimpan.
- Admin tidak dapat menolak laporan tanpa alasan atau menyelesaikan laporan tanpa hasil penanganan.
- Permintaan perubahan serentak tidak boleh menimpa riwayat yang sudah tercatat; perubahan ditolak atau diselesaikan secara transaksional.
- Token reset yang kedaluwarsa atau telah dipakai ditolak.
- Pengguna tanpa sesi diarahkan ke login. Mahasiswa yang mencoba aksi Admin menerima penolakan akses; Admin yang mencoba melihat laporan mahasiswa tetap mengikuti aturan akses yang berlaku untuk Admin.
- Gangguan penyimpanan, unggahan, atau notifikasi ditampilkan sebagai pesan ramah pengguna. Informasi stack trace atau rahasia sistem tidak ditampilkan.

## 14. Keamanan dan Privasi

- Seluruh halaman dan operasi dibatasi berdasarkan role `mahasiswa` atau `admin` di server, bukan hanya dengan menyembunyikan menu di browser.
- Mahasiswa hanya menerima data laporan, foto, dan notifikasi miliknya. Admin dapat mengakses data untuk pengelolaan.
- Password menggunakan algoritma hashing yang sesuai; token reset disimpan secara aman, dibatasi masa berlaku, dan sekali pakai.
- Sesi menggunakan cookie aman/HttpOnly atau mekanisme sesi setara; koneksi produksi menggunakan HTTPS.
- Input teks dibatasi panjangnya, dinormalisasi, dan di-escape saat ditampilkan untuk mencegah injeksi/XSS.
- Unggahan divalidasi dari tipe, ukuran, dan isi berkas; nama file disimpan secara aman dan tidak menerima path dari pengguna.
- Data kontak dan informasi akun hanya ditampilkan kepada peran yang membutuhkannya.
- Aktivitas perubahan status dan tindak lanjut dapat ditelusuri ke Admin, waktu, serta isi perubahan.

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

## 17. Acceptance Criteria

| ID | Kriteria penerimaan |
| --- | --- |
| AC-01 | Pengunjung dapat membaca landing page, membuka FAQ, dan mengirim form kontak yang valid. |
| AC-02 | Mahasiswa dapat mendaftar dan login; data tidak valid atau duplikat ditolak dengan pesan yang jelas. |
| AC-03 | Mahasiswa dapat mengirim laporan dengan foto valid; laporan tersimpan dengan status awal Menunggu Verifikasi dan terlihat di riwayatnya. |
| AC-04 | Mahasiswa tidak dapat melihat atau mengubah laporan milik mahasiswa lain, termasuk melalui URL atau permintaan API langsung. |
| AC-05 | Detail laporan menampilkan foto, status terkini, seluruh riwayat, catatan Admin, alasan penolakan, atau hasil penyelesaian sesuai keadaan laporan. |
| AC-06 | Admin dapat memverifikasi laporan dan perubahan tersebut muncul di riwayat serta notifikasi mahasiswa. |
| AC-07 | Sistem menolak penolakan tanpa alasan dan menolak status Selesai tanpa hasil penanganan. |
| AC-08 | Admin dapat menambah tindak lanjut; catatan tersimpan dengan Admin dan waktu serta memicu notifikasi mahasiswa. |
| AC-09 | Perubahan status yang sah tercatat tanpa menghapus riwayat sebelumnya. |
| AC-10 | CRUD kategori berjalan; kategori yang masih digunakan tidak dapat dihapus. |
| AC-11 | Pencarian, filter, pagination, rekap status/kategori/periode, dan ekspor menghasilkan data sesuai filter. |
| AC-12 | Reset password menolak token kedaluwarsa dan token yang sudah dipakai. |
| AC-13 | Akses tanpa sesi atau dengan role yang salah ditolak di sisi server. |
| AC-14 | Tampilan dan umpan balik dapat digunakan pada ukuran layar ponsel dan desktop. |

## 18. Strategi Pengujian

- **Unit:** validasi akun/laporan, aturan transisi status, kewajiban alasan/hasil, batas unggahan, token reset, dan perhitungan statistik.
- **Integrasi:** pembuatan laporan, relasi foto, notifikasi Admin, tindak lanjut Admin, riwayat perubahan, notifikasi mahasiswa, CRUD kategori, dan ekspor rekap.
- **Otorisasi:** uji mahasiswa mengakses data/aksi Admin, mahasiswa membuka laporan lain, akses tanpa sesi, dan Admin pada operasi mahasiswa.
- **Alur ujung ke ujung:** daftar → login → kirim laporan → verifikasi → tindak lanjut → Dalam Proses → Selesai → mahasiswa melihat hasil dan notifikasi; alur penolakan wajib mencakup alasan.
- **Antarmuka:** uji formulir invalid, loading/sukses/gagal, foto, pagination, filter, responsivitas, dan navigasi keyboard dasar.
- **Keamanan:** uji XSS pada teks yang disimpan, file yang tidak valid, batas ukuran, percobaan token ulang, dan akses foto.

## 19. Definition of Done

- [ ] Semua FR, BR, NFR, dan AC yang disepakati telah dipetakan ke implementasi.
- [ ] Role dan kepemilikan data diuji di sisi server.
- [ ] Perubahan status, tindak lanjut, dan notifikasi tersimpan konsisten serta dapat ditelusuri.
- [ ] Validasi lampiran dan validasi sisi server diterapkan.
- [ ] Semua halaman utama telah ditinjau di desktop dan ponsel.
- [ ] Seed mencakup akun Admin, akun mahasiswa, kategori, serta laporan contoh untuk kelima status.
- [ ] `.env.example`, dokumentasi setup, migrasi/skema, dan instruksi seed tersedia.
- [ ] Strategi backup, konfigurasi sesi produksi, HTTPS, dan pemulihan reset password disepakati sebelum rilis.

## 20. Dependensi dan Asumsi

### Dependensi

- Database relasional untuk data akun, laporan, status, tindak lanjut, foto, dan notifikasi.
- Penyimpanan berkas untuk foto bukti.
- Layanan email hanya jika reset password harus mengirim token melalui email.
- Mekanisme sesi dan konfigurasi HTTPS untuk deployment produksi.

### Asumsi

- Satu akun mahasiswa diidentifikasi secara unik dengan email dan NIM.
- Satu laporan memiliki satu kategori dan dapat memiliki nol sampai empat foto.
- Admin adalah satu-satunya peran yang mencatat penanganan dan hasil yang ditampilkan kepada pelapor.
- Isi foto dan laporan tidak dipublikasikan untuk pengguna umum.
- Status dapat diperbarui Admin dengan menjaga seluruh jejak perubahan.

## 21. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Foto berukuran besar atau berbahaya | Penyimpanan penuh atau berkas tidak aman | Batasi ukuran/jumlah, validasi isi, gunakan nama acak, dan batasi akses. |
| Perubahan status tanpa alasan/hasil | Pelapor tidak memahami keputusan atau hasil | Wajibkan alasan penolakan dan hasil sebelum status disimpan. |
| Mahasiswa mengakses laporan lain | Kebocoran data pribadi | Terapkan pemeriksaan role dan pemilik pada setiap operasi server. |
| Admin menjadi titik tunggal pencatatan | Tindak lanjut dapat tertunda saat Admin tidak tersedia | Tetapkan pemilik operasional dan prosedur penggantian Admin di tingkat kampus. |
| Email reset belum dikonfigurasi | Pengguna tidak dapat memulihkan akun secara mandiri | Tentukan penyedia email dan alur reset sebelum produksi. |
| Kebijakan transisi status belum lengkap | Status laporan berubah secara tidak konsisten | Putuskan transisi yang diizinkan dan kebijakan membuka kembali sebelum implementasi final. |

## 22. Keputusan dan Pertanyaan Terbuka

### Keputusan yang Sudah Ditetapkan

- Hanya ada dua role: mahasiswa dan Admin.
- Admin mencatat semua verifikasi, penolakan, tindak lanjut, dan hasil penanganan.
- Laporan baru berstatus Menunggu Verifikasi.
- Penolakan memerlukan alasan; penyelesaian memerlukan hasil penanganan.

### Pertanyaan yang Perlu Dijawab

1. Apakah NIM wajib untuk semua mahasiswa dan apakah formatnya dibatasi oleh institusi?
2. Apakah email harus diverifikasi sebelum mahasiswa dapat mengirim laporan?
3. Apa rentang status dan transisi yang diizinkan, termasuk kemungkinan membuka kembali laporan Selesai?
4. Apakah laporan Ditolak dapat diedit/dikirim ulang atau mahasiswa harus membuat laporan baru?
5. Berapa lama foto, akun, pesan kontak, dan riwayat laporan disimpan?
6. Apakah rekap diunduh sebagai CSV, PDF, atau keduanya?
7. Siapa pemilik produk, Admin operasional, dan penanggung jawab layanan email?
8. Stack final yang dipilih: Next.js/TypeScript dengan Prisma dan PostgreSQL/SQLite, atau alternatif yang disetujui?

## 23. Referensi

- **PRD-SICEPU** — sumber kebutuhan produk, peran, halaman, skema entitas, dan alur pelaporan kerusakan fasilitas kampus.
- **PRD-001 Billing Account Ledger Camaba** — acuan gaya dokumen ringkas: informasi dokumen, ringkasan, masalah, tujuan terukur, scope, pengguna, kebutuhan, aturan, acceptance criteria, Definition of Done, risiko, dan pertanyaan terbuka.
- **PRD-002 Feature-Dependent Integration Gating** — acuan kedalaman spesifikasi: kebutuhan ber-ID, proses, arsitektur/data, keamanan, kasus tidak normal, pengujian, acceptance criteria, dan rollout.
