# ADLC Copilot Starter Kit v2: Setup Guide (Two-Plane, GHE.com, Harness/Jenkins)

> This is the detailed companion to `README.md`. Work top to bottom; each section ends with a **✅ Check** you can run. Replace placeholders such as `<tenant>`, `<your-org>` and `YOUR-TENANT`. The design rationale is in `docs/adr/0001-two-plane-adlc-architecture.md`, and the handoff interface is in `docs/adlc/PLANE2-HANDOFF-CONTRACT.md`.

**Contents**
1. GHE.com tenant, VS Code and Copilot
2. Repository bootstrap
3. Agents, subagents, skills and instructions
4. GitHub Spec Kit
5. Integrations: MCP mode vs CLI mode
6. Plane 1 → Plane 2 handoff
7. Plane 2 local sandbox
8. Safe outputs and cross-family review
9. Evidence bundle and WORM archive
10. Harness and Jenkins (primary CI/CD)
11. Branch protection with Harness/Jenkins status checks
12. GitHub Actions: not required (optional folder)
13. Veracode CLI
14. Corporate proxy and egress allow-lists
15. Private npm registry, company MUI design system and Storybook
16. Data: Databricks (dev) and PostgreSQL
17. Messaging: Kafka/MSK and SQS/SNS
18. AWS: ECS Fargate and EKS (non-prod)
19. Model policy
20. After the pilot: Plane 2 in the AWS VPC and a durable workflow engine
21. Security checklist before first use

---

## 1. GHE.com tenant, VS Code and Copilot
Your enterprise uses **GitHub Enterprise Cloud with data residency**. Everything lives on `https://<tenant>.ghe.com`, the REST API is `https://api.<tenant>.ghe.com`, and the remote GitHub MCP server is `https://copilot-api.<tenant>.ghe.com/mcp`.

**Enterprise and org admin (one-time):**
| Setting (Enterprise → Policies → Copilot, then Org → Copilot) | Value | Why |
|---|---|---|
| Copilot Business/Enterprise seats | assigned to the pilot team | |
| Models | Enable at least **two model families** available to your residency region (for example Anthropic and OpenAI). Mirror them in `.github/adlc-config.json → dataResidency.approvedModels` | The reviewer must come from a different family than the author. `safe-output-pr.sh` refuses unapproved author models |
| MCP servers in Copilot | **Enabled**, with an **MCP registry / allow-list** that lists only: GitHub (`copilot-api.<tenant>.ghe.com`), Atlassian Rovo, Figma, Storybook (local) and SonarQube (local Docker) | Copilot refuses servers outside the allow-list |
| Copilot coding agent (cloud) | **Off** for the pilot (it needs GitHub Actions; see §12) | Plane 2 runs in the local sandbox |
| Audit log streaming | Stream the enterprise audit log, including Copilot and MCP events, to your SIEM (Splunk, S3, Event Hubs, Datadog…) | Who used which agent, when; it complements the evidence bundle |

**Each developer:**
1. VS Code ≥ 1.141 with the GitHub Copilot extensions.
2. `.vscode/settings.json` already contains the following. Run `./scripts/bootstrap-adlc.sh --apply-ghe-host` to replace `YOUR-TENANT`:
   ```jsonc
   "github-enterprise.uris": ["https://<tenant>.ghe.com"],
   "github.copilot.advanced.authProvider": "github-enterprise",
   "chat.customAgentInSubagent.enabled": true
   ```
3. **Accounts → Sign in → Continue with GHE.com**, and enter your tenant URL.
4. Use the **Copilot** chat harness, not *Local*. Local is deprecated, and this kit ships no `.prompt.md` files.
5. `gh auth login --hostname <tenant>.ghe.com`. This is used on the host only, for Plane 1 doc PRs and by `safe-output-pr.sh`.

✅ **Check:** the Copilot status icon shows you signed in to `<tenant>.ghe.com`; `gh auth status --hostname <tenant>.ghe.com` is green.

