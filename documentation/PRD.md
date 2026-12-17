# Product Requirements Document for PT Enviro Cipta Lestari Profile Website

This document outlines the product vision, user personas, user stories with acceptance criteria, prioritized functional requirements, and non-functional standards for the **PT Enviro Cipta Lestari Profile Website**.

## 1. Document Information
* **Product Name:** PT. Enviro Cipta Lestari Company Profile Website
* **Release Version:** 1.0 (Production Live)
* **Primary Tech Stack:** Framer, Framer CMS, Framer Motion, Framer Global Edge CDN, Google Maps Embed (`<iframe>`)
* **Related Documents:** `BRD.md`, `BPMN.md`, `FSD.md`, `RTM.md`, `README.md`, `User_Guide.md`

## 2. Background and Problem Statement
Operating since 2010 across Batam, Dumai, and Karimun, PT. Enviro Cipta Lestari undergoes rigorous vendor qualification reviews from shipyards, industrial manufacturers, and energy companies. Sharing static PDF company profiles over email made it difficult to keep recent project logs current, limited interactive verification of fleet capacity and compliance SOPs, and slowed prospective clients from locating regional branch offices. Built on Framer, this website consolidates corporate governance, regulatory proof, and operational track records into a fast, responsive web experience.

## 3. User Personas
* **Persona 1 (B2B Procurement / HSE Manager):** Representatives from shipyards, manufacturing facilities, or oil and gas firms seeking a licensed B3 transporter or ship tank cleaning contractor. They need clear proof of industry partners, fleet assets, safety SOPs, and a direct inquiry form.
* **Persona 2 (Compliance Auditor & Environmental Regulator):** External ISO auditors or government/port inspectors (KLHK, DLH, KSOP) checking supervision permit workflows, ISO management system certificates, and personnel competency credentials.
* **Persona 3 (Prospective Strategic Partner / General Visitor):** Waste utilizers, maritime logistics partners, or business visitors exploring company background, leadership structure, and office locations across Riau Islands and Riau.
* **Persona 4 (Internal Content Admin & Framer Developer):** Internal staff or developer responsible for updating CMS project records, replacing visual assets, and publishing site revisions without managing backend servers.
* **Persona 5 (International Shipping & Multinational Industrial Client):** Foreign vessel owners, international shipping agents, or multinational industrial partners operating across the Batam, Dumai, and Karimun free trade zones who require English-language company and service documentation via the language switcher (`IDN`/`ENG`).

## 4. User Stories and Acceptance Criteria

### US-01: Site Navigation, Language Menu, 404 Handling, and Overview Discovery
As a prospective B2B client, I want intuitive desktop and mobile navigation across corporate sections so that I can quickly locate relevant services and credentials.
* Desktop header displays `Beranda`, `Tentang Kami` dropdown (3 active links), `Proyek` dropdown (6 active links plus 1 unlinked placeholder item), `Kontak`, and a Globe language icon (`IDN` linked to `/`, `ENG` unlinked), collapsing into a mobile hamburger drawer on smaller viewports.
* The home page (`/`) and overview hubs (`/tentangkami`, `/proyek`) feature `TELUSURI` CTA buttons navigating directly to target pages, while all 13 pages share a consistent global footer.
* Navigating to any URL outside `/sitemap.xml` (such as `/en`) renders the `Page Not Found | Framer` fallback page with a `Back to home` button returning to `/`.

### US-02: Company Background and Board of Directors Verification
As a prospective partner, I want to read the founding history, vision, mission, and leadership directory so that I can assess PT. Enviro Cipta Lestari's corporate governance.
* `/latarbelakang` presents the company origin story since 2010, 1 `VISI` statement, and 3 `MISI` pillars.
* The `Dewan Direksi` section displays profile cards (title, name, address, and email) for the President Commissioner, President Director, and Commissioner.

### US-03: Awards, ISO, and Specialist Competency Inspection
As a compliance auditor or vendor evaluator, I want to review government awards, ISO certificates, and personnel certifications so that I can validate quality and safety readiness.
* `/penghargaansertifikasi` displays 5 Batam City Government awards (2013 to 2017) and 3 ISO certificate cards (ISO 9001:2015, ISO 14001:2015, ISO 45001:2018) with EA Code and dates.
* The specialist certification section lists personnel credentials from BNSP Indonesia, KEMNAKER RI, DLH Batam City (covering Environmental Approval Semester Reporting / Perseling and B3 Waste Management Technical Guidance), Dangerous Goods Handling, SIGMA INDONESIA Advance HSE Training, and Universitas Trisakti environmental seminars/webinars.

