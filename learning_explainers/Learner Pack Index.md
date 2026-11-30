# Learner Pack — Index

The master index of Vikas's learning artifacts. Each topic has its own numbered folder. Later topics link back to earlier ones, and this index records how topics relate to each other.

_Last updated: 26 Nov 2026 (Topic 02 added: Enterprise Knowledge Base & Knowledge Graph, cross-linked to Topic 01)_

## How to use
- Open the **.html** handbook in any browser. It works offline. Use **Print / Save as PDF** to get a printed copy.
- The **.pdf** is the same handbook already rendered on A4 pages.
- A **.zip** is a working package. Unzip it into a repo and follow its `README.md`.
- Each topic ends with multiple-choice questions to clear up open points. Answers feed into the next phase.

## Topics

| # | Topic | Folder | Main artifact | Status |
|---|-------|--------|---------------|--------|
| 01 | Enterprise Agentic Development Lifecycle (ADLC) | [01 - Agentic Development Lifecycle (ADLC)](https://drive.google.com/drive/folders/11HpRKqz001T4_h-pVHUTHBJHk1MfaAyD) | [Handbook (HTML)](https://drive.google.com/file/d/1wzsN5IJcyHdoozkM4yohfcO7YzhGfDnu/view) · [PDF](https://drive.google.com/file/d/152VoG2LUDTR0VGtnogPUhKMVFyZP9oK0/view) · **[Starter kit v2 (zip, recommended)](https://drive.google.com/file/d/1wtD88Wi-88SaaXHb1JFdmpfivd_ZP_MV/view)** · [Starter kit v1 (zip)](https://drive.google.com/file/d/13aBc0FPZ1gqyr1zQu50Ag0MvrBXGjXt2/view) | Phase 1 (understanding & solution design) done · Phase 2 v1 (VS Code Copilot setup package) done · 01a (Squad vs. enterprise alternatives) done · **Phase 2 v2 (Two-Plane, no Squad) done — recommended** |
| 02 | Enterprise Knowledge Base & Knowledge Graph | [02 - Enterprise Knowledge Base & Knowledge Graph](https://drive.google.com/drive/folders/12P83uHIxsR5N5tSdDrL2RMvfZEuflvi8) | [Handbook (HTML)](https://drive.google.com/file/d/1SZgrEJ23l6aYes-J2dQdcokJ9OGiTogM/view) · [PDF](https://drive.google.com/file/d/1N2SM8ntDNJGngD3gU2SWIF7K57xRHvlT/view) | Phase 1 (understanding & solution design) done · Phase 2 (Tier 1 starter kit) awaiting choices |

### 01 — Enterprise Agentic Development Lifecycle (ADLC)
**Summary:** How to set up VS Code + GitHub Copilot so a team of agents can take a feature from requirement to deployment on its own, with three human approval gates: (1) Spec & Jira, (2) Architecture & Design, (3) PR Merge & Release. It combines five frameworks: Squad (team roster and memory), Microsoft HVE Core (Research → Plan → Implement → Review), GitHub Spec Kit (spec-driven development), pstack (adversarial review, blast-radius checks, verification) and Matt Pocock's skills (grill-me, to-spec, to-tickets, TDD, Ralph loop). The target stack is React/TS with the firm's MUI design system, Spring Boot, FastAPI, PostgreSQL, Databricks, MQ, Jira Cloud, GitHub Cloud, Figma, SonarQube, Veracode, Harness/Jenkins and AWS ECS/EKS/EC2.

**Chapters:** 1 Foundations · 2 Framework synthesis · 3 The 8-stage ADLC and 3 gates · 4 Enterprise component matrix · 5 Agent team and model routing · 6 MCP + CLI/CI integration · 7 Workspace blueprint and 4-week POC · 8 Phase 2 checklist · Appendix (self-check, multiple-choice questions, glossary, sources)

**Key concepts introduced (other topics will link to these):** context engineering · spec as source of truth · deterministic verification loops · bounded autonomy · auditability · MCP security for regulated firms · multi-model routing · Ralph loop · design-system-constrained UI generation

**Planned subtopics / related future topics:**
- **01a — Is Squad the right enterprise choice? Squad vs. enterprise alternatives** ✅ done 26 Nov 2026 · [HTML](https://drive.google.com/file/d/1_-cXDtev9OjRzsNEnp9tk_m6dTGtTm5Q/view) · [PDF](https://drive.google.com/file/d/1AvcrfLZoZ-Fl4zLEbUE-NNM_8ocx18dp/view) · local: `agentic-development-lifecycle/01a-squad-vs-enterprise-alternatives.html`
- 01b — MCP security and governance for regulated financial firms
- 01c — Spec-driven development with Spec Kit, hands-on
- 01d — Agent evaluation and model routing (Claude / GPT / MAI)
- 01e — Figma → MUI design-system code generation
- 01f — Harness/Jenkins + AWS ECS/EKS delivery pipelines for agent-built code
- 01g — Copilot customization primitives in depth (instructions, agents, skills, hooks, MCP) _(was planned as 01a; renumbered)_

#### Phase 2 v1: VS Code + GitHub Copilot ADLC Setup Package (done 26 Nov 2026 · superseded by v2, kept for reference)
**Folder:** [Phase 2 - VS Code Copilot ADLC Setup Package](https://drive.google.com/drive/folders/1DYQD56-pV7kcnQuAlqxxGaHoYEgwgECO)

| Artifact | What it is |
|---|---|
| [adlc-copilot-starter-kit.zip](https://drive.google.com/file/d/13aBc0FPZ1gqyr1zQu50Ag0MvrBXGjXt2/view) | The portable kit (75 files). Drop it into a repo and run `./scripts/bootstrap-adlc.sh` |
| [ADLC-RUNBOOK.html](https://drive.google.com/file/d/1f2HuYHBpu5JC7xof95mfv0Bp-hmZXq4I/view) | Printable cheat sheet: slash commands, agent roster and permissions, the 3 gates, the bounded loop, troubleshooting |
| [SETUP-GUIDE.md](https://docs.google.com/document/d/1obWyf9oPD5qB7u5z_Km5uCDELcoWWTs4/edit) | Step-by-step setup: Copilot policies, Squad, Spec Kit, MCP vs CLI/CI, Veracode CLI, proxy, private npm/Storybook, AWS, Harness/Jenkins |

**What the kit contains:** `copilot-instructions.md`/`AGENTS.md` · 7 scoped instruction files · 10 least-privilege agents (the AppSec reviewer is read-only and uses a different model family) · 9 vendored skills (`/grill-me` → `/to-spec` → `/to-tickets` → `/architecture-review` → `/ux-from-design` → `/implement-spec` → `/tdd-verify` → `/adversarial-security-review` → `/package-and-deploy`) · `.vscode/mcp.json` (Atlassian, GitHub read-only, Figma, Storybook, SonarQube) · `.squad/` team memory · Spec Kit constitution · `scripts/verify.sh` (the single definition of done) and CLI fallbacks (Jira, SonarQube, Veracode) · hardened Dockerfiles · ECS Fargate (task definition + CloudFormation) · EKS Helm chart · Harness and Jenkins pipelines with a Gate 3 approval · 5 templates · a worked sample POC (Trade Allocation Exception Monitor, synthetic data).

**Builds on:** Phase 1 handbook, Ch. 3 (stages and gates), Ch. 5 (agent team), Ch. 6 (MCP + CLI/CI), Ch. 7 (workspace blueprint). Subtopics 01a–01f above will go deeper into the parts of this kit.

#### Subtopic 01a: Is Squad the Right Enterprise Choice? (done 26 Nov 2026)
**Artifacts:** [01a-squad-vs-enterprise-alternatives.html](https://drive.google.com/file/d/1_-cXDtev9OjRzsNEnp9tk_m6dTGtTm5Q/view) · [PDF](https://drive.google.com/file/d/1AvcrfLZoZ-Fl4zLEbUE-NNM_8ocx18dp/view) (16 A4 pages, 3 inline SVG diagrams)

**Summary:** An architect-to-architect verdict. Squad (`github/squad`, v2.0.0 released 18 Nov 2026) is a good learning and POC accelerator, and its *patterns* are sound. Its *runtime* is not the right enterprise control plane. Five reasons: (1) an LLM coordinator on a laptop enforces through prompts, and the docs recommend `--yolo`; (2) mutable shared `.squad/` memory allows infectious prompt injection and causes merge conflicts; (3) the audit trail is self-attested; (4) it is OSS with no SLA, no formal CVE process and no egress filtering; (5) native Copilot Enterprise now covers most of it (custom agents, parallel subagents, cloud agent, Enterprise AI Controls, GitHub Agentic Workflows). Four options are scored: ① Native Copilot Ent. + deterministic CI/CD (26/30, the backbone now), ② Squad (15, learning only), ③ Durable orchestrator + headless agents (25, Plane 2 at scale), ④ Claude Agent SDK via Bedrock / Kiro / Cursor / OpenHands (18, a pluggable engine). Recommended: the **Two-Plane Architecture**. Plane 1 is interactive VS Code for spec and architecture work (Gates 1–2). Plane 2 is a deterministic pipeline running ephemeral sandboxed headless agents for build, test, security and packaging (Gate 3), with a governance rail and a WORM evidence bundle. Both planes reuse the same `.github/agents`, `.github/skills` and `verify.sh`.

**Key concepts introduced:** LLMs propose, deterministic systems decide · control plane vs. agent engine · handoff contract · safe outputs (read-only agent) · infectious prompt injection · evidence bundle · patterns vs. runtime

**Builds on:** Handbook Ch. 2 (framework synthesis), Ch. 3 (gates), Ch. 5 (agent team), Ch. 6 (MCP security) · Phase 2 v1 kit. **Feeds:** Phase 2 v2 kit (below, implements the Two-Plane recommendation), 01b (MCP security), 01d (model routing), 01f (delivery pipelines).

#### Phase 2 v2: Two-Plane Enterprise Setup Package, no Squad (done 26 Nov 2026) — ⭐ RECOMMENDED
**Folder:** [Phase 2 v2 - Two-Plane Enterprise Setup Package (No Squad)](https://drive.google.com/drive/folders/1yvqbpWQA3sdEzadZIP0FN3MwfQ7i8KSF)

| Artifact | What it is |
|---|---|
| [adlc-copilot-starter-kit-v2.zip](https://drive.google.com/file/d/1wtD88Wi-88SaaXHb1JFdmpfivd_ZP_MV/view) | The v2 kit (93 files). Run `./scripts/bootstrap-adlc.sh`, then `./scripts/selftest-two-plane.sh` (23 checks) |
| [ADLC-RUNBOOK-v2.html](https://drive.google.com/file/d/1qpg9zrpN0PJPSu6JtGpsllY43mNd9IJW/view) | Printable runbook: inline SVG two-plane diagram, agent roster, Plane 1 and Plane 2 commands, gates and handoff checklist, required CI statuses by lane, guardrails, troubleshooting |
| [SETUP-GUIDE-v2.md](https://docs.google.com/document/d/15Q-hs10_t9dzi0m-rQjweYIKCWOzEuUk/edit) | 21 sections: GHE.com tenant and policies, subagents, handoff, sandbox, safe outputs, evidence/WORM, Harness/Jenkins, **branch protection with Harness/Jenkins commit statuses**, Actions optional, model policy, security checklist |

**What changed vs v1:** Squad is removed completely. The bootstrap guard fails on any Squad state directory or approve-everything flag.
- **Plane 1** uses native Copilot custom agents, with `adlc-orchestrator` and 9 subagents. Policy lives in `.github/adlc-config.json`, and decisions are recorded as ADRs in `docs/adr/`.
- **Handoff:** `check-handoff.sh` checks approved gate files that are identical to `main`, an Accepted ADR, the threat model, UX mapping and Jira, then writes a hashed manifest.
- **Plane 2** is `run-plane2-local.sh`: a fresh Docker sandbox per iteration with no network (or a Squid allow-list) and read-only protected paths. The host commits with `Model:` trailers, with caps of 8 iterations and 120 minutes.
- **Safe outputs:** `safe-output-pr.sh` checks protected paths and approved models, enforces the cross-family review deterministically, re-runs verify, collects evidence, and opens a draft PR on GHE.com.
- **Evidence:** `collect-evidence.sh` runs a drift check and review provenance, and CI archives the bundle to S3 Object Lock.
- **CI:** Harness and Jenkins are primary. `ci-gate.sh` and `ci-context.sh` post the 4 required statuses (`adlc/handoff`, `adlc/verify`, `adlc/security`, `adlc/evidence`) using branch lanes (plane2, plane1, platform, release).
- **GitHub Actions is not required.** Reference workflows are parked in `ci/github-actions-optional/`.
- **GHEC data residency:** `GITHUB_HOST` and `--apply-ghe-host` parameterize the tenant, and the enterprise MCP allow-list is documented.
- **Durable workflow engine:** deferred until after the pilot, with an interface doc in `docs/adlc/PLANE2-HANDOFF-CONTRACT.md`.

**Local:** `agentic-development-lifecycle/adlc-copilot-starter-kit-v2/` (+ `.zip`) · **Builds on:** 01a (Two-Plane recommendation), Phase 2 v1 kit · **Feeds:** 01b (MCP governance), 01d (model routing / cross-family review), 01f (Harness/Jenkins delivery pipelines).

### 02 — Enterprise Knowledge Base & Knowledge Graph (done 26 Nov 2026)
**Folder:** [02 - Enterprise Knowledge Base & Knowledge Graph](https://drive.google.com/drive/folders/12P83uHIxsR5N5tSdDrL2RMvfZEuflvi8)

| Artifact | What it is |
|---|---|
| [kb-kg-enterprise-handbook.html](https://drive.google.com/file/d/1SZgrEJ23l6aYes-J2dQdcokJ9OGiTogM/view) | Printable, offline handbook (8 chapters, 7 inline SVG diagrams, sources and glossary) |
| [kb-kg-enterprise-handbook.pdf](https://drive.google.com/file/d/1N2SM8ntDNJGngD3gU2SWIF7K57xRHvlT/view) | The same handbook on 25 A4 pages |

**Summary:** How to turn PDFs, PPTX, DOCX, Confluence, Jira and SharePoint into one governed, permission-aware knowledge layer that grounds requirements, specs and Jira stories. It starts with Vikas as AI Architect, then grows to team/project, then to the enterprise, to end "context tolling" (re-supplying the same background to every session). **Verdict:** use a **Layered Hybrid (Option E, 35/40)** behind one **Knowledge MCP Server**. Its layers are (1) a curated Markdown/Obsidian **Architecture Truth Layer** in Git with PR governance (Karpathy LLM-Wiki pattern), (2) **hybrid retrieval** (contextual embeddings + BM25 + rerank, from Anthropic Contextual Retrieval), and (3) a **typed, temporal graph** (Graphiti-style validity, LazyGraphRAG-style cheap long tail). It beats pure Obsidian (24/40), pure hybrid vector (30), pure GraphRAG DB (25) and M365-native (27). **Platform:** AWS-first. Bedrock Managed Knowledge Base (GA Jun 2026) provides SharePoint/Confluence connectors, ACL-aware retrieval, the Agentic Retriever and MCP through AgentCore Gateway. Bedrock KB GraphRAG on Neptune Analytics handles the graph (S3 source only). Aurora holds curated edges. Databricks Unity Catalog feeds `DataAsset` nodes. M365/Teams is a later consumer surface. MNPI walls are physically separate enclaves (account, index, graph, keys), because shared-graph edges can leak.

**Chapters:** 1 Foundations (documents vs KB vs KG, context tolling, when a graph pays) · 2 Industry synthesis (Anthropic, Microsoft, Google, practitioners) · 3 Options A–E scored · 4 AWS vs Databricks vs Azure/M365 · 5 Ingestion pipeline, ontology (11 node and 12 edge types), permission trimming and MNPI walls · 6 Three-tier roadmap (manual → automated connectors → hybrid curated) + AWS reference architecture · 7 Plugging into the Topic 01 Two-Plane ADLC · 8 Phase 2 preview, checklist, multiple-choice questions

**Key concepts introduced:** context tolling · contextual retrieval · LazyGraphRAG · bi-temporal edges · Architecture Truth Layer · permission-trimmed retrieval · edge-leak trap / MNPI enclaves · sufficient context / abstain · frozen context pack (Plane 2 handoff)

**Cross-links to Topic 01 (ADLC):**
- The Knowledge MCP Server is added as a `knowledge` entry in the v2 kit's `.vscode/mcp.json` ([v2 kit](https://drive.google.com/file/d/1wtD88Wi-88SaaXHb1JFdmpfivd_ZP_MV/view)).
- Plane 1 skills `/grill-me`, `/to-spec`, `/to-tickets` and `/architecture-review` query it to ground specs and stories with citations, which supports Gates 1–2 ([Handbook Ch. 3 & 6](https://drive.google.com/file/d/1wzsN5IJcyHdoozkM4yohfcO7YzhGfDnu/view)).
- PR-approved `docs/adr/` and specs flow back into the graph as trusted nodes.
- Plane 2 gets a frozen, hashed context pack through `check-handoff.sh`, following the "LLMs propose, deterministic systems decide" principle from [01a](https://drive.google.com/file/d/1_-cXDtev9OjRzsNEnp9tk_m6dTGtTm5Q/view).

**Local:** `enterprise-knowledge-graph/kb-kg-enterprise-handbook.html` (+ `.pdf`, sources in `parts/`)

**Planned subtopics:** 02a Permission-trimmed RAG & MNPI walls · 02b Ontology design for architecture knowledge · 02c Evaluating knowledge retrieval · 02d Obsidian + LLM Wiki hands-on · Phase 2: Tier 1 Personal Knowledge Starter Kit (`kb-starter-kit`)

## Topic relationships
- **01 ↔ 02:** Topic 02's Knowledge MCP Server is the memory of Topic 01's Plane 1, and Topic 01's approved ADRs and specs are Topic 02's highest-trust content. 01b (MCP security) applies directly to the Knowledge MCP Server.
