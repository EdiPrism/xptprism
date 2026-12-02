# Changelog — XptPrism CDISC XPT Viewer

All notable changes to **XptPrism CDISC XPT Viewer** (`dev.ediprism.xpt`, Product Code `PXPTPRISM`) are documented here.

## v1.0.0 — Initial Release (December 2026)

### Free Tier
- **Native Binary `SAS V5 / V8 XPORT` (`.xpt`, `.xport`) Editor:** Pure-JVM `TS-140` reader with exact `IBM 360` 8-byte hexadecimal floating-point conversion (`Math.scalb`), SAS special missing value fidelity (`.`, `._`, `.A–.Z`), and `1960-01-01` epoch `DATE`/`DATETIME`/`TIME` formatting.
- **Interactive Observations Grid & Variable Dictionary:** Searchable/filterable observations viewer + `NAMESTR` variable table displaying byte offsets, SAS formats, lengths, and column missing/non-null statistics.
- **Zero-Hijack `CDISC Dataset-JSON v1.1` & `Define-XML v2.0 / v2.1` Support:** `4 KB` marker sniffing leaves standard project `.json` and `.xml` files untouched while surfacing a 1-click editor banner and auto-pairing sibling `define.xml` CodeList decodes, Origins, and Derivations.
- **Built-In Clean-Room `SDTM` / `ADaM` Catalog:** Offline reference coverage for 11 core domains (`DM`, `AE`, `VS`, `LB`, `EX`, `CM`, `MH`, `DS`, `ADSL`, `ADAE`, `ADLB`).

### `[Pro]` Tier (14-Day Free Trial)
- **Offline `FDA TCG` + `Define-XML` + Cross-Domain Validator:** Detects `>8`-char variable names, `>40`-char variable/dataset labels, `>200`-char string truncations, non-ASCII printable characters, invalid partial `ISO-8601` dates, un-mapped `Define-XML` CodeList values, and `USUBJID` cross-domain orphans against sibling `DM`.
- **Semantic `USUBJID`-Keyed Clinical Diff (`Alt+Shift+B` & Native `Ctrl+D`):** Compares `.xpt` vs. `.xpt`, `Dataset-JSON v1.1` vs. `Dataset-JSON v1.1`, or `.xpt` vs. `Dataset-JSON v1.1` data cuts while ignoring observation row order and highlighting schema changes, added/removed subjects, and cell-level deltas.
- **Deterministic `HmacSHA256` HIPAA / Clinical PHI Scrubber (`Alt+Shift+R`):** Pseudonymizes `USUBJID`, `SUBJID`, `SITEID`, `INVID`, and `INVNAM` deterministically across domains and applies per-subject interval-preserving date shifting (`RFSTDTC`, `BRTHDTC`, `AESTDTC`, `AEENDTC`, SAS numeric dates) to protect clinical timelines.
- **Bi-Directional Converter & Code/Data Exporters:** 1-click `.xpt <-> CDISC Dataset-JSON v1.1` conversion, RFC 4180 `CSV`, `SQL DDL`, and `Python pandas` loader script export — 100% locally.