### US-04: Core Services and Industrial Partner Directory Review
As a B2B procurement manager, I want to inspect service scopes alongside past and current industrial partners so that I can gauge market reputation.
* `/kemitraan` outlines 6 core services accompanied by hazardous waste symbol visuals.
* The directory groups 105 companies into four distinct sections: B3 waste generators (44), waste utilizers/destroyers (29), tank cleaning partners (14), and B3 waste transporters (18).

### US-05: Tank Cleaning SOP and Equipment Evaluation
As a shipyard HSE officer, I want to examine the tank cleaning procedure and equipment inventory so that I can verify confined-space safety compliance.
* `/pembersihantangki` summarizes tank cleaning objectives and links directly to procedures (`/prosespembersihan`) and vessel history (`/riwayatpembersihan`).
* `/prosespembersihan` presents the operational flowchart covering PO intake, KSOP and DLHK Kepri supervision permits, 8 field steps (*Safety Briefing* to *Finishing*), B3 manifesting to KPLI-B3, and the equipment specification table (20 visible equipment rows numbered `1-11` and `13-21` detailing capacity, quantity, year, condition, and ownership status).

### US-06: Tank Cleaning Vessel Track Record Review
As a maritime client, I want to inspect previously serviced vessels and shipyard locations so that I have evidence of hands-on maritime experience.
* `/riwayatpembersihan` lists 33 historical tank cleaning projects spanning November 2015 to August 2024.
* Each record includes execution dates, vessel name and IMO number, vessel type, waste type (`Crude Oil`, `Oli Pelumas`, `MFO`), and jetty or anchorage location.

### US-07: B3 Waste Transport Workflow, Fleet Carousels, and Copper Slag History
As an industrial waste generator, I want to review B3 transport workflows, inspect photos of land trucks and marine vessels, and check past loading logs so that I can trust logistical capacity.
* `/pengelolaanlimbah` provides direct action buttons for **Prosedur Transportasi Limbah B3** (`/prosespengelolaan`) and **Kegiatan Loading Copper Slag** (`/riwayatpengelolaan`).
* `/prosespengelolaan` displays the B3 collection-treatment flowchart (including Festronik manifests and customs PIB/PEB clearance outside Batam), the 10-step DLH/BAPEDAL transport workflow, and two interactive carousels for 6 land trucks (including `EMERGENCY CALL: 0811 77 3131` visible on unit `BP 8015 FU`) and 8 sea vessels (4 tugboats and 4 barges).
* `/riwayatpengelolaan` lists 14 *Used Copper Slag* loading operations at Jetty PT. ASL Abadi 1 from July 2012 to February 2024 with tugboat and barge pairings.

### US-08: Inquiry Submission and Branch Office Location Lookup
As a prospective client, I want to submit an inquiry form and locate the nearest regional office on a map so that I can initiate tender discussions promptly.
* `/kontak` provides the `Hubungi Kami` form with 4 required fields (`Nama`, `Institusi`, `Email`, `Tujuan`) and a `Kirim` submit button, enforcing HTML5 `required` checks and email formatting (`type="email"`) in the browser.
* The branch directory and global footer provide addresses, phone/fax numbers, emails, social media links (Instagram, Facebook, LinkedIn), and three Google Maps embeds for Batam, Dumai, and Tanjung Balai Karimun.

### US-09: Framer CMS Content Maintenance and CDN Publishing (Internal Admin)
As an internal content admin or Framer developer (Persona 4), I want to update project logs, partner lists, and visual assets inside the Framer workspace and publish directly to CDN so that the corporate profile stays up to date without backend server administration.
* Administrators can edit Framer CMS collections (such as tank cleaning history and copper slag loading logs) as well as responsive canvas components (Desktop, Tablet, Mobile) inside Framer Workspace.
* Updates can be verified via **Preview** before one-click **Publish** deployment to Framer Global Edge CDN with `/sitemap.xml` automatically updated.

