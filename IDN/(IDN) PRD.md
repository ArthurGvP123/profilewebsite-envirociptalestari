# Spesifikasi Kebutuhan Produk Website Profil PT Enviro Cipta Lestari

Dokumen ini menjabarkan visi produk, persona pengguna, *user stories* beserta kriteria penerimaan, prioritas kebutuhan fungsional, serta standar kebutuhan non-fungsional untuk **Website Profil PT Enviro Cipta Lestari**.

## 1. Informasi Dokumen
* **Nama Produk:** Website Company Profile PT. Enviro Cipta Lestari
* **Versi Rilis:** 1.0 (Production Live)
* **Tech Stack Utama:** Framer, Framer CMS, Framer Motion, Framer Global Edge CDN, Google Maps Embed (`<iframe>`)
* **Dokumen Terkait:** `BRD.md`, `BPMN.md`, `FSD.md`, `RTM.md`, `README.md`, `User_Guide.md`

## 2. Latar Belakang dan Pernyataan Masalah
Sebagai spesialis pengelolaan limbah B3 dan pembersihan tangki kapal yang beroperasi sejak tahun 2010 di Batam, Dumai, dan Karimun, PT. Enviro Cipta Lestari rutin menjalani proses kualifikasi vendor oleh galangan kapal, perusahaan energi, dan industri manufaktur besar. Pengiriman profil perusahaan menggunakan berkas PDF terpisah menyulitkan pembaruan portofolio proyek terbaru, membuat verifikasi sertifikasi serta daftar armada kurang interaktif, dan memperlambat calon mitra dalam menjangkau kantor cabang terdekat. Situs web berbasis Framer ini dirancang untuk menyatukan seluruh informasi korporat, kepatuhan regulasi, dan bukti operasional ke dalam satu pengalaman penjelajahan web yang cepat dan responsif.

## 3. Persona Pengguna
* **Persona 1 (Manajer Procurement / HSE Klien B2B):** Perwakilan dari perusahaan galangan kapal (*shipyard*), minyak dan gas, atau manufaktur yang mencari vendor transporter limbah B3 atau jasa *tank cleaning* berizin resmi. Membutuhkan bukti kredibilitas mitra terdahulu, rincian armada, SOP keselamatan kerja, serta cara cepat mengirim permintaan kerja sama.
* **Persona 2 (Auditor Kepatuhan & Regulator Lingkungan):** Auditor ISO eksternal maupun petugas instansi lingkungan/pelabuhan (KLHK, DLH, KSOP) yang memeriksa kesesuaian alur izin pengawasan, sertifikasi sistem manajemen mutu/lingkungan/K3, serta sertifikat kompetensi tenaga ahli perusahaan.
* **Persona 3 (Calon Mitra Strategis / Pengunjung Umum):** Pihak pemanfaat/pemusnah limbah, mitra pelayaran, atau pencari informasi bisnis yang ingin memahami struktur perusahaan, Dewan Direksi, dan alamat operasional tiga kantor cabang di Kepulauan Riau dan Riau.
* **Persona 4 (Admin Konten & Pengembang Framer Internal):** Staf internal atau pengembang yang bertugas memperbarui daftar riwayat proyek di Framer CMS, mengganti aset gambar/teks, atau memublikasikan pembaruan situs tanpa harus mengelola server kode secara manual.
* **Persona 5 (Klien Pelayaran & Mitra Industri Internasional):** Pemilik kapal asing, agen pelayaran internasional, atau mitra industri multinasional di kawasan perdagangan bebas Batam, Dumai, dan Karimun yang membutuhkan informasi profil perusahaan serta layanan dalam bahasa Inggris melalui menu pemilih bahasa (`IDN`/`ENG`).

## 4. User Stories dan Kriteria Penerimaan

### US-01: Navigasi Situs, Menu Bahasa, Halaman 404, dan Penelusuran Awal Profil
Sebagai pengunjung atau calon klien B2B, saya ingin menavigasi seluruh bagian perusahaan dengan mudah melalui menu desktop maupun mobile agar saya cepat menemukan layanan yang dibutuhkan.
* Bilah navigasi menampilkan menu `Beranda`, dropdown `Tentang Kami` (3 tautan aktif), dropdown `Proyek` (6 tautan aktif plus 1 item placeholder belum tertaut), `Kontak`, dan ikon Globe pemilih bahasa (`IDN` tertaut ke `/`, `ENG` belum tertaut) pada layar desktop, serta berubah menjadi menu *hamburger* pada layar tablet/mobile.
* Halaman beranda (`/`) dan menu ringkasan (`/tentangkami`, `/proyek`) menyediakan tombol `TELUSURI` yang mengarahkan pengguna ke halaman tujuan masing-masing, sementara seluruh 13 halaman menampilkan global footer yang konsisten.
* Akses ke URL yang tidak terdaftar di `/sitemap.xml` (misalnya `/en`) menampilkan halaman fallback `Page Not Found | Framer` dengan tombol `Back to home` menuju `/`.

