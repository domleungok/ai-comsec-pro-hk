# AIComSecPro — User Manual & AI Company Secretarial Standard Operating Procedures (English)

**Document Control**
* **System:** AIComSecPro (Audit AI Pro · CLAP AI Corporate Secretarial & TCSP Portal)
* **Version:** v1.0 (Production & Client Demonstration Edition)
* **Jurisdiction:** Hong Kong SAR — Companies Ordinance (Cap. 622), Companies Registry (`e-Services Portal`), AMLO TCSP Guidelines (Cap. 615), Stamp Duty Ordinance (Cap. 117), PDPO (Cap. 486)
* **Governance Alignment:** ISO/IEC 27001 (Information Security), ISO/IEC 42001 (AI Management), ISO/IEC 29151 (PII Protection), HKCGI & HKICPA Practice Standards
* **Target Users:** ComSec Junior Clerks (Preparers), ComSec Managers (Reviewers), Partners / TCSP Responsible Officers / MLROs (Approvers), and Audit Team Viewers

---

## 1. Executive Overview & Governance Architecture

**AIComSecPro** replaces legacy desktop secretarial systems (such as *CSA Expert*) with a cloud-native, AI-assisted platform anchored on a **Client–Entity–Capacity (C-E-C)** Single Source of Truth and strict **Maker–Checker–Approver** statutory controls.

> [!IMPORTANT]
> **AI Governance Principle (ISO/IEC 42001):** Artificial Intelligence in AIComSecPro **prepares, verifies, calculates, and drafts**—it **never** autonomously posts statutory registers, approves TCSP High-Risk CDD ratings, reveals protected NIR information, or submits filings/payments to the Hong Kong Companies Registry. Every legally binding action enforces a **Human-in-the-Loop (HITL)** gate.

### End-to-End Maker–Checker & AI Execution Flow

```mermaid
flowchart TD
    A["Client Request or Document Upload (CI/BR/NNC1/HKID)"] --> B["Level 1: Junior Clerk / Preparer"]
    B --> C["AI Agent #1 (OCR) or AI Agent #2 (Conversational Co-Sec)"]
    C --> D["AI Agent #3 (Articles & Cap. 622 Copilot) + AI Agent #4 (UBO / AML Screen)"]
    D --> E{"Confidence >= 95% & Cap. 622 Compliant?"}
    E -- "Amber Flags / Warnings" --> B
    E -- "Verified Draft Ready" --> F["Level 2: ComSec Manager / Reviewer"]
    F --> G["Review Before vs. After Diff & Dispatch WhatsApp/Email e-Sign"]
    G --> H{"Client e-Signed & High-Risk / CR Filing Gate?"}
    H -- "Standard Job Posting" --> I["Manager Approves & Posts Job Atomically (Updates 13 Registers & Audit O1/RPT)"]
    H -- "High-Risk PEP/EDD, Dormant/Dereg, NIR Unmask, or CR Filing" --> J["Level 3: Partner / TCSP Responsible Officer / MLRO"]
    J --> K["AI Agent #5: CR e-Services 3-Code Anti-Misfiling Lock"]
    K --> L["HARD STOP: RO Authenticates via iAM Smart+ / e-Cert"]
    L --> M["Immutable Audit Log, CR Receipt Archival & Billing Ledger"]
```

---

## 2. Staff Levels, RBAC Roles & Partner Review Matrix (RACI)

AIComSecPro enforces **4-Tier Role-Based Access Control (RBAC)** directly in the portal header. Firms must assign each staff member strictly according to seniority and TCSP statutory accountability.

### 2.1 Role Definitions & Authority Limits

