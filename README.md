# SIMINFRA — Sistem Informasi Geografis (WebGIS) 🗺️

**Pengembangan Fitur Peta Rencana Pola Ruang RTRW Kabupaten Grobogan**

[![PHP](https://img.shields.io/badge/PHP-CodeIgniter%203-blue?logo=php)](https://codeigniter.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![MySQL](https://img.shields.io/badge/Database-MySQL-blue?logo=mysql)](https://www.mysql.com/)
[![Google Maps](https://img.shields.io/badge/Maps-Google%20Maps%20API-green?logo=googlemaps)](https://developers.google.com/maps)

## 📌 Project Overview

SIMINFRA (Sistem Informasi Peta Infrastruktur) merupakan aplikasi Sistem Informasi Geografis berbasis web (WebGIS) milik Pemerintah Kabupaten Grobogan yang dikembangkan oleh **CV Trainit Cipta Informatika**.

Aplikasi ini menyediakan berbagai modul pemetaan untuk menyajikan informasi geografis dan infrastruktur daerah, termasuk Peta Tematik, Batas Administrasi, Peta Jalan, Peta Pola Ruang, Struktur Ruang, dan Peta Kecamatan.

Selama menjalani program magang sebagai **Web Developer Intern**, saya berkontribusi dalam pengembangan dan penyempurnaan modul **Peta Rencana Pola Ruang RTRW Kabupaten Grobogan**.

Pengembangan berfokus pada peningkatan performa pemuatan data spasial, pengelolaan layer peta, penyajian informasi geografis, pencarian lokasi, serta penyempurnaan fitur administrasi.

## 🎯 Project Scope

Ruang lingkup pekerjaan individual meliputi dua bagian utama:

**1. Halaman Pengunjung**
- Visualisasi peta interaktif dan pengelolaan layer.
- Pemuatan beberapa layer secara asinkron.
- Penyajian legenda dan informasi atribut objek.
- Pencarian lokasi dan koordinat.
- Penyajian metadata dataset.

**2. Halaman Administrator**
- Pengelolaan data dan layer peta.
- Penambahan dan pengeditan data peta.
- Pengunggahan dan penggantian file spasial.
- Pengelolaan metadata.
- Validasi data dan penyempurnaan proses administrasi.

Catatan: Antarmuka administrasi SIMINFRA digunakan bersama untuk beberapa kategori peta. Kontribusi pengembangan saya berfokus pada kebutuhan modul Peta Rencana Pola Ruang.

## 🛠️ Technology Stack

| Kategori | Teknologi |
|---|---|
| Backend | PHP, CodeIgniter 3 |
| Frontend | HTML5, CSS3, JavaScript, jQuery |
| Database | MySQL |
| Mapping | Google Maps JavaScript API |
| Spatial Data | GeoJSON |
| UI/UX Design | Figma |
| Development Tools | Visual Studio Code, XAMPP, Postman |

## 💻 Development Contributions

### 1. Interactive Map Development

Mengembangkan dan menyempurnakan fungsionalitas peta interaktif, meliputi:

- **Asynchronous Layer Loading:** Memuat beberapa layer secara asinkron dengan pembatasan maksimal tiga proses pemuatan secara bersamaan.
- **Layer Management:** Mengaktifkan, menonaktifkan, dan mengelola beberapa layer pada peta.
- **Active Layer Limitation:** Membatasi jumlah layer aktif hingga delapan layer.
- **Loading Progress Indicator:** Menampilkan status dan progres pemuatan layer.
- **Dynamic Legend:** Menyajikan legenda berdasarkan layer yang sedang aktif.
- **Layer Transparency:** Mengatur tingkat transparansi setiap layer.
- **Layer Zoom:** Memfokuskan tampilan peta pada area layer tertentu.
- **Object Attributes:** Menampilkan informasi atribut objek spasial.
- **Basemap Selection:** Menyediakan pilihan tampilan Peta, Satelit, dan Medan.

### 2. Spatial Data and Metadata Management

Mendukung penyajian dan pengelolaan informasi dataset spasial melalui:

- Integrasi data spasial berbasis GeoJSON.
- Penyajian metadata dataset.
- Informasi identifikasi dan karakteristik spasial.
- Informasi file, dataset, dan penanggung jawab.
- Pengelolaan simbolisasi dan tampilan layer.
- Fasilitas pengunduhan file layer.

### 3. Location Search and Map Navigation

Menyempurnakan fitur pencarian dan navigasi geografis, meliputi:

- Pencarian koordinat menggunakan format Decimal Degrees, DMS, DDM, dan UTM Zona 49 Selatan.
- Pembatasan pencarian lokasi pada wilayah Kabupaten Grobogan.
- Penandaan hasil pencarian yang berada di luar wilayah Grobogan.
- Tombol Home untuk mengembalikan tampilan peta ke wilayah Kabupaten Grobogan.
- Pengelolaan panel peta dan tampilan layar penuh.
- Penyesuaian antarmuka ketika Street View diaktifkan.
- Fitur pengukuran dan berbagi kombinasi layer aktif.

### 4. Administrator Feature Development

Mengembangkan dan menyempurnakan fitur administrasi untuk mendukung pengelolaan data peta, meliputi:

- Pengelolaan daftar peta berdasarkan kategori.
- Pencarian, pengurutan, dan penyaringan data.
- Pengelolaan status publikasi peta.
- Penambahan data peta melalui formulir terintegrasi dengan proses unggah/impor file.
- Pengeditan identitas dan penggantian file peta.
- Pengelolaan layer dan metadata.
- Validasi kolom wajib dan pemeriksaan duplikasi data.
- Penyempurnaan proses penghapusan dan pemulihan data.

### 5. Testing and Debugging

Melakukan pengujian dan penyempurnaan fungsionalitas aplikasi melalui:

- Pengujian fitur halaman pengunjung dan administrator.
- Pemeriksaan interaksi dan pemuatan layer.
- Validasi proses pengelolaan data.
- Debugging terhadap kendala implementasi.
- Evaluasi dan validasi hasil pengembangan bersama pembimbing.

## 🔄 Development Process

Pengembangan dilakukan secara bertahap melalui tahapan berikut:

1. **Requirement Analysis** — Menganalisis sistem berjalan menggunakan metode PIECES dan mengidentifikasi kebutuhan fungsional serta nonfungsional.
2. **System Design** — Merancang antarmuka menggunakan Figma, rancangan basis data, dan diagram aktivitas.
3. **Implementation** — Mengimplementasikan dan menyempurnakan fitur pada halaman pengunjung dan administrator.
4. **Functional Testing** — Menguji fungsionalitas, interaksi pengguna, dan pengelolaan data.
5. **Debugging & Evaluation** — Memperbaiki kendala dan mengevaluasi hasil pengembangan.
6. **Documentation** — Mendokumentasikan dan menyerahkan hasil pengembangan kepada pembimbing.

## 📂 Project Documentation

Dokumentasi repository ini dibagi menjadi beberapa bagian:

- **[FEATURES.md](./FEATURES.md)** — Dokumentasi fitur yang dikembangkan pada halaman pengunjung dan administrator.
- **[CHALLENGES.md](./CHALLENGES.md)** — Dokumentasi tantangan teknis, pendekatan penyelesaian, dan hasil pengembangan.

## 🔒 Repository Disclaimer

Repository ini merupakan dokumentasi portofolio pribadi yang disusun untuk menjelaskan pengalaman dan kontribusi selama kegiatan magang.

Repository ini bukan merupakan source code resmi maupun distribusi aplikasi SIMINFRA.

Source code asli, database internal, data spasial terbatas, kredensial, dan aset milik instansi atau pengembang tidak dipublikasikan tanpa persetujuan pihak terkait.

Dokumentasi disajikan dengan tetap memperhatikan kerahasiaan dan kepemilikan proyek.

## 👩‍💻 Developer Information

| Informasi | Keterangan |
|---|---|
| Name | Dea Adeliana Putri |
| Role | Web Developer Intern |
| Institution | CV Trainit Cipta Informatika |
| Project | SIMINFRA — Peta Rencana Pola Ruang RTRW |
| University | Universitas Amikom Yogyakarta |
| Study Program | S1 Sistem Informasi |
| Internship Period | 19 August – 19 November 2026 |
| Internship Duration | 480 Working Hours |
| GitHub | [@deaadeliana](https://github.com/deaadeliana) |

---

*Developed as part of the Web Developer Internship Program — 2026.*
