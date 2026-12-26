# 2026 EU & UK D2C Web Compliance Benchmark Dataset (N = 449)

**Published by [SlateRule](https://slaterule.com)** · Snapshot: **26 December 2026 (UTC)** · License: CC-BY-4.0 (attribution link to `https://slaterule.com`).

An open, reproducible aggregate benchmark of **449 live European, UK, Nordic, and international D2C e-commerce domains** audited across **DMARC/SPF email authentication**, **HTTP security headers**, **EU European Accessibility Act (EAA / WCAG 2.1 AA)**, and **PCI DSS 4.0.1 Requirement 6.4.3 (third-party checkout script integrity)**.

> **Test your own domain free in 10 seconds:** [slaterule.com](https://slaterule.com) · **Compare two domains head-to-head:** [slaterule.com/compare](https://slaterule.com/compare)

## Key Findings (N = 449 Unique Domains)

| Verified Defect Category | Affected Domains | Prevalence | Free Scanner |
|---|---:|---:|---|
| Grade F overall posture | 236 | 52.6% | [slaterule.com](https://slaterule.com) |
| Missing HTTP security headers (CSP/HSTS/XFO) | 183 | 40.8% | [slaterule.com](https://slaterule.com) |
| DMARC p=none (unenforced) | 158 | 35.2% | [slaterule.com](https://slaterule.com) |
| WCAG / EU EAA accessibility barrier | 131 | 29.2% | [slaterule.com](https://slaterule.com) |
| Unverified 3rd-party checkout scripts (PCI 6.4.3) | 107 | 23.8% | [slaterule.com](https://slaterule.com) |
| Missing DMARC rua reporting | 105 | 23.4% | [slaterule.com](https://slaterule.com) |
| Weak or missing SPF | 101 | 22.5% | [slaterule.com](https://slaterule.com) |
| No DMARC record | 65 | 14.5% | [slaterule.com](https://slaterule.com) |
| Verified compliance gap | 1 | 0.2% | [slaterule.com](https://slaterule.com) |

## Audited Cohort by Market

| Market / TLD | Audited Domains | Share |
|---|---:|---:|
| International (.com) | 118 | 26.3% |
| United Kingdom | 97 | 21.6% |
| Germany | 67 | 14.9% |
| Netherlands | 47 | 10.5% |
| Denmark | 31 | 6.9% |
| Ireland | 16 | 3.6% |
| Iceland | 13 | 2.9% |
| Sweden | 12 | 2.7% |
| Belgium | 9 | 2.0% |
| Austria | 9 | 2.0% |
| EU (pan-European) | 6 | 1.3% |
| Switzerland | 5 | 1.1% |

## Audited Cohort by Primary Compliance Domain

| Compliance Category | Audited Domains | Share |
|---|---:|---:|
| DMARCPulse (Email Auth / DMARC) | 158 | 35.2% |
| ScriptVouch (PCI DSS 4.0.1 / 6.4.3 SRI) | 110 | 24.5% |
| EAAPulse (EU EAA / WCAG 2.1 AA) | 108 | 24.1% |
| BreachRate (Security Headers & Cyber Hygiene) | 73 | 16.3% |

## Machine-Readable Files
- `benchmark-summary.json` — Full structured JSON dataset
- `defects-by-category.csv` — Verified defect prevalence table
- `markets-breakdown.csv` — Market/TLD breakdown table

## Methodology & Privacy
All observations were collected exclusively from public DNS records (SPF, DMARC, MX) and public HTTP response headers / storefront HTML markup between 24 and 26 December 2026. Individual domain names and contact details are omitted; only aggregate market and compliance statistics are published.

## Remediation Blueprints & Free Tools
- **222 Compliance Guides & Plain-English Glossary:** https://slaterule.com/atlas | https://slaterule.com/atlas/glossary
- **12 Stack Remediation Blueprints (Shopify Plus, Stripe/Next.js, WooCommerce, Cloudflare, Lovable, etc.):** https://slaterule.com/stacks
- **Live MCP Server for AI Coding Agents:** `https://slaterule.com/mcp`
- **Contact:** ops@slaterule.com
