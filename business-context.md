# Business Context — single source of truth

**Last updated: 2026-12-13.** Supersedes every earlier version.

## The business

A new **South-Africa-only** ecommerce brand. Brand name not yet chosen.

The owner is based in **Cape Town** and also runs **Scaleable**, a Meta ads agency — so he knows Meta advertising well. Don't explain ad basics.

### What changed, and when

**Tag & Tidy is scrapped** (2026-12-13). The previous model — US-only, single label-printer product, CJdropshipping fulfilment, USD on PayPal — is finished. Do not price, plan or write against it.

## The model now

- **Market: South Africa only.** No US market in scope.
- **Fulfilment: own stock.** Inventory is imported to him in Cape Town in bulk, and he fulfils every order himself via **Aramex Store-to-Door**. This is not cross-border dropshipping.
- **Supplier: Temu for validation, Alibaba/1688 for bulk.** Temu is retail pricing with no volume break, no custom packaging and no SKU stability — and Temu ships to SA consumers directly at the same price, so customers can undercut the store from its own supplier. Use Temu for a sample and a first 20–50 units only.
- **Ad channel: Meta** (Facebook + Instagram), sole channel.
- **Platform: Shopify.**

## What the product must be

Set by the owner, 2026-12-13:

1. **A consumable** — something that genuinely runs out, so customers return to buy again. Repeat purchase is a selection criterion, not an afterthought. Any product research must model returning-customer economics (LTV), not just first-order margin.
2. **Value delivered through a multi-buy deal** — "pay 2 for less" — while still profiting on the bundle.
3. **Capable of becoming a recognisable brand**, not a one-product store.

## Cost structure

### Fulfilment
**Aramex Store-to-Door: ~R90–R100 flat per parcel.** Road, not next-day. R1,000 GIT cover. **The item must physically fit inside the plastic sleeve** — a hard filter on product size.

Because it is charged per *parcel* and not per unit, multi-unit bundles spread it. On a single cheap item it can be 30–40% of revenue; across a 4-pack, under 15%. **The multi-buy discount is partly funded by shipping leverage**, not pure margin give-away.

### Import
- Duty varies by HS code — check per product. Water filtering/purifying under **HS 8421.21 is free of general duty**.
- VAT: `[(customs value + 10%) + duty] x 15%`
- **NOT VAT-registered — confirmed 2026-12-13.** Input VAT is therefore **not** recoverable, and all landed costs and margins in the reports are computed on that basis. They are correct as they stand.

### Payments — CONFIRMED 2026-12-13: Yoco

**Yoco Core plan** (no monthly fee): **2.95% + R2.00 per transaction, excl. VAT.**
With 15% VAT on the fee that is an effective **3.39% + R2.30**.

**Shopify adds 2% on top** — Shopify Payments is not available in South Africa, so every third-party gateway carries the Basic-plan surcharge.

**Total cost of taking money: ~5.39% + R2.30 per order.**

Plan notes:
- Yoco Plus (R249/mo, 2.85%) only pays for itself above ~R249,000/month in card revenue. Stay on Core.
- Shopify Grow cuts the surcharge from 2% to 1%, costing roughly R716/month more. Break-even is about **R71,600/month revenue** — upgrade at that point, not before.
- International cards cost 3.50% + R2.00 on Core. Irrelevant while SA-only.

### FX
USD/ZAR mid-market **R17.45** at 5–6 Dec 2026. Cost at **R17.90** to cover bank spread. Re-check before any new pricing work.

## Thresholds

- **No-go:** gross margin before ads under about **R250**, or under **60%**.
- Given Aramex at ~R95 flat, the realistic **retail floor is around R550 per order**.
- Perceived value must be at least **3x landed cost**.
- Break-even CPA = gross margin before ads.

## Assumptions in force (owner has not confirmed)

- First bulk import budget: **R10,000–R30,000** (~100–200 units)
- Target bundle order value: **R550–R900**

## Current product under evaluation

**15-stage filtered showerhead + replacement cartridge system.** Razor-and-blade: 3-month cartridge life means ~4 repeat purchases a year.

Scored **29/35 — GO with one structural condition**: if the cartridge is a standard universal size, customers refill with R68 generics and the repeat-purchase model collapses. Launch on subscription convenience; budget toward a proprietary housing.

Full research: `reports/product-researcher/2026-12-13-sa-consumable-shower-filtration.md`

### Claim discipline for this product
Defensible: **chlorine reduction**. Not defensible: hair loss, curing anything, or removing calcium/magnesium (no shower filter does — hardness stays). Health claims risk ASA complaints and Meta rejections.

## Open items

3. SA review data — Takealot could not be reached in research; review counts, ratings and complaint themes are unverified
4. Real Alibaba quotes for head and cartridge, and whether the cartridge is proprietary
5. Brand name

## VAT strategy — decided 2026-12-13

**Status: not registered.** Correct for now, and worth staying that way deliberately.

**2026 thresholds** (changed 1 April 2026 — older advice citing R1m / R50,000 is out of date):
- **Compulsory registration: R2.3 million** in taxable supplies over any consecutive 12-month period
- **Voluntary registration: R120,000** per annum

**Do not register voluntarily.** This is a B2C business, so customers cannot reclaim VAT. Registering would mean remitting 15/115 of each sale — **R117 on an R899 order** — while recovering only about **R40** of input VAT on landed cost and gateway fees. Net cost of voluntary registration: **about R77 per order**, unless prices rise 15% and take the conversion hit.

**The ceiling to plan for:** at a blended order value around R800, R2.3 million is roughly **2,875 orders a year, or about 240 a month**. Registration becomes compulsory above that.

**When that day comes:** the real hit is ~R77 per order, not the full R117, because input VAT becomes recoverable at the same time. Budget for a price review rather than a margin shock.