| Role Level | Portal RBAC Role | Typical Firm Title | Permitted Scope | Strictly Blocked Actions |
| :--- | :--- | :--- | :--- | :--- |
| **Level 1 (Maker)** | `Junior Clerk (Preparer)` | ComSec Assistant / Associate / Junior Clerk | OCR document intake; verify `<95%` amber OCR fields; run Conversational AI Agent to draft minutes/resolutions/forms; calculate NAR1 penalties & Stamp Duty; dispatch initial client reminders; edit draft entities; submit drafts for Manager review. | **Cannot** execute Atomic Job Posting; **cannot** change company lifecycle status; **cannot** unmask NIR Protected Info (URA / full HKID); **cannot** sign off CDD/EDD; **cannot** submit via CR Bridge. |
| **Level 2 (Checker)** | `ComSec Manager (Reviewer)` | Assistant Manager / ComSec Manager / Senior Co-Sec | Review & amend Junior Clerk drafts; resolve Articles Copilot warnings; inspect `Before vs. After Job Posting` Diff; execute Atomic Job Posting; trigger 1-Click Batch `ND2B` cascading updates; manage Day-12 client escalations; push Audit AI Pro (`O1`/`L8`/`RPT`) & `eTAX` syncs; issue invoices & reconcile retainers. | **Cannot** unmask NIR Protected Info (restricted to RO Authorized Person); **cannot** override High-Risk PEP/MLRO blocks; must escalate final CR `iAM Smart+` filing where firm policy requires Partner/RO sign-off. |
| **Level 3 (Approver)** | `TCSP Responsible Officer (Approver)` | Engagement Partner / Practice Director / TCSP RO / MLRO | Full Maker-Checker approval authority; **Authorized Person** clearance to unmask NIR Protected Information (auto-logged); **MLRO Sign-Off** on High-Risk CDD/EDD, PEP matches, and multi-tier UBO/SCR determinations; approve Lifecycle state changes (`Dormant s.5`, `Deregistration NDR1`, `Dissolved Freeze`); execute **Hard Stop** `iAM Smart+` / `e-Cert` authentication on CR `e-Services Portal`. | Every privileged action (especially NIR unmasking, MLRO sign-off, and CR submission) is recorded in the **Immutable Audit Log** with timestamp and actor ID. |
| **Level 4 (Viewer)** | `Audit Viewer (Read-Only)` | Audit Engagement Team / Tax Team / Quality Reviewer | Read-only access to Client 360° profiles, public/NIR-masked Statutory Registers, Group/UBO maps, Audit AI Pro (`O1`/`L8`/`RPT`) sync status, and Immutable Audit Logs. | Zero create, edit, post, unmask, or filing permissions. |

### 2.2 Detailed Function-by-Function RACI Matrix

*(**P** = Performs / Prepares, **R** = Reviews / Checks, **A** = Final Approver / Statutory Sign-Off, **V** = Read-Only Viewer)*

