# AGM Real Estate — Reporting Templates

Automated report generation for AGM Real Estate Group property management reports. This repo contains the complete build pipeline for generating professional Word documents programmatically using Node.js (`docx` library) and Python (`matplotlib` for charts).

## Repository Structure

```
agm-reporting-templates/
├── README.md                          # This file
├── CLAUDE_PROJECT_INSTRUCTIONS.md     # Paste into Claude Project custom instructions
├── niwa-weekly/                       # Niwa Apartments Weekly Meeting Agenda
│   ├── build_report.js                # Main docx generation script
│   ├── generate_charts.py             # Matplotlib chart generation (6 charts)
│   └── BUILD.md                       # Build instructions for this report
├── monthly-strategy/                  # Monthly Owner's Report Standardization Strategy
│   ├── build_strategy.js              # Main docx generation script
│   └── BUILD.md                       # Build instructions for this report
└── docs/                              # Reference documentation
    ├── DESIGN_SYSTEM.md               # Shared design system (fonts, colors, table specs)
    └── DATA_DICTIONARY.md             # Field definitions for Niwa weekly report data
```

## Quick Start

### Prerequisites
- Node.js 18+
- Python 3.10+ with `matplotlib`
- npm package: `docx` (installed globally)

### Build Niwa Weekly Agenda
```bash
cd niwa-weekly
pip install matplotlib --break-system-packages
npm install -g docx
python generate_charts.py          # Generates 6 PNG chart images
node build_report.js               # Generates the .docx file
```

### Build Monthly Strategy Document
```bash
cd monthly-strategy
npm install -g docx
node build_strategy.js             # Generates the .docx file
```

## Report Specifications

### Niwa Apartments Weekly Meeting Agenda
- **Format:** Landscape, US Letter, 0.5" side margins, 1" top margin
- **Pages:** 10 (one section per page, no cutoffs)
- **Color scheme:** Black and white (grayscale charts)
- **Font:** Arial throughout
- **Tables:** Full-width (14,400 DXA), alternating row shading, dark headers (#333)
- **Charts:** 6 matplotlib charts embedded as PNG images, full-width
- **Header:** Logo placeholder + document title + date (right-aligned)
- **Footer:** Company info + page number

**Sections:**
1. Summary (agenda, activity items, owner decisions — 3-column layout)
2. Overview (KPI cards, occupancy chart, data table, conversion ratios)
3. Market Overview (competitive comp table, 13 properties)
4. Lead Source Count (bar chart + 2026 YTD table)
5. Leads Summary (funnel chart + weekly tracking + conversion ratios)
6. Move-Ins & Move-Outs (detail tables)
7. Prospect Details + Application Status
8. Leasing Renewal Status (chart + conversion tracking + signed renewals)
9. Delinquency (summary callout + detail table)
10. Website Metrics (traffic chart + 3 data tables)

### Monthly Owner's Report Standardization Strategy
- **Format:** Landscape, US Letter, 0.5" side margins, 1" top margin
- **Pages:** 9
- **Color scheme:** Black and white
- **Font:** Arial throughout
- **Tables:** Full-width (14,400 DXA), same styling as Niwa template

**Sections:**
1. Title Page
2. Report Structure Analysis (10-section breakdown)
3. Standardization Framework (element-by-element mapping)
4. Data Flow: Appfolio → Excel → Report
5. Automation Roadmap (3 phases + time savings)
6. Excel Workbook Design & PM Workflow (input fields + QC macro)
7. AI Narrative Generation (4 sections + sample prompt)
8. QC Validation Macro (7 checks with severity levels)
9. Implementation Checklist (10-step action plan)

## Design System

| Element | Specification |
|---------|--------------|
| Page orientation | Landscape |
| Margins | Top: 1", Bottom: 0.75", Left/Right: 0.5" |
| Content width | 14,400 DXA (10 inches) |
| Font | Arial |
| Body text | 9pt (#444444) |
| Section titles | 13pt bold (#222222), uppercase |
| Table headers | 8pt bold white on #333333 |
| Table data | 7-8pt (#444444), alternating #F2F2F2 rows |
| Borders | 1px #CCCCCC |
| Negative values | #CC0000 (red) |
| Charts | matplotlib, grayscale palette, 200 DPI PNG |

## Data Pipeline Context

The reporting workflow for AGM properties:
1. **Appfolio** → Primary property management data source
2. **Appfolio Excel Integration** → PMs refresh Excel workbook connections
3. **QC Macro** → Validates refresh (stale dates, blanks, outliers)
4. **PM Input** → Manual entries (key events, notes, distribution instructions)
5. **Report Generation** → Scripts in this repo produce the final .docx
6. **AI Narrative** → Claude generates Executive Summary, Budget Commentary, AR Summary from Excel data

## Modifying Reports

To update data in the Niwa weekly report:
1. Edit the data arrays in `build_report.js` (search for the section you need)
2. If chart data changed, update `generate_charts.py` and re-run it
3. Run `node build_report.js` to regenerate

To add a new section:
1. Create a `pageNChildren` array with your content
2. Add it to the `allPages` array
3. Each entry in `allPages` becomes its own page (section break)

## License

Proprietary — AGM Real Estate Group
