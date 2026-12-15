# Enterprise Technical Architecture Blueprint: Universal Secret Remediation Platform

**Document Type:** Enterprise Technical Architecture Blueprint  
**Version:** 3.0  
**Date:** 14 December 2026  
**Target Environment:** Global Systemically Important Bank (GSIB) Enterprise Engineering & Production Estate  
**Audience:** Enterprise Architecture Review Board (EARB), Chief Information Security Architect (CISA), Chief Technology Office (CTO), DevSecOps, Security Engineering, IAM, Database Engineering, Cloud & Platform Engineering, SRE, Technology Risk & Control (2LoD), and Internal Audit (3LoD)

---

## Table of Contents

1. [Executive Summary & Target Outcomes](#1-executive-summary--target-outcomes)
2. [Scope, Target Ecosystem & Regulatory Alignment](#2-scope-target-ecosystem--regulatory-alignment)
3. [Requirements & Non-Negotiable Architectural Invariants](#3-requirements--non-negotiable-architectural-invariants)
4. [Target Logical & Physical Topology](#4-target-logical--physical-topology)
5. [Detection, Ingestion & Incident-Storm Architecture](#5-detection-ingestion--incident-storm-architecture)
6. [Zero-PAT Repository Intelligence & Ephemeral Secret Custody](#6-zero-pat-repository-intelligence--ephemeral-secret-custody)
7. [Canonical Multi-Target Data Model & Signed GitOps Registry](#7-canonical-multi-target-data-model--signed-gitops-registry)
8. [Runtime Configuration Intelligence, Live Telemetry & SOR Resolution](#8-runtime-configuration-intelligence-live-telemetry--sor-resolution)
9. [Two-Stage Credential Validation & Oracle Rollover Lifecycle](#9-two-stage-credential-validation--oracle-rollover-lifecycle)
10. [Provider Adapter Framework, PAM/JIT & Enterprise Vault Integration](#10-provider-adapter-framework-pamjit--enterprise-vault-integration)
11. [Deterministic Core, Policy-as-Code (OPA) & Bounded Private LLM Architecture](#11-deterministic-core-policy-as-code-opa--bounded-private-llm-architecture)
12. [Code Remediation, GitHub Governance & CI/CD Deployment Orchestration](#12-code-remediation-github-governance--cicd-deployment-orchestration)
13. [Security Architecture, Threat Controls & GSIB Governance](#13-security-architecture-threat-controls--gsib-governance)
14. [Operational Resilience, Observability, Verification & Testing Strategy](#14-operational-resilience-observability-verification--testing-strategy)
15. [Phased Delivery Roadmap & Architecture Decision Records](#15-phased-delivery-roadmap--architecture-decision-records)
16. [Authoritative Technical & Regulatory References](#16-authoritative-technical--regulatory-references)

---

## 1. Executive Summary & Target Outcomes

This blueprint defines the enterprise technical architecture for a **Universal Secret Remediation Platform** engineered to operate safely at global banking scale. The platform automates the end-to-end containment, rotation, code remediation, deployment coordination, verification, and audit closure of exposed credentials detected across enterprise source-code repositories, while eliminating standing privileges, compliance-scope contamination, and operational outage vectors.

The architecture is built on four foundational pillars:

1. **Deterministic Core with Minimal Bounded LLM Assistance:** A durable **Temporal** workflow engine, a **Cosign-signed GitOps Detector Capability Registry**, deterministic enrichment/correlation services, an **OPA/Rego Policy Decision Point (PDP)**, and strongly typed **gRPC Provider Adapters** execute 100% of orchestration, risk scoring, authorization, credential lifecycle operations, and verification. Large Language Model (LLM) usage is strictly isolated to two stateless, regional private-endpoint activities—advisory generic-secret context triage and sandboxed code-patch synthesis—with zero secret access and zero write-tool authority.
2. **Zero-Secret Control Plane & Zone-Isolated Execution Planes:** Sensitive credential bytes, database authentication probes, and privileged provider mutations execute exclusively inside security-zone enclaves (PCI DSS CDE, SWIFT, Corp Prod, Non-Prod, and Regional US/EU/UK/APAC enclaves) that connect outbound-only over SPIFFE/mTLS to the Control Plane. Raw secrets never enter workflow history, event queues, Control Plane databases, LLM prompts, telemetry, or tickets.
3. **Zero-PAT Repository Intelligence & Three-Way SOR Corroboration:** Incident and occurrence metadata are consumed from **GitGuardian Enterprise** using a Read-Only Service Account Token (SAT), paired with an enclave-hosted Read-Only GitHub App (`contents:read`) fetching exact commits into memory-only sandboxed redactors. Before any database validation or rotation occurs, static AST configuration graphs are corroborated against Harness/OpenShift runtime metadata, ServiceNow CMDB/DB Inventory, and live database telemetry (`V$SESSION`, 30-day Unified Audit, `DBA_DB_LINKS`).
4. **GSIB-Grade Safety, SoD & Non-Repudiation:** Cryptographic Segregation of Duties (SOX 404), PAM/JIT 5–15 minute elevation bound to ServiceNow Change IDs (`sn_chg_rest`), Oracle `PASSWORD_ROLLOVER_TIME` staged migrations, a hardware/policy-backed Global Kill Switch (<5s halt) with automated anomaly circuit breakers, and 7-year SEC Rule 17a-4 WORM hash-chained audit evidence govern every production action.

### 1.1 Target Business & Security Outcomes

- **Upstream Prevention & Rapid Containment:** Combine **GitHub Advanced Security (GHAS) Push Protection** upstream with automated P0/P1 remediation downstream to reduce Mean Time to Contain (MTTC) exposed credentials from days to minutes/hours.
- **Zero-Outage Credential Lifecycle:** Eliminate multi-application database lockouts (`ORA-28000`) through non-intrusive metadata pre-checks, shadow-consumer detection, and staged dual-credential rollover.
- **Static-Secret Footprint Reduction:** Use every remediation event to migrate workloads from hardcoded credentials to managed Vault secrets (HashiCorp Vault + VSO, Azure Key Vault, GCP Secret Manager) and federated Workload Identity (OIDC).
- **Extensible, Detector-Agnostic Operations:** Onboard new GitGuardian detectors and provider integrations via signed GitOps registry entries and pluggable gRPC adapters without modifying central orchestration logic.
- **Audit-Ready Non-Repudiation:** Produce standardized, tamper-evident WORM evidence linking detection, policy evaluation, human authorization, provider execution, deployment verification, and closure.

---

## 2. Scope, Target Ecosystem & Regulatory Alignment

### 2.1 Scope Boundaries

- **In Scope:**
  - Secret incidents detected by GitGuardian Enterprise (internal monitoring and entitled public monitoring) across GitHub Enterprise Cloud (GHEC) repositories, covering default branches, `release/*`, `hotfix/*`, and release tags, with an extensible canonical model for additional monitored sources.
  - All eight GitGuardian detector families (`credentials`, `token`, `oauth_token`, `cryptographic_key`, `certificate`, `webhook_url`, `identifiers`, `other`), enforcing specific-over-generic precedence.
  - Automated validation, staged rotation, revocation, and verification across approved enterprise providers (Oracle and other relational databases, Azure Entra/IAM, GCP IAM, GitHub, JFrog Artifactory, Enterprise Vaults, PKI/Certificates, OAuth/Webhooks).
  - Pull-request-based source/configuration remediation, Harness CI/CD deployment coordination, OpenShift runtime verification, ServiceNow CMDB/Change integration, and immutable WORM audit sealing.
- **Explicitly Out of Scope:**
  - Autonomous rotation of shared enterprise accounts, privileged `DBA`/`SYSDBA` identities, unmapped shadow-consumer accounts, or unknown generic secrets (deterministically routed to Tier-3 Human Control).
  - Automated Git history rewriting (`git-filter-repo` is strictly an offline, dual-approved human SRE/AppSec procedure executed only after revocation is verified).
  - Automated modification of `.github/workflows/*` CI/CD definition files (routed to human repository maintainers via advisory issues/PR suggestions).
  - Autonomous deletion of encryption keys or unapproved data re-encryption (governed by specialist NIST SP 800-57 KMS workflows).

### 2.2 Target Enterprise Ecosystem

| Capability Domain | Target Enterprise Technology Standard |
|---|---|
| Secret Detection & Prevention | GitGuardian Enterprise (Self-Hosted preferred; SaaS supported) + GHAS Push Protection |
| Source Control & CI | GitHub Enterprise Cloud (GHEC), GitHub Apps (split Discovery vs. PR Bot), GitHub Actions |
| Durable Orchestration & Events | Temporal (KMS Payload Codec + Active DLP Guard) + Apache Kafka (4-lane priority topics) |
| Policy & Governance | Open Policy Agent (OPA / Rego, Cosign-signed bundles) + ServiceNow CMDB (IRE) & Change (`sn_chg_rest`) |
| Secrets Management & PAM | HashiCorp Vault Enterprise (KV v2 + Oracle DB Engine) + VSO; Azure Key Vault / GCP Secret Manager + ESO; CyberArk PAM / Vault JIT |
| Runtime & Deployment | Red Hat OpenShift Container Platform (OCP) / Kubernetes + Harness NextGen CI/CD + JFrog Artifactory |
| Bounded AI Inference | Regional Private Managed Endpoints (GCP Vertex AI VPC-SC + CMEK / Azure OpenAI Private Link + ZDR) |
| Immutable Audit & SOC | WORM Cloud Object Storage (7-Yr Compliance Mode Object Lock + SHA-256 Hash Chain) + Enterprise SIEM |

### 2.3 Regulatory & Cybersecurity Standards Alignment

The architecture incorporates technical controls engineered to support enterprise compliance with:
- **Cybersecurity & Secure Engineering:** NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIST SP 800-218 (SSDF), NIST SP 800-57 Part 1 Rev. 5 (Cryptographic Key Management), CISA Secure by Design, OWASP Secrets Management Cheat Sheet.
- **AI Risk & LLM Security:** NIST AI RMF (AI 100-1 & GenAI Profile AI 600-1), OWASP Top 10 for LLM Applications (2025), and enterprise AI risk governance aligned with **Federal Reserve / OCC / FDIC SR 26-2** (issued 17 April 2026, which defines traditional quantitative model risk management and designates generative/agentic AI systems for dedicated enterprise AI governance frameworks).
- **Banking Prudential, Operational Resilience & Recordkeeping:** OCC Heightened Standards (12 CFR Part 30 Appendix D — Three Lines of Defense), Federal Reserve/OCC/FDIC SR 23-4 (Third-Party Risk Management), FFIEC IT Examination Handbook, EU Digital Operational Resilience Act (**DORA**, Regulation (EU) 2022/2554), SOX 404 ITGC (Change Management & Segregation of Duties), PCI DSS v4.0.1, SWIFT CSP, GLBA Safeguards Rule, and **SEC Rule 17a-4 / FINRA 4511** (WORM non-rewriteable, non-erasable audit retention).

*(Technical architecture provides foundational controls; formal regulatory compliance requires 2LoD Risk attestation, 3LoD Internal Audit validation, and operational adherence.)*

---

## 3. Requirements & Non-Negotiable Architectural Invariants

### 3.1 Core Functional Requirements

| ID | Functional Requirement |
|---|---|
| FR-01 | Ingest new, updated, reopened, and regressed GitGuardian incidents via HMAC-verified webhooks and quota-aware API reconciliation. |
| FR-02 | Normalize incidents into a 1-to-many multi-target canonical model supporting multi-repository, multi-branch, and multi-database credential reuse. |
| FR-03 | Classify all eight GitGuardian detector families using a Cosign-signed GitOps Detector Capability Registry, enforcing specific-over-generic precedence and fail-closed `T0` routing for unknown/unreviewed detectors. |
| FR-04 | Retrieve incident/occurrence/location metadata from GitGuardian using a Read-Only SAT, expanding non-default release branches/tags and fetching exact-commit source context via an enclave-hosted Read-Only GitHub App. |
| FR-05 | Construct deterministic static AST configuration graphs and corroborate effective runtime configuration across Harness, OCP/Kubernetes, Vault metadata, ServiceNow CMDB, and live database telemetry (`V$SESSION`, Unified Audit, `DBA_DB_LINKS`). |
| FR-06 | Block automated validation or rotation whenever SOR mapping is ambiguous, stale, unregistered, or exhibits unmapped shadow consumers. |
| FR-07 | Execute two-stage credential validation (non-intrusive metadata pre-check followed by bounded single-shot allowlisted TCPS probe) preserving provider-specific error semantics. |
| FR-08 | Deterministically evaluate risk, autonomy tier (`T0–T3`), SOX 404 SoD, ServiceNow change blackout conflicts, Oracle rollover readiness, and Kill Switch state via OPA/Rego. |
| FR-09 | Execute staged credential replacement, Vault publication, consumer-drain verification, and revocation through zone-isolated deterministic gRPC provider adapters using 5–15 minute PAM/JIT tokens. |
| FR-10 | Remediate source/configuration files via deterministic AST codemod plugins (with sandboxed private-LLM fallback and deterministic diff guardrails) and PR-only GitHub App automation without `workflows:write`. |
| FR-11 | Coordinate CI/SAST/SCA/GHAS validation, human CODEOWNERS merge, Harness controlled rollout, runtime reload verification, and independent old-credential rejection testing. |
| FR-12 | Persist secret-free, cryptographically hash-chained, KMS-signed evidence for every state transition to 7-year WORM storage and ServiceNow prior to closure. |

### 3.2 Non-Negotiable Architectural Invariants

1. **Zero Human PATs in Automation (INV-01):** No production microservice uses a human Personal Access Token or requires enabling GitGuardian's tenant-wide cleartext occurrence-content API toggle.
2. **Zero-Secret Workflow Bus (INV-02):** Raw secrets never enter Temporal history, Kafka topics, Control Plane databases, LLM prompts, traces, tickets, or PRs; raw bytes reside exclusively in enclave HSM/KMS-wrapped RAM (`TTL <= 120s`).
3. **Outbound-Only Enclave Isolation (INV-03):** Execution Planes inside PCI CDE, SWIFT, Corp Prod, and Regional enclaves expose zero inbound ports to the Control Plane; all communication is outbound SPIFFE/mTLS pull.
4. **Deterministic Core; Minimal Bounded LLM (INV-04):** An LLM never scores risk, never sets autonomy tiers, never selects adapters or target endpoints, and never invokes write-capable tools.
5. **Prevent First via GHAS Push Protection (INV-05):** Pre-commit/push blocking with Delegated Bypass API governance operates continuously alongside post-detection remediation.
6. **Three-Way SOR & Shadow-Consumer Hard Stop (INV-06):** Static config and CMDB alone are insufficient; any unmapped consumer observed in live telemetry forces Tier-3 Human Control.
7. **Target-Scoped Validity & Lockout Protection (INV-07):** Unknown/failed checks never prove invalidity; failure on one endpoint never asserts global invalidity; active probes abort if `LCOUNT` headroom < 3.
8. **Forward Compensation Only (INV-08):** Recovery always provisions a fresh replacement credential—never rolling back to or re-enabling compromised material.
9. **Cryptographic SoD & PAM/JIT (INV-09):** Separate identities enforce discovery, PR creation, human approval, privileged rotation, and deployment; adapters hold zero standing administrative privileges.
10. **Instant Blast-Radius Containment (INV-10):** Global & Per-Provider Kill Switch halts all non-read execution in <5 seconds, reinforced by an automated Anomaly Tripwire and per-cluster rotation caps.
11. **Fail-Closed Registry & Policy Evolution (INV-11):** Unrecognized or unapproved detectors route deterministically to `T0 Observe-Only`.
12. **Immutable Non-Repudiation (INV-12):** All security-relevant transitions are hash-chained, KMS-signed, and sealed to 7-year WORM storage.

---

## 4. Target Logical & Physical Topology

The platform separates a **Multi-Region Zero-Secret Control Plane** from **Zone-Isolated Execution Planes** co-located inside each network compliance and geographic residency enclave. This prevents PCI DSS CDE, SWIFT CSP, and sovereign data-residency boundaries from leaking into orchestration or LLM infrastructure.

### 4.1 Enterprise Logical & Multi-Enclave Architecture

```mermaid
flowchart TB
    subgraph EXT["Detection, Source Control, ITSM and CI/CD"]
        GG["GitGuardian Enterprise (Self-Hosted Preferred; Read-Only SAT)"]
        GHEC["GitHub Enterprise Cloud + GHAS Push Protection"]
        SNOW["ServiceNow CMDB (IRE) and Change API (sn_chg_rest)"]
        HAR["Harness NextGen CI/CD"]
    end

    subgraph CP["Zero-Secret Control Plane (Multi-Region Active/Passive - US / EU / UK / APAC)"]
        ING["HMAC Webhook Receiver + Quota-Aware API Reconciler"]
        KAF["Kafka Priority Queues (P0 Public / P1 Prod / P2 NonProd / P3 Generic)"]
        KS["Global & Per-Provider Kill Switch + Anomaly Tripwire (<5s Halt)"]
        TEMP["Temporal Durable Workflow Engine (KMS Payload Codec + Active DLP Guard)"]
        REG["Cosign-Signed GitOps Detector Capability Registry"]
        CORR["Deterministic Multi-Target Graph, CMDB & Telemetry Correlator"]
        OPA["Deterministic Risk Engine + OPA/Rego Policy Decision Point"]
        LLM["Regional Private LLM Enclave (Vertex AI VPC-SC / Azure OpenAI Private Link, ZDR)"]
        MCP["Optional Read-Only MCP Gateway (OAuth 2.1 + PKCE + RFC 8707)"]
        PRBOT["GitHub Remediation Engine (AST Codemods + App B: No workflows:write)"]
        WORM["SEC 17a-4 WORM Audit Store (7-Yr Object Lock + SHA-256 Chain + SIEM)"]
    end

    subgraph EP1["Execution Plane: PCI DSS CDE / SWIFT Enclave (Zero Inbound Ports)"]
        P1["Outbound mTLS Pull Worker (SPIFFE Attested)"]
        C1["Ephemeral Secret Custody (HSM/KMS Memory-Only, TTL 120s)"]
        R1["Sandboxed Redactor + Read-Only GitHub App A (gVisor/Kata)"]
        T1["Read-Only Runtime Collectors (OCP PodSpec / Oracle V$SESSION / Vault Metadata)"]
        V1["Two-Stage Validation Broker (Pinned IP / TCPS mTLS Allowlist)"]
        A1["Deterministic Provider Adapters + PAM/JIT Token Broker"]
        DB1["Enclave Targets (Oracle RAC TCPS, HashiCorp Vault + VSO, OCP, Cloud IAM)"]
    end

    subgraph EP2["Execution Plane: Corp Prod & Sovereign Regional Enclaves (US / EU / UK / APAC)"]
        P2["Identical Outbound mTLS Pull Worker Stack (Jurisdiction-Pinned)"]
        DB2["Regional Enclave Targets (Oracle, Vault, AKV/GSM, Entra/GCP IAM, OCP)"]
    end

    GG -->|"Signed Webhook + SAT"| ING
    ING --> KAF --> TEMP
    KS -.->|"Instant T0 Halt"| OPA
    KS -.->|"Circuit Break"| P1
    KS -.->|"Circuit Break"| P2
    TEMP <--> REG
    TEMP --> CORR
    CORR <--> SNOW
    CORR <--> HAR
    CORR --> OPA
    TEMP -.->|"Redacted Advisory Triage / Patch Synthesis Only"| LLM
    LLM <-->|"Audience-Bound Read-Only"| MCP
    OPA -->|"Signed ES384 Action JWT (exp<=300s)"| TEMP
    P1 -->|"Outbound mTLS Pull Job"| TEMP
    P2 -->|"Outbound mTLS Pull Job"| TEMP
    P1 <--> C1
    P1 --> R1
    R1 -->|"Exact Commit SHA Read"| GHEC
    P1 --> T1 --> DB1
    P1 --> V1
    V1 <--> C1
    V1 --> DB1
    P1 --> A1
    A1 <--> C1
    A1 --> DB1
    P2 --> DB2
    TEMP --> PRBOT -->|"Remediation PR Only"| GHEC
    TEMP --> HAR
    TEMP --> SNOW
    TEMP --> WORM
    A1 --> WORM
    V1 --> WORM
```

### 4.2 Component Responsibilities & Strict Prohibitions

| Component | Authoritative Responsibility | Strict Technical Prohibition |
|---|---|---|
| **Webhook Receiver & Reconciler** | Verify HMAC-SHA256 + timestamp (`<=60s`), deduplicate, enforce >=40% GitGuardian CI quota reserve, enqueue to Kafka. | Never execute provider actions inline, hold PATs, or store cleartext secret payloads. |
| **Kafka Priority Backbone** | Partition by `keyed_hmac_fingerprint` across 4 priority topics (P0–P3) with DLQs and backpressure. | Never store raw secrets; never allow P3 backlog to starve P0/P1 consumers. |
| **Temporal Control Plane** | Own 100% of workflow durability, multi-day HITL signals, timers, retries, and compensation; enforce KMS Payload Codec + active DLP rejection. | Never persist raw secrets or unredacted snippets in workflow event history. |
| **Signed GitOps Registry** | Map GitGuardian `detector_id` to family, adapter, strategy, TTL lag, and governance tier; verify Cosign signatures at load. | Never scrape HTML documentation; never auto-enable unreviewed detectors for writes. |
| **OPA / Rego PDP** | Deterministically compute risk and tier (`T0–T3`), enforce Kill Switch, SoD, blackout windows, Oracle rollover gates, and issue signed Action JWTs. | Never accept LLM-supplied risk tiers, endpoints, or privilege escalations as authoritative. |
| **Enclave Pull Worker & Custody** | Poll jobs over outbound mTLS; fetch exact commit via App A; hold raw secret in HSM-wrapped RAM (`TTL<=120s`); emit redacted AST graph + `custody_ref`. | Never open inbound ports, swap secrets to disk, or execute repo scripts/build hooks. |
| **Two-Stage Validation Broker** | Execute Stage 1 DB metadata pre-check; execute Stage 2 single-shot TCPS probe using enclave-local signed CI inventory, pinned IP, and verified server cert. | Never test repo-supplied hostnames, retry `ORA-01017`, or probe when `LCOUNT` headroom < 3. |
| **Deterministic Provider Adapters** | Verify OPA Action JWT + `fencing_token`, checkout 5–15m PAM/JIT token, execute idempotent staged rotation/revocation, emit signed WORM evidence. | Never run as LLM tools, hold standing admin credentials, or restore compromised secrets. |
| **Regional Private LLM Service** | Execute two stateless redacted activities: generic-secret advisory triage and sandboxed code-patch synthesis inside regional VPC-SC / Private Link. | Never receive raw secrets, cross jurisdiction boundaries, or access DB/Vault/Cloud networks. |
| **GitHub PR Remediation Engine** | Apply deterministic AST codemods first (sandboxed LLM fallback), enforce Diff Guardrail + CI/SAST/GHAS, open PR via GitHub App B. | Never hold `workflows:write`, bypass branch protection, or self-merge production PRs. |

---

## 5. Detection, Ingestion & Incident-Storm Architecture

### 5.1 GitGuardian Enterprise Deployment & GHAS Push Protection

- **GitGuardian Enterprise Self-Hosted (Recommended Standard):** Eliminates the SaaS 1,000-occurrence/incident cap, maintains all incident and occurrence metadata inside bank VPC/data-residency boundaries, and serves APIs via `https://<internal-gg-host>/exposed/v1/...`. Registry versions are pinned to the monthly/quarterly Self-Hosted engine release cycle. Where SaaS is used for non-sovereign tenants, the ingestion layer explicitly detects `occurrence_cap_hit` and enforces SaaS IP allowlisting.
- **Upstream Prevention via GHAS Push Protection:** Deployed across all GHEC organizations with enterprise custom secret patterns and governed via the GHAS Delegated Bypass REST API (`/secret-scanning/push-protection/bypass-requests`). Blocking 70–85% of leaks prior to commit reduces downstream remediation volume and exposure dwell time.
- **Workspace Quota Preservation:** Because GitGuardian enforces API quotas at the **workspace level**, the platform's API client enforces a distributed token-bucket ceiling that reserves **>=40% of total workspace quota** exclusively for developer `ggshield` CI/CD pipelines.

### 5.2 Event Ingestion, Reconciliation & 4-Lane Priority Queueing

1. **HMAC-Verified Custom Webhooks:** The ingress receiver validates the GitGuardian HMAC-SHA256 signature (`timestamp + signature_token`), drops requests outside a strict `<=60s` clock-skew window to stop replays, deduplicates on `(event_type, incident_id, occurrence_id, timestamp)`, and persists to Kafka prior to returning `202 Accepted`.
2. **Scheduled Quota-Aware API Reconciler:** Compensates for best-effort webhook delivery by polling cursor-paginated incident updates (`GET /v1/incidents/secrets`) every 5 minutes, detecting missed events, status drift, and reopened regressions.
3. **Kafka 4-Lane Priority Architecture:** Partitioned by `keyed_hmac_fingerprint` to guarantee serial execution per physical secret while isolating incident storms:
   - `rem.events.p0.public_valid` — Public valid exposures (SLA < 5 min to triage/emergency containment).
   - `rem.events.p1.prod_valid` — Production internal valid exposures (governed by per-cluster rotation concurrency caps).
   - `rem.events.p2.nonprod_valid` — Non-production valid exposures (throttled worker pool).
   - `rem.events.p3.generic_historical` — Generic detectors and bulk historical scans (strict rate ceiling + DLQ spillover so backlog never starves P0/P1).

---

## 6. Zero-PAT Repository Intelligence & Ephemeral Secret Custody

Repository context retrieval is **GitGuardian-first for incident metadata** and **enclave-isolated via Read-Only GitHub App A for exact-commit source content**, eliminating human PAT usage and workspace-wide cleartext API exposure.

### 6.1 Progressive Retrieval & Enclave Secret Custody Flow

```mermaid
flowchart TD
    A["Temporal Workflow Starts (Read-Only GitGuardian SAT)"] --> B["GET /v1/incidents/secrets/{id} (Detector, Status, Grouping Mode)"]
    B --> C["GET /v1/occurrences/secrets?incident_id={id} (Full Cursor Pagination)"]
    C --> D["GET /v1/incidents/secrets/{id}/locations (Default Branch Matches)"]
    D --> E{"Non-Default Release/Hotfix Branches, Tags, or 1000-Cap Detected?"}
    E -->|Yes| F["Schedule Enclave Non-Default Ref Discovery via GitHub App A"]
    E -->|No| G["Dispatch Enclave Context Job (Repo, Exact Commit SHA, Path, Offsets)"]
    F --> G

    subgraph ENCLAVE["Zone-Isolated Enclave (gVisor/Kata Sandboxed Worker - Zero Disk Persistence)"]
        G --> H{"Is Exact Commit SHA Reachable in GHEC?"}
        H -->|"No (Force-Pushed / Purged)"| I["Return COMMIT_UNREACHABLE -> Route to Break-Glass Human Triage"]
        H -->|Yes| J["Read-Only GitHub App A (contents:read, metadata:read)"]
        J --> K{"File Size > 1 MB?"}
        K -->|Yes| L["GET /repos/{o}/{r}/git/blobs/{sha} (Hard Cap 10 MB, Reject Symlinks)"]
        K -->|No| M["GET /repos/{o}/{r}/contents/{path}?ref={commit_sha}"]
        L --> N["Extract Secret Span by Match Offsets -> Store in HSM Ephemeral Custody (TTL 120s)"]
        M --> N
        N --> O["Redact Secret + High-Entropy Tokens + Compute Keyed HMAC Fingerprint"]
        O --> P["Deterministic AST/Config Parser (Spring, YAML, Helm, TNS, JNDI, TF)"]
        P --> Q{"Unresolved Local Config Refs? (Bounded Depth <= 3, Max 20 Files)"}
        Q -->|Yes| J
        Q -->|No| R["Zeroize Memory Buffers -> Return Redacted Graph + Opaque custody_ref"]
    end

    R --> S["Control Plane Temporal Activity (KMS Payload Codec + Active DLP Guard)"]
```

### 6.2 Ephemeral Custody & Zero-Secret Workflow Bus Mechanics

- **Enclave HSM/KMS Ephemeral Secret Custody:** Stores transient raw secret bytes solely in non-swappable (`mlock`) HSM/KMS-encrypted memory inside the target security enclave (`TTL <= 120s`, bound to a single-use cryptographic `nonce`, `workflow_id`, and `enclave_zone`). Only an opaque handle (`custody://us-east-pci-cde/ephem-7b31a`) crosses back to the Control Plane. If human approval spans hours/days and the TTL expires before post-revocation verification, the enclave deterministically re-fetches the exact commit SHA via App A at verification time.
- **Sandboxed File Fetch Protections:** Runs inside gVisor/Kata containers with read-only rootfs and zero shell/interpreter binaries. Enforces GitHub Git Blobs API fallback for files >1 MB (hard ceiling 10 MB), rejects symlinks escaping repository root, detects submodule pointers explicitly, caps recursion depth at 3 (max 20 referenced files), and never executes `Dockerfile`, `Makefile`, Helm hooks, or CI scripts.
- **Temporal Payload Codec + Active DLP Interceptor:** Every Temporal activity payload is envelope-encrypted via KMS and inspected by an inline regex/entropy/prefix DLP scanner prior to serialization. Any raw secret detection aborts the write immediately and fires a Sev-1 SOC alert.

---

## 7. Canonical Multi-Target Data Model & Signed GitOps Registry

### 7.1 Canonical Multi-Target Incident Envelope (Schema v3.0)

Models **1-to-many target resolution, consumer mapping, and per-target validation** for credentials reused across multiple databases, applications, or environments, and tracks `remediation_generation` across regressions.

```json
{
  "schema_version": "3.0",
  "workflow_id": "rem-bank01-fp_9a8f2c-gen1",
  "remediation_generation": 1,
  "data_residency_region": "US",
  "source_system": {
    "vendor": "gitguardian",
    "deployment_mode": "self_hosted",
    "grouping_mode": "per_secret",
    "occurrence_cap_hit": false,
    "incident_id": "GG-123456",
    "secret_id": "GG-SEC-987654",
    "incident_kind": "internal_secret"
  },
  "detector": {
    "detector_id": "oracle_jdbc_credentials",
    "detector_family": "credentials",
    "specificity": "specific",
    "provider": "oracle",
    "provider_category": "data_storage",
    "registry_version": "2026.12.04-signed",
    "registry_digest_sha256": "e3b0c44298fc1c149afbf4c8996fb924"
  },
  "secret_reference": {
    "keyed_hmac_fingerprint": "hmac-sha256:v3:opaque-digest",
    "enclave_zone": "us-east-pci-cde",
    "ephemeral_custody_ref": "custody://us-east-pci-cde/ephem-7b31a",
    "custody_expires_at": "2026-12-14T18:02:00Z"
  },
  "exposure_scope": {
    "public_exposure": false,
    "occurrences_total": 4,
    "repositories_affected": 2,
    "default_branch_locations": 2,
    "non_default_release_refs": ["release/2026.12", "hotfix/pay-91"],
    "earliest_commit_timestamp": "2026-11-02T14:22:10Z"
  },
  "resolved_targets": [
    {
      "target_id": "tgt-01",
      "enclave_zone": "us-east-pci-cde",
      "application_ci": "APP-PAYMENTS-CORE",
      "database_ci": "ORACLE-PAYMENTS-PROD-01",
      "environment": "PRODUCTION",
      "account": "PAYMENTS_APP",
      "endpoint_fingerprint": "tcps://oracle-scan-prod.bank.net:1522/payments.bank.net",
      "resolution_status": "RESOLVED",
      "shadow_consumers_detected": false,
      "mapped_consumers": [
        {"type": "ocp_deployment", "id": "payments-prod/payments-api", "vault_ref": "vault://prod/payments/oracle"}
      ],
      "freshness": {"observed_at": "2026-12-14T18:00:00Z", "deployment_id": "har-9876", "status": "CURRENT"}
    }
  ],
  "target_validations": [
    {
      "target_id": "tgt-01",
      "precheck": {
        "account_status": "OPEN",
        "password_change_date": "2026-08-01T00:00:00Z",
        "rollover_supported": true,
        "rollover_window_seconds": 86400,
        "legacy_10g_verifier_present": false,
        "lcount_headroom": 8
      },
      "active_probe": {
        "executed": true,
        "status": "VALID",
        "provider_error_code": null,
        "tested_at": "2026-12-14T18:00:45Z"
      }
    }
  ],
  "governance": {
    "compliance_scopes": ["PCI_DSS_CDE", "SOX_404", "DORA_CRITICAL"],
    "computed_tier": "T2",
    "servicenow_change_id": "CHG0098412",
    "change_conflict_clear": true,
    "kill_switch_state": "ACTIVE"
  }
}
```

### 7.2 Cosign-Signed GitOps Detector Capability Registry

The Detector Capability Registry is maintained as a version-controlled, **Cosign-signed GitOps YAML catalog** pinned to the bank's deployed GitGuardian detection-engine release. Updates follow pull-request review by Application Security and Provider Engineering, automated JSON Schema/conformance validation in CI, and cryptographic bundle signing. Any unrecognized `detector_id` or entry in `discovered`/`review_required` status fails closed to **`T0 Observe-Only`** and automatically opens an AppSec onboarding PR.

```yaml
registry_schema_version: "3.0"
gitguardian_engine_version: "2026.11.0-selfhosted"
signed_by: "spiffe://bank.net/ns/sec-platform/sa/registry-signer"

detector:
  id: "oracle_jdbc_credentials"
  display_name: "Oracle Database JDBC Credentials"
  family: "credentials"                 # Canonical GitGuardian family (1 of 8)
  specificity: "specific"               # specific | generic | custom
  provider: "oracle"
  provider_category: "data_storage"

secret_structure:
  cardinality: "tuple"                  # single | tuple | bundle | key_pair
  components:
    - { name: "username", sensitive: false }
    - { name: "password", sensitive: true }
    - { name: "host_or_tns", sensitive: false }

capabilities:
  gitguardian_validity_check: false
  gitguardian_native_revoker: false
  native_revoker_auto_resolves_incident: false
  custom_provider_adapter: true
  adapter_id: "oracle-rollover-adapter"
  adapter_min_version: "1.0.0"
  supports_dual_credential_overlap: true
  token_revocation_propagation_seconds: 0  # Non-zero for JWT/OAuth/IAM eventual consistency

remediation:
  primary_strategy: "staged_password_rollover"
  emergency_strategy: "immediate_password_change"
  target_runtime_pattern: "vault_oracle_static_role_vso"
  code_remediation_plugin: "java_spring_datasource_codemod"
  verification_profile: "oracle_rollover_drain_and_reject"

governance:
  default_tier: "T2"
  force_t3_conditions:
    - "shadow_consumers_detected == true"
    - "rollover_supported == false"
    - "account_privilege in ['DBA', 'SYSDBA', 'SHARED_ENTERPRISE']"
  allowed_enclaves: ["corp-prod", "us-east-pci-cde", "eu-prod"]
  lifecycle_status: "approved"          # discovered | review_required | approved | deprecated | blocked
  approved_by: ["appsec-lead@bank.net", "oracle-dba-architect@bank.net"]
```

### 7.3 Universal Remediation Strategy Catalog (Eight Canonical Families)

| Detector Family | Primary Remediation Strategy | Provider Lifecycle & Verification Semantics | Default Prod Tier |
|---|---|---|---|
| `credentials` | `staged_password_rollover` / `vault_dynamic_migration` | Oracle requires `PASSWORD_ROLLOVER_TIME` (19c RU19.12+), zero legacy 10g verifiers, and zero unmapped `V$SESSION` consumers; otherwise escalate to T3 DBA manual. | `T2` / `T3` |
| `token` | `dual_key_staged_replace` / `workload_identity_migration` | Issue replacement scoped key/token -> migrate consumers -> verify usage -> `disable` before `delete`; honor IAM eventual-consistency propagation (30s–5m). | `T1` (Non-Prod) / `T2` (Prod) |
| `oauth_token` | `oauth_revoke_and_reissue` | Distinguish access token, refresh token, client secret; track `token_revocation_propagation_seconds` (stateless JWTs remain active until `exp`), trigger CAE/session revocation, and activate SIEM abuse watch. | `T2` / `T3` |
| `cryptographic_key` | `key_pair_replacement` / `encryption_key_envelope_migration` | Classify purpose (auth vs. signing vs. KEK/DEK) first; never delete encryption keys without NIST SP 800-57 versioned rewrap/re-encrypt and verified backup recovery. | `T3` |
| `certificate` | `certificate_reissue` | Distinguish exposed private key/keystore password from public certificate material; verify deployed serial, chain, SANs, and CRL/OCSP propagation. | `T2` (Leaf) / `T3` (Root/CA) |
| `webhook_url` | `webhook_regeneration` | Regenerate endpoint/signing secret at producer and receiver; validate signed delivery and rejection of old endpoint/HMAC. | `T1` / `T2` |
| `identifiers` | `correlate_and_verify_non_secret` | Correlate with companion credentials; do not invoke revocation on bare identifiers. | `T0` |
| `other` (Generic) | `advisory_triage_and_escalate` | Specific detector takes precedence if present on same fingerprint; generic matches receive bounded LLM advisory summary with zero automated writes until human attribution. | `T0` / `T3` |

---

## 8. Runtime Configuration Intelligence, Live Telemetry & SOR Resolution

Static repository configurations are untrusted inputs that frequently diverge from active production deployments, and enterprise CMDBs alone may lag behind microservice changes or omit legacy batch consumers. The platform therefore enforces **three-way corroboration**: deterministic static AST configuration graphs + live runtime deployment metadata + live database/vault telemetry, reconciled against ServiceNow CMDB and the authoritative database inventory.

### 8.1 Multi-Source SOR & Shadow-Consumer Corroboration Flow

```mermaid
flowchart LR
    S1["Static AST Config Graph (Spring, YAML, Helm, TNS, JNDI, Terraform)"] --> MERGE["Deterministic Precedence Resolver (Runtime > Harness > Env > Defaults)"]
    S2["Harness Execution + Overrides V2 API Metadata"] --> MERGE
    S3["OCP Read-Only Workload Collector (PodSpec, ConfigMaps, VSO/ESO CRDs - Zero Secret Values)"] --> MERGE
    S4["Vault Metadata API (Path, Version, Workload Access Audit - Zero Secret Values)"] --> MERGE

    MERGE --> NORM["Canonical Endpoint Normalizer (RAC SCAN / Service / PDB / TCPS / Account)"]
    NORM --> CMDB["ServiceNow CMDB CI + Authoritative Oracle Inventory"]
    NORM --> LIVE["Enclave Live Telemetry (Oracle V$SESSION + 30d Unified Audit + DBA_DB_LINKS)"]

    CMDB --> GATE{"Three-Way Corroboration & Freshness Gate (SLO <= 24h)"}
    LIVE --> GATE

    GATE -->|"1 Approved CI + All Consumers Mapped + Fresh"| R1["RESOLVED (Eligible for Validation & Policy Gate)"]
    GATE -->|"Unmapped Hosts/Programs in V$SESSION / Batch / ETL / DB Links"| R2["SHADOW_CONSUMERS_DETECTED (Force T3 Human Control)"]
    GATE -->|"Multiple Candidate CIs or Environment Mismatch"| R3["AMBIGUOUS (Block Validation + Open CMDB Discovery Task)"]
    GATE -->|"Missing Ref / Unregistered Host / Outside Allowlist"| R4["UNRESOLVED_OR_DISALLOWED (Hard Deny Validation)"]
    GATE -->|"Deployment Observation > Freshness SLO"| R5["STALE (Refresh Runtime Collectors Before Proceeding)"]
```

### 8.2 Discovery Controls Across Application & Runtime Layers

- **Static AST/Config Graph:** Parses Java/Spring Boot (`@ConfigurationProperties`, `application*.yml`, `spring.config.import`, JNDI names), Python/Node.js config loaders, Oracle Net descriptors (`(DESCRIPTION=...)`, Easy Connect, `tnsnames.ora`, `TNS_ADMIN`), Helm values/Kustomize overlays, and Terraform references without ever rendering Helm hooks or executing build scripts. Every graph edge preserves source provenance and confidence.
- **OpenShift / Kubernetes Metadata-Only Collector:** Because standard Kubernetes RBAC cannot return metadata-only on `GET /secrets` (returning base64 secret values instead), the enclave OCP collector is **explicitly denied `get/list/watch` on `core/secrets`**. It inspects `Deployments`, `StatefulSets`, `CronJobs`, `ConfigMaps`, `VaultStaticSecret`/`VaultDynamicSecret` (VSO), and `ExternalSecret` (ESO) CRDs to map workload secret references and active deployment generations.
- **Harness NextGen Overrides V2 & Execution Correlator:** Combines Harness Service/Environment Overrides V2 and Last Execution Metadata with the live rendered OCP PodSpec so write-only Harness secrets and runtime expressions (`<+serviceVariables...>`) resolve cleanly to effective non-secret endpoints.
- **Oracle Live Telemetry Consumer Discovery:** An enclave-local, DBA-approved read-only Oracle stored procedure/view returns active `V$SESSION` client hosts/OS users/programs, 30-day distinct consumer aggregates from `UNIFIED_AUDIT_TRAIL`, and references in `DBA_DB_LINKS`. Any consumer host or program absent from the mapped OCP/Harness application inventory (e.g., Autosys/Control-M batch jobs, Informatica ETL, legacy WebSphere/WebLogic pools) deterministically triggers `SHADOW_CONSUMERS_DETECTED` and routes to Tier-3 Human Control.
- **CMDB Anti-Tampering Guard:** Tier-0 and Tier-1 CIs are locked against automated criticality downgrades; any CMDB owner or criticality modification occurring within 30 days prior to a secret incident triggers a security alert and enforces `T3`.

---

## 9. Two-Stage Credential Validation & Oracle Rollover Lifecycle

Credential validation and Oracle password rotation are architected to prove cryptographic validity and revocation safely without triggering `ORA-01017` retry storms or `ORA-28000` production account lockouts.

### 9.1 Oracle Two-Stage Validation & Rollover State Machine

```mermaid
stateDiagram-v2
    [*] --> STAGE1_PRECHECK: SOR RESOLVED + Signed OPA Token
    STAGE1_PRECHECK --> ALREADY_ROTATED: PASSWORD_CHANGE_DATE > commit_ts (Not In Rollover)
    STAGE1_PRECHECK --> ACCOUNT_LOCKED: DBA_USERS Status LOCKED
    STAGE1_PRECHECK --> SHADOW_HOLD: Unmapped Consumers Found in V$SESSION / Audit
    STAGE1_PRECHECK --> LCOUNT_GUARD_HOLD: LCOUNT Headroom < 3 (Unsafe to Probe)
    STAGE1_PRECHECK --> STAGE2_BOUNDED_PROBE: Status OPEN + LCOUNT Headroom >= 3

    STAGE2_BOUNDED_PROBE --> CONFIRMED_VALID: TCPS Auth Succeeded (SELECT 1 FROM DUAL)
    STAGE2_BOUNDED_PROBE --> TARGET_INVALID: ORA-01017 (Scoped to This Target Only)
    STAGE2_BOUNDED_PROBE --> EXPIRED: ORA-28001
    STAGE2_BOUNDED_PROBE --> VALID_EXPIRING: ORA-28002 (Grace Period)
    STAGE2_BOUNDED_PROBE --> UNVERIFIABLE: ORA-12154 / ORA-12514 / TLS / Timeout

    CONFIRMED_VALID --> ROLLOVER_ELIGIBILITY: OPA Approves T2 Rotation
    VALID_EXPIRING --> ROLLOVER_ELIGIBILITY: OPA Approves T2 Rotation

    ROLLOVER_ELIGIBILITY --> STAGE_ROLLOVER: Oracle 19c RU19.12+ & PASSWORD_ROLLOVER_TIME Set & No 10g Hash
    ROLLOVER_ELIGIBILITY --> T3_DBA_MANUAL: Rollover Unavailable or Legacy 10g Verifier

    STAGE_ROLLOVER --> VAULT_STAGED: ALTER USER (Dual-Password Active) + Stage New Vault Version
    VAULT_STAGED --> CONSUMERS_MIGRATING: PR Merged + Harness Rollout + VSO Mount + Pool Refresh
    CONSUMERS_MIGRATING --> VERIFY_DRAIN: Confirm Zero Old-Password Logins in Audit / V$SESSION
    VERIFY_DRAIN --> EXPIRE_ROLLOVER: ALTER USER EXPIRE PASSWORD ROLLOVER PERIOD
    EXPIRE_ROLLOVER --> VERIFY_OLD_REJECTED: Single-Shot Bounded Probe (ORA-01017 Expected)
    VERIFY_OLD_REJECTED --> VERIFIED_CONTAINED: Signed Evidence Written to WORM Store

    ALREADY_ROTATED --> CHECK_OTHER_TARGETS: Evaluate Remaining Multi-Target Matrix
    TARGET_INVALID --> CHECK_OTHER_TARGETS: Never Assert Global Invalidity
    ACCOUNT_LOCKED --> T3_DBA_MANUAL
    SHADOW_HOLD --> T3_DBA_MANUAL
    LCOUNT_GUARD_HOLD --> T3_DBA_MANUAL
    UNVERIFIABLE --> MANUAL_INVESTIGATION
```

### 9.2 Enclave Credential Validation Broker Controls

1. **Stage 1 — Non-Intrusive Metadata Pre-Check:** Queries the enclave Oracle read-only metadata procedure for `ACCOUNT_STATUS`, `PASSWORD_CHANGE_DATE`, `PASSWORD_VERSIONS` (confirming absence of legacy `10G` hashes that break gradual rollover), `PROFILE.PASSWORD_ROLLOVER_TIME`, `PROFILE.FAILED_LOGIN_ATTEMPTS`, and current failed-login count (`LCOUNT`). If `PASSWORD_CHANGE_DATE > earliest_commit_timestamp` and the account is not `OPEN & IN ROLLOVER`, active authentication probing is skipped to preserve lockout headroom.
2. **Stage 2 — Bounded Single-Shot TCPS Probe:** Runs only when Stage 1 is inconclusive and `LCOUNT` headroom >= 3:
   - **Signed Local Inventory Only:** Resolves `database_ci` strictly against an enclave-local Cosign-signed database inventory table; never accepts hostnames supplied by repository content or an LLM.
   - **SSRF & DNS-Rebinding Defense:** Resolves DNS once, validates the IP against the enclave's allowlisted Oracle DB CIDRs (blocking RFC 3927 `169.254.0.0/16`, loopback, and K8s control plane), and pins the validated IP directly into the socket dialer.
   - **Mandatory TCPS / mTLS:** Enforces TCPS with strict server certificate CN/SAN verification against the enterprise CA/wallet; certificate validation is never relaxed.
   - **Per-Account Serialization:** Distributed fencing lock serializes probes per `(database_ci, account)`; hard cap of 1 attempt with zero retries on `ORA-01017`.

### 9.3 Oracle Error Classification & Decision Matrix

| Oracle Response | Canonical Outcome | Operational Meaning & Action |
|---|---|---|
| Auth succeeds (`SELECT 1 FROM DUAL`) | `VALID` | Active on this specific target CI; proceed to OPA policy and staged rollover. |
| `ORA-01017` | `INVALID_OR_UNAUTHORIZED_ON_TARGET` | Invalid/unauthorized **on this target only**; never mark globally invalid across GitGuardian; evaluate remaining targets in `resolved_targets[]`. |
| `ORA-28001` | `EXPIRED` | Password expired (distinct from administrative revocation); remediate code and evaluate credential reuse. |
| `ORA-28002` | `VALID_EXPIRING` | Authenticated inside grace period; treat as currently usable and rotate. |
| `ORA-28000` | `LOCKED` | Account locked; halt probes immediately and escalate to DBA (`T3`). |
| `ORA-28007` | `ROTATION_POLICY_REJECTED` | Password reuse/complexity constraint rejected replacement; regenerate compliant value via Vault policy. |
| `ORA-12154` / `ORA-12514` | `ENDPOINT_OR_SERVICE_ERROR` | TNS alias or listener service mismatch; no validity conclusion; resolve endpoint mapping. |
| TLS / Cert / Timeout | `FAILED_TO_CHECK` | Inconclusive network/transport check; retain unknown validity. |
| Wallet / Kerberos / External Auth | `CANNOT_CHECK` | Password probe inapplicable; route to mechanism-specific verifier. |

---

## 10. Provider Adapter Framework, PAM/JIT & Enterprise Vault Integration

### 10.1 Deterministic Provider Adapter gRPC SDK

Provider adapters run inside Zone-Isolated Execution Planes as SLSA Level 3 signed, distroless gRPC microservices (never exposed as LLM tools). Every mutating RPC validates a short-lived **OPA Action JWT** (`exp <= 300s`, ES384-signed, single-use `jti`, bound to `workflow_id`, `target_id`, `operation`, and `servicenow_change_id`) alongside a monotonic **`fencing_token`**.

```python
from dataclasses import dataclass
from enum import Enum
from typing import Protocol

class AdapterErrorClass(str, Enum):
    RETRYABLE_TRANSIENT = "retryable_transient"     # 429, 5xx, transient network timeout
    NON_RETRYABLE_AUTHZ = "non_retryable_authz"     # Invalid OPA JWT or PAM denial
    NON_RETRYABLE_PRECOND = "non_retryable_precond" # 10g verifier, shadow consumer, LCOUNT low
    AMBIGUOUS_MUTATION = "ambiguous_mutation"       # Timeout mid-write -> MUST poll/re-read

class AsyncOpState(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    SUCCEEDED = "succeeded"
    FAILED = "failed"
    COMPENSATED = "compensated"

@dataclass(frozen=True)
class ActionToken:
    opa_jwt: str             # Signed OPA decision token (exp <= 300s)
    idempotency_key: str     # sha256(workflow_id + target_id + stage + gen)
    fencing_token: int       # Monotonic distributed lock token

@dataclass(frozen=True)
class OperationHandle:
    operation_id: str
    state: AsyncOpState
    provider_ref: str | None
    error_class: AdapterErrorClass | None
    redacted_evidence_digest: str

class ProviderAdapter(Protocol):
    adapter_id: str
    adapter_version: str

    def preflight_and_discover_consumers(self, target_spec: dict) -> dict: ...
    def stage_replacement(self, target_spec: dict, token: ActionToken) -> OperationHandle: ...
    def verify_consumer_drain(self, target_spec: dict, replacement_version_ref: str) -> dict: ...
    def finalize_revocation(self, target_spec: dict, token: ActionToken) -> OperationHandle: ...
    def verify_old_rejected(self, target_spec: dict, custody_ref: str, token: ActionToken) -> dict: ...
    def poll_operation(self, operation_id: str) -> OperationHandle: ...
    def compensate_forward(self, target_spec: dict, failed_op_id: str, token: ActionToken) -> OperationHandle: ...
```

### 10.2 PAM/JIT Elevation & Enterprise Vault Integration

- **Zero Standing Privileged Credentials (PAM/JIT):** Enclave adapters hold zero standing `DBA` or cloud IAM admin secrets. Upon verifying the OPA Action JWT, the adapter exchanges its SPIFFE SVID and approved `servicenow_change_id` with the enterprise PAM / Vault JIT broker (CyberArk Conjur / HashiCorp Vault Enterprise) for a **5–15 minute scoped token** authorized exclusively for the single target CI/account.
- **HashiCorp Vault + Vault Secrets Operator (VSO):** For Oracle databases and enterprise workloads on OpenShift, standardize on **HashiCorp Vault Oracle Database Secrets Engine** (Static Roles paired with `PASSWORD_ROLLOVER_TIME`, or Dynamic Roles for ephemeral microservices) synchronized into OCP via **Vault Secrets Operator (VSO)** (`VaultStaticSecret` with `allowStaticCreds: true`, or `VaultDynamicSecret`).
- **Azure Key Vault & GCP Secret Manager + ESO:** For cloud-native workloads, integrate Azure Key Vault (respecting 10-second per-vault throttling limits via exponential backoff and Event Grid) and GCP Secret Manager (respecting 64 KiB version caps, 90k/min project quotas, and single-in-flight rotation rules) delivered via **External Secrets Operator (ESO)** or CSI Secrets Store Driver with Workload Identity Federation.
- **Runtime Connection Pool Reload Verification:** Because updating a Vault version does not automatically reload in-memory JVM JDBC pools (HikariCP / Oracle UCP), workloads must use dynamic credential refresh or undergo a Harness-orchestrated rolling restart (or Stakater Reloader) verified by `verify_consumer_drain` before ending Oracle rollover or disabling the old key.

### 10.3 GitGuardian Native Revoker State-Sync Guard

Where the signed Registry authorizes GitGuardian's native revoker (`POST /v1/secrets/{secret_id}/revoke`, authenticating via isolated revoker SAT with scope verified against the deployed GitGuardian OpenAPI specification), the **Native Revoker Wrapper** accounts for GitGuardian automatically resolving an incident immediately upon provider revocation. The platform's Temporal/Canonical database remains the sole remediation System of Record: the wrapper tags the GitGuardian incident `remediation:code_pending` and keeps the enterprise workflow open until PR merge, Harness deployment, non-default branch verification, and WORM closure complete.

---

## 11. Deterministic Core, Policy-as-Code (OPA) & Bounded Private LLM Architecture

All core control-plane logic is deterministic. LLM inference is isolated to two stateless, regional private-endpoint activities with strict schema validation, zero raw secret visibility, and zero write authority.

### 11.1 Deterministic Core & Bounded Private LLM / Read-Only MCP Boundary

```mermaid
flowchart LR
    subgraph UNTRUSTED["Untrusted Repository Data"]
        CODE["Code, Comments, Configs, PR Descriptions"]
    end

    subgraph SANITIZE["Enclave Redaction Boundary"]
        DLP["Deterministic Redactor + Secret/PII Scrubber + Token Budget"]
    end

    subgraph LLM_ENCLAVE["Regional Private LLM Enclave (VPC-SC / Private Link / ZDR / Zero DB/Vault Egress)"]
        ACT1["Temporal Activity 1: Advisory Generic-Secret Triage (Other/Generic Only)"]
        ACT2["Temporal Activity 2: Sandboxed Code-Patch Synthesis (Codemod Fallback Only)"]
        VAL["Strict Pydantic JSON Schema & AST Parser"]
    end

    subgraph MCP_GW["Optional Read-Only MCP Gateway (Zero Write Tools)"]
        AUTH["OAuth 2.1 + PKCE (S256) + RFC 8707 Resource Indicators"]
        TOOLS["Signed Read-Only Tools (Sanitized CMDB Summary, Approved Vault Templates)"]
    end

    subgraph DET_CORE["100% Deterministic Control Plane (Zero LLM Authority)"]
        DIFF["Deterministic Diff Guardrail (No Secret Literals, No Auth/TLS/Workflow Edits)"]
        OPA["OPA/Rego PDP (Independently Computes Risk, Tier, SoD, Blackout, Kill Switch)"]
        HUMAN["Mandatory Human CODEOWNERS + ServiceNow Change Approval"]
    end

    CODE --> DLP
    DLP -->|"Delimited Untrusted Data Only"| ACT1
    DLP -->|"Redacted File + Approved Vault Pattern"| ACT2
    ACT1 <--> AUTH
    ACT2 <--> AUTH
    AUTH -->|"Audience-Bound Token (No Passthrough)"| TOOLS
    ACT1 --> VAL -->|"Advisory Only (Never Grants Writes)"| OPA
    ACT2 --> VAL --> DIFF
    DIFF -->|"Pass SAST/SCA/GHAS/UnitTests"| HUMAN
    DIFF -->|"Policy Violation"| QUAR["Quarantine Patch + Security Alert"]
```

### 11.2 Division of Decision Authority

| Stage | Execution Authority | Scope of Control |
|---|---|---|
| Incident Intake, Deduplication, Priority Routing | Deterministic (Kafka + Temporal) | Full |
| Detector Classification & Strategy Selection | Deterministic Signed GitOps Registry | Full (Fail Closed) |
| Static AST Graph, Runtime/Live Telemetry & SOR Corroboration | Deterministic Enclave Collectors | Full |
| Risk Scoring, Autonomy Tier (`T0–T3`), SoD & Blackout Gating | Deterministic **OPA/Rego PDP** | Authoritative |
| Provider Validation, Rotation, Revocation & Verification | Deterministic Enclave gRPC Adapters | Authoritative (OPA JWT) |
| Generic/Ambiguous Secret Context Triage & Ticket Summary | **Bounded Private LLM Activity 1** | **Advisory Only (Zero Writes)** |
| Non-Standard Code Refactoring Diff Proposal | **Bounded Private LLM Activity 2** | **Sandboxed Proposal (Diff Guardrail + Human Merge)** |
| T2 Production Change & PR Merge; T3 Shared/Privileged/Crypto Actions | **Human Approvers (FIDO2/SSO)** | Final Authority |

### 11.3 Regional Private LLM & Optional Read-Only MCP Security Spec

- **Jurisdiction-Pinned Private LLM Hosting:** LLM calls execute strictly within the incident's `data_residency_region` (`US`, `EU`, `UK`, `CH`, `APAC`) against private regional endpoints (GCP Vertex AI VPC-SC + CMEK or Azure OpenAI Private Link + contractual Zero Data Retention). No cross-border code transfers; zero vendor model training on bank data.
- **Internal mTLS gRPC vs. Read-Only MCP:** All Control-Plane ↔ Enclave execution calls use strongly typed **mTLS gRPC (Protobuf)**. Where MCP is used to provide read-only reference context to the two bounded LLM activities, the MCP Gateway enforces: (1) **OAuth 2.1 + PKCE (`S256`)**, (2) **RFC 8707 Resource Indicators** with strict audience validation (preventing token passthrough and confused-deputy attacks), (3) **Cosign-pinned tool manifest hashes** (preventing tool poisoning), and (4) **strictly zero write-capable tools**.

### 11.4 Autonomy Tiers & Authoritative OPA/Rego Policy Bundle

| Tier | Eligibility Criteria | Execution Behavior |
|---|---|---|
| **T0 – Observe & Triage** | Unapproved/unknown detector, `identifiers`, `other` generic secrets, or Kill Switch active | Ingest, normalize, correlate, WORM audit, open discovery task. **Zero probes or provider writes.** |
| **T1 – Autonomous Non-Prod** | Non-production dedicated app credential, approved adapter, SOR `RESOLVED`, zero shadow consumers | Automated rotation + Vault update + PR creation under pre-approved ServiceNow Standard Change (`sn_chg_rest`). |
| **T2 – Controlled Production** | Production single-app credential/cert with dual-credential overlap (e.g., Oracle `PASSWORD_ROLLOVER_TIME`), zero shadow consumers | Requires ServiceNow Change approval (`change_conflict_clear == true`), SOX 404 SoD, human CODEOWNERS PR merge, Harness gated rollout. |
| **T3 – Human-Controlled** | Shared/privileged accounts (`DBA`/`SYSDBA`), shadow consumers detected, no rollover support, encryption keys, root/intermediate CAs, ambiguous SOR | Automated discovery and evidence assembly only; specialist human executes or explicitly authorizes each step under CAB/Emergency Change. |

```rego
package gsib.secret_remediation.authz

default decision := {"allow": false, "tier": "T3", "reasons": ["fail_closed_default"]}

deny_reasons contains "kill_switch_active" if {
    input.system.kill_switch_mode == "OBSERVE_ONLY"
}
deny_reasons contains "provider_circuit_open" if {
    input.system.provider_circuits[input.detector.provider] == "OPEN"
}
deny_reasons contains "detector_not_approved" if {
    input.registry.lifecycle_status != "approved"
}
deny_reasons contains "enclave_compliance_mismatch" if {
    not input.governance.compliance_scopes_enclave_matched
}
deny_reasons contains "sor_not_resolved" if {
    some t in input.resolved_targets
    t.resolution_status != "RESOLVED"
}
deny_reasons contains "shadow_consumers_detected" if {
    some t in input.resolved_targets
    t.shadow_consumers_detected == true
}
deny_reasons contains "change_blackout_active" if {
    input.governance.change_conflict_clear == false
    not input.emergency_containment_approved
}
deny_reasons contains "oracle_rollover_unavailable" if {
    input.detector.provider == "oracle"
    some t in input.resolved_targets
    t.environment == "PRODUCTION"
    some v in input.target_validations
    v.target_id == t.target_id
    not v.precheck.rollover_supported
}
deny_reasons contains "sod_violation_self_approval" if {
    input.governance.human_approver == input.governance.pr_author_identity
}

decision := {"allow": true, "tier": "T2", "reasons": []} if {
    count(deny_reasons) == 0
    input.governance.servicenow_change_state == "APPROVED"
}
decision := {"allow": false, "tier": "T3", "reasons": deny_reasons} if {
    count(deny_reasons) > 0
}
```

---

## 12. Code Remediation, GitHub Governance & CI/CD Deployment Orchestration

### 12.1 End-to-End Remediation, Deployment & Verification Sequence

```mermaid
sequenceDiagram
    autonumber
    participant GG as GitGuardian (Self-Hosted)
    participant WF as Temporal Control Plane
    participant ENC as Zone Enclave (Redactor/CVB/Adapter)
    participant OPA as OPA Policy Engine
    participant SNOW as ServiceNow (sn_chg_rest / CMDB)
    participant VAULT as Enterprise Vault (VSO)
    participant GH as GitHub (App B PR Bot + Actions)
    participant HAR as Harness + OCP
    participant WORM as WORM Audit Store

    GG->>WF: Signed HMAC Webhook (Incident Created)
    WF->>GG: GET Incident + Occurrences + Locations (Read-Only SAT)
    WF->>ENC: Dispatch Outbound-Pull Context Job (Repo, Commit SHA, Offsets)
    ENC->>GH: Fetch Exact Commit File (Read-Only App A, Blobs API >1MB)
    ENC->>ENC: Store Raw Secret in HSM Custody (TTL 120s) + Redact + AST Parse
    ENC->>WF: Return Redacted Config Graph + Oracle V$SESSION Telemetry + custody_ref
    WF->>SNOW: Correlate App/DB CI + Check Change Blackout Conflict (/conflict)
    WF->>OPA: Evaluate Risk, Tier, Kill Switch, Rollover, SoD, Blackout
    OPA-->>WF: Signed ES384 Action JWT (T2 Prod, Change Required)
    WF->>SNOW: Create Normal/Standard Change (sn_chg_rest) + Wait Approval Signal
    SNOW-->>WF: Human Change Authority Approved (FIDO2/SSO)
    WF->>ENC: Stage Replacement Credential (OPA JWT + Fencing Token + PAM JIT)
    ENC->>VAULT: Stage New Secret Version (Oracle Rollover Open / Dual-Key Created)
    ENC->>WORM: Emit Signed Hash-Chained Staging Evidence
    WF->>GH: Create Remediation PR via App B (Codemod/Sandboxed Patch, No workflows:write)
    GH->>GH: Run CI Unit Tests, SAST, SCA, GHAS Secret Scan + Human CODEOWNERS Merge
    GH-->>WF: PR Merged Signal
    WF->>HAR: Trigger Approved Pipeline Rollout to OCP (Deployment-Freeze Checked)
    HAR-->>WF: Deployment Healthy + VSO Mounted New Version + Pool Drained
    WF->>ENC: Verify Consumer Drain (Zero Old Logins) + Finalize Revocation
    ENC->>ENC: Expire Oracle Rollover / Disable Old Key + Bounded Old-Auth Rejection Check
    ENC->>WORM: Emit Signed Revocation & Verification Evidence
    WF->>GG: Trigger Presence/Validity Check + Apply Final Remediation Tag
    WF->>SNOW: Attach WORM Evidence Digest + Close Change Record
    WF->>WORM: Seal Final Incident Closure Record (7-Yr Object Lock)
```

### 12.2 Dual GitHub App Permissions, Codemods & CI/CD Controls

1. **Dual GitHub App Separation:**
   - **GitHub App A (Enclave Discovery):** `metadata:read` and `contents:read` only; selected-repo installation; HSM-stored private key.
   - **GitHub App B (Remediation PR Bot):** `contents:write`, `pull_requests:write`, `checks:read` only. **Strictly zero `workflows:write`, zero `administration:write`, and zero branch-protection bypass.** Secrets inside `.github/workflows/*` route to advisory GitHub Issues/comments for human maintainers.
2. **Deterministic Codemods First; Sandboxed LLM Patch Second:** Language/framework AST codemod plugins handle enterprise standards across Java/Spring Boot, Python, Node.js, Helm/Kustomize/OCP (`VaultStaticSecret`/`ExternalSecret`), Terraform, and Docker. Bounded LLM Patch Synthesis runs only as a network-isolated fallback when custom application syntax falls outside codemod templates.
3. **Deterministic Diff Guardrail:** Rejects any candidate patch that touches `.github/workflows/*` or security policy files, introduces high-entropy literals, weakens TLS/auth configuration, adds unapproved external URLs/packages, or edits non-allowlisted paths.
4. **Harness Deployment-Freeze & Conflict Gate:** Before initiating rotation or rollout, the orchestrator verifies zero overlapping active Harness executions and confirms `POST /api/sn_chg_rest/v1/change/{sys_id}/conflict` returns clear.
5. **Git History Cleanup Policy:** History rewriting (`git-filter-repo`) is strictly an offline, dual-approved human SRE/AppSec procedure executed only after cryptographic revocation is proven and release-tag reproducibility impacts are approved.

---

## 13. Security Architecture, Threat Controls & GSIB Governance

### 13.1 SOX 404 Segregation of Duties (SoD) Identity Matrix

| Function | Dedicated Non-Human / Human Identity | Explicit SoD Boundary |
|---|---|---|
| Detection & Metadata Ingestion | GitGuardian Read-Only SAT | Cannot revoke secrets, read cleartext occurrence API, or edit code |
| Repository Context Discovery | GitHub App A (`contents:read`, `metadata:read`) | Cannot push branches, create PRs, or alter repo settings |
| Remediation PR Authoring | GitHub App B (`contents:write`, `pull_requests:write`) | Cannot approve/merge PRs, bypass protection, or modify `.github/workflows/*` |
| Code Approval & Merge | Human `CODEOWNERS` Maintainer (FIDO2/SSO) | Must be distinct from PR author identity; enforces dual control |
| Change Authorization | Human Change Authority / CAB (or pre-approved T1 Standard Change) | Platform cannot self-approve Normal or Emergency changes |
| Privileged Credential Mutation | Enclave Adapter SPIFFE ID + PAM/JIT 5–15m Token | Requires signed OPA Action JWT + approved ServiceNow Change ID |
| Production Rollout | Harness Approved Pipeline Execution Identity | Triggered only after PR merge, passing CI/GHAS, and approved Change |

### 13.2 ServiceNow CMDB (IRE) & Change Management (`sn_chg_rest`)

- **Change Management API:** Integrates with `/api/sn_chg_rest/v1/change` (Normal/Emergency) and `/api/sn_chg_rest/v1/change/standard/{template_sys_id}` (T1 Standard Changes), binds affected CIs via `POST /change/{sys_id}/ci`, and gates execution on `POST /change/{sys_id}/conflict` blackout/conflict clearance.
- **CMDB Data Integrity:** Reads `cmdb_ci*` and `cmdb_rel_ci` relationships read-only; any platform-authored CI updates pass strictly through the **Identification and Reconciliation Engine (`/api/now/identifyreconcile`)** with an authorized `sysparm_data_source`.

### 13.3 SEC Rule 17a-4 Immutable WORM Audit Store & SIEM Integration

Every state transition, OPA evaluation, human approval, PAM checkout, provider operation, and verification check emits a secret-free `AuditEvent` written to **7-year WORM storage** (AWS S3 Object Lock Compliance Mode / Azure Immutable Blob Legal Hold / GCP Bucket Lock) and streamed concurrently to enterprise SIEM:

```json
{
  "audit_event_id": "aud-01JFA9...",
  "timestamp_utc": "2026-12-14T18:15:02.114Z",
  "workflow_id": "rem-bank01-fp_9a8f2c-gen1",
  "incident_id": "GG-123456",
  "servicenow_change_id": "CHG0098412",
  "actor": {"type": "enclave_adapter", "spiffe_id": "spiffe://bank.net/ns/pci-enclave/sa/oracle-adapter"},
  "approver": {"human_id": "jsmith@bank.net", "auth_method": "FIDO2_SSO", "change_approval_ts": "2026-12-14T18:05:00Z"},
  "action": "FINALIZE_ORACLE_ROLLOVER",
  "target_ci": "ORACLE-PAYMENTS-PROD-01",
  "policy_bundle_digest": "sha256:88ac91...",
  "registry_digest": "sha256:e3b0c4...",
  "outcome": "SUCCEEDED",
  "prev_event_hash_sha256": "9c21d4...",
  "event_hash_sha256": "4b88e1...",
  "kms_signature": "MEUCIQDf..."
}
```

### 13.4 Security Threat-Control Matrix

| Threat Category | Primary Preventive Controls | Detective & Verification Controls |
|---|---|---|
| **Secret Leakage (Temporal DB / Logs / LLM / Tickets)** | Enclave HSM Ephemeral Custody (`TTL<=120s`); Temporal KMS Payload Codec + active DLP guard; regional ZDR private LLM; sanitized ORA exceptions. | Weekly canary honey-token end-to-end injection test; Sev-1 SIEM alert on any DLP interceptor trip. |
| **Prompt Injection & LLM Hallucination** | Deterministic risk/tier/manifest construction; LLM restricted to advisory triage & sandboxed patch synthesis; Deterministic Diff Guardrail; mandatory human CODEOWNERS merge. | >=500 OWASP LLM01–LLM10 adversarial red-team regression suite blocking every prompt/model release; alert on quarantined diffs. |
| **MCP Confused Deputy / Tool Poisoning** | Internal mTLS gRPC for all execution; zero write tools on optional MCP Gateway; OAuth 2.1 + PKCE (`S256`) + RFC 8707 audience binding; Cosign-pinned tool manifests. | CI/runtime tool-manifest digest verification; SIEM alerts on audience/scope rejection. |
| **SSRF / Rogue Endpoint Validation / DNS Rebinding** | Enclave Validation Broker accepts only signed local `database_ci` inventory entries; DNS resolved once, validated against DB CIDR allowlist, and pinned into socket; strict TCPS cert CN/SAN verification. | Automated SSRF & DNS-rebinding integration tests; egress firewall drop alerts to SOC. |
| **Malicious Repository Content** | gVisor/Kata sandboxed pure-data AST parsers (read-only rootfs, zero shell/interpreters); 10 MB file cap; symlink escape rejection; zero execution of repo scripts/Helm hooks. | Malicious-repo fuzzing suite (symlink traversal, YAML anchors, Helm hook payloads); Falco runtime alerts. |
| **Unauthorized Rotation / Compromised Adapter** | SLSA L3 Cosign-signed containers; OPA ES384 Action JWT (`exp<=300s`, single-use `jti`); monotonic `fencing_token`; PAM/JIT 5–15m token bound to ServiceNow Change ID. | WORM audit correlation alerting on any provider mutation lacking a matching signed Change record. |
| **PCI DSS CDE / SWIFT / Data Residency Contamination** | Outbound-only Zone-Isolated Execution Planes per compliance/geographic enclave; jurisdiction-pinned regional private LLM routing. | Annual PCI QSA segmentation penetration test; automated cross-border routing boundary tests. |
| **Mass-Rotation Self-DoS / Incident Storm** | Global & Per-Provider Kill Switch (<5s halt); 4-lane Kafka priority queues; per-cluster rotation ceilings; >=40% GitGuardian CI quota reserve; Anomaly Tripwire. | 50,000-incident storm load test; quarterly Kill Switch latency game day. |
| **Webhook Replay / Duplicate Mutation / Partial Failure** | HMAC-SHA256 + `<=60s` timestamp check; deterministic Temporal Workflow ID (`rem-{tenant}-{hmac_fp}-gen{N}`); `fencing_token`; `poll_operation` state reconciliation before retry. | Concurrent 50-duplicate webhook chaos test; mid-rotation pod-kill chaos test. |

---

## 14. Operational Resilience, Observability, Verification & Testing Strategy

### 14.1 Durable Workflow State Machine & Recovery Semantics

```text
RECEIVED -> NORMALIZED -> CLASSIFIED -> ENCLAVE_CONTEXT_FETCHED -> SOR_AND_TELEMETRY_CORRELATED
-> VALIDATION_PRECHECKED -> [VALIDATION_PROBED] -> POLICY_EVALUATED -> CHANGE_PENDING_APPROVAL
-> REPLACEMENT_STAGED -> CODE_PR_OPENED -> CI_AND_HUMAN_APPROVED -> HARNESS_DEPLOYING
-> CONSUMER_DRAIN_VERIFYING -> REVOCATION_FINALIZING -> OLD_CREDENTIAL_VERIFIED
-> GITGUARDIAN_AND_BRANCH_VERIFIED -> WORM_EVIDENCE_SEALED -> CLOSED
```

**Exceptional / Compensating States:** `OBSERVE_ONLY_KILLSWITCH`, `AWAITING_T3_HUMAN`, `SHADOW_CONSUMER_HOLD`, `CHANGE_BLACKOUT_DEFERRED`, `COMPENSATE_FORWARD_NEW_CRED`, `AMBIGUOUS_PROVIDER_STATE_HALT`, `FALSE_POSITIVE_APPROVED`, `CLOSED_WITH_RISK_EXCEPTION`.

- **Ambiguous Timeout Handling:** On `AMBIGUOUS_MUTATION`, Temporal never blind-retries a destructive call; it executes `poll_operation` / provider state reconciliation first.
- **Forward Compensation Only:** If a newly staged credential fails health checks, `compensate_forward` generates a fresh safe version and keeps the compromised secret disabled.

### 14.2 Emergency Kill Switch, Anomaly Tripwire & Multi-Region DR

- **Global & Per-Provider Emergency Kill Switch:** Out-of-band signed control operated by SOC / Incident Commander flips OPA and all enclave pull workers to `OBSERVE_ONLY` in **< 5 seconds**.
- **Automated Anomaly Tripwire:** Trips a provider circuit to `OPEN` if within any 15-minute window: (1) >5% of rotations trigger Harness deployment rollback, (2) >=2 `ORA-28000` lockouts occur, or (3) the Temporal/log DLP interceptor trips.
- **Multi-Region DR (DORA Operational Resilience):** Active/Passive regional Control Planes (US / EU / UK / APAC) with Kafka MirrorMaker 2 and Temporal namespace replication targeting **RTO < 1 hour, RPO < 5 minutes**, backed by manual remediation fallback runbooks.

### 14.3 Multi-Dimension Verification & Closure Criteria

An incident transitions to `CLOSED` only when signed WORM evidence proves:
1. **Provider Containment:** Every target in `resolved_targets[]` proves old credential rejection (or 2LoD-approved risk exception) and any JWT/OAuth `token_revocation_propagation_seconds` window has elapsed.
2. **Replacement & Consumer Drain:** New Vault version mounted (VSO/ESO), Harness deployment healthy, and live audit logs confirm zero old-credential logins.
3. **Code & Multi-Branch Presence Cleared:** Remediation PR merged, CI/GHAS checks clean, GitGuardian default-branch `locations` cleared, and active `release/*`/`hotfix/*` refs remediated or tracked.
4. **Abuse Forensics (Risk-Based):** Provider/SIEM audit logs analyzed across the exposure window (`earliest_commit_timestamp` to `revocation_timestamp`) for all P0 public and privileged P1 findings.
5. **Governance & WORM Seal:** ServiceNow Change closed with WORM evidence digest linked and final hash-chained audit record sealed.

### 14.4 Platform SLOs, Metrics & Mandatory Testing Gates

- **Core Operational Metrics:** Mean Time to Triage (MTTT), Mean Time to Contain (MTTC), Mean Time to Remediate (MTTR), P0/P1 SLA attainment, Autonomous vs. Escalated rate by tier, Oracle rollover readiness coverage, PR first-pass CI rate, Regression/reopen rate, GitGuardian CI quota headroom (>=40%), and 100% WORM audit completeness.
- **Critical Pager Alerts:** Kill Switch / Anomaly Tripwire activation, Temporal DLP secret-rejection trip, HMAC signature failure spike, webhook silence (>15 min), GitGuardian quota headroom <40%, stuck `CONSUMER_DRAIN_VERIFYING` (>12h), `ORA-28000` lockout event, or quarantined LLM diff.
- **Mandatory Pre-Release Verification Gates:** (1) Continuous weekly canary honey-token leak tests across all persistence and telemetry stores; (2) >=500 OWASP LLM01–LLM10 prompt-injection red-team suite; (3) Enclave SSRF, DNS-rebinding, symlink-escape, and YAML/Helm fuzzing tests; (4) Oracle ORA error, lockout-headroom, and shadow-consumer simulation suite; (5) 50,000-incident storm load test and mid-rotation pod-kill chaos game days; (6) 2LoD NIST AI RMF governance sign-off prior to LLM activation.

---

## 15. Phased Delivery Roadmap & Architecture Decision Records

### 15.1 Phased Implementation Roadmap (18–24 Months; Zero Production Writes Before Phase 4)

| Phase | Timeline | Core Deliverables | Mandatory Security & Exit Gates |
|---|---|---|---|
| **Phase 0: Discovery & API Validation** | Months 1–2 | Live GitGuardian OpenAPI & Self-Hosted verification; 12-mo incident telemetry & CMDB accuracy baseline; PCI/SWIFT enclave zoning; 2LoD AI/DORA/SR 23-4 intake | EARB Blueprint sign-off; verified live API matrix; top-5 provider backlog; approved enclave topology |
| **Phase 1: Foundation & Ingestion** | Months 3–4 | HMAC Webhook + Quota-Aware Reconciler (SAT); 4-lane Kafka; Temporal + KMS Codec/DLP; Signed GitOps Registry; 7-Yr WORM Audit; **GHAS Push Protection pilot** | 100% pilot incidents in `T0 Observe-Only`; canary honey-token test clean; Kill Switch <5s verified |
| **Phase 2: Enclave Intelligence & SOR** | Months 5–7 | First Enclave Execution Plane (outbound mTLS); GitHub App A + HSM Custody + AST Graph; Harness/OCP/Vault/Oracle `V$SESSION` collectors; Multi-Target SOR Correlator | Enclave pen-test (SSRF/symlink/fuzzing) passed; >=80% pilot SOR accuracy; 100% shadow consumers blocked |
| **Phase 3: Adapter SDK & Policy Core** | Months 8–9 | Provider Adapter gRPC SDK; OPA/Rego PDP + ServiceNow `sn_chg_rest` blackout gating; PAM/JIT broker; Two-Stage Oracle Validation Broker | SOX 404 SoD & PAM/JIT audit sign-off; 100% OPA branch coverage; Oracle ORA error & tripwire game day |
| **Phase 4: Priority Credential Automation** | Months 10–12 | Priority Adapters (Azure Entra/GCP IAM, GitHub/JFrog, **Oracle Rollover + Vault/VSO**); Native Revoker state-sync guard; Multi-target closure | Production Readiness Review + PCI QSA check; >=50% MTTC reduction in pilot Prod; **zero P1 outages** |
| **Phase 5: Code Remediation & Bounded LLM** | Months 13–15 | Deterministic AST codemods + GitHub App B (zero `workflows:write`); Regional Private LLM Activities 1 & 2; Optional Read-Only MCP (OAuth 2.1/RFC 8707); Harness rollout | 2LoD AI Governance sign-off (NIST AI RMF); 500+ OWASP LLM red-team 0% bypass; >=80% PR first-pass CI rate |
| **Phase 6: Cryptographic & Advanced Adapters** | Months 16–18 | PKI/TLS Certificate, SSH, OAuth/JWT (TTL tracking), Webhook, and T3 Encryption-Key (NIST SP 800-57) adapters; human Git-history cleanup runbook | Cryptography & PKI specialist sign-off; zero data-loss recovery verification |
| **Phase 7: Multi-Region Rollout & Optimization** | Months 19–24 | Multi-region enclaves (US/EU/UK/APAC, PCI/SWIFT); proactive Workload Identity Migration factory; quarterly DORA DR failover exercises | Multi-region DR RTO <1h / RPO <5m verified; enterprise SLOs & 3LoD Internal Audit passed |

### 15.2 Architecture Decision Records (ADRs)

| ID | Architectural Decision | Rationale & Key Implications |
|---|---|---|
| **ADR-01** | **Zero-PAT Metadata-Only GitGuardian + Enclave Read-Only GitHub App:** Consume GitGuardian metadata/locations strictly via Read-Only SAT; retrieve exact-commit file context via an enclave-hosted Read-Only GitHub App (`contents:read`), routing purged commits to break-glass human triage. | Preserves non-human identity governance and avoids enabling tenant-wide cleartext secret APIs or deploying human PATs in production services. |
| **ADR-02** | **Control Plane vs. Zone-Isolated Execution Planes:** Deploy outbound-only mTLS Execution Planes inside PCI CDE, SWIFT, Corp Prod, and Regional (US/EU/UK/APAC) enclaves. | Prevents PCI DSS CDE, SWIFT CSP, and sovereign data-residency scope contamination across orchestration and LLM infrastructure; eliminates inbound enclave firewall exposure. |
| **ADR-03** | **Zero-Secret Temporal Workflow Bus:** Standardize on Temporal with a custom KMS Payload Codec + active DLP secret-rejection guard, confining raw secret bytes exclusively to enclave HSM/KMS Ephemeral Custody (`TTL <= 120s`). | Guarantees durable multi-day HITL orchestration without persisting cleartext secrets in workflow history databases, backups, or UI traces. |
| **ADR-04** | **Deterministic Core & Two Bounded Private LLM Activities:** Execute all orchestration, risk scoring, policy, and adapter logic deterministically; restrict regional private LLM inference to advisory generic-secret triage and sandboxed patch synthesis; use mTLS gRPC for execution and OAuth 2.1/RFC 8707 read-only MCP only if adopted. | Minimizes hallucination and prompt-injection blast radius (OWASP LLM01/LLM06), simplifies NIST AI RMF governance, and ensures regional data residency. |
| **ADR-05** | **Two-Stage Oracle Validation & `PASSWORD_ROLLOVER_TIME` Standard:** Mandate Stage 1 non-intrusive DB metadata + 30-day `V$SESSION`/Unified Audit consumer discovery prior to Stage 2 bounded TCPS probing; require Oracle 19c RU19.12+ `PASSWORD_ROLLOVER_TIME` (no 10g verifiers) + Vault/VSO for automated T2 rotation. | Prevents `ORA-01017` -> `ORA-28000` lockout cascades and protects unmapped batch/ETL/DB-Link consumers via deterministic T3 escalation. |
| **ADR-06** | **Cosign-Signed GitOps Detector Capability Registry:** Maintain detector metadata, capabilities, TTL lags, and adapter bindings in a versioned, signed GitOps YAML repo pinned to the deployed GitGuardian engine release; fail closed to `T0` for unknown detectors. | Provides cryptographic supply-chain integrity, deterministic version alignment, and safe handling of newly released detectors without central code changes. |
| **ADR-07** | **Dual GitHub App Separation & Prohibition of `workflows:write`:** Isolate Read-Only Discovery App A from PR Bot App B; withhold `workflows:write` and branch-protection bypass from App B; pair with GHAS Push Protection upstream. | Eliminates CI/CD supply-chain RCE risk from compromised PR automation while blocking 70–85% of leaks pre-commit. |
| **ADR-08** | **SOX 404 SoD, PAM/JIT, Kill Switch & SEC 17a-4 WORM Audit:** Enforce identity separation across all workflow stages, ServiceNow `sn_chg_rest` blackout gating, 5–15m PAM/JIT elevation, <5s Global Kill Switch + Anomaly Tripwire, and 7-year hash-chained WORM evidence. | Satisfies GSIB ITGC, privileged access, operational resilience, and non-repudiation examination standards. |
| **ADR-09** | **GitGuardian Self-Hosted Preference & Native-Revoker State Guard:** Prefer GitGuardian Enterprise Self-Hosted (no 1,000-occurrence cap, in-VPC data residency); treat platform DB as remediation SoR and tag `remediation:code_pending` to guard against native-revocation automatic incident closure. | Preserves full enterprise occurrence visibility and ensures code/deployment remediation completes even after immediate provider revocation. |

---

## 16. Authoritative Technical & Regulatory References

1. **GitGuardian Enterprise Documentation & Public API:** [GitGuardian API Authentication & Scopes](https://docs.gitguardian.com/api-docs/authentication), [Public API Reference](https://api.gitguardian.com/docs), [Supported Credentials & Detector Families](https://docs.gitguardian.com/secrets-detection/secrets-detection-engine/detectors/supported_credentials), [Custom Webhooks](https://docs.gitguardian.com/platform/configure-alerting/notifiers-integrations/custom-webhook), [Secrets Occurrences](https://docs.gitguardian.com/internal-monitoring/detect/secrets-occurrences), [Remediate Incidents](https://docs.gitguardian.com/internal-monitoring/remediate/remediate-incidents), and [Self-Hosted Overview](https://docs.gitguardian.com/self-hosting/overview).
2. **GitHub Enterprise Cloud & GHAS:** [Choosing Permissions for a GitHub App](https://docs.github.com/en/enterprise-cloud@latest/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), [REST API Rate Limits](https://docs.github.com/en/enterprise-cloud@latest/rest/overview/rate-limits-for-rest-api), and GitHub Secret Scanning / Push Protection Delegated Bypass API documentation.
3. **Oracle Database Security & JDBC:** [Oracle Database Security Guide (Gradual Password Rollover & `PASSWORD_ROLLOVER_TIME`)](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/), [Oracle JDBC Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/jjdbc/), and [Oracle Database Error Messages](https://docs.oracle.com/en/database/oracle/oracle-database/23/errmg/).
4. **Enterprise Secrets Management & Kubernetes Operators:** [HashiCorp Vault Database Secrets Engine](https://developer.hashicorp.com/vault/docs/secrets/databases), [Vault Secrets Operator (VSO)](https://developer.hashicorp.com/vault/docs/platform/k8s/vso), [External Secrets Operator (ESO)](https://external-secrets.io/), [Azure Key Vault Throttling & Rotation](https://learn.microsoft.com/en/azure/key-vault/general/overview-throttling), and [Google Cloud Secret Manager Rotation](https://cloud.google.com/secret-manager/docs/rotation-recommendations).
5. **CI/CD, ITSM & Durable Execution:** [Harness Developer Hub (Overrides V2 & Secret Masking)](https://developer.harness.io/docs/continuous-delivery/), [ServiceNow REST API (`sn_chg_rest` & CMDB IRE)](https://developer.servicenow.com/), [Temporal Documentation](https://docs.temporal.io/), and [Open Policy Agent (OPA)](https://www.openpolicyagent.org/docs/).
6. **AI Security & Protocol Standards:** [Model Context Protocol (MCP) Authorization Specification (OAuth 2.1 & RFC 8707)](https://modelcontextprotocol.io/specification/draft/basic/authorization), [OWASP Top 10 for LLM Applications](https://genai.owasp.org/), and [NIST AI RMF (AI 100-1 / AI 600-1)](https://csrc.nist.gov/).
7. **Cybersecurity & Financial Regulatory Standards:** [NIST CSF 2.0, SP 800-53 Rev. 5, SP 800-218 (SSDF), SP 800-57](https://csrc.nist.gov/), [Federal Reserve Supervisory Letters (SR 26-2 & SR 23-4)](https://www.federalreserve.gov/supervisionreg/srletters/srletters.htm), OCC Heightened Standards (12 CFR Part 30 Appendix D), EU DORA (Regulation (EU) 2022/2554), PCI DSS v4.0.1, GLBA Safeguards Rule, and SEC Rule 17a-4.

---

**End of Document**
