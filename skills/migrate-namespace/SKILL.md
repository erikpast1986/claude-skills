---
name: migrate-namespace
version: 1.5.0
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

## Invocation Modes

This skill supports three ways to invoke it:

- `/migrate-namespace` — Start a new migration, or resume an in-progress one
- `/migrate-namespace phase-N` — Jump directly to a specific phase (e.g. `phase-4`, `phase-1b`)
- `/migrate-namespace list` — Show all in-progress migrations and their current phase

Handle each mode as described in **Step 0** below.

---

## State Management

Migration state is persisted to:
```
~/.gstack/migrate-namespace/{context}-{service}-{old-ns}-to-{new-ns}.json
```

State file schema:
```json
{
  "context": "",
  "old_namespace": "",
  "new_namespace": "",
  "service_name": "",
  "helm_release": "",
  "cloudfront": false,
  "iam_role": false,
  "aurora": false,
  "migration_prefix": "",
  "phases_complete": [],
  "created_at": "",
  "updated_at": ""
}
```

`phases_complete` is an array of completed phase labels: `["1", "1b", "2", "3", "4", "5", "6", "7"]`.

**Save state** after Step 0 confirmation and after each phase completes. **Load state** at the start of each phase when jumping in directly.

Helper commands:
```bash
# Save state
mkdir -p ~/.gstack/migrate-namespace
echo '<json>' > ~/.gstack/migrate-namespace/<filename>.json

# Load state
cat ~/.gstack/migrate-namespace/<filename>.json

# List all migrations
ls -lt ~/.gstack/migrate-namespace/*.json 2>/dev/null && \
  for f in ~/.gstack/migrate-namespace/*.json; do
    echo "--- $f"
    cat "$f" | python3 -c "import sys,json; d=json.load(sys.stdin); print(f\"  {d['service_name']}: {d['old_namespace']} → {d['new_namespace']} | done: {d['phases_complete']}\")"
  done
```

---

## Step 0 — Startup & State

### If invoked as `/migrate-namespace list`

Run the list command above. Show each migration with its service name, namespaces, and completed phases. Done — do not proceed further.

### If invoked as `/migrate-namespace phase-N`

1. Run the list command above to find existing state files.
2. If multiple state files exist, ask the user which migration to use (show service names and namespaces).
3. If exactly one state file exists, load it automatically and confirm: "Loaded migration: `{service}` (`{old_ns}` → `{new_ns}`). Jumping to Phase N."
4. If no state files exist, tell the user: "No saved migration found. Run `/migrate-namespace` to start one first." Stop.
5. Load the state and jump to the requested phase. Skip the confirmation summary — the user already knows what they're doing.

### If invoked as `/migrate-namespace` (default)

Check for existing state files:
```bash
ls ~/.gstack/migrate-namespace/*.json 2>/dev/null | wc -l
```

**If in-progress migrations exist:** List them (service name, namespaces, phases complete) and ask:
- "Resume one of the above migrations"
- "Start a new migration"

If resuming: load the chosen state file, show the summary, and continue from the **first incomplete phase**.

**If no migrations exist:** Proceed to collect required information below.

---

### Collect required information (new migrations only)

Ask each question **one at a time**. Wait for the user's answer before asking the next.

1. "What is your Kubernetes context name? (run `kubectl config get-contexts` if unsure)"
2. "What is the **current (old) namespace** the service is running in?"
3. "What is the **target (new) namespace** you are migrating to?"
4. "What is the **service name** being migrated?"
5. "What is the **Helm release name** in the old namespace?"
6. "Does the app have **CloudFront** enabled? (yes/no)"
7. "Does the app have an **IAM role** defined in its values file? (yes/no)"
8. "Does the app have an **Aurora database**? (yes/no)"

Once all answers are collected, show a summary and ask the user to confirm:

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

**On confirmation:** save state to `~/.gstack/migrate-namespace/{context}-{service}-{old-ns}-to-{new-ns}.json` with `phases_complete: []` and `created_at` set to now.

---

## Phase 1 — Environment & Account Verification

**Load state** if jumping in directly (run: `cat ~/.gstack/migrate-namespace/<file>.json`).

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

**On completion:** add `"1"` to `phases_complete` in the state file and update `updated_at`.

---

## Phase 1b — Prerequisites & Permissions

**Load state** if jumping in directly.

Verify and guide through:

```bash
# Verify kubectl access
kubectl config get-contexts
kubectl --context <context_name> get namespaces

# Verify Helm v3.x is available
helm version --short
# Must be v3.x or higher
```

