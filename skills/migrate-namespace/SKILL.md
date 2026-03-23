---
name: migrate-namespace
version: 1.0.0
description: |
  Interactive guided workflow for moving a Helm-managed Kubernetes service between
  namespaces. Walks through all phases: preparations, temporary ingress setup, new
  namespace deploy, infra resource migration, ingress switch, and cleanup.
  Use when asked to "migrate namespace", "move service to namespace", "k8s namespace
  migration", or "helm namespace migration".
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - AskUserQuestion
---

# /migrate-namespace — Helm Namespace Migration Workflow

> **READ THE ENTIRE GUIDE BEFORE STARTING. ALWAYS TEST ON STAGING FIRST. DO NOT DEPLOY UNTIL INSTRUCTED.**

You are guiding the user through migrating a Helm-managed Kubernetes service to a new namespace. Follow each phase in order. Ask for missing values before running commands. Never skip a phase.

## Step 0 — Collect required information

Before starting, ask the user for all values needed throughout the workflow. Ask for them all at once:

- `<context_name>` — Kubernetes context (find with `kubectl config get-contexts`)
- `<old_namespace>` — current namespace
- `<new_namespace>` — target namespace
- `<service_name>` — the service being migrated
- `<old_release_name>` — helm release name in old namespace
- Does the app have **CloudFront** enabled? (yes/no)
- Does the app have an **IAM role** defined in its values file? (yes/no)
- Does the app have an **Aurora database**? (yes/no)

Once you have these, proceed phase by phase. Show each phase as a checklist and mark items as the user completes them.

---

## Phase 1 — Prerequisites & Permissions

Verify and guide through:

```bash
# Verify kubectl access
kubectl config get-contexts
kubectl --context <context_name> get namespaces
```

