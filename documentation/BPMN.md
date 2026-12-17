# Business Process Model (BPMN) for PT Enviro Cipta Lestari Profile Website

This document compares the conventional corporate profiling workflow (**As-Is**) against the digital **PT Enviro Cipta Lestari Profile Website** workflow (**To-Be**), and models six critical business and operational sub-processes covering B2B due diligence, field service SOPs, branch inquiries, RBAC Framer CMS maintenance, and responsive navigation with edge-case handling.

## 1. As-Is Process (Conventional Profile Distribution)
In the conventional workflow, presenting capabilities to prospective shipyards, manufacturers, or oil and gas clients depended on staff manually sending printed brochures or static PDF attachments via email.

```mermaid
flowchart LR
    A["Prospective B2B Client Needs B3 / Tank Cleaning Vendor"] --> B["Contacts PT. ECL Staff to Request Profile"]
    B --> C["Staff Manually Emails Static PDF / Print Proposal"]
    C --> D["Client & Auditor Separately Verify Legalities, ISO, & Track Records"]
    D --> E["Data Ages Quickly & Branch Location Verification Is Slow"]
    E -. "Tender Review Delayed" .-> A
```

### Key Bottlenecks in the As-Is Process
* **Slow Information Access:** Prospective partners could not independently verify permits, fleet assets, or project history outside business hours prior to contacting staff.
* **Tedious Updates:** Adding new tank cleaning jobs or copper slag shipments required editing and redistributing static PDF files manually.
* **Limited Visual Proof:** Explaining KSOP/DLHK permit flows, Festronik manifests, inter-island customs clearance, and land/sea fleet capacity lacked interactive visual presentation.

## 2. To-Be Process (End-to-End Flow on PT Enviro Cipta Lestari Website)
With the Framer-based website in production, internal operators (RBAC Framer Workspace) publish compliance records and field histories to Global Edge CDN (automatically indexed in `/sitemap.xml`), enabling 24/7 self-service due diligence by B2B clients, auditors, and international shipping partners prior to contact submission.

```mermaid
flowchart TD
    subgraph Internal ["CMS Admin & Framer Developer (PT. ECL)"]
        M1["Gather ISO, Partner, SOP, Fleet, & Field History Records"] --> M2["Update Canvas Design & Framer CMS Collections (RBAC)"]
        M2 --> M3["Publish to Framer Global Edge CDN + Update /sitemap.xml"]
    end

    subgraph System ["PT. Enviro Cipta Lestari Website (13 Routes + Sitemap + 404)"]
        S1["Home & About Us (/, /tentangkami, /latarbelakang)"]
        S2["Legalities, ISO, & 105 Partners (/penghargaansertifikasi, /kemitraan)"]
        S3["Projects Hub (/proyek), Tank Cleaning SOP, & 33 Logs (/pembersihantangki, /prosespembersihan, /riwayatpembersihan)"]
        S4["B3 & Customs SOP, Fleet Carousels, & 14 Logs (/pengelolaanlimbah, /prosespengelolaan, /riwayatpengelolaan)"]
        S5["Inquiry Form, 3 Branch Maps (/kontak), Footer Social Links (IG/FB/LI), & 404 Fallback"]
    end

    subgraph Client ["Prospective B2B Clients, Auditors, & International Clients"]
        C1["Visit Site via Desktop / Mobile (IDN/ENG Language Menu)"] --> C2["Review Profile, Directors, ISO, & Partners"]
        C2 --> C3{"Service Needed via /proyek?"}
        C3 -->|"Tank Cleaning"| C4["Inspect 8-Step SOP, Equipment Table, & 33 Vessel Logs"]
        C3 -->|"B3 Waste Transporter"| C5["Inspect Festronik/PIB-PEB Flows, Land/Sea Fleets, & 14 Logs"]
        C4 --> C6["Open /kontak or Footer: Submit Form, Check Maps/Branches, & Social Links"]
        C5 --> C6
    end

    M3 --> System
    C1 --> S1
    C2 --> S2
    C4 --> S3
    C5 --> S4
    C6 --> S5
```

## 3. Critical Sub-Process 1: B2B Credibility and Due Diligence Flow
The diagram below illustrates how procurement managers or compliance auditors verify company eligibility across profile and credential routes.

