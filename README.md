# 🤖 n8n Automation Workflows (HelloFresh DACH Marketing)

[![Platform](https://img.shields.io/badge/Automation-n8n-EA4B71?logo=n8n)](https://n8n.io/)
[![Domain](https://img.shields.io/badge/Domain-Marketing%20%26%20B2B%20Operations-blue)](https://github.com/notoriousclay/n8n-automation-workflows)
[![Observability](https://img.shields.io/badge/Observability-Centralized%20Error%20Logger-success)](manuals/error-logger.md)

Consolidated collection of production **n8n automation workflows** built for **HelloFresh's DACH Marketing Team**—covering influencer attribution, offline/B2B redemptions, campaign kickoff orchestration, ticket cost automation, partner onboarding, and centralized error logging.

---

## 📚 Workflow Catalog

All manuals are available as browser-readable **Markdown** in [`manuals/`](manuals/) (with original `.docx` files preserved in the repository root).

| # | Workflow Name | Category | Manual (Markdown) |
| :---: | :--- | :--- | :--- |
| **1** | **DACH B2B Redemption Data – ACT & REA** | B2B & Partnerships | [b2b-redemption-act-and-rea.md](manuals/b2b-redemption-act-and-rea.md) |
| **2** | **DACH B2B Redemption Data – Existing Customers** | B2B & Partnerships | [b2b-redemption-existing-customers.md](manuals/b2b-redemption-existing-customers.md) |
| **3** | **GMO CMC Ticket Cost Automation v1.1** | Operations & Finance | [cmc-ticket-cost-automation.md](manuals/cmc-ticket-cost-automation.md) |
| **4** | **GwP Campaign Kickoff Automation** | Campaign Operations | [gwp-campaign-kickoff-user.md](manuals/gwp-campaign-kickoff-user.md) |
| **5** | **DACH Influencer Daily Conversions – IG** | Influencer Attribution | [ig-daily-conversions.md](manuals/ig-daily-conversions.md) |
| **6** | **DACH Influencer Daily Freebie Status – IG** | Influencer Attribution | [ig-daily-freebie-status.md](manuals/ig-daily-freebie-status.md) |
| **7** | **DACH Influencers Daily Conversions – YT** | Influencer Attribution | [yt-daily-conversions.md](manuals/yt-daily-conversions.md) |
| **8** | **DACH Offline Daily Conversions – Referral** | Offline Attribution | [referral-daily-conversions.md](manuals/referral-daily-conversions.md) |
| **9** | **DACH Retail Media Sampling Partner Onboarding** | Partner Operations | [sampling-partner-onboarding.md](manuals/sampling-partner-onboarding.md) |
| **10** | **Error Logger (Centralized Observability)** | Reliability & Monitoring | [error-logger.md](manuals/error-logger.md) |

---

## 🛡️ Centralized Error Logger Pattern

To ensure production reliability across all scheduled and webhook-driven workflows, every automation routes runtime failures through the dedicated **[Error Logger](manuals/error-logger.md)** workflow:
- Captures failed workflow name, execution ID, error node, and timestamp.
- Logs structured failure records for auditability and rapid triage.
- Dispatches immediate alerts so broken syncs or API changes are caught before downstream reporting is impacted.

---

*Maintained by Clarence Amoranto ([@notoriousclay](https://github.com/notoriousclay)).*
