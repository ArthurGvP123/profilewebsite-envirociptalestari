# PT Enviro Cipta Lestari Profile Website

> **Languages:** [English Documentation](./ENG/%28ENG%29%20Index.md) | [Dokumentasi Bahasa Indonesia](./IDN/%28IDN%29%20Index.md)

Official B2B corporate profile website for **PT. Enviro Cipta Lestari**, a specialist in Hazardous and Toxic (B3) waste management, transportation, collection, and maritime tank cleaning operating across Batam, Dumai, and Tanjung Balai Karimun.

* **Live Application:** `https://envirociptalestari.framer.website/`
* **Repository:** `https://github.com/ArthurGvP123/profilewebsite-envirociptalestari`
* **Platform Stack:** Framer (No-Code Visual Builder, Framer CMS, Framer Motion, Global Edge CDN)

## About
This website replaces static printed brochures and PDF proposals with 13 responsive web pages built for instant compliance verification by shipyards, industrial manufacturers, oil and gas companies, international shipping clients, and environmental regulators (KLHK/DLHK/KSOP). It combines modern visual layout, illustrated operational SOPs, verified field track records, and multi-branch office access.

## Key Features
* **Global Navigation and Discovery Hubs:** Five-item desktop header (`Beranda`, `Tentang Kami` dropdown, `Proyek` dropdown, `Kontak`, and `IDN`/`ENG` Globe menu), mobile hamburger drawer, `/sitemap.xml`, `404 Page Not Found` fallback, and `/tentangkami` and `/proyek` hub pages.
* **Corporate Profile and Governance:** Founding history since 2010, sustainability vision and mission, and Board of Directors directory (`/latarbelakang`).
* **Official Awards and Certifications:** 5 Batam City Government environmental awards (2013-2017), 3 ISO certificates (9001:2015, 14001:2015, 45001:2018), and BNSP, KEMNAKER RI, DLH technical guidance, SIGMA HSE training, and Universitas Trisakti seminar listings (`/penghargaansertifikasi`).
* **B2B Strategic Partnerships:** 6 core service scopes with B3 hazard symbol graphics and a categorized directory of 105 industrial partner companies (`/kemitraan`).
* **Maritime Tank Cleaning Service:** 8-step operational flowchart with KSOP/DLHK permit workflows, 20-row equipment specifications, and 33 vessel tank cleaning records (`/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`).
* **B3 Waste Transporter Service:** Two operational, Festronik manifest, and outside-Batam PIB/PEB customs flowcharts, interactive carousels for 6 land trucks (including emergency call `0811 77 3131` on unit `BP 8015 FU`) and 8 sea vessels, and 14 *Used Copper Slag* sea loading records (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`).
* **Cooperation Inquiry Form, Social Channels, and Branch Maps:** `Hubungi Kami` contact form with HTML5 validation, three Google Maps embeds (Batam, Dumai, Karimun), and official social links in the global footer (Instagram, Facebook, LinkedIn) (`/kontak`).

## Tech Stack
* **Visual Builder & CMS:** Framer, Framer CMS (with workspace RBAC permissions)
* **Animation & Interactivity:** Framer Motion Engine (scroll-reveal transitions, `<dialog>` dropdowns, fleet carousels)
* **Maps & Contact Channels:** Built-in Framer Form, Google Maps Embed (`<iframe>`), Official Social Links
* **Hosting & Delivery:** Framer Global Edge CDN (compiled static assets, `/sitemap.xml`, automatic HTTPS)

## Production Route Map (13 Pages + System/Fallback)
```text
/                         # Home (Hero, Siapa Kami, Tujuan Kami)
/tentangkami              # Corporate Overview Hub
/latarbelakang            # History Since 2010, Vision-Mission, Board of Directors
/penghargaansertifikasi   # Batam Awards, ISO 9001/14001/45001, Specialist Certifications
/kemitraan                # 6 Core Services & 105 B2B Partner Companies
/proyek                   # Operational Services Hub
/pembersihantangki         # Tank Cleaning Overview
/prosespembersihan        # 8-Step Flowchart & Equipment Specifications
/riwayatpembersihan       # 33 Vessel Tank Cleaning Records (2015-2024)
/pengelolaanlimbah        # B3 Waste Transporter Overview
/prosespengelolaan        # B3/PIB-PEB Flowcharts, 10-Step Workflow, & 14-Unit Fleet Carousels
/riwayatpengelolaan       # 14 Copper Slag Loading Records (2012-2024)
/kontak                   # Hubungi Kami Form & 3 Regional Branch Maps
/sitemap.xml              # XML Sitemap Index Listing 13 Production Routes
/*                        # 404 Page Not Found Fallback Page
```

## Managing and Updating in Framer
Because this project was created using **Framer** without a local source code repository (*no-code*), maintenance takes place inside the Framer workspace according to RBAC permissions:
1. Sign in to the authorized account at `framer.com` and open the **PT. Enviro Cipta Lestari** workspace.
2. To add tank cleaning logs, copper slag loading records, or update fleet copy and imagery, edit collections in the **CMS** tab or visual canvas components across Desktop (`1440px`), Tablet, and Mobile (`390px`) breakpoints.
3. Verify dropdown navigation, fleet carousels, form validation, and external links via **Preview**.
4. Click **Publish** in the top-right corner to deploy updates automatically to Framer Global Edge CDN and refresh `/sitemap.xml`.

## Documentation
* **Indonesian Documentation:** [Buka Dokumentasi Bahasa Indonesia (IDN)](./IDN/%28IDN%29%20Index.md)
Explore the complete project documentation in this repository for business context, operational flows, functional specifications, traceability, and user instructions:
* [Master Index (PT Enviro Cipta Lestari)](./ENG/%28ENG%29%20Index.md): Open the main project overview, portfolio summary, and full documentation directory.
* [BRD (Business Requirements Document)](./ENG/%28ENG%29%20BRD.md): Review business objectives, project scope, stakeholder RACI matrix, and business constraints.
* [PRD (Product Requirements Document)](./ENG/%28ENG%29%20PRD.md): Understand 5 user personas, user stories (`US-01` to `US-09`), prioritized functional requirements, and 11 non-functional standards.
* [BPMN (Business Process Model)](./ENG/%28ENG%29%20BPMN.md): Inspect *As-Is* vs *To-Be* workflows and diagrams for six critical system sub-processes including RBAC Framer CMS and `404` handling.
* [FSD (Functional Specification Document)](./ENG/%28ENG%29%20FSD.md): Explore the Framer architecture, route map with `/sitemap.xml`/`404`, RBAC matrix, module specifications, privacy/error notes, and known limitations.
* [RTM (Requirements Traceability Matrix)](./ENG/%28ENG%29%20RTM.md): Trace end-to-end alignment across business objectives, functional requirements, 5 Personas, 11 NFRs, BPMN flows, routes/RBAC, acceptance criteria, and caveats.
* [User Guide](./ENG/%28ENG%29%20User_Guide.md): Follow step-by-step tutorials and how-to guides for prospective B2B clients, compliance auditors, and internal content editors.

## Screenshots

**Home Page**

![Home](./assets/Home.webp)

---

**Awards and Certification (ISO & Specialist Credentials)**

![Awards and Certification](./assets/Awards%20and%20Certification.webp)

---

**B2B Partnership Directory**

![Partnership](./assets/Partnership.webp)

---

**Tank Cleaning Process and Equipment**

![Tank Cleaning Process](./assets/Tank%20Cleaning%20Process.webp)

---

**Hazardous Waste Transportation Process and Fleet Carousels**

![Hazardous and Toxic Waste Transportation Process](./assets/Hazardous%20and%20Toxic%20Waste%20Transportation%20Process.webp)

---

**Contact Page and Three-Branch Maps**

![Contact](./assets/Contact.webp)