## 2. Repository bootstrap
```bash
./scripts/bootstrap-adlc.sh                  # prerequisites + .env.local (chmod 600) + all validations
./scripts/bootstrap-adlc.sh --apply-ghe-host # after setting GITHUB_HOST in .env.local
./scripts/bootstrap-adlc.sh --check          # validate only (CI uses --ci)
./scripts/bootstrap-adlc.sh --target=/path/to/repo   # copy the kit in; never overwrites
./scripts/selftest-two-plane.sh              # 23 behavioural checks on synthetic fixtures
```
Bootstrap validates:
- JSON/JSONC/YAML syntax and `helm lint`.
- Skill `name` equals its folder name. Every agent has `tools:`, and the agent tool lists match `adlc-config.json`. The AppSec agent has **no** `edit` tool.
- There are no `.prompt.md` files, and `AGENTS.md` mirrors `copilot-instructions.md`.
- The ADR template exists. `shellcheck` passes on every script.
- **No third-party multi-agent CLI state directory and no "approve-everything" flag exist anywhere.**
- It warns if `.github/workflows/` exists (Actions is not used) or if `YOUR-TENANT` is still present.

✅ **Check:** `Bootstrap OK` and `SELFTEST: 23 passed, 0 failed`.

## 3. Agents, subagents, skills and instructions
| Customization | Location | Loaded when | Notes |
|---|---|---|---|
| Always-on instructions | `.github/copilot-instructions.md`, `AGENTS.md` | Every request | Keep both in sync (bootstrap checks this) |
| Scoped instructions | `.github/instructions/*.instructions.md` | The file you touch matches `applyTo` | 7 files |
| Custom agents | `.github/agents/*.agent.md` | Agent picker, or as a subagent | `tools:` is the allow-list; `model:` is a priority list (tier) |
| Skills | `.github/skills/<name>/SKILL.md` | Typed as `/name`, or auto-loaded | 9 skills |
| Policy | `.github/adlc-config.json` | Read by agents **and scripts** | The single source of truth for tiers, families, caps, gates and protected paths |
| MCP servers | `.vscode/mcp.json` | On demand | Tools appear as `server/*` |

**Subagents.** `adlc-orchestrator` has the `agent` tool and an `agents:` list of the 9 specialists. Each delegation runs as a **native Copilot subagent** with its own context, model and `tools:` allow-list.
> **Caveat:** VS Code documents some coordinator controls in agent frontmatter (for example the `agents:` restriction) as fully enforced only in certain harnesses. Do not rely on `agents:` alone. Least privilege comes from **each subagent's own `tools:` list**, the orchestrator's instructions name which specialist to call, and anything that matters (protected paths, review family, gates) is enforced again by scripts and CI. If your VS Code build ignores `agents:`, nothing unsafe follows.

✅ **Check:** *Chat: Open Customizations* lists 10 agents, 9 skills and 7 instructions. In *Chat Debug*, asking `@adlc-orchestrator` for a spec shows a `spec-analyst` subagent call.

## 4. GitHub Spec Kit
```bash
uv tool install specify-cli
specify check
specify init --here --integration copilot   # in a SCRATCH copy first; review the diff
```
- Keep the kit's `.specify/memory/constitution.md` if `init` proposes a replacement.
- Mapping: `/speckit-specify` ≈ `/to-spec`, `/speckit-plan` ≈ `/architecture-review`, `/speckit-tasks` ≈ `/to-tickets`. The kit's skills add Jira, the design system, gates and handoff.
- Delete or convert any generated `.prompt.md` files; bootstrap fails on them.

## 5. Integrations: MCP mode vs CLI mode
Set `ADLC_INTEGRATION_MODE=mcp` (default) or `cli` in `.env.local`.

| System | MCP (Plane 1, interactive) | CLI / CI | Auth |
|---|---|---|---|
| GitHub (GHE.com) | `github` → `https://copilot-api.<tenant>.ghe.com/mcp`, **read-only**, toolsets `repos,issues,pull_requests,code_security` | `gh` with `GH_HOST=<tenant>.ghe.com` | Copilot sign-in / `gh auth login --hostname` |
| Jira Cloud | `atlassian` → `https://mcp.atlassian.com/v2/mcp` | `scripts/cli-fallbacks/jira-sync.sh` | OAuth 2.1 / API token (CI) |
| Figma | `figma` → `https://mcp.figma.com/mcp` | PNG + Dev Mode export into `specs/<feature>/design/` | OAuth |
| Storybook | `storybook` → `http://localhost:6006/mcp` | Read `*.stories.tsx` | none (local) |
| SonarQube | `sonarqube` (Docker stdio, pinned tag) | `scripts/cli-fallbacks/sonarqube-gate.sh` | `SONARQUBE_TOKEN` |
| Veracode | — (no official MCP) | `scripts/cli-fallbacks/veracode-scan.sh` | API id/secret |

