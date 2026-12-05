# RESEARCH PROPOSAL: PROJECT HERMES
## Institutional Off-Chain Risk Sentinel & Multi-Layer Audit Architecture for XLS-65 and XLS-66 Protocols on the XRP Ledger

---

### 1. Title & Abstract (Resumen Ejecutivo)

* **Project Title:** Project Hermes: Off-Chain Risk Monitoring & Deterministic Audit Architecture for XLS-65/66 Lending Protocols.
* **Target Standards:** XLS-65 (Single Asset Vaults - SAV) and XLS-66 (Uncollateralized Lending / Savings Vaults).
* **Keywords:** XRPL, XLS-65, XLS-66, First-Loss Capital Ratio (FLCR), Off-Chain Sentinel, Automated UI Auditing, Deterministic Risk Evaluation.

#### Executive Abstract
The integration of decentralized credit mechanisms via the XLS-65 (Single Asset Vaults) and XLS-66 (Uncollateralized Lending) standards marks a structural evolution for institutional DeFi on the XRP Ledger (XRPL). However, while on-chain smart contracts enforce transaction execution and state changes deterministically, they cannot natively monitor off-chain operational risks, Loan Broker solvency margins, borrower concentration limits, or visual presentation mismatches across user interfaces (dApps).

Project Hermes addresses this structural risk gap by introducing an open-source, hybrid off-chain audit sentinel designed to protect liquidity providers and institutional depositors. Hermes operates via a two-layer verification architecture:
1. **On-Chain State Auditing (Passive Sentinel):** A high-throughput WebSocket/RPC listener that continuously calculates the First-Loss Capital Ratio (FLCR) and credit concentration metrics against predefined risk evaluators (`evaluators/rules.py`).
2. **Visual & Operational Consistency Verification (Active Sentinel):** An automated browser instance powered by Playwright and optional multimodal AI classification (`gemini-4-hydrogen`, migrated from `gemini-3.8-flash`) that verifies whether front-end dApp interfaces accurately reflect real-time on-chain parameters.

By combining deterministic RPC state extraction with automated UI audits and instant webhook alerts, Hermes establishes a standardized, auditable risk management framework for XRPL lending protocols, fostering institutional trust, capital safety, and systemic stability across the ecosystem.

---

### 2. Problem Statement (Laguna de Riesgo en XLS-65/66)

The XLS-65 and XLS-66 standards introduce native mechanisms for single-asset yield generation and uncollateralized lending pools on the XRP Ledger. While these protocols enforce strict state transitions on-chain, they inherently rely on off-chain actors (Loan Brokers, Vault Managers, and Liquidity Aggregators) for risk assessment, parameter updates, and user interaction.

This architecture introduces three critical systemic risks that cannot be mitigated solely through on-chain code:

1. **First-Loss Capital Buffer Depletion (FLCR Risk):**
   In XLS-66 lending markets, the Loan Broker provides a First-Loss Capital tranche to absorb initial defaults. If market volatility or default cascades cause the First-Loss Capital Ratio (FLCR) to drop below safety thresholds without immediate protocol pauses or alerts, depositors bear unmitigated downside risk.
2. **Unmonitored Credit Concentration:**
   On-chain specifications do not inherently restrict a Loan Broker from over-exposing vault capital to a small cluster of borrowers. Without continuous off-chain aggregation of active loans across multiple ledger sequences, hidden concentration risk remains undetected.
3. **Front-End / On-Chain State Desynchronization:**
   DeFi users interact with protocols via web dApps. Malicious, misconfigured, or cached front-end interfaces can display outdated yield rates, inaccurate FLCR metrics, or misrepresent liquidity depth. On-chain validation cannot prevent a dApp interface from misleading users if the UI fails to reflect actual ledger state.

---

### 3. Research Objectives & Methodology (Arquitectura Híbrida)

Project Hermes resolves these vulnerabilities through a Hybrid Off-Chain Audit Model combining low-latency state extraction, rule-based risk evaluation, and automated visual verification.

#### A. Layer 1: Passive On-Chain Monitoring Engine
* **Protocol Direct Connection:** Connects via WebSocket/RPC to XRPL nodes (Mainnet/Testnet/Devnet/Standalone) listening to `ledger` streams and account state objects related to XLS-65 Vaults and XLS-66 Loan Brokers.
* **Mathematical Risk Evaluator (`evaluators/rules.py`):** Calculates critical risk metrics deterministically at every ledger close (e.g., First-Loss Capital Ratio). If FLCR falls below minimum safety thresholds, or single-borrower concentration exceeds maximum risk limits, the engine triggers an immediate alert.

#### B. Layer 2: Active Visual & UI Audit Engine
* **Automated Browser Instance (Playwright):** Launches headless browser sessions targeting active dApp front-ends hosting XLS-65/66 vaults.
* **Cross-Verification with Ledger Data:** Scrapes displayed UI values (e.g., APY, total deposited, FLCR percentage) and compares them against raw ledger data extracted in Layer 1.
* **Optional Multimodal Classification (`gemini-4-hydrogen`):** Evaluates visual discrepancies, UI layout shifts, or hidden risk disclosures to detect front-end spoofing, outdated UI states, or misleading information without creating a runtime dependency for the 24/7 deterministic sentinel.

---

### 4. Technical Design & Formal Specifications

