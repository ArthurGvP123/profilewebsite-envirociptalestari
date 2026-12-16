# Functional Specification Document (FSD) for PT Enviro Cipta Lestari Profile Website

This document details the Framer visual canvas architecture, 13-route public sitemap with system/fallback routes, Role-Based Access Control (RBAC) matrix, functional module behaviors, external integrations, and observed technical limitations for the **PT Enviro Cipta Lestari Profile Website**.

## 1. System Overview and Architecture
The PT Enviro Cipta Lestari Profile Website is built as a static web experience and managed CMS on **Framer**, compiled into responsive HTML/CSS/JavaScript bundles and served globally over **Framer Global Edge CDN** with automatic HTTPS encryption.

```mermaid
flowchart TD
    Visitor["Visitor / B2B Client / Auditor"] --> CDN["Framer Global Edge CDN (HTTPS)"]
    CDN --> Bundle["Static HTML/CSS/JS & Framer Motion Runtime"]
    Bundle --> Shell["Global Navigation Shell (Header, Dropdown Dialogs, Mobile Drawer, Footer)"]
    Bundle --> Pages["13 Public Routes Listed in /sitemap.xml + 404 Fallback"]
    Pages --> Media["Static Images, Operational Flowcharts, & Fleet Carousels"]
    Pages --> ContactForm["Built-in Framer Form (/kontak)"]
    Pages --> Maps["Google Maps Embed Iframes (3 Branch Coordinates)"]
    Pages --> Social["External Social Links (IG, FB, LinkedIn)"]
    Admin["Content Admin & Framer Developer"] --> Workspace["Framer Workspace & CMS"]
    Workspace --> CDN
```

## 2. Route Map and Role-Based Access Control (RBAC)

### A. Public, System, and Fallback Route Map
All 13 content routes below are registered in `/sitemap.xml` (`HTTP 200 OK`) as public read-only views (except form submission on `/kontak`), while authoring and publishing are restricted to the internal Framer workspace.

| Route | Page Title / Endpoint | HTTP Status | Access and Purpose |
| :--- | :--- | :---: | :--- |
| `/` | Home | `200 OK` | Landing page, corporate tagline, `Siapa Kami ?`, and `Tujuan Kami` |
| `/tentangkami` | About Us | `200 OK` | Overview hub linking to background, certifications, and partnerships |
| `/latarbelakang` | Company Background | `200 OK` | History since 2010, vision-mission, and 3 Board of Directors profiles |
| `/penghargaansertifikasi` | Awards & Certifications | `200 OK` | 5 Batam awards, 3 ISO certificates, and personnel competency cards |
| `/kemitraan` | Partnership | `200 OK` | 6 core services and 105 partner companies across 4 categories |
| `/proyek` | Projects | `200 OK` | Overview hub linking to tank cleaning and B3 waste transporter |
| `/pembersihantangki` | Tank Cleaning | `200 OK` | Tank cleaning service overview with links to SOP and history |
| `/prosespembersihan` | Tank Cleaning Process | `200 OK` | 8-step flowchart (KSOP/DLHK permits to KPLI-B3) and equipment table |
| `/riwayatpembersihan` | Tank Cleaning History | `200 OK` | Archive of 33 vessel tank cleaning projects (2015 to 2024) |
| `/pengelolaanlimbah` | B3 Waste Transporter | `200 OK` | B3 waste management overview with links to procedures and history |
| `/prosespengelolaan` | B3 Transportation Process | `200 OK` | Two B3 flowcharts plus carousels for 6 land trucks and 8 sea vessels |
| `/riwayatpengelolaan` | B3 Transportation History | `200 OK` | Archive of 14 *Used Copper Slag* sea loading logs (2012 to 2024) |
| `/kontak` | Contact | `200 OK` | `Hubungi Kami` form and 3 branch offices with Google Maps embeds |
| `/sitemap.xml` | XML Sitemap Index | `200 OK` | Framer-managed XML index listing all 13 public content routes |
| `/*` (e.g. `/en`) | 404 Fallback Page | `404 Not Found` | Renders `Page Not Found \| Framer` with a `Back to home` button to `/` |