Rules:
- **No GitHub writes through MCP.** Plane 1 doc PRs use `gh pr create` in the terminal, where you approve them. Plane 2 code PRs go **only** through `safe-output-pr.sh`.
- Atlassian acts with **your** Jira permissions. Agents never transition gate statuses; humans do.
- No secrets in `mcp.json`.

✅ **Check:** *MCP: List Servers* shows each server *Running*. If the GitHub server is blocked, ask the admin to add it to the enterprise MCP allow-list (§1).

## 6. Plane 1 → Plane 2 handoff
Plane 2 may start only when `scripts/check-handoff.sh` passes. It checks seven things and writes a manifest (`adlc.handoff/v1`) with the SHA-256 of every approved input:

| # | Check | Where |
|---|---|---|
| 1 | Required artifacts exist: `spec.md`, `plan.md`, `prd.json`, `threat-model.md`, `ux-mapping.md`, gate files | `specs/<feature>/`, `docs/adlc/gates/` |
| 2 | Spec has acceptance criteria and no open clarifications | `spec.md` |
| 3 | Gate 1 and Gate 2 have `status: approved`, ≥ 2 `approved_by` (`gates.minApprovers`), **and are identical to `main`**, so a branch cannot approve itself | `docs/adlc/gates/<EPIC>-gate{1,2}.md` |
| 4 | At least one **Accepted** ADR cites the Epic | `docs/adr/` |
| 5 | No threat-model row rated High/Critical is still `OPEN` | `threat-model.md` |
| 6 | UX mapping: nothing unmapped or pending UX lead | `ux-mapping.md` |
| 7 | Jira Epic is *Ready for Build* with label `agent-ready` (`--jira=live`) | Jira |

```bash
./scripts/check-handoff.sh --epic ADLC-100 --feature alloc-exception-monitor            # live Jira
./scripts/check-handoff.sh --epic ADLC-100 --feature alloc-exception-monitor --jira=dry-run --strict
```
Exit codes: 0 PASS · 1 FAIL · 2 usage. CI always runs `--strict --jira=live`, where warnings fail too.

**How gates are approved:** the approvers edit the YAML header of the gate file (generated from `docs/adlc/templates/GATE.template.md`) on a `plane1/<EPIC>-<feature>` branch, and the PR is merged with CODEOWNERS review. The merge to `main` *is* the approval record.

## 7. Plane 2 local sandbox
**Build the image** (Temurin 21, Node 22, uv, your CA certs, non-root uid 10001, tini):
```bash
cp /path/to/corporate-ca.crt deploy/sandbox/certs/   # optional, for TLS inspection
docker build -f deploy/sandbox/Dockerfile.plane2-sandbox \
  --build-arg AGENT_CLI_INSTALL="npm install -g @github/copilot@<pinned-version>" \
  -t adlc/plane2-sandbox:local .
```

**Configure `.env.local`:**
```bash
ADLC_AUTHOR_MODEL="Claude Sonnet 5.5"        # recorded in Model: trailers
ADLC_REVIEWER_MODEL="GPT-6.2 Sol"            # must be another family
ADLC_SANDBOX_NETWORK=none                    # or allowlist (needs the egress proxy below)
ADLC_AGENT_TOKEN_ENV=COPILOT_GITHUB_TOKEN    # the NAME of the ONLY variable forwarded into the sandbox
# One agent iteration: read the task, edit /workspace, exit. Explicit tool allow-list; no allow-all flag.
ADLC_AGENT_CMD='copilot --model "$ADLC_AUTHOR_MODEL" -p "$(cat "$ADLC_TASK_FILE")" \
  --allow-tool write --allow-tool "shell(./scripts/verify.sh)" --allow-tool "shell(npm test)" \
  --allow-tool "shell(./mvnw)" --allow-tool "shell(uv run pytest)" \
  --deny-tool "shell(git push)" --deny-tool "shell(curl)" --deny-tool "shell(rm -rf)"'
```
- Use whichever headless agent CLI your security team approves. The example above is GitHub Copilot CLI, which reads `GH_HOST=<tenant>.ghe.com` (the runner forwards it) and a token from `COPILOT_GITHUB_TOKEN`. Give that token **only** the *Copilot Requests* permission: no repo, no org scopes.
- Check your CLI's flag names with `--help`. Never use its allow-all-tools option. Bootstrap fails on the banned flag, and the review will reject the run configuration.
- `network=none` means the agent cannot reach a model. For real runs use `allowlist`:
  ```bash
  docker compose -f deploy/sandbox/docker-compose.egress.yml up -d   # Squid on internal network adlc-egress
  ```
  `deploy/sandbox/egress-allowlist.txt` allows only `.<tenant>.ghe.com` (model access) and your internal npm/Maven/PyPI mirrors.