Checklist:
- [ ] kubectl installed and context available
- [ ] Developer permissions added to clusters via infra-eks-rbac (https://github.com/easyparkgroup/infra-eks-rbac/blob/main/values.yaml)
- [ ] K8S namespace permissions added in `team-<name>.yaml` in infra-teleport under `kubernetes_groups:` (https://github.com/easyparkgroup/infra-teleport/tree/main/user-roles)

---

## Phase 2 — Preparations

Checklist:
- [ ] New namespace created via infra-k8s-namespaces (https://github.com/easyparkgroup/infra-k8s-namespaces — README explains how)
- [ ] Repo deploy access granted to new namespace in github-k8s-access (https://github.com/easyparkgroup/github-k8s-access) with **old namespace set as default**
- [ ] Helm values file copied (create a copy of the env values file being migrated)
- [ ] Sealed secrets resealed for new namespace

### If app has Aurora database — Copy Aurora Secrets & ConfigMaps

Guide the user to find `<aurora_secConfMap_name>` in `deployment.yaml` under `configMapRef` (names always start with `db-`).

```bash
kubectl --context <context_name> --namespace <old_namespace> get Secret <aurora_secConfMap_name> --output=yaml > secrets.yaml
kubectl --context <context_name> --namespace <old_namespace> get ConfigMap <aurora_secConfMap_name> --output=yaml > configmap.yaml
```

Instruct user to edit both files: **remove everything under `metadata` except `name`**.

```bash
kubectl --context <context_name> --namespace <new_namespace> apply -f secrets.yaml
kubectl --context <context_name> --namespace <new_namespace> apply -f configmap.yaml
rm secrets.yaml configmap.yaml
```

### Copy kube-secrets

- Find secret names in `deployment.yaml` under `envFrom/secretRef/secretKeyRef`
- Copy secrets to new namespace following https://github.com/easyparkgroup/kube-secrets
- Do **not** delete from old namespace yet
- Do **not** add Aurora ConfigMaps/Secrets to kube-secrets

### If app has IAM role

In the **old** values file, add the new namespace service account access, then push and deploy.

---

## Phase 3 — Configure temporary ingresses in new values file

In the new (copied) values file, modify all ingress paths to use a migration prefix:

- Choose a `<migration_prefix>` that does **not** conflict with any existing app path
- Keep ingress **names identical** to the original
- If CloudFront is enabled: add `cloudFront.namespace: <old_namespace>` — do **not** disable CloudFront
- If ingress config snippets contain URLs (e.g. `location /ping/abort { deny all; }`), add the same prefix there too

Example transformation:
```yaml
# BEFORE (original values file)
rules:
  - host: foo.europe.ezprk.net
    paths:
      - path: /

# AFTER (new temporary values file)
annotations:
  nginx.ingress.kubernetes.io/rewrite-target: /$1
rules:
  - host: foo.europe.ezprk.net
    paths:
      - path: /<migration_prefix>/(.*)
cloudFront:
  # keep all existing settings, add:
  namespace: <old_namespace>   # only if CloudFront enabled
```

After this phase: old namespace serves `<domain>/ping`, new namespace will serve `<domain>/<migration_prefix>/ping`.

---

## Phase 4 — Deploy to new namespace

Add a new GHA deploy job targeting the new namespace. The job should be identical to the existing deploy job with these additions:

```yaml
k8sContext: github-actions-<new_namespace>
deployInfraResources: false   # required for new job
patchResources: false         # required for BOTH old and new deploy jobs
```

> **IMPORTANT:** `patchResources` must be `false` for **both** jobs during migration.

**Push and deploy.**

Confirm both namespaces are running before proceeding.

---

## Phase 5 — Move infra resources to new namespace

### If CloudFront is NOT enabled
For non-CloudFront infra resources (S3, IAM Roles, etc.): update the `meta.helm.sh/release-namespace` label to reference the new namespace.

### If CloudFront IS enabled
This requires admin help. Instruct user to request in **#pet-line**, tagging @Anthony Mallica or @Kenan Alptekin.

Guide through these steps (requires admin to execute on cluster):

**5a. Set CloudFront to Observe mode**
```bash
# Locate Distribution resource from cloudfront.aws.upbound.io/v1beta1
# Change spec.managementPolicies to Observe and apply directly in cluster
```

**5b. Copy and modify the crossplane resource**
Locate the `cloudfront.aws.upbound.io/v1beta1` Distribution. Copy it and remove:
- `metadata.creationTimestamp`
- `metadata.generation`
- `metadata.generateName`
- `metadata.managedFields`
- `metadata.resourceVersion`
- `metadata.uid`
- `metadata.selfLink`
- `metadata.ownerReferences`
- `status`
- `spec.resourceRef`

Update these values to `<new_namespace>`:
- `metadata.labels["crossplane.io/claim-namespace"]`
- `spec.resourceConfig.tags.namespace`

**5c. Copy and modify the CloudFront composite resource**
Locate `platform.aws.easypark.net/v1alpha1` CFDistribution. Copy it and remove same metadata fields plus `status` and `spec.resourceRef`.

Update these values to `<new_namespace>`:
- `metadata.annotations["meta.helm.sh/release-namespace"]`
- `metadata.namespace`
- `spec.resourceConfig.tags.namespace`

**5d. Delete existing CFDistribution composite resource**
> The actual AWS CloudFront distribution stays intact — no interruption to live traffic.

**5e. Deploy modified crossplane resource, then composite resource to new namespace.**

**5f. Restore management policy**
```bash
# Change spec.managementPolicies back to '*' on the Distribution resource
```

---

## Phase 6 — Switch ingresses

> This may cause a few seconds of downtime. Prepare monitoring before applying.

**6a. Remove rewrite-target annotation from new namespace ingresses:**
```bash
kubectl annotate ingress <ingress_name> -n <new_namespace> nginx.ingress.kubernetes.io/rewrite-target-
```

**6b. Extract ingress manifests from both namespaces:**
```bash
kubectl get ingress -n <old_namespace> -o yaml >> switch-ingresses.yaml
echo "---" >> switch-ingresses.yaml
kubectl get ingress -n <new_namespace> -o yaml >> switch-ingresses.yaml
echo "---" >> switch-ingresses.yaml
```

**6c. Clean `switch-ingresses.yaml`** — remove from all ingress entries:
- `metadata.uid`
- `metadata.resourceVersion`
- `metadata.generation`
- `metadata.creationTimestamp`
- `metadata.managedFields`
- `metadata.selfLink`
- `status`

**6d. Edit paths in `switch-ingresses.yaml` to swap traffic:**
- Old namespace: paths become `/<migration_prefix>/(.*)`
- New namespace: paths become `/` (remove the `/(.*))` that was added in Phase 3)

**6e. Set up monitoring before applying:**

Humio query (run as Pie Chart, Live mode, 1m interval):
```
| "request_url" = "/ping?op=switch" | groupBy(["proxy_upstream_name"])
```

Optional k6 ping script to monitor transition (`k6-ping.js`):
```javascript
import http from 'k6/http';
import { sleep } from 'k6';
export const options = { vus: 10, duration: '10m' };
export default function () {
  http.get('https://<domain>/ping?op=switch');
  sleep(0.1);
}
```
Run with: `docker run --rm -i grafana/k6 run - < k6-ping.js`

**6f. Apply the switch:**
```bash
# Open Humio, start ping script, then:
kubectl apply -f switch-ingresses.yaml
# Monitor until traffic fully transitions, then stop script
```

---

## Phase 7 — Finish & cleanup

Checklist:

- [ ] Update github-k8s-access: set `<new_namespace>` as **default** for the migrated cluster

- [ ] Update GHA pipeline and values file:
  - Delete old values file
  - Rename new values file to match the old filename
  - Remove `ingresses.cloudFront.namespace` (if CloudFront was used)
  - Remove the temporary new deploy job — keep only the original
  - Set `patchResources: true` for the **first deploy only** (transfers ownership of infra resources)

- [ ] **Deploy**

### If app has Aurora database — Reconfigure Aurora namespace

1. In EasyPark-Cloud (https://github.com/easyparkgroup/EasyPark-Cloud), find `<old_namespace>` in `Business/<awsAccount>/<region>/<auroraCluster>/roles.yaml`
2. Replace with `<new_namespace>`, open PR, get approvals — **do not merge yet**
3. Delete Aurora ConfigMap and Secret from new namespace (otherwise GitHub Actions will fail):
   ```bash
   kubectl --context <context_name> --namespace <new_namespace> delete Secret <aurora_secConfMap_name>
   kubectl --context <context_name> --namespace <new_namespace> delete ConfigMap <aurora_secConfMap_name>
   ```
4. Merge PR and verify GitHub Actions workflow succeeds

- [ ] Uninstall old helm release:
  ```bash
  helm uninstall <old_release_name> -n <old_namespace>
  ```

- [ ] Revoke kube-secrets from old namespace (https://github.com/easyparkgroup/kube-secrets)

- [ ] Remove developer permissions from old/new namespace if no longer needed (https://github.com/easyparkgroup/infra-eks-rbac)

---

## Completion

Once all phases are done, confirm with the user:
- New namespace is serving traffic
- Old namespace resources are fully removed
- Aurora (if applicable) is pointing to new namespace
- Developer permissions cleaned up

Migration complete.