### B. Role-Based Access Control (RBAC) Matrix
Because the public site has no visitor login portal, permissions are separated between public site visitors and internal Framer workspace operators:

| Role | View 13 Public Routes | Submit `/kontak` Form | Create/Update/Delete Framer CMS Items | Edit Canvas Design & Domain Settings | Publish to Global Edge CDN |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Public Visitor / B2B Client / Auditor** | Yes (*Read-Only*) | Yes | No | No | No |
| **Internal CMS Content Admin** | Yes | Yes | Yes (via Framer Workspace) | Limited (Page Copy) | Yes (if editor-permitted) |
| **Account Owner / Framer Developer** | Yes | Yes | Yes | Yes | Yes |

## 3. Functional Module Specifications

### Module FR-01: Global Navigation, Dropdown Menus, and Responsive Mobile Drawer
* **Desktop Header (`1440px`):** Displays top-left logo and 5 horizontal items: `Beranda` (`/`), `Tentang Kami` (opens `<dialog>` dropdown with `Latarbelakang`, `Penghargaan dan Sertifikasi`, `Kemitraan`), `Proyek` (opens `<dialog>` dropdown with 6 active links and 1 unlinked item), `Kontak` (`/kontak`), and a Globe icon (`IDN`/`ENG` language menu).
* **Mobile Header (`390px` & `862px`):** Collapses into a 2-line hamburger button at the top right opening a vertical drawer with `Beranda`, `Kontak`, `Tentang Kami`, `Proyek`, and `BAHASA` sections.
* **Global Footer:** Identical across all 13 routes, displaying plain-text addresses, phone/fax numbers, and emails for three branches (Batam, Dumai, Karimun) without `tel:` or `mailto:` links, 3 official social icon links under `Terhubung dengan kami` (Instagram: `https://www.instagram.com/pt.eclbatam/`, Facebook: `https://www.facebook.com/PT.EnviroCiptaLestari/?locale=id_ID`, LinkedIn: `https://www.linkedin.com/company/pt-enviro-cipta-lestari/`), copyright `Copyrights © 2024, PT Enviro Cipta Lestari`, and the floating `Made in Framer` badge linking to `https://www.framer.com/`.

### Module FR-02: Corporate Home and Discovery Hubs (`/`, `/tentangkami`, `/proyek`)
* **Home (`/`):** Renders the hero banner `PT. Enviro Cipta Lestari` and `Enviro is Us, Hazardous Waste Expert`, followed by `Siapa Kami ?` (`TELUSURI` -> `/tentangkami`) and `Tujuan Kami` (`TELUSURI` -> `/proyek`).
* **About Us (`/tentangkami`):** Displays 3 summary sections (`Latar Belakang`, `Penghargaan dan Sertifikasi`, `Kemitraan`), each with a `TELUSURI` button to its respective sub-page.
* **Projects (`/proyek`):** Displays 2 summary sections (`Pembersihan Tangki`, `Pengelolaan Limbah B3`), each linking via `TELUSURI` to `/pembersihantangki` and `/pengelolaanlimbah`.

### Module FR-03: Company Background, Vision-Mission, and Board of Directors (`/latarbelakang`)
* Presents the `Awal Mula Perusahaan` narrative founded in Batam in 2010 by Environmental Engineering graduates, 1 `VISI` statement, and 3 `MISI` pillars.
* Renders 3 `Dewan Direksi` cards for President Commissioner (`Earlyana Komala Sari`), President Director (`Susilo Yonosisworo Sutjipto`), and Commissioner (`Susy`) with addresses and emails.

