# ADLC Copilot Starter Kit: Setup Guide

> This is the detailed companion to `README.md`. Work top to bottom; each section ends with a **✅ Check** you can run. Bracketed placeholders such as `<your-org>` must be replaced.

**Contents**
1. VS Code and GitHub Copilot
2. Repository bootstrap
3. Agents, skills and instructions: how VS Code loads them
4. Squad CLI (team runner)
5. GitHub Spec Kit
6. Integrations: MCP mode vs CLI/CI mode
7. Veracode CLI
8. Corporate proxy and egress allow-list
9. Private npm registry, company MUI design system and Storybook
10. Data: Databricks (dev) and PostgreSQL
11. Messaging: Kafka/MSK and SQS/SNS (local)
12. AWS: ECS Fargate and EKS (non-prod)
13. Harness and Jenkins
14. Copilot cloud agent (optional)
15. Model policy
16. Security checklist before first use

---

## 1. VS Code and GitHub Copilot
1. Install the current VS Code release and sign in to GitHub with the account that holds your **Copilot Business/Enterprise** seat.
2. Ask your org admin to confirm these policies in GitHub → Org → Copilot → Policies:
   - **MCP servers in Copilot**: *enabled*. Optionally set a **registry/allow-list** of the five servers in §6.
   - **Models**: enable at least one model from **two different families** (for example Anthropic and OpenAI). The AppSec reviewer needs a different family from the coding agents.
   - **Copilot cloud agent**: optional (see §14).
3. In VS Code, use the **Copilot** chat harness, not *Local*. Local is deprecated (Feb 2027) and is the only harness where `.prompt.md` and handoffs run. This kit uses neither.

✅ **Check:** the Chat view shows the agent picker, and *Chat: Open Customizations* opens.

## 2. Repository bootstrap
```bash
./scripts/bootstrap-adlc.sh            # full: prereqs + .env.local + validation
./scripts/bootstrap-adlc.sh --check    # validate only (no files written)
./scripts/bootstrap-adlc.sh --target=/path/to/existing/repo   # copy kit in, never overwrite
```
What it validates: JSON/JSONC/YAML syntax, `helm lint`, skill `name` = folder name, every agent has `tools:`, the AppSec agent has **no** `edit`, there is **no** `.prompt.md`, `AGENTS.md` mirrors `copilot-instructions.md`, and `--yolo` appears nowhere.

✅ **Check:** the summary reads `Bootstrap OK` (warnings for optional tools are fine; errors are not).

## 3. Agents, skills and instructions: how VS Code loads them
| Customization | Location | Loaded when | Notes |
|---|---|---|---|
| Always-on instructions | `.github/copilot-instructions.md`, `AGENTS.md` | Every chat request | Keep both in sync (bootstrap checks this) |
| Scoped instructions | `.github/instructions/*.instructions.md` | The file you touch matches `applyTo` | Controlled by `chat.includeApplyingInstructions` |
| Custom agents | `.github/agents/*.agent.md` | Chosen in the agent picker, or invoked as a subagent | `tools:` is the allow-list; `model:` is a priority list |
| Skills | `.github/skills/<name>/SKILL.md` | Typed as `/name`, or auto-loaded from the `description` | `name` must equal the folder name |
| MCP servers | `.vscode/mcp.json` | Started on demand / *MCP: List Servers* | Tools appear as `server/*` in agent `tools:` |

Tips:
- In Chat, type `/` to list skills and `#` to reference files or tools.
- **Chat: Open Chat Debug view** (or the agent logs) shows which instructions, skills and tools were loaded. Use it whenever an agent "forgets" a rule.
- For subagents: the orchestrator has the `agent` tool and lists allowed subagents in its body. Workers have `user-invocable: true` so you can also run them directly.

✅ **Check:** Customizations lists 10 agents, 9 skills, 7 instructions, 5 MCP servers.

