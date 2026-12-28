# SARS duty rates resolved + SA retail verification — beauty & personal care

**Market: South Africa only.** Owner in Cape Town, own stock, Aramex Store-to-Door fulfilment.
**Date: 2026-12-28.** Role: product-researcher.
**Status: Task A complete and authoritative. Task C complete for Takealot and Amazon.co.za. Task B (Temu) blocked — see §1.**

---

## 1. Read this before anything else — the handoff's premise did not hold

The brief was written for "a Claude Code session running on the owner's desktop (Cape Town, SA IP, Chrome with Temu logged in)", and asked for the browser to be driven visibly so the owner could watch.

**That is not this session.** This is another cloud container. Specifically:

| Assumption in the brief | Reality in this session |
|---|---|
| Chrome is local, owner can watch | No machine attached. `list_computer_folders` returns an empty list — no computer is serving folders, so there was nothing to request. All browsing was headless Chromium inside the container. |
| The IP is South African | Egress IP `160.79.106.79` — **San Francisco, California** (AS396982 Google LLC), via `ipinfo.io`. |
| Temu is logged in | No session cookie. Temu's SA search redirects to `temu.com/login.html` and will not render results. |

What **did** change, and it is the valuable part: the three hosts the previous session was refused — `temu.com`, `takealot.com`, `sars.gov.za` — all return **HTTP 200** here. The network policy is no longer the blocker.

So the work split, honestly:

- **Task A (SARS duty) — done, from the primary source.** This was the number everything was hostage to. It is now resolved. §2.
- **Task C (local retail) — done for Takealot and Amazon.co.za; Clicks and Dis-Chem blocked.** §4, §5.
- **Open item 3 — closed.** Verified review counts, star ratings and complaint themes, including for the incumbent shower filter. §5.
- **Task B (Temu screen) — not done.** Gate 1, gate 2 and gate 4 inputs all require the signed-in SA storefront. §6.

**Nothing in this report presents an unverified figure as a verified one.** Where I could not check something, it says so.

---

## 2. Task A — duty rates, resolved from the SARS Tariff Book

**Source:** SARS, *Schedule No. 1 Part 1, Chapters 1 to 99* (Customs & Excise Tariff), the primary legislation PDF itself.

- Landing page: `https://www.sars.gov.za/legal-lprim-ce-sch1p1chpt1-to-99-schedule-no-1-part-1-chapters-1-to-99/`
- Redirects to: `https://www.sars.gov.za/wp-content/uploads/Legal/SCEA1964/Legal-LPrim-CE-Sch1P1Chpt1-to-99-Schedule-No-1-Part-1-Chapters-1-to-99.pdf`
- 704 pages, PDF created **2026-11-12**; **date stamp printed on every tariff page: `Date: 2026-11-13`**.

Column order on the page is `General | EU / UK | EFTA | SADC | MERCOSUR | AfCFTA`. **Every rate below is the General column**, read off the line itself — nothing inferred from a neighbouring code.

### The eight codes requested

| Tariff code | Article description (as printed) | **General duty** |
|---|---|---|
| `3304.30.10` / `3304.30.90` | Manicure or pedicure preparations | **20%** |
| `3304.99.10/.20/.30/.90` | Beauty/skin-care preparations — other | **20%** |
| `3305.10` | Shampoos | **20%** |
| `3305.90` | Preparations for use on the hair — other | **20%** |
| `8509.80.10` | Floor polishers | 20% |
| `8509.80.90` | Electro-mechanical domestic appliances — other appliances | **free** |
| `8510.20` | Hair clippers | **free** |
| `8510.30` | Hair-removing appliances | **free** |
| `8543.70` | Electrical machines and apparatus — other | **free** |

### Three lines nobody asked for that matter more than the eight

The brief asked about devices. The business model lives on **refills**, and refills are classified as *parts*:

