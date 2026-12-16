Navigation: [Root README](../README.md) | [Indonesian Documentation](../IDN/%28IDN%29%20Index.md)

# PT Enviro Cipta Lestari Hazardous Waste Management Digital Profile Platform

**Summary:**
```text
The PT Enviro Cipta Lestari Profile Website is an official corporate profile platform built with Framer, Framer Motion, and Global Edge CDN to present the capabilities, legal credentials, and operational track record of a Batam-based specialist in Hazardous and Toxic (B3) waste management and maritime tank cleaning. Replacing static print and PDF company profiles, the site delivers 13 responsive web routes managed via Framer CMS, covering the Board of Directors, 5 Batam City Government environmental awards, 3 ISO management system certifications, a directory of BNSP and KEMNAKER RI certified specialists, and a categorized catalog of 105 B2B partner companies across 4 sectors. To accelerate due diligence for maritime, manufacturing, and oil-and-gas clients, the platform presents an 8-step tank cleaning SOP with equipment specifications, land and sea B3 waste transportation workflows aligned with Festronik electronic manifests and PIB/PEB customs clearance, interactive carousels for 6 trucks and 8 marine vessels, 33 tank cleaning vessel records, 14 Used Copper Slag barge loading records, a cooperation inquiry form, interactive branch maps across Batam, Dumai, and Karimun, and official corporate social channel links.
```

**Short:**
```text
Framer-based B2B corporate profile website for a Batam hazardous waste (B3) and maritime tank cleaning specialist, featuring 13 structured pages covering ISO certifications, 105 industrial partners, land and sea SOPs, 47 project history records, and multi-branch office maps.
```

**Bullet Points:**
```text
1. Corporate identity and governance (BR-01, BR-02): Presents company history since 2010, sustainability vision and mission, Board of Directors profiles, 5 Batam City Government environmental awards (2013-2017), 3 ISO certifications (9001, 14001, 45001), and personnel competency credentials from BNSP, KEMNAKER RI, DLH, HSE training, and environmental seminars.
2. B2B partnerships and industrial credibility (BR-03): Organizes 105 partner companies into 4 categories (44 B3 waste generators, 29 utilizers/destroyers, 14 tank cleaning partners, and 18 waste transporters), spanning shipyards, Pertamina, and multinational manufacturers.
3. Operational SOP transparency and field track records (BR-04, BR-05, BR-06, BR-07): Details an 8-step tank cleaning workflow with KSOP/DLHK permit approvals and equipment specs, Festronik and PIB/PEB customs waste transportation flows with carousels for 6 land trucks and 8 sea vessels, plus 33 tank cleaning records and 14 Used Copper Slag shipments.
4. Inquiry access and serverless delivery (BR-08): Provides a cooperation contact form, Google Maps location embeds for three regional offices (Batam, Dumai, Karimun), official social links, and Framer CMS management with static delivery over Global Edge CDN.
```

---

## 1. Executive Summary and Project Metadata