## 4. Squad CLI (team runner)
```bash
node --version             # ≥ 22.5
npm install -g @bradygaster/squad-cli
squad --version
squad status               # reads .squad/ (team.md, routing.md, decisions.md)
```
- The kit **pre-populates** `.squad/` (charter, roster, routing, decisions, `squad.config.json`). Do **not** run `squad init` over it. If you prefer Squad's generated layout, run it in a scratch folder and merge by hand.
- **Ralph loop / watch mode:** allowed only with `--max-iterations ≤ 8` and never with `--yolo`. `squad.config.json → runner.yolo` stays `false`, and bootstrap fails if `--yolo` appears anywhere in the repo.
- Squad is optional. VS Code's `squad-orchestrator` agent plus the skills give you the same flow inside Copilot Chat.

## 5. GitHub Spec Kit
```bash
uv tool install specify-cli        # or: uvx --from git+https://github.com/github/spec-kit.git specify --help
specify check
specify init --here --integration copilot   # ONLY in a scratch copy first; review the diff before merging
```
- The kit already includes `.specify/memory/constitution.md` (10 principles for a regulated firm). Keep it if `specify init` proposes a replacement.
- Mapping: `/speckit-specify` ≈ `/to-spec`, `/speckit-plan` ≈ `/architecture-review`, `/speckit-tasks` ≈ `/to-tickets`, `/speckit-implement` ≈ `/implement-spec`. Use either set. The kit's skills add Jira, design-system and gate steps.
- If `specify init` generates `.prompt.md` files, delete them or convert them to skills (`.github/skills/`). Bootstrap fails on `.prompt.md`.

## 6. Integrations: MCP mode vs CLI/CI mode
Set `ADLC_INTEGRATION_MODE=mcp` (default) or `cli` in `.env.local`.

| System | MCP (interactive, in VS Code) | CLI/CI fallback | Auth |
|---|---|---|---|
| Jira Cloud | `atlassian` → `https://mcp.atlassian.com/v2/mcp` (Rovo MCP Server) | `scripts/cli-fallbacks/jira-sync.sh` (REST v3) | OAuth 2.1 in browser / API token for CLI |
| GitHub | `github` → `https://api.githubcopilot.com/mcp/`, headers `X-MCP-Toolsets: repos,issues,pull_requests,actions,code_security` and `X-MCP-Readonly: true` | `gh` CLI | Copilot sign-in / `gh auth login` |
| Figma | `figma` → `https://mcp.figma.com/mcp` | Export frames as PNG + Dev Mode specs into `specs/<feature>/design/` | OAuth (Figma seat) |
| Storybook | `storybook` → `http://localhost:6006/mcp` (`@storybook/addon-mcp`) | Read `*.stories.tsx` + the design-system docs site | none (local) |
| SonarQube | `sonarqube` → Docker `sonarsource/sonarqube-mcp` (stdio) | `scripts/cli-fallbacks/sonarqube-gate.sh` | `SONARQUBE_TOKEN` (user token, *analysis + browse*) |
| Veracode | — (no official MCP) | `scripts/cli-fallbacks/veracode-scan.sh` | `VERACODE_API_KEY_ID/SECRET` |

Setup notes:
- **Atlassian:** the org admin may need to allow the Rovo MCP app (Atlassian Admin → Apps → AI/MCP), and IP allow-listing may apply. The agent acts with **your** Jira permissions. The kit forbids transitions (gate moves are human).
- **GitHub:** read-only is enforced by the header. Writes (branches, PRs) go through the `gh` CLI in the terminal, which is visible and approvable.
- **Storybook:** install the addon in your UI app (`npx storybook add @storybook/addon-mcp`), then `npm run storybook`.
- **SonarQube MCP:** pin the image tag (replace `PIN_A_VERSION_TAG` in `mcp.json`). The container reads `SONARQUBE_URL`/`SONARQUBE_TOKEN`/`SONARQUBE_ORG` from `.env.local`.
- **Jira CLI:** `JIRA_BASE_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN`, `JIRA_PROJECT_KEY` in `.env.local`. Try `./scripts/cli-fallbacks/jira-sync.sh --dry-run create-epic "Test"`.

✅ **Check:** *MCP: List Servers* shows each server *Running*, or with `ADLC_INTEGRATION_MODE=cli` each fallback prints help with `--help`.

