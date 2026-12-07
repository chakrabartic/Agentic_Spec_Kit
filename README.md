# Agentic Spec Kit: Contract-First Level-5 Multi-Agent & FCoT 2.0 Specifications

**Author:** Chayan Chakrabarti  
**Theoretical Foundation:** Operationalizes the *Level-5 Multi-Agent Maturity Model*, *Project Codewell*, and *Fractal Chain of Thought (FCoT)* theoretical frameworks originated by Dr. Ali Arsanjani.

---

## Overview & Engineering Motivation

Scaling multi-agent systems across regulated enterprise domains—commercial insurance underwriting, software lifecycle governance, cross-cloud ITOM incident remediation, and ERP telemetry forensics—exposes critical failure modes in ad-hoc agent development:

1. **Architectural & SDK Drift:** Divergent state graphs, incompatible `google-adk` / `a2a-sdk` callback bindings, and inconsistent streaming payloads across engineering teams.
2. **Probabilistic Math & Ungrounded Claims:** Allowing LLM nodes to compute financial/rubric aggregations or emit uncited prose assertions without deterministic verification.
3. **Unsafe Execution Boundaries:** Granting LLM-hosting processes direct write credentials or unscoped tool execution tokens susceptible to cross-request confused-deputy failures.
4. **Silent Partial Failures:** Unhandled upstream `429`/`503` timeouts or malformed tool outputs leaving multi-agent runs in orphaned intermediate states.

**`Agentic_Spec_Kit`** solves these failure modes via **Spec-Driven Agentic Compilation**. Developed through iterative empirical trial-and-error across live enterprise engagements, these four Markdown specifications serve as deterministic architectural and reasoning contracts that govern multi-agent design, AI-assisted code compilation (`Claude` / `Antigravity`), and automated verification gates.

---

## Specification Inventory

| Specification File | Architectural Layer | Core Invariants & Contracts Enforced |
|---|---|---|
| **[`FCot2.md`](./FCot2.md)** | Reasoning & Verification Protocol | Operationalizes **Fractal Chain of Thought (FCoT 2.0)** across three recursive verification scales: **Macro** (system topology, trust boundaries, and failure-mode threat modeling), **Meso** (hexagonal port/adapter interfaces and typed state schemas), and **Micro** (statement-level state mutation, boundary checks, and strict prohibition of placeholder `pass` stubs). |
| **[`architecture.md`](./architecture.md)** | System Topology & Wire Protocol | Defines the canonical **3-Tier Enterprise Multi-Agent Topology** (HTTP/SSE Transport Ingress $\rightarrow$ Stateful Hub-and-Spoke Supervisor $\rightarrow$ Domain & Symbolic Workers) and standardizes the **JSON-RPC 2.0 over Server-Sent Events (SSE)** wire protocol (`onAgentThought`, `onAgentDelegation`, `onToolCall`, `onUiComponentDelivery`, `onError`, `onRunComplete`) for Agent-to-UI (`A2UI`) workbenches. *(Note: Inline code blocks inside this file are structural compilation templates illustrating control-flow shapes rather than standalone runtime packages.)* |
| **[`orchestration.md`](./orchestration.md)** | Neuro-Symbolic & Governance Gates | Enforces **Neuro-Symbolic Separation of Authority**: neural (LLM) nodes perform unstructured extraction, classification, and grounded synthesis while holding **zero** arithmetic authority or external write credentials. Mandates pure symbolic scoring/pricing (`decimal.Decimal` quantization, `math.fsum` rubrics), mechanical citation/number grounding gateways, down-scoped workload identity (`SPIFFE` / single-use JWS tokens), append-only hash-chained audit ledgers, and guaranteed error quarantine (`FAILED_QUARANTINED`). |
| **[`sequential_multi_agent_development_guide.md`](./sequential_multi_agent_development_guide.md)** | SDK & Runtime Stabilization | Codifies empirically validated Google Cloud runtime patterns: unified `google-genai` (`genai.Client(enterprise=True)`) client injection, `google-adk` `CallbackContext` signature contracts, `a2a.types` version stabilization, fail-closed `A2UI v1.0` capability negotiation, and `asyncio.Semaphore` + `asyncio.timeout` fault isolation. |

