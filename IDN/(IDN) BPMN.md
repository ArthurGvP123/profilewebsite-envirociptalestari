# Model Proses Bisnis (BPMN) Website Profil PT Enviro Cipta Lestari

Dokumen ini membandingkan alur bisnis sebelum adanya situs web resmi (**As-Is**) dengan alur setelah **Website Profil PT Enviro Cipta Lestari** diluncurkan (**To-Be**), serta memetakan enam sub-proses kritikal terkait *due diligence* B2B, operasional layanan lapangan yang dipublikasikan, kontak cabang, pemeliharaan konten RBAC Framer, dan navigasi responsif beserta penanganan *edge case*.

## 1. Proses As-Is (Penyampaian Profil Konvensional)
Pada alur konvensional, pengenalan kapabilitas perusahaan kepada calon klien galangan kapal, manufaktur, atau sektor migas bergantung pada pengiriman dokumen profil cetak atau lampiran PDF melalui surat elektronik secara manual.

```mermaid
flowchart LR
    A["Calon Klien B2B Butuh Vendor B3 / Tank Cleaning"] --> B["Hubungi Staf PT. ECL untuk Minta Profil"]
    B --> C["Staf Kirim Proposal Cetak / PDF Statis Manual"]
    C --> D["Klien & Auditor Cek Legalitas, ISO, & Riwayat Proyek Secara Terpisah"]
    D --> E["Data Cepat Usang & Verifikasi Lokasi Cabang Lambat"]
    E -. "Proses Tender Tertunda" .-> A
```

### Hambatan Utama Proses As-Is
* **Distribusi Informasi Lambat:** Calon mitra tidak dapat meninjau legalitas, daftar armada, dan riwayat proyek perusahaan secara mandiri di luar jam kerja sebelum menghubungi staf.
* **Pembaruan Berkas Merepotkan:** Setiap penambahan riwayat kapal *tank cleaning* atau pengiriman *copper slag* mengharuskan penyuntingan ulang dokumen PDF dan pengiriman ulang ke calon mitra.
* **Verifikasi SOP dan Armada Kurang Visual:** Penjelasan tahapan izin KSOP/DLHK, manifes Festronik, bea cukai antar-pulau, serta foto armada darat dan laut sulit disajikan secara interaktif pada dokumen cetak statis.

## 2. Proses To-Be (Alur End-to-End di Website Profil PT Enviro Cipta Lestari)
Setelah situs berbasis Framer hadir, pengelola internal (RBAC Framer Workspace) menerbitkan bukti legalitas dan riwayat lapangan ke Global Edge CDN (terindeks otomatis di `/sitemap.xml`) sehingga calon klien B2B, auditor, maupun klien pelayaran internasional dapat melakukan penelusuran kredibilitas mandiri 24/7 sebelum mengajukan kerja sama.

```mermaid
flowchart TD
    subgraph Internal ["Admin CMS & Developer Framer (PT. ECL)"]
        M1["Kumpulkan Data ISO, Mitra, SOP, Armada, & Riwayat Lapangan"] --> M2["Kelola Desain Kanvas & Koleksi Framer CMS (RBAC)"]
        M2 --> M3["Publish ke Framer Global Edge CDN + Update /sitemap.xml"]
    end

    subgraph System ["Website Profil PT. Enviro Cipta Lestari (13 Rute + Sitemap + 404)"]
        S1["Beranda & Tentang Kami (/, /tentangkami, /latarbelakang)"]
        S2["Legalitas, ISO, & 105 Mitra (/penghargaansertifikasi, /kemitraan)"]
        S3["Hub Proyek (/proyek), Tank Cleaning SOP, & 33 Riwayat (/pembersihantangki, /prosespembersihan, /riwayatpembersihan)"]
        S4["SOP LB3 & Bea Cukai, Carousel Armada, & 14 Riwayat (/pengelolaanlimbah, /prosespengelolaan, /riwayatpengelolaan)"]
        S5["Form Hubungi Kami, Peta 3 Cabang (/kontak), Footer Sosial (IG/FB/LI), & Fallback 404"]
    end

    subgraph Client ["Calon Klien B2B, Auditor, & Klien Internasional"]
        C1["Akses Situs via Desktop / Mobile (Menu Bahasa IDN/ENG)"] --> C2["Tinjau Profil, Direksi, ISO, & Mitra"]
        C2 --> C3{"Layanan yang Dibutuhkan via /proyek?"}
        C3 -->|"Tank Cleaning"| C4["Pelajari SOP 8 Tahap, Peralatan, & 33 Riwayat Kapal"]
        C3 -->|"Transporter Limbah B3"| C5["Pelajari Alur Festronik/PIB-PEB, Armada Darat/Laut, & 14 Riwayat"]
        C4 --> C6["Buka /kontak atau Footer: Isi Formulir, Cek Peta/Cabang, & Sosial Media"]
        C5 --> C6
    end

    M3 --> System
    C1 --> S1
    C2 --> S2
    C4 --> S3
    C5 --> S4
    C6 --> S5
```

