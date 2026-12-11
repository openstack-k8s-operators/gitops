# Add Dataplane Service Component

This skill creates a new service component for the OpenStack dataplane.

## Purpose

Scaffolds the directory structure and boilerplate files needed to add a new OpenStack service to the dataplane components catalog. Each service is an `OpenStackDataPlaneService` custom resource (CR) that defines an Ansible execution (playbook or `playbookContents`) run on EDPM nodes, optionally combined with `ConfigMap`/`Secret` `dataSources`.

## Usage

When an AI agent or contributor needs to add a new service component to `/components/rhoso/dataplane/services/`, use this skill to ensure consistency with the repository's patterns.

## Prerequisites

- **Target RHOSO version** (e.g., `18.0`, `19.0`) — **required, no default**. If not provided in the prompt/branch/PR/issue, STOP and ask the user. See [RHOSO version handling](../../agents/rhoso-versions.md). Every doc URL, default service list, and playbook below is version-scoped.
- Service name (kebab-case, e.g., `nova-custom-sriov`, `ovn-custom`, `neutron-sriov`)
- Understanding of the service's Ansible requirements for that RHOSO version
- Red Hat OpenStack Services on OpenShift documentation link for the service **for that version**

> **Requirement — Red Hat Documentation MCP (agent-agnostic):** the `red-hat-documentation` MCP server (`https://docs-mcp.api.redhat.com/mcp`) exposing `redhat_docs_search` / `redhat_docs_fetch` must be available and is the source of truth for RHOSO docs/playbooks. Verify via your agent's MCP server / available tools list and a `redhat_docs_search` smoke test for `RHOSO <VERSION> data plane services`. If unavailable, stop and report it.

### 0. Resolve and record the target version

```bash
RHOSO_VERSION="<x.y>"  # e.g., 18.0 — required, no default
```

- Resolve per [rhoso-versions.md](../../agents/rhoso-versions.md) priority (explicit prompt > branch/PR/issue > `?ref=` hint > ask).
- Restate the resolved version in your reply/plan and use it for all docs/MCP queries. Do not mix versions.

## Steps

### 1. Create Service Directory

```bash
SERVICE_NAME="<service-name>"  # e.g., nova-custom-sriov, ovn-custom
mkdir -p components/rhoso/dataplane/services/${SERVICE_NAME}
```

### 2. Create `kustomization.yaml`

Create `components/rhoso/dataplane/services/${SERVICE_NAME}/kustomization.yaml`:

```yaml
---
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component

resources:
  - service.yaml
```

### 3. Create `service.yaml`

Create `components/rhoso/dataplane/services/${SERVICE_NAME}/service.yaml`:

```yaml
---
# https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-con_data_plane_services
# https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-proc_creating_and_enabling_a_custom_service
# Resolved RHOSO_VERSION=${RHOSO_VERSION} — doc links must be for this version; verified via Red Hat Documentation MCP
apiVersion: dataplane.openstack.org/v1beta1
kind: OpenStackDataPlaneService
metadata:
  name: <service-name>
  namespace: openstack
spec:
  label: dataplane-deployment-<service-name>
  # edpmServiceType associates dataSources/TLS mounts with a default service type (e.g., ovn, nova)
  edpmServiceType: ovn
  # Use either playbook or playbookContents, not both
  playbook: osp.edpm.ovn
  # playbookContents: |
  #   - hosts: all
  #     tasks:
  #       - name: Hello World
  #         shell: "echo Hello World!"
  # Optional: override ansible-runner image when custom Ansible content is needed
  # openStackAnsibleEERunnerImage: quay.io/example_user/my_custom_image:latest
  # Optional: ConfigMap/Secret inputs mounted under /var/lib/openstack/configs/
  # dataSources:
  #   - configMapRef:
  #       name: my-config
  #   - secretRef:
  #       name: my-secret
  # Optional: run on all NodeSets in the deployment even if not listed per-NodeSet
  # deployOnAllNodeSets: true
```

