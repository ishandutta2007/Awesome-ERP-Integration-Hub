<p align="center">
  <img src="assets/banner.svg" alt="Awesome ERP Integration Hub Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-ERP-Integration-Hub?style=flat-square&color=gold" alt="GitHub_Stars" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome ERP Integration Hub

> **Curated Directory of Top ERP Integration Platforms, Unified Commerce & Finance APIs, iPaaS Workflow Automation, B2B/EDI Gateways, ELT Data Replication & Change Data Capture (CDC)**  
> *Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **ERP Integration Hubs**. These integration platforms, unified APIs, and connector engines bridge core ERPs and accounting systems (**SAP, Oracle NetSuite, Microsoft Dynamics 365, Sage, QuickBooks, Xero, Odoo, ERPNext**) with e-commerce storefronts, CRMs, banks, warehouse management systems (WMS), and cloud data warehouses—automating **order-to-cash (O2C)**, **procure-to-pay (P2P)**, **inventory sync**, **general ledger journal posting**, and **B2B/EDI compliance**.

Whether you are an **ERP architect**, **FinTech/commerce engineer**, **integration developer**, or **IT operations lead**, this list helps you compare commercial iPaaS/unified APIs by pricing, free-tier limits, and company scale alongside self-hostable open-source alternatives ranked by GitHub community adoption.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The broader **ERP System Integration & Consulting market** is valued at approximately **$75.0 Billion** (expanding at an **8.9%–9.5% CAGR**), while the dedicated global **iPaaS (Integration Platform as a Service) market** is valued at **$7.25B–$8.5B+** and growing rapidly at a **22%–31.5% CAGR** driven by cloud ERP migrations, e-invoicing mandates, and AI-assisted workflows.
- **Market Concentration:** The sector exhibits a **hybrid structure**—**concentrated at the top enterprise tier** (anchored by hyperscalers and mega-vendors like Salesforce/MuleSoft, Microsoft Azure, SAP, and Oracle) and **moderately to highly fragmented in the mid-market and specialized tiers**, where 140+ iPaaS, unified API, and boutique vertical integration providers compete on connector depth, developer experience, and pricing.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company valuation / revenue.*

