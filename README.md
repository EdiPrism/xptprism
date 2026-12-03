# XptPrism CDISC XPT Viewer — Offline SAS XPORT (`.xpt`), Dataset-JSON v1.1 & Define-XML Workbench for JetBrains IDEs

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/36702-xptprism-cdisc-xpt-viewer?label=JetBrains_Marketplace_%2336702&color=10B981)](https://plugins.jetbrains.com/plugin/36702-xptprism-cdisc-xpt-viewer)
[![Portal](https://img.shields.io/badge/Docs_%26_Reference-ediprism.github.io%2Fxpt%2F-0284c7)](https://ediprism.github.io/xpt/)
[![Execution](https://img.shields.io/badge/Execution-100%25_Offline_%26_Air--Gapped-10B981)](https://ediprism.github.io/privacy.html)
[![Platform](https://img.shields.io/badge/JetBrains_IDEs-2025.1%2B_(PyCharm_%2F_DataGrip_%2F_IDEA_%2F_Rider)-087CFA)](https://plugins.jetbrains.com/plugin/36702-xptprism-cdisc-xpt-viewer)

**Deterministic, 100% offline / air-gapped clinical trial data inspector for `SAS V5/V8 XPORT` (`.xpt`, `.xport`), `CDISC Dataset-JSON v1.1` (`.json`), and `Define-XML v2.0 / v2.1` (`.xml`) featuring native exact `IBM 360` hex-float & SAS special-missing (`.`, `._`, `.A–.Z`) decoding, `Define-XML` CodeList overlays, offline FDA Study Data Technical Conformance Guide (`TCG`) validation, `USUBJID`-keyed semantic `Ctrl+D` diff, deterministic `HmacSHA256` HIPAA/PHI + interval-preserving date-shift scrubbing, and 1-click `.xpt <-> Dataset-JSON v1.1` / CSV / SQL DDL / Python `pandas` export across all JetBrains IDEs** (`PyCharm`, `DataGrip`, `IntelliJ IDEA`, `Rider`, `GoLand`, `WebStorm`, `CLion`, `RustRover`).

Built for biostatisticians, statistical programmers (`SAS` / `R` / `Python`), clinical data managers, CRO teams, and FDA / EMA regulatory submission engineers barred by **HIPAA, 21 CFR Part 11, GDPR, and blinded-study security policies** from uploading live `SDTM` (`DM`, `AE`, `VS`, `LB`, `EX`) or `ADaM` (`ADSL`, `ADAE`, `ADLB`) datasets into browser viewers or cloud AI tools.

- **100% Local & Air-Gapped:** Zero backend servers, zero databases, zero telemetry, zero cloud or LLM API calls, zero native SAS/C++ DLL dependencies.
- **Zero-Hijack `.xml` & `.json` Detection:** Inspects only the first `4 KB` of `.xml` / `.json` files for `Dataset-JSON` or `Define-XML` markers, leaving `package.json`, `pom.xml`, and standard project files completely untouched.

![XptPrism SAS V5/V8 XPT Viewer, Define-XML Overlay, FDA TCG Validator, USUBJID Semantic Diff & HIPAA Date-Shift Scrubber](./assets/xptprism-showcase.gif)

---

## Installation

- **JetBrains Marketplace (`#36702`):** **[Install `XptPrism CDISC XPT Viewer` from JetBrains Marketplace ->](https://plugins.jetbrains.com/plugin/36702-xptprism-cdisc-xpt-viewer)**
- **Inside Any JetBrains IDE (`2025.1+`):** Open **Settings / Preferences** (`Ctrl+Alt+S` / `Cmd+,`) -> **Plugins** -> **Marketplace** -> search **`XptPrism CDISC XPT Viewer`** -> click **Install** (dynamic plugin — zero IDE restart required).

---

## Free Tier vs. `[Pro]` Feature Matrix

| Capability | Free Tier | `[Pro]` Tier (14-Day Free Trial) |
| :--- | :---: | :---: |
| **Native Binary `SAS V5 / V8 XPORT` (`.xpt`, `.xport`) Editor — Exact `IBM 360` Hex Float & Special Missing (`.`, `._`, `.A–.Z`)** | Yes | Yes |
| **SAS Date (`DATE9.` / `YYMMDD10.`), `DATETIME`, `TIME` Decoding (`1960-01-01` Epoch) + Variable Dictionary (`NAMESTR` Offsets)** | Yes | Yes |
| **Zero-Hijack `CDISC Dataset-JSON v1.1` Viewer + Built-In `SDTM` / `ADaM` Clean-Room Catalog (`11` Domains)** | Yes | Yes |
| **`Define-XML v2.0 / v2.1` Auto-Pairing with CodeList Decoded Tooltips, Origins & Derivation Inspector** | Yes | Yes |
| **Zero Startup Nag Modals** | Yes | Yes |
| **Offline `FDA TCG` + `Define-XML` + Cross-Domain `DM` Validator (`>8`-Char Names, `>40`-Char Labels, Non-ASCII, ISO-8601, Unmatched `USUBJID`)** | — | **Yes** |
| **Semantic `USUBJID`-Keyed Clinical Dataset Diff (`Alt+Shift+B` & Native `Ctrl+D`) Across `.xpt` & `Dataset-JSON v1.1` Cuts** | — | **Yes** |
| **Deterministic `HmacSHA256` HIPAA / Clinical PHI Scrubber (`Alt+Shift+R`) with Interval-Preserving Date Shift & Cross-Domain `USUBJID` Stability** | — | **Yes** |
| **1-Click `.xpt` <-> `CDISC Dataset-JSON v1.1` Bi-Directional Converter + RFC 4180 `CSV`, `SQL DDL` & `Python pandas` Script Export** | — | **Yes** |

---

## Clinical & Regulatory Engineering Guides

- **[SAS V5 XPORT (`TS-140`) Binary Layout: Exact `IBM 360` Hexadecimal Floating-Point & Special Missing (`.A–.Z`) Decoding](./guides/sas-v5-xpt-ibm-360-hex-float-and-special-missing.md)**
- **[FDA Study Data Technical Conformance Guide (`TCG`), `Define-XML v2.1` & `CDISC Dataset-JSON v1.1` Bridge Reference](./guides/fda-tcg-sdtm-adam-define-xml-and-dataset-json-v11.md)**

---

## Sister Plugins in the EdiPrism Air-Gapped Suite

- **[EdiPrism X12 EDIFACT (`#35990`)](https://plugins.jetbrains.com/plugin/35990-ediprism-x12-edifact):** 100% offline `ASC X12` & `UN/EDIFACT` loop inspector, `999` pinpointer, semantic diff, balancing validator, and HIPAA scrubber ([GitHub Docs](https://github.com/EdiPrism/ediprism)).
- **[EbcdicPrism Copybook Viewer (`#36104`)](https://plugins.jetbrains.com/plugin/36104-ebcdicprism-copybook-viewer):** 100% offline `COBOL Copybook` (`.cpy`), binary `EBCDIC` / `COMP-3` record overlay, `S0C7` validator, and `PCI-DSS` binary scrubber ([GitHub Docs](https://github.com/EdiPrism/ebcdicprism)).
- **[CanPrism DBC ARXML Viewer (`#36115`)](https://plugins.jetbrains.com/plugin/36115-canprism-dbc-arxml-viewer):** 100% offline `CAN / CAN FD` (`.dbc`), `AUTOSAR` (`.arxml`), and `SAE J1939` 64-bit Motorola/Intel bit matrix, `candump`/`.asc` decoder, and `C99` codegen ([GitHub Docs](https://github.com/EdiPrism/canprism)).
- **[SbePrism SBE ITCH Viewer (`#36273`)](https://plugins.jetbrains.com/plugin/36273-sbeprism-sbe-itch-viewer):** 100% offline `FIX SBE`, `Nasdaq ITCH 5.0 / OUCH 5.0`, `CME MDP 3.0`, nanosecond `.pcap` decoder, and zero-copy `C++20 / Rust` codegen ([GitHub Docs](https://github.com/EdiPrism/sbeprism)).

---

## Legal, Privacy & Support

- **Privacy & Air-Gapped Security Attestation:** [PRIVACY.md](./PRIVACY.md) • [ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)
- **End-User License Agreement (EULA):** [EULA.md](./EULA.md) • [ediprism.github.io/eula.html](https://ediprism.github.io/eula.html)
- **Release Notes:** [CHANGELOG.md](./CHANGELOG.md)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/EdiPrism/xptprism/issues) • [Support Hub](https://ediprism.github.io/support.html)

*CDISC, SDTM, ADaM, Define-XML, and Dataset-JSON are trademarks of Clinical Data Interchange Standards Consortium, Inc. SAS and XPORT are trademarks of SAS Institute Inc. XptPrism is an independent clean-room developer tool by EdiPrism and is not affiliated with, endorsed by, or sponsored by CDISC, SAS Institute Inc., the U.S. Food and Drug Administration (FDA), or JetBrains s.r.o.*
