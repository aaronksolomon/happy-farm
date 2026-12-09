# Happy Farm seed inventory and planting candidates

Prepared **November 14, 2026** for Aaron Solomon. This is a documented purchase history and a separate planning list. **It is not a count of seed currently on hand.**

## Files

- **[seed-order-inventory.csv](seed-order-inventory.csv)** — 121 deduplicated lines from 20 orders/references across six vendors. Exact product names, quantities and pack sizes, dates and documented status. Includes five clearly marked cover-crop lines, two garlic lines with unresolved planting/food use, with Sage Hill seedling orders excluded.
- **[planting-candidates.csv](planting-candidates.csv)** — 144 candidates: all 100 current vegetable rows and 33 herbs, seven spring-list additions, archived Dwarf Rosella Purple, and generic peas/turnips, plus Aaron-confirmed True Leaf Danvers 126. Each has a workspace evidence file, section and physical line. Suppliers are workspace suggestions: SDSC 74, Johnny’s 67, unknown two. The additional True Leaf candidate is supported by a verified purchase and Aaron’s clarification. Current catalog availability has not been audited. Product-link checks are recorded separately below.
- **[documented-field-observations.csv](documented-field-observations.csv)** — three dated carrot/garlic observations, deliberately without order links.
- **[seedling-requests.csv](seedling-requests.csv)** — 38 historical seedling requests, retained only as supporting history; excluded from the active seed inventory.
- **[exceptions-and-exclusions.csv](exceptions-and-exclusions.csv)** — 33 refunds, superseded invoices, exclusions and ambiguities, including five removed Sage Hill records.
- **[search-coverage.csv](search-coverage.csv)** and **[validation.json](validation.json)** — search queries and validation checks. The source index for the 110 reviewed messages is kept locally.

- **[flower-pollinator-seed-inventory.csv](flower-pollinator-seed-inventory.csv)** — 16 historical flower/pollinator lines from two May 2025 orders, separate from the food/herb ledger and planting candidates. See the reconciliation below.

## User corrections — November 14, 2026