```mermaid
flowchart TD
    D1["Auditor / Client Opens Home (/)"] --> D2["Clicks TELUSURI (/tentangkami) or About Us Dropdown"]
    D2 --> D3["Reviews History Since 2010, Vision-Mission, & Board (/latarbelakang)"]
    D3 --> D4["Opens Awards & Certifications (/penghargaansertifikasi)"]
    D4 --> D5["Verifies 5 Batam Awards, 3 ISO, BNSP/KEMNAKER, DLH Guidance, HSE SIGMA, & Trisakti Seminars"]
    D5 --> D6["Opens Partnership (/kemitraan)"]
    D6 --> D7["Checks 6 Core Services, B3 Symbols, & 105 Partner Companies Across 4 Categories"]
    D7 --> D8{"Passes Initial Credibility Check?"}
    D8 -->|"Yes"| D9["Proceeds to Technical Project Evaluation (/proyek) or Contact Form (/kontak)"]
    D8 -->|"No / Needs Clarification"| D10["Copies Branch Email/Phone (Plain Text) or Opens Footer Social Links"]
```

## 4. Critical Sub-Process 2: Ship Tank Cleaning Operational Flow (Published SOP)
The diagram below maps the official ship tank cleaning workflow published on `/prosespembersihan`, covering regulatory permits, support from the 20-row equipment specification table, and third-party waste processing.

```mermaid
flowchart TD
    T1["Receive Purchase Order (PO) at PT. Enviro Cipta Lestari"] --> T2["Submit Supervision Permit Documents to KSOP & DLHK Prov. Kepri"]
    T2 --> T3{"Permit Approved (OK)?"}
    T3 -->|"Yes"| T4["Step 1: Safety Briefing & Step 2: Preparing APD"]
    T4 --> T5["Step 3: Gas Free & Step 4: De Mucking (Supported by Specified Equipment)"]
    T5 --> T6["Step 5: Lifting & Step 6: Packing"]
    T6 --> T7["Step 7: Weighing & Step 8: Finishing"]
    T7 --> T8["Issue B3 Waste Transportation Manifest"]
    T8 --> T9["Transport (Gate Pass & Weighbridge) to PT. ECL Collection Warehouse at KPLI-B3"]
    T9 --> T10["Hand Over to Licensed Third-Party Processor / Utilizer"]
```

## 5. Critical Sub-Process 3: B3 Waste Collection and Transportation Flow (Published SOP)
The diagram below maps land and sea B3 waste transportation workflows (including emergency contact `0811 77 3131` on the land fleet) documented on `/prosespengelolaan`, with branching for inside-Batam versus outside-Batam destinations.

```mermaid
flowchart TD
    W1["Waste Generator Prepares Packaged Liquid/Solid Waste or WWTP Effluent"] --> W2["Attach B3 Hazard Symbols/Labels & Inspect TPS"]
    W2 --> W3["Request & Obtain Local DLH BAP Approval"]
    W3 --> W4["Generate Transport Documents (Electronic Manifest / Festronik)"]
    W4 --> W5["Load onto Land Fleet (6 Trucks / Emergency 0811 77 3131) or Sea Fleet (8 Vessels)"]
    W5 --> W6{"Destination of Processor / Utilizer?"}
    W6 -->|"Inside Batam"| W7["Temporary Storage at KPLI-B3 / Deliver Inside Batam + Issue Certificate & Invoice"]
    W6 -->|"Outside Batam"| W8["Proceed to Jetty/Port & Clear Customs Documents (Material Check, PIB/PEB)"]
    W8 --> W9["Marine Shipment to Processor / Utilizer / Destroyer Outside Batam"]
    W7 --> W10["Report BAP & Manifest to BAPEDAL/DLH and Issue Final Certificate"]
    W9 --> W10
```

## 6. Critical Sub-Process 4: Cooperation Inquiry, Branch Selection, and Fallbacks
The diagram below models user interactions on `/kontak` and the global footer when submitting the `Hubungi Kami` form, copying branch contacts, viewing Google Maps embeds (including plain-text address fallback when `<iframe>` fails), or accessing official social channels.

```mermaid
flowchart TD
    K1["Visitor Opens /kontak or Global Footer"] --> K2{"Choose Communication Channel?"}
    K2 -->|"Web Form (/kontak)"| K3["Fill Name, Institution, Email, & Purpose (HTML5 Required + Email Check)"]
    K3 --> K4{"Browser Validation Passes?"}
    K4 -->|"No"| K5["Display HTML5 Browser Validation Prompt"]
    K4 -->|"Yes"| K6["Click Kirim -> Handled by Managed Framer Script"]
    K6 --> K6b{"Network & Framer Script Operational?"}
    K6b -->|"Yes"| K6ok["Delivered to Administrator via Framer Form"]
    K6b -->|"Failed / Offline"| K6err["No Custom Error Fallback UI -> Copy Email/Phone Manually"]
    K2 -->|"Branch Contact / Map"| K7["Select Branch: Batam, Dumai, or Karimun (Karimun Routed via Batam)"]
    K7 --> K8["Copy Plain-Text Phone, Fax, & Email + Load Google Maps Iframe"]
    K8 --> K8b{"Map Iframe Loads Successfully?"}
    K8b -->|"Yes"| K8ok["Zoom / Pan Branch Map Location"]
    K8b -->|"Blocked / Failed"| K8fb["Use Plain-Text Street Address as Fallback"]
    K2 -->|"Footer Social Links"| K9["Click Instagram, Facebook, or LinkedIn Icon in Footer"]
```