## 7. Veracode CLI
```bash
# macOS/Linux (official installer; review the script before piping to sh in regulated environments)
curl -fsS https://tools.veracode.com/veracode-cli/install | sh
veracode version
veracode configure                     # or export VERACODE_API_KEY_ID / VERACODE_API_KEY_SECRET
./scripts/cli-fallbacks/veracode-scan.sh static   # package + pipeline (static) scan
./scripts/cli-fallbacks/veracode-scan.sh sca      # dependency scan (needs SCA entitlement)
```
- **Exit codes:** 0 = pass, **3 = scan ran but policy failed**, anything else = tool/packaging error.
- **SCA licensing varies.** Some tenants use the SCA *agent* (`srcclr`) instead of `veracode scan --type directory`. Adjust `veracode-scan.sh sca` to your tenant.
- **Policy scans** (platform upload & scan) are run by CI against the release candidate; agents run pipeline scans for fast feedback.
- Agents **never** add mitigations. Humans propose them in the Veracode platform and record them in `.squad/decisions.md` (and an ADR under `docs/adlc/adr/` if architectural).

## 8. Corporate proxy and egress allow-list
Set `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` in `.env.local`, plus VS Code `http.proxy` (if required) and `NODE_EXTRA_CA_CERTS` for your TLS-inspection CA.

| Purpose | Hosts to allow |
|---|---|
| Copilot + GitHub MCP | `*.githubcopilot.com`, `api.github.com`, `github.com`, `*.githubusercontent.com` |
| Atlassian | `mcp.atlassian.com`, `<site>.atlassian.net`, `auth.atlassian.com`, `api.atlassian.com` |
| Figma | `mcp.figma.com`, `www.figma.com`, `api.figma.com` |
| Veracode | `api.veracode.com`, `analysiscenter.veracode.com`, `tools.veracode.com` (US region; EU/Fed differ) |
| SonarQube | your SonarQube host (or `sonarcloud.io`), Docker registry for the MCP image |
| Packages | private npm registry, Maven proxy (Artifactory/Nexus), PyPI proxy |

Docker-based MCP (SonarQube) needs proxy variables passed into the container. Add `-e HTTPS_PROXY` to its `args` if required.

## 9. Private npm registry, company MUI design system and Storybook
```ini
# apps/web/.npmrc   (token comes from env, never committed)
@your-company:registry=https://npm.your-company.internal/
//npm.your-company.internal/:_authToken=${NPM_TOKEN}
always-auth=true
```
- `Dockerfile.ui` uses a **BuildKit secret mount** (`--secret id=npmrc,src=$HOME/.npmrc`), so the token never ends up in an image layer.
- Rules live in `.github/instructions/react-mui-design-system.instructions.md`: import from `@your-company/design-system` first, use theme tokens only, and no hex/px literals. Enforce with lint so the rule fails a build rather than relying on a reviewer:
```js
// apps/web/eslint.config.js (excerpt)
rules: {
  "no-restricted-imports": ["error", { paths: [{ name: "@mui/material", message: "Use @your-company/design-system (re-exports approved MUI)." }] }],
  "no-restricted-syntax": ["error", { selector: "Literal[value=/^#[0-9a-fA-F]{3,8}$/]", message: "Use theme tokens, not hex colors." }]
}
```
- **Storybook** is the source of truth the UX agent checks. Every new component needs a story and an `a11y` check (`@storybook/addon-a11y`); `verify.sh` runs `test-storybook` when present.

## 10. Data: Databricks (dev) and PostgreSQL
- **Databricks:** Asset Bundles under `data/databricks/` (`databricks.yml`). Agents may run `databricks bundle validate` and `deploy -t dev` only. `DATABRICKS_HOST`/`DATABRICKS_TOKEN` must point at a **dev workspace with synthetic catalogs**; use a PAT scoped to dev or OAuth U2M.
- **PostgreSQL:** local via Testcontainers in tests, or `docker run -e POSTGRES_PASSWORD=local -p 5432:5432 postgres:16`. Use Flyway (Java) or Alembic (Python) migrations only, with expand/contract for breaking changes.
- **Synthetic data only.** `ADLC_DATA_POLICY=synthetic-only`. Seed with generators (Faker/Instancio), never copies of prod.

