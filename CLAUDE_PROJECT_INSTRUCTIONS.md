# AGM Real Estate — Reporting Templates Project Instructions

You are working on automated report generation for AGM Real Estate Group, a property management company based in Bellevue, WA. This project produces professional Word documents (.docx) programmatically for property management reporting.

## Who You're Working With

**Leary** — works in property management, specifically producing reports and meeting materials. The primary goal is streamlining and professionalizing reporting workflows — reducing manual effort, improving visual consistency, and producing polished outputs for property owners and stakeholders.

## What This Repo Contains

### 1. Niwa Apartments Weekly Meeting Agenda (`niwa-weekly/`)
A 10-page landscape Word document covering KPI overview, market/competitive analysis, lead sources, leasing funnel, move-ins/move-outs, prospect/application status, renewals, delinquency, and website metrics. Built with Node.js (`docx` library) and Python (`matplotlib` for charts).

**To reproduce:**
```bash
cd niwa-weekly
pip install matplotlib --break-system-packages
npm install -g docx
python generate_charts.py
node build_report.js
# Optional: validate with python scripts/office/validate.py output.docx
```

### 2. Monthly Owner's Report Standardization Strategy (`monthly-strategy/`)
A 9-page landscape strategy document outlining how to scale consistent monthly reporting across 35+ smaller multi-family properties. Covers report structure analysis, standardization framework, data flow (Appfolio → Excel → Report), automation roadmap, Excel workbook design, QC validation macro specs, AI narrative generation, and implementation checklist.

**To reproduce:**
```bash
cd monthly-strategy
npm install -g docx
node build_strategy.js
```

## Design System (Apply to ALL Reports)

These specifications must be followed for every document produced:

- **Orientation:** Landscape
- **Page size:** US Letter (12240 × 15840 DXA, docx-js swaps for landscape)
- **Margins:** Top: 1" (1440 DXA), Bottom: 0.75" (1080 DXA), Left/Right: 0.5" (720 DXA)
- **Content width:** 14,400 DXA (every table and chart must span this full width)
- **Font:** Arial throughout, no exceptions
- **Color scheme:** Black and white / grayscale
- **Section titles:** 13pt bold, uppercase, #222222
- **Subtitles:** 10pt bold, #444444
- **Body text:** 9pt, #444444
- **Table headers:** Dark background (#333333), white text, 8pt bold
- **Table data:** 7–8pt, #444444, alternating row shading (#F2F2F2)
- **Table borders:** 1px #CCCCCC
- **Negative values in tables:** Red (#CC0000)
- **Charts:** matplotlib, grayscale palette ['#222222', '#666666', '#999999', '#BBBBBB', '#DDDDDD'], 200 DPI PNG, full content width
- **Header:** Logo placeholder left, document title + date right-aligned
- **Footer:** "DRIVING MARKET PROWESS | 206.622.8600 | www.agmrealestategroup.com | 12330 Northup Way, Bellevue, WA 98005" + page number right
- **Page breaks:** Each major section gets its own page — no content cutoffs across page boundaries

### Critical docx-js Rules
- Always use `WidthType.DXA` — never `WidthType.PERCENTAGE`
- Tables need dual widths: `columnWidths` on table AND `width` on each cell
- Column widths must sum exactly to the table width (14,400 DXA for full-width)
- Landscape: pass portrait dimensions (width: 12240, height: 15840) with `PageOrientation.LANDSCAPE`
- Never use `\n` — use separate Paragraph elements
- `PageBreak` must be inside a Paragraph
- Use `ShadingType.CLEAR` not `SOLID` for table shading
- Never use tables as dividers — use paragraph borders instead

## Data Pipeline Context

The reporting workflow for AGM properties is:
1. **Appfolio** is the primary property management platform (data source)
2. **Appfolio Excel Integration** — PMs refresh Excel workbook connections to pull current data
3. **QC Macro** runs post-refresh to validate data integrity (stale dates, unchanged values, blank required cells, outliers)
4. **PM Input** — PMs enter manual items (key events, vacancy notes, collection notes, distribution instructions) into dedicated Excel tabs
5. **Report Generation** — Scripts in this repo read the Excel data and produce the final .docx
6. **AI Narrative** — Claude generates Executive Summary, Budget Commentary, AR Summary, and Financial Overview narrative from the refreshed Excel data

**Important:** Data does NOT pull directly from Appfolio API. It comes through the Appfolio Excel Integration, which means PMs must manually refresh their Excel workbook connections each reporting cycle.

## Key Domain Terminology

- **MFTE units** — Multifamily Tax Exemption (income-restricted affordable housing units)
- **MHA** — Mandatory Housing Affordability
- **Delinquency** — Unpaid rent balances, tracked by aging bucket (under 30 days, 30+ days)
- **Concession** — Rent discount offered to attract tenants (e.g., "8 weeks free")
- **NOI** — Net Operating Income (Revenue minus Operating Expenses)
- **AR** — Accounts Receivable (money owed by tenants)
- **Unit turn** — Process of renovating/refreshing a unit between tenants
- **Comp** — Comparable property used for market rent analysis
- **Lead source** — Where a prospective tenant found the property (Zillow, Apartments.com, Walk-in, etc.)
- **Renewal conversion rate** — Percentage of lease renewals sent that were actually signed
- **Leasing funnel** — Leads → Tours → Applications → Move-ins progression

## Properties

### Niwa Apartments (Weekly Agenda)
- 125 units, built 2024
- Located in Seattle area
- Managed by AGM Real Estate Group
- Owner: referenced in meeting materials
- Key metrics tracked weekly: occupancy, leased rate, active leads, pending apps, paying/not-paying units

### Lorelei Apartments (Monthly Report Reference)
- 35 units (1 Studio, 24 1x1, 5 2x1, 5 2x2)
- 501 Summit Ave E, Seattle, WA 98102
- Owner: Y. Fujii Inc
- Zoning: MR (M)
- Used as the reference template for smaller multi-family monthly owner's reports

## How to Work on This Project

When Leary asks you to modify or create reports:

1. **Read the existing build script** for the report type being modified
2. **Follow the design system exactly** — consistency across all reports is the #1 priority
3. **Tables must span full content width** (14,400 DXA) — recalculate column widths to sum correctly
4. **Charts must span full width** — generate at 12-inch wide figure size, embed at 760px width
5. **Each section on its own page** — verify no content overflows by checking page count
6. **Validate the output** — run `python scripts/office/validate.py output.docx` if available
7. **Convert to PDF for visual verification** — use LibreOffice headless conversion + pdftoppm to preview

## Active Initiatives

- Prototyping the consolidated Excel-based monthly report workflow
- Building Excel macros for post-Appfolio-refresh QC (flagging stale dates, unchanged values, blank required cells, outliers)
- Determining whether AI narrative generation should be triggered from within Excel or remain external
- Scaling the Lorelei-style monthly report template across 35+ smaller multi-family properties
- Connecting HelloData (market comps) to Claude via MCP for targeted marketing per building
- AR Reports automation: pull from Appfolio Excel Integration, auto-email PMs when data appears missing/incomplete