| Portal Workspace / Function | Junior Clerk (L1) | ComSec Manager (L2) | Partner / TCSP RO / MLRO (L3) | Audit Viewer (L4) |
| :--- | :---: | :---: | :---: | :---: |
| **1. Daily Cap. 622 Radar Monitoring & Triage** | **P** | **R** | **A** (Overdue / Red Flags) | V |
| **2. NAR1 Late Penalty & Stamp Duty Calculation** | **P** | **R** | **A** (If Late Penalty > HK\$870) | V |
| **3. Zero-Touch OCR Intake (`NNC1`/`CI`/`BR`/`HKID`)** | **P** | **R / A** (Create C-E-C) | **A** (High-Risk Clients) | V |
| **4. Entity Master File Edit & C-E-C Propagation** | **P** | **R / A** | **A** (If Corporate Officer / UBO) | V |
| **5. NIR Unmasking (Full URA & HKID Reveal)** | Blocked | Blocked | **P / A** (Audit Logged) | Blocked |
| **6. Multi-Tier UBO Penetration & SCR Entry (`s.653H`)** | **P** | **R** | **A** (MLRO / RO Sign-Off) | V |
| **7. TCSP AML / PEP / Sanctions Screening & EDD** | **P** | **R** | **A** (Mandatory MLRO Sign-Off) | V |
| **8. Conversational AI Co-Sec Drafting (Minutes / Forms)** | **P** | **R** | **A** (Non-Routine / Capital) | V |
| **9. Articles & Cap. 622 Copilot Waiver / Override** | Escalates | **R** | **A** (Partner Legal Review) | V |
| **10. `Before vs. After` Diff Review & Atomic Job Posting** | Blocked | **P / R** | **A** (Complex / Capital / Dormant) | V |
| **11. Cascading Group Change (`1-Click Batch ND2B`)** | **P** | **P / R** | **A** (Before CR Filing) | V |
| **12. Client Lifecycle Change (`Dormant`/`Dissolved`)** | Blocked | **R** | **A** (Mandatory Partner Approval) | V |
| **13. 13 Statutory Registers Export (Public Masked)** | **P** | **R** | **A** (Certified True Copy) | V |
| **14. Cap. 622B Electronic Name Display Kiosk Setup** | **P** | **R** | **A** (Annual R/O Inspection) | V |
| **15. WhatsApp / Email Chasing & e-Sign Tracking** | **P** (Day 0–7) | **R** (Day 12 Escalation) | **A** (Statutory Breach Escalation) | V |
| **16. CR `e-Services` 3-Code Lock & `iAM Smart+` Filing** | Blocked | **P** (3-Code Pre-Check) | **A** (Mandatory Hard Stop Auth) | V |
| **17. Audit AI Pro (`O1`/`L8`/`RPT`) & `eTAX` Sync** | **P** | **R / A** | **A** (Year-End Audit Sign-Off) | V |
| **18. Retainer & Government Disbursement Billing** | **P** | **R / A** (Issue Invoice) | **A** (Fee Waivers / Write-Offs) | V |

---

## 3. Portal User Manual — Module-by-Module Guide

### 3.1 Global Navigation & Executive Controls (Top Header & Sidebar)
* **Client Context Switcher:** Filter the entire portal to a single client company or switch to **All Portfolio Clients** for firm-wide oversight. The lifecycle status pill (`Operating`, `Dormant (s.5)`, `Pending`, `Deregistering`, `Dissolved (Frozen)`) stays pinned to prevent working on an inactive entity.
* **Bilingual Toggle (`EN` / `繁體中文`):** Instantly switches the interface language while keeping Hong Kong statutory CR form codes (`NAR1`, `ND2A`, `NR1`, `NSC1`) clearly visible.
* **RBAC Role Indicator:** Shows active clearance level (`RO`, `MANAGER`, `CLERK`, `AUDITOR`).
* **AI Co-Sec Agent Shortcut:** Jumps directly to the Natural Language Command Bar.
* **Immutable Audit Log (Sidebar Footer):** Opens the cryptographically timestamped log of every C-E-C edit, NIR reveal, AI decomposition, atomic Job Posting, MLRO sign-off, and CR submission.

---

### 3.2 Workspace 1: Executive Dashboard & Cap. 622 Statutory Radar
**Purpose:** Daily morning command center for Clerks, Managers, and Partners to eliminate late-filing penalties and statutory breaches.

1. **5 Executive KPI Cards:** Track Active vs. Dormant/Dissolved entities, Upcoming Deadlines (next 42 days), Overdue/Urgent Alerts (red flag), Pending Client e-Signatures, and Unbilled Retainers & Government Disbursements.
2. **Cascading Group Change Banner:** Automatically surfaces whenever a parent company (e.g., *Superior Holdings Limited*) changes its name or Registered Office while acting as Corporate Director/Secretary for subsidiaries. Clicking **1-Click Batch Generate ND2B (3 Subsidiaries)** creates all subsidiary filings within the 15-day Cap. 622 s.645 window.
3. **Cap. 622 & Cap. 615 Statutory Deadline Radar:**
   * Filter by `All Events`, `Overdue & Urgent`, `NAR1 (+42d)`, `15d / 1m Filings`, `AGM (+9m)`, or `TCSP CDD/EDD`.
   * **Dissolved Auto-Freeze Control:** Companies marked `DISSOLVED` appear locked (`FROZEN`) so staff cannot accidentally file NAR1 or pay BR fees.
   * Click **Launch AI Job** on any active deadline to jump directly into the pre-populated AI Co-Sec Agent or UBO/CDD Console.
