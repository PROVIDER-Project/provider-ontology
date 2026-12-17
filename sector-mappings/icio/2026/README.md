# ICIO Database — Countries and Economic Activities (CSV)

Clean CSV extraction of the two classification tables from the annex of
**[The OECD Inter-Country Input-Output Database, 2026 edition][icio]**
(*"Table 1. Countries in published ICIO Tables"* and *"Table 2. Economic
activities in published ICIO Tables"*). Local copies of the source pages live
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

## Normalisation choices

- Names are as printed (e.g. `"China, People's Republic of"`,
  `"Lao (People's Democratic Republic)"`, `"Viet Nam"`); accented characters are
  kept (`Côte d'Ivoire`, `São Tomé and Príncipe`, `Türkiye`). The only edits:
  footnote superscripts removed, typographic apostrophes normalised to ASCII `'`.
- Table 1 is a **raster image** in the source PDFs (no text layer, identical
  bitmap in the full annex); it was transcribed from 300-dpi renders with
  per-band zoom verification and cross-checked against OCR output. Table 2 has
  a real text layer and was parsed deterministically with `pdftotext -layout`.

## Validation

- All 94 mapping pairs **match the independently curated TIVA table set-for-set**
  (`../tiva/code-to-isicrev4.csv` covers the same 50 activity codes — both were
  derived from OECD material); zero divergences in either direction.
- Country rows: sequence numbers verified 1–100; economy codes are unique and
  well-formed ISO 3166-1 alpha-3; block structure matches the PDF note counts
  (83 / 12+ROW / 4 splits).

[icio]: https://www.oecd.org/en/data/datasets/inter-country-input-output-tables.html