# Awesome-Tax-Compliance-API-Integration

# Top Tax Compliance API & Integration Tools Ecosystem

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

## SaaS/Hosted Platforms

- **[Intuit Tax Integration (QuickBooks Tax & Partner Ecosystem)](https://intuit.com)**  
  Cloud accounting and tax API ecosystem syncing sales tax rates, transaction tax lines, and filing-ready data across e-commerce, POS, and payroll integrations.

- **[Avalara AvaTax API](https://avalara.com)**  
  Enterprise indirect tax REST API providing real-time sales tax, VAT, GST, and customs duty calculation across 19,000+ jurisdictions with hundreds of ERP/cart connectors.

- **[Stripe Tax API](https://stripe.com)**  
  Developer-first tax calculation and collection API integrated into Stripe Checkout, Billing, and Invoicing with automatic threshold monitoring and partner filing.

- **[TaxJar API (by Stripe)](https://taxjar.com)**  
  RESTful sales tax calculation, nexus tracking, and transaction reporting API designed for fast integration into custom checkouts and e-commerce platforms.

- **[Anrok](https://anrok.com)**  
  Global sales tax and VAT compliance API and billing integration built specifically for SaaS platforms (integrating natively with Stripe, Chargebee, and NetSuite).

- **[Vertex O Series / Cloud API](https://vertexinc.com)**  
  Enterprise indirect tax determination API offering high-throughput sales tax, use tax, and VAT calculation connectors for SAP, Oracle, Salesforce, and Shopify.

- **[Sovos API](https://sovos.com)**  
  Global Continuous Transaction Controls (CTC), real-time e-invoicing clearance, and indirect tax determination API for multi-country regulatory compliance.

- **[Sphere](https://getsphere.com)**  
  AI-native global tax API automating cross-border VAT/GST determination, tax ID validation, and international tax remittance for digital businesses.

- **[Quaderno API](https://quaderno.io)**  
  REST API and webhook platform automating global tax calculation, compliant tax receipts, and credit notes across Stripe, PayPal, Braintree, and Shopify.

- **[Numeral](https://numeralhq.com)**  
  Developer-friendly sales tax and VAT API offering sub-50ms checkout tax calculations, automated nexus alerts, and managed filing integrations.


## Open-Source GitHub Projects

- **[Invopop (GOBL - Go Business Language & API)](https://github.com)**  
  Open-source structured document and tax calculation API/library standardizing global e-invoicing, tax rules, and regulatory clearance across jurisdictions.

- **[OpenPEPPOL / phase4 (`phax/phase4`)](https://github.com)**  
  Open-source Java library and gateway implementing the PEPPOL AS4 messaging protocol for automated B2G/B2B electronic invoice transmission and tax APIs.

- **[Mustangproject](https://github.com)**  
  Open-source Java library and CLI API for generating, parsing, and validating ZUGFeRD and Factur-X XML/PDF-A3 electronic invoices for European tax clearance.

- **[India Compliance (Frappe / ERPNext API Integration)](https://github.com)**  
  Open-source GST API integration app for ERPNext automating Indian IRP e-Invoicing (IRN), e-Waybill generation, GSTIN verification, and GSTR reconciliation.

- **[Sales Tax Rates Library (`node-sales-tax`)](https://github.com)**  
  Open-source Node.js tax calculation library and curated global dataset providing sales tax, VAT, and GST lookups with B2B reverse-charge support.

- **[EU VAT Validation Libraries (`jsvat` / `pyvat`)](https://github.com)**  
  Open-source SDKs for offline checksum validation and European Commission VIES API verification of EU and UK VAT identification numbers.

- **[JSON VAT Rates (`jsonvat`)](https://github.com)**  
  Community-maintained open-source JSON API feed and dataset tracking historical and current standard and reduced VAT rates across EU member states.

- **[Kill Bill (Tax Plugin Architecture)](https://github.com)**  
  Open-source subscription billing and payments engine featuring a dedicated `TaxPluginApi` with open-source connectors for Avalara AvaTax and custom tax engines.

- **[Lago](https://github.com)**  
  Open-source metering and usage-based billing API exposing REST endpoints and webhooks to assign customer/organization tax rates and sync itemized tax data.

- **[Saleor (Tax App Webhook API)](https://github.com)**  
  Composable open-source headless commerce platform offering synchronous tax calculation webhooks (`CalculateTaxes`) to plug in custom or third-party tax engines.

- **[Medusa (Tax Provider Interface)](https://github.com)**  
  Modular open-source commerce engine providing an extensible `AbstractTaxService` interface for integrating regional tax APIs and custom checkout tax rules.

- **[Simple Sales Tax (WooCommerce Tax API Plugin)](https://github.com)**  
  Open-source WooCommerce plugin integrating real-time US sales tax calculation, address validation, and automated reporting via the TaxCloud API.

- **[Odoo (Accounting Localization & EDI Connectors)](https://github.com)**  
  Modular open-source ERP providing extensible tax engine APIs, country-specific EDI/e-invoicing connectors, and Avalara/TaxCloud integration modules.

- **[ERPNext (Frappe Tax & REST API)](https://github.com)**  
  Comprehensive open-source ERP exposing REST APIs and webhooks for automated tax template assignment, GST/VAT ledger posting, and external tax engine sync.

- **[PolicyEngine API (`policyengine-us` / `policyengine-uk`)](https://github.com)**  
  Open-source Python tax and benefit calculation engine powering open REST APIs for federal, state, and local tax computations.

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

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
