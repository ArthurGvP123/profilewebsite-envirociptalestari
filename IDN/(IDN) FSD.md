# Spesifikasi Fungsional Sistem (FSD) Website Profil PT Enviro Cipta Lestari

Dokumen ini menjelaskan arsitektur teknis kanvas visual Framer, peta 13 rute publik beserta rute sistem/fallback, matriks hak akses (RBAC), perilaku setiap modul fungsional, integrasi eksternal, serta batasan dan temuan teknis aktual pada **Website Profil PT Enviro Cipta Lestari**.

## 1. Gambaran Umum dan Arsitektur Sistem
Website Profil PT Enviro Cipta Lestari dibangun menggunakan arsitektur situs web statis dan *Content Management System* terkelola di atas platform **Framer**, di-render sebagai bundel HTML/CSS/JavaScript responsif, dan didistribusikan melalui **Framer Global Edge CDN** dengan sertifikat HTTPS otomatis.

```mermaid
flowchart TD
    Visitor["Pengunjung / Klien B2B / Auditor"] --> CDN["Framer Global Edge CDN (HTTPS)"]
    CDN --> Bundle["Statis HTML/CSS/JS & Framer Motion Runtime"]
    Bundle --> Shell["Global Navigation Shell (Header, Dropdown Dialogs, Mobile Drawer, Footer)"]
    Bundle --> Pages["13 Rute Publik Terdaftar di /sitemap.xml + Fallback 404"]
    Pages --> Media["Aset Gambar Statis, Diagram Flowchart, & Carousel Armada"]
    Pages --> ContactForm["Built-in Framer Form (/kontak)"]
    Pages --> Maps["Google Maps Embed Iframe (3 Koordinat Cabang)"]
    Pages --> Social["Tautan Eksternal Sosial (IG, FB, LinkedIn)"]
    Admin["Admin Konten & Developer Framer"] --> Workspace["Framer Workspace & CMS"]
    Workspace --> CDN
```

## 2. Peta Rute dan Matriks Hak Akses (RBAC)

### A. Peta Rute Publik, Sistem, dan Fallback
Seluruh 13 rute halaman konten di bawah ini terdaftar pada `/sitemap.xml` (`HTTP 200 OK`) dan bersifat *public read-only* (kecuali pengiriman formulir pada `/kontak`), sedangkan penyuntingan dan publikasi situs dikendalikan dari ruang kerja internal Framer.

| Rute | Halaman / Endpoint | Status HTTP | Keterangan Akses dan Fungsi |
| :--- | :--- | :---: | :--- |
| `/` | Beranda | `200 OK` | Halaman utama, slogan korporat, `Siapa Kami ?`, dan `Tujuan Kami` |
| `/tentangkami` | Tentang Kami | `200 OK` | Halaman hub menuju latar belakang, sertifikasi, dan kemitraan |
| `/latarbelakang` | Latar Belakang | `200 OK` | Sejarah sejak 2010, visi-misi, dan 3 profil Dewan Direksi |
| `/penghargaansertifikasi` | Penghargaan & Sertifikasi | `200 OK` | 5 penghargaan Pemko Batam, 3 sertifikat ISO, dan sertifikat tenaga ahli |
| `/kemitraan` | Kemitraan | `200 OK` | 6 layanan inti dan direktori 105 perusahaan mitra dalam 4 kategori |
| `/proyek` | Proyek | `200 OK` | Halaman hub menuju layanan pembersihan tangki dan limbah B3 |
| `/pembersihantangki` | Pembersihan Tangki | `200 OK` | Penjelasan layanan *tank cleaning* dan tautan proses serta riwayat |
| `/prosespembersihan` | Proses Pembersihan Tangki | `200 OK` | Flowchart 8 tahap (izin KSOP/DLHK hingga KPLI-B3) dan tabel peralatan |
| `/riwayatpembersihan` | Riwayat Pembersihan Tangki | `200 OK` | Arsip 33 catatan proyek pembersihan tangki kapal (2015 sampai 2024) |
| `/pengelolaanlimbah` | Transporter Limbah B3 | `200 OK` | Penjelasan pengelolaan limbah B3 dan tautan prosedur serta riwayat |
| `/prosespengelolaan` | Proses Transport Limbah B3 | `200 OK` | Dua diagram alir LB3, carousel 6 armada darat dan 8 armada laut |
| `/riwayatpengelolaan` | Riwayat Transport Limbah B3 | `200 OK` | Arsip 14 catatan kegiatan *loading Used Copper Slag* (2012 sampai 2024) |
| `/kontak` | Kontak | `200 OK` | Formulir `Hubungi Kami` dan 3 lokasi cabang dengan peta Google Maps |
| `/sitemap.xml` | Indeks Peta Situs XML | `200 OK` | Berkas XML terkelola Framer yang mendaftarkan seluruh 13 rute halaman |
| `/*` (misal `/en`) | Halaman Fallback 404 | `404 Not Found` | Menampilkan `Page Not Found \| Framer` dengan tombol `Back to home` ke `/` |

