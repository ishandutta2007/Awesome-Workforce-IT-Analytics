# Awesome-Workforce-IT-Analytics

# Top Workforce & IT Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on People Analytics, Cross-Functional Workforce Intelligence & Headcount Planning*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce & IT Analytics**. These tools connect HR, IT, finance, and business data to answer questions about retention risk, headcount planning, compensation equity, engagement drivers, and the productivity impact of technology and org design.

**Examples** include Rippling Analytics, Visier, ChartHop, One Model, Crunchr, Culture Amp, Orgnostic, Workday Prism Analytics, Lattice Analytics, Peakon, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting HRMS analytics foundations, transparent people-data dashboards, and privacy-respecting workforce intelligence—ideal for HR analysts, people-ops teams, and developers building vendor-neutral analytics stacks without per-employee SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling Analytics](https://www.rippling.com/)**  
  Cross-functional analytics layer that connects HR, IT, finance, and third-party business data to worker identities; includes Rippling AI for natural-language dashboard generation, role-based permissions, and pre-built recipes for people and workforce analytics on full-time and hourly workers .

- **[Visier](https://www.visier.com/)**  
  Purpose-built people analytics platform with hundreds of pre-built metrics and questions covering the employee lifecycle; customers report an average 293% ROI, and Snap Inc. doubled women in tech leadership roles using Visier insights .

- **[ChartHop](https://www.charthop.com/)**  
  People analytics and headcount planning platform that serves as a single source of truth for open roles, approved headcount, and compensation; Plaid used ChartHop to replace scattered hiring manager spreadsheets and enable asynchronous collaboration between Finance, HR, and recruiting .

- **[One Model](https://www.onemodel.co/)**  
  People Data Cloud platform with pre-built insight packs, configurable data mesh, AI predictive modeling (One AI), and a natural-language assistant; Enterprise tier includes an MCP Server for querying One Model from Claude, Copilot, and ChatGPT .

- **[Crunchr](https://www.crunchr.com/)**  
  People analytics platform built under European data protection requirements, with 400+ pre-built metric definitions, field-level access control, unlimited users at every tier, and traceable provenance for every number reaching board meetings .

- **[Culture Amp](https://www.cultureamp.com/)**  
  Employee experience platform combining engagement surveys, performance management, and AI-powered insights; backed by 1.6 billion answered questions and People Science methodology; acquired Orgnostic in March 2024 to deepen its analytics capabilities .

- **[Orgnostic (Culture Amp)](https://www.cultureamp.com/)**  
  People analytics platform acquired by Culture Amp in 2024; specialized in consolidating scattered HR data, generating predictive insights, and facilitating data storytelling for HR leaders .

- **[Workday Prism Analytics](https://www.workday.com/)**  
  Data hub within Workday that blends Workday people data with high-volume external data (contingent labor, time tracking, surveys, legacy systems) for extended ecosystem insights and historical trend analysis; publishes results as Prism data sources for Workday reports and Discovery Boards .

- **[Lattice Analytics](https://lattice.com/)**  
  People management platform with a Charts analytics module covering adoption, departures, new hires, sentiment, review ratings, compa-ratio, engagement survey results, and eNPS; supports filtering, breakdowns, pivot tables, and CSV/PNG export .

- **[Peakon (Workday)](https://www.workday.com/)**  
  Employee voice platform with 18 engagement drivers and sub-drivers (accomplishment, autonomy, collaboration, growth, management support, reward, workload, etc.); Illuminate AI capabilities add generative comment summaries and on-demand analysis by department or location .

## Open-Source GitHub Projects

- **[Farik](https://github.com/SamoTech/Farik)**  
  Modern open-source HRMS (MIT) with people directory, recruitment pipeline, attendance and leave, helpdesk ticketing, and live dashboard analytics; Pro tier adds payroll, attrition prediction, burnout heatmaps, and 90-day flight risk forecasting; deployable on Vercel in minutes .

- **[People Analytics Dashboard (MohammedSaihan)](https://github.com/MohammedSaihan/People-Analytics-Dashboard-Workforce-Intelligence-for-Leadership)**  
  End-to-end HR analytics project using MySQL, Python/Pandas, Power BI, and DAX; covers executive workforce overview, attrition risk analysis (by age, salary band, overtime, satisfaction), compensation and performance trends, and workforce planning .

- **[Talent Insights Platform](https://github.com/dipeshrayg/2026-06-17-talent-insights-platform)**  
  Single-page workforce analytics and forecasting dashboard built with HTML, CSS, JavaScript, and Chart.js; includes department filtering, a staffing-level slider (50%–200%) that dynamically updates forecast charts, and client-side routing .

- **[kasl-server](https://github.com/lacodda/kasl-server)**  
  Self-hosted team server (MIT) that collects work-time data from employee agents and generates manager dashboards, personal pages, heatmaps, timesheets, and overtime calculations; includes privacy levels enforced at ingest, Prometheus metrics, and PostgreSQL backend; ships as a single binary with Docker Compose .

- **[HRPulsar](https://github.com/hrpulsar)**  
  Open-source (AGPLv3) HR community core with competency frameworks, 360 assessments, development plans, position structure, and analytics; AI recruiting pipeline parses resumes and scores interviews against competency models with traceable scoring—every score points back to the transcript line it came from .

### Additional Strong Open-Source Options

- **Frappe Insights** — Open-source BI tool that ships with ready-made dashboards for Frappe HR and ERPNext, covering payroll, attendance, and employee analytics; integrates directly into the Frappe desk .
- **Frappe HR Employee Analytics** — Built-in report showing active employee distribution across branches, grades, departments, designations, and employment types with donut charts .
- **People Analytics Jupyter Notebooks** — Community projects on GitHub topics `people-analytics` and `hr-analytics` covering attrition prediction, turnover modeling, and HR SQL analysis; typically small-scale and educational rather than production platforms .

**Frameworks for building custom systems**: Combine **Farik** for an HRMS foundation with built-in analytics dashboards, **kasl-server** for work-time and productivity analytics with privacy controls, **Frappe Insights** for BI dashboards on top of Frappe HR data, and **People Analytics Dashboard** patterns (SQL + Pandas + BI tool) for custom attrition and compensation analysis. For AI-assisted scoring with auditability, **HRPulsar** demonstrates traceable competency-based assessment.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workforce analytics tools handle highly sensitive employee data; self-hosted solutions require proper access controls, anonymization thresholds, and compliance with local privacy regulations (GDPR, CCPA, etc.).
- Open-source HR analytics projects vary significantly in maturity: **Farik** is a functional HRMS with analytics, while many GitHub `people-analytics` repositories are educational notebooks or single-purpose dashboards rather than production platforms .
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment.
- This list does not constitute HR, legal, or financial advice; evaluate tools against your organization's specific regulatory and operational requirements.

---

**Made for HR analysts, people-ops teams, finance partners, and developers building transparent, self-hostable workforce analytics systems.**  
Let's make workforce and IT analytics more open, auditable, and accessible.
