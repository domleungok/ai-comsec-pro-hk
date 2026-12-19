# AIComSecPro — Standalone Hong Kong Corporate Secretarial, CR e-Services & TCSP AML Portal

[![Live Demo](https://img.shields.io/badge/Live%20Client%20Demo-GitHub%20Pages-0f766e?style=for-the-badge)](https://domleungok.github.io/ai-comsec-pro-hk/)

**AIComSecPro (v3.0)** (*Audit AI Pro · CLAP AI Suite*) is a **100% standalone, zero-dependency** Hong Kong Company Secretarial & TCSP Compliance SaaS portal constructed with complete parity to **CSA Expert (Part I & Part II)** and the **Audit AI Pro ComSec Build Specification**, upgraded with **5 AI Agents** plus strict compliance controls for the **Companies Ordinance (Cap. 622 & Cap. 622B)**, **Companies Registry (`e-Services Portal`)**, **AMLO TCSP Guidelines (Cap. 615)**, **Stamp Duty Ordinance (Cap. 117)**, **PDPO (Cap. 486)**, **Electronic Transactions Ordinance (Cap. 553)**, and **ISO/IEC 27001 / 42001 / 29151**.

> **Live Client Demo URL (No Antigravity Required):**  
> https://domleungok.github.io/ai-comsec-pro-hk/

---

## Sister Suite Integration
Designed with a unified institutional Navy & Gold interface alongside **[AI-Audit Pro (AI-APM)](https://domleungok.github.io/ai-audit-pro-hk-cpa/)**, enabling live bi-directional JSON synchronization of verified Share Capital (`Schedule O1`), Mortgages & Charges (`Schedule L8`), Related Parties/UBOs (`RPT`), Bank Mandates, and `eTAX / iXBRL`.

---

## Core Modules (8 Workspaces — CSA Expert Part I & II + AI Suite)

| Code | Workspace | CSA Expert Part I & II Parity + AI & Regulatory Upgrades |
| :--- | :--- | :--- |
| **`CS-01`** | **Dashboard & Cap. 622 Radar** | 5 Executive KPIs, **Table / Calendar Radar Toggle**, Weekend-to-Friday Scheduled Date Shift (Ch. 5.2.6), NAR1 Progressive Penalty Calculator (HK\$105 → HK\$3,480), Cap. 117 Stamp Duty Calculator, PRC Annual Inspection (`30 Jun`), Dissolved Auto-Freeze, & 1-Click Cascading `ND2B` Batch Generator |
| **`CS-02`** | **Clients & C-E-C Master Registry** | **8-Tab Client 360°** including **Part I Bank Accounts (`BANKAC`/`ACCCON` Group A/B Signatories), Branch B/R, Licences/Certs & Domains**, User Group / Domicile / Analysis Codes, Active/Inactive Sleep Mode, 2-Level Save Validation, Cash/Asset/Intangible Share & Investment Capital, Overseas Branch Registers, 6 Derivative Types, 3-Tier Capacities with Principals RBAC Isolation, Shareholding Constraint %, Opening Balance, Capacity History, Usual Duties, Linked Contacts; Entity Master File (20-char Auto Entity ID Generator, S/N, `@eS/@eF/@eP/@eH` Tokens, Joint Entities, Specimen Signatures); C-E-C Matrix & 4-Case Period Search |
| **`CS-03`** | **UBO Map, Meetings & Committees** | **AI Agent #4** Interactive Multi-Tier SVG Ownership Penetration (auto-detecting combined direct + indirect `≥25%` SCR Registrable Persons), PEP/Sanctions screening & MLRO Sign-Off; **Part I Board & AGM Meeting Manager** (Cap. 622 s.571 `≥21d` notice check); **Ch. 11 HKEX Appendix 14 Corporate Governance Committees** (`AUDCOM`, `REMCOM`, `NOMCOM`, `RISCOM`) |
| **`CS-04`** | **AI Co-Sec Jobs & Vision OCR** | **AI Agent #2** Natural Language Co-Sec Command Bar covering **all 8 HK Statutory Jobs** (Incorporation `NNC1`/`IRBR1` w/ AI Name Check, `NAR1`, `ND2A`/`ND2B`, `NR1`/`NR2`, Share Transfer + Cap. 117 Stamp Duty, Allotment `NSC1`, Change of Name `NNC2` w/ `*` Domicile Sync, Dormant s.5 & Deregistration `IR1263`/`NDR1`) + **AI Agent #3** Articles & Cap. 622 Copilot + Trilingual Pack (`EN`/`繁體`/`简体`) + `Before vs. After` Diff Modal w/ **Backdated Job (`後補工作`)** + **AI Agent #1** Real File Upload Vision OCR Dropzone (`NNC1`/`NAR1`/`HKID`/`AA` Articles RAG Indexing) |
| **`CS-05`** | **VDL v.3 & AI Template Studio** | Live interactive **CSA Expert Part I & Ch. 9 VDL v.3 Interpreter** with 1-click presets (`AGM`, `Bank Mandate`, `SCR s.653P`), Part I Bank tags (`@bBanker()`, `@bArrDes()`, `@bSignerCount_A()`, `@bCurrency()`), 5-parameter functions, `^Modifiers`, date arithmetic, numeric words, and conditional section delimiters |
| **`CS-06`** | **13 Statutory Registers & 622B Signage** | All 13 HK Statutory Registers with Ch. 12 Jurisdiction Versions, Historical `w.e.f.` Strikethroughs, Extra Columns, Listing Order & NIR Privacy Masking (RO-gated & audit logged) + **Ch. 10 Zero-Codec Cap. 622B Digital Signage** (`≥15s` slide, `≤240s` loop, Full-Screen Kiosk, & **`To Excel / CSV` export**) |
| **`CS-07`** | **Chasing, CR Bridge, Sync, Billing & System Admin** | **Kanban Board / Cards Chasing** (`Overdue`/`Sent`/`Viewed`/`Signed`), WhatsApp Escalation (Day 3 → 7 → 12) & Magic-Link e-Sign (Cap. 553); **AI Agent #5** CR `e-Services` **3-Code Anti-Misfiling Lock** & **`iAM Smart+` / `e-Cert` Hard Stop**; AI-Audit Pro (`O1`/`L8`/`RPT`) **Structured JSON Payload Inspector**; Practice Billing; & **Part I System Admin & Batch Utilities** (Common System Settings, User Groups RBAC, Batch A/R & AGM Recalculate, Offshore BVI/Cayman Renewal Queue) |
| **`CS-08`** | **User Manual & Partner RACI SOP** | Built-in bilingual (EN / 繁體中文) 4-Tier Staff/Partner RACI governance matrix & print-ready SOP |

---

## Documentation
- **Standalone Portal:** [`docs/index.html`](docs/index.html) (Zero external CDNs — runs offline or on GitHub Pages)
- **English User Manual & SOP:** [`manuals/AIComSecPro_User_Manual_EN.md`](manuals/AIComSecPro_User_Manual_EN.md)
- **Traditional Chinese User Manual & SOP (繁體中文版):** [`manuals/AIComSecPro_User_Manual_ZH_HK.md`](manuals/AIComSecPro_User_Manual_ZH_HK.md)