| Product | Description | Valuation / Revenue | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Sage Integrations (Sage Intacct & Sage X3 Marketplace)](https://sage.com)** | Native cloud ERP integration ecosystem connecting Sage accounting and ERP suites with Salesforce, Shopify, Stripe, banks, payroll, and AP automation platforms via certified REST/XML APIs. | ~$13.4B market cap / ~$3.7B annual revenue | Intacct: ~$10,000–$12,000/year (single user, core financials); X3: ~$100–$500/user/mo (~$25,000/year for 5-user bundle) | No self-service free tier or free trial; guided demo / scoped proof-of-concept via sales or partner |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity platform bridging SAP, Oracle, NetSuite, Salesforce, and legacy mainframes via reusable Anypoint Connectors and DataWeave payload transformations. | $6.5B acquisition valuation / ~$296M revenue (at acquisition) | $2,000/mo (billed annually) | 30-day free trial (no credit card required; sandbox access to core design, API management, and integration tools) |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service (iPaaS) uniting 1,200+ ERP, CRM, HRIS, and database connectors with event-driven recipes, RBAC governance, and automated order-to-cash workflows. | $5.7B valuation / ~$150M–$188M ARR | Pro: $75/mo (2,500 credits/mo, up to 3 builders) | Free tier: $0 with a one-time grant of 50,000 credits (no credit card required); custom enterprise trial via sales |
| **[Zapier Enterprise](https://zapier.com)** | No-code workflow automation platform connecting 7,000+ cloud business, accounting, and CRM apps with SAML SSO, admin governance, and automated multi-step Zaps. | $5.0B valuation / $310M+ ARR | Professional: $19.99/mo billed annually ($29.99/mo monthly, 750 tasks/mo); Team: $69/mo annually (2,000 tasks/mo) | Free Forever: $0/mo, 100 tasks/mo, 2-step Zaps only, 15-minute polling, core apps only, 1 user |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and ERP integration hub combining low-code visual pipelines, Master Data Hub synchronization, B2B/EDI trading partner management, and hybrid runtime Atoms. | ~$3.0B–$4.0B valuation / $500M+ ARR | Pay-As-You-Go: $99/mo + ~$0.05 per Boomi Message | 30-day free trial ($0, full access to core integration, low-code tools, data mapping, and basic API management) |
| **[Celigo](https://celigo.com)** | iPaaS platform renowned for pre-built ERP, e-commerce, and CRM Integration Apps (NetSuite, SAP, Microsoft Dynamics, Shopify, Amazon, Salesforce) with visual flow builders and automated error handling. | ~$1.1B–$1.6B valuation / ~$170M–$194M ARR | Standard Edition: ~$14,000–$15,000/year (median entry contract) | 30-day unlimited free trial; transitions to Free Forever tier limited to 2 endpoints and 1 active integration flow |
| **[Codat](https://codat.io)** | Universal business data API connecting fintechs and enterprises to 30+ accounting, ERP, banking, and commerce platforms (QuickBooks, Xero, NetSuite, Sage, Dynamics) through one normalized data model. | $825M valuation / ~$18M–$19M (£14M–£14.7M) revenue | ~$30/mo entry developer packages (production scale requires annual platform fee + active linked accounts) | Permanent free developer sandbox (test companies & mock data, no credit card); no time-bound production free trial |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable AI and universal iPaaS automation platform empowering enterprise teams to build multi-step ERP API integrations, AI agent workflows, and embedded customer connectors. | $600M+ valuation / ~$30M–$70M ARR | Tray Pro: $500/mo (3 workspaces, $100/mo usage included) | Tray Free: $0/mo (no time limit, 1 workspace, one-time $100 starter credit, unlimited builders/users) |
| **[Merge](https://merge.dev)** | Unified API platform offering single-integration normalization across Accounting/ERP, CRM, HRIS, and Ticketing software with built-in field mapping, webhooks, and observability logs. | ~$134M–$300M est. valuation / $14M+ ARR | Launch: $650/mo (up to 10 production Linked Accounts; $65/mo per additional account) | Free Forever (Launch): $0/mo for up to 3 production Linked Accounts |
| **[Rutter](https://rutter.com)** | Unified Commerce and Accounting API providing normalized read/write endpoints across e-commerce storefronts (Shopify, WooCommerce, Amazon) and ERPs/accounting platforms. | $27M Series A / ~$2M+ est. revenue | Custom quote (annual contracts typically start in mid-five figures) | 30-day free Starter/Sandbox trial (core APIs & sandbox data; enterprise ERPs like NetSuite/Sage Intacct excluded) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub_Stars_Count.*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Flagship self-hostable workflow and iPaaS automation hub uniting 400+ SaaS/ERP/database nodes, webhook triggers, custom JavaScript/Python code steps, and AI agents for order-to-cash and invoice syncs.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Leading open-source ERP suite offering comprehensive XML-RPC, JSON-RPC, and webhook APIs across Accounting, Inventory, Manufacturing, CRM, and e-commerce.

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Modular open-source payment orchestration switch written in Rust providing unified payment gateway APIs, settlement reports, and automated ERP accounts-receivable reconciliation.

- **[Kong Gateway (`Kong/kong`)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  High-performance cloud-native API gateway enforcing OAuth2/JWT authentication, mTLS, rate limiting, and protocol transcoding in front of enterprise ERP endpoints.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Flagship open-source enterprise ERP suite built on Frappe offering rich REST, RPC, and webhook APIs across Accounting, Inventory, Manufacturing, CRM, and HR.

- **[Actual Budget (`actualbudget/actual`)](https://github.com/actualbudget/actual)** [![GitHub_Stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white)](https://github.com/actualbudget/actual/stargazers)  
  Open-source local-first financial synchronization engine and bank-feed adapter supporting PSD2/Open Banking statements and OFX/CAMT.053 imports.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Modern open-source event-driven orchestration platform coordinating scheduled ERP batch jobs, Python/TypeScript/SQL sync scripts, and webhook workflows.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  TypeScript-first open-source Workato, Celigo, and Zapier alternative featuring an extensible npm-based "Pieces" connector framework, human-in-the-loop approvals, and Docker deployment.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Mission-critical open-source durable execution engine guaranteeing idempotent, fault-tolerant multi-system order-to-cash sagas, compensation rollbacks, and retries across ERP and payment APIs.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data integration platform offering 350+ connectors (NetSuite, SAP, Salesforce, Stripe, QuickBooks, Shopify, Postgres) plus a no-code Connector Builder for custom ERP APIs.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Developer-first open-source workflow engine turning Python, TypeScript, Go, and SQL scripts into auto-generated UIs, webhooks, and scheduled ERP sync pipelines.

- **[Apache APISIX (`apache/apisix`)](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time, high-performance open-source API gateway for traffic routing, SOAP-to-REST transcoding, and security enforcement in front of ERP services.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Open-source background jobs and long-running workflow platform built for TypeScript developers orchestrating reliable ERP webhooks and API syncs.

- **[Automatisch (`automatisch/automatisch`)](https://github.com/automatisch/automatisch)** [![GitHub_Stars](https://img.shields.io/github/stars/automatisch/automatisch?style=social&color=white)](https://github.com/automatisch/automatisch/stargazers)  
  Open-source, self-hosted Zapier and Tray alternative built with Node.js enabling businesses to automate repetitive workflows between cloud apps while maintaining full data sovereignty.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Standard open-source distributed Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, Oracle, and SQL Server ERP backends into Kafka or data lakes.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed, next-generation data integration tool for batch and streaming CDC synchronization across enterprise ERP databases and cloud warehouses.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Ultra-fast, single-binary open-source stream processor and integration hub written in Go with stateless Bloblang mappings and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Industry-standard open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components including SAP JCo/NetWeaver, Salesforce, JMS, Kafka, JDBC, REST, and AS4/FTP.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Comprehensive open-source visual dataflow automation platform built for enterprise routing, schema conversion, backpressure control, and full data provenance across ERP flat-file SFTP, JDBC, and REST endpoints.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight open-source Python ELT library with automatic schema evolution and incremental state checkpoints for loading ERP and accounting APIs into data warehouses.

- **[Inngest (`inngest/inngest`)](https://github.com/inngest/inngest)** [![GitHub_Stars](https://img.shields.io/github/stars/inngest/inngest?style=social&color=white)](https://github.com/inngest/inngest/stargazers)  
  Event-driven durable workflow engine with built-in queues, retries, and step functions for reliable multi-step ERP and commerce integrations.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** [![GitHub_Stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  Open-source federated API integration gateway unifying legacy SOAP/WSDL ERP endpoints, REST/OpenAPI services, gRPC, and SQL databases behind a single normalized GraphQL schema.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source DataOps CLI orchestrating 600+ Singer extractors/loaders with version-controlled pipelines for ERP reporting and analytics.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Modern, metadata-driven open-source visual ETL and data orchestration platform (successor to Pentaho Kettle) widely used for legacy ERP migrations, JDBC/XML/CSV mapping, and warehouse loading.

- **[Smooks (`smooks/smooks`)](https://github.com/smooks/smooks)** [![GitHub_Stars](https://img.shields.io/github/stars/smooks/smooks?style=social&color=white)](https://github.com/smooks/smooks/stargazers)  
  Extensible Java framework for building applications that process and transform structured data (EDI, XML, CSV, JSON) into ERP-ready formats.

- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com/wso2/micro-integrator)** [![GitHub_Stars](https://img.shields.io/github/stars/wso2/micro-integrator?style=social&color=white)](https://github.com/wso2/micro-integrator/stargazers)  
  Cloud-native, open-source Enterprise Service Bus (ESB) runtime featuring visual VS Code sequence design, XML/JSON/SOAP mediation, and enterprise ERP/B2B gateway adapters.

- **[Bots EDI (`bots-edi/bots`)](https://github.com/bots-edi/bots)** [![GitHub_Stars](https://img.shields.io/github/stars/bots-edi/bots?style=social&color=white)](https://github.com/bots-edi/bots/stargazers)  
  Open-source B2B Electronic Data Interchange (EDI) translator supporting EDIFACT, ANSI X12, Tradacoms, and XML for automated ERP purchase orders and ASNs.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ERP-Integration-Hub&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ERP-Integration-Hub&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome ERP Integration Hub**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new integrations or pricing updates
- 📢 **Sharing** it with your engineering, FinTech, or ERP architecture team
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

Pricing, valuations, and Stars_Counts are gathered from public sources and vendor documentation as of December 2026 and are subject to change. Always verify current terms directly with the respective vendor or repository.
