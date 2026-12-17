# Requirements Traceability Matrix (RTM) for PT Enviro Cipta Lestari Profile Website

This document maps end-to-end traceability from business objectives (**OBJ**) and business requirements (**BR**) in `BRD.md`, functional requirements (**FR**) and non-functional requirements (**NFR**) in `PRD.md` and `FSD.md`, business process elements (**BPMN**), and live Framer routes to acceptance criteria references (**User Stories in PRD**).

## 1. End-to-End Traceability Matrix

| Objective & Business ID | Functional ID | Requirement Description | BPMN Element | Framer Route / Component | Acceptance Criteria Ref | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01, OBJ-06, BR-01, BR-08** | **FR-01** | Global 5-item navigation, `Tentang Kami` and `Proyek` dropdowns, mobile drawer, global footer, `/sitemap.xml`, and `404` fallback | Sub-Process 6 (Responsive Navigation) | Global Header, Mobile Drawer, Footer, `/sitemap.xml`, `/* (404)` | **US-01** (`PRD.md`) | Implemented (7th `Proyek` menu item unlinked) |
| **OBJ-01, BR-01** | **FR-02** | Corporate Home page, *Hazardous Waste Expert* tagline, and service overview hubs | To-Be Process & Sub-Process 1 | `/`, `/tentangkami`, `/proyek` | **US-01** (`PRD.md`) | Implemented |
| **OBJ-01, BR-01** | **FR-03** | Founding history since 2010, vision-mission, and 3 Board of Directors cards | Sub-Process 1 (B2B Due Diligence) | `/latarbelakang` | **US-02** (`PRD.md`) | Implemented |
| **OBJ-02, BR-02** | **FR-04** | Showcase of 5 Batam awards, 3 ISO certificates (9001, 14001, 45001), BNSP/KEMNAKER credentials, DLH guidance, HSE training, and seminars | Sub-Process 1 (B2B Due Diligence) | `/penghargaansertifikasi` | **US-03** (`PRD.md`) | Implemented (ISO expiry displayed as May 2023) |
| **OBJ-02, BR-03** | **FR-05** | 6 core services with B3 hazard graphic and 105-company directory across 4 partner categories | Sub-Process 1 (B2B Due Diligence) | `/kemitraan` | **US-04** (`PRD.md`) | Implemented (low-contrast heading on utilizer list) |
| **OBJ-03, OBJ-04, BR-04, BR-05** | **FR-06** | Tank cleaning module, 8-step flowchart (KSOP/DLHK to KPLI-B3), 20-row equipment specs, and 33 vessel logs | Sub-Process 2 (Tank Cleaning SOP) | `/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan` | **US-05, US-06** (`PRD.md`) | Implemented (equipment row `#12` missing) |
| **OBJ-03, OBJ-04, BR-06, BR-07** | **FR-07** | B3 transporter module, 2 Festronik and PIB/PEB customs flowcharts, carousels for 6 land trucks (emergency call `0811 77 3131`) & 8 sea vessels, and 14 copper slag logs | Sub-Process 3 & 6 (B3 Transport & Carousels) | `/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan` | **US-07** (`PRD.md`) | Implemented |
| **OBJ-05, BR-08** | **FR-08** | `Hubungi Kami` form (4 required fields + HTML5 validation), social links, and 3 regional Google Maps embeds | Sub-Process 4 (Contact & Branches) | `/kontak`, Global Footer | **US-08** (`PRD.md`) | Implemented |
| **OBJ-01, OBJ-06, BR-01** | **FR-09** | Framer Motion scroll-reveal transitions, Framer CMS management, Global Edge CDN hosting, and `IDN`/`ENG` switcher shell | Sub-Process 5 & 6 (CMS Maintenance & UI) | Framer Workspace, Framer CMS, Global Edge CDN, Framer Motion, Language Menu | **US-01, US-09** (`PRD.md`) | Partial (`IDN` & CMS active, `ENG` unlinked) |

## 2. Traceability Coverage Summary
* **Total Business Objectives (`OBJ`):** 6 (`OBJ-01` to `OBJ-06`), all mapped to business requirements and live pages.
* **Total Business Requirements (`BR`):** 8 (`BR-01` to `BR-08`), 100% covered in production pages.
* **Total Functional Requirements (`FR`):** 9 (`FR-01` to `FR-09`), with 8 fully active modules and 1 partial module (`FR-09` English switcher).
* **Total User Stories (`US`):** 9 (`US-01` to `US-09`), all mapped to actual routes, Framer CMS workflows, and UI behaviors.
* **Persona Coverage (`PRD`):** 5 Personas (`Persona 1` to `Persona 5`); 4 personas fully served, while `Persona 5` (English-speaking international shipping clients) is accommodated only as an `IDN`/`ENG` menu shell.
* **Non-Functional Requirements Coverage (`NFR`):** 11 NFR standards in `PRD.md` mapped across Framer Global Edge CDN architecture, HTML5 validation, Indonesian localization, and accessibility notes in `FSD.md`.
* **Route, RBAC, & Sub-Process Coverage (`FSD` & `BPMN`):** All 13 content routes, `/sitemap.xml`, `404` fallback routing, 3 RBAC roles, and 6 critical BPMN sub-processes are mapped to live behavior.

### Traceability Caveats (Known Limitations)
* **English Language Switcher Status and `Persona 5` Gap (`FR-09`, `US-01`):** Although `ENG` appears in the desktop Globe dropdown and mobile `BAHASA` section, it is not linked to an `/en` route or translated pages (visiting `/en` returns HTTP 404), leaving **Persona 5**'s English-language requirement unfulfilled in production.
* **Unlinked 7th `Proyek` Menu Item (`FR-01`):** `Pengelolaan Limbah B3 dalam Jasa Pengumpulan Limbah B3` is listed in the dropdown menu without an active destination route (B3 collection details are covered across `/kemitraan`, `/pengelolaanlimbah`, and `/prosespengelolaan`).
* **Missing Site Search, Long-List Filtering/Pagination, & Clickable Contacts (`FR-01`, `FR-05`, `FR-06`, `FR-07`, `FR-08`):** The live site lacks a client-side search bar (`searchIndex`), omits filtering/sorting/pagination across 105 partners, 33 vessel logs, and 14 copper slag logs, lacks a home link on the header logo, and renders emails/phones plus `0811 77 3131` (only printed on truck photo `BP 8015 FU`) without `mailto:` or `tel:` URIs.
* **Static Raster Accessibility & Identical `<title>` Tags (`FR-01`, `FR-06`, `FR-07`, `NFR`):** Operational flowcharts and the `Spesifikasi Peralatan` table on `/prosespembersihan` and `/prosespengelolaan` are static raster images (non-responsive text, unselectable, invisible to screen readers), and all 13 routes share an identical `<title>` (`PT. Enviro CIpta Lestari`).
* **Platform Subdomain, Contact Privacy, & Form/Map Fallbacks (`FR-01`, `FR-03`, `FR-08`):** The site uses a `*.framer.website` subdomain with a *Made in Framer* badge, Karimun shares Batam's centralized contact details, Board addresses and emails on `/latarbelakang` are exposed in plain text without scraping obfuscation, and `/kontak` lacks custom form error fallbacks or static map fallbacks if Google Maps `<iframe>` embeds fail to load.
* **Visual and Data Hygiene Caveats (`FR-04`, `FR-05`, `FR-06`):** Minor visual/content defects remain on `/kemitraan` (white-on-cream utilizer heading), `/prosespembersihan` (missing equipment row `#12`), minor page typos, and `/penghargaansertifikasi` (ISO expiry displayed as May 2023).
