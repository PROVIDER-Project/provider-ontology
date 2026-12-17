# ICIO Database — Countries, Economic Activities and Area→Country Mappings (CSV + RDF)

Clean CSV extraction of the classification tables from the annex of
**[The OECD Inter-Country Input-Output Database, 2026 edition][icio]**
(*"Table 1. Countries in published ICIO Tables"* and *"Table 2. Economic
activities in published ICIO Tables"*), the derived area→ISO 3166-1 country
mappings, and their TARQL RDF representations. Local copies of the source pages live
in [`resources/`](resources/):

- `ICIO-2026_2020-2024_SML-1-ICIO2026annex-page2.pdf` — Table 1 (document page 2)
- `ICIO-2026_2020-2024_SML-1-ICIO2026annex-page3.pdf` — Table 2 (document page 5)
- `ICIO-2026_2020-2024_SML-1-ICIO2026annex.pdf` — the full annex

## Files

| File | Rows | Content |
|---|---|---|
| `countries.csv` | 100 | The published ICIO table entries: sequence number (`n`, as printed), economy/region code, country name (Table 1). |
| `activities.csv` | 50 | The economic activities of the ICIO classification: `n`, activity `code`, English label, and the ISIC Rev. 4 mapping **as published** in `isic_rev4_published` (e.g. `"10, 11, 12"`, `"302 to 309"`). |
| `code-to-isicrev4.csv` | 94 | One row per (activity code, ISIC Rev. 4 code) pair with all ranges and lists fully resolved — the machine-usable mapping (same shape as [`../tiva/code-to-isicrev4.csv`](../tiva/code-to-isicrev4.csv)). |
| `area-to-country-iso3.csv` | 87 | Annex-faithful area→ISO 3166-1 alpha-3 edges: identity for each of the 83 economies plus the extended-database splits (`MX1`,`MX2`→`MEX`, `CN1`,`CN2`→`CHN`). The 12 regional buckets and `ROW` are deliberately absent — see [Derived area memberships](#derived-area-memberships-area-to-country-iso3extracsv). |
| `area-to-country-iso3.extra.csv` | 165 | **Derived, review-gated** candidate memberships for the 12 regional buckets (one row per `(area, iso3)` pair with `basis` and `review=pending`) — see below. |

## Range and level resolution

`code-to-isicrev4.csv` resolves every published ISIC string against the
official **ISIC Revision 4 structure** ([`../isic4/target/isic4.csv`](../isic4/) —
UN `ISIC_Rev_4_english_structure.Txt`, columns `code,label,parent`). Rules:

- `"X to Y"` expands to all codes that are *siblings of X in the ISIC tree*
  between the two endpoints — not naive integer stepping. Example: division 30
  contains only groups 301, 302, 303, 304 and 309, so `C302T309 → "302 to 309"`
  resolves to **302, 303, 304, 309** (naive stepping would invent 305–308).
- Comma lists split as printed (`C10T12 → 10, 11, 12`).
- Mixture of hierarchy levels is preserved faithfully: mappings point at
  divisions (`45`), groups (`241`, `301`) and classes (`2431`) exactly where the
  PDF does so. Codes are zero-padded to their canonical ISIC width (`01`, not `1`).
- Every emitted code is asserted to exist in the official ISIC Rev. 4 list;
  no duplicate `(code, isic_rev4)` pairs.

## Countries table notes

Per the PDF's own note, the 100 published entries comprise:

- rows **1–83**: economies (38 OECD countries + 45 non-OECD economies),
- rows **84–96**: 12 other/unspecified regions plus `ROW` (Rest of the World),
- rows **97–100**: the split tables for China (`CN1`, `CN2`) and Mexico
  (`MX1`, `MX2`).

Region aggregate codes (`A2_X`, `E_O`, `O_O`, …) are ICIO's own identifiers,
not ISO 3166. Footnote superscripts printed on two rows were stripped from the
names; the footnotes read (verbatim):

> **1.** *Footnote by Türkiye:* The information in this document with reference to “Cyprus”
> relates to the southern part of the Island. There is no single authority representing both
> Turkish and Greek Cypriot people on the Island. Türkiye recognizes the Turkish Republic of
> Northern Cyprus (TRNC). Until a lasting and equitable solution is found within the context
> of the United Nations, Türkiye shall preserve its position concerning the “Cyprus issue”.
> *Footnote by all the European Union Member States of the OECD and the European Union:* The
> Republic of Cyprus is recognised by all members of the United Nations with the exception of
> Türkiye. The information in this document relates to the area under the effective control of
> the Government of the Republic of Cyprus. — applies to row 21 (`CYP` Cyprus).

> **2.** *The statistical data for Israel are supplied by and under the responsibility of the
> relevant Israeli authorities or third party. The use of such data by the OECD is without
> prejudice to the status of the Golan Heights, East Jerusalem and Israeli settlements in the
> West Bank under the terms of international law.* — applies to row 39 (`ISR` Israel).

## Derived area memberships (`area-to-country-iso3.extra.csv`)

The annex publishes **no composition** for the 12 regional buckets (rows 84–95) —
checked in the full annex, the official `ReadMe_ICIO_small.xlsx` workbook (its `Area`
sheet repeats Table 1 verbatim), and the real source data (`sparql-icio-ontop`'s
`2022_SML.csv.zst` carries exactly these codes as bare axes with no metadata). The OECD
dataset page only says the regions were *"split out from the former 'Rest of the World'
aggregate"* and that the new `ROW` is *"a residual representing only a handful of
unallocated territories"*. No authoritative membership table exists publicly; the
authoritative path would be an inquiry to OECD (`icio-tiva.contact@oecd.org`).

So the bucket memberships in `area-to-country-iso3.extra.csv` are **derived, not
published**. Rule: each bucket gets the members of its UN grouping minus the 83
individually published ICIO economies. Source: the [`datasets/country-codes`][cc] data
package (ISO 3166-1 *officially assigned* entries merged with UNSD M49 regional
groupings; retrieved 2026-12-17). Its grouping names coincide one-to-one with OECD's own
bucket names — including `Central Asia` (ex-Soviet republics only), which is why ARM/AZE/GEO
fall to `S3_X` (Western Asia) here, and `Sub-Saharan Africa`.

| Bucket | Table 1 name | UN grouping used | Candidates |
|---|---|---|---|
| `A2_X` | Northern America unspecified | sub-region *Northern America* | 3 |
| `A7_X` | South America unspecified | intermediate region *South America* (of LAC) | 11 |
| `A9_X` | Latin America and the Caribbean unspecified | *Latin America and the Caribbean*, excl. its South American members | 34 |
| `E_O` | Other Europe | region *Europe* (all sub-regions) | 18 |
| `F4_X` | Northern Africa unspecified | sub-region *Northern Africa* | 4 |
| `F6_X` | Sub-Saharan Africa unspecified | sub-region *Sub-Saharan Africa* | 42 |
| `O_O` | Other Oceania | region *Oceania* (all sub-regions) | 27 |
| `S2_X` | Eastern Asia unspecified | sub-region *Eastern Asia* | 3 |
| `S3_X` | Western Asia unspecified | sub-region *Western Asia* | 12 |
| `S4_X` | Central Asia unspecified | sub-region *Central Asia* | 4 |
| `S7_X` | Southern Asia unspecified | sub-region *Southern Asia* | 6 |
| `S8_X` | South-eastern Asia unspecified | sub-region *South-eastern Asia* | 1 |

Assumptions and judgement calls the reviewer should know about:

- **Disjointness.** The UN scheme's *Latin America and the Caribbean* includes South
  America; this derivation assigns South American residuals to `A7_X` and gives `A9_X`
  only Central America + Caribbean members. Each economy appears in at most one bucket
  (asserted programmatically); Antarctica (`ATA`, no UN region) is excluded everywhere.
- **Small, uninhabited or disputed territories** appear wherever their grouping puts them
  — e.g. `ESH` Western Sahara (`F4_X`), `FLK`/`SGS`/`BVT` South Atlantic (`A7_X`),
  `ATF`/`IOT` uninhabited Indian Ocean (`F6_X`), `CXR`/`HMD`/`NFK`/`PCN`/`PYF`/`TKL`/`UMI`/
  `WLF` Pacific (`O_O`). Reject individual rows as needed.
- **Special statuses:** `PSE` lands in `S3_X`, `PRK` and `MAC` (Macao) in `S2_X`.
  User-assigned ISO codes are absent from the source population by construction, so e.g.
  Kosovo appears in no bucket; `TWN` is published individually and never a candidate.

Review workflow: set a row's `review` column to `accepted` (anything else stays inert) →
`make extra` → only accepted rows are RDF-ized. Verified on both engines that the build
emits **zero** triples while all rows read `pending`. `ROW` gets no edges by design in any
tier (residual; TIVA's World/WXD precedent — never invent ISO codes for residuals).

## Normalisation choices

- Names are as printed (e.g. `"China, People's Republic of"`,
  `"Lao (People's Democratic Republic)"`, `"Viet Nam"`); accented characters are
  kept (`Côte d'Ivoire`, `São Tomé and Príncipe`, `Türkiye`). The only edits:
  footnote superscripts removed, typographic apostrophes normalised to ASCII `'`.
- Table 1 is a **raster image** in the source PDFs (no text layer, identical
  bitmap in the full annex); it was transcribed from 300-dpi renders with
  per-band zoom verification and cross-checked against OCR output. Table 2 has
  a real text layer and was parsed deterministically with `pdftotext -layout`.

## RDF (TARQL) mapping

One `.tarql.rq` per CSV plus a `Makefile`, mirroring [`../tiva/`](../tiva/) conventions:
`ENGINE=rpt|tarql` (Docker engines `aksw/rpt:2.0.0-rc7 sansa tarql` / `mikulas/tarql -e utf-8`),
outputs to `target/*.ttl`, optional `make snapshot`. Query expressions mint IRIs from the
PREFIX declarations via `IRI(CONCAT(STR(o-area:), ENCODE_FOR_URI(...)))` — no full IRI
literals inside expressions; verified accepted by both engines.

| Query | Input | Output (`target/<name>.ttl`) |
|---|---|---|
| `countries.tarql.rq` | `countries.csv` | 100 area concepts `<https://data.projekt-provider.de/icio/2026/area/<code>>`, each a `skos:Concept` with the code as **plain literal** `skos:notation` and `skos:prefLabel "…"@en`; scheme `…/icio/2026/scheme/area`. All Table-1 entries get identities, including regions, `ROW` and the splits. |
| `activities.tarql.rq` | `activities.csv` | 50 activity concepts `<https://data.projekt-provider.de/icio/2026/activity/<code>>` with plain-literal notation + English label; scheme `…/icio/2026/scheme/activity`. (`isic_rev4_published` stays CSV-only provenance.) |
| `code-to-isicrev4.tarql.rq` | `code-to-isicrev4.csv` | 94 `skos:closeMatch` edges from activity concepts to ISIC Rev. 4 concepts `<https://data.projekt-provider.de/codes/isic-rev-4/<code>>`, plus concept stubs and the ISIC scheme title — same structure as [`../tiva/code-to-isicrev4.tarql.rq`](../tiva/code-to-isicrev4.tarql.rq). |
| `area-to-country-iso3.tarql.rq` | `area-to-country-iso3.csv` | 87 edges `<area> <https://schema.projekt-provider.de/global#hasCountry> <https://data.projekt-provider.de/country/<ISO3>>` and nothing else. Country resources carry **no data here** — they belong to the separate authoritative code list. |
| `area-to-country-iso3.extra.tarql.rq` | `area-to-country-iso3.extra.csv` | Same edge shape for derived memberships, filtered to `review=accepted`. Deliberately **not** part of `make all`; build it with `make extra`. |

Conventions and decisions, with provenance:

- **Area IRIs are edition-scoped** (`…/icio/2026/area/<code>`), mirroring the TIVA
  endpoint's `<https://data.projekt-provider.de/tiva/area/<code>>` pattern; the `2026`
  segment matches the Ontop dataset IRI `…/icio/2026/SML/2022`. **Country IRIs are common
  across datasets** — `<https://data.projekt-provider.de/country/<ISO3>>` with predicate
  `global#hasCountry` — exactly as in the TIVA endpoint's R2RML mapping
  (`sparql-tiva-ontop/endpoint/ontop/tiva.r2rml.ttl.in`, maps `areas-1` /
  `area-countries-1`, and `NS_GLOBAL_O`/`NS_GLOBAL_R` from its `namespaces.sh`). Following
  that precedent, no country labels or codes are minted here.
- **Activity→ISIC uses `skos:closeMatch`** — this repo's crosswalk convention (as in
  `../isic4-cpc21/`, `../cpc21-hs2012/`) instead of a typed property like TIVA's
  `tivao:isicRev4Code`: no ICIO vocabulary term exists for it yet, and multi-code
  aggregates (`C302T309` ↔ 302/303/304/309) are partial matches by nature. Upgrade path if
  a typed property is ever wanted: mint `icio#isicRev4Code` in the Ontop vocabulary and
  swap this one predicate.
- **Splits vs regular database:** `CN1/CN2/MX1/MX2` only occur in the *extended* ICIO
  database; the regular SML axis (verified against `sparql-icio-ontop`'s source data) is
  exactly Table 1 rows 1–96. The split edges to `CHN`/`MEX` remain provable from the annex
  naming either way.

## Validation

- All 94 mapping pairs **match the independently curated TIVA table set-for-set**
  (`../tiva/code-to-isicrev4.csv` covers the same 50 activity codes — both were
  derived from OECD material); zero divergences in either direction.
- Country rows: sequence numbers verified 1–100; economy codes are unique and
  well-formed ISO 3166-1 alpha-3; block structure matches the PDF note counts
  (83 / 12+ROW / 4 splits).
- Area axis cross-checked against the **real source data**: `sparql-icio-ontop`'s
  `2022_SML.csv.zst` carries exactly Table 1 rows 1–96 (83 economies + 12 buckets + `ROW`;
  splits absent, as expected for the regular database), and its 50 industry codes match
  `activities.csv` set-for-set.
- RDF build verified on **both engines** (`rpt`, `tarql`): outputs identical as triple sets
  (rdflib comparison); all `skos:notation` values are plain literals; counts confirmed —
  100 area concepts + labels, 50 activity concepts + labels, 94 `closeMatch` edges,
  87 `hasCountry` edges; the review-gated extra mapping emits zero triples while every row
  reads `pending`.

[cc]: https://github.com/datasets/country-codes

[icio]: https://www.oecd.org/en/data/datasets/inter-country-input-output-tables.html