### B. Matriks Hak Akses Berbasis Peran (RBAC)
Karena situs publik tidak menyediakan fitur login, pemisahan kewenangan diberlakukan antara pengunjung situs publik dan pengelola internal di platform Framer:

| Peran | Lihat 13 Rute Publik | Kirim Form `/kontak` | Create/Update/Delete Koleksi Framer CMS | Edit Desain Kanvas & Pengaturan Domain | Publish ke Global Edge CDN |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Pengunjung Publik / Klien B2B / Auditor** | Ya (*Read-Only*) | Ya | Tidak | Tidak | Tidak |
| **Admin Konten CMS Internal** | Ya | Ya | Ya (via Framer Workspace) | Terbatas (Konten Halaman) | Ya (jika diberi izin editor) |
| **Pemilik Akun / Framer Developer** | Ya | Ya | Ya | Ya | Ya |

## 3. Spesifikasi Modul Fungsional

### Modul FR-01: Navigasi Global, Dropdown Menu, dan Menu Responsif Mobile
* **Desktop Header (`1440px`):** Menampilkan logo kiri atas dan 5 butir navigasi horizontal: `Beranda` (`/`), `Tentang Kami` (membuka `<dialog>` dropdown berisi `Latarbelakang`, `Penghargaan dan Sertifikasi`, `Kemitraan`), `Proyek` (membuka `<dialog>` dropdown berisi 6 tautan aktif dan 1 item tanpa tautan), `Kontak` (`/kontak`), serta ikon Globe (menu bahasa `IDN`/`ENG`).
* **Mobile Header (`390px` & `862px`):** Bilah navigasi menyusut menjadi tombol *hamburger* 2 garis di kanan atas yang membuka menu drawer vertikal berisi seluruh grup menu (`Beranda`, `Kontak`, `Tentang Kami`, `Proyek`, dan bagian `BAHASA`).
* **Global Footer:** Tampil identik di seluruh 13 halaman, memuat alamat, telepon, faks, dan surel tiga kantor cabang (Batam, Dumai, Karimun) dalam format teks biasa (tanpa tautan `tel:` atau `mailto:`), 3 tautan ikon media sosial resmi di bawah judul `Terhubung dengan kami` (Instagram: `https://www.instagram.com/pt.eclbatam/`, Facebook: `https://www.facebook.com/PT.EnviroCiptaLestari/?locale=id_ID`, LinkedIn: `https://www.linkedin.com/company/pt-enviro-cipta-lestari/`), hak cipta `Copyrights © 2024, PT Enviro Cipta Lestari`, serta badge melayang `Made in Framer` yang mengarah ke `https://www.framer.com/`.

### Modul FR-02: Beranda Korporat dan Halaman Hub Penelusuran (`/`, `/tentangkami`, `/proyek`)
* **Beranda (`/`):** Menampilkan hero banner `PT. Enviro Cipta Lestari` dan sub-judul `Enviro is Us, Hazardous Waste Expert`, diikuti seksi `Siapa Kami ?` dengan tombol `TELUSURI` ke `/tentangkami` serta seksi `Tujuan Kami` dengan tombol `TELUSURI` ke `/proyek`.
* **Tentang Kami (`/tentangkami`):** Menyediakan 3 seksi ringkas (`Latar Belakang`, `Penghargaan dan Sertifikasi`, `Kemitraan`), masing-masing memiliki tombol `TELUSURI` ke sub-halaman terkait.
* **Proyek (`/proyek`):** Menyediakan 2 seksi ringkas (`Pembersihan Tangki`, `Pengelolaan Limbah B3`), masing-masing memiliki tombol `TELUSURI` ke `/pembersihantangki` dan `/pengelolaanlimbah`.

