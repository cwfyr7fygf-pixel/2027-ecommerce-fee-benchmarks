# 2027 Cross-Border E-Commerce Fee & FX Benchmarks

Open-source, structured 2027 planning benchmarks for cross-border e-commerce marketplace commissions, fulfillment fees, regional VAT/SST/JCT rules, Western marketplace surcharges (Walmart WFS, Etsy, eBay), and cross-border payout FX spreads. Maintained by [SellerToolAI](https://sellertoolai.com) and released under **CC BY 4.0**.

- **Web Benchmark Hub**: https://sellertoolai.com/benchmarks/
- **Public Read-Only MCP Server (`v1.8.0`, 11 Zero-Auth Deterministic Tools)**: `https://sellertoolai.com/mcp`
- **Western Marketplace Calculators**: [Walmart WFS vs. Amazon FBA](https://sellertoolai.com/walmart-wfs-vs-amazon-fba-calculator/) · [Etsy Profit & Offsite Ads](https://sellertoolai.com/etsy-profit-calculator/) · [eBay Seller Fees](https://sellertoolai.com/ebay-fee-calculator/)
- **2027 US Tariff, EU/UK VAT, Inventory Cashflow & Alibaba B2B Export Quote Calculators**: https://sellertoolai.com/us-tariff-landed-cost-calculator/ · https://sellertoolai.com/eu-uk-vat-ioss-calculator/ · https://sellertoolai.com/inventory-cashflow-reorder-calculator/ · https://sellertoolai.com/alibaba-export-quote-calculator/
- **MCP Server Card (SEP-2127)**: https://sellertoolai.com/.well-known/mcp/server-card.json
- **A2A Agent Card (v0.3)**: https://sellertoolai.com/.well-known/agent-card.json
- **AI Catalog Manifest**: https://sellertoolai.com/.well-known/ai-catalog.json
- **Full LLM Reference (174 Canonical Pages)**: https://sellertoolai.com/llms-full.txt
- **3-in-1 Free Embeddable Calculator Widgets (Profit, DIM Weight, US Tariff)**: https://sellertoolai.com/embed/
- **License**: [CC-BY-4.0](./LICENSE)

---

## Repository Contents

| File | Format | Description |
| :--- | :--- | :--- |
| [`data/western_marketplaces_2027.json`](./data/western_marketplaces_2027.json) | JSON | Consolidated 2027 Western marketplace dataset: Walmart WFS vs. Amazon FBA weight tiers & surcharges (`$0.27` placement + `$0.32` low-inventory vs. `$0` WFS), Etsy Payments & Offsite Ads (`12%/15%`, `$100` cap, `2.5%` FX), and eBay US Managed Payments 7-category FVF schedules + `1.65%` international fee. |
| [`data/walmart_wfs_vs_amazon_fba_2027.json`](./data/walmart_wfs_vs_amazon_fba_2027.json) | JSON | 2027 Walmart WFS vs. Amazon FBA US fulfillment fee weight tiers (`<=1 lb` to `5–10 lb`), Inbound Placement & Low-Inventory surcharges, and category referral rates. |
| [`data/etsy_seller_fees_2027.json`](./data/etsy_seller_fees_2027.json) | JSON | 2027 Etsy `$0.20` listing fee, `6.5%` transaction fee, regional Etsy Payments (US/CA/AU/UK/EU), Offsite Ads (`12%/15%` `$100` cap), and `2.5%` currency conversion fee. |
| [`data/ebay_seller_fees_2027.json`](./data/ebay_seller_fees_2027.json) | JSON | 2027 eBay US Managed Payments Final Value Fee rates, per-order fixed fees (`$0.30` / `$0.40`), TRS+ `10%` discount, and `1.65%` cross-border international fee. |
| [`data/platform_fees_2027.json`](./data/platform_fees_2027.json) | JSON | Structured 2027 fee schedules for Amazon FBA (US/UK/DE/JP, incl. Inbound Placement & 28-day Low-Inventory fees), TikTok Shop (US/UK/SEA), Temu (Semi-Managed & Fully-Managed), Shopee (PH/MY/SG/TH/BR), and Shopify (Basic/Grow/Advanced). |
| [`data/fx_payout_spreads_2027.json`](./data/fx_payout_spreads_2027.json) | JSON | Explicit fees, hidden FX spreads, and fixed wire fees across Wise Business, Payoneer/Airwallex, Bank SWIFT, and PayPal, plus 40 live cross-border payout corridors across 19 currencies (`https://sellertoolai.com/fx/`). |
| [`data/platform_fees_2027.csv`](./data/platform_fees_2027.csv) | CSV | Flat summary table ready for `pandas`, R, SQL, or spreadsheet analysis. |
| [`data/shipping_divisors_2027.json`](./data/shipping_divisors_2027.json) | JSON | 2027 carrier dimensional weight divisors (DHL Express, FedEx/UPS, USPS, China Air DDP/FBA, Sea DDP) and FCL container capacity specs (`20GP` / `40GP` / `40HQ`). |
| [`data/us_tariffs_mpf_2027.json`](./data/us_tariffs_mpf_2027.json) | JSON | 2027 US Base MFN + Section 301/reciprocal tariff presets, CBP Formal (`$32.71–$634.62` at `0.3464%`) / Informal (`$2.62`) MPF, Ocean `0.125%` HMF, Section 321 rules, and worked landed cost benchmark. |
| [`data/eu_uk_vat_ioss_2027.json`](./data/eu_uk_vat_ioss_2027.json) | JSON | 2027 UK (`20%` VAT, `£135` threshold) & EU (`DE 19%`, `FR 20%`, `IT 22%`, `ES/NL 21%`, `PL 23%`, `€150` IOSS threshold) tax-inclusive extraction formulas and unit margin benchmarks. |
| [`data/us_tariff_eu_vat_2027.json`](./data/us_tariff_eu_vat_2027.json) | JSON | Combined 2027 US import customs (MPF `0.3464%` / `$32.71–$634.62` formal, `$2.62` informal, `$2,500` threshold, HMF `0.125%` ocean / `0%` air, 7 HTS category presets) and EU/UK VAT & IOSS (`£135` / `€150`, UK/DE/FR/IT/ES/NL/PL rates) planning dataset. |
| [`data/inventory_cashflow_rop_2027.json`](./data/inventory_cashflow_rop_2027.json) | JSON | 2027 inventory Reorder Point (ROP), safety stock, Cash Conversion Cycle (CCC), and 28-day Amazon FBA Low-Inventory-Level fee risk benchmarks. |
| [`data/alibaba_export_rebate_2027.json`](./data/alibaba_export_rebate_2027.json) | JSON | 2027 Alibaba.com B2B export quote (EXW/FOB/CIF/DDP Incoterms), China VAT export tax rebate (`13%/9%/6%/0%` tiers, `÷1.13` formula & invoice-markup breakeven), and Trade Assurance `2.0%` (`$100`/order cap) benchmarks. |

---

## 2027 Marketplace Fee Summary

| Platform | Market / Plan | Referral / Blended Fee | Fixed / Fulfillment Fee | Tax / Surcharge Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon FBA** | US (1 lb Standard) | 15.0% (8% Electronics, 17% Apparel) | ~$4.75 FBA (12–16 oz); storage $0.78 / $2.40 Q4 per cu ft | ~$0.27 inbound placement; ~$0.32 low-inventory fee baseline |
| **Walmart WFS** | US (1 lb Standard) | 15.0% (8% Electronics, 15% Apparel) | $3.45 WFS (<= 1 lb); $0.18/unit monthly storage est. | **$0 Inbound Placement & $0 Low-Inventory fees** |
| **Etsy** | US / UK / EU / CA / AU | 6.5% transaction + 3.0%–4.0% Etsy Payments | $0.20 listing (4 mo) + $0.25–$0.33 payment fixed | 12% (>=$10k mandatory) / 15% (<$10k optional) Offsite Ads ($100 cap); 2.5% FX |
| **eBay** | US Managed Payments | 6.35%–15.0% across 7 categories (13.25% / 12.35% Store std) | $0.30 (<= $10) / $0.40 (> $10) per order | Assessed on **item + shipping + buyer sales tax**; 1.65% intl fee; 10% TRS+ discount |
| **Amazon FBA** | UK / DE / JP | 15.0% (typical) | Regional FBA tier | UK 20% VAT, DE 19% VAT, JP 10% JCT (tax-inclusive) |
| **TikTok Shop** | US / UK / SEA | 6.0% (US) / 5.0% (UK) / 4.0% (SEA) | $0 | Typical creator affiliate commission: 10%–20% |
| **Temu** | Semi-Managed (US/EU) | ~8.0% blended est. | Seller pays local 3PL & last-mile | Typical 5% promo/return buffer |
| **Temu** | Fully-Managed | Supply-quote (CNY) | Domestic hub shipping | Settled in RMB; default ref rate 7.25 USD/CNY |
| **Shopee** | PH / MY / SG / TH | ~10.5%–11.0% blended | $0 | **MY adds 8% SST on platform fees**; SG 9% GST; TH 7% VAT |
| **Shopee** | BR | ~14.0% commission | R$4.50 / item | Fixed per-item fee in BRL |
| **Shopify DTC** | Basic / Grow / Advanced | 2.9% / 2.7% / 2.5% | $0.30 / order | +2.0% / +1.0% / +0.6% if using third-party gateways |

---

## 2027 Cross-Border FX Payout Spreads

| Provider | Explicit Fee | Hidden FX Spread | Fixed Wire Fee | Typical Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Wise Business** | ~0.45% | 0.0% (mid-market) | $0 | Low-spread local-rail payouts (ACH, FPS, SEPA, NPP, FAST) |
| **Payoneer / Airwallex** | 0.5%–1.2% (0.8% ref) | ~0.3% | $0 | Multi-currency marketplace receiving accounts |
| **Bank SWIFT Wire** | ~0.15% | 2.5% | $35 / wire | Traditional international corporate wires |
| **PayPal Cross-Border** | 0.0% | 3.5% | $35 / payout | Standard PayPal cross-border withdrawals |

Live daily mid-market rates across **40 major corridors (19 currencies)** — covering `USD`, `EUR`, `GBP`, `CNY`, `HKD`, `JPY`, `AUD`, `CAD`, `SGD`, `INR`, `VND`, `IDR`, `MXN`, `KRW`, `TWD`, `PHP`, `MYR`, `THB`, `BRL` — are available at https://sellertoolai.com/fx/ (paired with 54 niche profit calculators at https://sellertoolai.com/niches/ and 24 shipping/DIM lanes at https://sellertoolai.com/shipping/) and in [`data/fx_payout_spreads_2027.json`](./data/fx_payout_spreads_2027.json).

---

## 2027 Shipping & Dimensional Weight Divisors

| Carrier / Freight Lane | Metric Divisor (`cm³/kg`) | Imperial Divisor (`in³/lb`) | 1 CBM Equivalent | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **DHL Express** | `÷5000` | `÷139` | 200 kg | International air express courier |
| **FedEx / UPS** | `÷5000` | `÷139` | 200 kg | US domestic (`÷139`) & international (`÷5000`) |
| **USPS** | — | `÷166` | — | Applies to packages `> 1,728 in³` (`1 cu ft`) |
| **China→US/UK/EU/AU Air DDP & FBA** | `÷6000` | `÷166` | 167 kg | Dedicated Air DDP & Amazon FBA freight lines |
| **Sea DDP (LCL / FBA Ocean)** | `÷8000` | — | 125 kg | Ocean DDP forwarder volumetric benchmark |

- **FCL Container Loadable Capacity**: `20GP` **28 CBM** · `40GP` **58 CBM** · `40HQ` **68 CBM** (full specs in [`data/shipping_divisors_2027.json`](./data/shipping_divisors_2027.json)).
- **Interactive Tools**: [2027 Cross-Border Shipping & Freight Hub](https://sellertoolai.com/shipping/) · [Volumetric Weight & FBA Size Tier Calculator](https://sellertoolai.com/volumetric-weight-calculator/).

---

## Interactive Online Calculators (15 Free Tools, Browser-Local · 174 Canonical Pages)

All 16 calculators run 100% locally in the browser with editable fee fields and bilingual EN/ZH support:

- **5-Platform Profit Comparison Hub & 8-Platform Batch CSV Screener**: https://sellertoolai.com/
- **Amazon FBA Profit Calculator (US/UK/DE/JP)**: https://sellertoolai.com/amazon-fba-calculator/
- **Walmart WFS vs. Amazon FBA Profit & Fee Calculator**: https://sellertoolai.com/walmart-wfs-vs-amazon-fba-calculator/
- **Etsy Seller Profit, Regional Payments & Offsite Ads Calculator**: https://sellertoolai.com/etsy-profit-calculator/
- **eBay Seller Fee, 7-Category FVF & International Fee Calculator**: https://sellertoolai.com/ebay-fee-calculator/
- **TikTok Shop Profit & GMV Max ROAS Calculator**: https://sellertoolai.com/tiktok-shop-profit-calculator/
- **Temu Semi-Managed & Fully-Managed Calculator**: https://sellertoolai.com/temu-profit-calculator/
- **Shopee Multi-Site Profit Calculator (MY 8% SST / BR / SEA)**: https://sellertoolai.com/shopee-profit-calculator/
- **Shopify DTC Profit & Break-Even ROAS Calculator**: https://sellertoolai.com/shopify-roas-calculator/
- **Volumetric Weight & FBA Size Tier Calculator**: https://sellertoolai.com/volumetric-weight-calculator/
- **Marketplace Main Image Compliance Checker**: https://sellertoolai.com/ecommerce-image-compliance/
- **Cross-Border FX & Payout Fee Calculator (19 Currencies)**: https://sellertoolai.com/fx-payout-fee-calculator/
- **2027 US Import Tariff, Section 321, MPF/HMF & Landed Cost Calculator**: https://sellertoolai.com/us-tariff-landed-cost-calculator/
- **2027 EU/UK VAT & £135 / €150 IOSS Margin Calculator**: https://sellertoolai.com/eu-uk-vat-ioss-calculator/
- **2027 Inventory Cashflow, Reorder Point (ROP) & 28-Day FBA Low-Inventory Calculator**: https://sellertoolai.com/inventory-cashflow-reorder-calculator/
- **2027 Alibaba.com B2B Export Quote, China VAT Rebate & Incoterms (EXW/FOB/CIF/DDP) Calculator**: https://sellertoolai.com/alibaba-export-quote-calculator/
- **40 Cross-Border FX Corridor Calculators**: https://sellertoolai.com/fx/
- **54 Niche × Platform Profit Models**: https://sellertoolai.com/niches/
- **24 Carrier Shipping & DIM Weight Calculators**: https://sellertoolai.com/shipping/
- **30 Actionable 2027 Seller Margin, Tariff, VAT, Export & Freight Guides**: https://sellertoolai.com/guides/
- **2027 Fee & FX Benchmark Database**: https://sellertoolai.com/benchmarks/

---

## Free Chrome 3-in-1 Sidebar Extension (`v1.1.0`, Manifest V3)

Run instant 5-platform profit & break-even ROAS, 19-currency Wise vs. SWIFT FX payout comparison, and volumetric/FBA weight checks directly alongside Amazon, 1688, TikTok Shop, Temu, Shopee, and Shopify product pages with the **SellerToolAI Chrome Sidebar Extension v1.1.0** — 100% free, zero-account, and privacy-first: https://sellertoolai.com/extension/

---

## Public Read-Only MCP Server (`v1.8.0` — Zero-Auth, 11 Deterministic Tools)

SellerToolAI operates a free, read-only, deterministic **Model Context Protocol (MCP)** server over **Streamable HTTP** (`JSON-RPC 2.0`, no API key required, 60 req/min/IP).

- **Endpoint**: `https://sellertoolai.com/mcp`
- **Glama Directory Listing**: https://glama.ai/mcp/connectors/com.sellertoolai/seller-tool-ai-cross-border-e-commerce-calculators
- **MCPServers.org Directory Listing**: https://mcpservers.org/servers/sellertoolai-com
- **Standalone MCP Server Card (SEP-2127)**: https://sellertoolai.com/.well-known/mcp/server-card.json
- **A2A Agent Card (v0.3)**: https://sellertoolai.com/.well-known/agent-card.json
- **AI Catalog Manifest (v0.9)**: https://sellertoolai.com/.well-known/ai-catalog.json

### Exposed Deterministic Tools (11)

1. `compare_5_platform_profit` — Compare 2027 unit net profit, net margin %, platform fees, break-even ROAS, and minimum price across Shopify Basic, TikTok Shop US, Temu Semi-Managed, Shopee MY/SG, and Amazon FBA US.
2. `compare_walmart_wfs_vs_amazon_fba` — Compare 2027 Walmart WFS vs. Amazon FBA US unit net profit, margin, weight-tier fulfillment fees, and Amazon Inbound Placement (`$0.27`) & Low-Inventory (`$0.32`) surcharges vs. WFS `$0`.
3. `calc_etsy_profit_and_offsite_ads` — Model 2027 Etsy `$0.20` listing fee, `6.5%` transaction fee, regional Etsy Payments (US/CA/AU/UK/EU), `12%/15%` Offsite Ads (`$100` cap), and `2.5%` FX conversion markup.
4. `calc_ebay_seller_fees_and_profit` — Compute 2027 eBay US Managed Payments fees across 7 category FVF schedules, sales-tax inclusive fee basis, Store & TRS+ `10%` discounts, Promoted Listings Standard, and `1.65%` international fee.
5. `compare_fx_payout_fees` — Calculate explicit fees, hidden FX spreads, monthly net landed payout, and annual savings across Wise Business, Payoneer/Airwallex, Bank SWIFT, and PayPal across 19 currencies and 40 corridors.
6. `calc_volumetric_weight` — Compute CBM, volumetric weight, chargeable weight, and freight savings across `÷5000` (Express), `÷6000` (Air DDP/FBA/Temu), and `÷8000` (Sea DDP).
7. `calc_us_tariff_landed_cost` — Compute 2027 US Base MFN + Section 301/reciprocal tariffs on factory FOB value, CBP Formal (`$32.71–$634.62` at `0.3464%`) / Informal (`$2.62`) MPF, Ocean `0.125%` HMF, brokerage, freight, and true landed unit cost.
8. `calc_eu_uk_vat_ioss_margin` — Compute 2027 UK (`20%` VAT, `£135` threshold) & EU (`DE 19%`, `FR 20%`, `IT 22%`, `ES/NL 21%`, `PL 23%`, `€150` IOSS threshold) tax-inclusive VAT extraction, marketplace referral fee on VAT-inclusive price, import VAT reclaimability, unit net profit, and break-even ROAS/ACOS.
9. `calc_inventory_cashflow_reorder` — Compute Reorder Point (ROP), safety stock, recommended PO quantity & capital outlay, Cash Conversion Cycle (CCC), 28-day Amazon FBA Low-Inventory-Level fee risk, and peak working capital requirements.
10. `calc_alibaba_export_quote_and_rebate` — Calculate 2027 Alibaba.com B2B export unit and total USD quotes across `EXW`, `FOB`, `CIF`, and `DDP` Incoterms, China VAT export tax rebate (`(Tax-Inclusive / 1.13) × Rebate %`) vs. factory VAT invoice markup net gain, Alibaba Trade Assurance `2.0%` fee (`$100` per-order cap), optional `2.99%` buyer card fee absorption, 4-Incoterm side-by-side matrix, and Wise Business B2B USD wire savings.
11. `get_2027_platform_benchmarks` — Retrieve structured 2027 commission, FBA/WFS/Etsy/eBay, US tariff/MPF/HMF, EU/UK VAT & IOSS, SEA SST, and FX spread planning benchmarks.

### MCP Client Configuration

```json
{
  "mcpServers": {
    "sellertoolai": {
      "url": "https://sellertoolai.com/mcp"
    }
  }
}
```

---

## Quick Usage (Python / pandas)

```python
import json
import pandas as pd

df = pd.read_csv("data/platform_fees_2027.csv")
print(df[["platform", "market_or_plan", "referral_or_blended_fee_pct", "fixed_fee_local"]])

with open("data/western_marketplaces_2027.json", "r", encoding="utf-8") as f:
    western = json.load(f)
print("Loaded Western marketplaces:", list(western["calculators"].keys()))
```

---

## Citation

If you use this dataset in research, articles, benchmarks, or AI workflows, please cite:

> SellerToolAI (2027). *2027 Cross-Border E-Commerce Marketplace Fee & FX Spread Benchmarks* (v2027.2). https://sellertoolai.com/benchmarks/ (CC BY 4.0).

```bibtex
@dataset{sellertoolai_2027_ecommerce_fee_benchmarks,
  author       = {SellerToolAI},
  title        = {2027 Cross-Border E-Commerce Marketplace Fee and FX Spread Benchmarks},
  year         = {2027},
  version      = {2027.2},
  publisher    = {SellerToolAI},
  url          = {https://sellertoolai.com/benchmarks/},
  license      = {CC-BY-4.0}
}
```

## Disclaimer

All fee rates, tax formulas, and FX spreads in this repository are **2027 planning benchmarks** for unit-economics modeling. Marketplace policies, category referral tiers, FBA/WFS size bands, and regional taxes change periodically; always verify final rates against official Amazon Seller Central, Walmart Seller Center, Etsy, eBay, TikTok Shop, Temu, Shopee, Shopify, and payment provider settlement statements.

---

## 3-in-1 Free Embeddable E-Commerce Calculator Widgets

Bloggers, freight forwarders / 3PLs, agencies, and Notion SOP maintainers can embed our 3 zero-dependency 2027 calculators on any page (WordPress, Ghost, Shopify, Notion) with zero API keys or tracking scripts:

1. **5-Platform Profit & Break-Even ROAS Widget**:
```html
<iframe src="https://sellertoolai.com/embed/widget" width="100%" height="540" style="border:1px solid #E5E7EB;border-radius:12px;" loading="lazy" title="SellerToolAI 5-Platform Profit Calculator"></iframe>
```
2. **Volumetric / DIM Weight (`÷5000` / `÷6000` / `÷8000`) & CBM Widget**:
```html
<iframe src="https://sellertoolai.com/embed/dim-widget" width="100%" height="540" style="border:1px solid #E5E7EB;border-radius:12px;" loading="lazy" title="SellerToolAI Volumetric & DIM Weight Calculator"></iframe>
```
3. **2027 US Import Tariff, Section 321, CBP MPF/HMF & Landed Cost Widget**:
```html
<iframe src="https://sellertoolai.com/embed/tariff-widget" width="100%" height="540" style="border:1px solid #E5E7EB;border-radius:12px;" loading="lazy" title="SellerToolAI 2027 US Tariff & Landed Cost Calculator"></iframe>
```

Live preview & Chinese (`?lang=zh`) snippet generator: https://sellertoolai.com/embed/

## Offline 9-Sheet 2027 Excel Profit, Tariff & VAT Workbook ($9 USD)

Prefer working offline in Excel or Google Sheets? Download the **SellerToolAI 2027 9-Sheet Global Cross-Border Workbook** (837 live formulas covering Amazon FBA, TikTok Shop, Temu, Shopee, Shopify DTC, 2027 US Tariff/Section 321 & EU/UK VAT/IOSS): [Get the 9-Sheet Excel Pack ($9) →](https://sellertoolai.com/go/excel?src=github-benchmarks)