**Run:**
```bash
./scripts/run-plane2-local.sh --epic ADLC-100 --feature alloc-exception-monitor --dry-run   # plan + exact docker argv
./scripts/run-plane2-local.sh --epic ADLC-100 --feature alloc-exception-monitor --network=allowlist
```
What the runner guarantees:
- It re-runs the handoff check first.
- It works on a clone in `.adlc/runs/<EPIC>-<ts>/repo`, on branch `agent/<EPIC>-<feature>-<ts>`.
- Each iteration runs in a **fresh container**: `--read-only` root, `--cap-drop ALL`, `no-new-privileges`, and memory/CPU/PID limits. `.git` and every protected path (`plane2.protectedPaths`) are mounted **read-only**.
- After the agent step, `verify.sh --fast` runs in a second fresh container. The **host** commits only green iterations, with the trailers `Model:`, `ADLC-Epic:`, `ADLC-Story:` and `ADLC-Iteration:`.
- It caps runs at 8 iterations per story and 120 minutes. At a cap it writes `BLOCKED-<story>.md` and exits 3 (escalate).

## 8. Safe outputs and cross-family review
The coding agent never pushes. On the host:
```bash
# Review in VS Code: @appsec-compliance-reviewer /adversarial-security-review (pick a model from ANOTHER family)
# → a file that contains "Reviewed-Model: <model>" and "Verdict: PASS|BLOCK"
./scripts/safe-output-pr.sh --epic ADLC-100 --feature alloc-exception-monitor \
  --reviewer-model "GPT-6.2 Sol" --review-file=reports/security-review.md --dry-run   # then without --dry-run
```
Checks, in order. Any failure stops the script, and nothing is pushed:
1. The change set exists.
2. No protected path changed. `prd.json` may change only its `passes` flags.
3. Every commit has a `Model:` trailer naming an approved model.
4. The reviewer family differs from every author family (`modelFamilies`).
5. The review says `Verdict: PASS`. It comes either from `ADLC_REVIEW_CMD`, run in a sandbox with the whole repo read-only, or from `--review-file`. The review is then committed to `docs/adlc/evidence/<EPIC>/security-review.md` with a `Reviewed-Model:` trailer, and that commit is not counted as authorship.
6. The full `verify.sh` runs on the host.
7. `collect-evidence.sh` produces a COMPLETE bundle.
8. The branch is pushed and `gh pr create --draft` runs against `GH_HOST`.

## 9. Evidence bundle and WORM archive
`scripts/collect-evidence.sh` builds `reports/evidence/<EPIC>-<ts>.tar.gz` plus `.sha256`, with a `manifest.json` (`adlc.evidence/v1`). The bundle contains:
- the handoff manifest, a **drift check** (approved inputs unchanged since handoff), and `commits.json` with author models and review commits
- the cross-family result, the review file **provenance** (an agent cannot plant a review), and the verify summary
- the Sonar gate, Veracode results, SBOMs and JUnit reports

Local mode warns about missing scanners. `--mode=ci` fails if anything is missing. **Only CI archives** the bundle: `ci-gate.sh evidence` uploads it to `ADLC_EVIDENCE_S3_URI`, a bucket with **S3 Object Lock in COMPLIANCE mode** and a default retention that matches your records policy (for example 7 years). Laptops never hold that write permission.

## 10. Harness and Jenkins (primary CI/CD)
Both pipelines are thin and identical in behaviour. Each required check is one call to `scripts/ci-gate.sh <check>`, which picks the rules for the branch **lane** (`scripts/ci-context.sh`) and posts the commit status.