### Modul FR-03: Latar Belakang, Visi-Misi, dan Dewan Direksi (`/latarbelakang`)
* Menampilkan narasi `Awal Mula Perusahaan` sejak berdiri di Kota Batam tahun 2010 oleh Sarjana Teknik Lingkungan, 1 pernyataan `VISI`, dan 3 poin `MISI`.
* Menampilkan 3 kartu `Dewan Direksi`: Komisaris Utama (`Earlyana Komala Sari`), Direktur Utama (`Susilo Yonosisworo Sutjipto`), dan Komisaris (`Susy`) beserta alamat dan surel masing-masing.

### Modul FR-04: Penghargaan Resmi, ISO, dan Kompetensi Ahli (`/penghargaansertifikasi`)
* **Penghargaan Perusahaan:** Menampilkan 5 kartu penghargaan dari Pemerintah Kota Batam secara berurutan mundur dari tahun 2017, 2016, 2015, 2014, hingga 2013.
* **Sertifikasi Sistem Manajemen (ISO):** Menampilkan 3 kartu `Certificate of Registration` terbitan JSI (EA Code 39, Bronze Level, sertifikasi awal `13 May 2020`, tanggal sertifikat `13 May 2022`, kadaluarsa `13 May 2023`) untuk `ISO 9001:2015`, `ISO 14001:2015`, dan `ISO 45001:2018`.
* **Sertifikasi Kompetensi Personel:** Menampilkan kartu pemegang sertifikat yang dikelompokkan berdasarkan lembaga penerbit dan pelatihan: BNSP Indonesia (5 Ahli K3 Umum, 1 Pengawas K3 Industri MIGAS, 3 Pengelolaan Limbah B3), KEMNAKER RI (1 Ahli K3 Umum, 2 Pembinaan Teknik K3), DLH Kota Batam (Perseling dan 2 Bimbingan Teknis Pengelolaan LB3), Penanganan dan Pengangkutan Barang Berbahaya (1 orang), Training of Advance HSE SIGMA INDONESIA (4 orang), serta 4 sertifikat seminar/webinar Universitas Trisakti.

### Modul FR-05: Layanan Inti dan Direktori Kemitraan B2B (`/kemitraan`)
* Menampilkan seksi `LAYANAN KAMI` berisi 6 poin layanan utama perusahaan disertai ilustrasi simbol klasifikasi bahaya limbah B3.
* Menampilkan 4 kelompok daftar perusahaan mitra dengan total **105 perusahaan**: `PERUSAHAAN MITRA PENGHASIL LIMBAH B3` (44 perusahaan), `PERUSAHAAN MITRA PEMANFAAT` (29 perusahaan), `PERUSAHAAN MITRA PEKERJAAN PEMBERSIHAN TANGKI` (14 perusahaan), dan `PERUSAHAAN MITRA TRANSPORTER LIMBAH B3` (18 perusahaan).

### Modul FR-06: Modul Pembersihan Tangki Kapal (`/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`)
* **Ringkasan (`/pembersihantangki`):** Menjelaskan fungsi *tank cleaning* dan menyediakan dua kartu tombol navigasi bertajuk **Bagaimana Pembersihan Tangki Dilaksanakan** (`/prosespembersihan`) dan **Kegiatan Pembersihan yang Sudah Terselesaikan** (`/riwayatpembersihan`).
* **Prosedur dan Peralatan (`/prosespembersihan`):** Menampilkan gambar diagram `Flowchart Pembersihan Tangki Kapal` (dari PO, pengajuan Izin Pengawasan ke KSOP dan DLHK Kepri, 8 tahap pengerjaan lapangan dari *Safety Briefing* hingga *Finishing*, pembuatan manifes LB3, pengangkutan ke gudang KPLI-B3, sampai penyerahan ke pihak ketiga) dan seksi `Spesifikasi Peralatan` berupa 2 gambar tabel bertumpuk berisi 20 baris peralatan kerja yang tampak (`1-11` dan `13-21`) dengan kolom nomor, nama alat, spesifikasi/kapasitas, jumlah, tahun, kondisi, dan status kepemilikan (`Milik Sendiri`).
* **Riwayat Kapal (`/riwayatpembersihan`):** Menampilkan 33 catatan proyek *tank cleaning* dari `04 November 2015` hingga `14 Agustus 2024`, memuat rentang tanggal, nama kapal beserta nomor IMO, jenis kapal, jenis residu minyak/pelumas, dan lokasi jetty atau perairan.

