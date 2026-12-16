# Business Requirements Document for PT Enviro Cipta Lestari Profile Website

This document defines the business objectives, B3 waste vendor transparency challenges, project scope, stakeholder RACI matrix, core business requirements, and constraints for the **PT Enviro Cipta Lestari Profile Website**.

## 1. Document Control and Metadata
* **Project Name:** PT. Enviro Cipta Lestari Company Profile Website
* **Document Version:** 1.0
* **Status:** Approved (Matches Production Release)
* **Initial Development Period:** July 15, 2024 to August 16, 2024
* **Production URL:** `https://envirociptalestari.framer.website/`
* **Platform Stack:** Framer (Visual Web Builder, Framer CMS, Framer Motion, Global Edge CDN)

## 2. Executive Summary
Hazardous and Toxic (B3) waste management companies and maritime tank cleaning specialists serve high-risk industrial sectors including shipyards, manufacturing, and oil and gas. Before awarding service contracts, prospective B2B clients and compliance auditors must perform strict vendor due diligence covering Ministry of Environment and Forestry (KLHK) permits, ISO quality/environmental/safety certifications, personnel credentials, fleet and equipment capacity, and historical project records.

Previously, sharing corporate credentials relied on manually emailing static PDF files or printed proposals, which quickly became outdated and slowed vendor verification for regional and international partners. The **PT Enviro Cipta Lestari Profile Website** solves this gap by providing an open, structured digital storefront presenting legalities, Standard Operating Procedures (SOPs), partner directories, land and sea fleet galleries, field track records, and multi-branch contact channels.

## 3. Business Objectives and Success Metrics
| Objective ID | Business Objective | Success Indicator |
| :--- | :--- | :--- |
| **OBJ-01** | Digitalize corporate identity and improve online discoverability | Public website is indexed via `/sitemap.xml` with 13 responsive routes presenting company history since 2010, vision/mission, Board of Directors, and service summaries |
| **OBJ-02** | Accelerate B2B vendor due diligence and compliance audits | Batam City Government awards, ISO certifications (9001, 14001, 45001), specialist competency records, and partner lists are openly verifiable |
| **OBJ-03** | Demonstrate transparency in safety procedures and B3 regulatory compliance | Site publishes tank cleaning workflows (KSOP/DLHK permits and equipment specs) and B3 waste transport flows aligned with Festronik manifests and customs procedures |
| **OBJ-04** | Prove operational capability through verifiable historical track records | Site displays 33 completed vessel tank cleaning records, 14 copper slag loading records, and photos of 6 land trucks and 8 marine vessels |
| **OBJ-05** | Simplify tender inquiries and outreach across regional island operations | Contact page provides a cooperation inquiry form, official social links (Instagram, Facebook, LinkedIn), and addresses, phones, emails, and maps for Batam, Dumai, and Karimun branches |
| **OBJ-06** | Eliminate manual backend server maintenance overhead | Website runs on Framer's serverless Global Edge CDN with visual and CMS content updates managed directly in Framer Workspace |

## 4. Project Scope

### In-Scope
* Information architecture design, cross-device global navigation (desktop dropdown menus, mobile drawer, uniform footer, `IDN`/`ENG` language switcher shell), `/sitemap.xml`, `404 Page Not Found` fallback, and 13 responsive public routes built on Framer.
* Corporate profile presentation: Home (`/`) with the tagline *Enviro Is Us, Hazardous Waste Expert*, About Us hub (`/tentangkami`), and history since 2010, vision-mission, and Board of Directors (`/latarbelakang`).
* Legal and credibility showcase: Batam City Government awards (2013-2017), ISO 9001:2015, ISO 14001:2015, and ISO 45001:2018 certificates, and certified internal personnel credentials (BNSP, KEMNAKER RI, Dangerous Goods Handling), DLH technical guidance, SIGMA INDONESIA HSE training, and Universitas Trisakti seminars/webinars (`/penghargaansertifikasi`).
* Publication of 6 core services with B3 hazard symbol graphics and a categorized directory of 105 B2B partner companies across 4 categories (`/kemitraan`).
* Ship tank cleaning service overview and SOP documentation with an 8-step flowchart (KSOP/DLHK permits to KPLI-B3), equipment specification table, and 33 vessel history entries (`/proyek`, `/pembersihantangki`, `/prosespembersihan`, `/riwayatpembersihan`).
* B3 waste transporter documentation with two operational flowcharts (including PIB/PEB customs clearance for shipments outside Batam), interactive carousels for 6 land trucks and 8 marine vessels (tugboats and barges), and 14 *Used Copper Slag* loading logs (`/pengelolaanlimbah`, `/prosespengelolaan`, `/riwayatpengelolaan`).
* Cooperation inquiry form (`Nama`, `Institusi`, `Email`, `Tujuan`), branch contact details, official social links (Instagram, Facebook, LinkedIn), and three Google Maps embeds for Batam, Dumai, and Tanjung Balai Karimun (`/kontak` and global footer).

### Out-of-Scope
* Client login portals, partner account dashboards, or online ordering and payment gateways.
* Real-time shipment tracking or live integration with KLHK's Festronik electronic manifest system.
* Custom backend REST APIs, standalone external databases, or custom full-text search engines.
* External CRM integrations, internal ticketing systems, custom email auto-responders, live chat widgets, or paid map-API logistics distance/pricing calculators.
* Full production English page translations (`/en`) and a dedicated sub-page for B3 Waste Collection Services (the 7th item in the `Proyek` dropdown currently acts only as a UI menu placeholder).

