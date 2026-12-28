# Beauty & Personal Care — Temu sourcing screen (pre-browser)

**Market: South Africa only.** Owner based in Cape Town, Aramex Store-to-Door fulfilment, own stock.
**Date: 2026-12-28.** Role: product-researcher. Status: **research partially blocked — see Flags.**

---

## 1. What I could not do, and why it matters

This session runs in a cloud container with no connection to the owner's computer, so:

- **Temu could not be opened.** `temu.com` is refused by this session's network policy (HTTP 403, connect_rejected).
- **Takealot could not be opened.** `takealot.com` refused the same way.
- **The owner's Chrome could not be driven.** No machine is attached to this session.

Therefore **nothing in criteria 2, 4, 5, 6 or 7 is verified for any specific product.** No Temu price, no SA review count, no units-sold figure, no creative inspection, no Takealot absence check. Candidates in §6 are **hypotheses to test**, not findings.

---

## 2. FX rate — required by CLAUDE.md rule 3

| Item | Value | Source & date |
|---|---|---|
| USD/ZAR mid-market | **R17.79** | Trading Economics, 28 Dec 2026 (17.7944, +0.34% on session) |
| BoE 4pm London fix | R17.8148 | 23 Dec 2026 |
| Dec 1–23 average | R17.5742 | Bank of England |
| **Costing rate (use this)** | **R18.30** | mid + 2.9% bank spread buffer |

**The rand has weakened since business-context.md was written.** That file uses R17.45 mid / R17.90 costing from 5–6 Dec 2026. Mid is now R17.79 — **the rand is 1.9% weaker in three weeks**, and down 6.8% over 12 months. Every landed cost in the shower-filtration report is understated by roughly 2%.

---

## 3. Import duty — beauty & personal care is a *worse* category than filtration

This is the single most important cost finding, and it cuts against the niche.

The shower-filter thesis worked partly because **HS 8421.21 (water filtering) is free of general duty**. Chapter 33 is not.

| HS | Goods | Reported SA general duty | Confidence |
|---|---|---|---|
| 3304.99 | Beauty / make-up / skin-care preparations | **20%** (one source); 10%, 15%, and 0% also reported | **Conflicting — unverified** |
| 3304.10 | Lip make-up | 20% | Unverified |
| 3304.30 | Manicure / pedicure preparations | within Ch 33 10–20% band | Unverified |
| 3305.10 | Shampoo | 20% | Unverified |
| 3305 | Hair preparations | 5%–20% MFN | Unverified |
| **8510.20 / 8510.30** | **Hair clippers / hair-removing appliances** | **Free** | Unverified (one broker site) |

Every figure above comes from customs brokers and calculator sites, **not from SARS**. They contradict each other, and several say the rate depends on the 8-digit line SARS assigns. **No duty rate here is safe to price against.** The SARS Tariff Book (Schedule 1 Part 1, Chapter 33 and Chapter 85) is the only authority, and `sars.gov.za` is also blocked from this session.

### The strategic read

If Chapter 33 really does carry up to 20% duty while Chapter 85 appliances are free, then within beauty & personal care the right product shape is:

> **An appliance (Ch 85) whose consumable refill is a part or blade (Ch 85/82), not a cosmetic formulation (Ch 33).**

That shape also dodges a second cost the niche carries, below.

---

## 4. Regulatory load — the hidden cost of "beauty"

Cosmetic *formulations* sold in South Africa fall under the **Foodstuffs, Cosmetics and Disinfectants Act 54 of 1972**. Reported obligations on the **importer** (commercial sources, mixed dates — verify with the National Department of Health and the NRCS):

- Label must carry the SA importer/distributor's **name and street address**, batch number, expiry, full ingredients, metric net contents; product name ≥ 4 mm on the main panel (GNR 2567 of 1985).
- A **product information file** per cosmetic, kept before the product goes to market and accessible at the label address.
- Possible **NRCS Letter of Authority** under compulsory specification **VC 8054**, with **SANS 1557** and **SANS 10146**.
- Claims must be **substantiated by scientific evidence**.
- Inadequately labelled goods are **stopped at customs**.

A device with replaceable blades or heads carries none of this. A serum, cream, gel or shampoo carries all of it — on top of 20% duty and on top of the claim discipline already in CLAUDE.md.