| Attribute | Details |
| :--- | :--- |
| **Project Name** | PT. Enviro Cipta Lestari Company Profile Website (Hazardous Waste B3 & Tank Cleaning Digital Profile Platform) |
| **Development Period** | July 15, 2024 to August 16, 2024 |
| **Role** | Web Designer & Framer Developer (IT Intern) |
| **Context & Client** | PT. Enviro Cipta Lestari (Batam-based hazardous waste B3 management and maritime tank cleaning specialist) |
| **Project Status** | Completed and Production Live |
| **GitHub Repository** | [github.com/ArthurGvP123/profilewebsite-envirociptalestari](https://github.com/ArthurGvP123/profilewebsite-envirociptalestari) |
| **Live Web Application** | [envirociptalestari.framer.website](https://envirociptalestari.framer.website/) |
| **Corporate Tagline** | *Enviro Is Us, Hazardous Waste Expert* |
| **Target Users** | B2B corporate clients (shipyards, manufacturing plants, oil and gas companies such as Pertamina), waste utilization partners, international shipping clients, compliance auditors, and KLHK regulators |

---

## 2. Complete Project Documentation Index

Use the links below to open the full specifications for the **PT Enviro Cipta Lestari Profile Website** across business analysis, process modeling, technical architecture, traceability, and user guides:

### Business, Product, and Process
* [BRD (Business Requirements Document)](./%28ENG%29%20BRD.md): Business analysis, project objectives (`OBJ-01` to `OBJ-06`), scope boundaries (*In-Scope* & *Out-of-Scope*), RACI stakeholder matrix, business requirements (`BR-01` to `BR-08`), and project constraints.
* [PRD (Product Requirements Document)](./%28ENG%29%20PRD.md): Five user personas (`Persona 1` to `Persona 5`), user stories (`US-01` to `US-09`), prioritized functional requirements (`FR-01` to `FR-09`), and 11 non-functional standards (NFR).
* [BPMN (Business Process Model)](./%28ENG%29%20BPMN.md): *As-Is* vs *To-Be* business process diagrams and 6 critical system and operational sub-processes (B2B due diligence, tank cleaning SOP, B3 waste transport, contact/form & map fallbacks, RBAC Framer CMS maintenance, and responsive navigation/`404`).

### Technical and Functional Specifications
* [FSD (Functional Specification Document)](./%28ENG%29%20FSD.md): Framer visual canvas architecture, 13 public routes plus `/sitemap.xml` and `404` fallback, Role-Based Access Control (RBAC) matrix, functional module specs (`FR-01` to `FR-09`), error handling, privacy notes, and known limitations.

### Verification, Operations, and User Guides
* [RTM (Requirements Traceability Matrix)](./%28ENG%29%20RTM.md): End-to-end traceability matrix linking business objectives (`OBJ-01` to `OBJ-06`), business requirements (`BR-01` to `BR-08`), functional requirements (`FR-01` to `FR-09`), 5 Personas, 11 NFRs, 6 BPMN sub-processes, routes & RBAC, acceptance criteria (`US-01` to `US-09`), and traceability caveats.
* [README](./%28ENG%29%20README.md): No-code Framer project overview, 13-route production map, Framer Workspace maintenance guide, documentation links, and application screenshots.
* [User Guide](./%28ENG%29%20User_Guide.md): Diátaxis-structured user documentation (*Tutorials, How-To Guides, Reference, Explanation*) for prospective B2B clients, compliance auditors, and internal content editors.

*(Architecture Note: Because this project was built entirely using the Framer visual no-code platform without a custom backend API or standalone database, `ERD` and `API_Spec` documents are intentionally omitted.)*

---

## 3. Tech Stack and System Architecture

The application is built on a static site and integrated CMS architecture powered by **Framer**, prioritizing instant visual rendering, cross-device responsiveness, and zero-server content maintenance:

* **Visual Design, Rendering, & Web CMS Platform:**
  * **Framer:** Visual canvas design platform handling adaptive layouts (Desktop `1440px`, Tablet, Mobile `390px` breakpoints) while compiling pages into optimized static HTML/CSS/JavaScript production bundles (`/sitemap.xml` registers 13 public routes).
  * **Framer CMS:** Structured internal collection manager inside Framer Workspace storing 33 tank cleaning logs, 14 *Used Copper Slag* shipment histories, partner directories, and certifications, governed by role-based access control (RBAC).
  * **Built-in Framer Form:** Managed HTML `<form>` component on `/kontak` (`action=null`, `method=null`) enforcing native HTML5 validation (`required`, `type="email"`) and Framer runtime submission handling without a separate form backend server.
* **UI Design, Motion & Iconography:**
  * **Framer Motion Engine:** Smooth page transitions, scroll-linked reveal animations (*scroll-reveal*), `<dialog>` dropdown menus, and two interactive carousels for land and sea fleets (`Previous`/`Next`).
  * **Corporate Typography & Color System:** Modern sans-serif typography paired with warm cream backgrounds, ecological green accents, and dark charcoal buttons/footers with warm gold headings (note: white-on-cream contrast defect on `PERUSAHAAN MITRA PEMANFAAT` and static raster diagram/table constraints are documented in `FSD.md`).
* **Serverless Hosting & Global Delivery Infrastructure:**
  * **Framer Global Edge CDN:** Low-latency delivery of compiled static assets and optimized images over a distributed CDN with automatic HTTPS/SSL encryption and standard `404 Page Not Found` fallback handling.
  * **Serverless Architecture:** Eliminates manual backend server maintenance and client-exposed database credentials.
* **External Integrations & Localization Shell:**
  * **Google Maps Embed (`<iframe>`):** Three coordinate-based map embeds showcasing physical office locations across Batam, Dumai, and Tanjung Balai Karimun on `/kontak`.
  * **Official Social Channel Links:** Direct global footer links to official Instagram, Facebook, and LinkedIn company profiles.
  * **Language Switcher Framework (`IDN` / `ENG`):** Header language dropdown (Globe icon on desktop, `BAHASA` section on mobile); in the current production release only `IDN` (`/`) is actively linked while `ENG` is not yet wired to `/en`.

---

## 4. Architecture and System Workflow Diagram

```mermaid
flowchart TD
    Visitor["B2B Visitor / KLHK Auditor / International Client"] --> CDN["Framer Global Edge CDN (HTTPS)"]
    CDN --> Shell["Global Navigation Shell (Header Dropdowns, IDN/ENG Language Menu, Mobile Drawer, Footer)"]

    subgraph CorePages ["Corporate Profile and Governance Pages"]
        Shell --> Home["Home (/)"]
        Shell --> About["About Us (/tentangkami)"]
        About --> Bg["Background & Directors (/latarbelakang)"]
        About --> Awards["Awards & Certifications (/penghargaansertifikasi)"]
        About --> Partner["105 B2B Partners (/kemitraan)"]
    end

    subgraph ServicePages ["Service Operations and Track Record Pages"]
        Shell --> Proj["Projects Hub (/proyek)"]
        Proj --> TC["Tank Cleaning (/pembersihantangki)"]
        TC --> TCProc["8-Step SOP & Equipment (/prosespembersihan)"]
        TC --> TCHist["33 Vessel Records (/riwayatpembersihan)"]
        Proj --> B3["B3 Waste Transporter (/pengelolaanlimbah)"]
        B3 --> B3Proc["B3/PIB-PEB Flows & 14-Unit Fleet Carousels (/prosespengelolaan)"]
        B3 --> B3Hist["14 Copper Slag Records (/riwayatpengelolaan)"]
    end

    subgraph ContactAndSystem ["Communication, Maps, and System Routes"]
        Shell --> Contact["Contact (/kontak)"]
        Contact --> Form["Framer Form (Hubungi Kami)"]
        Contact --> GMaps["Google Maps Embeds (3 Branch Offices)"]
        Shell --> Social["Official Social Channels (IG, FB, LinkedIn)"]
        CDN --> SysRoutes["/sitemap.xml & 404 Fallback (/*)"]
    end

    Editor["Content Admin & Framer Developer (RBAC)"] --> FramerCMS["Framer Visual Canvas & CMS Workspace"]
    FramerCMS --> CDN
```

---

## 5. Core Application Modules and Features

1. **Global Navigation, Home Page, and Discovery Hubs (`Global Shell`, `/`, `/tentangkami`, `/proyek`):**
   * Desktop header presents 5 top-level items (`Beranda`, `Tentang Kami` dropdown with 3 links, `Proyek` dropdown with 6 active links and 1 unlinked placeholder, `Kontak`, and `IDN`/`ENG` Globe menu), collapsing into a mobile hamburger drawer alongside `/sitemap.xml` and `404 Page Not Found` fallback handling.
   * Home page introduces corporate identity under the tagline *Enviro Is Us, Hazardous Waste Expert*, highlights KLHK regulatory compliance since 2010 in Batam, and guides visitors via `TELUSURI` CTA buttons to `/tentangkami` and `/proyek`.
2. **Company Background, Vision-Mission, and Board of Directors (`/latarbelakang`):**
   * Details the founding story led by Environmental Engineering graduates, the corporate vision across Indonesia and Southeast Asia, and three mission pillars covering safe operations, public/industrial education, and environmental preservation.
   * Displays three Board of Directors cards (President Commissioner Earlyana Komala Sari, President Director Susilo Yonosisworo Sutjipto, and Commissioner Susy) with addresses and official email contacts.
3. **Official Awards, ISO Certifications, and Specialist Competencies (`/penghargaansertifikasi`):**
   * Showcases five consecutive Batam City Government environmental awards from 2013 to 2017.
   * Presents three JSI-issued management system certificates (EA Code 39, Bronze Level): ISO 9001:2015 (Quality), ISO 14001:2015 (Environment), and ISO 45001:2018 (Occupational Health and Safety).
   * Lists certified internal personnel across BNSP Indonesia (General OHS Experts, Oil & Gas OHS Supervisor, B3 Waste Management), KEMNAKER RI (General OHS Expert, OHS Technical Training), DLH Batam City Technical Guidance (Perseling and B3), Dangerous Goods Handling, SIGMA INDONESIA Advance HSE Training, and Universitas Trisakti environmental seminars/webinars.
4. **B2B Strategic Partnership Directory and Services (`/kemitraan`):**
   * Outlines six core service offerings (land B3 transport, sea B3 transport, solid/liquid B3 collection and storage, compliant treatment/disposal, integrated consulting, and maritime/Pertamina tank cleaning) alongside B3 hazard classification graphics.
   * Organizes 105 partner companies into four sections: 44 B3 waste generators (including PT. Pertamina Patra Niaga, PT. Pertamina RU II Dumai, PT. Pelindo Indonesia, PT. ASL Shipyard Indonesia, PT. Saipem Indonesia, PT. Nippon Steel), 29 utilizers/destroyers (including PT. Indocement Tunggal Perkasa, PT. Semen Padang, PT. PPLI, PT. Multi Hanna Kreasindo, PT. Wastec International), 14 tank cleaning partners, and 18 B3 waste transporter partners.
5. **Ship Tank Cleaning Service, 8-Step SOP, and Vessel History (`/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`):**
   * Explains why ship tank cleaning is critical to remove sludge residue, prevent steel corrosion, and eliminate flammable gas risks before vessel maintenance.
   * Presents the complete operational flowchart from PO issuance and KSOP/DLHK Kepri supervision permit applications through 8 execution steps (*Safety Briefing*, *Preparing APD*, *Gas Free*, *De Mucking*, *Lifting*, *Packing*, *Weighing*, *Finishing*), B3 manifest generation, KPLI-B3 warehouse weighing, and third-party processing handoff, paired with a 20-row visible equipment specification table (`1-11` and `13-21`).
   * Publishes 33 completed vessel tank cleaning records from November 2015 to August 2024 detailing vessel name, IMO number, vessel type (Oil Tanker, Dredger Ship, Tug Supply, Supply Vessel, Bulk Carrier), waste type (Crude Oil, Lubricating Oil, MFO), work dates, and jetty/anchorage location.
6. **B3 Waste Transporter, Fleet Carousels, and Copper Slag History (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`):**
   * Documents land and sea waste logistics through two flowcharts: the B3 collection-treatment flowchart (including Festronik manifests and customs PIB/PEB clearance for shipments outside Batam) and a 10-step transportation workflow with DLH/BAPEDAL.
   * Features two interactive carousels (`Previous`/`Next`) showcasing 6 land fleet trucks (`BM 8994 RO` to `BP 9624 ZU`, including `EMERGENCY CALL: 0811 77 3131` printed on unit `BP 8015 FU`) and 8 sea fleet vessels (4 tugboats and 4 barges).
   * Records 14 *Used Copper Slag* sea loading operations from July 2012 to February 2024 at Jetty PT. ASL Abadi 1 with tugboat and barge pairings.
7. **Cooperation Inquiry Form, Footer Social Links, and Branch Office Directory (`/kontak`, `Global Footer`):**
   * Provides the `Hubungi Kami` contact form with 4 required inputs (`Nama`, `Institusi`, `Email`, `Tujuan`) and browser HTML5 validation for tender and partnership inquiries.
   * Publishes plain-text physical addresses, telephone/fax numbers, emails, and three Google Maps Embed views for Batam (Tanah Air Office), Dumai (Bumi Pertiwi Office), and Tanjung Balai Karimun (Nusa Bangsa Office), alongside footer icon links to Instagram, Facebook, and LinkedIn.

---

## 6. User Documentation and Distribution

* **Live Web Application:** Publicly accessible at [envirociptalestari.framer.website](https://envirociptalestari.framer.website/).
* **GitHub Documentation Repository:** Available for review at [github.com/ArthurGvP123/profilewebsite-envirociptalestari](https://github.com/ArthurGvP123/profilewebsite-envirociptalestari) (dedicated SDLC documentation and visual archive repository as the site is built no-code on Framer).
* **Vault Documentation Archive:** All 8 SDLC documents and 13 application screenshots are maintained in both Indonesian and English inside this GitHub repository.

---

## 7. Impact, Relevance, and Engineering Takeaways

1. **Corporate Profile Digitalization and Credibility:** Established an official digital presence for PT. Enviro Cipta Lestari, replacing static print and PDF company profiles with 13 indexed interactive web pages accessible to prospective partners at any time.
2. **Catalyst for B2B Compliance Due Diligence:** Structured presentation of ISO certifications, 105 industrial partners, 14 land and marine fleet units, 47 field project logs, and regulatory compliance workflows accelerates vendor compliance audits by multinational shipyards and energy companies.
3. **Visual Interactive Web Engineering with Framer:** Strengthened practical engineering skills in responsive multi-breakpoint layouts, RBAC-scoped Framer CMS collections, scroll-reveal motion choreography, fleet carousels, and zero-server Global Edge CDN delivery.
4. **Understanding Industrial Environmental Compliance:** Provided direct domain exposure to hazardous waste (B3) regulatory workflows, KSOP and DLHK permits, Festronik electronic manifests, inter-island customs clearance (PIB/PEB), and confined-space safety standards in maritime tank cleaning.