### US-02: Verifikasi Latar Belakang dan Struktur Dewan Direksi
Sebagai calon mitra bisnis, saya ingin membaca sejarah pendirian, visi-misi, dan susunan Dewan Direksi perusahaan agar saya yakin terhadap legalitas serta tata kelola manajemen PT. Enviro Cipta Lestari.
* Halaman `/latarbelakang` memuat narasi awal mula perusahaan sejak 2010, satu pernyataan `VISI`, dan tiga poin `MISI`.
* Seksi `Dewan Direksi` menampilkan kartu profil lengkap (jabatan, nama, alamat, dan email) untuk Komisaris Utama, Direktur Utama, dan Komisaris.

### US-03: Pemeriksaan Penghargaan, Sertifikasi ISO, dan Kompetensi Ahli
Sebagai auditor kepatuhan atau tim seleksi vendor, saya ingin memeriksa penghargaan resmi, sertifikat ISO, dan sertifikasi personel perusahaan agar saya dapat memvalidasi kelayakan standar mutu dan keselamatan perusahaan.
* Halaman `/penghargaansertifikasi` menampilkan 5 penghargaan Pemerintah Kota Batam (2013 sampai 2017) serta 3 kartu sertifikasi ISO (ISO 9001:2015, ISO 14001:2015, ISO 45001:2018) lengkap dengan nomor EA Code dan tanggal penerbitan.
* Seksi sertifikasi ahli menampilkan daftar personel bersertifikat BNSP Indonesia, KEMNAKER RI, DLH Kota Batam (mencakup Bimbingan Teknis Pelaporan Semester Persetujuan Lingkungan/Perseling dan Bimbingan Teknis Pengelolaan Limbah B3), Penanganan Barang Berbahaya, Training of Advance HSE SIGMA INDONESIA, serta sertifikat seminar/webinar lingkungan Universitas Trisakti.

### US-04: Peninjauan Cakupan Layanan dan Direktori Mitra Industri
Sebagai manajer pengadaan B2B, saya ingin melihat layanan yang ditawarkan beserta daftar perusahaan yang pernah bekerja sama agar saya dapat menilai reputasi industri PT. Enviro Cipta Lestari.
* Halaman `/kemitraan` menampilkan 6 cakupan layanan inti perusahaan dilengkapi ilustrasi simbol bahaya limbah B3.
* Direktori mitra mengelompokkan 105 nama perusahaan secara terpisah menjadi kategori penghasil limbah B3 (44 perusahaan), pemanfaat (29 perusahaan), mitra pembersihan tangki (14 perusahaan), dan mitra transporter limbah B3 (18 perusahaan).

### US-05: Evaluasi Prosedur dan Peralatan Pembersihan Tangki Kapal
Sebagai staf HSE galangan kapal, saya ingin mempelajari tahapan prosedur *tank cleaning* serta daftar peralatan yang digunakan agar saya mengetahui kesiapan teknis dan keselamatan kerja ruang terbatas perusahaan.
* Halaman `/pembersihantangki` menjelaskan tujuan teknis pembersihan tangki dan menyediakan tautan langsung ke prosedur (`/prosespembersihan`) serta riwayat pekerjaan (`/riwayatpembersihan`).
* Halaman `/prosespembersihan` menampilkan diagram alir mulai dari PO, pengajuan izin pengawasan ke KSOP dan DLHK Provinsi Kepri, 8 langkah pengerjaan lapangan (*Briefing Safety* hingga *Finishing*), alur manifes ke KPLI-B3, serta tabel spesifikasi peralatan kerja (20 baris peralatan yang tampak bernomor `1-11` dan `13-21` dengan informasi kapasitas, jumlah, tahun, kondisi, dan status kepemilikan).