## 3. Sub-Proses Kritikal 1: Alur Penelusuran Kredibilitas dan Due Diligence B2B
Diagram berikut memetakan bagaimana manajer procurement atau auditor kepatuhan memverifikasi kelayakan perusahaan melalui rute profil dan kredibilitas situs.

```mermaid
flowchart TD
    D1["Auditor / Klien Buka Beranda (/)"] --> D2["Klik TELUSURI (/tentangkami) atau Dropdown Tentang Kami"]
    D2 --> D3["Periksa Sejarah 2010, Visi-Misi, & Dewan Direksi (/latarbelakang)"]
    D3 --> D4["Buka Penghargaan & Sertifikasi (/penghargaansertifikasi)"]
    D4 --> D5["Verifikasi 5 Penghargaan Batam, 3 ISO, BNSP/KEMNAKER, Bimtek DLH, HSE SIGMA, & Seminar Trisakti"]
    D5 --> D6["Buka Kemitraan (/kemitraan)"]
    D6 --> D7["Periksa 6 Layanan Inti, Simbol B3, & 105 Perusahaan Mitra di 4 Kategori"]
    D7 --> D8{"Lolos Tahap Awal Kredibilitas?"}
    D8 -->|"Ya"| D9["Lanjut Evaluasi Teknis Proyek (/proyek) atau Form Kontak (/kontak)"]
    D8 -->|"Tidak / Butuh Klarifikasi"| D10["Salin Email/Telepon Cabang (Teks Polos) atau Buka Sosial Media Footer"]
```

## 4. Sub-Proses Kritikal 2: Alur Operasional Pembersihan Tangki Kapal (SOP Dipublikasikan)
Diagram berikut memetakan alur kerja resmi *tank cleaning* kapal yang disajikan pada halaman `/prosespembersihan` beserta tahapan izin regulasi, dukungan 20 baris spesifikasi peralatan kerja, dan penyaluran residu limbah B3.

```mermaid
flowchart TD
    T1["Penerimaan PO ke PT. Enviro Cipta Lestari"] --> T2["Pengajuan Dokumen Izin Pengawasan ke KSOP & DLHK Prov. Kepri"]
    T2 --> T3{"Izin Disetujui (OK)?"}
    T3 -->|"Ya"| T4["Step 1: Briefing Safety & Step 2: Preparing APD"]
    T4 --> T5["Step 3: Gas Free & Step 4: De Mucking (Didukung Peralatan Spesifikasi)"]
    T5 --> T6["Step 5: Lifting & Step 6: Packing"]
    T6 --> T7["Step 7: Weighing & Step 8: Finishing"]
    T7 --> T8["Pembuatan Manifes Pengangkutan LB3"]
    T8 --> T9["Pengangkutan (Gate Pass & Timbangan) ke Gudang Pengumpul PT. ECL di KPLI-B3"]
    T9 --> T10["Penyerahan ke Pengolah / Pemanfaat Pihak Ketiga Resmi"]
```

## 5. Sub-Proses Kritikal 3: Alur Pengangkutan dan Pengumpulan Limbah B3 (SOP Dipublikasikan)
Diagram berikut memetakan alur pengumpulan dan transportasi limbah B3 jalur darat dan laut (termasuk kontak darurat `0811 77 3131` pada armada truk) yang didokumentasikan pada `/prosespengelolaan`, lengkap dengan percabangan tujuan dalam dan luar Batam.