## 5. Stakeholder Analysis and RACI Matrix
| Role | Actor Description | Primary System Responsibilities |
| :--- | :--- | :--- |
| **Prospective B2B Clients** | HSE/Procurement managers from shipyards, factories, and oil and gas firms | Review company profile, inspect partner lists, evaluate SOPs and fleet photos, and submit cooperation inquiries via `/kontak` |
| **Compliance Auditors & Regulators** | External ISO auditors and KLHK/DLHK/KSOP inspectors | Verify awards, ISO certificates, specialist credentials, supervision permit flows, and equipment readiness |
| **PT. Enviro Cipta Lestari Management** | Board of Directors and internal HSE/operations staff | Supply official legalities, certificates, fleet photos, partner names, and field logs, and approve content prior to publishing |
| **Web Designer & Framer Developer** | Interface designer and technical Framer developer (IT Intern) | Design information architecture, build responsive layouts and motion, configure Framer CMS, and publish to Global Edge CDN |

### Key Activity RACI Matrix
| Activity | B2B Clients & Auditors | Company Management | Web Designer & Framer Developer |
| :--- | :---: | :---: | :---: |
| Supplying Legalities, SOPs, & Project History | I | R, A | C |
| Site Architecture & Framer Visual Design | I | C | R, A |
| Compliance Review & Release Approval | I | A | R |
| Profile Browsing, Audit Checks, & Inquiry Submission | R, A | I | C |
| CDN Publishing & CMS Maintenance | I | C | R, A |

*(Legend: R = Responsible, A = Accountable, C = Consulted, I = Informed)*

## 6. Business Requirements
* **BR-01 (Corporate Identity, Governance, and Cross-Device Navigation):** The site must present PT. Enviro Cipta Lestari's founding history since 2010, corporate vision-mission, Board of Directors, and responsive desktop/mobile navigation indexed in `/sitemap.xml` to establish foundational stakeholder trust and accessibility.
* **BR-02 (Awards, ISO, and Specialist Transparency):** The site must display Batam City Government environmental awards, ISO management certifications, internal OHS/B3 specialist credentials, and environmental training/seminar participation in a structured format.
* **BR-03 (Service Catalog and B2B Partner Directory):** The site must outline core service offerings and categorize partner generators, utilizers/destroyers, tank cleaning partners, and transporters as proof of industry acceptance.
* **BR-04 (Ship Tank Cleaning Technical Documentation):** The site must explain the purpose of tank cleaning, standard procedural steps (from KSOP/DLHK permits to KPLI-B3 waste manifesting), and equipment specifications.
* **BR-05 (Tank Cleaning Vessel History Archive):** The site must publish historical vessel cleaning logs including IMO numbers, vessel types, waste types, execution dates, and shipyard/jetty locations.
* **BR-06 (B3 Waste Transport SOP, Customs, and Fleet Showcase):** The site must document Festronik-compliant B3 waste collection/transportation workflows (including PIB/PEB customs clearance for inter-island shipments outside Batam) alongside visual galleries of land trucks and marine tugboats/barges.
* **BR-07 (Sea Copper Slag Loading History Archive):** The site must maintain periodic operational logs of *Used Copper Slag* sea loading activities detailing dates, tugboat/barge pairings, and jetty locations.
* **BR-08 (Cooperation Inquiry, Social Channels, and Multi-Branch Access):** The site must provide an inquiry submission form, official addresses and contacts for Batam, Dumai, and Karimun branches with location maps, and official social media links.

## 7. Business Constraints and Assumptions
* **Third-Party Platform Dependency (Framer):** Hosting, static rendering, SSL certificates, CMS management, and contact form handling depend entirely on Framer's infrastructure availability.
* **Subdomain and Platform Attribution Constraint:** The production site currently runs on a default `*.framer.website` subdomain (`envirociptalestari.framer.website`) and displays a persistent *Made in Framer* badge rather than a custom corporate domain (such as `.co.id` or `.com`).
* **Static Content and Post-Handover Freshness Constraint:** Historical project logs (currently ending on `14 August 2024` for tank cleaning and `14 February 2024` for copper slag), displayed ISO certificates (listing expiry `13 May 2023`), and partner lists are not synced to internal operational systems; ongoing accuracy depends on manual editing and re-publishing by internal Framer administrators.
* **Offline Commercial Contracting:** The contact form serves as an initial communication gateway; price quotations, field surveys, Festronik manifests, and invoicing occur outside the website.
* **Centralized Karimun Contact Routing via Batam:** In the published data, `Nusa Bangsa Office (Karimun)` lists the exact same phone, fax, and email as `Tanah Air Office (Batam)`, assuming telephone and email inquiries for Karimun are centrally routed through the Batam office.
* **Static Raster Visual Content Constraint:** Operational flowcharts and the equipment specification table on `/prosespembersihan` and `/prosespengelolaan` are embedded as static raster images (including row `#12` omitted between rows 11 and 13 in the equipment table images), making them unselectable as HTML text, unindexed by search text crawlers, and inaccessible to screen readers.
* **External Google Maps Dependency:** Branch location maps on `/kontak` depend on `maps.google.com` availability and browser `<iframe>` support.
* **Source Data Authenticity Assumption:** All certificates, awards, partner names, fleet photos, and vessel logs originate from official internal documents supplied by PT. Enviro Cipta Lestari management during the July to August 2024 engagement.
* **Localization and Secondary Menu Status:** In the current production build, all page content is served in Indonesian, while the `ENG` language switcher option and the 7th item in the `Proyek` dropdown are not yet linked to active pages.