| Lane (branch) | `adlc/handoff` | `adlc/verify` | `adlc/security` | `adlc/evidence` | Then |
|---|---|---|---|---|---|
| plane2 (`agent/…`, `feature/<EPIC>-<feature>`) | `check-handoff --strict --jira=live` | `verify.sh --mode=ci` | Sonar + Veracode | bundle → S3 Object Lock | Build/scan/SBOM/sign images → ECS/EKS preview → smoke |
| plane1 (`plane1/<EPIC>-<feature>`, `docs/…`) | scope: only `docs/ specs/ contracts/` | ✔ | n/a | n/a | — |
| platform (`platform/…`) | scope: no `apps/ services/ data/ specs/ contracts/` | ✔ | ✔ | n/a | — |
| release (`main`) | n/a | ✔ | ✔ | n/a | Build images → **Gate 3** → prod canary |

| | Harness (`ci/harness/adlc-pipeline.yaml`) | Jenkins (`ci/jenkins/Jenkinsfile`) |
|---|---|---|
| Connect to GHE.com | GitHub connector, URL `https://<tenant>.ghe.com/<org>`, API URL `https://api.<tenant>.ghe.com`. Use GitHub App auth (read + commit statuses) | *Manage Jenkins → System → GitHub Enterprise Servers*: API endpoint `https://api.<tenant>.ghe.com`. Multibranch job with **GitHub Branch Source**, script path `ci/jenkins/Jenkinsfile` |
| Triggers | Git triggers: pull request (opened/synchronize) on any branch, and push to `main` | Webhook from the GHE.com org to `https://<jenkins>/github-webhook/`. Discover PRs as **"the current pull request revision"** (head), so statuses land on the PR head SHA |
| Secrets | `gh_status_token`, `jira_ci_email`, `jira_ci_token`, `sonarqube_token`, `veracode_api_key_id`, `veracode_api_key_secret`; org variables `github_host`, `github_owner`, `github_repo`, `jira_base_url`, `sonarqube_url`, `adlc_evidence_s3_uri`, `ecr_registry` | Credentials `gh-status-token`, `jira-ci` (username/password), `sonarqube-token`, `veracode-api-key-id`, `veracode-api-key-secret`, `adlc-ecr-registry` |
| Gate 3 | Approval stage: 2 approvers from `senior_engineers` + `security_compliance`; the executor cannot approve | `input` with `submitter: senior-engineers,security-compliance` |
| Prod | Harness `prod` environment only: canary 10% → verify SLOs → rollout, with rollback | A separate `adlc-prod-deploy` job holding the prod-scoped credentials |
| Build infra | Pilot: Harness Cloud. Post-pilot: a delegate/VM pool in the AWS VPC | Pilot: `linux-docker` agents. Post-pilot: ephemeral agents in the VPC |

✅ **Check:** open a `docs/test-ci` PR that changes a Markdown file. All four `adlc/*` statuses appear on the PR, with *n/a* descriptions where they apply.

## 11. Branch protection with Harness/Jenkins status checks
GitHub cannot see inside Harness or Jenkins. It sees only **commit statuses** posted to the PR's head SHA. The kit posts four, and branch protection makes them mandatory.

**1. Create a narrow token for CI** (stored only in Harness/Jenkins):
- Preferred: a **GitHub App** owned by the org and installed on the repo, with *Commit statuses: Read and write* and *Contents: Read* (plus *Pull requests: Read* for Jenkins Branch Source). Harness and Jenkins can both authenticate as an App, and the status source then shows the App's name.
- Or: a fine-grained token on a service account with *Commit statuses: write* on this repo **only**.
- `scripts/cli-fallbacks/github-status.sh` posts to `https://api.<tenant>.ghe.com/repos/<owner>/<repo>/statuses/<sha>` using `GH_STATUS_TOKEN`.

**2. Post each status once** so GitHub learns the names. Open any test PR, or run on a CI agent: `./scripts/cli-fallbacks/github-status.sh <sha> adlc/verify success "seed"`.