**Call: avoid cosmetic formulations for product #1.** Not because they can't work, but because a first import of 100–200 units should not also be a regulatory project.

---

## 5. The margin maths — and a problem with the current thresholds

Per-order cost stack, from business-context.md:

- Payment (Yoco Core + Shopify 2% surcharge): **5.39% + R2.30**
- Aramex Store-to-Door: **R95 flat per parcel**
- Input VAT: **not recoverable** (not VAT-registered)

For landed cost `L` and retail price `P`:

```
Gross margin before ads = P − L − (0.0539 × P + 2.30) − 95
                        = 0.9461P − L − 97.30
```

### Worked example — device + 3 refills at R699

| Line | Maths | Value |
|---|---|---|
| Revenue | bundle price | R699.00 |
| Landed COGS | R120 device + 3 × R35 refill | −R225.00 |
| Payment | 699 × 0.0539 + 2.30 | −R39.98 |
| Aramex | flat | −R95.00 |
| **Gross margin before ads** | | **R339.02** |
| **Margin %** | 339.02 / 699 | **48.5%** |

Clears the **R250** gate. **Fails the 60% gate.**

### The thresholds are internally inconsistent

business-context.md asks for **both** "60% margin" **and** "perceived value at least 3x landed cost". Solve for when 3x clears 60%:

```
P = 3L  →  0.9461(3L) − L − 97.30 ≥ 0.6(3L)
        →  2.8383L − L − 97.30 ≥ 1.8L
        →  0.0383L ≥ 97.30
        →  L ≥ R2,540
```

**At any landed cost below R2,540, a 3x markup cannot produce a 60% margin.** The R95 Aramex charge and the 5.39% gateway eat the difference. The two rules only agree on products far more expensive than this business is buying.

### The multiple actually required

Required markup `m` to clear 60% after Aramex and Yoco:

```
m ≥ (L + 97.30) / (0.3461 × L)
```

| Landed cost L | Required markup | Resulting price |
|---|---|---|
| R145 | **4.83x** | R700 |
| R200 | **4.29x** | R858 |
| R250 | **4.01x** | R1,003 |
| R300 | **3.83x** | R1,149 |

**Recommendation to the lead: replace "3x landed cost" with "4.5x landed cost" as the working rule**, or accept ~48–50% as the real gate at R550–R900 AOV. As written, the two thresholds cannot both be met.

**Corollary — the COGS ceiling.** At the R699 target bundle price, landed COGS must be **≤ R145** to clear 60%:
`0.9461 × 699 − L − 97.30 ≥ 0.6 × 699` → `L ≤ R144.62`.

---

## 6. Candidate shapes — UNVERIFIED, for testing in the browser

Ranked by fit to the *structural* criteria I can reason about without Temu. **No sales, review or retail-presence claim below is verified.**

| # | Candidate | Consumable | Sleeve fit | Ch 33 risk | Local retail risk |
|---|---|---|---|---|---|
| 1 | **Electric callus / hard-skin remover + replacement roller heads** | Roller heads, ~monthly | Good | None (Ch 85) | Medium |
| 2 | **Facial hair remover / dermaplaner + replacement blades** | Blades, 3–4 weeks | Good | None (Ch 85) | **High** |
| 3 | **Wax-bead hair removal kit (warmer + bead refills)** | Beads, pure consumable | Warmer is bulky | Beads may be Ch 33 | Medium |
| 4 | **Water flosser + replacement tips** | Tips, ~3 months | Marginal | None | **High** |
| 5 | **Gel nail kit (lamp + gel refills, drill bits)** | Gel + bits | Good | **Yes — 3304.30** | **High** |
| 6 | **LED teeth whitening kit + refill gel** | Gel, strong repeat | Good | **Yes + SAHPRA/claims** | **High** |

**Shortlist to test first: #1, then #3.** Both are genuine razor-and-blade, both solve a real stated problem, and #1 sits cleanly in Chapter 85 with no cosmetic labelling burden. #2 is the obvious Temu bestseller and almost certainly the most saturated — worth checking precisely because the owner's criterion 5 would likely kill it.

Rejected before testing: electric toothbrush + heads (Oral-B and Philips own Clicks, Dis-Chem and Takealot — no room), derma rollers (injury and claim risk), anything sold as a serum or cream (§4).

---

