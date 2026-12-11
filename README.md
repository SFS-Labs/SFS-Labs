<img src="https://raw.githubusercontent.com/SFS-Labs/SFS-Labs/main/branding/sfs-lockup-light.svg" width="540" alt="SFS.Labs — Applied AI · Automation · Technical Research" />

# Mathias Steinbach | AI & Automation Solutions

**Problem- und Prozessanalyse · Anforderungs- und Messkonzeption · Systemdesign · technische Integration · Evaluation**  
Technical Onboarding Support (Werkstudent) · Essen / NRW · [LinkedIn](https://www.linkedin.com/in/mathias-steinbach/) · [E-Mail](mailto:mathias.steinbach@icloud.com)

I analyse technical and operational questions, define testable requirements, connect data and software interfaces, and assess results against explicit criteria. My focus is implementing AI and automation in businesses. I want to take responsibility from clarifying technical requirements through rollout and involve the people who will use the solution so they can understand and help shape technical decisions. The case studies below describe the work and observed results, with links to primary records where available.

[**All engineering case studies**](https://sfs-labs.github.io/ai-knowledge-ops-lab/work.html) · [**Talk to the portfolio**](https://sfs-labs.github.io/ai-knowledge-ops-lab/interactive.html) · [**Project overview**](https://sfs-labs.github.io/ai-knowledge-ops-lab/recruiter.html) · [**Technical documentation**](https://github.com/SFS-Labs/SFS-Labs/blob/main/case-studies/README.md) · [**Source repositories**](https://github.com/SFS-Labs)

## Fixed-scope GitHub Actions and API check

**Fixed price: USD 150.** For one repository, one GitHub Actions workflow and one API endpoint, SFS.Labs delivers a reproducible check of the workflow and API, three executable checks with expected outcomes, a brief findings report, and handover notes. The work uses a public or sanitized test environment and does not require production credentials.

To request the check, [email SFS.Labs](mailto:contact@sfs-labs.dev?subject=GitHub%20Actions%20and%20API%20check) with the workflow link, endpoint type, and expected behavior. We confirm scope, delivery date and funded payment terms before starting. The [GitOps and documentation case study](case-studies/sfs-ai-docs.md) shows a previous workflow verification.

## Selected work

### Cybersecurity · Penetration Testing · CTF Engineering (November 2026)

I helped consolidate the existing CTF Agent Skills with a security tool index, reproducible Solidity checks and an adaptive orchestration layer in the canonical public repository. The 22 November V8/V9 integration reports **133 unique knowledge cards from 134 sources** (one verified alias), **170 CI tests passed, 2 skipped and 1,616 subtests**. These knowledge cards are not 133 installed security scanners. A local test against an intentionally vulnerable example contract produced documented Surya, Slither and Forge evidence. The **native activation of the V8 skill by a freshly started local agent session and an independently reproduced blind-test discovery remain unverified**. The later preflight PR #4 is still a draft, not merged main.

[Graphite case study](https://sfs-labs.github.io/ai-knowledge-ops-lab/security-engineering.html) · [Canonical repository](https://github.com/SFS-Labs/ctf-skills) · [Historical Pentest runtime acceptance](https://github.com/SFS-Labs/ctf-skills/blob/main/docs/FREEBUFF-V8-RUNTIME-ACCEPTANCE.md) · [Open preflight PR](https://github.com/SFS-Labs/ctf-skills/pull/4)

### Adversarial Security Evaluation · CyberChainBench × ReEVMBench

Two native smart-contract evaluation adapters with isolated audit briefings, original-source dependency pinning and controlled post-freeze scoring. The merged historical factory changes fix real Foundry and scorer compatibility failures; they do **not** establish autonomous vulnerability detection or validated blindtest scores.

[Benchmark engineering case study](https://sfs-labs.github.io/ai-knowledge-ops-lab/adversarial-evaluation.html) · [Native evaluator specification](https://github.com/SFS-Labs/ctf-skill-factory/blob/main/benchmarks/README.md) · [Merged calibration fixes](https://github.com/SFS-Labs/ctf-skill-factory/pull/5)

### Agent Tool Execution · Camber → REA MCP → GitHub Actions

An existing Camber agent selected three bounded, read-only REA tools and a GitHub Actions executor made **three actual MCP tool calls**, with **33 validations** passing. The recorded tool catalog exposed 229 tools, but only the three allowed operations were invoked. This is a source-backed demonstration of controlled model-to-tool integration, **not** an unattended Camber self-start, customer APK analysis or autonomous unrestricted agent.

[Graphite case study](https://sfs-labs.github.io/ai-knowledge-ops-lab/agent-systems.html) · [Protocol and run](https://github.com/SFS-Labs/security-reviews/blob/main/docs/CAMBER_MULTITOOL_ACCEPTANCE.md) · [Successful Actions job](https://github.com/SFS-Labs/security-reviews/actions/runs/40716523503)

### Linux remote access · agent work and direct terminal access

I selected the Linux node as a Codex execution target from my iPhone and checked the existing SSH route over Tailscale. The reported Codex `hostname` matched a local run. The SSH journal recorded an opened session whose source address matched the iPhone's address in Tailscale.

[Architecture and verification](case-studies/linux-remote-access/README.md)

### HubSpot–Stripe · billing reconciliation and cost modelling

I built a read-only Python workflow that matches HubSpot payment obligations to Stripe invoices and flags exceptions for Finance review. At six deals per day and 5% simulated exceptions, the model showed 14 hours 27 minutes less review work per 100 business days than the spreadsheet-based process. The net value of usable staff time after running costs was €225.22. At 28% simulated exceptions the time advantage reversed.

[Case study and technical evidence](https://sfs-labs.github.io/ai-knowledge-ops-lab/hubspot-stripe.html)

### AI Knowledge Ops Lab · service intake, integration and testing

**Built and executed:** A local Qwen → n8n → Python API → SQLite workflow with approval, rejection, restart and fail-closed paths. Recorded 36 real local model inferences and 135 Python tests (rechecked 10 November 2026).

**Assessed:** A synthetic, retrospective 32-case routing pilot achieved 22/32 correct classifications in the hybrid path but missed 5/9 urgent cases. A 10 November repeat on the same 96 genuine NLBSE issues as the earlier v2 run achieved 55/96 with Qwen v2 versus 46/96 for a keyword baseline; the paired uncertainty interval includes no difference. Human review remains necessary for critical cases.

[Executed end-to-end test](https://github.com/SFS-Labs/ai-knowledge-ops-lab/actions/runs/42828304593/job/129871453222) · [Decision brief](https://github.com/SFS-Labs/ai-knowledge-ops-lab/blob/main/showcases/internal-service-intake/DECISION_EVIDENCE_BRIEF.md) · [NLBSE retest](https://github.com/SFS-Labs/ai-knowledge-ops-lab/actions/runs/42827473405/job/129868488355) · [Repository](https://github.com/SFS-Labs/ai-knowledge-ops-lab)

### Tender Intelligence · source integration and product evaluation

**Built:** A Cloudflare Workers prototype using the official EU TED Search API, deterministic source processing and a documented evaluation design.

**Assessed:** Four controlled model calls, two per arm. Both paths returned 32/32 correct prepared facts; the expected source references were present for 26/32 baseline answers and 25/32 SFS answers. The comparison did not support a quality advantage, so further commercial development was paused.

[Decision log](https://github.com/SFS-Labs/tender-intelligence-case-study/blob/main/docs/DECISION-LOG.md) · [Methodology](https://github.com/SFS-Labs/tender-intelligence-case-study/blob/main/docs/METHODOLOGY.md) · [Aggregate results](https://github.com/SFS-Labs/tender-intelligence-case-study/blob/main/data/ab-aggregate.json) · [Repository](https://github.com/SFS-Labs/tender-intelligence-case-study)

### SFS Genomics · mobile data pipeline and authenticated MCP

**Built and checked:** An iPhone-first parser and import flow, EU Cloudflare D1 storage, OAuth-protected MCP access and selected GWAS/Ensembl research integrations. Reconciled **607,051 accepted SNP calls in 256 persistent partitions**, recorded authenticated tool calls and performed a five-locus reference-validation pilot.

**Scope:** Engineering and bounded reference checks, not clinical diagnosis, independent laboratory confirmation or validated personal risk prediction.

[Engineering record](https://github.com/SFS-Labs/sfs-genomics/blob/main/genomics/PORTFOLIO.md) · [Scientific validation protocol](https://github.com/SFS-Labs/sfs-genomics/blob/main/genomics/SCIENTIFIC_VALIDATION_PROTOCOL.md) · [Repository](https://github.com/SFS-Labs/sfs-genomics)

## Additional evidence

**[SFS Education Funding](https://github.com/SFS-Labs/SFS-Labs/blob/main/case-studies/education-funding.md)** — Designed source and claim provenance, versioned document records, three-valued eligibility rules and seven bounded MCP tools. The historical 28 October checkpoint contained 16,088 URLs, 725 documents and 353 candidates, but **zero verified funding programmes**.

**[POINCARÉ external Solidity review](https://github.com/SFS-Labs/SFS-Labs/blob/main/security-review/case-studies/poincare-2026.md)** — Reviewed a pinned seven-file scope, independently reproduced 222 original Foundry tests, documented two Low findings and eight notes, and inspected nine subsequent developer remediation commits across 26 files. Revised-branch tests were not independently rerun.

## How the work connects

| Competency | Demonstrated application |
| --- | --- |
| **Discover · Problem and process analysis** | Separate request category, urgency, observations and assumptions; identify falsifiable questions. |
| **Translate · Requirements and measurement** | Specify baselines, acceptance checks, error costs and source quality criteria. |
| **Design · Architecture and integration** | Connect APIs, workflows, authentication, storage and controlled tool interfaces. |
| **Deliver · Implementation and verification** | Bring AI-assisted components into executable systems; test normal and negative paths. |
| **Evaluate · Evidence and decisions** | Compare alternatives, examine counterevidence and document when not to proceed. |

The sequence **Discover → Translate → Design → Deliver → Evaluate** is iterative: results can change the initial question or architecture. Individual projects demonstrate different parts of this work.

## Professional background and attribution

- **Technical Onboarding Support**, Dr. Schengber & Friends GmbH — working student, remote, since 07/2026. I resolve technical user issues, often during the initial conversation, and explain how the fix works so users can get back to their work.
- **Independent online retail and reselling**, since 11/2022. Price assessment, sourcing, customer communication, complaints and fulfilment.
- **B.Sc. Finance & Capital Markets**, TH Köln — ongoing.

I take responsibility for documented problem framing, requirements, evaluation criteria, architectural decisions and review of results. Implementation and portions of the analysis are **AI-assisted**.