Checklist:
- [ ] kubectl installed and context available
- [ ] Helm v3.x installed
- [ ] **PR:** Add developer permissions to clusters — open PR in infra-eks-rbac (https://github.com/easyparkgroup/infra-eks-rbac/blob/main/values.yaml), get approvals, merge
- [ ] **PR:** Add K8S namespace permissions in `team-<name>.yaml` in infra-teleport under `kubernetes_groups:` (https://github.com/easyparkgroup/infra-teleport/tree/main/user-roles), get approvals, merge

**On completion:** add `"1b"` to `phases_complete` in the state file and update `updated_at`.

---

## Phase 2 — Preparations

**Load state** if jumping in directly.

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
- [ ] Sealed secrets resealed for new namespace:
  ```bash
  # For each sealed secret in the service repo, reseal targeting the new namespace:
  kubeseal --scope namespace-wide \
    --namespace <new_namespace> \
    < secret-plain.yaml > secret-sealed.yaml
  # Commit the updated sealed secret files as part of the service repo PR in Phase 4
  ```

### If app has Aurora database — Copy Aurora Secrets & ConfigMaps

Guide the user to find `<aurora_secConfMap_name>` in `deployment.yaml` under `configMapRef` (names always start with `db-`).

```bash
kubectl --context <context_name> --namespace <old_namespace> \
  get Secret <aurora_secConfMap_name> \
  -o json | jq 'del(.metadata | keys[] | select(. != "name")) | del(.status)' \
  > secrets.yaml

kubectl --context <context_name> --namespace <old_namespace> \
  get ConfigMap <aurora_secConfMap_name> \
  -o json | jq 'del(.metadata | keys[] | select(. != "name")) | del(.status)' \
  > configmap.yaml
```

Verify both files contain only `metadata.name` before applying.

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

**On completion:** add `"2"` to `phases_complete` in the state file and update `updated_at`.

---

## Phase 3 — Configure temporary ingresses in new values file

**Load state** if jumping in directly.

In the new (copied) values file, modify all ingress paths to use a migration prefix:

- Choose a `<migration_prefix>` that does **not** conflict with any existing app path. List existing paths first:
  ```bash
  kubectl --context <context_name> get ingress -n <old_namespace> \
    -o jsonpath='{range .items[*]}{range .spec.rules[*]}{range .http.paths[*]}{.path}{"\n"}{end}{end}{end}'
  # Pick a prefix not in this list, e.g. /migration-<service_name>
  ```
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

**On completion:** save the chosen `migration_prefix` into the state file, add `"3"` to `phases_complete`, and update `updated_at`.

---

## Phase 4 — Deploy to new namespace

**Load state** if jumping in directly.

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

Confirm both namespaces are running before proceeding:
```bash
kubectl --context <context_name> get pods -n <new_namespace>
# All pods must be Running/Ready
```

Validate the service responds via the temporary prefix path:
```bash
curl -f https://<domain>/<migration_prefix>/ping
# Expect HTTP 200. Do not proceed until this passes.
```

**On completion:** add `"4"` to `phases_complete` in the state file and update `updated_at`.

---

## Phase 5 — Move infra resources to new namespace

**Load state** if jumping in directly.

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
Locate the `cloudfront.aws.upbound.io/v1beta1` Distribution and export it:
```bash
kubectl get distribution.cloudfront.aws.upbound.io \
  -n <old_namespace> -o json \
  | jq 'del(.metadata.creationTimestamp, .metadata.generation, .metadata.generateName,
             .metadata.managedFields, .metadata.resourceVersion, .metadata.uid,
             .metadata.selfLink, .metadata.ownerReferences, .status, .spec.resourceRef)
        | .metadata.labels["crossplane.io/claim-namespace"] = "<new_namespace>"
        | .spec.resourceConfig.tags.namespace = "<new_namespace>"' \
  > cf-distribution.yaml
```

**5c. Copy and modify the CloudFront composite resource**
Locate `platform.aws.easypark.net/v1alpha1` CFDistribution and export it:
```bash
kubectl get cfdistribution.platform.aws.easypark.net \
  -n <old_namespace> -o json \
  | jq 'del(.metadata.creationTimestamp, .metadata.generation, .metadata.generateName,
             .metadata.managedFields, .metadata.resourceVersion, .metadata.uid,
             .metadata.selfLink, .metadata.ownerReferences, .status, .spec.resourceRef)
        | .metadata.annotations["meta.helm.sh/release-namespace"] = "<new_namespace>"
        | .metadata.namespace = "<new_namespace>"
        | .spec.resourceConfig.tags.namespace = "<new_namespace>"' \
  > cf-composite.yaml
```

**5d. Delete existing CFDistribution composite resource**
> The actual AWS CloudFront distribution stays intact — no interruption to live traffic.

**5e. Deploy modified crossplane resource, then composite resource to new namespace.**

**5f. Restore management policy**
```bash
# Change spec.managementPolicies back to '*' on the Distribution resource
```

**5g. Validate CloudFront is healthy in new namespace**
```bash
# Confirm the CFDistribution composite resource is synced and ready
kubectl get cfdistribution.platform.aws.easypark.net -n <new_namespace>
# STATUS column must show: Synced=True, Ready=True
# Do not proceed to Phase 6 until this passes
```

**On completion:** add `"5"` to `phases_complete` in the state file and update `updated_at`.

---

## Phase 6 — Switch ingresses

**Load state** if jumping in directly.

> This may cause a few seconds of downtime. Prepare monitoring before applying.

**6a. Remove rewrite-target annotation from new namespace ingresses:**
```bash
kubectl annotate ingress <ingress_name> -n <new_namespace> nginx.ingress.kubernetes.io/rewrite-target-
```

**6b. Extract and clean ingress manifests from both namespaces:**
```bash
kubectl get ingress -n <old_namespace> -o json \
  | jq '.items[] | del(.metadata.uid, .metadata.resourceVersion, .metadata.generation,
                        .metadata.creationTimestamp, .metadata.managedFields,
                        .metadata.selfLink, .status)' > switch-ingresses.yaml

kubectl get ingress -n <new_namespace> -o json \
  | jq '.items[] | del(.metadata.uid, .metadata.resourceVersion, .metadata.generation,
                        .metadata.creationTimestamp, .metadata.managedFields,
                        .metadata.selfLink, .status)' >> switch-ingresses.yaml
```

**6c. Edit paths in `switch-ingresses.yaml` to swap traffic:**
- Old namespace: paths become `/<migration_prefix>/(.*)`
- New namespace: paths become `/` (remove the prefix added in Phase 3)

**6d. Save a rollback copy and dry-run before applying:**
```bash
cp switch-ingresses.yaml switch-ingresses-rollback.yaml
kubectl apply -f switch-ingresses.yaml --dry-run=client
# Only proceed if output matches expectations (no unexpected resource changes)
```

**6e. Set up monitoring before applying:**

Humio query (run as Pie Chart, Live mode, 1m interval):
```
| "request_url" = "/ping?op=switch" | groupBy(["proxy_upstream_name"])
```

Optional k6 ping script (`k6-ping.js`):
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
kubectl apply -f switch-ingresses.yaml
```

**VALIDATE — traffic cutover complete:**
Watch the Humio pie chart. Transition is complete when:
- `proxy_upstream_name` shows **100% new namespace** upstream
- k6 reports **0 errors** throughout the transition window

Do not stop the k6 script or proceed until both conditions are met.

**6g. Rollback (if apply fails or traffic does not transition correctly):**
```bash
kubectl apply -f switch-ingresses-rollback.yaml
```

**On completion:** add `"6"` to `phases_complete` in the state file and update `updated_at`.

---

## Phase 7 — Finish & cleanup

**Load state** if jumping in directly.

- [ ] **PR:** Update github-k8s-access — set `<new_namespace>` as **default** for the migrated cluster, get approvals, merge

- [ ] **PR:** In the service repo, open a PR that includes:
  - Delete old values file, rename new values file to match the old filename
  - Remove `ingresses.cloudFront.namespace` (if CloudFront was used)
  - Remove the temporary new deploy job — keep only the original
  - Set `patchResources: true` for the **first deploy only** (transfers ownership of infra resources)

  Get approvals, merge, then deploy.

  After the first deploy succeeds, verify infra resources are now owned by the new namespace:
  ```bash
  kubectl get managed -n <new_namespace>
  # Confirm resources list the new namespace in their labels
  ```

  Then immediately remove `patchResources: true` (or set back to `false`) and deploy again to restore stable state.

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

- [ ] Verify no old resources remain:
  ```bash
  kubectl get all -n <old_namespace>
  # Output should show no resources belonging to <service_name>
  ```

- [ ] **PR:** Remove developer namespace permissions — open PR in infra-teleport (https://github.com/easyparkgroup/infra-teleport/tree/main/user-roles), removing `<old_namespace>` from `kubernetes_groups:` in `team-<name>.yaml`, get approvals, merge

**On completion:** add `"7"` to `phases_complete` in the state file and update `updated_at`. Then delete the state file:
```bash
rm ~/.gstack/migrate-namespace/<state-file>.json
```

---

## Completion

Once all phases are done, confirm with the user:
- New namespace is serving traffic
- Old namespace resources are fully removed
- Aurora (if applicable) is pointing to new namespace
- Developer permissions cleaned up

Migration complete.