### Modul FR-07: Modul Transporter Limbah B3 dan Carousel Armada (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`)
* **Ringkasan (`/pengelolaanlimbah`):** Memaparkan definisi pengelolaan limbah B3 serta pengangkutan *Used Copper Slag* dan menyediakan dua tombol navigasi bertajuk **Prosedur Transportasi Limbah B3** (`/prosespengelolaan`) dan **Kegiatan Loading Copper Slag** (`/riwayatpengelolaan`).
* **Alur Transportasi dan Carousel (`/prosespengelolaan`):**
  * Menampilkan dua diagram gambar: `Flowchart Pengumpulan - Pengolahan LB3` (limbah cair/padat/IPAL, pelabelan, manifes/Festronik, jalur darat/laut, dan pengurusan dokumen bea cukai PIB/PEB untuk pengiriman keluar Batam) serta diagram `Proses Pengangkutan LB3` (10 tahapan koordinasi TPS, BAP DLH/BAPEDAL, manifes, hingga sertifikat selesai).
  * Menyediakan dua komponen carousel interaktif dengan tombol `Previous` dan `Next`: `Armada Darat Pengangkut Limbah B3` (6 truk bernopol `BM 8994 RO`, `BP 8015 FU` dengan penanda `EMERGENCY CALL: 0811 77 3131` pada badan truk, `BP 9113 VU`, `BP 9170 DU`, `BP 9172 EU`, `BP 9624 ZU`) dan `Armada Laut Pengangkut Limbah B3` (4 tugboat: `Garuda Sejati`, `Oceanic Dolphin`, `Solomon Dolphin`, `Whale 3`, serta 4 tongkang: `AST 2516`, `Caribbean Bay 2503`, `Jumeirah Bay 2307`, `Lintas Lautan 251`).
* **Riwayat Loading Copper Slag (`/riwayatpengelolaan`):** Menampilkan 14 catatan kegiatan *loading* dari `19 Juli 2012` hingga `14 Februari 2024` yang seluruhnya berlokasi di `Jetty PT. ASL Abadi 1` lengkap dengan pasangan tugboat dan tongkang.

### Modul FR-08: Formulir Penawaran dan Peta Kantor Cabang (`/kontak`)
* **Formulir `Hubungi Kami`:** Komponen `<form>` bawaan Framer (`action=null`, `method=null`, pengiriman ditangani oleh skrip runtime terkelola Framer) dengan 4 field wajib (`required`):
  * `Nama` (`name="Name"`, `type="text"`, placeholder `Roy Andrian`)
  * `Institusi` (`name="Institusi"`, `type="text"`, placeholder `PT. Enviro Cipta Lestari`)
  * `Email` (`name="Email"`, `type="email"`, placeholder `envirociptalestari@gmail.com`)
  * `Tujuan` (`name="Tujuan"`, `type="text"`, placeholder `Kerja Sama`)
  * Tombol submit `Kirim` yang memicu validasi HTML5 browser sebelum pengiriman diproses oleh platform Framer.
* **Peta Lokasi Tiga Cabang:** Menyematkan 3 komponen `<iframe>` Google Maps Embed (`https://maps.google.com/maps?q=<lat>,<lng>&z=18&output=embed`) disertai alamat, telepon, faks, dan surel teks biasa untuk Tanah Air Office Batam (`1.041169,104.003547`), Bumi Pertiwi Office Dumai (`1.680308,101.420271`), dan Nusa Bangsa Office Tanjung Balai Karimun (`1.037779,103.359438`).

