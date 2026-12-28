# HANDOFF — browser workflow for the beauty & personal care screen

**For: a Claude Code session running on the owner's desktop (Cape Town, SA IP, Chrome with Temu logged in).**
**From: cloud session 2026-12-28, which could not reach temu.com, takealot.com or sars.gov.za.**

Read `business-context.md` and `CLAUDE.md` first. Then
`reports/product-researcher/2026-12-28-beauty-personal-care-temu-screen.md` for the cost model and the
reasoning behind the gates below.

---

## What is already settled — do not redo

| Item | Value |
|---|---|
| USD/ZAR mid, 28 Dec 2026 | R17.79 (Trading Economics) |
| Costing rate to use | **R18.30** |
| Payment cost | 5.39% + R2.30 (Yoco Core + Shopify 2% surcharge) |
| Aramex Store-to-Door | R95 flat per parcel |
| Input VAT | **Not recoverable** — not VAT-registered |
| Margin formula | `GM = 0.9461P − L − 97.30` |
| Landed COGS ceiling at R699 bundle | **R145** |
| Required markup for 60% | **4.0–4.8x landed cost**, not the 3x in business-context.md |

---

## The five hard gates — any one failed is a no-go

Run them in this order. They are sequenced cheapest-kill-first, so a dead candidate dies in two minutes
rather than twenty.

1. **Not stocked in Temu's SA local warehouse.** If Temu delivers it inside South Africa in under ~48
   hours, Temu undercuts the store on price *and* speed, using the store's own supplier. Instant kill.
   This matters more than Takealot. Check for the local / fast-delivery tag on the SA storefront.
2. **Fits the Aramex Store-to-Door plastic sleeve.** Read the packed dimensions off the listing. A rigid
   item that will not go in the sleeve is dead regardless of margin.
3. **Has a genuine consumable refill with a life of 3 months or less.** Blades, roller heads, tips, beads,
   gel. Not "you'll eventually replace the whole unit".
4. **Landed cost ≤ R145** at a R699 bundle. Needs the duty rate — see below.
5. **Gross margin before ads ≥ R250.**

Only then score the soft criteria: SA reviews, creative quality, absence from local retail, sales volume.

---

## Task A — resolve the duty rate (do this first, it gates everything)

The whole cost model is hostage to one unverified number. Three sources disagree and none is SARS.

Open the **SARS Tariff Book, Schedule 1 Part 1**, and read the **General** duty column — not the
EU/UK/SADC/AfCFTA preferential columns — for:

- `3304.99` beauty / make-up / skin-care preparations
- `3304.30` manicure or pedicure preparations
- `3305.10` shampoos
- `3305.90` other hair preparations
- `8509.80` other electro-mechanical domestic appliances, self-contained motor
- `8510.20` hair clippers
- `8510.30` hair-removing appliances, self-contained motor
- `8543.70` other electrical machines with individual functions

Record the rate, the date stamp on the page, and the URL. **Do not infer one code's rate from another's.**

Third-party sources reported Chapter 33 anywhere from 0% to 20%, and 8510.30 as free. If Chapter 85 really
is free while Chapter 33 carries up to 20%, that decides the product shape: **an appliance with a
replaceable part, not a cosmetic formulation.**

---

## Task B — the Temu screen

Work on the **South African** Temu storefront, signed in, so prices, shipping windows and review mix are SA.

Shortlist, in test order:

1. **Electric callus / hard-skin remover + replacement roller heads** — roller heads are a true monthly
   consumable, Chapter 85, sleeve-friendly, and cracked heels are a real SA summer problem.
2. **Wax-bead hair removal kit (warmer + bead refills)** — beads are a pure consumable with high repeat;
   check whether the warmer breaks gate 2, and whether beads fall in Chapter 33.
3. **Facial hair remover / dermaplaner + replacement blades** — almost certainly the most saturated. Test
   it precisely to confirm it fails the local-retail criterion, then drop it.

Rejected before testing, with reasons in the main report: electric toothbrush + heads (Oral-B and Philips
own Clicks, Dis-Chem and Takealot), derma rollers (injury and claim risk), any serum or cream (regulatory
load — see below).

### Capture per candidate

| Field | Note |
|---|---|
| Temu URL | |
| Temu SA price, device | ZAR as shown on SA storefront |
| Temu SA price, refill | |
| Units sold | as displayed |
| Review count, total | |
| **SA reviews specifically** | see caveat below |
| Rating | |
| Shipping window shown to SA | |
| **Local-warehouse tag present?** | **gate 1** |
| Packed dimensions | **gate 2** |
| Refill life | **gate 3** |
| White-background creatives usable? | criterion 4 |
| On Takealot / Amazon.co.za / Clicks / Dis-Chem? | criterion 5 |
| Likely HS code | for Task A |

### Caveat on criterion 2 — read this before promising it

The owner asked for **strictly South African reviews only**. Temu's review system is largely global, and SA
is a newer market with thin local volume. Check whether the SA storefront actually exposes a country filter
on reviews.

**If it does not, say so plainly rather than passing off global reviews as SA ones.** The honest fallbacks,
in order of preference: SA reviews identifiable among the global set; or SA demand evidence from elsewhere
(Takealot review counts on equivalents, local search volume, SA TikTok/Meta ad activity). Do not let this
criterion quietly become "reviews exist".

---

## Task C — the local-retail check (criterion 5)

Search Takealot, Amazon.co.za, Clicks and Dis-Chem for each candidate and near-equivalents. Capture the URL
and price of anything close. Note that **absence from Takealot is worth less than absence from Temu SA
local stock** — gate 1 outranks this.

While on Takealot, close out **open item 3 in business-context.md**: review counts, ratings and complaint
themes for equivalents. It has been unverified since 13 Dec because Takealot could not be reached.

---

## Decisions waiting on the owner

1. **The 3x rule is broken.** business-context.md asks for both 60% margin and 3x landed cost. Below R2,540
   landed cost those are mathematically incompatible — `0.0383L ≥ 97.30`. Proposed fix: replace 3x with
   **4.5x**, or drop the stated gate to the ~48–50% that is actually achievable at R550–R900 AOV. Needs his
   call before any pricing is finalised.
2. **Does beauty & personal care replace the shower filter, or run alongside it?** business-context.md still
   lists the 15-stage filtered showerhead as the product under evaluation at 29/35 GO.
3. **FX refresh.** business-context.md still carries R17.45 mid / R17.90 costing from 5–6 Dec. Update to
   R17.79 / R18.30. The shower-filtration report's landed costs are ~2% light.

---

## Do not forget

- **Claim discipline (CLAUDE.md).** No fake reviews or testimonials — `[REAL CUSTOMER REVIEW]` as
  placeholder. Mark unverified claims `[VERIFY: ...]`. Every piece must still read correctly if a tagged
  phrase is deleted.
- **Cosmetic formulations carry a regulatory load** a device does not: importer name and street address
  on-label, a product information file per SKU, possibly an NRCS Letter of Authority under VC 8054, and
  claims substantiated by scientific evidence. Flag it; do not try to resolve it in the researcher lane.
- **Temu is for validation only** — sample plus a first 20–50 units. Bulk comes from Alibaba/1688. Temu has
  no volume break, no custom packaging and no SKU stability.
- **Save the report** to `reports/product-researcher/YYYY-MM-DD-<short-topic>.md` and end it with
  **"Flags for the lead"**.
- **Show the maths** on every number, and **state what you could not verify**.