## 5. Core Functional Requirements (MoSCoW Prioritization)
| ID | Requirement Name | Priority | Business Source |
| :--- | :--- | :--- | :--- |
| **FR-01** | Global Multi-Route Navigation, Dropdown Menus, and Responsive Mobile Drawer | Must Have | BR-01, BR-08 |
| **FR-02** | Corporate Home Page, About Us Hub, and Projects Hub | Must Have | BR-01 |
| **FR-03** | Company Background, Vision-Mission, and Board of Directors Module | Must Have | BR-01 |
| **FR-04** | Batam Awards, ISO Certifications, and Specialist Competency Showcase | Must Have | BR-02 |
| **FR-05** | Core Services List and 105-Company B2B Partner Directory | Must Have | BR-03 |
| **FR-06** | Tank Cleaning Module, 8-Step Flowchart, Equipment Table, and 33 Vessel Records | Must Have | BR-04, BR-05 |
| **FR-07** | B3 Transporter Module, 10-Step Workflow, Fleet Carousels, and 14 Copper Slag Logs | Must Have | BR-06, BR-07 |
| **FR-08** | Inquiry Contact Form and Three-Branch Google Maps Directory | Must Have | BR-08 |
| **FR-09** | Scroll-Reveal Motion, Framer CMS Content Management, and Language Switcher Shell (`IDN`/`ENG`) | Could Have | BR-01 |

## 6. Non-Functional Requirements (NFR)
* **Asset Delivery Performance and Availability:** All 13 public routes are served as compiled static assets over **Framer Global Edge CDN** with automatic HTTPS and low latency without manual server upkeep.
* **Cross-Device Responsiveness:** Layouts adapt smoothly across desktop (e.g. `1440px`), tablet, and mobile (`390px`) viewports, converting horizontal desktop links into a collapsible hamburger menu.
* **Site Indexability:** An active `/sitemap.xml` endpoint (HTTP `200 OK`) exposes all 13 production routes for search engine discovery.
* **UI and Carousel Responsiveness:** Land and sea fleet carousels switch slides cleanly via `Previous` and `Next` controls without page reloads, powered alongside scroll-reveal effects by **Framer Motion**.
* **Client-Side Form Validation:** The `Hubungi Kami` form enforces HTML5 `required` attributes on all four fields (`Nama`, `Institusi`, `Email`, `Tujuan`) and validates email formatting via `type="email"`.
* **Zero-Server Attack Surface:** With no client-exposed backend database credentials or authentication endpoints, backend credential exposure risks are eliminated.
* **Visual Legibility, Contrast, and Technical Content Accessibility:** Text and interactive controls must maintain clear readability across backgrounds (contrast defect on `PERUSAHAAN MITRA PEMANFAAT` is recorded in `FSD.md`). In addition, operational flowcharts and the equipment specification table on `/prosespembersihan` and `/prosespengelolaan` are currently static raster images, preventing text selection and direct screen reader parsing.
* **Indonesian Localization and Regulatory Terminology:** All live content uses Indonesian, local date formatting (for example `05 Agustus 2024`), and Indonesian regulatory terminology (KLHK, DLHK, KSOP, BNSP, KEMNAKER RI, Festronik, PIB/PEB), while Persona 5's English requirement (`ENG`) is currently represented only as a UI menu shell.
* **External Service Dependency and Information Fallback:** Site delivery depends on **Framer Platform** availability (CDN and `/kontak` form handling) as well as **`maps.google.com`** for three branch map `<iframe>` embeds; if map embeds are blocked on restricted corporate networks, full plain-text branch addresses remain accessible on `/kontak` and the global footer.
* **Modern Browser Compatibility and JavaScript Dependency:** Desktop `<dialog>` dropdowns, Framer Motion *scroll-reveal* effects (`opacity: 0` until entering the viewport), and interactive fleet carousels require modern browsers with JavaScript enabled.
* **Visual Media Optimization and Fallback Route Handling (`404`):** Fleet photos and operational diagrams are served via Framer CDN asset optimization to remain lightweight on cellular connections at shipyards and jetties, paired with standard `404 Page Not Found` handling containing a `Back to home` recovery button.