## 11. Messaging: Kafka/MSK and SQS/SNS (local)
```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:3.9.0         # local single-node KRaft
docker run -d --name localstack -p 4566:4566 localstack/localstack  # SQS/SNS emulation
```
- Contracts live in **AsyncAPI** (`contracts/asyncapi/*.yaml`). Schemas go in the Schema Registry (MSK: Glue Schema Registry or Confluent).
- Rules: idempotent consumers, an outbox for publishing, a DLQ for every queue/topic, and an ordering key decided in the ADR (see the `messaging-kafka-sqs` instruction file).

## 12. AWS: ECS Fargate and EKS (non-prod)
- Developers and agents get a **non-prod** role only (`AWS_PROFILE=adlc-nonprod`). There are **no prod credentials** on laptops or in the agent environment; prod is deployed by CI after Gate 3.
- **ECS Fargate:** `deploy/ecs/task-definition.template.json` (render with `envsubst`) and `deploy/ecs/service-fargate.template.yaml` (CloudFormation). Validate with `cfn-lint`.
- **EKS:** Helm chart at `deploy/eks/` (`Chart.yaml`, `values.yaml`, and `templates/` for deployment, service, hpa, pdb, serviceaccount). `helm lint deploy/eks && helm template t deploy/eks`. Uses IRSA/Pod Identity through the service-account annotation.
- Choose the runtime per service in an ADR. The pipelines support `ecs`, `eks` or `both` for previews.

## 13. Harness and Jenkins
| | Harness (`ci/harness/adlc-pipeline.yaml`) | Jenkins (`ci/jenkins/Jenkinsfile`) |
|---|---|---|
| Import | Pipelines → *Import from Git* | Multibranch pipeline → Jenkinsfile path `ci/jenkins/Jenkinsfile` |
| Secrets | Harness secrets `sonarqube_token`, `veracode_api_key_id`, `veracode_api_key_secret` | Credentials `sonarqube-token`, `veracode-api-key-id`, `veracode-api-key-secret`, `adlc-ecr-registry` |
| Runtime choice | pipeline variable `runtime` | parameter `RUNTIME` |
| Gate 3 | Approval stage, 2 approvers, executor can't approve | `input` with `submitter` groups |
| Prod | Canary + verify + rollback | Hands off to a separate `adlc-prod-deploy` job holding prod creds |

Both run exactly the same stages: **verify.sh → Sonar gate → Veracode → build/scan/SBOM/sign/push → preview (ECS/EKS) → smoke → Gate 3 → prod**.

## 14. Copilot cloud agent (optional)
- `.github/workflows/copilot-setup-steps.yml` prepares the cloud agent's environment (Node 22, Java 21, uv, scanners, bootstrap validation).
- Assign a **Jira-linked GitHub issue** to Copilot only for small, fully specified stories *after Gate 2*. The cloud agent opens a draft PR, and the same `verify.yml` and Gate 3 apply.
- Configure its MCP access in repo settings (Copilot → cloud agent). Give it the same read-only GitHub toolsets; do not give it Jira transitions.

## 15. Model policy
- Use tiers rather than names (`.squad/squad.config.json → modelTiers`): **planning** (deep reasoning), **coding**, **review (different family)**, **fast/cheap** (triage, docs).
- The rule that matters is that **the security reviewer must be from a different model family than the author**. The skill reads the `Model:` commit trailers on the branch, picks a different family, and records both in the report.
- Model names in agent files (for example Claude Opus/Sonnet 5.5, GPT-6.2 Sol, GPT-5.3-Codex) are examples current in Nov 2026. Replace them with what your org enables.

## 16. Security checklist before first use
- [ ] `.env.local` is git-ignored and `chmod 600`; `.env.example` has placeholders only
- [ ] `chat.tools.global.autoApprove` is `false`; the terminal auto-approve list is reviewed
- [ ] GitHub MCP is read-only; Atlassian app is approved by admin; SonarQube image tag is pinned
- [ ] AppSec agent has no `edit` tool; review model family differs from coding model family
- [ ] AWS profile on dev machines is **non-prod**; Databricks token is **dev**-scoped
- [ ] Branch protection on `main`: required `verify` check, CODEOWNERS review, no force-push
- [ ] Synthetic data only; `jira-sync.sh` PII guard tested with a fake SSN, which it should reject
