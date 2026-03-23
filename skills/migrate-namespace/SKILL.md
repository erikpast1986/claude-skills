---
name: migrate-namespace
version: 1.3.0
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

> **PR Rule:** Every change to a GitHub repository during this workflow must be made via a Pull Request. Never commit directly to the default branch. Always wait for PR approval before merging and proceeding to the next step.

---

## Step 0 — Collect required information

Ask each question **one at a time**. Wait for the user's answer before asking the next. Do not proceed to Phase 1 until all questions are answered.

1. "What is your Kubernetes context name? (run `kubectl config get-contexts` if unsure)"
2. "What is the **current (old) namespace** the service is running in?"
3. "What is the **target (new) namespace** you are migrating to?"
4. "What is the **service name** being migrated?"
5. "What is the **Helm release name** in the old namespace?"
6. "Does the app have **CloudFront** enabled? (yes/no)"
7. "Does the app have an **IAM role** defined in its values file? (yes/no)"
8. "Does the app have an **Aurora database**? (yes/no)"

Once all answers are collected, show a summary and ask the user to confirm before proceeding:

```
Summary:
  Kubernetes context : <context_name>
  Old namespace      : <old_namespace>
  New namespace      : <new_namespace>
  Service            : <service_name>
  Helm release       : <old_release_name>
  CloudFront         : <yes/no>
  IAM role           : <yes/no>
  Aurora database    : <yes/no>
```

**"Does this look correct? (yes/no)"** — do not proceed until confirmed.

---

## Phase 1 — Environment & Account Verification

Before doing anything, confirm the exact environment and AWS account this migration is being performed against. Run the following and show the output to the user for explicit confirmation:

```bash
# Active kubectl context and cluster info
kubectl config current-context
kubectl config get-contexts <context_name>

# AWS account and identity
aws sts get-caller-identity

# AWS region
aws configure get region
```

Present a summary to the user in this format:
```
Environment summary:
  Kubernetes context : <context_name>
  Cluster            : <cluster from context>
  AWS account ID     : <from sts get-caller-identity>
  AWS account alias  : <from sts get-caller-identity>
  IAM role/user      : <from sts get-caller-identity>
  AWS region         : <region>
  Migrating          : <service_name>
  From namespace     : <old_namespace>
  To namespace       : <new_namespace>
```

**Ask the user to confirm this is correct before proceeding.** Do not continue until confirmed.

---

## Phase 1b — Prerequisites & Permissions

Verify and guide through:

```bash
# Verify kubectl access
kubectl config get-contexts
kubectl --context <context_name> get namespaces
```

Checklist:
- [ ] kubectl installed and context available
- [ ] **PR:** Add developer permissions to clusters — open PR in infra-eks-rbac (https://github.com/easyparkgroup/infra-eks-rbac/blob/main/values.yaml), get approvals, merge
- [ ] **PR:** Add K8S namespace permissions in `team-<name>.yaml` in infra-teleport under `kubernetes_groups:` (https://github.com/easyparkgroup/infra-teleport/tree/main/user-roles), get approvals, merge

---

## Phase 2 — Preparations

### Check if target namespace already exists

```bash
kubectl --context <context_name> get namespace <new_namespace>
```

- **`Active`** — namespace already exists, skip the creation step below
- **`NotFound`** — namespace does not exist, follow the creation step below

Checklist:
- [ ] **PR (if namespace does not exist):** Create new namespace — open PR in infra-k8s-namespaces (https://github.com/easyparkgroup/infra-k8s-namespaces — README explains how), get approvals, merge. Then verify:
  ```bash
  kubectl --context <context_name> get namespace <new_namespace>
  ```
- [ ] **PR:** Grant repo deploy access to new namespace — open PR in github-k8s-access (https://github.com/easyparkgroup/github-k8s-access) with **old namespace set as default**, get approvals, merge
- [ ] Helm values file copied (create a copy of the env values file being migrated — this will be part of the service repo PR in Phase 4)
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
- **PR:** Copy secrets to new namespace via PR in kube-secrets repo following https://github.com/easyparkgroup/kube-secrets — get approvals, merge
- Do **not** delete from old namespace yet
- Do **not** add Aurora ConfigMaps/Secrets to kube-secrets

### If app has IAM role

- **PR:** In the service repo, add the new namespace service account access to the **old** values file — open PR, get approvals, merge, then deploy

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

These values file changes are part of the Phase 4 PR.

---

## Phase 4 — Deploy to new namespace

**PR:** In the service repo, open a PR that includes:
- The new copied values file with temporary ingress configuration (from Phase 3)
- A new GHA deploy job targeting the new namespace, identical to the existing deploy job with these additions:

```yaml
k8sContext: github-actions-<new_namespace>
deployInfraResources: false   # required for new job
patchResources: false         # required for BOTH old and new deploy jobs
```

> **IMPORTANT:** `patchResources` must be `false` for **both** jobs during migration.

Get approvals, merge PR, then deploy.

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

- [ ] **PR:** Update github-k8s-access — set `<new_namespace>` as **default** for the migrated cluster, get approvals, merge

- [ ] **PR:** In the service repo, open a PR that includes:
  - Delete old values file, rename new values file to match the old filename
  - Remove `ingresses.cloudFront.namespace` (if CloudFront was used)
  - Remove the temporary new deploy job — keep only the original
  - Set `patchResources: true` for the **first deploy only** (transfers ownership of infra resources)

  Get approvals, merge, then deploy.

### If app has Aurora database — Reconfigure Aurora namespace

1. **PR:** In EasyPark-Cloud (https://github.com/easyparkgroup/EasyPark-Cloud), find `<old_namespace>` in `Business/<awsAccount>/<region>/<auroraCluster>/roles.yaml`, replace with `<new_namespace>` — open PR, get approvals — **do not merge yet**
2. Delete Aurora ConfigMap and Secret from new namespace (otherwise GitHub Actions will fail):
   ```bash
   kubectl --context <context_name> --namespace <new_namespace> delete Secret <aurora_secConfMap_name>
   kubectl --context <context_name> --namespace <new_namespace> delete ConfigMap <aurora_secConfMap_name>
   ```
3. Merge PR and verify GitHub Actions workflow succeeds

- [ ] **PR:** Revoke kube-secrets from old namespace via PR in kube-secrets repo (https://github.com/easyparkgroup/kube-secrets), get approvals, merge

- [ ] Uninstall old helm release:
  ```bash
  helm uninstall <old_release_name> -n <old_namespace>
  ```

- [ ] **PR:** Remove developer permissions from old/new namespace if no longer needed — open PR in infra-eks-rbac (https://github.com/easyparkgroup/infra-eks-rbac), get approvals, merge

---

## Completion

Once all phases are done, confirm with the user:
- New namespace is serving traffic
- Old namespace resources are fully removed
- Aurora (if applicable) is pointing to new namespace
- Developer permissions cleaned up

Migration complete.