### Modul FR-09: Animasi Scroll-Reveal, Pengelolaan Framer CMS, dan Pengalih Bahasa
* **Animasi Framer Motion:** Elemen konten dan tombol menerapkan efek transisi kemunculan saat digulir (*scroll-reveal*) dan interaksi hover/dialog dropdown.
* **Pengelolaan Konten Framer CMS & CDN:** Admin internal mengelola item koleksi terstruktur (seperti daftar riwayat pekerjaan dan mitra) serta tata letak kanvas responsif (Desktop, Tablet, Mobile) di ruang kerja Framer, memverifikasi hasil di *Preview*, lalu menerbitkannya ke Framer Global Edge CDN sekaligus memperbarui `/sitemap.xml`.
* **Kerangka Bahasa (`IDN` / `ENG`):** Menu bahasa pada header desktop dan drawer mobile menampilkan pilihan `IDN` (tertaut ke `/`) dan `ENG` (belum tertaut ke rute halaman Bahasa Inggris).

## 4. Penanganan Kesalahan, Keamanan, dan Perilaku Runtime
* **Penanganan Rute Tidak Ditemukan (HTTP 404):** Akses ke URL yang tidak terdaftar di `sitemap.xml` (seperti `/en` atau jalur acak) menampilkan halaman standar `Page Not Found | Framer` dengan tombol `Back to home`.
* **Penanganan Error & Proteksi Spam Formulir (`/kontak`):** Formulir `Hubungi Kami` (`action=null`, `method=null`) hanya mengandalkan validasi bawaan HTML5 peramban (`required` dan `type="email"`). Tidak tersedia pesan error UI kustom dengan alternatif fallback (seperti `mailto:`) jika pengiriman skrip Framer gagal/offline, pembatas panjang karakter (`maxLength`), maupun mekanisme anti-bot/CAPTCHA terlihat di sisi klien sehingga mitigasi spam bergantung pada filter bawaan platform Framer.
* **Penanganan Kegagalan Embed Eksternal (`<iframe>` Google Maps):** Ketiga sematan peta di `/kontak` mengarah ke `maps.google.com` tanpa *fallback* gambar peta statis apabila koneksi ke Google terblokir firewall jaringan korporat atau gagal dirender (saat gagal muat pada sebagian peramban, kontainer tampil sebagai kotak gelap kosong dan pengguna mengandalkan informasi alamat teks di sebelahnya).
* **Keamanan Sisi Klien dan Kontrol Akses Framer Workspace:** Situs tidak memuat kunci API privat, token database, maupun endpoint tulis publik di sisi browser; seluruh perubahan konten dan publikasi dilindungi oleh autentikasi akun serta izin editor pada ruang kerja internal `framer.com`.
* **Paparan Data Kontak & Privasi Alamat di Halaman Publik (`/latarbelakang`, `/kontak`, Footer):** Alamat surel korporat, surel pribadi Dewan Direksi (`susy.susy@rocketmail.com`), serta alamat tinggal/dinas anggota Dewan Direksi di `/latarbelakang` ditampilkan terbuka sebagai teks polos tanpa *obfuscation* terhadap bot pemindai email (*email harvesting*).
* **Perilaku Virtualisasi DOM Saat Scroll:** Mekanisme rendering Framer menyembunyikan atau menangguhkan keterlihatan elemen di luar viewport (`opacity: 0` hingga digulir), sehingga pembacaan konten halaman secara menyeluruh memerlukan guliran vertikal penuh.

