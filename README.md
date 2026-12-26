# Awesome-ERP-Integration-Hub

## Top ERP Integration Hub Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on ERP & Accounting Connectors, Unified Commerce/Finance APIs, iPaaS Workflow Automation, B2B/EDI Gateways, ELT Data Replication & Change Data Capture (CDC)*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **ERP Integration Hubs**. These integration platforms, unified APIs, and connector engines bridge core ERPs and accounting systems (SAP, Oracle NetSuite, Microsoft Dynamics 365, Sage, QuickBooks, Xero, Odoo, ERPNext) with e-commerce storefronts, CRMs, banks, warehouse systems, and cloud data warehouses—automating order-to-cash, procure-to-pay, inventory sync, general ledger journal posting, and EDI compliance.



**Examples** include Sage Integrations (Sage Intacct & X3 Marketplace), Workato, Boomi Enterprise Platform, Celigo, Tray.ai (Tray.io), MuleSoft Anypoint Platform, Zapier Enterprise, Codat, Rutter, and Merge (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, iPaaS & low-code ERP workflow automation engines (n8n, Activepieces, Kestra, Windmill, Automatisch), enterprise ESBs & SAP/EDI adapters (Apache Camel, WSO2 Micro Integrator, Apache NiFi, Bots EDI, Smooks), ELT & database CDC sync engines (Airbyte, dlt, Meltano, Debezium, Apache SeaTunnel), and open-source ERPs with rich REST/GraphQL APIs (ERPNext, Odoo, iDempiere) — ideal for ERP architects, FinTech/commerce engineers, integration developers, and IT operations teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Sage Integrations (Sage Intacct & Sage X3 Marketplace)](https://sage.com)** | Native cloud ERP integration ecosystem connecting Sage accounting and ERP suites with Salesforce, Shopify, Stripe, banks, payroll, and AP automation platforms via certified REST/XML APIs. | Intacct: ~$10,000–$12,000/year (single user, core financials); X3: ~$100–$500/user/mo (~$25,000/year for 5-user bundle) | No self-service free tier or free trial; guided demo / scoped proof-of-concept via sales or partner |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service (iPaaS) uniting 1,200+ ERP, CRM, HRIS, and database connectors with event-driven recipes, RBAC governance, and automated order-to-cash workflows. | Pro: $75/mo (2,500 credits/mo, up to 3 builders) | Free tier: $0 with a one-time grant of 50,000 credits (no credit card required); custom enterprise trial via sales |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and ERP integration hub combining low-code visual pipelines, Master Data Hub synchronization, B2B/EDI trading partner management, and hybrid runtime Atoms. | Pay-As-You-Go: $99/mo + ~$0.05 per Boomi Message | 30-day free trial ($0, full access to core integration, low-code tools, data mapping, and basic API management) |
| **[Celigo](https://celigo.com)** | iPaaS platform renowned for pre-built ERP, e-commerce, and CRM Integration Apps (NetSuite, SAP, Microsoft Dynamics, Shopify, Amazon, Salesforce) with visual flow builders and automated error handling. | Standard Edition: ~$14,000–$15,000/year (median entry contract) | 30-day unlimited free trial; transitions to Free Forever tier limited to 2 endpoints and 1 active integration flow |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable AI and universal iPaaS automation platform empowering enterprise teams to build multi-step ERP API integrations, AI agent workflows, and embedded customer connectors. | Tray Pro: $500/mo (3 workspaces, $100/mo usage included) | Tray Free: $0/mo (no time limit, 1 workspace, one-time $100 starter credit, unlimited builders/users) |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity platform bridging SAP, Oracle, NetSuite, Salesforce, and legacy mainframes via reusable Anypoint Connectors and DataWeave payload transformations. | $2,000/mo (billed annually) | 30-day free trial (no credit card required; sandbox access to core design, API management, and integration tools) |
| **[Zapier Enterprise](https://zapier.com)** | No-code workflow automation platform connecting 7,000+ cloud business, accounting, and CRM apps with SAML SSO, admin governance, and automated multi-step Zaps. | Professional: $19.99/mo billed annually ($29.99/mo monthly, 750 tasks/mo); Team: $69/mo annually (2,000 tasks/mo) | Free Forever: $0/mo, 100 tasks/mo, 2-step Zaps only, 15-minute polling, core apps only, 1 user |
| **[Codat](https://codat.io)** | Universal business data API connecting fintechs and enterprises to 30+ accounting, ERP, banking, and commerce platforms (QuickBooks, Xero, NetSuite, Sage, Dynamics) through one normalized data model. | ~$30/mo entry developer packages (production scale requires annual platform fee + active linked accounts) | Permanent free developer sandbox (test companies & mock data, no credit card); no time-bound production free trial |
| **[Rutter](https://rutter.com)** | Unified Commerce and Accounting API providing normalized read/write endpoints across e-commerce storefronts (Shopify, WooCommerce, Amazon) and ERPs/accounting platforms. | Custom quote (annual contracts typically start in mid-five figures) | 30-day free Starter/Sandbox trial (core APIs & sandbox data; enterprise ERPs like NetSuite/Sage Intacct excluded) |
| **[Merge](https://merge.dev)** | Unified API platform offering single-integration normalization across Accounting/ERP, CRM, HRIS, and Ticketing software with built-in field mapping, webhooks, and observability logs. | Launch: $650/mo (up to 10 production Linked Accounts; $65/mo per additional account) | Free Forever (Launch): $0/mo for up to 3 production Linked Accounts |



## Open-Source GitHub Projects



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Flagship self-hostable workflow and iPaaS automation hub uniting 400+ SaaS/ERP/database nodes, webhook triggers, custom JavaScript/Python code steps, and AI agents for order-to-cash and invoice syncs.



- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Modern, TypeScript-first open-source Workato, Celigo, and Zapier alternative featuring an extensible npm-based "Pieces" connector framework, human-in-the-loop approvals, and self-hosted Docker deployment.



- **[Apache Camel (`apache/camel`)](https://github.com)**  

  Industry-standard open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components including SAP JCo/NetWeaver, Salesforce, JMS, Kafka, JDBC, REST, and AS4/FTP.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Leading open-source ELT data integration platform offering 350+ connectors (NetSuite, SAP, Salesforce, Stripe, QuickBooks, Shopify, Postgres) plus a no-code Connector Builder for custom ERP APIs.



- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com)**  

  Cloud-native, open-source Enterprise Service Bus (ESB) runtime featuring visual VS Code sequence design, XML/JSON/SOAP mediation, and enterprise ERP/B2B gateway adapters.



- **[Apache NiFi (`apache/nifi`)](https://github.com)**  

  Comprehensive open-source visual dataflow automation platform built for enterprise routing, schema conversion, backpressure control, and full data provenance across ERP flat-file SFTP, JDBC, and REST endpoints.



- **[Kestra (`kestra-io/kestra`) & Windmill (`windmill-labs/windmill`)](https://github.com)**  

  Modern open-source event-driven orchestration and developer automation platforms coordinating scheduled ERP batch jobs, Python/TypeScript/SQL sync scripts, and webhook workflows.



- **[Automatisch (`automatisch/automatisch`)](https://github.com)**  

  Open-source, self-hosted Zapier and Tray alternative built with Node.js enabling businesses to automate repetitive workflows between cloud apps while maintaining full data sovereignty.



- **[dlt (`dlt-hub/dlt`) & Meltano (`meltano/meltano`)](https://github.com)**  

  Lightweight open-source Python ELT library and DataOps CLI orchestrating 600+ Singer extractors/loaders with automatic schema evolution and incremental state checkpoints for ERP reporting.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Standard open-source distributed Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, Oracle, and SQL Server ERP backends into Kafka or data lakes.



- **[Redpanda Connect (formerly Benthos `redpanda-data/connect`)](https://github.com)**  

  Ultra-fast, single-binary open-source stream processor and integration hub written in Go with stateless Bloblang mappings and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.



- **[Apache Hop (`apache/hop`)](https://github.com)**  

  Modern, metadata-driven open-source visual ETL and data orchestration platform (successor to Pentaho Kettle) widely used for legacy ERP migrations, JDBC/XML/CSV mapping, and warehouse loading.



- **[Bots EDI (`bots-edi/bots`) & Smooks (`smooks/smooks`)](https://github.com)**  

  Open-source B2B Electronic Data Interchange (EDI) and structured message transformation engines supporting EDIFACT, ANSI X12, Tradacoms, and XML for automated ERP purchase orders and ASNs.



- **[Temporal (`temporalio/temporal`)](https://github.com)**  

  Mission-critical open-source durable execution engine guaranteeing idempotent, fault-tolerant multi-system order-to-cash sagas, compensation rollbacks, and retries across ERP and payment APIs.



- **[GraphQL Mesh (The Guild `ardatan/graphql-mesh`)](https://github.com)**  

  Open-source federated API integration gateway unifying legacy SOAP/WSDL ERP endpoints, REST/OpenAPI services, gRPC, and SQL databases behind a single normalized GraphQL schema.



- **[Apache APISIX (`apache/apisix`) & Kong Gateway (`Kong/kong`)](https://github.com)**  

  High-performance open-source API gateways enforcing OAuth2/JWT authentication, mTLS, rate limiting, and SOAP-to-REST protocol transcoding in front of ERP endpoints.



- **[ERPNext (`frappe/erpnext`) & Odoo Community Edition (`odoo/odoo`)](https://github.com)**  

  Flagship open-source enterprise ERP suites offering comprehensive REST, RPC, and webhook APIs across Accounting, Inventory, Manufacturing, CRM, and HR—serving as ideal open ERP targets or hubs.



- **[Frappe Press / Plaid-style Open Banking (`nordigen` / GoCardless & `actualbudget/actual`)](https://github.com)**  

  Open-source financial synchronization utilities and bank-feed adapters bridging PSD2/Open Banking statements and OFX/CAMT.053 files into ERP accounting ledgers.



- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  

  Modular open-source payment orchestration switch written in Rust providing unified payment gateway APIs, settlement reports, and automated ERP accounts-receivable reconciliation.



- **[Trigger.dev (`triggerdotdev/trigger.dev`) & Inngest (`inngest/inngest`)](https://github.com)**