## 7. Critical Sub-Process 5: Framer CMS Content Maintenance and Publishing (RBAC)
The diagram below outlines the internal workflow separating **CMS Content Admin** and **Account Owner / Framer Developer** permissions under RBAC when updating records and deploying to Global Edge CDN.

```mermaid
flowchart TD
    F1["Management Provides New Project / Certificate / Partner Records"] --> F2["Log into framer.com (Account Auth & RBAC Permissions)"]
    F2 --> F3{"Role & Update Type?"}
    F3 -->|"CMS Content Admin (Collections / Copy)"| F4["Create/Update/Delete Items in Framer CMS Collections"]
    F3 -->|"Owner / Framer Developer (Design / Domain)"| F5["Edit Visual Canvas Components, Desktop/Mobile Breakpoints, & Domain Settings"]
    F4 --> F6["Verify Result in Framer Preview"]
    F5 --> F6
    F6 --> F7{"Meets Corporate Standards?"}
    F7 -->|"No"| F2
    F7 -->|"Yes"| F8["Click Publish -> Deploy to Global Edge CDN & Update /sitemap.xml"]
```

## 8. Critical Sub-Process 6: Responsive Navigation, Unlinked/404 Handling, and Fleet Carousels
The diagram below models device-adaptive navigation behavior, actual runtime behavior for unlinked items and `404` routes, and interactive fleet carousel controls on `/prosespengelolaan`.

```mermaid
flowchart TD
    N1["Visitor Loads Page or Enters URL"] --> N0{"URL Listed in /sitemap.xml?"}
    N0 -->|"No (e.g. /en)"| N404["Render Page Not Found (404) + Back to home Button to /"]
    N0 -->|"Yes (13 Active Routes)"| N2{"Viewport Width?"}
    N2 -->|"Desktop (e.g. 1440px)"| N3["5 Horizontal Header Items, Dropdown Dialogs, & Globe Language Icon"]
    N2 -->|"Mobile / Tablet (e.g. 390px)"| N4["Compact Header + Hamburger Button -> Vertical Drawer"]
    N3 --> N5{"Type of Clicked Item?"}
    N4 --> N5
    N5 -->|"Unlinked Item (Logo, ENG, 7th Proyek Item)"| NNoOp["Remains on Current Page (No-Op)"]
    N5 -->|"Active Link (13 Routes / TELUSURI Buttons)"| N6["Navigate to Target Page"]
    N6 --> N7{"On /prosespengelolaan?"}
    N7 -->|"Yes"| N8["Click Previous/Next on 6 Land Fleet & 8 Sea Fleet Carousels"]
    N7 -->|"No"| N9["Scroll Page to Trigger Framer Motion Scroll-Reveal Animations"]
```

## 9. Process Improvement Summary (As-Is to To-Be)
| Process Dimension | As-Is State | To-Be State (Framer Profile Website) |
| :--- | :--- | :--- |
| **Profile Access & Discoverability** | Relied on staff manually sending print/PDF files without online indexing | Openly accessible 24/7 across 13 routes indexed in `/sitemap.xml` with `404` fallback handling |
| **Legal & ISO Verification** | Scattered document attachments per request | Centralized on `/penghargaansertifikasi` with specialist rosters, technical guidance, and seminars |
| **Industrial Partner Proof** | Client references fragmented across tender bids | Organized into 105 partners across 4 categories on `/kemitraan` |
| **SOP & Fleet Explanation** | Text-heavy proposal paragraphs | Visual flowcharts (including PIB/PEB customs), 8-step tank cleaning SOP, equipment specs, and 14 fleet carousel photos |
| **Project Track Records** | Manual spreadsheet/PDF compilation per tender | Permanently published: 33 tank cleaning logs and 14 copper slag shipments |
| **Three-Branch Outreach & Social** | Plain addresses without spatial context | `/kontak` page with inquiry form, 3 Google Maps embeds, and footer links to Instagram, Facebook, and LinkedIn |
| **Web Technical Maintenance** | Re-editing PDFs or maintaining manual servers | RBAC-scoped visual editing via Framer CMS and instant deployment to Global Edge CDN |

*(Remaining Process Gaps in v1.0: The current production release does not yet activate English translations on the `ENG` option for international clients, lacks search or filtering across long lists, and embeds flowcharts and the equipment table as static raster images.)*