```mermaid
flowchart TD
    W1["Penghasil Limbah Siapkan Limbah Cair/Padat Kemasan atau Air Limbah IPAL"] --> W2["Pemasangan Simbol & Label Jenis Limbah B3 + Cek TPS"]
    W2 --> W3["Permohonan & Persetujuan BAP ke DLH Setempat"]
    W3 --> W4["Pembuatan Dokumen Pengangkutan (Manifes Elektronik / Festronik)"]
    W4 --> W5["Loading ke Armada Darat (6 Truk / Emergency 0811 77 3131) atau Laut (8 Kapal)"]
    W5 --> W6{"Lokasi Tujuan Pengolah / Pemanfaat?"}
    W6 -->|"Dalam Batam"| W7["Penyimpanan Sementara KPLI-B3 / Kirim ke Pengolah di Batam + Terbit Sertifikat & Invoice"]
    W6 -->|"Luar Batam"| W8["Menuju Jetty/Pelabuhan & Proses Dokumen Bea Cukai (Cek Material, PIB/PEB)"]
    W8 --> W9["Pengiriman Laut ke Pengolah / Pemanfaat / Pemusnah di Luar Batam"]
    W7 --> W10["Pelaporan BAP & Manifes ke BAPEDAL/DLH serta Penerbitan Sertifikat Akhir"]
    W9 --> W10
```

## 6. Sub-Proses Kritikal 4: Alur Pengajuan Kontak Penawaran dan Pemilihan Kantor Cabang
Diagram berikut memetakan interaksi calon klien pada halaman `/kontak` dan global footer saat mengirim formulir `Hubungi Kami`, menyalin kontak cabang, mengecek peta Google Maps (termasuk fallback teks saat `<iframe>` gagal), atau mengakses media sosial resmi.

```mermaid
flowchart TD
    K1["Pengunjung Buka /kontak atau Global Footer"] --> K2{"Pilih Metode Komunikasi?"}
    K2 -->|"Formulir Web (/kontak)"| K3["Isi Nama, Institusi, Email, & Tujuan (HTML5 Required + Email Check)"]
    K3 --> K4{"Validasi Browser Lolos?"}
    K4 -->|"Tidak"| K5["Tampilkan Tooltip Peringatan HTML5 Browser"]
    K4 -->|"Ya"| K6["Klik Kirim -> Diproses Skrip Terkelola Framer"]
    K6 --> K6b{"Koneksi & Skrip Framer Normal?"}
    K6b -->|"Ya"| K6ok["Terkirim ke Pengelola via Framer Form"]
    K6b -->|"Gagal / Offline"| K6err["Tanpa Fallback Error UI Kustom -> Salin Email/Telp Manual"]
    K2 -->|"Kontak Cabang / Peta"| K7["Pilih Cabang: Batam, Dumai, atau Karimun (Kontak Karimun via Batam)"]
    K7 --> K8["Salin Telp, Faks, & Email Teks Polos + Muat Google Maps Iframe"]
    K8 --> K8b{"Iframe Peta Berhasil Dimuat?"}
    K8b -->|"Ya"| K8ok["Zoom / Geser Lokasi Peta Cabang"]
    K8b -->|"Diblokir / Gagal"| K8fb["Gunakan Teks Alamat Fisik Sebagai Fallback"]
    K2 -->|"Media Sosial Footer"| K9["Klik Ikon Instagram, Facebook, atau LinkedIn di Footer"]
```

## 7. Sub-Proses Kritikal 5: Alur Pemeliharaan Konten dan Publikasi Framer CMS (RBAC)
Diagram berikut memetakan proses operasional internal dengan pemisahan peran RBAC antara **Admin Konten CMS** dan **Pemilik Akun / Framer Developer** saat memperbarui konten dan memublikasikannya ke Global Edge CDN.

```mermaid
flowchart TD
    F1["Manajemen Serahkan Data Proyek / Sertifikat / Mitra Baru"] --> F2["Masuk ke framer.com (Autentikasi Akun & Izin RBAC)"]
    F2 --> F3{"Peran & Jenis Pembaruan?"}
    F3 -->|"Admin Konten CMS (Koleksi / Teks)"| F4["Create/Update/Delete Item di Koleksi Framer CMS"]
    F3 -->|"Pemilik / Developer Framer (Desain / Domain)"| F5["Sunting Komponen Kanvas, Breakpoint Desktop/Mobile, & Pengaturan Domain"]
    F4 --> F6["Pratinjau Hasil di Framer Preview"]
    F5 --> F6
    F6 --> F7{"Sesuai Standar Korporat?"}
    F7 -->|"Tidak"| F2
    F7 -->|"Ya"| F8["Klik Publish -> Deploy Otomatis ke Global Edge CDN & Perbarui /sitemap.xml"]
```