4. **Cap. 622 NAR1 Progressive Penalty Calculator:** Enter days elapsed after the Incorporation Anniversary to compute official Companies Registry progressive fees (`≤42d: HK$105` → `≤3m: HK$870` → `≤6m: HK$1,740` → `≤9m: HK$2,610` → `>9m: HK$3,480`) and Cap. 622 s.662 prosecution exposure.
5. **HK Stamp Duty Calculator (Cap. 117):** Enter Stated Consideration and Pro-Rata Net Asset Value (NAV). The system applies the higher of the two × **0.2% ad valorem** (split 0.1% Seller Sold Note + 0.1% Buyer Bought Note, rounded up to the nearest HK\$1) + **HK\$5** fixed duty per Instrument of Transfer.

---

### 3.3 Workspace 2: Clients & C-E-C Master Registry
**Purpose:** Maintain the relational **Client–Entity–Capacity** database so every individual or corporate body is stored once and linked across all appointments.

1. **Clients 360° Directory (6 Tabs per Client):**
   * **Overview & Governance:** CR No., BR No. & Expiry, IRD Tax File No., Accounting Reference Date (ARD), AGM Dispensation (`s.612`), Common Seal & Execution Rules (`s.127(3)`), Articles pre-emption flags, and Lifecycle State dropdown (Partner/Manager gated).
   * **Officers & Capacities:** Lists Present and Past (`w.e.f.` strikethrough) Directors, Company Secretaries (with TCSP licence no.), Authorized Representatives (Part 16), and Auditors. Includes the **NIR Masking Toggle** (RO-only unmask).
   * **Shareholders & Cap Table:** Cap. 622 No-Par Value compliant multi-class capital structure (`Ordinary`, `Class A Preference`), Issued/Paid-Up/Unpaid capital, Share Certificate numbers, and visual ownership bars.
   * **SCR & TCSP AML/CDD:** CDD Risk Rating (`LOW`/`MEDIUM`/`HIGH`), Last/Next review dates, SCR Designated Representative, and direct link to the UBO Penetration Map.
   * **Registers Location (`NR2` Control):** Tracks whether each of the 13 statutory registers is kept at the Registered Office (`R/O`) or an alternative notified address. Toggling any register off `R/O` automatically logs a **15-day Form NR2** statutory trigger (Cap. 622 s.657).
   * **Articles & Audit Trail:** Displays AI-indexed Articles of Association clauses used by the Compliance Copilot and recent client-specific audit events.
2. **Entity Master File (Single Source of Truth):**
   * Stores unique Natural Persons and Corporate Bodies with `entity_id` + Serial Number (`S/N`), 4-digit Chinese Commercial Telecode, formatted HKID boxes (`A123***(*)` when masked), and **Dual Address Structure** (Public Correspondence Address vs. AES-256 Protected Usual Residential Address).
   * Clicking **Edit C-E-C** updates all linked Client Companies simultaneously and records a propagation audit entry.
3. **Cross-Entity Matrix Search:** Search any person, HKID, or company across the entire practice by historical mode: `Once Held (All History)`, `Held Throughout Period`, or `Changes Within 2024–2026`.

---

### 3.4 Workspace 3: Group Structure, UBO Penetration & TCSP AML (AI Agent #4)
**Purpose:** Fulfill **Cap. 622 Significant Controllers Register (SCR)** and **AMLO Cap. 615 TCSP CDD/EDD** obligations on multi-layer corporate structures.