---

## Contract-First Compilation & Verification Workflow

When compiling a domain-specific multi-agent platform from this kit, these four horizontal specifications are paired with a domain `specs/` directory and enforced through four mandatory CI verification gates:

```text
[Domain Specs (specs/)] + [Agentic_Spec_Kit (.md Contracts)]
                         │
                         ▼
       Spec-Driven Multi-Agent Implementation
                         │
                         ▼
  ┌──────────────────────────────────────────────────────┐
  │ Mandatory Automated Verification Gates               │
  │ 1. Static Typing & Lint: mypy / ruff / pylint        │
  │ 2. Property & Fault Tests: pytest + Hypothesis       │
  │ 3. Mechanical Grounding: Uncited/Numeric Blockers    │
  │ 4. AST Layering Fitness: LLM != Write/Token Imports  │
  └──────────────────────────────────────────────────────┘
```

---

## Downstream Enterprise Reference Implementations

The following public reference repositories were compiled by LLMs (`Claude` / `Antigravity`) under the architectural governance of **`Agentic_Spec_Kit`** + domain-specific `specs/` contracts, and verified against automated `pytest`, `Hypothesis`, and AST import-closure test suites:

| Reference Repository | Enterprise Domain | Key Architectural Capabilities Compiled from This Kit |
|---|---|---|
| **[`chakrabartic/SDLC_Agents`](https://github.com/chakrabartic/SDLC_Agents)** | Software Lifecycle & Product Management | V0–V10 mechanical claim/entailment verifier with ES256-signed reports, stateless MCP 2.x server factory, A2UI v1.0 capability negotiation, zero-LLM commit executor, SHA-256 hash-chained SQLite/AlloyDB HITL ledger, and AST import-closure fitness tests (`test_layering.py`). |
| **[`chakrabartic/Underwriting`](https://github.com/chakrabartic/Underwriting)** | P&C Insurance Explainable Underwriting | 7-subagent neuro-symbolic mesh, zero-LLM `SymbolicRatingEngine` (`Decimal` `$0.01` quantization + SHA-256 replay digests), `Decimal` numeric hallucination blocker (`GroundingGateway`), thread-safe `EpistemicMemoryStore`, and down-scoped `SPIFFE` token gateway. |
| **[`chakrabartic/Cross_Stack_Incident_Remediation`](https://github.com/chakrabartic/Cross_Stack_Incident_Remediation)** | Cross-Cloud ITOM Incident Remediation | Level-5 meta-orchestrator correlating ticketing and cloud telemetry with FCoT root-cause diagnostics and human-gated remediation workflows. |
| **[`chakrabartic/Database_Connector_Agent`](https://github.com/chakrabartic/Database_Connector_Agent)** | Enterprise Database & ERP Interoperability | Protocol-compliant A2A / MCP database query agent with read-only schema guardrails and structured telemetry. |
| **[`chakrabartic/Log_Analysis`](https://github.com/chakrabartic/Log_Analysis)** | Multi-Model Execution Trace Forensics | 5-phase forensic benchmarking pipeline, pure symbolic `DeterministicGrader` (`NaN`-safe, `math.fsum`, `critical_floor`), semaphore-bounded async `ModelRunnerAgent`, span-cited `DiagnosticAgent`, and `Hypothesis` property invariants. |

---

## Authorship & Provenance Disclosure

* **Theoretical Framework:** Level-5 Multi-Agent maturity, Project Codewell, and Fractal Chain of Thought (FCoT) concepts originated from research led by Dr. Ali Arsanjani.
* **Specification Engineering:** All four specification documents in this repository were authored by Chayan Chakrabarti based on empirical systems engineering across enterprise cloud deployments.
* **Downstream Code Generation:** While these specifications are human-authored, the downstream reference implementations linked above were compiled using AI coding agents governed by these contracts and validated via automated unit, property, and architectural fitness test suites.


