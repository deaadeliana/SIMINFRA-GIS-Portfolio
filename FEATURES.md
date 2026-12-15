# SIMINFRA — Feature Documentation

Dokumentasi fitur pengembangan dan penyempurnaan Sistem Informasi Peta Infrastruktur (SIMINFRA) Kabupaten Grobogan, dengan fokus pada modul **Peta Rencana Pola Ruang RTRW**.

Dokumen ini menjelaskan fitur yang dikembangkan selama kegiatan magang sebagai Web Developer Intern di CV Trainit Cipta Informatika.

![Halaman Peta Pola Ruang](docs/images/01-pola-ruang-layer-aktif.png)

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Visitor Features](#2-visitor-features)
  - [2.1 Layer Selection and Loading](#21-layer-selection-and-loading)
  - [2.2 Layer Information](#22-layer-information)
  - [2.3 Navigation and Location Search](#23-navigation-and-location-search)
  - [2.4 Map Utilities](#24-map-utilities)
- [3. Administrator Features](#3-administrator-features)
  - [3.1 Map List and Publication Status](#31-map-list-and-publication-status)
  - [3.2 Map Creation and Editing](#32-map-creation-and-editing)
  - [3.3 Quality Control and Revision](#33-quality-control-and-revision)
  - [3.4 Data Deletion and Recovery](#34-data-deletion-and-recovery)
  - [3.5 Access Control](#35-access-control)
- [4. Technical Implementation](#4-technical-implementation)
- [5. Development Scope](#5-development-scope)

---

## 1. Overview

SIMINFRA merupakan aplikasi WebGIS yang menyediakan informasi geografis dan infrastruktur Kabupaten Grobogan melalui visualisasi peta interaktif.

Pengembangan yang didokumentasikan berfokus pada modul Peta Rencana Pola Ruang RTRW, yang menyajikan informasi peruntukan ruang berdasarkan dataset spasial.

Fitur aplikasi dibagi menjadi dua bagian:

| Modul | Jumlah Fitur | Fokus |
|---|---:|---|
| Halaman Pengunjung | 21 | Visualisasi, eksplorasi, dan pencarian informasi geografis |
| Halaman Administrator | 23 | Pengelolaan data, layer, metadata, dan publikasi peta |

Hanya peta berstatus **Tayang** dengan file yang tersedia yang dapat ditampilkan kepada pengunjung.

## 2. Visitor Features

Halaman pengunjung menyediakan fitur untuk mengeksplorasi informasi geografis melalui peta interaktif.

### 2.1 Layer Selection and Loading

Bagian ini berfokus pada pemilihan, pemuatan, dan pengelolaan layer spasial.

**1. Daftar Layer Berdasarkan Kelompok**

Layer ditampilkan dalam panel berdasarkan kelompok atau kategori pola ruang. Informasi yang ditampilkan meliputi nama layer, tahun data, dan ukuran file.

![Halaman Peta Pola Ruang dengan Beberapa Layer Aktif](docs/images/01-pola-ruang-layer-aktif.png)
*Gambar 1. Halaman Peta Pola Ruang dengan beberapa layer aktif*

**2. Filter Layer**

Pengunjung dapat mencari dan menyaring layer berdasarkan:
- Format file.
- Jenis geometri.
- Tema.
- Tahun data.

Pengunjung juga dapat mengurutkan daftar berdasarkan nama (A–Z) atau data terbaru. Pilihan filter disimpan berdasarkan jenis peta.

![Dialog Filter Layer](docs/images/02-filter-layer.png)
*Gambar 2. Dialog Filter Layer*

**3. Asynchronous Layer Loading**

Mengimplementasikan pemuatan beberapa layer secara asinkron sehingga pengunjung tidak perlu menunggu satu layer selesai sebelum mengaktifkan layer lainnya.

Sistem membatasi maksimal tiga proses pemuatan layer secara bersamaan. Layer lainnya akan masuk antrean pemuatan.

**4. Loading Progress Indicator**

Menampilkan informasi proses pemuatan layer yang mencakup:
- Jumlah layer yang berhasil dimuat.
- Jumlah layer yang sedang diproses.
- Jumlah layer yang menunggu antrean.
- Progres pemuatan setiap layer.

![Indikator Kemajuan Pemuatan Layer](docs/images/03-indikator-pemuatan.png)
*Gambar 3. Indikator Kemajuan Pemuatan Layer*

**5. Active Layer Limitation**

Menerapkan batas maksimal delapan layer aktif untuk menjaga pengelolaan tampilan peta.

Ketika batas tercapai, sistem menampilkan notifikasi bahwa jumlah layer aktif telah mencapai batas maksimum.

![Pemberitahuan Batas Layer Aktif Tercapai](docs/images/04-batas-layer-aktif.png)
*Gambar 4. Pemberitahuan Batas Layer Aktif Tercapai*

**6. Layer Deactivation**

Pengunjung dapat menonaktifkan layer melalui tombol toggle pada masing-masing layer.

Tersedia juga fungsi untuk menonaktifkan seluruh layer sekaligus melalui tombol Nonaktifkan Semua atau Hapus Semua.

![Tampilan Setelah Seluruh Layer Dinonaktifkan](docs/images/05-semua-layer-nonaktif.png)
*Gambar 5. Tampilan Setelah Seluruh Layer Dinonaktifkan*

### 2.2 Layer Information

Bagian ini berfokus pada penyajian informasi dan karakteristik data spasial.

**7. Dynamic Layer Legend**

Menyediakan legenda dinamis berdasarkan layer yang sedang aktif.

Informasi legenda diperbarui secara otomatis ketika layer diaktifkan atau dinonaktifkan. Panel legenda juga dapat diciutkan untuk memberikan ruang lebih luas pada peta.

**8. Object Attribute Information**

Menampilkan informasi atribut dari objek geografis yang dipilih pada peta.

Informasi ini membantu pengunjung memahami karakteristik objek berdasarkan data spasial yang tersedia.

![Atribut Objek pada Peta](docs/images/06-atribut-objek.png)
*Gambar 6. Atribut Objek pada Peta*

**9. Layer Symbology**

Menampilkan objek geografis menggunakan warna dan simbol sesuai konfigurasi simbologi yang ditetapkan oleh administrator.

**10. Layer Transparency and Zoom**

Menyediakan kontrol untuk:
- Mengatur tingkat transparansi masing-masing layer menggunakan slider.
- Memperbesar tampilan peta ke cakupan geografis layer yang dipilih.

**11. Dataset Metadata**

Menyediakan informasi metadata dataset melalui panel layer.

Informasi yang ditampilkan mencakup:
- Identifikasi dataset.
- Informasi spasial.
- Informasi file.
- Informasi dataset.
- Penanggung jawab data.

![Dialog Metadata Dataset](docs/images/07-metadata-dataset.png)
*Gambar 7. Dialog Metadata Dataset*

**12. Layer Download**

Pengunjung dapat mengunduh berkas layer melalui panel layer aktif.

### 2.3 Navigation and Location Search

Bagian ini berfokus pada navigasi peta dan pencarian lokasi geografis.

**13. Basemap Selection**

Menyediakan tiga pilihan tampilan peta dasar:
- Map.
- Satellite.
- Terrain.

Pengunjung dapat mengganti tampilan sesuai kebutuhan eksplorasi geografis.

![Peta Pola Ruang dengan Basemap Satelit](docs/images/08-basemap-satelit.png)
*Gambar 8. Peta Pola Ruang dengan Basemap Satelit*

**14. Coordinate Search**

Menyediakan pencarian lokasi berdasarkan koordinat dengan beberapa format:
- Decimal Degrees (Latitude, Longitude).
- Degrees Minutes Seconds (DMS).
- Degrees Decimal Minutes (DDM).
- Universal Transverse Mercator (UTM) Zona 49 Selatan.

Pencarian difokuskan pada wilayah Kabupaten Grobogan.

![Panel Pencarian Koordinat](docs/images/09-pencarian-koordinat.png)
*Gambar 9. Panel Pencarian Koordinat*

**15. Location Outside Grobogan Indicator**

Memberikan penanda atau notifikasi ketika hasil pencarian lokasi berada di luar batas administratif Kabupaten Grobogan.

![Pemberitahuan Lokasi di Luar Grobogan](docs/images/10-di-luar-grobogan.png)
*Gambar 10. Pemberitahuan Lokasi di Luar Grobogan*

**16. Home Navigation**

Menyediakan tombol Home untuk mengembalikan tampilan peta ke cakupan wilayah Kabupaten Grobogan.

**17. Fullscreen Map**

Memungkinkan pengunjung menampilkan peta dalam mode layar penuh untuk memperluas area visualisasi.

**18. Collapsible Map Panels**

Menyediakan kontrol untuk membuka dan menutup:
- Panel daftar layer.
- Panel layer aktif dan legenda.

Fitur ini memberikan fleksibilitas dalam mengatur ruang tampilan peta.

**19. Street View Panel Adjustment**

Menyesuaikan tampilan panel ketika fitur Street View diaktifkan.

Panel Layer Peta disembunyikan selama Street View aktif dan ditampilkan kembali setelah Street View ditutup.

![Panel Layer Peta Disembunyikan saat Street View Aktif](docs/images/11-street-view.png)
*Gambar 11. Panel Layer Peta Disembunyikan saat Street View Aktif*

### 2.4 Map Utilities

**20. Map Measurement Tools**

Menyediakan alat bantu pengukuran pada peta untuk mendukung eksplorasi informasi geografis.

![Alat Peta untuk Pengukuran](docs/images/12-alat-peta.png)
*Gambar 12. Alat Peta untuk Pengukuran*

**21. Share Active Layers**

Memungkinkan pengunjung membagikan kombinasi layer yang sedang aktif sehingga konfigurasi tampilan peta dapat dibagikan kepada pengguna lain.

![Fitur Bagikan Layer Aktif](docs/images/13-bagikan-layer.png)
*Gambar 13. Fitur Bagikan Layer Aktif*

---

## 3. Administrator Features

Halaman administrator digunakan untuk mengelola data peta, layer, metadata, serta status publikasi.

### 3.1 Map List and Publication Status

**1. Map Category Navigation**

Menyediakan navigasi pengelolaan peta berdasarkan kategori:
- Peta Tematik.
- Batas Administrasi.
- Peta Jalan.
- Peta Pola Ruang.
- Struktur Ruang.
- Peta Kecamatan.

Menu aktif diberikan penanda untuk membantu administrator mengetahui kategori yang sedang dibuka.

![Halaman Daftar Peta Pola Ruang pada Admin](docs/images/14-admin-daftar-peta.png)
*Gambar 14. Halaman Daftar Peta Pola Ruang pada Admin*

**2. Map Data Table**

Menampilkan daftar data peta dalam bentuk tabel dengan informasi:
- Nama peta.
- OPD pemilik.
- Format file.
- Jumlah objek.
- Status metadata.
- Status publikasi.
- Ketersediaan file.
- Tahun data.
- Aksi pengelolaan.

Tabel dilengkapi pencarian, pengurutan, dan pagination.

**3. Publication Status Summary**

Menyediakan kartu ringkasan berdasarkan status publikasi:
- Total.
- Draft.
- Usulkan.
- Tayang.

Setiap kartu dapat digunakan sebagai filter daftar peta.

**4. Map Data Filtering**

Menyediakan penyaringan data berdasarkan:
- OPD pemilik.
- Status publikasi.
- Format file.
- Tahun data.

![Filter Daftar Peta pada Admin](docs/images/15-admin-filter.png)
*Gambar 15. Filter Daftar Peta pada Admin*

**5. Individual Publication Status Management**

Administrator dapat mengubah status publikasi masing-masing peta antara Draft, Usulkan, dan Tayang.

Akun OPD tidak memiliki kewenangan untuk menetapkan status Tayang.

![Ubah Status per Peta pada Admin](docs/images/16-admin-ubah-status.png)
*Gambar 16. Ubah status per peta pada admin*

**6. Bulk Publication Status Update**

Memungkinkan administrator memilih beberapa data peta dan mengubah status publikasinya secara bersamaan.

![Ubah Status Massal pada Admin](docs/images/17-admin-status-massal.png)
*Gambar 17. Ubah status massal pada admin*

**7. Map Detail**

Menyediakan halaman detail peta yang menampilkan identitas layer, status publikasi, dan riwayat perubahan.

![Halaman Detail Peta](docs/images/18-admin-detail-peta.png)
*Gambar 18. Halaman Detail Peta*

### 3.2 Map Creation and Editing

**8. Create New Layer**

Menyediakan formulir pembuatan layer baru dengan informasi:
- Nama layer.
- OPD pemilik.
- Tahun data.

Sistem membuat draft GeoJSON kosong dan mengarahkan administrator ke editor visual untuk menggambar atau mengimpor data spasial.

![Formulir Buat Layer Baru](docs/images/19-admin-buat-layer.png)
*Gambar 19. Formulir Buat Layer Baru*

**9. Edit Map Identity and Validation**

Memungkinkan administrator memperbarui identitas peta, termasuk nama, OPD, tahun data, status, dan catatan.

Sistem melakukan validasi kolom wajib dan menolak penyimpanan apabila informasi yang diperlukan belum lengkap.

![Formulir Ubah Identitas dengan Pesan Validasi](docs/images/20-admin-validasi-identitas.png)
*Gambar 20. Formulir Ubah Identitas dengan Pesan Validasi Kolom Wajib*

**10. Visual Layer Editor**

Menyediakan editor visual untuk mengelola objek geografis.

Fungsi yang tersedia:
- Menggambar objek titik (Point).
- Menggambar objek garis (Line).
- Menggambar objek poligon (Polygon).
- Memilih objek yang telah tersedia.
- Mengedit objek geografis.
- Membatalkan langkah menggunakan Undo.

Setiap penyimpanan menghasilkan revisi baru sehingga file sebelumnya tidak langsung ditimpa.

![Editor Visual Layer](docs/images/21-admin-editor-visual.png)
*Gambar 21. Editor Visual Layer*

**11. Import and Replace Spatial Files**

Memungkinkan administrator mengimpor file peta baru atau mengganti file spasial yang telah tersedia melalui halaman editor.

**12. Symbology and Icon Management**

Menyediakan pengaturan tampilan objek geografis, meliputi:
- Warna objek.
- Ketebalan garis.
- Ikon objek.
- Pencarian ikon melalui panel Simbol Tersedia.

![Dialog Simbologi Objek](docs/images/22-admin-simbologi.png)
*Gambar 22. Dialog Simbologi Objek*

**13. Attribute Management**

Menyediakan pengelolaan tabel atribut layer.

Administrator dapat:
- Mengubah nilai atribut.
- Menambahkan kolom atribut.
- Menghapus kolom atribut.
- Mencari nilai atribut.
- Mengekspor data atribut ke format CSV.

![Halaman Kelola Atribut](docs/images/23-admin-kelola-atribut.png)
*Gambar 23. Halaman Kelola Atribut*

**14. Quick Legend Editor**

Memungkinkan administrator mengganti nama simbol pada legenda berdasarkan atribut kategori tanpa harus membuka editor visual.

![Halaman Legenda Cepat](docs/images/24-admin-legenda-cepat.png)
*Gambar 24. Halaman Legenda Cepat*

**15. Map Metadata Management**

Menyediakan formulir pengelolaan metadata dataset yang mencakup:
- Informasi identifikasi.
- Informasi spasial.
- Informasi file.
- Informasi dataset.
- Informasi penanggung jawab.

Metadata yang telah diisi dapat ditampilkan pada halaman pengunjung.

![Halaman Metadata Peta](docs/images/25-admin-metadata.png)
*Gambar 25. Halaman Metadata Peta*

### 3.3 Quality Control and Revision

**16. Layer Quality Inspection**

Menyediakan pemeriksaan kualitas layer dalam mode baca-saja.

Informasi yang ditampilkan meliputi:
- Indikator kualitas.
- Temuan dan rekomendasi.
- Statistik jumlah objek.
- Jumlah vertex.
- Geometri yang tidak valid.
- Rincian berdasarkan kolom atribut.
- Kelengkapan metadata.

![Halaman Pemeriksaan Kualitas Layer](docs/images/26-admin-kualitas-layer.png)
*Gambar 26. Halaman Pemeriksaan Kualitas Layer*

**17. Revision History**

Menyediakan riwayat revisi file dan daftar 30 aktivitas terakhir.

Administrator dapat melihat perubahan yang pernah dilakukan dan memulihkan revisi sebelumnya.

![Halaman Riwayat Revisi](docs/images/27-admin-riwayat-revisi.png)
*Gambar 27. Halaman Riwayat Revisi*

**18. Revision and Source File Download**

Memungkinkan administrator mengunduh file revisi maupun file sumber asli yang telah diimpor.

**19. Layer Preview**

Menyediakan fitur preview untuk melihat tampilan layer seperti pada halaman pengunjung sebelum layer dipublikasikan dengan status Tayang.

![Preview Layer pada Admin](docs/images/28-admin-preview.png)
*Gambar 28. Preview Layer pada Admin*

**20. Layer Download from Admin**

Administrator dapat mengunduh berkas layer melalui menu aksi Kelola pada daftar peta.

![Menu Aksi Kelola pada Daftar Peta](docs/images/29-admin-menu-kelola.png)
*Gambar 29. Menu Aksi Kelola pada Daftar Peta*

### 3.4 Data Deletion and Recovery

**21. Delete Confirmation**

Menyediakan dialog konfirmasi sebelum data peta dihapus.

Penghapusan dilakukan secara nonpermanen. Data dikeluarkan dari katalog, sementara file fisiknya tetap disimpan.

![Dialog Konfirmasi Hapus Data Peta](docs/images/30-admin-konfirmasi-hapus.png)
*Gambar 30. Dialog Konfirmasi Hapus Data Peta*

**22. Trash and Data Recovery**

Menyediakan halaman Tong Sampah untuk menampilkan data peta yang telah dihapus.

Administrator dapat memulihkan data melalui tombol Pulihkan. Setelah dipulihkan, status peta kembali menjadi Draft.

![Halaman Tong Sampah](docs/images/31-admin-tong-sampah.png)
*Gambar 31. Halaman Tong Sampah*

### 3.5 Access Control

**23. Administrator Access Control**

Menerapkan pembatasan akses pada halaman pengelolaan peta.

Ketentuan akses meliputi:
- Halaman pemetaan hanya dapat diakses oleh akun yang telah login dan memiliki akses ke modul pemetaan.
- Setiap perubahan dilindungi menggunakan token CSRF.
- Akun OPD hanya dapat mengedit peta ketika berstatus Draft.
- Akun OPD tidak dapat menetapkan status publikasi menjadi Tayang.

---

## 4. Technical Implementation

Pengembangan fitur SIMINFRA menggunakan beberapa teknologi dan pendekatan berikut.

| Komponen | Implementasi |
|---|---|
| Backend Framework | CodeIgniter 3 |
| Programming Language | PHP |
| Frontend | HTML, CSS, JavaScript |
| JavaScript Library | jQuery |
| Database | MySQL |
| Map Visualization | Google Maps JavaScript API |
| Spatial Data Format | GeoJSON |
| UI/UX Design | Figma |

### Key Technical Concepts

**Asynchronous Processing**

Pemuatan layer dilakukan secara asinkron dengan pembatasan tiga proses yang berjalan bersamaan dan antrean untuk layer berikutnya.

**Spatial Data Visualization**

Data spasial ditampilkan melalui integrasi Google Maps JavaScript API dengan dukungan layer GeoJSON.

**Layer State Management**

Status layer aktif dikelola untuk mendukung pengaturan visibilitas, transparansi, legenda, dan navigasi peta.

**Data Validation**

Validasi diterapkan pada proses pengelolaan data untuk memastikan kolom wajib dan informasi yang diperlukan telah terpenuhi.

**Revision Management**

Penyimpanan perubahan menghasilkan revisi baru sehingga riwayat file sebelumnya tetap tersedia.

**Soft Delete and Recovery**

Penghapusan data dilakukan tanpa menghilangkan file fisik, dengan dukungan pemulihan melalui halaman Tong Sampah.

---

## 5. Development Scope

Pengembangan dilakukan dengan fokus utama pada modul Peta Rencana Pola Ruang RTRW Kabupaten Grobogan.

Antarmuka administrasi SIMINFRA menggunakan komponen bersama untuk beberapa kategori peta. Oleh karena itu, fitur administrasi yang didokumentasikan merupakan bagian dari pengembangan komponen pengelolaan tersebut, bukan klaim bahwa seluruh modul peta merupakan hasil pekerjaan individual.

Kontribusi pengembangan mencakup:

1. Analisis kebutuhan sistem menggunakan metode PIECES.
2. Perancangan antarmuka menggunakan Figma.
3. Implementasi dan penyempurnaan fitur halaman pengunjung.
4. Pengembangan fitur administrasi yang menjadi ruang lingkup pekerjaan.
5. Integrasi data dengan MySQL.
6. Pengujian fungsional, debugging, dan validasi bersama pembimbing.
7. Dokumentasi dan penyerahan hasil pengembangan.

**Internship Information**

| Informasi | Keterangan |
|---|---|
| Developer | Dea Adeliana Putri |
| Position | Web Developer Intern |
| Organization | CV Trainit Cipta Informatika |
| Project | SIMINFRA — Kabupaten Grobogan |
| Focus Module | Peta Rencana Pola Ruang RTRW |
| Period | 19 August – 19 November 2026 |
| Total Duration | 480 Working Hours |

---

*This documentation is part of a personal development portfolio and does not represent the official source code or distribution of SIMINFRA.*