## 7. The problem with sourcing from Temu at all

business-context.md already says it, and new evidence makes it worse:

> "Temu ships to SA consumers directly at the same price, so customers can undercut the store from its own supplier."

**Temu now operates a South African warehouse.** Items tagged local reportedly arrive in **under two days, some within 24 hours** (2025 report — stock mix may have changed). Non-local items run 10–20 days.

Temu's own published SA window is **8–16 business days** standard, free, plus 1–3 days processing — call it 9–19 business days. Trustpilot reviewers report far worse: one March 2026 review says "**minimum of 30 day PLUS**" to South Africa, with R20 late-delivery compensation. Temu does not include duties; an import fee is shown at checkout.

**What this means for criteria 6 and 7, together:**

- Criterion 6 (lots sold already) and criterion 5 (not on local retail) are in tension with each other on Temu. A Temu top-seller *is* a product SA consumers are already buying — from Temu.
- Criterion 7 (good delivery time to SA) is **not a Temu question at all** under this business model. The owner imports in bulk and ships from Cape Town by Aramex. Temu's delivery time only affects **how long the sample takes to arrive** — 2 to 4 weeks, which is the real cost of validating each candidate.
- **The genuine delivery advantage is the owner's**: Aramex road delivery from Cape Town beats 9–19 business days from Temu. That is a positioning asset, but only for products *not* in Temu's SA local warehouse.

**Therefore the single most important check on any candidate is not Takealot. It is whether Temu itself stocks it locally in South Africa.** If it does, Temu undercuts the store on both price and speed, and the product is dead regardless of how it scores elsewhere.

Use Temu to read demand. Source from Alibaba/1688, as business-context.md already directs.

---

## 8. Screening scorecard

Owner's 8 criteria merged with business-context.md's gates. Score each candidate out of 40; **any hard gate failed is an automatic no-go regardless of total.**

| # | Criterion | Hard gate | Score 0–4 |
|---|---|---|---|
| 1 | Solves a stated problem | — | |
| 2 | SA reviews exist on Temu | — | |
| 3 | Landed cost ≤ R145 at R699 bundle | **YES** | |
| 4 | White-background creatives usable | — | |
| 5 | Absent from Takealot / Amazon.co.za / Clicks / Dis-Chem | — | |
| 6 | High Temu sales volume | — | |
| 7 | **Not in Temu's SA local warehouse** | **YES** | |
| 8 | GM before ads ≥ R250 | **YES** | |
| 9 | Consumable refill, ≤ 3-month life | **YES** | |
| 10 | Fits the Aramex plastic sleeve | **YES** | |
| 11 | Not a Ch 33 cosmetic formulation | — | |
| 12 | Bundle lands R550–R900 | — | |
| 13 | Brandable beyond one SKU | — | |

---

## Flags for the lead

1. **Blocked: no browser.** Temu, Takealot and sars.gov.za are all refused by this session's network policy, and no machine is attached, so the owner's Chrome cannot be driven. Criteria 2, 4, 5, 6 and 7 are unverified for every candidate. Needs Remote Control connected, or the session run locally.
2. **Thresholds conflict.** "60% margin" and "3x landed cost" are mathematically incompatible below R2,540 landed cost (§5). business-context.md needs amending — suggest 4.5x, or drop the stated gate to 48–50%.
3. **FX is stale in business-context.md.** R17.45 → now R17.79 mid. Costing rate should move R17.90 → R18.30. The shower-filtration report's landed costs are ~2% light.
4. **No duty rate in this niche is verified.** Chapter 33 estimates range 0%–20% across sources. Pricing cannot be finalised without the SARS Tariff Book or a broker's written classification. This is a bigger unknown than it was for the shower filter, where 8421.21 was confirmed free.
5. **Cosmetics carry a regulatory burden the previous product did not** — importer labelling, product information file, possible NRCS Letter of Authority under VC 8054. Outside my lane; needs a compliance view before any Ch 33 product is ordered.
6. **Open item 3 from business-context.md is still open.** SA review data remains unverified, now for the same reason — Takealot is unreachable.
7. **Shower-filtration decision not revisited.** This brief opens a new niche; business-context.md still lists the 15-stage showerhead as the product under evaluation at 29/35 GO. The owner should say whether beauty & personal care replaces that or runs alongside it.
