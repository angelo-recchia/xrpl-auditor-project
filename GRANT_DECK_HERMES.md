# GRANT PITCH DECK: PROJECT HERMES
## Institutional Off-Chain Risk Sentinel for XLS-65 & XLS-66 `LendingProtocolV1_1` on XRPL

---

### Slide 1: Title & Vision
* **Project Name:** Project Hermes — Institutional Off-Chain Risk Sentinel for XLS-65 & XLS-66 `LendingProtocolV1_1`
* **Release:** `v1.2.0` (v2.0 Architecture)
* **Funding Request:** $45,000 USD (3 Milestones of $15,000 USD)
* **Objective:** Mitigate systemic insolvency, First-Loss Capital Ratio (FLCR) degradation, and front-end desynchronization across XRPL Single Asset Vaults (XLS-65) and Native Lending Pools (XLS-66).
* **Links:** [GitHub Release v1.2.0](https://github.com/angelo-recchia/xrpl-auditor-project/releases/tag/v1.2.0) | [Demo Video](https://youtu.be/RWskpGQAqjc)

---

### Slide 2: The Problem & Timing
* **Mainnet Activation Inflection:** XLS-65 Vaults and XLS-66 `LendingProtocolV1_1` are advancing toward XRPL Mainnet activation; newly deployed vaults and Loan Brokers require continuous due diligence from day one.
* **FLCR & Closed-Ended Phase Risks:** First-Loss Capital Ratios can degrade between ledger closes, while `Closed-Ended` lending cycles introduce maturity-window liquidity constraints and unrealized loss exposure.
* **dApp UI / Ledger Desynchronization:** Front-end interfaces can present stale or inaccurate yield, cover, or risk parameters compared to authoritative on-ledger state.

---

### Slide 3: The Solution — Zero-Trust Hybrid Verification
* **Core 24/7 Passive Sentinel (Zero LLM / 0 AI Tokens in Runtime Loop):** Deterministic `Decimal` (`ROUND_DOWN`) quantitative risk engine (`evaluators/rules.py`) monitoring ledger-by-ledger solvency with zero marginal AI cost.
* **Optional Active Visual Auditor:** Headless Playwright browser integration (`browser/engine.py`) + `gemini-4-hydrogen` (`core/llm_client.py`) invoked on demand for UI discrepancy diagnostics.
* **Non-Custodial Security:** Strictly read-only RPC/WebSocket inspection with unsigned `DRAFT_UNSIGNED` multi-sig payloads for offline cold signing (Ledger / Xaman).

---

### Slide 4: System Architecture & Implemented v1.2.0 Capabilities
* **Networks & Hardening:** Verified 24/7 operation on Devnet/Testnet + `rippled 3.5.0` Standalone (`Mainnet`-ready via config).
* **Protocol Rules:** Deterministic single-vault `LendingProtocolV1_1` monitoring (cash-basis FLCR, `Closed-Ended` 60s buffer, DeepFreeze, `lsfVaultPrivate`, XLS-96 visibility flags, hex-safe `Flags` parsing, and 6-decimal NAV parity).
* **Local Observability & Non-Custodial Alerts:** Local read-only Dashboard (`127.0.0.1:8080`) + bounded `alert_queue.py` dispatcher with Half-Open Circuit Breaker & non-custodial Telegram alerts (`DRAFT_UNSIGNED`, `⚠️ WARNING` / `🚨 CRITICAL_DEEP_FREEZE`).
* **Architectural Scope & Roadmap Alignment:** Release `v1.2.0` (v2.0 Architecture) delivers isolated single-vault monitoring; Milestone 2 scales via concurrent `asyncio` multi-vault orchestration, Batch (`XLS-56`) parsing in `meta.AffectedNodes`, and SRE endpoints (`/metrics`, `/api/status`, `/health`). (`browser/engine.py` and `core/llm_client.py` remain strictly optional on-demand diagnostic tools outside the critical Grant path).

---

### Slide 5: Mathematical Risk Models & Deterministic QA
* **Quantitative Risk Engine:**
  * **Cash-Basis FLCR:** Evaluates effective junior coverage (`CoverAvailable`, `LossUnrealized`, `Scale`) against total pool exposure using `Decimal` (`ROUND_DOWN`) arithmetic.
  * **Concentration & Tail Risk:** Modified Herfindahl-Hirschman Index (HHI) for single-borrower exposure, non-parametric VaR (99%), and 6-decimal Share/Asset NAV parity verification.
* **Verified QA Suite:** `89 passed` automated unit, integration, dispatcher, dashboard, and systemic stress tests (`pytest`).
* **Cryptographic Integrity Seal:** Reproducible SHA-256 repository manifest (`MANIFEST.sha256`, 94 sealed files) generated via `generate_manifest.py`.

---

### Slide 6: Milestone Roadmap — $45,000 USD
* **Milestone 1 ($15,000 USD — Base Engine & Hardening):** Deterministic single-vault `LendingProtocolV1_1` monitoring (cash-basis, FLCR, DeepFreeze, `lsfVaultPrivate`), verified 24/7 operation on Devnet/Testnet + `rippled 3.5.0` Standalone (Mainnet-ready via config), local read-only Dashboard (`127.0.0.1:8080`) & non-custodial Telegram alerts (`DRAFT_UNSIGNED`).
* **Milestone 2 ($15,000 USD — Multi-Vault Scalability & SRE):** Concurrent `asyncio` orchestration for N simultaneous vaults/LoanBrokers, Batch transaction (`XLS-56`) parsing in `meta.AffectedNodes`, and institutional SRE endpoints (`/metrics` Prometheus, `/api/status`, `/health`). (Keeping `browser/engine.py` and `core/llm_client.py` strictly as optional on-demand diagnostic tools outside the critical Grant path).
* **Milestone 3 ($15,000 USD — Ecosystem SDK & Institutional Readiness):** Official Python SDK / CLI (`pip install`) with production Docker guides, Multi-Sig (`SignerList`) workflow connector for `DRAFT_UNSIGNED` payloads, and 2 documented live vault pilot monitoring reports (Devnet/Testnet or Mainnet) with public telemetry & community onboarding.

---

### Slide 7: Business Model & Sustainability
* **Open-Core Model (`BUSINESS_MODEL_HERMES.md`):**
  * **MIT Open-Source Single-Vault Core:** Free self-hosted sentinel, deterministic `Decimal` evaluators, local dashboard (`127.0.0.1:8080`), and Telegram alerting for depositors and builders.
  * **Commercial Layer:** Multi-vault SaaS orchestration, indexed historical telemetry (`/metrics` for Prometheus/Grafana), custom risk calibration, `DRAFT_UNSIGNED` custody/HSM connectors, and enterprise SLA support.

---

### Slide 8: Live Verification & Call to Action
* **GitHub Release `v1.2.0`:** [https://github.com/angelo-recchia/xrpl-auditor-project/releases/tag/v1.2.0](https://github.com/angelo-recchia/xrpl-auditor-project/releases/tag/v1.2.0)
* **Demo Video:** [https://youtu.be/RWskpGQAqjc](https://youtu.be/RWskpGQAqjc)
* **Author:** Angelo Recchia
* **Next Step:** Deploy Project Hermes as the zero-trust, open-source solvency sentinel for institutional XLS-65 / XLS-66 adoption on the XRP Ledger.