1. **Interactive Multi-Tier SVG Ownership Graph:** Click any shareholder, offshore intermediate holding company (e.g., BVI/Cayman), or subsidiary node to inspect ownership layers.
2. **Deterministic ≥25% UBO Penetration Alert:** Automatically multiplies direct and indirect ownership across tiers (e.g., `20% direct + (40% × 60% via BVI) = 44.0% ≥ 25%`) and offers **1-Click Add to SCR & Generate Cap. 622 s.653P Notice**.
3. **TCSP AML / PEP / Sanctions Inspector:**
   * Displays UN / OFAC / EU / HKMA Sanctions, Domestic/Foreign PEP status, Adverse Media, JFIU STR assessment, and AMLO s.20 5-year record retention status.
   * **Re-Run Live Screen:** Performs on-demand watchlist re-verification and logs the screening event.
   * **MLRO Sign-Off & Refresh CDD Date (Partner / RO Only):** Formally records MLRO risk approval and sets the next periodic review date (`High: +1 yr`, `Medium: +2 yrs`, `Low: +3 yrs`).

---

### 3.5 Workspace 4: AI Co-Sec Job Workspace (AI Agents #1, #2 & #3)
**Purpose:** Execute day-to-day corporate secretarial changes and zero-touch client onboarding at 10× speed with deterministic statutory checks.

