# Dokumen Kebutuhan Bisnis Website Profil PT Enviro Cipta Lestari

Dokumen ini merumuskan tujuan bisnis, permasalahan transparansi vendor industri pengelolaan limbah B3, ruang lingkup proyek, analisis pemangku kepentingan beserta matriks RACI, kebutuhan bisnis utama, serta batasan dan asumsi pada **Website Profil PT Enviro Cipta Lestari**.

## 1. Kontrol Dokumen dan Metadata
* **Nama Proyek:** Website Company Profile PT. Enviro Cipta Lestari
* **Versi Dokumen:** 1.0
* **Status:** Disetujui (Sesuai Rilis Produksi)
* **Periode Pengembangan Awal:** 15 Juli 2024 sampai 16 Agustus 2024
* **Alamat Produksi:** `https://envirociptalestari.framer.website/`
* **Platform Pengembangan:** Framer (Visual Web Builder, Framer CMS, Framer Motion, Global Edge CDN)

## 2. Ringkasan Eksekutif
Perusahaan pengelola dan pengangkut limbah Bahan Berbahaya dan Beracun (B3) serta penyedia jasa pembersihan tangki kapal (*tank cleaning*) melayani sektor industri berisiko tinggi seperti galangan kapal, manufaktur, serta minyak dan gas. Sebelum menjalin kontrak kerja sama, calon klien B2B dan auditor kepatuhan wajib melakukan pemeriksaan ketat (*vendor due diligence*) terhadap legalitas izin Kementerian Lingkungan Hidup dan Kehutanan (KLHK), sertifikasi sistem manajemen mutu/K3/lingkungan (ISO), kompetensi personel, kapasitas armada serta peralatan, hingga rekam jejak proyek sebelumnya.

Selama ini penyampaian profil perusahaan bergantung pada pengiriman berkas proposal cetak atau dokumen PDF statis secara manual melalui surel, yang lambat diperbarui dan menyulitkan penelusuran cepat oleh calon mitra internasional maupun auditor lapangan. **Website Profil PT Enviro Cipta Lestari** hadir sebagai etalase digital korporat yang menyajikan legalitas, prosedur operasional standar (SOP), direktori kemitraan, armada darat dan laut, rekam jejak historis pekerjaan, serta akses kontak multi-cabang secara terbuka dan terstruktur.

## 3. Tujuan Bisnis dan Metrik Keberhasilan
| ID Tujuan | Tujuan Bisnis | Indikator Keberhasilan |
| :--- | :--- | :--- |
| **OBJ-01** | Mendigitalkan identitas korporat dan meningkatkan keterjangkauan penemuan daring | Situs web publik terindeks di `/sitemap.xml` dengan 13 rute responsif yang memuat sejarah sejak 2010, visi-misi, Dewan Direksi, dan ringkasan layanan |
| **OBJ-02** | Mempercepat proses *vendor due diligence* dan audit kepatuhan klien B2B | Seluruh penghargaan Pemko Batam, sertifikasi ISO (9001, 14001, 45001), sertifikat kompetensi ahli, serta direktori mitra industri tersedia terbuka untuk diverifikasi |
| **OBJ-03** | Menampilkan transparansi prosedur keselamatan dan kepatuhan regulasi B3 | Tersedia penjabaran alur kerja *tank cleaning* (termasuk izin KSOP/DLHK dan spesifikasi peralatan) serta alur transportasi limbah B3 berbasis manifes Festronik dan dokumen kepabeanan |
| **OBJ-04** | Membuktikan kapabilitas operasional melalui rekam jejak proyek nyata | Situs menampilkan arsip terstruktur 33 riwayat pekerjaan *tank cleaning* kapal, 14 riwayat *loading copper slag*, serta foto 6 armada darat dan 8 armada laut |
| **OBJ-05** | Mempermudah pengajuan penawaran tender dan komunikasi lintas wilayah operasional | Tersedia formulir kontak penawaran, tautan kanal media sosial resmi (Instagram, Facebook, LinkedIn), serta alamat, telepon, email, dan peta lokasi tiga kantor cabang (Batam, Dumai, Karimun) |
| **OBJ-06** | Menjamin kemudahan pembaruan profil tanpa beban pemeliharaan server backend | Situs berjalan di infrastruktur *serverless* Framer dengan pembaruan konten terpusat di ruang kerja visual dan Framer CMS |

