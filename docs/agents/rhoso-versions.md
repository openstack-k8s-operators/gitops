# RHOSO version handling for agents

Agents **must** gather controlplane/dataplane (and related) data for an explicit target RHOSO version. Never assume `18.0`, `main`, or `latest`.

## Non-negotiable rule

Before reading or scaffolding any `OpenStackControlPlane`, `OpenStackDataPlaneService`, `OpenStackDataPlaneNodeSet`, `OpenStackDataPlaneDeployment`, or Red Hat docs-derived YAML:

1. **Resolve the target version** — required. If not already explicit in the user prompt, branch name, PR description, linked issue, or `?ref=` pins, **STOP and ask the user** for the target RHOSO version (e.g. `18.0`, `19.0`).
2. **Record it** — restate the resolved version in your plan/reply and use it for all subsequent lookups.
3. **Fail closed** — do not proceed with docs searches, CRD sampling, or scaffolding until the version is confirmed.

## Where the version comes from (priority order)

1. Explicit user instruction in this turn (`RHOSO 18.0`, `target 19.1`).
2. Branch/tag/PR context (`feat/rhoso-19-...`, `?ref=v1.2.3` mapping to a RHOSO release, linked JIRA/RFE).
3. Existing pins in `example/` or validatedpatterns consumption (`components/...?ref=TAG` → release notes → RHOSO version). Treat as hint only — confirm with user if ambiguous.
4. `main` with no hint → ask.

Never infer from training data or from hardcoded `18.0` examples elsewhere in the repo.

## Source of truth: Red Hat Documentation MCP

**Requirement:** the Red Hat Documentation MCP server (`red-hat-documentation`, `https://docs-mcp.api.redhat.com/mcp`) must be available in the agent environment. It is the source for all RHOSO product procedures, CR specs, and service defaults.

- MCP server: `red-hat-documentation` at `https://docs-mcp.api.redhat.com/mcp` exposing tools `redhat_docs_search` / `redhat_docs_fetch` against `docs.redhat.com`. Configuration location is agent-specific (consult your agent's MCP / tool configuration). See `AGENTS.md` if you need to add it.
- Use `redhat_docs_search` / `redhat_docs_fetch` for the **resolved** version only (e.g. `.../red_hat_openstack_services_on_openshift/<VERSION>/...`). Do not mix versions in one change.
- Prefer MCP over web search or memory. If MCP is unavailable, stop and report it — do not fall back to hallucinated CRDs.

### How to validate MCP is present

- Verify your agent lists the `red-hat-documentation` MCP server and exposes the `redhat_docs_search` / `redhat_docs_fetch` tools (check your agent's MCP server / available tools list).
- Smoke test: run a `redhat_docs_search` for `Red Hat OpenStack Services on OpenShift <VERSION> control plane` — it should return results, not an error.

## What version affects

- **Controlplane services** (`components/rhoso/controlplane/services/*`): `OpenStackControlPlane.spec` keys, enablement, `template` fields, and doc URLs change per release. See the RHOSO `<VERSION>` "Creating the control plane" and "Configure optional control plane services" docs for that version.
- **Dataplane services** (`components/rhoso/dataplane/services/*`): `OpenStackDataPlaneService` (`edpmServiceType`, `playbook`/`playbookContents`, `dataSources`, `deployOnAllNodeSets`) and the allowed default service list vary by release. Cross-check against the RHOSO `<VERSION>` "Data plane services" / "Create and enable a custom service" docs and `edpm-ansible` playbooks for that version.
- **Examples and `?ref=` pins**: `example/` refs must use the catalog tag that corresponds to the same RHOSO version (see [releases.md](releases.md)). Do not introduce cross-version `?ref=` mismatches.

## Skills must enforce this

- `docs/skills/add-controlplane-service.md` and `docs/skills/add-dataplane-service.md` require a `RHOSO_VERSION` input as step 0 with no default, and parameterize all doc URLs with it.
- If a skill is invoked without a version, the agent must ask before scaffolding.

## After scaffolding

- Include the RHOSO version in the commit body/PR description (e.g. `RHOSO-Version: 18.0`).
- Verify doc links resolve for that version and CI still passes (see [ci-and-validation.md](ci-and-validation.md)).