## 5. Batasan Implementasi dan Temuan Audit Aktual (Known Limitations)
Berdasarkan pemeriksaan langsung terhadap situs produksi (`https://envirociptalestari.framer.website/`), terdapat beberapa keterbatasan dan cacat minor aktual yang tercatat pada versi 1.0:
* **Subdomain Bawaan Platform & Badge Atribusi:** Situs produksi berjalan di subdomain bawaan `*.framer.website` (`envirociptalestari.framer.website`) dan menampilkan badge permanen *Made in Framer*, belum terhubung ke domain kustom perusahaan.
* **Opsi Bahasa Inggris (`ENG`) Belum Aktif:** Tombol `ENG` pada menu Globe desktop dan bagian `BAHASA` mobile memiliki kursor pointer namun tidak memiliki tautan tujuan, dan akses langsung ke `/en` menghasilkan HTTP 404.
* **Satu Butir Menu Dropdown `Proyek` Tidak Tertaut:** Item ke-7 bernama `Pengelolaan Limbah B3 dalam Jasa Pengumpulan Limbah B3` pada dropdown `Proyek` (desktop maupun mobile) tidak memiliki tag `<a>` sehingga tidak melakukan navigasi saat diklik.
* **Logo Header Tidak Tertaut ke Beranda:** Gambar logo `PT. Enviro Cipta Lestari` di pojok kiri atas bilah navigasi belum dibungkus tautan ke `/`.
* **Tidak Ada Fitur Pencarian Situs:** Tidak terdapat kotak input pencarian maupun pemuatan file `searchIndex` JSON pada situs yang dipublikasikan.
* **Tanpa Filter, Pengurutan, atau Paginasi pada Daftar Panjang:** Direktori **105 perusahaan mitra** (`/kemitraan`), **33 riwayat kapal** (`/riwayatpembersihan`), dan **14 riwayat copper slag** (`/riwayatpengelolaan`) dimuat sekaligus dalam satu daftar vertikal panjang tanpa fitur filter, pengurutan, maupun paginasi.
* **Kontak Email, Telepon, dan Nomor Darurat:** Alamat surel dan nomor telepon pada footer serta `/kontak` belum memakai tautan `mailto:` atau `tel:`, sementara nomor `EMERGENCY CALL: 0811 77 3131` hanya terlihat tercetak di dalam foto badan truk `BP 8015 FU` pada carousel `/prosespengelolaan` (belum tersedia sebagai teks atau tautan panggilan tersendiri).
* **Diagram dan Tabel Spesifikasi Berbasis Gambar Raster Statis (`/prosespembersihan`, `/prosespengelolaan`):** Seluruh diagram flowchart dan tabel `Spesifikasi Peralatan` disematkan sebagai gambar raster statis (bukan HTML/SVG), sehingga teks di dalamnya mengecil secara proporsional di layar ponsel, tidak dapat disalin, tidak terindeks mesin pencari, dan tidak terbaca oleh *screen reader*.
* **Tag `<title>` Identik di Seluruh 13 Rute:** Seluruh 13 halaman memakai `<title>` yang sama (`PT. Enviro CIpta Lestari`), belum memiliki judul halaman unik per rute (misalnya `Kontak | PT. Enviro Cipta Lestari`) untuk kejelasan tab browser dan optimasi SEO per halaman.
* **Cacat Kontras Judul pada `/kemitraan`:** Sub-judul kategori `PERUSAHAAN MITRA PEMANFAAT` (khususnya bagian teks `PERUSAHAAN` dan `MITRA PEMANFAAT`) berwarna putih di atas latar krem muda sehingga hampir tidak terlihat.
* **Ketidaklengkapan Tabel Spesifikasi Peralatan pada `/prosespembersihan`:** Tabel disajikan sebagai dua gambar statis yang melewatkan nomor urut **#12** di antara baris 11 dan 13 (hanya 20 baris yang tampak: `1-11` dan `13-21`), serta memiliki sel tahun/kondisi/kepemilikan kosong pada item `#10` dan `#18`.
* **Ketidakkonsistenan Data dan Tipografi Minor:**
  * Penulisan `PT. Enviro CIpta Lestari` dengan huruf `I` kapital muncul di `<title>` seluruh halaman dan teks `Siapa Kami ?` beranda.
  * Beberapa salah ketik ditemukan di halaman konten, antara lain `seta` pada `/latarbelakang`, `SIGMA IINDONESIA` (dobel `I`) pada `/penghargaansertifikasi` (beserta 4 sertifikat Universitas Trisakti yang berada di bawah judul SIGMA tanpa sub-judul tersendiri), `Dry Dock Word`, `Slope & Slude`, `Telega`, dan `Earlangga` pada `/kemitraan`, `Bulk Carier`, `Darmaga`, dan `IMO 9V3737` pada `/riwayatpembersihan`, `Commersial Dolphin` dan `Montengo Bay` pada `/riwayatpengelolaan` (ditambah entri `07 Juni 2014 s/d 10 Juni 2014` yang memakai gaya heading berbeda dari 13 entri lainnya), serta `Breefing Safety`, `Gass Free`, dan `Pengelolah` pada gambar flowchart `/prosespembersihan`.
  * Kantor `Nusa Bangsa Office (Karimun)` mencantumkan nomor telepon, faks, dan email yang persis sama dengan kantor Batam, sementara sertifikat ISO yang ditampilkan mencantumkan masa berlaku hingga `13 May 2023` dan hak cipta footer tertera tahun `2024`.