## 8. Sub-Proses Kritikal 6: Alur Navigasi Responsif, Penanganan Rute Tidak Valid, dan Carousel Armada
Diagram berikut memetakan pengalaman navigasi lintas perangkat (desktop vs mobile), perilaku aktual item yang belum tertaut dan rute `404`, serta interaksi kontrol carousel foto armada pada `/prosespengelolaan`.

```mermaid
flowchart TD
    N1["Pengunjung Muat Halaman atau Masukkan URL"] --> N0{"URL Terdaftar di /sitemap.xml?"}
    N0 -->|"Tidak (misal /en)"| N404["Tampil Page Not Found (404) + Tombol Back to home ke /"]
    N0 -->|"Ya (13 Rute Aktif)"| N2{"Lebar Layar Perangkat?"}
    N2 -->|"Desktop (misal 1440px)"| N3["5 Item Header Horizontal, Dropdown Dialog, & Ikon Globe Bahasa"]
    N2 -->|"Mobile / Tablet (misal 390px)"| N4["Header Ringkas + Tombol Hamburger Menu -> Drawer Vertikal"]
    N3 --> N5{"Jenis Item yang Diklik?"}
    N4 --> N5
    N5 -->|"Item Belum Tertaut (Logo, ENG, Item 7 Proyek)"| NNoOp["Tetap di Halaman Saat Ini (No-Op)"]
    N5 -->|"Tautan Aktif (13 Rute / Tombol TELUSURI)"| N6["Navigasi ke Halaman Tujuan"]
    N6 --> N7{"Berada di /prosespengelolaan?"}
    N7 -->|"Ya"| N8["Klik Previous/Next pada Carousel 6 Armada Darat & 8 Armada Laut"]
    N7 -->|"Tidak"| N9["Gulir Halaman untuk Memicu Animasi Scroll-Reveal Framer Motion"]
```

## 9. Ringkasan Peningkatan Proses (As-Is ke To-Be)
| Aspek Proses | Kondisi As-Is | Kondisi To-Be (Website Profil Framer) |
| :--- | :--- | :--- |
| **Akses Informasi Profil & Indeksasi** | Bergantung pengiriman proposal cetak/PDF via staf tanpa indeks daring | Terbuka 24/7 melalui 13 rute terindeks di `/sitemap.xml` dengan penanganan fallback `404` |
| **Verifikasi Legalitas & ISO** | Lampiran dokumen terpisah tanpa struktur seragam | Terpusat di `/penghargaansertifikasi` bersama daftar ahli bersertifikat, bimtek, dan seminar |
| **Bukti Kemitraan Industri** | Daftar klien tersebar di berbagai dokumen tender | Terkumpul rapi menjadi 105 mitra dalam 4 kategori di `/kemitraan` |
| **Penjelasan SOP & Peralatan** | Narasi teks panjang di proposal dokumen | Diagram alir visual (termasuk bea cukai PIB/PEB), 8 tahap *tank cleaning*, tabel alat, dan carousel 14 foto armada |
| **Pelacakan Rekam Jejak Proyek** | Rekap manual per permintaan penawaran | Terpublikasi permanen: 33 proyek *tank cleaning* dan 14 pengiriman *copper slag* |
| **Penjangkauan Tiga Kantor Cabang & Sosial** | Hanya teks alamat tanpa visualisasi lokasi | Halaman `/kontak` dengan formulir, 3 peta Google Maps, dan tautan footer ke Instagram, Facebook, serta LinkedIn |
| **Pemeliharaan Teknis Web** | Risiko penyuntingan PDF ulang atau sewa server manual | Pengelolaan visual berbasis RBAC di Framer CMS dan publikasi instan ke Global Edge CDN |

*(Catatan Kesenjangan Proses Tersisa pada v1.0: Versi rilis saat ini belum mengaktifkan terjemahan bahasa Inggris pada opsi `ENG` bagi klien internasional, belum menyediakan fitur pencarian atau filter pada daftar panjang, dan masih menyajikan diagram alir serta tabel peralatan sebagai gambar raster statis.)*
