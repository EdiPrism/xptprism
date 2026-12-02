# FDA Study Data Technical Conformance Guide (`TCG`), `Define-XML v2.1` & `CDISC Dataset-JSON v1.1` Bridge Reference

Clinical regulatory teams submitting **SDTM** (`DM`, `AE`, `VS`, `LB`, `EX`, `CM`, `MH`, `DS`) and **ADaM** (`ADSL`, `ADAE`, `ADLB`) datasets face strict technical constraints under the **FDA Study Data Technical Conformance Guide (`TCG`)** while preparing for the industry migration from legacy 1989 `SAS V5 XPORT` to modern **`CDISC Dataset-JSON v1.1`**.

---

## 1. High-Frequency Offline FDA TCG Pre-Submission Checks

Before triggering slow enterprise validation pipelines, catching structural violations directly inside the IDE prevents wasted validation cycles:

| Check Code | Rule Summary | Why Submissions Reject |
| :--- | :--- | :--- |
| **`TCG-V5-NAME`** | Variable names `<= 8` ASCII uppercase/digit/underscore chars, starting with a letter/underscore | SAS V5 XPT hard limit; truncates silently or fails eCTD ingestion |
| **`TCG-V5-LABEL`** | Dataset & variable labels `<= 40` printable ASCII characters | Exceeds SAS V5 `NAMESTR` 40-byte slot (`nlabel`) |
| **`TCG-CHAR-200`** | Character variable lengths `<= 200` bytes (unless documented split `SUPP--` / V8) | Triggers V5 XPORT truncation or FDA TCG validation warnings |
| **`TCG-ASCII`** | Printable 7-bit ASCII (`0x20`–`0x7E`) in clinical text fields | Smart quotes, `µ` (`0xB5`), em-dashes, or UTF-8 BOMs break legacy parsers |
| **`TCG-ISO8601`** | `--DTC` variables match strict `ISO 8601` (full or valid partial `YYYY`, `YYYY-MM`, `YYYY-MM-DD`, `YYYY-MM-DDThh:mm:ss`) | Non-ISO strings (`12-JAN-2026`, `2026/01/12`) fail SDTM conformance |
| **`DEF-CODELIST`** | Controlled terminology values match sibling `define.xml` `<CodeList>` `CodedValue` entries | Unmapped CT values (`"MALE"` instead of `"M"`) fail Define-XML reconciliation |
| **`XDOM-USUBJID`** | Every non-`DM` domain `USUBJID` exists in the sibling `DM` (Demographics) domain | Orphan subject IDs break cross-domain relational integrity |

---

## 2. Auto-Pairing `Define-XML v2.0 / v2.1` Without Hijacking Project XML

`Define-XML` encodes CDISC metadata inside ODM `<ItemGroupDef>`, `<ItemDef>`, `<CodeList>`, `<def:Origin>`, and `<def:MethodDef>` elements. **XptPrism** sniffs only the first `4 KB` of `.xml` files for `Define-XML` namespaces (`http://www.cdisc.org/ns/def/v2.0` / `v2.1`) and automatically resolves sibling `define.xml` files in the same submission directory to display decoded CodeList values (`M` -> `Male`, `DRUG INTERRUPTED`), variable Origins (`CRF`, `Derived`, `Assigned`, `Protocol`), and derivation algorithms right inside the `.xpt` editor.

---

## 3. Bridging Legacy `.xpt` and Modern `CDISC Dataset-JSON v1.1`

`CDISC Dataset-JSON v1.1` preserves exact clinical metadata (`datasetJSONVersion`, `itemGroupOID`, `records`, typed `columns[]` with `dataType`/`targetDataType`/`displayFormat`, and `rows[][]`) in clean UTF-8 JSON without SAS V5's 8-character variable or 200-byte string limits.

With **XptPrism (`[Pro]`)**:
- **Convert `.xpt <-> Dataset-JSON v1.1`** in 1 click completely locally.
- **Diff an `.xpt` cut against a `Dataset-JSON v1.1` cut** via `Ctrl+D` / `Alt+Shift+B` keyed by `USUBJID` + domain sequence (`AESEQ` / `VISITNUM`) to verify lossless conversion parity.
- **Scrub HIPAA PHI (`Alt+Shift+R`)** deterministically via `HmacSHA256` with per-subject **interval-preserving date shifts** so `AESTDTC - RFSTDTC` study-day intervals remain 100% intact for unit tests and bug reproductions.

---

*Validate, diff, convert, and scrub clinical datasets 100% air-gapped inside PyCharm, DataGrip, or IntelliJ IDEA with **[XptPrism CDISC XPT Viewer](https://ediprism.github.io/xpt/)**.*