## 4. Ruang Lingkup Proyek

### Dalam Ruang Lingkup (In-Scope)
* Perancangan arsitektur informasi, navigasi global lintas perangkat (dropdown menu desktop, drawer menu mobile, footer seragam, kerangka UI pemilih bahasa `IDN`/`ENG`), berkas `/sitemap.xml`, halaman fallback `404 Page Not Found`, serta 13 rute halaman publik responsif melalui platform Framer.
* Penyajian profil korporat: beranda (`/`) dengan slogan *Enviro Is Us, Hazardous Waste Expert*, ringkasan tentang kami (`/tentangkami`), serta sejarah, visi-misi, dan profil Dewan Direksi (`/latarbelakang`).
* Penyajian bukti legalitas dan kredibilitas: penghargaan Pemerintah Kota Batam (2013-2017), sertifikasi ISO 9001:2015, ISO 14001:2015, dan ISO 45001:2018, serta daftar sertifikat kompetensi tenaga ahli (BNSP, KEMNAKER RI, Penanganan Barang Berbahaya), bimbingan teknis DLH, pelatihan HSE SIGMA INDONESIA, dan seminar/webinar Universitas Trisakti (`/penghargaansertifikasi`).
* Publikasi katalog 6 layanan inti beserta ilustrasi simbol klasifikasi bahaya B3 dan direktori 105 perusahaan mitra B2B yang terbagi dalam 4 kategori (`/kemitraan`).
* Dokumentasi layanan dan SOP *tank cleaning* lengkap dengan flowchart 8 langkah (izin KSOP/DLHK hingga KPLI-B3), tabel spesifikasi peralatan, dan 33 catatan riwayat pembersihan tangki kapal (`/proyek`, `/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`).
* Dokumentasi layanan transportasi limbah B3 lengkap dengan dua diagram alir operasional (termasuk alur dokumen bea cukai PIB/PEB untuk pengiriman keluar Batam), carousel interaktif 6 unit armada truk darat dan 8 unit armada laut (tugboat dan tongkang), serta 14 catatan riwayat *loading copper slag* (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`).
* Penyediaan formulir kontak kerja sama (`Nama`, `Institusi`, `Email`, `Tujuan`), informasi kontak lengkap, tautan media sosial resmi (Instagram, Facebook, LinkedIn), serta tiga sematan Google Maps kantor cabang Batam, Dumai, dan Tanjung Balai Karimun (`/kontak` dan footer global).

### Di Luar Ruang Lingkup (Out-of-Scope)
* Portal login pelanggan, manajemen akun mitra, maupun sistem pemesanan atau pembayaran daring (*e-commerce* / *payment gateway*).
* Sistem pelacakan status pengiriman limbah atau pemantauan manifes elektronik Festronik KLHK secara *real-time* di dalam situs.
* Backend REST API kustom, basis data relasional/NoSQL eksternal, maupun mesin pencari konten *full-text* kustom.
* Integrasi sistem CRM eksternal, *ticketing* internal, *auto-responder* surel kustom, percakapan *live chat*, maupun kalkulator jarak/ongkos logistik berbasis API peta berbayar.
* Implementasi penuh terjemahan halaman Bahasa Inggris (`/en`) dan pembangunan halaman terpisah khusus untuk layanan Pengumpulan Limbah B3 (butir ke-7 pada menu dropdown `Proyek` baru disiapkan sebagai placeholder menu antarmuka).

## 5. Analisis Pemangku Kepentingan dan Matriks RACI
| Peran | Deskripsi Aktor | Tanggung Jawab Utama di Sistem |
| :--- | :--- | :--- |
| **Calon Klien B2B** | Manajer HSE/Procurement dari galangan kapal, manufaktur, dan sektor migas | Meninjau profil perusahaan, memeriksa daftar mitra, mengevaluasi SOP dan armada, serta mengirim permintaan kerja sama lewat halaman kontak |
| **Auditor Kepatuhan & Regulator** | Auditor eksternal sertifikasi ISO serta instansi KLHK/DLHK/KSOP | Memverifikasi rekam jejak penghargaan, sertifikasi tenaga ahli, alur izin pengawasan, dan kelayakan peralatan |
| **Manajemen PT. Enviro Cipta Lestari** | Dewan Direksi dan tim operasional/HSE perusahaan | Menyuplai data legalitas, sertifikat, foto armada, daftar mitra, dan arsip riwayat proyek serta meninjau kesesuaian konten sebelum rilis |
| **Web Designer & Framer Developer** | Pengembang antarmuka dan pengelola teknis Framer (IT Intern) | Merancang arsitektur informasi, membangun tata letak responsif dan animasi Framer, mengelola koleksi CMS, serta memublikasikan situs ke Global Edge CDN |

### Matriks RACI Aktivitas Utama
| Aktivitas | Calon Klien B2B & Auditor | Manajemen Perusahaan | Web Designer & Framer Developer |
| :--- | :---: | :---: | :---: |
| Penyediaan Data Legalitas, SOP, & Riwayat Proyek | I | R, A | C |
| Perancangan Struktur Situs & Visual Framer | I | C | R, A |
| Peninjauan Kepatuhan & Persetujuan Rilis Konten | I | A | R |
| Penelusuran Profil, Audit Kredibilitas, & Pengajuan Kontak | R, A | I | C |
| Pemeliharaan Publikasi CDN & Pembaruan CMS | I | C | R, A |

*(Keterangan: R = Responsible, A = Accountable, C = Consulted, I = Informed)*

## 6. Kebutuhan Bisnis (Business Requirements)
* **BR-01 (Identitas Korporat, Tata Kelola, dan Navigasi Lintas Perangkat):** Situs harus menyajikan identitas resmi PT. Enviro Cipta Lestari sejak tahun 2010, visi-misi perusahaan, profil Dewan Direksi, serta navigasi responsif lintas desktop dan mobile yang terindeks di `/sitemap.xml` guna membangun kepercayaan awal dan aksesibilitas pemangku kepentingan.
* **BR-02 (Transparansi Penghargaan, ISO, dan Kompetensi Ahli):** Situs harus menampilkan rekam jejak penghargaan Pemerintah Kota Batam, sertifikasi sistem manajemen ISO, serta sertifikasi kompetensi personel K3, pengelolaan limbah B3, dan partisipasi pelatihan/seminar lingkungan secara terstruktur.
* **BR-03 (Direktori Layanan dan Jaringan Kemitraan B2B):** Situs harus memaparkan cakupan layanan inti serta mengelompokkan perusahaan mitra penghasil limbah, pemanfaat/pemusnah, mitra pembersihan tangki, dan mitra transporter sebagai bukti penerimaan industri.
* **BR-04 (Dokumentasi Teknis Pembersihan Tangki Kapal):** Situs harus menjelaskan urgensi, tahapan prosedur kerja terstandar (izin KSOP/DLHK hingga manifestasi limbah ke KPLI-B3), serta spesifikasi peralatan kerja *tank cleaning*.
* **BR-05 (Arsip Riwayat Pekerjaan Pembersihan Tangki):** Situs harus mempublikasikan daftar historis kapal yang pernah ditangani beserta nomor IMO, tipe kapal, jenis limbah residu, periode kerja, dan lokasi galangan/jetty.
* **BR-06 (Dokumentasi Teknis Transportasi Limbah B3, Kepabeanan, dan Kapasitas Armada):** Situs harus menampilkan alur pengangkutan dan pengumpulan limbah B3 sesuai manifes Festronik (termasuk prosedur dokumen bea cukai PIB/PEB untuk pengiriman keluar kawasan Batam) beserta visualisasi nyata armada truk darat dan armada laut (tugboat dan tongkang).
* **BR-07 (Arsip Riwayat Pengangkutan Copper Slag Laut):** Situs harus mendokumentasikan riwayat berkala aktivitas *loading* material *Used Copper Slag* beserta tanggal pelaksanaan, armada tugboat/tongkang, dan lokasi jetty.
* **BR-08 (Akses Penawaran Kerja Sama, Kanal Sosial, dan Lokasi Multi-Cabang):** Situs harus menyediakan formulir pengajuan kontak kerja sama, alamat dan kontak resmi tiga kantor cabang (Batam, Dumai, Karimun) lengkap dengan peta lokasi serta tautan media sosial resmi perusahaan.

## 7. Batasan dan Asumsi Bisnis
* **Ketergantungan Platform Pihak Ketiga (Framer):** Seluruh hosting, rendering statis, sertifikat SSL, manajemen CMS, dan pemrosesan formulir kontak bergantung pada ketersediaan infrastruktur layanan Framer.
* **Batasan Subdomain dan Atribusi Platform Framer:** Situs produksi saat ini berjalan pada subdomain bawaan `*.framer.website` (`envirociptalestari.framer.website`) dan menampilkan badge permanen *Made in Framer*, belum menggunakan domain kustom korporat (misalnya `.co.id` atau `.com`).
* **Sifat Konten Statis dan Kesegaran Data Pasca Serah Terima:** Data riwayat proyek (yang pada rilis ini berhenti pada `14 Agustus 2024` untuk *tank cleaning* dan `14 Februari 2024` untuk *copper slag*), sertifikat ISO (tercantum masa berlaku hingga `13 May 2023`), dan daftar mitra tidak terhubung ke sistem operasional internal; keakuratan data ke depan bergantung pada pembaruan dan *re-publish* manual oleh pengelola internal di Framer.
* **Prosedur Penawaran dan Transaksi Offline:** Formulir kontak berfungsi sebagai pintu masuk inisiasi komunikasi; negosiasi harga kontrak, survei lapangan, verifikasi manifes Festronik, dan penagihan tetap berlangsung di luar situs web.
* **Sentralisasi Kontak Cabang Karimun melalui Batam:** Pada data yang dipublikasikan, kantor `Nusa Bangsa Office (Karimun)` mencantumkan nomor telepon, faks, dan email yang sama dengan `Tanah Air Office (Batam)`, dengan asumsi koordinasi komunikasi telepon dan surel cabang Karimun ditangani terpusat melalui kantor Batam.
* **Batasan Konten Visual Berbasis Gambar Statis:** Diagram alir operasional dan tabel spesifikasi peralatan pada `/prosespembersihan` dan `/prosespengelolaan` disematkan sebagai gambar raster statis (termasuk baris `#12` yang terlewat di antara baris 11 dan 13 pada gambar tabel peralatan), sehingga isinya tidak dapat diseleksi sebagai teks HTML, tidak terindeks sebagai teks oleh mesin pencari, dan tidak terbaca langsung oleh *screen reader*.
* **Ketergantungan Layanan Eksternal Google Maps:** Penampilan peta lokasi tiga kantor cabang pada `/kontak` bergantung pada ketersediaan layanan `maps.google.com` dan dukungan `<iframe>` pada peramban pengguna.
* **Asumsi Keaslian Dokumen Perusahaan:** Seluruh data sertifikasi, penghargaan, nama perusahaan mitra, foto armada, dan daftar kapal historis bersumber dari dokumen internal resmi yang diserahkan oleh manajemen PT. Enviro Cipta Lestari pada periode pengerjaan Juli sampai Agustus 2024.
* **Status Fungsionalitas Dwibahasa dan Menu Tambahan:** Pada rilis produksi saat ini, seluruh konten tampil dalam Bahasa Indonesia, tombol `ENG` di pemilih bahasa dan butir ke-7 pada menu dropdown `Proyek` belum terhubung ke halaman tujuan aktif.