### US-06: Peninjauan Rekam Jejak Pekerjaan Pembersihan Tangki Kapal
Sebagai calon klien sektor perkapalan, saya ingin melihat daftar kapal yang pernah ditangani beserta lokasi galangannya agar saya memiliki bukti pengalaman lapangan perusahaan.
* Halaman `/riwayatpembersihan` menampilkan 33 catatan historis pekerjaan pembersihan tangki kapal dari November 2015 hingga Agustus 2024.
* Setiap catatan mencantumkan rentang tanggal pengerjaan, nama kapal dan nomor IMO, tipe kapal, jenis limbah yang dibersihkan (`Crude Oil`, `Oli Pelumas`, `MFO`), serta lokasi jetty atau perairan.

### US-07: Evaluasi Prosedur Transportasi Limbah B3, Armada, dan Riwayat Copper Slag
Sebagai klien penghasil limbah industri, saya ingin memahami alur pengangkutan limbah B3, meninjau foto armada darat dan laut, serta memeriksa riwayat pengangkutan *copper slag* agar saya yakin terhadap kapasitas logistik perusahaan.
* Halaman `/pengelolaanlimbah` menyediakan tombol aksi **Prosedur Transportasi Limbah B3** (`/prosespengelolaan`) dan **Kegiatan Loading Copper Slag** (`/riwayatpengelolaan`).
* Halaman `/prosespengelolaan` menampilkan diagram flowchart pengumpulan-pengolahan LB3 (termasuk manifes Festronik dan bea cukai PIB/PEB luar Batam), diagram proses 10 langkah bersama DLH/BAPEDAL, serta dua carousel interaktif berisi 6 foto armada truk darat (termasuk informasi kontak darurat `EMERGENCY CALL: 0811 77 3131` pada unit `BP 8015 FU`) dan 8 foto armada laut (4 tugboat dan 4 tongkang).
* Halaman `/riwayatpengelolaan` menampilkan 14 catatan kegiatan *loading Used Copper Slag* di Jetty PT. ASL Abadi 1 dari Juli 2012 hingga Februari 2024 lengkap dengan pasangan tugboat dan tongkang.

### US-08: Pengajuan Kontak Kerja Sama dan Verifikasi Lokasi Kantor Cabang
Sebagai calon klien atau mitra baru, saya ingin mengisi formulir kontak dan melihat peta lokasi kantor cabang terdekat agar saya dapat segera menjadwalkan penawaran atau kunjungan resmi.
* Halaman `/kontak` menyediakan formulir `Hubungi Kami` dengan 4 kolom wajib (`Nama`, `Institusi`, `Email`, `Tujuan`) dan tombol `Kirim`, dilengkapi validasi input wajib (`required`) serta validasi format email (`type="email"`) di sisi browser.
* Seksi cabang dan footer global menampilkan alamat lengkap, telepon, faks, email, tautan media sosial (Instagram, Facebook, LinkedIn), serta tiga sematan peta Google Maps untuk kantor Batam, Dumai, dan Tanjung Balai Karimun.

### US-09: Pemeliharaan Konten Framer CMS dan Publikasi ke CDN (Admin Internal)
Sebagai admin konten atau pengembang Framer internal (Persona 4), saya ingin memperbarui riwayat proyek, mitra, dan aset visual melalui ruang kerja Framer serta memublikasikannya langsung ke CDN agar profil perusahaan selalu mutakhir tanpa memelihara server backend.
* Pengelola dapat menyunting koleksi Framer CMS (seperti riwayat pembersihan tangki dan riwayat pengangkutan *copper slag*) maupun komponen halaman responsif (Desktop, Tablet, Mobile) di workspace Framer.
* Perubahan dapat diverifikasi melalui mode pratinjau (*Preview*) sebelum diterbitkan dengan satu klik **Publish** ke Framer Global Edge CDN dengan `/sitemap.xml` yang terbarui otomatis.

## 5. Kebutuhan Fungsional Utama (Prioritas MoSCoW)
| ID | Nama Kebutuhan | Prioritas | Sumber Bisnis |
| :--- | :--- | :--- | :--- |
| **FR-01** | Navigasi Global Multi-Rute, Dropdown Menu, dan Menu Responsif Mobile | Must Have | BR-01, BR-08 |
| **FR-02** | Halaman Beranda Korporat, Ringkasan Tentang Kami, dan Hub Proyek | Must Have | BR-01 |
| **FR-03** | Modul Latar Belakang Perusahaan, Visi-Misi, dan Dewan Direksi | Must Have | BR-01 |
| **FR-04** | Etalase Penghargaan Pemko Batam, Sertifikasi ISO, dan Kompetensi Ahli | Must Have | BR-02 |
| **FR-05** | Katalog Layanan Inti dan Direktori 105 Perusahaan Mitra B2B | Must Have | BR-03 |
| **FR-06** | Modul Tank Cleaning, Flowchart 8 Langkah, Tabel Peralatan, dan 33 Riwayat Kapal | Must Have | BR-04, BR-05 |
| **FR-07** | Modul Transporter Limbah B3, Alur 10 Langkah, Carousel Armada, dan 14 Riwayat Copper Slag | Must Have | BR-06, BR-07 |
| **FR-08** | Formulir Kontak Penawaran dan Peta Google Maps Tiga Kantor Cabang | Must Have | BR-08 |
| **FR-09** | Animasi Scroll-Reveal, Pengelolaan Konten Framer CMS, dan Kerangka Pengalih Bahasa (`IDN`/`ENG`) | Could Have | BR-01 |