1. **Conversational Co-Sec Agent (AI Agent #2) & Articles Copilot (AI Agent #3):**
   * Select the target client and type plain English or Traditional Chinese instructions (e.g., *"Appoint Chan Tai Man as Director effective 2026-12-21 and transfer 1,000 ordinary shares to Lee Siu Ming at HK$250,000"*), or pick a one-click scenario preset.
   * **Left Workbench Pane:** Reviews the decomposed multi-event Job Plan, statutory clocks, auto-computed Stamp Duty (Cap. 117), and live **Articles & Cap. 622 Compliance Copilot** checks (`PASS`, `WARN`, `BLOCK`) citing exact Article numbers (e.g., `Art. 14 Pre-emption Waiver`, `Art. 22 Director Cap`, `Cap. 622 s.457`).
   * **Right Workbench Pane:** Switch between `Board Minutes / Resolutions`, `CR Form Payload`, and `Bought & Sold Notes / Consent to Act` in **English**, **繁體中文**, or **简体中文**, and export documents.
   * **Before vs. After Job Posting Diff Modal:** Shows exact master file and register mutations prior to posting. Clerks click **Submit Draft for Manager Review**; Managers/ROs click **Approve & Post Job Atomically** to update registers, write `w.e.f.` history, and flag Audit AI Pro sync.
2. **Zero-Touch Document Onboarding (AI Agent #1):**
   * Upload or test sample `NNC1`, `HKID`, or `NAR1` scans.
   * Left pane highlights extracted fields with **bounding boxes** (green `≥95%` confidence; amber `<95%` requiring mandatory human review).
   * Right pane allows inline verification before clicking **Confirm & Create C-E-C Records**.
3. **Active ComSec Jobs Queue:** Tracks every job from `DRAFT` → `PENDING_CLIENT_SIGN` → `SUBMITTED_READY` → `POSTED_COMPLETED` with direct handoff to the CR `e-Services` Bridge.

---

### 3.6 Workspace 5: All 13 Statutory Registers & Cap. 622B Digital Signage
**Purpose:** Instant inspection-ready statutory books and compliant electronic company name display for shared Registered Offices.

1. **All 13 Hong Kong Statutory Registers:** Members (`s.627`), Significant Controllers (`s.653H`), Directors (`s.641`), Company Secretaries (`s.648`), Authorized Representatives (`s.786`), Transfers (`s.151`), Mortgages & Charges (`s.352`), Share Certificates (`s.144`), Debenture Holders (`s.308`), Permitted Indemnity Provisions (`s.471`), Management Contracts (`s.543`), Resolutions & Minutes Index (`s.618`), and Directors' Interests (`s.536`).
2. **Privacy & History Controls:** Toggle **NIR Masked vs. Unmasked** (RO-gated & audit logged) and **Historical `w.e.f.` Strikethroughs** (`ON`/`OFF`), then click **Export CSV** or **Print Official PDF**.
3. **Cap. 622B Electronic Company Name Display Player:**
   * Complies with *Companies (Disclosure of Company Name and Liability Status) Regulation (Cap. 622B s.3)*.
   * Automatically excludes `DISSOLVED` entities, enforces a **minimum 15-second continuous cycle** (blocks `<15s` attempts), displays bilingual names, liability status, and CR No., and supports **Full-Screen Kiosk Mode** for reception displays.

---

### 3.7 Workspace 6: Client Chasing, CR Bridge (#5), Audit/eTAX Sync & Billing
**Purpose:** Close the operational loop from client signature to Companies Registry submission, audit working papers, and fee collection.

1. **Omni-Channel Client Chasing & e-Sign:** Tracks `Sent`, `Viewed`, `Signed`, and `Overdue` packs with automated escalation (`Day 3 WhatsApp` → `Day 7 Email` → `Day 12 Manager Escalation`). Staff can send **1-Click Bilingual WhatsApp Chasers** and preview/test the zero-login **Client Magic-Link e-Sign** flow (Electronic Transactions Ordinance Cap. 553).
2. **CR `e-Services Portal` Bridge (AI Agent #5):**
   * Enforces the **3-Code Anti-Misfiling Verification Lock**: (1) `CR No.`, (2) `BR No.`, and (3) `Exact Company Name & Form Payload`. Any mismatch hard-blocks submission.
   * **Mandatory Hard Stop:** Halts before final CR filing/payment so the TCSP Responsible Officer personally authenticates via **`iAM Smart+` or `e-Cert`** and archives the official CR Submission Reference.
3. **Audit AI Pro (`O1`, `L8`, `RPT`) & `eTAX / iXBRL` Live Sync:** Displays real-time synchronization status for Schedule `O1` (Capital & Statutory Record), Schedule `L8` (Directors/Officers), `RPT` (Related Party / UBO Group Disclosures), and `eTAX` (BR / IRD Tax File No. / ARD). Click **Sync Now** or **Push All Verified C-E-C** after any posted corporate action.
4. **Practice Billing, Retainers & Government Disbursements:** Auto-numbers invoices (`[Provider]-[Client]-[YYYY]-[Seq]`), separates professional ComSec retainer fees from CR/IRD disbursements, and tracks `UNBILLED` → `INVOICED` → `PAID` reconciliation.

---

## 4. Standard Operating Procedures (AI ComSec SOP Playbooks)

### SOP-01: Zero-Touch New Client Onboarding & TCSP CDD/KYC Intake
| Step | Responsible Staff | Portal Action & Control Requirement |
| :--- | :--- | :--- |
| **1.1** | Junior Clerk (L1) | Upload `CI`, `BR`, `NNC1`/`NAR1`, `Articles of Association`, and officer `HKID/Passport` + residential address proof into **AI Workspace → Zero-Touch OCR Onboarding**. |
| **1.2** | Junior Clerk (L1) | Inspect all **amber (`<95%` confidence)** bounding boxes against the source PDF/scan; verify Chinese 4-digit telecodes and URA vs. Correspondence Address separation. |
| **1.3** | ComSec Manager (L2) | Review verified OCR fields and click **Confirm & Create C-E-C Records**. Confirm Articles clauses are indexed in Client 360° → `Articles & Audit Trail`. |
| **1.4** | Junior Clerk (L1) | Navigate to **Group Structure & UBO Map**; verify ownership percentages and click **Re-Run Live PEP / Sanctions Screen** on all Directors, Shareholders, and UBOs (`≥25%`). |
| **1.5** | Partner / TCSP RO / MLRO (L3) | Review CDD Risk Rating (`LOW`/`MEDIUM`/`HIGH`), approve EDD evidence for offshore/PEP cases, click **MLRO Sign-Off & Refresh CDD Date**, and verify SCR entries (`Cap. 622 s.653H`). |
| **1.6** | ComSec Manager (L2) | Verify the company appears in the **Cap. 622B Signage Player** (if using firm's R/O), issue onboarding retainer invoice in **Billing**, and push initial snapshot to **Audit AI Pro (`O1`/`eTAX`)**. |

---

### SOP-02: Annual Statutory Compliance Cycle (`NAR1` / `NN3`, `AGM` / `s.612`, `BR`)
| Step | Responsible Staff | Portal Action & Control Requirement |
| :--- | :--- | :--- |
| **2.1** | Junior Clerk (L1) | Review **Dashboard → Cap. 622 Radar** daily. Identify upcoming `NAR1` (42-day window), `NN3` (Part 16 Non-HK), `AGM` (9 months from ARD), and `BR` renewals 30–42 days ahead. |
| **2.2** | Junior Clerk (L1) | Click **Launch AI Job** on the deadline row. Run **Conversational AI Co-Sec Agent** to draft `NAR1` + AGM Notice/Minutes or `Cap. 622 s.612` Written Resolution in the client's preferred language (`EN`/`繁體`/`简体`). |
| **2.3** | ComSec Manager (L2) | Cross-check draft `NAR1` officers, share capital, and members against the C-E-C Registry. Verify **zero late fee** (HK\$105). If overdue (`>42d`), compute penalty using the **NAR1 Calculator** and escalate to Partner immediately. |
| **2.4** | Junior Clerk (L1) | Click **Send WhatsApp e-Sign** to dispatch the bilingual Magic-Link pack and track status in **Operations → Client Chasing** (Day 3 WhatsApp → Day 7 Email). |
| **2.5** | ComSec Manager (L2) | Intervene on Day 12 escalations. Once signed (`SIGNED`), verify **3-Code Anti-Misfiling Lock** in **Operations → CR Bridge**. |
| **2.6** | Partner / TCSP RO (L3) | Perform mandatory **Hard Stop** authentication via `iAM Smart+` / `e-Cert` on `e-Services Portal`, archive CR submission receipt, and authorize disbursement billing. |

---

### SOP-03: Ad-Hoc Corporate Changes (Officers, R/O, Share Allotments & Transfers)
| Step | Responsible Staff | Portal Action & Control Requirement |
| :--- | :--- | :--- |
| **3.1** | Junior Clerk (L1) | Select target client (confirm status is **NOT `DISSOLVED`** or `DORMANT` where prohibited). Enter client instruction into **AI Co-Sec Command Bar**. |
| **3.2** | Junior Clerk (L1) | Review **Articles & Cap. 622 Compliance Copilot** output: confirm director min/max (`Art. 22`), sole director secretary restriction (`s.457`), pre-emption waivers (`Art. 14`), and **Cap. 117 Stamp Duty** (`0.2% + HK$5`) for share transfers. |
| **3.3** | ComSec Manager (L2) | Review generated trilingual Board Minutes, Written Resolutions, Bought & Sold Notes, Consent to Act, and CR form payloads (`ND2A`/`ND2B`/`NR1`/`NR2`/`NSC1`). For non-routine capital/class-share actions or Articles overrides, escalate to **Partner (L3)** for legal review. |
| **3.4** | Junior Clerk (L1) | Dispatch pack via **WhatsApp / Email e-Sign**. For share transfers, arrange IRD e-Stamping payment before registration in the Register of Transfers. |
| **3.5** | ComSec Manager (L2) | Upon receipt of signed resolutions & stamped instruments, open **Before vs. After Job Posting Diff Modal**, verify every mutation, and click **Approve & Post Job Atomically**. |
| **3.6** | ComSec Manager (L2) | If a corporate officer's R/O or name changed, immediately click **1-Click Batch Generate ND2B** for all affected subsidiaries (15-day statutory clock). |
| **3.7** | Partner / TCSP RO (L3) | Authenticate CR filing via **CR Bridge Hard Stop** within statutory deadlines (`15 days` for `ND2A`/`ND2B`/`NR1`/`NR2`; `1 month` for `NSC1`/`NM1`). |
| **3.8** | ComSec Manager (L2) | Push verified updates to **Audit AI Pro (`O1`/`L8`/`RPT`)** so the Audit team has identical statutory figures. |

---

### SOP-04: Multi-Tier UBO Penetration, SCR Updates (`7-Day Rule`) & PEP/EDD Review
| Step | Responsible Staff | Portal Action & Control Requirement |
| :--- | :--- | :--- |
| **4.1** | Junior Clerk (L1) | Whenever shareholdings or holding-company structures change, open **Group Structure & UBO Map** to inspect automated indirect equity penetration (`≥25%` threshold). |
| **4.2** | ComSec Manager (L2) | If a new Registrable Person/Legal Entity is detected (including combined direct + indirect holdings), click **Add to SCR & Generate s.653P Notice**. Ensure SCR entry is completed within **7 days** of confirmation (`Cap. 622 s.653H`). |
| **4.3** | Partner / MLRO (L3) | For any **High-Risk jurisdiction (e.g., BVI/Cayman)** or **PEP match**, review source-of-wealth/funds documentation, evaluate whether a Suspicious Transaction Report (**STR**) to the **JFIU** is required, and record **MLRO Sign-Off** (annual EDD cycle). |

---

### SOP-05: Dormancy (`Cap. 622 s.5`), Deregistration (`NDR1`) & Post-Dissolution Freeze
| Step | Responsible Staff | Portal Action & Control Requirement |
| :--- | :--- | :--- |
| **5.1** | ComSec Manager (L2) | Draft Special Resolution for Dormancy (`s.5`) or obtain IRD Notice of No Objection (`IR1263`) + `NDR1` application via AI Co-Sec Agent. Confirm zero liabilities and closed bank accounts. |
| **5.2** | Partner / TCSP RO (L3) | Review statutory prerequisites and approve CR submission via **CR Bridge Hard Stop**. |
| **5.3** | Partner / TCSP RO (L3) | Upon CR Gazette dissolution notice, switch Lifecycle Status in Client 360° to **`DISSOLVED`**. Verify that **all statutory reminders, NAR1 queues, and Cap. 622B digital signage slots are automatically frozen**. Retain CDD and statutory archives for **at least 5–6 years** (`AMLO s.20` & `Cap. 622 s.758`). |

---

## 5. Partner / TCSP Responsible Officer Governance & QA Checklists

### 5.1 Mandatory Partner / RO Review Triggers (Never Delegable)
1. Any **NIR Unmasked Copy** request (Full URA / Full HKID) — verify lawful Authorized Person purpose and confirm Audit Log entry.
2. Any **High-Risk CDD / PEP / Sanctions Hit** or **Offshore Multi-Tier UBO** sign-off (MLRO responsibility).
3. Any **Overdue Statutory Filing** (`NAR1 > 42 days`, late `ND2A`/`NR1`/`NSC1`) — assess director liability and client notification.
4. Any **Articles of Association Compliance Warning (`WARN`/`BLOCK`)** involving pre-emption rights, reserved investor matters, or director limits.
5. Every **CR `e-Services Portal` Final Submission & Payment** (`iAM Smart+` / `e-Cert` Hard Stop).
6. Every **Company Lifecycle Transition** to `DORMANT`, `DEREGISTRATION`, or `DISSOLVED`.

### 5.2 Monthly & Quarterly Firm Compliance Audit Checklist
* [ ] **Immutable Audit Log Spot Check:** Partner reviews all `NIR_UNMASK`, `MLRO_CDD_SIGNOFF`, `LIFECYCLE_CHANGE`, and `CR_ESERVICES_SUBMIT` events from the past 30 days.
* [ ] **CR 3-Code Lock Exception Review:** Confirm zero unresolved `CR No. + BR No. + Name` mismatches and 100% CR receipt archival.
* [ ] **Cap. 622B Signage Inspection:** Verify reception digital signage is running continuously (`≥15 seconds` per active company) and excludes all dissolved clients.
* [ ] **Audit AI Pro & eTAX Reconciliation:** Confirm all active operating clients show `SYNCED` across Schedules `O1`, `L8`, `RPT`, and `eTAX`.
* [ ] **TCSP CDD Periodic Review Queue:** Verify zero overdue annual High-Risk EDD reviews (`Cap. 615`) and confirm 5-year archival vault integrity for exited/dissolved clients.