**Important:**
- Replace `<service-name>` with the actual service name in kebab-case (e.g., `nova-custom-sriov`, `ovn-custom`)
- `edpmServiceType` must match the default service whose certs/dataSources mounts you re-use (e.g., `ovn`, `nova`, `neutron`). See [Data plane services](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-con_data_plane_services) for the default list for **that RHOSO version** (e.g. `18.0`: `redhat, bootstrap, download-cache, configure-network, validate-network, install-os, configure-os, ssh-known-hosts, run-os, reboot-os, install-certs, ovn, neutron-metadata, libvirt, nova, telemetry` and optional `ceph-client, neutron-dhcp, neutron-ovn, neutron-sriov, telemetry-power-monitoring`). Re-validate the list via MCP for the target version — do not reuse the 18.0 list for other versions.
- Do not create a custom service with the same name as a default service — default values overwrite it during `OpenStackDataPlaneNodeSet` reconciliation.
- Use **either** `playbook: osp.edpm.<name>` (see [edpm-ansible playbooks](https://openstack-k8s-operators.github.io/edpm-ansible/playbooks.html)) **or** `playbookContents:` with free-form Ansible YAML, never both.
- Wire the service into target `OpenStackDataPlaneNodeSet.spec.services` in order (or set `deployOnAllNodeSets: true` and add to only one NodeSet).

### 4. Validate the Component

Run kustomize build to ensure the component is valid:

```bash
kustomize build components/rhoso/dataplane/services/${SERVICE_NAME}
```

### 5. Add to NodeSets (Usage)

Add the service name to the `services` list of the `OpenStackDataPlaneNodeSet` CRs that should run it (preserve order of default services):

```yaml
# in components/rhoso/dataplane/nodeset/nodeset.yaml or overlay
apiVersion: dataplane.openstack.org/v1beta1
kind: OpenStackDataPlaneNodeSet
metadata:
  name: example-nodeset
spec:
  services:
    - redhat
    - bootstrap
    # ...
    - ovn
    - <service-name>
    - nova
```

### 6. Run CI Validation

Before committing, run the validation commands from `.github/workflows/` to ensure the component passes CI checks:

```bash
# Check the .github/workflows/ directory for exact validation commands
# Typically includes:
# - YAML linting
# - Kustomize build tests
```

## YAML Conventions

Ensure all files follow repository conventions:

- **Document header:** Every YAML file must start with `---` (comments may appear above it)
- **Documentation links:** Include Red Hat documentation URLs in comments
- **Indentation:** Use 2 spaces (consistent with existing files)
- **One object per file:** Unless the pattern clearly uses multi-document files

## Reference Example

See the EDPM Ansible documentation for playbook listings and the following Red Hat examples:

- `/components/rhoso/dataplane/services/` (if present) for in-repo patterns
- [Create and enable a custom service](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-proc_creating_and_enabling_a_custom_service) — minimal `OpenStackDataPlaneService` with `playbook` vs `playbookContents`
- [Create a custom OVS-DPDK Compute service](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/install-proc_create_cust_dpdk_service) — `edpmServiceType: nova`, `dataSources`, `tlsCerts`
- [Create a custom SR-IOV Compute service](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/install-proc_create_cust_sriov_service) — `nova-custom-sriov`

## Related Documentation

- [Repository structure](../agents/repository.md)
- [YAML and Kustomize conventions](../agents/yaml-kustomize.md)
- [CI and validation](../agents/ci-and-validation.md)
- [Data plane services — resolve for $RHOSO_VERSION via MCP](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-con_data_plane_services)
- [Create and manage node sets — resolve for $RHOSO_VERSION via MCP](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-con_create_and_manage_node_sets)
- [Create and enable a custom service — resolve for $RHOSO_VERSION via MCP](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/${RHOSO_VERSION}/configure-proc_creating_and_enabling_a_custom_service)
- [edpm-ansible playbooks](https://openstack-k8s-operators.github.io/edpm-ansible/playbooks.html)

## Notes for AI Agents

- This is a **component catalog**, not a full cluster configuration
- Prefer conservative, backwards-compatible changes
- Do not open PRs without explicit human request
- Follow Conventional Commits with `AI-Tool` / `AI-Model` footers when contributing
