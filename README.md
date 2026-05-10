# 🛢️ Rass Oil & Energy — Vessel Parts Procurement Automation

> 48-hour technical challenge — 3 production-grade n8n automation workflows for vessel parts procurement

![Status](https://img.shields.io/badge/status-all%203%20tasks%20complete-brightgreen)
![Stack](https://img.shields.io/badge/stack-n8n%20%7C%20Gemini%20AI%20%7C%20Supabase-blue)
![Client](https://img.shields.io/badge/client-Rass%20Oil%20%26%20Energy%2C%20Dubai-red)

---

## 📌 Overview

A complete 3-workflow automation system built for Rass Oil and Energy (Dubai) in a 48-hour technical challenge. The system automates the entire vessel parts procurement pipeline — from PDF data extraction to supplier matching to price deviation alerts.

| Task | Name | Status |
|------|------|--------|
| Task 1 | Vessel Parts Data Extractor | ✅ Complete — 4 successful executions |
| Task 2 | Dynamic Supplier Matcher | ✅ Complete — 12 records matched |
| Task 3 | High Price Alert System | ✅ Complete — live email delivered |

---

## 🏗️ System Architecture

```
[PDF / Image Upload]
        │
        ▼
  TASK 1: Vessel Parts Extractor
  Webhook → Gemini 2.5 Flash AI → JSON Validation → Supabase (vessel_parts)
        │
        ▼
  TASK 2: Dynamic Supplier Matcher
  Schedule Trigger (5 min) → Fetch Pending Parts → Google Sheets Supplier Registry
  → Filter by Material + Pressure → Rank by Price → Top 3 → sourcing_results
        │
        ▼
  TASK 3: High Price Alert
  Quotation Webhook → Calculate % Deviation → IF > 15%: Gmail Alert → Log to Supabase
```

---

## 📁 Repository Structure

```
rass-oil-vessel-automation/
├── task1-vessel-extractor/
│   ├── workflow/
│   │   └── Task1_Vessel_Parts_Extractor.json     # n8n workflow export
│   ├── schema/
│   │   └── vessel_parts.sql                       # Supabase table schema
│   └── README.md
│
├── task2-supplier-matcher/
│   ├── workflow/
│   │   └── Task2_Supplier_Matcher.json            # n8n workflow export
│   ├── schema/
│   │   └── sourcing_results.sql                   # Supabase table schema
│   ├── supplier-registry-template.csv             # Google Sheets template
│   └── README.md
│
├── task3-price-alert/
│   ├── workflow/
│   │   └── Task3_Price_Alert.json                 # n8n workflow export
│   ├── schema/
│   │   └── alerts_log.sql                         # Supabase table schema
│   └── README.md
│
├── .env.example
└── README.md                                       # ← You are here
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Automation Engine | n8n v2.16.1 (self-hosted) |
| AI Extraction | Google Gemini 2.5 Flash (File API) |
| Database | Supabase (PostgreSQL) |
| Supplier Registry | Google Sheets (OAuth2) |
| Email Alerts | Gmail (n8n OAuth2 node) |
| WhatsApp Alerts | Twilio (architected, ready to activate) |
| Hosting | Cloudflare Tunnel |
| Language | JavaScript (n8n Function nodes) |

---

---

## ✅ Task 1 — Vessel Parts Data Extractor

### Objective
Automate extraction of technical parameters (PCD, Holes, Material, Pressure Rating) from vessel part PDFs using Gemini 2.5 Flash AI. Zero manual data entry.

### Workflow Flow
```
Webhook (POST: file_name + file_uri)
    → HTTP Request (Gemini File API)
    → Parse & Validate JSON
    → Success or Failed? (IF node)
    → Save to Supabase (vessel_parts table)
    → Respond Success / Failed
```

### Supabase Schema — `vessel_parts`
```sql
CREATE TABLE vessel_parts (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    file_name TEXT,
    pcd TEXT,
    holes TEXT,
    material TEXT,
    pressure TEXT,
    status TEXT DEFAULT 'pending',
    raw_ai_response TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Test Command
```bash
curl -X POST http://localhost:5678/webhook/vessel-extractor \
  -H "Content-Type: application/json" \
  -d '{
    "file_name": "jis_flanges.pdf",
    "file_uri": "https://generativelanguage.googleapis.com/v1beta/files/YOUR_FILE_ID"
  }'
```

### Live Results
| Metric | Result |
|--------|--------|
| Execution Status | SUCCESS |
| Execution Time | 18.3 seconds |
| AI Model | Gemini 2.5 Flash |
| Successful Test Runs | 4 |
| Data Extracted | PCD: 65mm–290mm · Holes: 4/8/12 · Material: Steel · Pressure: JIS 10K |

### 📸 Task 1 — Live Proof

#### n8n Workflow — Published & Executed (ID#243, 18.309s)
![Task 1 Workflow](docs/task1-workflow.png)

#### Supabase vessel_parts — Extracted Data (Part 1)
![Database Columns 1](docs/task1-database-columns1.png)

#### Supabase vessel_parts — Pressure, Status & Timestamp
![Database Columns 2](docs/task1-database-columns2.png)

#### Supabase vessel_parts — Status Updated to "sourced" after Task 2
![Vessel Sourced](docs/task1-vessel-sourced.png)


---

---

## ✅ Task 2 — Dynamic Supplier Matcher

### Objective
Automatically match vessel part specs (material + pressure) with suppliers in Kandla (India) and Dubai. Returns Top 3 competitive suppliers ranked by unit price.

### Workflow Flow
```
Schedule Trigger (every 5 min)
    → Fetch Pending Parts (vessel_parts WHERE status = 'pending')
    → IF Has Records?
    → Split Into Parts (process each individually)
    → Get All Suppliers (Google Sheets registry)
    → Filter & Rank (JS: match material + pressure, sort price asc, top 3)
    → Has Matches?
    → Save to sourcing_results (Supabase)
    → Mark Part as Sourced (PATCH vessel_parts status = 'sourced')
```

### Google Sheets Supplier Registry Format
```
supplier_name | location | material | pressure_rating | unit_price | contact
```

### Supabase Schema — `sourcing_results`
```sql
CREATE TABLE sourcing_results (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    vessel_part_id UUID REFERENCES vessel_parts(id),
    supplier_name TEXT,
    location TEXT,
    unit_price NUMERIC,
    rank INTEGER,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Live Results
| Metric | Result |
|--------|--------|
| Workflow Status | Published & Active |
| Schedule | Every 5 minutes |
| Suppliers Matched | Al Kandla Co ($245) · Marine Steel ($265) · Dubai Metal ($280) |
| Records in sourcing_results | 12 records across test runs |
| Locations Covered | Kandla, India + Dubai, UAE |

### 📸 Task 2 — Live Proof

#### n8n Workflow — Published, All Nodes Green
![Task 2 Workflow](docs/task2-workflow.png)

#### Supplier Registry — Google Sheets (5 suppliers, Kandla + Dubai)
![Google Sheets](docs/task2-google-sheets.png)

#### sourcing_results Table — 12 Records, Ranked by Price
![Sourcing Results](docs/task2-sourcing-results.png)


---

---

## ✅ Task 3 — High Price Alert System

### Objective
Detect when a supplier quotation exceeds market benchmark by >15%. Triggers instant Gmail alert with full deviation breakdown.

### Workflow Flow
```
Webhook (POST: part_name, material, quoted_price, supplier_name)
    → Get Benchmark Price (material-based lookup)
    → Calculate Deviation: ((quoted - benchmark) / benchmark) × 100
    → Is Over 15%? (IF node)
    ├── YES → Send Gmail Alert + Log to Supabase
    └── NO  → Mark 'Within Range' + Respond
    → Respond to Webhook (JSON result)
```

### Deviation Formula
```javascript
const deviation = ((quotedPrice - benchmarkPrice) / benchmarkPrice) * 100;
// IF deviation > 15 → ALERT TRIGGERED
```

### Benchmark Price Map
| Material | Benchmark | Alert Threshold | Max Acceptable |
|----------|-----------|-----------------|----------------|
| Carbon Steel | $280 | >15% | $322 |
| Stainless Steel | $450 | >15% | $517.50 |
| Steel (generic) | $300 | >15% | $345 |
| Iron | $250 | >15% | $287.50 |

### Test Command
```bash
curl -X POST http://localhost:5678/webhook/quotation-checker \
  -H "Content-Type: application/json" \
  -d '{
    "part_name": "Carbon Steel Flange",
    "material": "carbon steel",
    "quoted_price": 380,
    "supplier_name": "Test Supplier Dubai",
    "vessel_part_id": "YOUR_UUID"
  }'
```

### Live Results
| Metric | Result |
|--------|--------|
| Test Case | Test Supplier Dubai quoted $380 vs benchmark $280 |
| Deviation | 35.71% — OVERPRICED |
| Alert Triggered | ✅ Yes |
| Email Delivered | ✅ Gmail alert sent & received |
| Execution Time | 1.553 seconds |
| WhatsApp Alert | Architecture ready — Twilio BSP required for production |

### 📸 Task 3 — Live Proof

#### n8n Workflow — Succeeded in 1.553s (ID#286)
#### Gmail Alert Triggered — 35.71% deviation detected
![Task 3 Workflow](docs/task3-workflow.png)


---

---

## 🚀 Getting Started

### Prerequisites
- n8n instance (self-hosted or cloud) — v2.16.1+
- Supabase project with tables created (SQL schemas in each task folder)
- Google account (for Sheets + Gmail OAuth)
- Gemini API key (free at [aistudio.google.com](https://aistudio.google.com))
- Cloudflare Tunnel (recommended for local n8n webhook exposure)

### Environment Variables
```env
# Gemini
GEMINI_API_KEY=your_gemini_api_key

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your_service_role_key

# Google Sheets (supplier registry)
GOOGLE_SHEET_ID=your_sheet_id_here

# Gmail alert recipient
ALERT_EMAIL=admin@yourdomain.com
```

### Import Workflows
1. Open n8n → Workflows → Import from File
2. Import each `.json` file from the respective task folder
3. Add credentials (Gemini, Supabase, Google Sheets, Gmail)
4. Replace placeholder values (Sheet ID, webhook URLs, email)
5. Activate all 3 workflows

---

## 📊 Overall Results

| Task | Executions | Status | Key Proof |
|------|-----------|--------|-----------|
| Task 1 — Extractor | 4 successful | ✅ | vessel_parts records in Supabase |
| Task 2 — Supplier Matcher | Multiple runs | ✅ | 12 records in sourcing_results |
| Task 3 — Price Alert | 1 demo run | ✅ | Live email delivered to admin@rassoil.com |

**Total delivery time: 48 hours from challenge receipt.**

---

## 👤 Author

**Vivek Kumar Prajapati** — AI Automation Developer
- GitHub: [@keviv777](https://github.com/keviv777)
- Email: vivekprajapati97985@gmail.com
- LinkedIn: [linkedin.com/in/vivek-prajapati-6](https://linkedin.com/in/vivek-prajapati-6/)

> *Built for Rass Oil and Energy, Dubai — May 2026*
