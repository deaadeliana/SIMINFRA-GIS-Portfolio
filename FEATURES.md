# SIMINFRA — Dokumentasi Pengembangan Fitur

> Dokumentasi portofolio kontribusi saya pada pengembangan fitur **Peta Rencana Pola Ruang RTRW** di SIMINFRA Kabupaten Grobogan selama magang sebagai Web Developer.

## Daftar Isi

- [Latar Belakang Proyek](#latar-belakang-proyek)
- [1. Fitur Peta Interaktif (Halaman Pengunjung)](#1-fitur-peta-interaktif-halaman-pengunjung)
- [2. Fitur Administrator](#2-fitur-administrator)
- [3. Teknologi yang Digunakan](#3-teknologi-yang-digunakan)
- [4. Metode Pengembangan](#4-metode-pengembangan)
- [5. Pengalaman Teknis](#5-pengalaman-teknis)
- [Informasi Repository](#informasi-repository)

---

## Latar Belakang Proyek

SIMINFRA merupakan Sistem Informasi Geografis (SIG) berbasis web yang dikembangkan untuk mendukung visualisasi dan pengelolaan data spasial di Kabupaten Grobogan.

Selama magang sebagai Web Developer, saya berkontribusi dalam penyempurnaan fitur yang telah tersedia serta pengembangan fungsionalitas tambahan pada halaman pengunjung dan halaman administrator, khususnya pada modul Peta Rencana Pola Ruang RTRW.

Pengembangan dilakukan dengan memperhatikan kebutuhan pengguna, kinerja sistem, kemudahan pengelolaan data, dan pengalaman pengguna saat berinteraksi dengan peta.

---

## 1. Fitur Peta Interaktif (Halaman Pengunjung)

### Pemuatan Layer secara Asinkron

Pengunjung dapat mengaktifkan beberapa layer spasial tanpa harus menunggu layer sebelumnya selesai dimuat. Sistem membatasi **maksimal 3 layer yang diproses bersamaan**, sementara layer lainnya menunggu giliran, sehingga halaman tetap responsif.

Selama proses berlangsung, panel status menampilkan jumlah layer yang **selesai**, **sedang dimuat**, dan **menunggu**, beserta progres setiap layer.

![Beberapa layer selesai dimuat secara asinkron](images/images/01-pemuatan-layer-asinkron.png)

### Pengelolaan Layer Aktif

- **Batas layer aktif:** paling banyak **5 layer aktif** secara bersamaan. Jika batas tercapai, sistem menampilkan pemberitahuan *"Batas Layer Aktif Tercapai"* agar pengunjung menonaktifkan salah satu layer terlebih dahulu.
- **Nonaktifkan Semua:** tombol di bagian bawah panel Layer Peta untuk menonaktifkan seluruh layer aktif dalam satu klik. Layer tertentu tetap bisa dinonaktifkan satu per satu melalui tombol toggle.

![Pemberitahuan batas 5 layer aktif dan indikator pemuatan](images/images/02-batas-layer-aktif.png)

### Legenda Peta Dinamis

Legenda menampilkan warna atau simbol beserta nama setiap layer yang sedang aktif. Legenda diperbarui otomatis saat layer diaktifkan atau dinonaktifkan, dan dapat diciutkan agar tidak menutupi peta (lihat gambar di atas).

### Pencarian Lokasi di Kabupaten Grobogan

Pencarian lokasi memprioritaskan hasil di wilayah Kabupaten Grobogan. Hasil yang berada di luar wilayah diberi label **"Di luar Grobogan"**.

![Hasil pencarian dengan label Di luar Grobogan](images/images/03-pencarian-lokasi.png)

Jika pengunjung tetap memilih lokasi di luar Kabupaten Grobogan, sistem menampilkan pemberitahuan dan menyediakan tombol **Kembali ke Grobogan** untuk mengembalikan tampilan peta ke wilayah Grobogan.

![Pemberitahuan lokasi di luar Grobogan dan tombol Kembali ke Grobogan](images/images/04-lokasi-di-luar-grobogan.png)

### Penyesuaian Panel saat Street View

Saat Street View aktif, panel Layer Peta disembunyikan agar kontrol untuk kembali ke peta tetap terlihat, lalu panel ditampilkan kembali setelah Street View ditutup.

### Detail Metadata Dataset

Setiap layer memiliki tautan **Lihat metadata** pada panel Layer Peta. Pengunjung dapat membuka halaman detail metadata untuk dataset berstatus *public*, yang memuat informasi identifikasi dataset, informasi spasial, informasi file, informasi dataset, serta informasi penanggung jawab.

---

## 2. Fitur Administrator

### Pengelolaan Data Peta

- Data peta dikelompokkan berdasarkan **Jenis Peta** (Batas Administrasi, Jaringan Jalan, Peta Pola Ruang), dan menu yang sedang dibuka diberi penanda aktif.
- Pencarian data melalui kolom **Cari Peta** serta penyaringan berdasarkan **Jenis Peta** dan **Status** (*public/private*).
- Tabel menampilkan ukuran file dan tanggal unggah. Tombol aksi **Kelola Layer**, **Metadata**, **Edit**, dan **Hapus** diberi jarak dan warna berbeda untuk mengurangi risiko salah klik.

![Pencarian dan penyaringan data peta di halaman admin](images/images/05-admin-pencarian-filter-data-peta.png)

### Tambah dan Import Peta dalam Satu Formulir

Admin dapat mengisi informasi peta, mengatur tampilan layer (warna area dan garis), melengkapi metadata, dan mengunggah file GeoJSON dalam satu formulir, baik melalui halaman **Tambah Peta** maupun **Import Peta**.

![Formulir Tambah Peta](images/images/06-admin-tambah-peta.png)

![Formulir Import Peta](images/images/07-admin-import-peta.png)

### Edit Peta dan Validasi Data

Melalui halaman **Edit Peta**, admin dapat memperbarui informasi peta, tampilan layer, dan file GeoJSON. Sebelum data disimpan, sistem:

- memastikan seluruh kolom wajib telah diisi atau dipilih, dan
- memeriksa duplikasi nama peta, dengan pilihan **Gunakan Nama Lain** jika nama sudah digunakan.

### Kelola Layer dan Pencarian Simbol

Admin dapat mengatur layer peta melalui menu **Kelola Layer** dan mencari simbol melalui kolom pencarian pada panel **Simbol Tersedia**.

### Pengelolaan Metadata Spasial

Admin dapat menambah, melihat, dan memperbarui metadata peta secara terstruktur, meliputi:

- identifikasi dataset (judul, kategori, wilayah, abstrak, kata kunci, lisensi, sumber),
- informasi spasial,
- informasi file,
- informasi dataset (tujuan penggunaan, kualitas data), dan
- informasi penanggung jawab.

Judul, kategori, dan status publikasi terisi otomatis mengikuti data peta. Metadata dataset *public* kemudian ditampilkan pada halaman pengunjung.

### Soft Delete dan Pemulihan Data

- Penghapusan didahului **dialog konfirmasi** yang menampilkan nama peta, jenis peta, status, dan file, serta pemberitahuan bahwa data masih dapat dipulihkan.
- Data yang dihapus tidak langsung hilang, tetapi dipindahkan ke halaman **Data Terhapus**.
- Di halaman tersebut admin dapat **Pulihkan** data atau **Hapus Permanen**. Data yang sudah berada di Data Terhapus selama **30 hari** dihapus permanen secara otomatis.

![Halaman Data Terhapus dengan pemberitahuan penghapusan otomatis 30 hari](images/images/08-admin-data-terhapus.png)

---

## 3. Teknologi yang Digunakan

| Bagian | Teknologi |
| --- | --- |
| Backend | PHP, CodeIgniter 3 |
| Frontend | HTML, CSS, JavaScript, jQuery |
| Database | MySQL |
| Pemetaan | Google Maps JavaScript API, GeoJSON |

---

## 4. Metode Pengembangan

Pengembangan menggunakan pendekatan **Rapid Application Development (RAD)** yang menekankan pengembangan bertahap dan penyempurnaan berdasarkan kebutuhan pengguna.

Tahapan yang dilakukan meliputi analisis kebutuhan, perancangan sistem, implementasi fitur, pengujian fungsional, serta perbaikan berdasarkan hasil evaluasi, secara iteratif.

---

## 5. Pengalaman Teknis

Kegiatan magang ini memberikan pengalaman praktis dalam memelihara, mengembangkan, dan menyempurnakan aplikasi web yang sudah berjalan, antara lain:

- mengembangkan *controller* dan *view* pada CodeIgniter 3,
- mengelola database MySQL,
- mengimplementasikan interaksi antarmuka menggunakan JavaScript dan jQuery,
- mengembangkan fitur peta interaktif dengan Google Maps JavaScript API dan data GeoJSON, serta
- melakukan identifikasi masalah, *debugging*, dan pengujian fungsional.

Pengalaman ini meningkatkan pemahaman saya tentang pengembangan aplikasi web, khususnya dalam pengelolaan data spasial dan penyempurnaan fungsionalitas sistem.

---

## Informasi Repository

Repository ini merupakan dokumentasi portofolio pribadi yang menjelaskan pengalaman dan kontribusi saya dalam pengembangan SIMINFRA selama magang.

Source code asli, database internal, dan sumber daya proyek yang bersifat terbatas **tidak dipublikasikan** tanpa persetujuan pihak terkait. Tangkapan layar telah dipotong agar tidak menampilkan alamat server internal maupun data uji.

---

| | |
| --- | --- |
| **Pengembang** | Dea Adeliana Putri |
| **Peran** | Web Developer Intern |
| **Tempat Magang** | CV Trainit Cipta Informatika |
| **Proyek** | SIMINFRA Kabupaten Grobogan |
| **Periode** | Agustus – November 2026 |
| **Teknologi** | PHP · CodeIgniter 3 · JavaScript · MySQL · Google Maps API |
