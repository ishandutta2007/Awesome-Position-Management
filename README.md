# Awesome-Position-Management

# Top Position Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Position-Based Budgeting, Headcount Control & Self-Hosted HRMS Foundations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Position Management**. These tools model the workforce as **funded seats** rather than just people—every approved role is a position that exists independently of its incumbent, with its own budget, approvals, and reporting line. When someone leaves, the position remains, and the replacement inherits its attributes.

**Examples** include Workday HCM, Oracle Fusion Cloud HCM, SAP SuccessFactors, UKG Pro, Paylocity, Dayforce, Paycor, Rippling, ChartHop, Nakisa, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where **open-source coverage is indirect and incomplete**. No open-source project ships true position management as a first-class feature. The closest options are **general-purpose HRMS platforms** that model employee records, org structures, and sometimes headcount planning—**Horilla HR**, **Frappe HR**, **OrangeHRM**, and **Ever Gauzy**—but none provide the **position-as-funded-seat** abstraction that Workday and Oracle HCM use for strict budget control. **Headcount** (AGPL-3.0) is the only project explicitly named for headcount management, but it is a minimalist directory system, not a position-budgeting engine. Organizations needing position-level budget governance will not find an open-source replacement.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Workday HCM](https://www.workday.com/)**  
  The benchmark for **true position management**—Finance controls headcount at the position level; every approved role is a seat; no seat means no hire . Operates a **FedRAMP-authorized Government Cloud**, making it the strongest fit for large agencies and higher education where budgets fund positions rather than people . Total cost and multi-year implementation put it out of reach for smaller municipalities . **Best for**: large, complex, multinational organizations and public-sector agencies needing strict budget governance per role.

- **[Oracle Fusion Cloud HCM](https://www.oracle.com/)**  
  Deep state and local footprint with strong payroll and absence rules. **Positions are the recommended model** for industries with high turnover (retail, healthcare) where roles must survive multiple incumbents and detailed approval rules govern budgeting . Positions exist independently of the person—when a manager leaves, direct reports continue reporting to the empty position until a replacement is assigned . **Pricing**: Fusion HCM Base Cloud Service at **$15 per hosted employee per month** with a **500-hosted-employee minimum**; optional services are separate; standard term is three years . **Best for**: Oracle-centric enterprises and public-sector agencies needing position-based budgeting with payroll integration.

- **[SAP SuccessFactors](https://www.sap.com/)**  
  Enterprise HCM covering Employee Central, recruiting, onboarding, learning, performance, compensation, and analytics. Position management is available within the suite, with module and partner-dependent pricing. **U.S. Employee Central pricing** displayed at **$6.30 per user per month** with one-to-five-year contract durations; SAP requires implementation by a certified partner . **Best for**: global organizations, especially existing SAP customers needing multinational process coherence.

- **[UKG Pro](https://www.ukg.com/)**  
  Strong **time, attendance, and union-rule handling**; position management is listed as a capability in HRIS comparison matrices . Frequent choice for agencies with complex shift and collective-bargaining requirements; buyers cite heavier configuration effort for advanced scheduling . **Best for**: hourly, frontline, unionized, and schedule-driven workforces.

- **[Paylocity](https://www.paylocity.com/)**  
  Full HCM suite with payroll, time, and talent management. **Position management is not listed** in HRIS comparison matrices—Paylocity scores "N" for Position Management . Headcount planning is available within its finance modules . **Best for**: mid-market employers wanting a broad HCM suite; verify position-level budgeting requirements before committing.

- **[Dayforce](https://www.dayforce.com/)**  
  HCM with workforce management as one of its six named pillars; scheduling and labor forecasting sit on the record that calculates pay. **Position management is listed as a capability** in HRIS comparison matrices . Sells by employee band (100–1,000, 1,000–12,000, 12,000+); no public pricing page . **Best for**: hourly and shift workforces at scale where scheduling drives labor cost.

- **[Paycor](https://www.paycor.com/)**  
  Mid-market HCM with unlimited payroll runs. **Position management is not listed** in HRIS comparison matrices—Paycor scores "N" for Position Management . **Best for**: mid-market employers wanting unlimited payroll runs; verify position-management needs separately.

- **[Rippling](https://www.rippling.com/)**  
  Unified HR, IT, and finance platform. **Position management is not listed** in HRIS comparison matrices—Rippling scores "N" for Position Management . However, headcount planning is available within its finance modules . **Best for**: organizations wanting HR, IT, and spend on one record; position-level budget control may require workarounds.

- **[ChartHop](https://www.charthop.com/)**  
  **Headcount planning on a live org model**—HR and Finance share one plan that changes together rather than in two files. Scenario modeling on a live org model; plans can be created from chat prompts; includes org charts and compensation review cycles . **Ranked #1** in a 2026 workforce planning software comparison for HR-and-Finance shared headcount planning . **Caveat**: the planning module is one part of a wider people platform—buyers who only want a forecast pay for org charts and review cycles too . **Best for**: HR and Finance teams wanting shared headcount planning on a live organizational model.

- **[Nakisa](https://www.nakisa.com/)**  
  Workforce planning portfolio with Org Chart, Org Design, and Workforce Planning suites. Leans on an HR source system for data; lists PDF, PowerPoint, and PNG exports for charts . **Best for**: organizations needing organizational design and workforce planning alongside position management.

## Open-Source GitHub Projects

- **[Horilla HR](https://github.com/horilla/horilla-hr)**  
  Open-source HRMS (LGPL-2.1) covering recruitment, onboarding, employee records, attendance, leave, payroll, performance, assets, and helpdesk. **Models employee records and org charts**—but **no dedicated position-management abstraction**. Positions would be represented as employee records or custom fields, not as funded seats independent of incumbents. **Cost**: ~$10–15/month on Railway for any number of employees, versus BambooHR's ~$10/employee/month . **Best for**: SMBs wanting a complete HRMS foundation; position-level budgeting requires custom development.

- **[Frappe HR](https://github.com/frappe/hrms)**  
  Open-source HR and payroll platform (GPL-3.0) with employee lifecycle, attendance, leave, expense claims, performance, and payroll. **No position-management feature** surfaced in search results—models employees, not funded seats. **Best for**: organizations in the Frappe/ERPNext ecosystem wanting integrated HR/payroll with accounting.

- **[OrangeHRM](https://github.com/orangehrm/orangehrm)**  
  Battle-tested open-source HR platform (GPL-2.0) covering employee records, time tracking, leave administration, and reporting. **No position-management abstraction** surfaced—employee-centric data model. **Best for**: organizations wanting a proven, globally recognized open-source HR foundation.

- **[Ever Gauzy](https://github.com/ever-co/ever-gauzy)**  
  Full-spectrum business management platform (AGPL-3.0) unifying HR, ATS, employee contracts, time tracking, and project budgeting. **No dedicated position-management feature**—broader business management rather than position-budget governance. **Best for**: organizations wanting HR embedded in a broader ERP/CRM/HRM platform.

- **[Headcount](https://github.com/)**  
  Modern, minimalist **headcount and employee directory system** (AGPL-3.0, JavaScript/Node.js/React) with self-service profiles, department org charts, and PTO management . **Closest open-source project named for headcount management**—but minimalist directory, not position-budgeting engine. **Best for**: small teams wanting a lightweight headcount directory; not a position-management platform.

- **[Wukong HRM](https://github.com/)**  
  Enterprise-grade HR suite (Apache-2.0 / Commercial Dual, Java/Spring Boot/Vue.js) featuring complete hiring lifecycle, candidate management, onboarding workflows, KPI reviews, and compensation. **No position-management feature** surfaced. **Best for**: enterprises needing a Java-based HR suite with dual licensing.

### Additional Strong Open-Source Options

- **iBizEHR** — Modular, model-driven HR platform (MIT, Java/Spring Boot/Vue.js) for enterprises needing 100% MIT-licensed code for local data sovereignty. **No position-management feature** surfaced.
- **MintHCM** — "CRM reinvented for HR" (AGPL-3.0, PHP/SuiteCRM/ElasticSearch) focusing on talent skills inventory, employee relationship tracking, recruitment, and onboarding. **No position-management feature** surfaced.
- **Sentrifugo** — Feature-rich HRMS (GPL-3.0, PHP/Zend/MySQL) with appraisal management, background checks, exit interviews, time off, and leave policies. **No position-management feature** surfaced.

**Frameworks for building custom systems**: There is **no open-source position-management platform**. The closest starting points are **Horilla HR** (complete HRMS foundation) or **Frappe HR** (integrated with ERPNext accounting), but both model employees rather than funded seats. Building position management would require adding: a position entity independent of employee records, budget-per-position tracking, approval workflows for position creation/reclassification, and inheritance of attributes from position to hire. **Headcount** demonstrates the minimalist directory pattern but lacks budget governance. None of these match Workday's "no seat, no hire" enforcement or Oracle's position-survives-incumbent model.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Position management is not the same as headcount planning**: Position management tracks **individual funded seats** with budget control per role—no seat, no hire . Headcount planning controls **the number of workers allowed** without individual position records—more flexible, less admin overhead . ChartHop and Nakisa are **workforce planning tools** (headcount forecasting, scenario modeling), not position-management engines . Verify which model your budget governance requires.
- **Public-sector HCM buying weights position management heavily**: Government budgets fund positions rather than people, so the system must track vacant and funded positions against appropriations . Workday (FedRAMP Government Cloud) and Oracle Fusion Cloud HCM are the strongest fits; platforms without true position management force manual workarounds that break audit and budgeting .
- **Open-source HRMS platforms model employees, not positions**: Horilla, Frappe HR, OrangeHRM, and Ever Gauzy provide employee records, org charts, and sometimes headcount directories—but **no position-as-funded-seat abstraction**. Building position management requires custom development.
- **SaaS capability varies significantly**: Workday, Oracle, SAP, UKG, and Dayforce list position management as a capability; Paylocity, Paycor, and Rippling do **not** . Verify before assuming a suite includes position-level budget control.

---

**Made for HR leaders, finance partners, and public-sector administrators evaluating position-based workforce governance.**  
Let's be honest about the gap between enterprise position management and open-source HRMS foundations.
