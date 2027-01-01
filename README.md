# 2027 Cross-Border E-Commerce Fee & FX Benchmarks

Open-source, structured 2027 planning benchmarks for cross-border e-commerce marketplace commissions, fulfillment fees, regional VAT/SST/JCT rules, and cross-border payout FX spreads. Maintained by [SellerToolAI](https://sellertoolai.com) and released under **CC BY 4.0**.

- **Web Benchmark Hub**: https://sellertoolai.com/benchmarks/
- **Public Read-Only MCP Server (v1.2.0, 5 Tools)**: `https://sellertoolai.com/mcp` (includes `calc_us_tariff_landed_cost`)
- **2027 US Tariff & EU/UK VAT Calculators**: https://sellertoolai.com/us-tariff-landed-cost-calculator/ · https://sellertoolai.com/eu-uk-vat-ioss-calculator/
- **MCP Server Card (SEP-2127)**: https://sellertoolai.com/.well-known/mcp/server-card.json
- **A2A Agent Card (v0.3)**: https://sellertoolai.com/.well-known/agent-card.json
- **AI Catalog Manifest**: https://sellertoolai.com/.well-known/ai-catalog.json
- **Full LLM Reference (152 URLs)**: https://sellertoolai.com/llms-full.txt
- **Free Embeddable Profit Widget**: https://sellertoolai.com/embed/ (`<iframe src="https://sellertoolai.com/embed/widget">`)
- **License**: [CC-BY-4.0](./LICENSE)

---

## Repository Contents

| File | Format | Description |
| :--- | :--- | :--- |
| [`data/platform_fees_2027.json`](./data/platform_fees_2027.json) | JSON | Structured 2027 fee schedules for Amazon FBA (US/UK/DE/JP), TikTok Shop (US/UK/SEA), Temu (Semi-Managed & Fully-Managed), Shopee (PH/MY/SG/TH/BR), and Shopify (Basic/Grow/Advanced). |
| [`data/fx_payout_spreads_2027.json`](./data/fx_payout_spreads_2027.json) | JSON | Explicit fees, hidden FX spreads, and fixed wire fees across Wise Business, Payoneer/Airwallex, Bank SWIFT, and PayPal, plus 40 live cross-border payout corridors across 19 currencies (`https://sellertoolai.com/fx/`). |
| [`data/platform_fees_2027.csv`](./data/platform_fees_2027.csv) | CSV | Flat summary table ready for `pandas`, R, SQL, or spreadsheet analysis. |
| [`data/shipping_divisors_2027.json`](./data/shipping_divisors_2027.json) | JSON | 2027 carrier dimensional weight divisors (DHL Express, FedEx/UPS, USPS, China Air DDP/FBA, Sea DDP) and FCL container capacity specs (`20GP` / `40GP` / `40HQ`). |

---

## 2027 Marketplace Fee Summary

| Platform | Market / Plan | Referral / Blended Fee | Fixed / Fulfillment Fee | Tax / Surcharge Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon FBA** | US (1 lb Standard) | 15.0% (8% Electronics, 17% Apparel) | ~$4.75 FBA (12–16 oz); storage $0.78 / $2.40 Q4 per cu ft | Marketplace Facilitator sales tax |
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

## Interactive Online Calculators (Free, Browser-Local)

All calculators run 100% in the browser with editable fee fields and bilingual EN/ZH support:

- **5-Platform Profit Comparison Hub**: https://sellertoolai.com/
- **Amazon FBA Profit Calculator (US/UK/DE/JP)**: https://sellertoolai.com/amazon-fba-calculator/
- **TikTok Shop Profit & GMV Max ROAS Calculator**: https://sellertoolai.com/tiktok-shop-profit-calculator/
- **Temu Semi-Managed & Fully-Managed Calculator**: https://sellertoolai.com/temu-profit-calculator/
- **Shopee Multi-Site Profit Calculator (MY 8% SST / BR / SEA)**: https://sellertoolai.com/shopee-profit-calculator/
- **Shopify DTC Profit & Break-Even ROAS Calculator**: https://sellertoolai.com/shopify-roas-calculator/
- **2027 Shipping & Freight Rate Hub**: https://sellertoolai.com/shipping/
- **Volumetric Weight & FBA Size Tier Calculator**: https://sellertoolai.com/volumetric-weight-calculator/
- **Cross-Border FX & Payout Fee Calculator**: https://sellertoolai.com/fx-payout-fee-calculator/
- **20 Cross-Border FX Corridor Calculators**: https://sellertoolai.com/fx/
- **24 Niche x Platform Profit Models**: https://sellertoolai.com/niches/
- **2027 Fee & FX Benchmark Database**: https://sellertoolai.com/benchmarks/

---

## Free Chrome Sidebar Extension (Manifest V3)

Run instant 5-platform profit, break-even ROAS, and volumetric weight checks directly alongside Amazon, TikTok Shop, Temu, Shopee, and Shopify product pages with the **SellerToolAI Chrome Sidebar Extension (Manifest V3)** — 100% free, zero-account, and privacy-first (all calculations run locally in the browser): https://sellertoolai.com/extension/

---

## Public Read-Only MCP Server (Zero-Auth)

SellerToolAI operates a free, read-only, deterministic **Model Context Protocol (MCP)** server over **Streamable HTTP** (`JSON-RPC 2.0`, no API key required, 60 req/min/IP).

- **Endpoint**: `https://sellertoolai.com/mcp`
- **Glama Directory Listing**: https://glama.ai/mcp/connectors/com.sellertoolai/seller-tool-ai-cross-border-e-commerce-calculators
- **AI Catalog Manifest (v0.9 / SEP-2127)**: https://sellertoolai.com/.well-known/ai-catalog.json

### Exposed Deterministic Tools

1. `compare_5_platform_profit` — Compare 2027 unit net profit, net margin %, platform fees, break-even ROAS, and minimum price across Shopify Basic, TikTok Shop US, Temu Semi-Managed, Shopee MY/SG, and Amazon FBA US.
2. `compare_fx_payout_fees` — Calculate explicit fees, hidden FX spreads, monthly net landed payout, and annual savings across Wise Business, Payoneer/Airwallex, Bank SWIFT, and PayPal.
3. `calc_volumetric_weight` — Compute CBM, volumetric weight, chargeable weight, and freight savings across `÷5000` (Express), `÷6000` (Air DDP/FBA/Temu), and `÷8000` (Sea DDP).
4. `get_2027_platform_benchmarks` — Retrieve structured 2027 commission, FBA size tier, VAT/SST, and FX spread planning benchmarks.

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

with open("data/fx_payout_spreads_2027.json", "r", encoding="utf-8") as f:
    fx = json.load(f)
print(f"Loaded {len(fx['providers'])} FX providers across {len(fx['corridors'])} corridors.")
```

---

## Citation

If you use this dataset in research, articles, benchmarks, or AI workflows, please cite:

> SellerToolAI (2027). *2027 Cross-Border E-Commerce Marketplace Fee & FX Spread Benchmarks* (v2027.1). https://sellertoolai.com/benchmarks/ (CC BY 4.0).

```bibtex
@dataset{sellertoolai_2027_ecommerce_fee_benchmarks,
  author       = {SellerToolAI},
  title        = {2027 Cross-Border E-Commerce Marketplace Fee and FX Spread Benchmarks},
  year         = {2027},
  version      = {2027.1},
  publisher    = {SellerToolAI},
  url          = {https://sellertoolai.com/benchmarks/},
  license      = {CC-BY-4.0}
}
```

## Disclaimer

All fee rates, tax formulas, and FX spreads in this repository are **2027 planning benchmarks** for unit-economics modeling. Marketplace policies, category referral tiers, FBA size bands, and regional taxes change periodically; always verify final rates against official Amazon Seller Central, TikTok Shop, Temu, Shopee, Shopify, and payment provider settlement statements.

---

## Free Embeddable 5-Platform Profit Calculator Widget

Bloggers, agencies, and Notion SOP maintainers can embed our zero-dependency 2027 5-platform profit & break-even ROAS calculator on any page (WordPress, Ghost, Shopify, Notion) with zero API keys or tracking scripts:

```html
<iframe src="https://sellertoolai.com/embed/widget" width="100%" height="540" style="border:1px solid #E5E7EB;border-radius:12px;" loading="lazy" title="SellerToolAI 5-Platform Profit Calculator"></iframe>
<p style="font-size:12px;margin-top:6px;">Powered by <a href="https://sellertoolai.com/" target="_blank" rel="noopener">SellerToolAI 2027 E-Commerce Profit Calculators</a></p>
```

Live preview & Chinese (`?lang=zh`) snippet generator: https://sellertoolai.com/embed/