#### System Module Structure (Implemented Production Layout)
* `main.py`: Async 24/7 lifecycle orchestrator coordinating rehydration, validated WebSocket streaming, and bounded alert dispatching.
* `core/ledger_client.py`: Manages correlated JSON-RPC (`101` Vault / `102` LoanBroker) and resilient WebSocket connections with exponential backoff.
* `evaluators/rules.py`: Modular Python library housing deterministic `Decimal` (`ROUND_DOWN`) evaluation logic (`LendingProtocolV1_1` cash-basis FLCR, hex-safe `Flags`, 6-decimal NAV parity, exposure ceilings).
* `browser/engine.py` & `evaluators/ui_verifier.py`: Playwright integration executing headlessly to capture and cross-verify dApp UI states.
* `core/llm_client.py`: Official `google-genai` connector for `gemini-4-hydrogen` (`temperature=0.1`, dynamic `ThinkingConfig`) with zero-LLM fallback.
* `dispatchers/alert_queue.py`: Bounded async alert queue (`QUEUE_MAX_SIZE = 1000`, Dropping Policy) and Circuit Breaker with *Half-Open* recovery (`COOLDOWN_PERIOD = 30s`).
* `dashboard/server.py` & `scripts/demo_standalone_e2e.py`: Read-only real-time observability layer at `http://127.0.0.1:8080` and `--dashboard` live stress demo running with **0 AI tokens / 0 external LLM calls**.

#### Architectural Scope & Automated Verification
* **Scope (v2.0 vs. Milestone 2 / Phase 2):** **v2.0** operates isolated per vault (**single-vault sentinel**) to guarantee deterministic execution and fault isolation, while **Milestone 2 / Phase 2** will implement native **multi-vault** support.
* **Automated Verification (`89+ passed` in `pytest`):** Full regression suite covering deterministic `Decimal` rules (`evaluators/rules.py`), `AffectedNodes` lifecycle/integration, `alert_queue` with Half-Open Circuit Breaker, systemic stress scenarios, and read-only `dashboard` telemetry.

---

### 5. Milestones & Budget Breakdown (Hitos de Desarrollo e Infraestructura)

The funding request is structured into three sequential, deliverable-based milestones ($15,000 USD each, Total: $45,000 USD):

| Milestone | Key Focus & Technical Scope | Target Deliverables (Auditable on GitHub) | Budget |
| :--- | :--- | :--- | :--- |
| **Milestone 1** | **Base Engine & Hardening** | Deterministic single-vault `LendingProtocolV1_1` monitoring (cash-basis, FLCR, DeepFreeze, `lsfVaultPrivate`), verified 24/7 operation on Devnet/Testnet + `rippled 3.5.0` Standalone (Mainnet-ready via config), local read-only Dashboard (`127.0.0.1:8080`) & non-custodial Telegram alerts (`DRAFT_UNSIGNED`). | **$15,000 USD** |
| **Milestone 2** | **Multi-Vault Scalability & SRE** | Concurrent `asyncio` orchestration for N simultaneous vaults/LoanBrokers, Batch transaction (`XLS-56`) parsing in `meta.AffectedNodes`, and institutional SRE endpoints (`/metrics` Prometheus, `/api/status`, `/health`). (Keeping `browser/engine.py` and `core/llm_client.py` strictly as optional on-demand diagnostic tools outside the critical Grant path). | **$15,000 USD** |
| **Milestone 3** | **Ecosystem SDK & Institutional Readiness** | Official Python SDK / CLI (`pip install`) with production Docker guides, Multi-Sig (`SignerList`) workflow connector for `DRAFT_UNSIGNED` payloads, and 2 documented live vault pilot monitoring reports (Devnet/Testnet or Mainnet) with public telemetry & community onboarding. | **$15,000 USD** |

---

### 6. Expected Impact & Open-Source Delivery (Retorno al Ecosistema XRPL)

1. **Public Infrastructure Standard:** Project Hermes will be released under the MIT Open-Source License, allowing any developer, validator, or institutional fund manager to deploy their own monitoring sentinel.
2. **Institutional Confidence for XLS-65/66:** Provides capital allocators with transparent, verifiable risk metrics, lowering the barrier for institutional liquidity entry into XRPL yield vaults.
3. **Prevention of Systemic Failure:** Early warning signals for First-Loss Capital depletion allow Loan Brokers and depositors to act before liquidation cascades or pool insolvencies occur.

---

### 7. Sovereign Sandbox, Standalone Node (`xrpld -a --start`) & Production Hardening

To guarantee deterministic verification by RippleX / XRPL Grants evaluators without external network dependencies or telemetry leaks (*Privacy-by-Design*), Project Hermes incorporates a **Hybrid Agnostic Infrastructure**:

* **Agnostic Network Switching (`config/settings.py`):** Seamless switching between public XRPL networks (`Testnet` / `Devnet`) and a sovereign local node via `XRPL_WS_URL` (`ws://localhost:6006`) without modifying source code.
* **Local Standalone Mode (`docker-compose.yml` -> `xrpld -a --start`):** Runs `xrpllabsofficial/xrpld:latest` in standalone mode bound exclusively to loopback (`127.0.0.1:5005`). This enables:
  * Deterministic block advancement via `ledger_accept` RPC commands.
  * Synthetic transaction injection and controlled collateral/FLCR depletion for *Chaos Engineering*.
  * Zero external telemetry leakage during institutional audits, operating 24/7 both online and offline.