### Module FR-04: Official Awards, ISO Certifications, and Specialist Competencies (`/penghargaansertifikasi`)
* **Corporate Awards:** Displays 5 Batam City Government award cards ordered in reverse chronological order from 2017 down to 2013.
* **ISO Management Certifications:** Displays 3 `Certificate of Registration` cards issued by JSI (EA Code 39, Bronze Level, initial `13 May 2020`, certificate date `13 May 2022`, expiry `13 May 2023`) for `ISO 9001:2015`, `ISO 14001:2015`, and `ISO 45001:2018`.
* **Personnel Competency Certifications:** Displays certificate holder cards grouped by issuer: BNSP Indonesia (5 General OHS Experts, 1 Oil & Gas OHS Supervisor, 3 B3 Waste Management), KEMNAKER RI (1 General OHS Expert, 2 OHS Technical Training), DLH Batam City (Perseling and 2 B3 Technical Guidance), Dangerous Goods Handling (1 holder), SIGMA INDONESIA Advance HSE Training (4 holders), and 4 Universitas Trisakti seminar/webinar certificates.

### Module FR-05: Core Services and B2B Partner Directory (`/kemitraan`)
* Presents the `LAYANAN KAMI` section listing 6 core services alongside B3 hazard classification symbol graphics.
* Lists **105 partner companies** categorized into 4 groups: `PERUSAHAAN MITRA PENGHASIL LIMBAH B3` (44), `PERUSAHAAN MITRA PEMANFAAT` (29), `PERUSAHAAN MITRA PEKERJAAN PEMBERSIHAN TANGKI` (14), and `PERUSAHAAN MITRA TRANSPORTER LIMBAH B3` (18).

### Module FR-06: Ship Tank Cleaning Module (`/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`)
* **Overview (`/pembersihantangki`):** Explains tank cleaning benefits and links via two action cards labeled **Bagaimana Pembersihan Tangki Dilaksanakan** (`/prosespembersihan`) and **Kegiatan Pembersihan yang Sudah Terselesaikan** (`/riwayatpembersihan`).
* **Procedures and Equipment (`/prosespembersihan`):** Renders the `Flowchart Pembersihan Tangki Kapal` diagram image (PO intake, KSOP and DLHK Kepri supervision permit submission, 8 execution steps from *Briefing Safety* to *Finishing*, B3 manifest issuance, gate pass/weighbridge to KPLI-B3 warehouse, and third-party processing) plus `Spesifikasi Peralatan` as 2 stacked table images showing 20 equipment rows (`1-11` and `13-21`) across item number, equipment name, specification/capacity, quantity, year, condition, and ownership (`Milik Sendiri`) columns.
* **Vessel History (`/riwayatpembersihan`):** Displays 33 tank cleaning records from `04 November 2015` to `14 August 2024`, noting date range, vessel name and IMO number, vessel type, waste type, and jetty/anchorage location.

### Module FR-07: B3 Waste Transporter and Fleet Carousels (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`)
* **Overview (`/pengelolaanlimbah`):** Defines B3 waste procedures plus *Used Copper Slag* transport and provides two action buttons labeled **Prosedur Transportasi Limbah B3** (`/prosespengelolaan`) and **Kegiatan Loading Copper Slag** (`/riwayatpengelolaan`).
* **Transportation Workflows and Carousels (`/prosespengelolaan`):**
  * Renders two workflow diagram images: `Flowchart Pengumpulan - Pengolahan LB3` (liquid/solid/WWTP waste, labeling, Festronik manifests, land/sea haulage, and customs PIB/PEB clearance outside Batam) and `Proses Pengangkutan LB3` (10-step coordination with TPS, DLH/BAPEDAL BAP, manifests, and completion certificates).
  * Provides two interactive carousels with `Previous` and `Next` buttons: `Armada Darat Pengangkut Limbah B3` (6 trucks: `BM 8994 RO`, `BP 8015 FU` featuring `EMERGENCY CALL: 0811 77 3131` on the truck body, `BP 9113 VU`, `BP 9170 DU`, `BP 9172 EU`, `BP 9624 ZU`) and `Armada Laut Pengangkut Limbah B3` (4 tugboats: `Garuda Sejati`, `Oceanic Dolphin`, `Solomon Dolphin`, `Whale 3`; and 4 barges: `AST 2516`, `Caribbean Bay 2503`, `Jumeirah Bay 2307`, `Lintas Lautan 251`).
