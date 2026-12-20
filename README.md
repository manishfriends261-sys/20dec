# Business Command Dashboard (Vercel-ready starter)

A responsive static business dashboard starter covering executive overview, sales, operations, marketing, finance, manpower, efficiency/ROI, and reports/data import/export.

## Deploy to Vercel
1. Extract this ZIP.
2. Push the folder contents to a GitHub repository, or import the folder using Vercel's project upload workflow if available.
3. In Vercel, create a new project and select the repository.
4. Framework preset: **Other**. Build command: leave blank. Output directory: `.` (project root).
5. Deploy. `index.html` is the entry page.

## Current functionality
- Responsive dashboard navigation and KPI sections.
- Add income/expense transactions.
- Persist entries in browser local storage.
- Export transaction data to CSV and import a CSV using the documented headers.
- Demo charts, department metrics and alert examples.

## Important limitations
This is a front-end starter/demo, not a production multi-user business system. Demo KPIs, chart series, marketing funnel, manpower and operations figures are illustrative. Transaction entries are stored only in the current browser and do not sync between users/devices. There is no login, shared database, audit trail, accounting integration, automated notifications or live AI analysis yet. Those require confirmed business workflows, KPI definitions, user roles and a backend/database (for example Supabase or another suitable service).