## 6. Kebutuhan Non-Fungsional (NFR)
* **Performa Pengiriman Aset dan Ketersediaan:** Seluruh 13 rute halaman publik disajikan sebagai aset statis teroptimasi melalui **Framer Global Edge CDN** dengan enkripsi HTTPS otomatis dan latensi muat rendah tanpa pemeliharaan server backend manual.
* **Responsivitas Lintas Perangkat:** Tata letak menyesuaikan ukuran layar desktop (misalnya `1440px`), tablet, hingga ponsel (`390px`), termasuk konversi menu navigasi horizontal menjadi drawer menu *hamburger*.
* **Keterindeksan Struktur Situs:** Situs menyediakan berkas `/sitemap.xml` aktif (HTTP `200 OK`) yang mendaftarkan seluruh 13 rute halaman produksi untuk kebutuhan penemuan mesin pencari.
* **Keandalan Interaksi UI dan Media:** Carousel armada darat dan laut mendukung navigasi maju/mundur secara lancar tanpa memuat ulang halaman, serta animasi *scroll-reveal* berjalan menggunakan mesin **Framer Motion**.
* **Validasi Formulir Sisi Klien:** Formulir `Hubungi Kami` di halaman `/kontak` menerapkan atribut HTML5 `required` pada keempat bidang input (`Nama`, `Institusi`, `Email`, `Tujuan`) serta validasi format `type="email"` sebelum pengiriman.
* **Keamanan Infrastruktur Tanpa Server:** Karena tidak memiliki endpoint database atau autentikasi publik yang diekspos di sisi klien, permukaan serangan terhadap kredensial backend di browser diminimalkan sepenuhnya.
* **Keterbacaan, Kontras, dan Aksesibilitas Konten Teknis:** Kontras teks dan elemen interaktif harus terbaca jelas pada seluruh halaman (cacat kontras sub-judul `PERUSAHAAN MITRA PEMANFAAT` dicatat pada `FSD.md`). Selain itu, diagram alir dan tabel spesifikasi peralatan pada `/prosespembersihan` serta `/prosespengelolaan` saat ini berupa gambar raster statis sehingga belum mendukung seleksi teks maupun pembacaan langsung oleh *screen reader*.
* **Lokalisasi Bahasa dan Terminologi Regulasi Indonesia:** Seluruh konten produksi menggunakan Bahasa Indonesia, format tanggal lokal (misalnya `05 Agustus 2024`), dan istilah regulasi nasional (KLHK, DLHK, KSOP, BNSP, KEMNAKER RI, Festronik, PIB/PEB), sementara kebutuhan Persona 5 (`ENG`) baru terakomodasi dalam bentuk kerangka menu antarmuka.
* **Ketergantungan Layanan Eksternal dan Fallback Informasi:** Operasional situs bergantung pada SLA **Framer Platform** (CDN dan pemrosesan formulir `/kontak`) serta **`maps.google.com`** untuk tiga sematan `<iframe>` peta cabang; apabila peta gagal dimuat di jaringan korporat yang ketat, alamat fisik teks lengkap pada `/kontak` dan footer tetap tersedia sebagai informasi cadangan.
* **Kompatibilitas Peramban Modern dan Ketergantungan JavaScript:** Penggunaan komponen `<dialog>` HTML untuk dropdown desktop, efek *scroll-reveal* (`opacity: 0` sebelum masuk viewport) berbasis Framer Motion, dan kontrol carousel menuntut peramban modern dengan dukungan JavaScript aktif.
* **Optimasi Media Visual dan Penanganan Rute Fallback (`404`):** Aset foto armada dan diagram dikirimkan lewat optimasi CDN Framer agar tetap ringan diakses dari area pelabuhan atau galangan bersinyal seluler, disertai penanganan URL tidak valid menuju halaman standar `404 Page Not Found` dengan tombol pemulihan `Back to home`.
