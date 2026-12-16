# Website Profil PT Enviro Cipta Lestari

Website company profile korporat B2B resmi untuk **PT. Enviro Cipta Lestari**, perusahaan spesialis pengelolaan, pengangkutan, pengumpulan limbah Bahan Berbahaya dan Beracun (B3), serta jasa pembersihan tangki kapal (*tank cleaning*) yang berbasis di Batam, Dumai, dan Tanjung Balai Karimun.

* **Live Application:** `https://envirociptalestari.framer.website/`
* **Repository:** `https://github.com/ArthurGvP123/profilewebsite-envirociptalestari`
* **Platform Pengembangan:** Framer (No-Code Visual Builder, Framer CMS, Framer Motion, Global Edge CDN)

## Tentang Proyek
Situs web ini menggantikan proposal profil perusahaan cetak dan berkas PDF konvensional menjadi 13 halaman web responsif yang dapat diaudit kapan saja oleh calon klien galangan kapal, manufaktur, industri minyak dan gas, klien pelayaran internasional, maupun regulator lingkungan hidup (KLHK/DLHK/KSOP). Platform ini memadukan tata letak modern, alur proses operasional tervisualisasi, arsip rekam jejak proyek, serta direktori kantor cabang lintas wilayah.

## Fitur Utama
* **Navigasi Global dan Halaman Hub:** Header 5 menu (`Beranda`, dropdown `Tentang Kami`, dropdown `Proyek`, `Kontak`, dan ikon Globe `IDN`/`ENG`), drawer *hamburger* mobile, berkas `/sitemap.xml`, fallback `404 Page Not Found`, serta halaman hub `/tentangkami` dan `/proyek`.
* **Profil Korporat dan Tata Kelola:** Sejarah pendirian sejak 2010, visi-misi keberlanjutan, dan profil 3 Dewan Direksi (`/latarbelakang`).
* **Penghargaan dan Sertifikasi Resmi:** 5 penghargaan lingkungan Pemerintah Kota Batam (2013-2017), 3 sertifikat ISO (9001:2015, 14001:2015, 45001:2018), serta daftar tenaga ahli bersertifikat BNSP, KEMNAKER RI, bimbingan teknis DLH, pelatihan HSE SIGMA, dan seminar Universitas Trisakti (`/penghargaansertifikasi`).
* **Kemitraan Strategis B2B:** 6 cakupan layanan inti dengan ilustrasi simbol bahaya B3 dan direktori 105 perusahaan mitra dalam 4 kategori industri (`/kemitraan`).
* **Layanan Pembersihan Tangki Kapal:** Flowchart 8 tahap pengerjaan *tank cleaning* dengan perizinan KSOP/DLHK, tabel spesifikasi 20 baris peralatan kerja, serta arsip 33 riwayat pekerjaan kapal (`/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`).
* **Layanan Transporter Limbah B3:** Dua diagram alir pengelolaan, manifes Festronik, dan dokumen bea cukai PIB/PEB luar Batam, carousel interaktif 6 unit armada darat (termasuk nomor darurat `0811 77 3131` pada unit `BP 8015 FU`) dan 8 unit armada laut, serta arsip 14 riwayat *loading Used Copper Slag* (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`).
* **Formulir Penawaran, Media Sosial, dan Peta Cabang:** Formulir kontak kerja sama (`Hubungi Kami` dengan validasi HTML5), tiga sematan peta Google Maps (Batam, Dumai, Karimun), dan tautan media sosial resmi di global footer (Instagram, Facebook, LinkedIn) (`/kontak`).

## Tech Stack
* **Visual Builder & CMS:** Framer, Framer CMS (dengan kontrol RBAC workspace)
* **Animasi & Interaksi:** Framer Motion Engine (scroll-reveal, dropdown `<dialog>`, carousel armada)
* **Peta & Kanal Kontak:** Built-in Framer Form, Google Maps Embed (`<iframe>`), Tautan Sosial Resmi
* **Hosting & Distribusi:** Framer Global Edge CDN (aset statis terkompilasi, `/sitemap.xml`, HTTPS otomatis)

## Peta 13 Rute Halaman Produksi
```text
/                         # Beranda (Hero, Siapa Kami, Tujuan Kami)
/tentangkami              # Hub Profil Perusahaan
/latarbelakang            # Sejarah 2010, Visi-Misi, Dewan Direksi
/penghargaansertifikasi   # Penghargaan Batam, ISO 9001/14001/45001, Sertifikasi Ahli
/kemitraan                # 6 Layanan Inti & 105 Perusahaan Mitra B2B
/proyek                   # Hub Layanan Operasional
/pembersihantangki         # Ringkasan Layanan Tank Cleaning
/prosespembersihan        # Flowchart 8 Tahap & Spesifikasi Peralatan
/riwayatpembersihan       # 33 Rekam Jejak Pekerjaan Kapal (2015-2024)
/pengelolaanlimbah        # Ringkasan Transporter Limbah B3
/prosespengelolaan        # Flowchart LB3/PIB-PEB, Alur 10 Tahap, & Carousel 14 Armada
/riwayatpengelolaan       # 14 Rekam Jejak Loading Copper Slag (2012-2024)
/kontak                   # Formulir Hubungi Kami & 3 Peta Kantor Cabang
/sitemap.xml              # Indeks XML 13 Rute Halaman Produksi
/*                        # Halaman Fallback 404 Page Not Found
```

## Pengelolaan dan Pembaruan di Framer
Karena proyek ini dibuat menggunakan platform visual **Framer** tanpa repositori kode sumber lokal (*no-code*), alur pemeliharaan dilakukan langsung melalui ruang kerja Framer sesuai hak akses RBAC:
1. Masuk ke akun pengelola di `framer.com` dan buka proyek **PT. Enviro Cipta Lestari**.
2. Untuk menambah catatan kapal *tank cleaning*, riwayat *loading copper slag*, atau memperbarui teks dan gambar armada, sunting koleksi pada tab **CMS** atau komponen kanvas pada breakpoint Desktop (`1440px`), Tablet, dan Mobile (`390px`).
3. Uji navigasi dropdown, carousel, validasi form, dan tautan eksternal melalui fitur **Preview**.
4. Tekan tombol **Publish** di pojok kanan atas untuk menyebarkan perubahan secara otomatis ke Framer Global Edge CDN sekaligus memperbarui `/sitemap.xml`.

## Dokumentasi Proyek
Telusuri dokumentasi lengkap proyek pada repositori ini untuk memahami konteks bisnis, alur proses operasional, spesifikasi halaman, pelacakan kebutuhan, hingga panduan penggunaan situs:
* [Indeks Utama (PT Enviro Cipta Lestari)](./%28IDN%29%20Index.md): Buka ringkasan eksekutif, rangkuman portofolio, dan direktori indeks seluruh dokumen proyek.
* [BRD (Business Requirements Document)](./%28IDN%29%20BRD.md): Pelajari tujuan bisnis, batasan ruang lingkup, matriks RACI pemangku kepentingan, dan batasan bisnis.
* [PRD (Product Requirements Document)](./%28IDN%29%20PRD.md): Tinjau 5 persona pengguna, *user stories* (`US-01` s.d. `US-09`), prioritas kebutuhan fungsional, dan 11 standar non-fungsional.
* [BPMN (Business Process Model)](./%28IDN%29%20BPMN.md): Lihat pemodelan proses *As-Is* vs *To-Be* serta diagram enam sub-proses kritikal termasuk RBAC Framer CMS dan penanganan `404`.
* [FSD (Functional Specification Document)](./%28IDN%29%20FSD.md): Pahami arsitektur Framer, peta rute + `/sitemap.xml`/`404`, matriks RBAC, spesifikasi modul fungsional, catatan privasi/error, dan batasan sistem saat ini.
* [RTM (Requirements Traceability Matrix)](./%28IDN%29%20RTM.md): Lacak keselarasan *end-to-end* mulai dari tujuan bisnis, kebutuhan fungsional, 5 Persona, 11 NFR, alur BPMN, rute/RBAC, hingga kriteria penerimaan dan *caveats*.
* [User Guide](./%28IDN%29%20User_Guide.md): Ikuti tutorial langkah demi langkah dan panduan praktis bagi calon klien B2B, auditor kepatuhan, dan pengelola konten internal.

## Tangkapan Layar Aplikasi

**Halaman Utama (Home)**

![Home](../assets/Home.webp)

---

**Penghargaan dan Sertifikasi ISO/Ahli (Awards and Certification)**

![Awards and Certification](../assets/Awards%20and%20Certification.webp)

---

**Direktori Kemitraan B2B (Partnership)**

![Partnership](../assets/Partnership.webp)

---

**Prosedur dan Peralatan Pembersihan Tangki (Tank Cleaning Process)**

![Tank Cleaning Process](../assets/Tank%20Cleaning%20Process.webp)

---

**Prosedur Transportasi Limbah B3 dan Armada (Hazardous Waste Transportation Process)**

![Hazardous and Toxic Waste Transportation Process](../assets/Hazardous%20and%20Toxic%20Waste%20Transportation%20Process.webp)

---

**Halaman Kontak dan Peta Tiga Cabang (Contact)**

![Contact](../assets/Contact.webp)