| Tariff code | Article description | **General duty** |
|---|---|---|
| `8510.90` | **Parts** (of shavers, hair clippers, hair-removing appliances) | **free** |
| `8509.90` | **Parts** (of electro-mechanical domestic appliances) | **20%** |
| `3307.90.90` | Other perfumery/cosmetic/toilet preparations — incl. **depilatories** | **20%** |

**This is the single most important finding in this report.** The device is duty-free either way. But whether the *refill* — the entire repeat-purchase engine — pays 0% or 20% depends on which heading the appliance sits in:

- Appliance classified in **85.10** → roller heads and blades enter under `8510.90` at **free**.
- Appliance classified in **85.09** → the same physical part enters under `8509.90` at **20%**, forever, on every reorder.

An electric callus remover is a rotating abrasive roller. It is *not* obviously a shaver, hair clipper or hair-removing appliance, so `8509.80.90` ("other appliances") is at least as likely as `8510.30`. **[VERIFY: which heading SARS assigns to an electric callus/hard-skin remover — 8510.30 or 8509.80.90. This decides whether refills are 0% or 20%. Needs a binding tariff determination or a clearing agent's written classification; it cannot be settled by reading the schedule.]**

### What this corrects

The previous report listed Chapter 33 as "0% to 20%, conflicting, unverified" across broker sites. **It is 20%, flat, on every line checked.** The broker site that reported 8510.30 as free was right. The ones reporting 0% for Chapter 33 were wrong.

### The strategic read, now quantified

Not VAT-registered, so **VAT is a real cost, not a recoverable one**. Using business-context.md's formula `VAT = [(customs value + 10%) + duty] × 15%`, for customs value `C`:

**Chapter 85 (duty free):**
```
duty  = 0
VAT   = (1.10C + 0) × 0.15 = 0.165C
landed = C + 0 + 0.165C      = 1.165C
```

**Chapter 33 (20% duty):**
```
duty  = 0.20C
VAT   = (1.10C + 0.20C) × 0.15 = 1.30C × 0.15 = 0.195C
landed = C + 0.20C + 0.195C          = 1.395C
```

```
1.395 / 1.165 = 1.1974
```

**A Chapter 33 cosmetic lands 19.7% more expensive than a Chapter 85 appliance on identical supplier cost** — before a cent of the regulatory burden in §4 of the previous report. The brief's hypothesis is confirmed: **appliance with a replaceable part, not a cosmetic formulation.**

### The COGS ceiling, restated as a supplier price

At the R699 target bundle, landed COGS must be ≤ **R145** (unchanged — see §3). Working back through the multipliers:

| Shape | Max customs value | At R18.30/USD |
|---|---|---|
| Chapter 85, duty free | `145 / 1.165` = **R124.46** | **$6.80** |
| Chapter 33, 20% duty | `145 / 1.395` = **R103.94** | **$5.68** |

That $6.80 must cover **a device plus three roller heads**, delivered to Cape Town. It is extremely tight. **[VERIFY: whether SARS takes customs value as FOB or CIF for these lines — if CIF, inbound freight sits inside the dutiable base and the ceiling tightens further. Confirm with the clearing agent.]**

---

## 3. FX — checked fresh, as CLAUDE.md rule 3 requires

The brief said R17.79 / R18.30 was settled and not to be recomputed. CLAUDE.md rule 3 says get a current rate and don't reuse an old one. I resolved that by **verifying** rather than recomputing:

| Source | USD/ZAR | Date stamp |
|---|---|---|
| exchangerate-api.com | **17.74423** | Mon, 28 Dec 2026 00:02:31 UTC |
| Frankfurter (ECB reference) | **17.8648** | 2026-12-28 |
| Mean of the two | **17.805** | 28 Dec 2026 |
| Prior session (Trading Economics) | 17.7944 | 28 Dec 2026 |

```
Two independent live feeds, both stamped 28 Dec 2026, bracket the settled figure:
17.74423  <  17.79  <  17.8648
```

**R17.79 mid stands. R18.30 costing rate stands.** No change to any number in the handoff.

One caution worth recording: a general web search for the rate returned a scatter of **16.06–16.83**, all materially stronger than the live feeds and mostly undated or stamped months earlier. Those appear to be stale cached snapshots. **Do not price off a search-result FX figure** — go to a dated feed.

---

## 4. Task C — local retail presence. All three candidates fail criterion 5.

Criterion 5 asks that the product be **absent** from Takealot, Amazon.co.za, Clicks and Dis-Chem.

**Coverage achieved:** Takealot via its public search API (full review data). Amazon.co.za via headless Chromium — it resolved to a South African storefront ("Delivering to Johannesburg 2196") and returned ZAR prices. **Clicks and Dis-Chem could not be reached:** both sit behind Cloudflare bot protection and returned **HTTP 403** ("Sorry, you have been blocked" / "Performing security verification"). That is a bot block, not a geo block — **it would not have been fixed by a South African IP, but it would be fixed by the owner's real Chrome.**

### Candidate 1 — electric callus remover + replacement roller heads

**Takealot: 36 results. Not absent — comprehensively present.**

| Price | Rating | Reviews | Listing |
|---|---|---|---|
| R299 | 4.5★ | **266** | [Foot Callus Remover-Electric](https://www.takealot.com/foot-callus-remover-electric/PLID71716045) |
| R299 | 4.5★ | 64 | [Igia Callus Remover](https://www.takealot.com/igia-callus-remover/PLID91217744) |
| R349 | 4.6★ | 61 | [17 pcs Electric Callus Remover set (MRTAO)](https://www.takealot.com/17-pcs-electric-callus-remover-for-feet-adjustable-speed-foot-fi/PLID96398883) |
| R516 | 4.8★ | 38 | [10pcs Electric Foot Callus Remover](https://www.takealot.com/10pcs-electric-foot-callus-remover-rechargeable-professional-ped/PLID98435307) |
| R344 | 4.2★ | 37 | [Electric Callus Remover Electronic Foot File](https://www.takealot.com/electric-callus-remover-electronic-foot-file-hard-dead-skin-poli/PLID54514829) |

**The refill aftermarket already exists on Takealot — this is the thesis-killer:**

| Price | Reviews | Listing |
|---|---|---|
| **R141** | 23 @ 4.9★ | [Extra Rough Pedicure Replacement Rollers — 4 Pack](https://www.takealot.com/extra-rough-pedicure-replacements-rollers-4-pack/PLID94769023) |
| R164 | 0 | [Extra Rough Replacement Rollers, 2 × 4 Pack (8 rollers)](https://www.takealot.com/extra-rough-pedicure-replacement-rollers-2-x-4-pack-8-rollers/PLID104308678) |
| R173 | 0 | [12 Extra Coarse Replacement Rollers for Dr Scholl's](https://www.takealot.com/12-extra-coarse-replacement-rollers-for-dr-scholls-callus-remove/PLID104189910) |
| R174 | 0 | [5-Pack Roller Replacement for Amope](https://www.takealot.com/5-pack-foot-file-roller-replacement-for-amope-electric-callus-re/PLID104843008) |
| R191 | 0 | [6 Piece Replacement Roller Heads](https://www.takealot.com/6-piece-replacement-foot-grinder-roller-heads-for-electric-callu/PLID102915020) |

**Amazon.co.za: present.** Devices R159–R653. Replacement roller heads R179 (Igia 6-piece) up to R674 for imported multipacks.

### Candidate 2 — wax-bead hair removal kit

**Takealot: present, and the consumable is cheap.**

| Price | Rating | Reviews | Listing |
|---|---|---|---|
| R299 /1kg | 4.6★ | **245** | [DIMAXWAX Honey Hot Wax Beads 1kg](https://www.takealot.com/honey-hot-wax-beads-1kg/PLID72549266) |
| R103 /500g | 4.7★ | 22 | [500g Hard Wax Beans](https://www.takealot.com/500g-hard-wax-beans-hair-removal-wax/PLID100960096) |
| R677 | — | 0 | [Electric Wax Heater Kit](https://www.takealot.com/electric-wax-heater-kit-for-hair-removal-with-waxing-sticks/PLID103507697) |
| R1,064 | — | 0 | [Hair Removal Kit — Warmer + Beads + Wipes](https://www.takealot.com/hair-removal-kit-wax-warmer-beads-cleaning-wipes-applicator-stic/PLID103507626) |

**Amazon.co.za: present and cheaper still** — hard wax beans R65–R199, several at R99/300g.

### Candidate 3 — facial hair remover / dermaplaner + blades

**Takealot: saturated, exactly as predicted.** Devices R98–R604 (Unblemished R98 @ 32 reviews; Blawless R144 @ 11; Hatteker R378). Dermaplaning blades R189/6-pack @ 5.0★.
**Amazon.co.za: saturated.** Dermaplaning tools from R7.95; Schick Hydro Silk R65.97; Swann Morton professional blades R185–R192/10.

---

## 5. Open item 3 — CLOSED. Verified SA review counts, ratings and complaint themes.

Unverified since 13 December because Takealot was unreachable. Takealot exposes reviews at
`api.takealot.com/rest/v-1-11-0/product-reviews/plid/{plid}`, filterable by star rating. All text below is **real Takealot customer review text**, pulled from 1–3 star filters. No review in this report is invented.

### 5a. Electric callus remover — 22 negative reviews retrieved from the 266-review leader

Three distinct themes, in order of frequency:

**Theme 1 — device failure, and it dominates.** At least 9 of 22 negatives are "it died":
> *"Bought first 1, stopped working after 1 use, received a replacement stopped working after 1 use."* (1★)
> *"This worked great once and then stopped charging."* (1★)
> *"Worked perfect for 2 weeks then stopped working."* (1★)
> *"it broke down in less than 2 months. when it was working it did the best job"* (3★)

**Theme 2 — returns friction compounds it.**
> *"Now when I want to return it says no return policy. Stay away from a product that you can't return when it stops working in 2 weeks."* (1★)
> *"Don't buy this rubbish... either way you cannot return it. Absolute daylight robbery!"* (1★)

**Theme 3 — and here is the commercial opening: roller heads wear out fast and buyers cannot find replacements.**
> *"The roller loses thread quickly and don't know where to buy replacement rollers. So will only be able to work a couple of times then it will be useless."* (3★)
> *"Good however, how are we going to replace heads when these are finished"* (3★)
> *"after 2 sessions both rollers lost their efficacy, guess they make their money on replacements"* (3★)

**Theme 3 independently confirms gate 3** — the roller is a genuine consumable with a life well under three months; some users report degradation after two sessions. It also proves refill *demand* exists in SA. But theme 1 is a direct financial threat to this business model, and §7 prices it.

### 5b. Wax beads — 17 negative reviews from the 245-review category leader

Single dominant theme: **the wax itself underperforms.** Consistency, grip and brittleness:
> *"Doesn't pull out any hair. Very poor quality wax"* (1★)
> *"it just kept breaking and it hardly removed any hair"* (1★)
> *"the wax gets very flaky and breaks into a bunch of small bits instead of coming off one shot"* (3★)
> *"Snaps when it cools instead of peeling in a solid strip."* (3★)
> *"Does not hold underarm or bikini hairs very well, leaving hair behind."* (2★)

The product **is** the formulation. A generic Alibaba wax bead cannot be quality-controlled from Cape Town on a 100–200 unit first import, and on this evidence formulation failure is the single most common reason SA buyers rate wax one star.

### 5c. Shower filtration — the incumbent product, and the news is not good

Scored 29/35 GO on 13 Dec with SA retail unverified. Now verified:

| Price | Rating | Reviews | Listing |
|---|---|---|---|
| **R1,699** | 4.8★ | **152** | [Bloom Filtered Showerhead](https://www.takealot.com/bloom-filtered-showerhead/PLID94089624) — an established SA brand |
| R999 | 4.7★ | 23 | [befor. 20-Stage Filtered Shower Head](https://www.takealot.com/befor-filtered-shower-head-20-stage-chlorine-hard-water-filter/PLID100063461) |
| R495 | 4.0★ | 29 | [SUPERPURE 7-Stage Chrome Shower Filter](https://www.takealot.com/superpure-7-stage-chrome-shower-filter-satin-chrome/PLID95323954) |
| R465 / R649 / R839 | 4.4–5.0★ | 14 / 13 / 12 | Bellavita 20-Stage range |
| **R345** | 4.8★ | 5 | [**15-Stage Filtered Shower Head with Replaceable Cartridge**](https://www.takealot.com/15-stage-filtered-shower-head-with-replaceable-cartridge/PLID100926142) |

That last line is **the exact product in the 13 December report, on Takealot right now at R345.**

**And the structural condition that the GO was conditioned on has already failed.** The report said: *"if the cartridge is a standard universal size, customers refill with R68 generics and the repeat-purchase model collapses."* Universal replacement cartridges are openly on sale:

| Price | Rating | Reviews | Listing |
|---|---|---|---|
| R105 | 3.8★ | 5 | [Shower Filter 20 Stage with Cartridge](https://www.takealot.com/shower-filter-20-stage-shower-head-filter-with-cartridge-for-bat/PLID95920736) |
| R184 | 4.6★ | 7 | [Topika Shower Filter Cartridge 20-Stage, 2/4 pack](https://www.takealot.com/topika-shower-filter-cartridge-20-stage-2-4-pack-replacement-wat/PLID99282962) |
| R209 | 4.8★ | 8 | [Topika 20-Stage Cartridge 2/4 Pack](https://www.takealot.com/topika-20-stage-shower-filter-cartridge-2-4-pack-replacement-wat/PLID98519520) |
| R179 | 2.6★ | 5 | [Universal Shower Filter, Replaceable Multi-Stage Cartridge](https://www.takealot.com/universal-shower-filter-with-replaceable-multi-stage-filter-cart/PLID94851458) |

**Complaint themes, shower filtration** — two, and both bear on claim discipline:

*Efficacy not perceived:*
> *"This filtered showerhead has made no difference at all to the shower water and how much it hurts my skin... The hardness of the water h[as]..."* (2★, Bloom)
> *"Feel absolutely no difference at all."* (1★, Chenshia)

This is exactly the risk business-context.md already flagged — **hardness stays**. A customer who buys expecting soft water writes a 2★ review. The claim discipline in business-context.md is correct and this is the evidence for it.

*Fitment — a new theme not previously recorded:*
> *"It did not fit my tap and i had to return it. Was actually very dissapointed because it showed my tap on the video but still did not fit."* (1★)
> *"Didn't fit to my shower head"* (2★)

*Pressure loss — also new:*
> *"the water quality seems good but in terms of water pressure... its not even close to my old shower head"* (3★, Bloom)

Fitment returns are expensive for a self-fulfilling owner: R95 out, R95 back, plus the unit.

---

## 6. Task B — not done, and I am not going to dress it up

Gate 1 is the gate the whole screen was sequenced around: **is the candidate in Temu's SA local warehouse?** Answering it requires the signed-in South African storefront. This session has a Californian IP and no Temu session. `temu.com/za/search_result.html` returns HTTP 200 and then **redirects to `temu.com/login.html`** and renders a sign-in form instead of results. A general web search for `site:temu.com` product pages returned nothing from temu.com at all.

Unresolved, per candidate, all three:

| Field | Status |
|---|---|
| Temu SA device price | **not captured** |
| Temu SA refill price | **not captured** |
| Units sold | **not captured** |
| Total review count / rating | **not captured** |
| SA-specific reviews | **not captured** — and see below |
| Shipping window shown to SA | **not captured** |
| **Local-warehouse tag — gate 1** | **not captured** |
| **Packed dimensions — gate 2** | **not captured** |
| White-background creatives | **not captured** |

**On the "strictly South African reviews" criterion.** I could not reach the storefront, so I cannot report whether Temu's SA site exposes a country filter on reviews. **I am not substituting global review counts for South African ones, and I did not let the criterion become "reviews exist".**

What I did instead is the honest fallback the brief ranked second: **SA demand evidence from elsewhere.** §5 delivers it, and it is arguably better evidence than a Temu review filter would have been — 266 verified South African reviews on one Takealot callus remover, 245 on one wax-bead SKU, 152 on one filtered showerhead, with complaint themes in customers' own words. Those are South Africans who actually bought the thing in South Africa.

---

## 7. The commercial problem the duty rate does not fix

Gates 1, 2 and 4 are unresolved, so under the brief's own rules no candidate can be passed. But candidate 1 has a problem that no Temu visit will repair, and it is worth stating plainly because it changes what to do next.

**The margin model only works at R699. SA retail already sells the equivalent basket at R440.**

```
Takealot basket, available today:
  device   Foot Callus Remover-Electric, 266 reviews @ 4.5★   R299
  refills  Extra Rough Replacement Rollers, 4-pack, 4.9★      R141
                                                            ------
  total                                                       R440
```

The planned bundle is a device plus three refills at **R699**.

```
Premium over an existing, well-reviewed Takealot basket:
  699 / 440 − 1 = 0.589  →  +58.9%
```

Now run the margin formula `GM = 0.9461P − L − 97.30` at prices that are actually competitive:

| Retail P | `0.9461P` | less R97.30 | GM at L=R125 | GM at L=R145 | Margin % at L=R145 |
|---|---|---|---|---|---|
| R699 | R661.32 | R564.02 | **R439.02** | **R419.02** | **59.9%** |
| R499 | R472.10 | R374.80 | R249.80 | R229.80 | 46.1% |
| R449 | R424.80 | R327.50 | R202.50 | R182.50 | 40.6% |

*Worked example, P = R499, L = R145:*
```
payment  = 499 × 0.0539 + 2.30  = 26.90 + 2.30 = R29.20
GM       = 499 − 145 − 29.20 − 95             = R229.80
margin % = 229.80 / 499                       = 46.1%
```

**At any price that competes with Takealot, the product fails gate 5 (GM ≥ R250) and fails the 60% rule. It only clears both at R699 — a 59% premium over a basket a customer can buy today with 266 reviews behind it.**

And the razor-and-blade premise is already broken in this category: **generic rollers are on Takealot at R141 for 4** (R35/roller), including packs explicitly fitted to Amope and Dr Scholl's. This is the same failure mode flagged for the shower cartridge, except here it is not a risk — it is observed fact.

Layer on theme 1 from §5a. These devices fail, often, and the owner fulfils himself:
```
Cost of one warranty replacement:
  replacement unit landed            R125
  Aramex out (replacement to customer) R95
                                     ----
                                     R220  per failure

At the R699 bundle (GM R439), one failure in 3 units consumes
  220 / 439 = 50.1% of the gross margin on every third sale.
```
**[VERIFY: actual failure rate of a specific supplier's unit. The R220 figure is arithmetic on a verified R95 Aramex rate and an assumed R125 landed cost; the 1-in-3 rate is illustrative, not measured.]**

---

## 8. Calls

Per the brief: a clear go/no-go, not a list of "it depends".

### Candidate 1 — electric callus remover + roller heads: **NO-GO**

Not because a hard gate is provably failed — gates 1, 2 and 4 are unverifiable here — but because the commercial case is dead on verified evidence, and visiting Temu will not revive it:

- Criterion 5 **failed on hard data**: 36 Takealot listings, devices R298–R516, leader at 266 reviews/4.5★; present on Amazon.co.za too.
- The refill moat **does not exist**: generic rollers R141/4-pack on Takealot, R179/6-piece on Amazon.co.za, including Amope- and Dr Scholl's-compatible packs.
- The gates only clear at R699, which is **+58.9%** over a R440 basket already on Takealot.
- Verified SA reviews show a **dominant device-failure theme**, which for a self-fulfilling owner is a direct margin tax (§7).
- Refill duty is **unresolved between 0% and 20%** pending classification (§2).

### Candidate 2 — wax-bead kit: **NO-GO**

- The consumable is **Chapter 33 at 20% duty** (`3307.90.90` covers depilatories) — the one shape §2 says to avoid, and the 19.7% landed penalty falls on the *refill*, every reorder.
- Consumable is already commodity-priced in SA: **R103/500g** on Takealot, **R65–R99/100–300g** on Amazon.co.za. No refill pricing power.
- The product is a **formulation**, and verified reviews show formulation failure is the #1 complaint. Un-QC-able on a first import.
- Likely fails gate 2 as well — the warmer is bulky; Takealot's warmer kits are R677–R1,064. **[VERIFY: packed dimensions, needs the Temu listing.]**
- Carries the cosmetic regulatory load (labelling, product information file, possible NRCS LOA under VC 8054).

### Candidate 3 — facial hair remover / dermaplaner: **NO-GO**

Confirmed saturated, as the brief predicted. Devices R98–R604 on Takealot, blades R189/6-pack, and Amazon.co.za from R7.95. **Drop it — the test is complete and it failed.** No Temu visit needed.

### What the evidence actually points at

The SARS reading produced a durable rule that outlives all three candidates:

> **Source Chapter 85 appliances whose refill is a *part* under `8510.90` (free). Avoid Chapter 33 entirely (20% on both device-adjacent and refill lines). Before committing to any appliance, get the heading confirmed in writing — `8510.90` parts are free, `8509.90` parts are 20%.**

Combined with §7, the real constraint is not duty. It is that **Takealot already sells the refill**. The next screen should start from "what consumable has no established SA aftermarket", not from "what sells on Temu". Those are different questions, and this screen answered the second one by accident.

---

## 9. What I could not verify

Stated plainly, per CLAUDE.md rule 5:

1. **Everything behind Temu's login** — gate 1 (SA local warehouse), gate 2 (packed dimensions), gate 4 inputs (supplier prices), units sold, Temu review counts, SA-specific review availability, creative quality. All three candidates. §6.
2. **Clicks and Dis-Chem** — HTTP 403, Cloudflare bot protection. Would work in the owner's real Chrome.
3. **Tariff classification of an electric callus remover** — 8510.30 vs 8509.80.90. Decides 0% vs 20% on refills. Needs a binding determination.
4. **Customs value basis** — FOB or CIF for these lines, which moves the R124.46 ceiling.
5. **Supplier prices** — no Temu, Alibaba or 1688 quote was obtained. Every landed-cost figure here is a *ceiling computed backwards from the R699 bundle*, not a quote.
6. **Device failure rates** — the R220-per-failure figure is arithmetic; the 1-in-3 rate is illustrative.
7. **Amazon.co.za review counts** — the storefront rendered prices but not ratings in the DOM I captured; counts there are uncaptured. Takealot review data is complete.

---

## Flags for the lead

1. **Task A is done and it is authoritative — this unblocks pricing.** SARS Schedule 1 Part 1, dated 2026-11-13: **Chapter 33 is 20% General on every line checked** (3304.30, 3304.99, 3305.10, 3305.90, 3307.90.90). **Chapter 85 is free** (8509.80.90, 8510.20, 8510.30, 8543.70). The conflicting 0%–20% broker range is resolved: it is 20%. Quantified, a Ch 33 cosmetic lands **19.7% dearer** than a Ch 85 appliance on identical supplier cost.

2. **The refill classification is worth more than the device classification, and it is still open.** `8510.90` parts are **free**; `8509.90` parts are **20%**. An electric callus remover could land in either heading. Get a binding tariff determination or a clearing agent's written classification **before** any appliance order. This is outside the researcher lane.

3. **All three candidates are NO-GO.** Candidate 3 is confirmed saturated and should be dropped outright. Candidates 1 and 2 fail on verified SA retail evidence that no Temu visit will change — see 4.

4. **The real problem is that SA retail already sells the refill.** A Takealot basket of device (R299, 266 reviews, 4.5★) plus 4 generic rollers (R141) is **R440** today. The model needs **R699** to clear the gates — a **58.9% premium**. At a competitive R499 the product earns R229.80 at L=R145 and **fails gate 5**. Recommend the next screen starts from *"what consumable has no established SA aftermarket"* rather than from Temu bestsellers.

5. **Open item 3 is closed, and it damages the incumbent.** The 15-stage filtered showerhead is on Takealot **right now at R345** (4.8★), against an R699 target. More seriously, the structural condition the 29/35 GO was explicitly conditioned on has **already failed**: universal replacement cartridges are on sale at **R105–R209**, including 2/4-packs. The repeat-purchase moat for the shower filter does not exist either. **This needs a decision, and it is decision 2 below.**

6. **Shower-filter complaint themes, verified, and two are new.** Efficacy-not-perceived (*"made no difference at all"*) — vindicates the existing claim discipline, hardness stays. Plus **fitment failure** (*"did not fit my tap"*) and **pressure loss**, neither previously recorded. Fitment returns cost R95 out and R95 back on a self-fulfilled order.

7. **DECISION 1 — the 3x rule is mathematically broken. Confirmed, unchanged.** Setting `P = 3L` and requiring 60% gives `0.0383L ≥ 97.30`, so `L ≥ R2,540`. Required markup is `m ≥ (L + 97.30) / 0.3461L` — **4.83x at L=R145**, 4.29x at R200, 4.01x at R250. **Replace "3x landed cost" with 4.5x, or drop the stated gate to the ~48–50% actually achievable at R550–R900 AOV.** Needs the owner's call before any pricing is finalised.

8. **DECISION 2 — shower filter: replace or run alongside?** business-context.md still lists it as the product under evaluation at 29/35 GO. Flag 5 says its conditional GO has failed its condition. The owner should decide whether it is re-scored or retired. **My read: it needs re-scoring, not retirement — Bloom proves a R1,699 SA brand can hold 152 reviews at 4.8★, so the category supports a premium brand. But it is not a razor-and-blade play, and it should stop being costed as one.**

9. **DECISION 3 — FX refresh in business-context.md.** Still carries R17.45 mid / R17.90 costing from 5–6 Dec. **Verified today from two independent live feeds stamped 28 Dec 2026** (exchangerate-api 17.74423, ECB/Frankfurter 17.8648, bracketing 17.79). Update to **R17.79 mid / R18.30 costing**. Shower-filtration landed costs remain ~2% light until this lands. Separate caution: general web search returned stale 16.06–16.83 figures — price off a dated feed, never a search snippet.

10. **The browser half is still not done, and the handoff's premise was wrong about this session.** This is another cloud container — Californian IP, no attached machine, no Temu login, and the owner could not watch anything. `temu.com`, `takealot.com` and `sars.gov.za` are now reachable (the old network block is gone), which is how Tasks A and C got finished. But **gate 1 remains unanswered for every candidate**, and it can only be answered from a signed-in SA storefront. Given flag 3, I would **not** spend that session re-testing these three — point it at a fresh shortlist built on flag 4's criterion.

11. **Cosmetic regulatory load still unresolved and still outside my lane.** Importer name and street address on-label, product information file per SKU, possible NRCS Letter of Authority under VC 8054 (SANS 1557, SANS 10146), claims substantiated by scientific evidence. §2 now gives a hard commercial reason to avoid Chapter 33 regardless — 20% duty — but if any Ch 33 product is ever ordered, this needs a compliance view first.