**3. Protect `main`** with a repository ruleset (*Settings → Rules → Rulesets → New branch ruleset*, target `main`), or with classic branch protection:
| Rule | Setting |
|---|---|
| Require a pull request before merging | 2 approvals · **Require review from Code Owners** · Dismiss stale approvals on new commits · Require approval of the most recent push |
| Require status checks to pass | `adlc/handoff`, `adlc/verify`, `adlc/security`, `adlc/evidence` · **Require branches to be up to date** |
| Status check source | If CI posts as a GitHub App, pin each check to that App, so nobody else can fake a green status. With a service-account token, leave it as *any source* and restrict who holds `Commit statuses: write` |
| Block force pushes · Restrict deletions | On |
| Bypass list | Empty (no admin bypass) |
| Restrict who can push to `main` | Nobody pushes directly; merges only through PRs |

**4. Also protect `agent/*`** branches against force-push, so the evidence bundle's commit list stays true.

**How it plays out:**
1. `safe-output-pr.sh` opens a draft PR from `agent/ADLC-100-…`.
2. Harness/Jenkins starts on the PR webhook and posts `pending` for each check, then `success` or `failure`.
3. The merge button stays disabled until all four are green **and** CODEOWNERS approve.
4. After merge, the `release` lane on `main` runs Gate 3 and the prod deploy.

> **Why statuses and not Checks?** The Checks API needs a GitHub App and is richer (annotations), but commit statuses work from any CI with a narrow token and need no GitHub Actions. Jenkins' *GitHub Checks* plugin and Harness's native Git status updates are fine alternatives. If you use them, keep the context names `adlc/*`, or update the ruleset.

✅ **Check:** on a test PR, make `adlc/verify` fail (for example add `@Disabled` to a test). The PR shows *Required* ✘ and cannot be merged.

## 12. GitHub Actions: not required (optional folder)
- **Nothing in this kit needs GitHub Actions.** The kit ships no `.github/workflows/`, and bootstrap warns if one appears.
- `ci/github-actions-optional/` holds reference workflows (`verify.yml`, `plane2-promotion.yml`, `copilot-setup-steps.yml`) for **only** two future cases:
  - your org enables Actions and prefers it to Harness/Jenkins for some checks;
  - you adopt the **Copilot coding agent**, which runs on Actions and reads `.github/workflows/copilot-setup-steps.yml`.
- To adopt them, an admin enables Actions with a runner policy (self-hosted VPC runners), then a `platform/` PR copies the chosen files into `.github/workflows/`. Keep the status names `adlc/*` so branch protection does not change.

## 13. Veracode CLI
```bash
curl -fsS https://tools.veracode.com/veracode-cli/install | sh   # review the script first in regulated environments
veracode version && veracode configure
./scripts/cli-fallbacks/veracode-scan.sh static    # pipeline scan
./scripts/cli-fallbacks/veracode-scan.sh sca       # dependencies (needs SCA entitlement)
```
Exit codes: 0 = pass, **3 = policy failed**, others = tool error. CI (`adlc/security`) is authoritative. Agents never add mitigations; humans propose them in Veracode and record them in an ADR if they are architectural.

## 14. Corporate proxy and egress allow-lists
Set `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY` and `NODE_EXTRA_CA_CERTS` in `.env.local` (and `http.proxy` in VS Code if needed).

| Purpose | Developer machine | Plane 2 sandbox (`egress-allowlist.txt`) |
|---|---|---|
| GHE.com (web, API, Copilot, MCP) | `<tenant>.ghe.com`, `*.<tenant>.ghe.com` (`api.`, `copilot-api.`, …) | `.<tenant>.ghe.com` (model access only; the sandbox has no GitHub write token) |
| Atlassian | `mcp.atlassian.com`, `<site>.atlassian.net`, `auth.atlassian.com`, `api.atlassian.com` | — |
| Figma | `mcp.figma.com`, `www.figma.com`, `api.figma.com` | — |
| Veracode / SonarQube | `api.veracode.com`, `tools.veracode.com` (US; EU differs); your SonarQube host | — |
| Packages | private npm, Maven and PyPI mirrors | the same mirrors |

## 15. Private npm registry, company MUI design system and Storybook
```ini
# apps/web/.npmrc (token from env, never committed)
@your-company:registry=https://npm.your-company.internal/
//npm.your-company.internal/:_authToken=${NPM_TOKEN}
```
- `Dockerfile.ui` uses a BuildKit secret mount, so the token is never in a layer. In the Plane 2 sandbox, use a **read-only** mirror token or a pre-warmed cache, never a publish token.
- The design-system rules are in `react-mui-design-system.instructions.md`; enforce them with ESLint (`no-restricted-imports` for raw `@mui/material`, no hex literals).
- Every new component gets a Storybook story and an a11y check. `verify.sh` runs `test-storybook` when present.