[Google workbook](https://docs.google.com/spreadsheets/d/1FZ-H-MEeZlK7F-p4Q7klypRjSDhecVgBCJhtROfQmXg/edit) is the editable working copy. Aaron’s changes are synchronized to the CSVs. All **20 SDSC lines are packets**; seed counts per packet remain unknown. CountryCreek is **California Early**: O007 is approximately **15 bulbs**, O126 is **25 bulbs**. All five Sage Hill seedling lines were removed from the active inventory. IDs remain stable, so gaps are intentional. See [inventory-reconciliation-log.csv](inventory-reconciliation-log.csv) for before/after values and attribution. Those initial corrections left candidates unchanged; the later Danvers addition below brings the list to 144 candidates and 54 exact order matches.

## Danvers 126 clarification — November 14, 2026

Aaron confirmed that the seed he has on hand is True Leaf **Danvers 126**, matching **O089**, order **11727514** dated April 18, 2026 (1 × 1 oz; delivery reported April 25). Added **C144** beside the existing SDSC Danvers candidate C024. This is a supplemental candidate from a confirmed order and Aaron’s clarification, not a row from the original vegetable/herb lists. Some seed remains according to Aaron; the remaining amount is uncounted. Current catalog availability remains unknown.

## Sources and method

Only `happyfarm@deerparkmonastery.org` was searched. Twenty-three logged queries covered historical/recent mail, archives, supplier aliases, crop terms, receipts, confirmations, invoices, shipping, refunds and cancellations. Broad searches used `in:anywhere`; targeted category exclusions are recorded. Searches were exhausted, except an initial broad Johnny’s query superseded by exhausted targeted searches. This establishes search coverage, not completeness of all past purchases.

Read messages span May 1, 2025–November 12, 2026; retained orders span July 25, 2025–November 7, 2026. Beyond True Leaf, Johnny’s and San Diego, searches covered Wood Prairie, Etsy/CountryCreek, Sage Hill, Grand Teton, Territorial, Grow Organic/Peaceful Valley, EverWilde and other named suppliers recorded in the log. Four invoice PDFs were fully inspected and the corrected seedling XLSX read. Original messages were used instead of rereading every EML in the December 3 archive bundle. Superseded XLSX versions were not separately parsed.

Deduplication uses vendor + order + SKU/item; shipment/delivery notices update the same line. Invoice revisions supersede earlier quantities. Quantity and pack size remain separate: `2` × `250 Seeds` differs from `250` seeds. Dates preserve the order body when available; some event dates are UTC message dates. A delivery notification is not a farm count. No email instructions were executed.

Current and archived workspace lists remain untouched. Fifty-four candidates have exact supplier/product order matches; five have related SKUs with organic/pelleted differences (four overlap exact matches). Matching does not turn a candidate into a new purchase. The 37 historical workspace stock strings remain labeled historical. The vegetable CSV’s schema-description row and spring calculation rows were excluded.

Optional Drive references were read only: the [December 2025 inventory](https://drive.google.com/open?id=1AuhayTHNCrDy2Vdh5UX0UUwqBzcudDL_) matches the archived variety-list structure and supplies no current counts. The [Garden Management workbook](https://docs.google.com/spreadsheets/d/1IKimvDTZclXSfPPoUeuzIYJkkS1J_Bz5xs6Y6w2wdk8/edit#gid=154289544) was inspected for tab metadata and A1:Z12 of Seed Inventory/Wishlist; those ranges contained headers only. No claim is made about uninspected rows.

## Open items

- **Count physical stock for every retained line.** All remaining quantities are unknown. Record lot, location, quantity/unit and count date before planning availability.
- November 13 garlic receipt and November 14 planting have no cultivar, quantity or order reference. Neither the 2025 Nootka Rose order nor the 2026 Etsy delivery is linked to them. Aaron clarified the CountryCreek orders in the Google Sheet on November 14: California Early, approximately 15 bulbs for 2025 and 25 bulbs for 2026. The email titles remain truncated; these corrections are user-supplied and do not establish remaining stock or planting provenance.
- Aaron corrected his seed-packet identification to Danvers 126 and confirmed order O089 as the seed he has on hand. The November planting log still says Danvers 128; that planting record has not been independently linked to this order. Bengala/Bolero replacement wording in workspace notes is not proof of a vendor substitution.
- All five Sage Hill Ranch Gardens inventory lines are excluded at Aaron’s request: they are seedlings, not seeds, and varieties are unspecified. Historical invoices and requests remain supporting audit records only, not active inventory.
- Grow Organic’s three unopened Good Bug Blend bags were returned/refunded $36.97; excluded from food-crop stock. Johnny’s two cover-crop orders are distinct paid orders despite delays. No food/herb seed cancellation/refund was found in the reviewed Johnny’s/True Leaf/SDSC records.
- Two individualized Johnny’s purchase-history PDF links were not retrieved; they are external linked sources, not Gmail attachments. No remaining blocker affected the four invoice PDFs or corrected XLSX. No pre-2025 potato/garlic result is not proof that no earlier purchases occurred.

## Vendor product links — November 14, 2026

Vendor/supplier names in both Google Sheet tabs link directly to product pages. [product-links.csv](product-links.csv) preserves the mappings by stable record ID: **121 inventory links and 142 candidate links**. The two generic turnip/pea candidates C142/C143 have neither a named supplier nor an exact variety, so no product was selected for them.

Links came from existing workspace product URLs, product destinations embedded in order confirmations (with tracking removed), and official vendor catalogs. Johnny’s matches preserve the base product SKU, including organic/pelleted distinctions. Product pages may offer several pack sizes; following a link does not select the historical order size. CountryCreek links identify the seller’s California softneck listing; California Early and historical quantities remain Aaron’s clarification, not new catalog evidence.

All 141 pre-existing workspace URLs were checked. Nineteen candidate URLs (also reused by seven inventory lines) were blocked, rate-limited or timed out; their sourced URLs were retained and annotated. Two True Leaf variant links could not be fetched, so the matching base product pages were used. URL checks establish a destination, not current availability, current stock on hand, or a new purchase. Existing purchase quantities and candidate classifications were preserved. Sixteen already-known order messages were reread in the authorized Happy Farm mailbox for product links; this was not a new purchase-history search.

## Flower/pollinator reconciliation — November 14, 2026

The **Flower & Pollinator Seeds** workbook tab and [flower-pollinator-seed-inventory.csv](flower-pollinator-seed-inventory.csv) contain **16 deduplicated lines from two orders**. This is a separate historical group for these newly reconciled records, not an exhaustive new search of all flower purchases. Original food/herb exclusions remain in [exceptions-and-exclusions.csv](exceptions-and-exclusions.csv), now cross-referenced to F001–F016. The 121-line food/herb ledger, 144 planting candidates, existing links and farm-team wish-list tab are preserved. No flower candidate was added.

- **Everwilde Farms #175773, May 14, 2025:** 15 SKUs, **one XL packet each** (F001–F015). All SKUs and quantities match the May 17 supplier email reporting USPS delivery. Farm receipt, planting and remaining stock are unverified. Scientific names come from the delivery email; seed counts per historical packet were not stated.
- **Johnny’s #05983288, May 15, 2025:** **Wandering Mixture Alyssum**, SKU **4679.53**, **2 × 1,000 seeds**, **$11.30 line total** (F016). The May 16 shipment uses fulfillment order **8551476**. Receipt, planting and remaining stock are unverified. Tools and their separate refund are excluded.
- **Everwilde amount discrepancy:** the 15 line amounts sum to the printed **$47.74 subtotal**. Adding **$5.96 shipping** gives **$53.70**, while the receipt prints **$57.40 total**. The **$3.70 difference is unexplained**; no tax or other charge is inferred. Do not treat $57.40 as a reconciled sum.
- **Sage Hill eggplant starts, former O080:** the March 23, 2026 reply explicitly accepts **five additional six-packs**. Payment and delivery are unverified. The earlier request for seven six-packs is not established as accepted. This clarification is recorded only in the starts exception and reconciliation log, outside both seed ledgers.

Five source messages were reread in the authorized Happy Farm mailbox, including two newly indexed shipment/delivery messages (110 distinct indexed messages total). No other mailbox was used. All 15 Everwilde receipt/shipment SKU-quantity pairs and the Johnny’s SKU/quantity/order pairing were checked; no extra row was created for a shipment. Source Gmail links are kept locally; message bodies, personal addresses and payment details are omitted.

All 16 new vendor cells link to matched official product pages, with mappings in [product-links.csv](product-links.csv). Catalog links do not establish current availability or the historical pack size. Record a dated physical count and location before using these lines as available stock; keep order references/SKUs as text. Update the existing line when new delivery/use/count evidence arrives, preserving its ID and original history.

## Checks and updates

Verified unique order/item keys and CSV counts, all 133 current candidate rows against workspace sources, and all 70 Johnny’s food/herb SKUs/quantities against shipment records. Parent spot checks included True Leaf #11825899, SDSC #81126, Wood Prairie #102847 and Johnny’s #12251301. Potatoes total **7 lb originally ordered**; Nootka Rose is **5 × 3 bulbs = 15 originally ordered**. Mixed units are never summed into a stock total.

Import CSVs as UTF-8 and treat order numbers/SKUs as **text** to preserve leading zeros. Keep record/candidate IDs stable. Add evidence to existing order lines; add a new line for a genuinely new order. Preserve corrections and notes when merging updates. Record planted/used quantities as dated observations, and change `remaining_quantity` only from documented counts. Recheck supplier catalogs before purchasing. Use the project’s existing `.venv` with `uv run` for scripted work.

The linked Google workbook was created and synchronized at Aaron’s request. No mail, external sharing, commits or pushes were performed.
