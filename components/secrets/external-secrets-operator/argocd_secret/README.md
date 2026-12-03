# ArgoCD read-only user token sync

## ArgoCD Read-Only Token Provisioning

To allow the **OpenStack Assistant** (Goose) pod to query ArgoCD resource
states without manual token management, a read-only API token is declaratively
generated and synced across namespaces:

1. **Token Generation (`vp-gitops`):** The OpenShift GitOps operator provisions
   the `agent-ro` local user (assigned `role:readonly`) from the `ArgoCD` CR
   and stores its JWT in the `agent-ro-local-user` Secret.
2. **Cross-Namespace Sync (`ClusterSecretStore`):** Using a least-privilege
   `ServiceAccount`, the External Secrets Operator (ESO) reads
   `agent-ro-local-user` via its native Kubernetes provider.
3. **Consumption (`openstack`):** An `ExternalSecret` materializes the token as
   `openstack-assistant-argocd-token` (mapped to the `ARGOCD_AUTH_TOKEN` key),
   which is injected into the OpenStack Assistant pod.

## externalSecret definition
The Secret is located in `vp-gitops` and needs to be copied into `openstack`.
The following externalSecret enables that sync.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: openstack-assistant-argocd-token
  namespace: openstack
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vp-gitops-argocd-tokens
    kind: ClusterSecretStore
  target:
    name: openstack-assistant-argocd-token
    creationPolicy: Owner
  data:
    - secretKey: ARGOCD_AUTH_TOKEN
      remoteRef:
        key: agent-ro-local-user
        property: apiToken
```

## Diagram

```
+------------------------------------------------------------------------------+
| Namespace: vp-gitops                                                         |
|                                                                              |
|  +---------------------------+          +---------------------------------+  |
|  | ArgoCD CR                 |          | RBAC (Scoped to Secret)         |  |
|  |  - localUsers: agent-ro   |          |  - SA: eso-argocd-token-reader  |  |
|  |  - rbac: role:readonly    |          |  - Role: get/list/watch         |  |
|  +-------------+-------------+          +----------------+----------------+  |
|                |                                         |                   |
|                | (GitOps Operator generates JWT)         | (authorizes)      |
|                v                                         |                   |
|  +---------------------------+                           |                   |
|  | Secret:                   |                           |                   |
|  |   agent-ro-local-user     |<--------------------------+                   |
|  |   key: apiToken           |                           |                   |
|  +-------------+-------------+                           |                   |
+----------------|-----------------------------------------|-------------------+
                 |                                         |
                 | (reads apiToken via K8s API)            | (authenticates as)
                 v                                         |
+------------------------------------------------------------------------------+
| Cluster-Scoped                                           |                   |
|  +-------------------------------------------------------+----------------+  |
|  | ClusterSecretStore: vp-gitops-argocd-tokens                            |  |
|  |  - provider: kubernetes (remoteNamespace: vp-gitops)                   |  |
|  |  - conditions: namespaces = [openstack]                                |  |
|  +-----------------------------------+------------------------------------+  |
+--------------------------------------|---------------------------------------+
                                       |
                                       | (ESO reconciles every 1h)
                                       v
+------------------------------------------------------------------------------+
| Namespace: openstack                                                         |
|                                                                              |
|  +------------------------------------------------------------------------+  |
|  | ExternalSecret: openstack-assistant-argocd-token                       |  |
|  |  - maps remote apiToken  --->  local ARGOCD_AUTH_TOKEN                 |  |
|  +-----------------------------------+------------------------------------+  |
|                                      |                                       |
|                                      | (creates / updates)                   |
|                                      v                                       |
|  +------------------------------------------------------------------------+  |
|  | Secret: openstack-assistant-argocd-token                               |  |
|  |  - key: ARGOCD_AUTH_TOKEN                                              |  |
|  +-----------------------------------+------------------------------------+  |
|                                      |                                       |
|                                      | (envFrom / secretKeyRef)              |
|                                      v                                       |
|  +------------------------------------------------------------------------+  |
|  | Pod: OpenStack Assistant (Goose)                                       |  |
|  |  - uses $ARGOCD_AUTH_TOKEN to query ArgoCD API (read-only)             |  |
|  +------------------------------------------------------------------------+  |
+------------------------------------------------------------------------------+
```
