# Privacy Policy & Air-Gapped Zero-Telemetry Attestation — XptPrism CDISC XPT Viewer

**Effective Date:** December 2, 2026

XptPrism CDISC XPT Viewer (`dev.ediprism.xpt`) executes **100% locally and offline** inside your JetBrains IDE JVM process:

- **Zero Outbound Network Calls:** XptPrism contains zero HTTP clients, zero cloud APIs, zero LLM connectors, and zero analytics or crash-reporting beacons.
- **Zero Clinical PHI / Study Data Egress:** `SAS XPORT` (`.xpt`), `CDISC Dataset-JSON v1.1` (`.json`), `Define-XML` (`.xml`), subject identifiers (`USUBJID`), adverse events, blinded treatment arms, and scrubbed test fixtures never leave your workstation. No HIPAA Business Associate Agreement (BAA) is required because EdiPrism never receives, stores, or transmits PHI.
- **Offline Cryptographic License Check:** Commercial `[Pro]` subscriptions and 14-day trials are verified locally via IntelliJ Platform `LicensingFacade` and pinned JetBrains RSA X.509 root certificates.

Full canonical Privacy Policy: **[https://ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)**