## 16. Data: Databricks (dev) and PostgreSQL
- **Databricks:** Asset Bundles in `data/databricks/`. Agents may run `bundle validate` and `deploy -t dev` only, against a **dev workspace with synthetic catalogs**.
- **PostgreSQL:** Testcontainers in tests; Flyway or Alembic migrations with expand/contract.
- **Synthetic data only** (`ADLC_DATA_POLICY=synthetic-only`). `jira-sync.sh` rejects PII-like text.

## 17. Messaging: Kafka/MSK and SQS/SNS
```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:3.9.0
docker run -d --name localstack -p 4566:4566 localstack/localstack
```
Contracts go in AsyncAPI (`contracts/asyncapi/`). Use idempotent consumers, an outbox, a DLQ per queue/topic, and record the ordering key in an ADR.

## 18. AWS: ECS Fargate and EKS (non-prod)
- Developers get a **non-prod** profile only. There are **no prod credentials on laptops or in the sandbox**; prod is deployed by the Harness `prod` environment or the Jenkins `adlc-prod-deploy` job after Gate 3.
- ECS: `deploy/ecs/` (task definition + CloudFormation; `cfn-lint`). EKS: `deploy/eks/` Helm chart (`helm lint`), with IRSA/Pod Identity.
- Choose the runtime per service in an ADR; previews support `ecs`, `eks` or `both`.

## 19. Model policy
- `.github/adlc-config.json` holds the policy: `modelTiers` (planning, coding, review, fast), `modelFamilies` (Claude → anthropic, GPT → openai, MAI → microsoft) and `dataResidency.approvedModels`. Agent `model:` lists follow the tiers.
- **Cross-family review is enforced by scripts**, not by good intentions. `safe-output-pr.sh` refuses the PR and `collect-evidence.sh` fails if the reviewer's family matches any author family. The review commit carries `Reviewed-Model:` and never counts as authorship.
- The model names shown (Claude Opus/Sonnet 5.5, GPT-6.2 Sol, GPT-5.3-Codex, MAI Code 2) are Nov 2026 examples. Use the models your GHE.com region enables.

## 20. After the pilot: Plane 2 in the AWS VPC and a durable workflow engine
- The same scripts move unchanged. `run-plane2-local.sh` becomes a Harness/Jenkins job on ephemeral VPC runners (ECS tasks or EKS pods) with the same image, the same mounts and the same egress proxy.
- A durable workflow engine (retries, pause/resume, human signals) is **deferred until after the pilot**. `docs/adlc/PLANE2-HANDOFF-CONTRACT.md` defines its interface: the handoff manifest in, the evidence bundle out, and exit codes 0/1/3. Choose the engine in a new ADR.

## 21. Security checklist before first use
- [ ] `.env.local` is git-ignored and `chmod 600`; `.env.example` contains placeholders only
- [ ] `chat.tools.global.autoApprove` is `false`; the terminal auto-approve list has been reviewed
- [ ] The enterprise MCP allow-list contains only the five servers; the GitHub MCP is read-only
- [ ] The AppSec agent has no `edit`; the reviewer family differs from the author (the self-test proves the refusal)
- [ ] The sandbox runs with `network=none` or `allowlist`; `ADLC_AGENT_TOKEN_ENV` names a *Copilot Requests*-only token; `GH_TOKEN` is host-only
- [ ] The agent CLI command has an explicit tool allow-list and no allow-all option
- [ ] Protected paths are reviewed in `adlc-config.json`; CODEOWNERS covers `.github/`, `scripts/`, `ci/`, `deploy/`, `docs/adr/` and the gates
- [ ] `main` ruleset: 4 required `adlc/*` statuses (pinned to the CI App), CODEOWNERS review, no force-push, no bypass
- [ ] The CI status token has *Commit statuses: write* only; prod credentials exist only in the Harness `prod` environment or the Jenkins prod job
- [ ] The evidence bucket has Object Lock (COMPLIANCE) and retention set; audit log streaming to the SIEM is on
- [ ] Synthetic data only; `jira-sync.sh` rejects a fake SSN