* **Copper Slag Loading History (`/riwayatpengelolaan`):** Lists 14 loading operations from `19 July 2012` to `14 February 2024`, all located at `Jetty PT. ASL Abadi 1` with tugboat and barge pairs.

### Module FR-08: Inquiry Form and Branch Office Maps (`/kontak`)
* **`Hubungi Kami` Form:** Built-in Framer `<form>` (`action=null`, `method=null`, submitted via Framer's managed runtime script) containing 4 `required` inputs:
  * `Nama` (`name="Name"`, `type="text"`, placeholder `Roy Andrian`)
  * `Institusi` (`name="Institusi"`, `type="text"`, placeholder `PT. Enviro Cipta Lestari`)
  * `Email` (`name="Email"`, `type="email"`, placeholder `envirociptalestari@gmail.com`)
  * `Tujuan` (`name="Tujuan"`, `type="text"`, placeholder `Kerja Sama`)
  * Submit button `Kirim` triggering browser HTML5 validation before managed Framer submission.
* **Three-Branch Google Maps:** Embeds 3 Google Maps `<iframe>` widgets (`https://maps.google.com/maps?q=<lat>,<lng>&z=18&output=embed`) alongside plain-text addresses, phone/fax numbers, and emails for Tanah Air Office Batam (`1.041169,104.003547`), Bumi Pertiwi Office Dumai (`1.680308,101.420271`), and Nusa Bangsa Office Tanjung Balai Karimun (`1.037779,103.359438`).

### Module FR-09: Scroll-Reveal Motion, Framer CMS Management, and Language Switcher Shell
* **Framer Motion Animations:** Content blocks and buttons apply scroll-linked reveal effects alongside hover transitions and `<dialog>` dropdown menus.
* **Framer CMS & CDN Publishing:** Internal administrators update structured collections (such as operational logs and partner rosters) and responsive canvas components (Desktop, Tablet, Mobile) inside Framer Workspace, verify via Preview, and publish to Framer Global Edge CDN with automatic `/sitemap.xml` updates.
* **Language Switcher Shell (`IDN` / `ENG`):** Desktop Globe menu and mobile `BAHASA` section expose `IDN` (linked to `/`) and `ENG` (currently unlinked).

## 4. Error Handling, Security, and Runtime Behavior
* **404 Not Found Handling:** Navigating to any route outside `sitemap.xml` (such as `/en`) displays Framer's standard `Page Not Found | Framer` view with a `Back to home` action.
* **Form Error Handling and Spam Protection (`/kontak`):** The `Hubungi Kami` form (`action=null`, `method=null`) relies solely on browser HTML5 validation (`required` and `type="email"`). There is no custom UI error message with a fallback option (such as `mailto:`) if Framer's submission script fails or the user is offline, no input length limits (`maxLength`), and no visible client-side CAPTCHA/anti-bot widget, leaving spam mitigation dependent on Framer's built-in filtering.
* **External Embed Failure Handling (`<iframe>` Google Maps):** All three branch maps on `/kontak` embed `maps.google.com` without a static map image fallback if Google services are blocked by corporate firewalls or fail to render (when blocked in certain environments, containers render as solid dark rectangles and visitors rely on the adjacent plain-text address).
* **Client-Side Security Posture and Framer Workspace Access Control:** No private API keys, database tokens, or public write endpoints are exposed in browser bundles; all content modifications and publishing actions are gated by account authentication and editor permissions inside `framer.com`.
* **Public Contact and Address Exposure (`/latarbelakang`, `/kontak`, Footer):** Corporate emails, a Board member's personal email (`susy.susy@rocketmail.com`), and residential/official addresses of the Board of Directors on `/latarbelakang` are rendered openly in plain text without obfuscation against email-harvesting bots.
* **Scroll-Driven DOM Virtualization:** Framer hides or defers offscreen elements (`opacity: 0`) until scrolled into view, meaning full page inspection requires scrolling down the viewport.

## 5. Implementation Limitations and Observed Audit Findings (Known Limitations)
Live verification of `https://envirociptalestari.framer.website/` identified the following actual limitations and minor defects in release 1.0:
* **Default Platform Subdomain and Attribution Badge:** The live site runs on a default `*.framer.website` subdomain (`envirociptalestari.framer.website`) and displays a persistent *Made in Framer* badge rather than a custom corporate domain.
* **Unlinked English Language Option (`ENG`):** Clicking `ENG` in the desktop Globe menu or mobile `BAHASA` menu performs no navigation, and direct access to `/en` returns HTTP 404.
* **Unlinked 7th Item in `Proyek` Dropdown:** `Pengelolaan Limbah B3 dalam Jasa Pengumpulan Limbah B3` renders with `cursor=pointer` in both desktop and mobile menus but has no `<a>` link.
* **Unlinked Header Brand Logo:** Clicking the top-left `PT. Enviro Cipta Lestari` logo image does not navigate back to `/`.
* **No Site Search Functionality:** No search input or `searchIndex` JSON payload is present on the published site.
* **No Filtering, Sorting, or Pagination on Long Lists:** The **105 partner companies** (`/kemitraan`), **33 vessel records** (`/riwayatpembersihan`), and **14 copper slag logs** (`/riwayatpengelolaan`) render all at once in long vertical lists without filtering, sorting, or pagination controls.
* **Plain-Text Contacts and Unlinked Emergency Number:** Email addresses and telephone numbers in the footer and `/kontak` are not wrapped in `mailto:` or `tel:` links, while `EMERGENCY CALL: 0811 77 3131` is only visible printed on the photo of truck `BP 8015 FU` inside the `/prosespengelolaan` carousel (not provided as selectable text or a `tel:` link).
* **Static Raster Flowcharts and Equipment Table (`/prosespembersihan`, `/prosespengelolaan`):** All operational flowcharts and the `Spesifikasi Peralatan` table are embedded as static raster images (not HTML or SVG), causing text inside them to shrink on mobile screens, preventing text selection, blocking search text indexing, and preventing screen reader parsing.
* **Identical `<title>` Tag Across All 13 Routes:** All 13 pages share the same `<title>` (`PT. Enviro CIpta Lestari`) instead of route-specific page titles (such as `Kontak | PT. Enviro Cipta Lestari`) for browser tab clarity and per-page SEO.
* **Low-Contrast Sub-Heading on `/kemitraan`:** `PERUSAHAAN MITRA PEMANFAAT` renders with white text for `PERUSAHAAN` and `MITRA PEMANFAAT` against a cream background, making it nearly invisible.
* **Incomplete Equipment Table Image on `/prosespembersihan`:** `Spesifikasi Peralatan` is embedded as two stacked raster images skipping row **#12** between rows 11 and 13 (20 visible rows: `1-11` and `13-21`), with blank Year/Condition/Ownership cells on items `#10` and `#18`.
* **Minor Copywriting and Data Inconsistencies:**
  * `PT. Enviro CIpta Lestari` with a capital `I` appears in `<title>` across all pages and in the Home `Siapa Kami ?` paragraph.
  * Minor typos appear across pages: `seta` on `/latarbelakang`, `SIGMA IINDONESIA` (double `I`) on `/penghargaansertifikasi` (where 4 Universitas Trisakti seminar cards also appear under the SIGMA heading without a separate heading), `Dry Dock Word`, `Slope & Slude`, `Telega`, and `Earlangga` on `/kemitraan`, `Bulk Carier`, `Darmaga`, and `IMO 9V3737` on `/riwayatpembersihan`, `Commersial Dolphin` and `Montengo Bay` on `/riwayatpengelolaan` (plus `07 Juni 2014 s/d 10 Juni 2014` styled as H3 headings unlike the other 13 entries), and `Breefing Safety`, `Gass Free`, and `Pengelolah` inside the `/prosespembersihan` flowchart image.
  * `Nusa Bangsa Office (Karimun)` shares identical phone, fax, and email values (`07784432013` / `07787432012` / `envirociptalestari@gmail.com`) with the Batam office, while displayed ISO certificates list expiry `13 May 2023` alongside a `2024` footer copyright.
