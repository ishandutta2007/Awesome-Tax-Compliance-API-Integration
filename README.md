![Awesome Tax Compliance API & Integration Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Tax-Compliance-API-Integration/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Tax-Compliance-API-Integration?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follww" /></a>
</p>

# 🧾 Awesome-Tax-Compliance-API-Integration

## 🚀 Top Tax Compliance API & Integration Tools Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Real-Time Tax Calculation APIs, Checkout & Billing Tax Connectors, E-Invoicing Clearance APIs, VAT/GST Validation & Tax Engine SDKs*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Tax Compliance API & Integration**. These tools provide developer-first REST/GraphQL APIs, SDKs, and pre-built ERP/e-commerce connectors to calculate real-time sales tax, VAT, and GST at checkout, validate customer tax IDs, transmit compliant e-invoices, and sync tax journals.



**Examples** include Intuit Tax Integration, Avalara AvaTax, Stripe Tax, TaxJar, Anrok, Vertex, Sovos, Sphere, Quaderno, and Numeral (the category leaders).



**Open-source emphasis**: Dedicated open-source global tax APIs with live statutory rate feeds are rare due to continuous regulatory changes, so this section is heavily expanded with every major active open-source project for tax calculation libraries, PEPPOL/e-invoicing API gateways, commerce & billing tax plugins, VAT/GST validation SDKs, and ERP tax connectors — ideal for fintech developers, e-commerce engineers, and integration architects building programmable tax workflows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global indirect tax management software market (covering VAT, GST, sales tax, and e-invoicing) is valued at over **$7.1 billion** (within a broader **$20B–$34B** tax management software market in 2026) and is growing at an **11.5%–11.7% CAGR**, driven by global e-invoicing mandates and real-time digital reporting. The sector is **moderately to highly concentrated at the enterprise tier**—dominated by established giants like Vertex, Avalara, Sovos, and Thomson Reuters—while **remaining fragmented in the SME and regional compliance segments**, where agile API-first and AI-native startups compete on developer experience and localized regulatory coverage.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Tax API](https://stripe.com)** | Developer-first tax calculation and collection API integrated into Stripe Checkout, Billing, and Invoicing with automatic threshold monitoring and partner filing. | **$0/mo base** (0.5% per transaction on Checkout/Billing, or $0.50/tx via API); Tax Complete starts at **$90/mo** (annual). | **Free threshold monitoring & alerts**; no permanent free tier for live tax calculation/collection. | **$159B valuation** (Feb 2026 tender offer) |
| **[TaxJar API (by Stripe)](https://taxjar.com)** | RESTful sales tax calculation, nexus tracking, and transaction reporting API designed for fast integration into custom checkouts and e-commerce platforms. | Starts at **$39/mo** (Starter plan, up to 200 orders/mo, 2 AutoFile credits/yr). | **30-day free trial** with full feature access (no credit card required). | **$159B parent valuation** (acquired by Stripe) |
| **[Intuit Tax Integration (QuickBooks Tax & Partner Ecosystem)](https://intuit.com)** | Cloud accounting and tax API ecosystem syncing sales tax rates, transaction tax lines, and filing-ready data across e-commerce, POS, and payroll integrations. | **$0/mo** (QuickBooks Free); paid plans start at **$38/mo** (Simple Start). | **QuickBooks Free ($0/mo forever)**: 1 user, 1 bank account, up to 2 custom invoices/mo, 3 basic reports; **30-day free trial** on paid tiers. | **$70B–$77B market cap** (~$18.8B annual revenue) |
| **[Avalara AvaTax API](https://avalara.com)** | Enterprise indirect tax REST API providing real-time sales tax, VAT, GST, and customs duty calculation across 19,000+ jurisdictions with hundreds of ERP/cart connectors. | Starts at **~$79/state/mo** (3-state minimum) for SMBs; custom annual contracts for enterprise. | **90-day developer free trial** capped at **1,000 total transactions** (5 orders/invoices per minute, no credit card required). | **$8.4B valuation** (Vista Equity buyout; ~$789M revenue) |
| **[Vertex O Series / Cloud API](https://vertexinc.com)** | Enterprise indirect tax determination API offering high-throughput sales tax, use tax, and VAT calculation connectors for SAP, Oracle, Salesforce, and Shopify. | Enterprise annual subscriptions starting around **$10,000+/yr** (scoped by transaction volume and ERP connectors). | **No public self-serve free trial**; guided Proof-of-Concept (PoC) and demo evaluations via sales. | **$2.8B–$3.0B market cap** (~$700M+ annual revenue) |
| **[Sovos API](https://sovos.com)** | Global Continuous Transaction Controls (CTC), real-time e-invoicing clearance, and indirect tax determination API for multi-country regulatory compliance. | Enterprise annual contracts starting around **$15,000+/yr** (scoped by modules, volume, and country footprint). | **No free trial** for core Compliance Cloud; **7-day free trial** on select self-serve tools (e.g., ReportMyUP). | **$2.5B–$3.0B valuation** (~$300M+ annual revenue) |
| **[Anrok](https://anrok.com)** | Global sales tax and VAT compliance API and billing integration built specifically for SaaS platforms (integrating natively with Stripe, Chargebee, and NetSuite). | **$100/market (jurisdiction)/mo** (Starter tier for <$5M revenue); Growth adds ~0.25%–0.30% of taxable volume. | **Pre-sale sandbox access** to validate tax accuracy against historical billing data (no public time-bound trial). | **$525M valuation** (Oct 2025 Series C; ~$110M funding) |
| **[Numeral](https://numeralhq.com)** | Developer-friendly sales tax and VAT API offering sub-50ms checkout tax calculations, automated nexus alerts, and managed filing integrations. | **$75 per return filed** + **$150 one-time registration fee per state**. | **Free trial / initial onboarding** ("Get started for free" with no upfront financial commitment). | **$350M+ valuation** ($157.5M total funding) |
| **[Sphere](https://getsphere.com)** | AI-native global tax API automating cross-border VAT/GST determination, tax ID validation, and international tax remittance for digital businesses. | **$100/region/mo** (Starter plan, up to 50,000 transactions, <10 regions, $0 implementation fee). | **Free tax exposure assessment** / liability estimate; custom trial available via sales. | **$21M Series A** (a16z, YC; private) |
| **[Quaderno API](https://quaderno.io)** | REST API and webhook platform automating global tax calculation, compliant tax receipts, and credit notes across Stripe, PayPal, Braintree, and Shopify. | Starts at **$29/mo** (Hobby plan, up to 25 transactions/mo, 1 user, 1 jurisdiction, 1 integration). | **7-day free trial** across standard plans (no credit card required). | **~$3.6M est. ARR** (acquired by Visma) |
| **[VAT Number API](https://vatnumberapi.com)** | REST API that validates EU VAT numbers through a live VIES lookup and returns company name and address, with format checks per country. Useful to verify a B2B buyer's VAT ID before applying reverse charge. | **9 EUR/mo** (Pro plan, cancel anytime). | **Free tier: 20 checks per day**, no credit card. | Independent micro-SaaS (self-funded) |





## 🛠️ Open-Source GitHub Projects

- **[Odoo (Accounting Localization & EDI Connectors)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP providing extensible tax engine APIs, country-specific EDI/e-invoicing connectors, and Avalara/TaxCloud integration modules.

- **[ERPNext (Frappe Tax & REST API)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Comprehensive open-source ERP exposing REST APIs and webhooks for automated tax template assignment, GST/VAT ledger posting, and external tax engine sync.

- **[Medusa (Tax Provider Interface)](https://github.com/medusajs/medusa)** [![GitHub_Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  Modular open-source commerce engine providing an extensible `AbstractTaxService` interface for integrating regional tax APIs and custom checkout tax rules.

- **[Saleor (Tax App Webhook API)](https://github.com/saleor/saleor)** [![GitHub_Stars](https://img.shields.io/github/stars/saleor/saleor?style=social&color=white)](https://github.com/saleor/saleor/stargazers)  
  Composable open-source headless commerce platform offering synchronous tax calculation webhooks (`CalculateTaxes`) to plug in custom or third-party tax engines.

- **[Lago](https://github.com/getlago/lago)** [![GitHub_Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metering and usage-based billing API exposing REST endpoints and webhooks to assign customer/organization tax rates and sync itemized tax data.

- **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)** [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers)  
  Open-source invoicing and billing platform offering full REST APIs and webhooks for multi-rate tax calculations, client portals, and tax reporting.

- **[Akaunting](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software with REST API support for multi-currency tax rates, invoicing, and expense tax tracking.

- **[Kill Bill (Tax Plugin Architecture)](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Open-source subscription billing and payments engine featuring a dedicated `TaxPluginApi` with open-source connectors for Avalara AvaTax and custom tax engines.

- **[Mustangproject](https://github.com/ZUGFeRD/mustangproject)** [![GitHub_Stars](https://img.shields.io/github/stars/ZUGFeRD/mustangproject?style=social&color=white)](https://github.com/ZUGFeRD/mustangproject/stargazers)  
  Open-source Java library and CLI API for generating, parsing, and validating ZUGFeRD and Factur-X XML/PDF-A3 electronic invoices for European tax clearance.

- **[Sales Tax Rates Library (`node-sales-tax`)](https://github.com/valeriansaliou/node-sales-tax)** [![GitHub_Stars](https://img.shields.io/github/stars/valeriansaliou/node-sales-tax?style=social&color=white)](https://github.com/valeriansaliou/node-sales-tax/stargazers)  
  Open-source Node.js tax calculation library and curated global dataset providing sales tax, VAT, and GST lookups with B2B reverse-charge support.

- **[Invopop (GOBL - Go Business Language & API)](https://github.com/invopop/gobl)** [![GitHub_Stars](https://img.shields.io/github/stars/invopop/gobl?style=social&color=white)](https://github.com/invopop/gobl/stargazers)  
  Open-source structured document and tax calculation API/library standardizing global e-invoicing, tax rules, and regulatory clearance across jurisdictions.

- **[India Compliance (Frappe / ERPNext API Integration)](https://github.com/resilient-tech/india-compliance)** [![GitHub_Stars](https://img.shields.io/github/stars/resilient-tech/india-compliance?style=social&color=white)](https://github.com/resilient-tech/india-compliance/stargazers)  
  Open-source GST API integration app for ERPNext automating Indian IRP e-Invoicing (IRN), e-Waybill generation, GSTIN verification, and GSTR reconciliation.

- **[OpenPEPPOL / phase4 (`phax/phase4`)](https://github.com/phax/phase4)** [![GitHub_Stars](https://img.shields.io/github/stars/phax/phase4?style=social&color=white)](https://github.com/phax/phase4/stargazers)  
  Open-source Java library and gateway implementing the PEPPOL AS4 messaging protocol for automated B2G/B2B electronic invoice transmission and tax APIs.

- **[PolicyEngine API (`policyengine-us`)](https://github.com/PolicyEngine/policyengine-us)** [![GitHub_Stars](https://img.shields.io/github/stars/PolicyEngine/policyengine-us?style=social&color=white)](https://github.com/PolicyEngine/policyengine-us/stargazers)  
  Open-source Python tax and benefit calculation engine powering open REST APIs for federal, state, and local tax computations.

- **[EU VAT Validation Library (`jsvat`)](https://github.com/se-panfilov/jsvat)** [![GitHub_Stars](https://img.shields.io/github/stars/se-panfilov/jsvat?style=social&color=white)](https://github.com/se-panfilov/jsvat/stargazers)  
  Lightweight open-source JavaScript/TypeScript SDK for offline checksum validation of EU and international VAT identification numbers.

- **[TaxJar Node.js SDK (`taxjar-node`)](https://github.com/taxjar/taxjar-node)** [![GitHub_Stars](https://img.shields.io/github/stars/taxjar/taxjar-node?style=social&color=white)](https://github.com/taxjar/taxjar-node/stargazers)  
  Official open-source Node.js client for the TaxJar SmartCalcs API, enabling real-time sales tax rate lookups, nexus checks, and transaction reporting.



- **[OpenFisca Web API](https://github.com)**  

  Open-source legislation-as-code engine with a built-in HTTP JSON API allowing developers to expose national tax and benefit rules as microservices.



- **[Apache Camel](https://github.com)**  

  Versatile open-source integration framework with 300+ components used to build resilient middleware bridges between ERPs, e-commerce carts, and tax clearance APIs.



- **[n8n](https://github.com)**  

  Fair-code/open-source workflow automation tool used to connect Stripe/Shopify webhooks, VAT VIES validation APIs, and accounting tax ledgers without boilerplate.



- **[Airbyte](https://github.com)**  

  Open-source ELT data integration platform with connectors for syncing Stripe, Shopify, QuickBooks, and tax API transaction logs into a central compliance warehouse.



- **[Nango](https://github.com)**  

  Open-source API integration infrastructure simplifying OAuth management, rate limiting, and bi-directional data sync across accounting and ERP tax endpoints.



### Additional Strong Open-Source Options



- **[Sylius](https://github.com)** for a clean PHP/Symfony headless e-commerce framework with pluggable tax calculation interfaces and zone-based tax resolvers.

- **[Invoice Ninja](https://github.com)** for an open-source invoicing platform offering full REST APIs and webhooks for multi-rate tax calculations.

- **[Beancount](https://github.com)** for programmatic plain-text accounting where Python plugins can ingest transaction APIs and compute deterministic tax liabilities.

- **[Kong Gateway](https://github.com)** for managing rate limits, caching, API keys, and audit logging in front of internal or third-party tax calculation APIs.

- **[KrakenD](https://github.com)** for aggregating address validation, VAT ID lookup, and tax calculation microservices into a single low-latency checkout API.



**Frameworks for building custom systems**: Combine **Invopop GOBL + phase4** (structured tax & e-invoicing clearance API), **node-sales-tax + jsvat** (rate lookups & VAT ID validation SDKs), **Saleor** or **Kill Bill** (webhook-driven checkout & subscription tax integration), and **n8n + Airbyte** (cross-platform tax ledger sync) for a complete open-source Tax Compliance API & Integration stack.



## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Tax-Compliance-API-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Tax-Compliance-API-Integration&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! If you found it helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 this repository with your network.

☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
