# AGENTS

This document describes how AI agents should work with this repository. The goal is to keep changes safe, consistent, and aligned with our GitOps usage of this repo.

**Non-negotiables**

- This repository is a **component catalog** (reusable building blocks for OpenStack on Kubernetes), not a full cluster or environment layout.
- **CI workflows** in [`.github/workflows/`](.github/workflows/) are the source of truth for validation commands. Do not invent new checks; mirror what those workflows run.
- **Do not** open pull requests or push to the remote without an explicit human request. A human must review before any push or PR. See [CONTRIBUTING.md#ai-assistants-and-agent-tooling](CONTRIBUTING.md#ai-assistants-and-agent-tooling).
- **Conventional Commits**; add `AI-Tool` / `AI-Model` footers when an AI assistant contributed significantly. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **RHOSO version is required** — before gathering any controlplane/dataplane service data, resolve the target RHOSO version. If not explicit in the prompt, branch, PR, or issue, **STOP and ask the user** for the target version. Do not default to `18.0`/`main`. See [docs/agents/rhoso-versions.md](docs/agents/rhoso-versions.md).
- **Red Hat Documentation MCP is required** — agents must use the `red-hat-documentation` MCP server (`https://docs-mcp.api.redhat.com/mcp`) as the source of truth for RHOSO docs/CRDs. If unavailable, stop and report it; do not fall back to web search or memory. See [docs/agents/rhoso-versions.md](docs/agents/rhoso-versions.md).

**Read next (by task)**

- **Purpose, directories (`/components`, `/example`)** → [docs/agents/repository.md](docs/agents/repository.md)
- **YAML, Kustomize** → [docs/agents/yaml-kustomize.md](docs/agents/yaml-kustomize.md)
- **What CI runs, required checks, when in doubt** → [docs/agents/ci-and-validation.md](docs/agents/ci-and-validation.md)
- **RBAC security requirements and automated validation** → [docs/agents/rbac-security.md](docs/agents/rbac-security.md)
- **RHOSO versions, required MCP, and versioned docs/CRDs** → [docs/agents/rhoso-versions.md](docs/agents/rhoso-versions.md)
- **Releases, tags, and `?ref=`** → [docs/agents/releases.md](docs/agents/releases.md)
- **Branches, PRs, commits, expectations for changes** → [CONTRIBUTING.md](CONTRIBUTING.md)

**Skills (repeatable tasks)**

- **Adding a new controlplane service component** → [docs/skills/add-controlplane-service.md](docs/skills/add-controlplane-service.md)
- **Adding a new dataplane service component** → [docs/skills/add-dataplane-service.md](docs/skills/add-dataplane-service.md)
- **Validating and fixing RBAC security issues** → [docs/skills/rbac-security-validation.md](docs/skills/rbac-security-validation.md)

**Domain context (operators and consumers):** the root [README.md](README.md) documents RHOSO deployment, ArgoCD conventions (e.g. sync-waves, pinned `?ref=`), and how applications are sliced—it does not define repository editing policy. Use the links above for how to change this repository.