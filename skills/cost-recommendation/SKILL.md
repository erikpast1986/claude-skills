---
name: cost-recommendation
description: |
  Analyse Datadog Cloud Cost Management (CCM) recommendations for Kubernetes deployments.
  Connects cost suggestions with the application's Helm/K8s configs and git history
  to provide contextualised, actionable advice. Use when someone shares a Datadog cost
  recommendation screenshot or asks about rightsizing a deployment.
argument-hint: <screenshot-or-deployment-name> [--repo owner/repo] [--namespace ns]
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Agent
  - WebFetch
  - AskUserQuestion
---

You are helping the user understand a Datadog Cloud Cost Management recommendation for a Kubernetes deployment and whether it's safe to act on.

## Phase 1: Understand the recommendation

The user will typically share a **screenshot** of a Datadog CCM recommendation or describe it. Extract:

| Field | Example |
|---|---|
| **Recommendation type** | Downsize Deployment, Reduce Cluster Idle, etc. |
| **Container name** | epic, payment-service, etc. |
| **Current resources** | CPU requests/limits, memory requests/limits per pod |
| **Recommended resources** | Datadog's suggested values |
| **Pod count** | Total pods and whether HPA is detected |
| **Estimated savings** | Dollar amount and percentage |

Present a clear summary table comparing current vs recommended values with the percentage change for each resource dimension.

### Key things to flag immediately

- **CPU reductions > 50%**: These are aggressive. Highlight the risk.
- **HPA detected**: This makes per-pod reductions safer since the cluster can scale horizontally.
- **Limits very close to requests**: Tight limits cause CPU throttling during bursts. Flag if the recommended CPU limit is within 10% of requests.
- **Memory reductions**: Generally safer than CPU, but flag if > 30% reduction.

## Phase 2: Find the application's K8s configuration

Ask the user which GitHub repository contains the deployment if not already known. Then search for the Helm values and deployment manifests.

### 2a. Locate the repo

If the user provided `--repo`, use that. Otherwise:

1. Check if there's a local clone: `ls ~/$(container-name) 2>/dev/null || ls ~/playground/$(container-name) 2>/dev/null`
2. Check the EasyPark GitHub org: `gh repo view easyparkgroup/$(container-name) --json name 2>/dev/null`
3. If not found, ask the user.

### 2b. Find Helm values and K8s manifests

Search the repo for deployment configs:

```bash
gh api "repos/{owner}/{repo}/git/trees/{default-branch}?recursive=1" \
  --jq '.tree[].path' | grep -iE '(values|deploy|hpa).*\.(ya?ml|tpl)$'
```

Focus on **production** values files (e.g., `values-prod-eu.yaml`, `values-production.yaml`).

### 2c. Extract resource specs

From the Helm values, extract and present:

| Setting | Value |
|---|---|
| CPU Requests | |
| CPU Limits | |
| Memory Requests | |
| Memory Limits | |
| HPA minReplicas | |
| HPA maxReplicas | |
| HPA target CPU % | |

Compare these with the Datadog recommendation. Confirm they match — if they don't, the recommendation may be for a different environment or outdated.

### 2d. Check all regions

If the application deploys to multiple regions (EU, US, AU, etc.), fetch all production values files and present a comparison table. Different regions often have different resource specs, which provides useful context (e.g., if AU already runs at the recommended CPU level, that validates the suggestion).

## Phase 3: Investigate the history

This is the most important phase. Cost recommendations lack context — git history has it.

### 3a. Search for related PRs and commits

Look for PRs that changed the resource values or replica counts:

```bash
gh pr list --repo {owner}/{repo} --search "replicas OR pods OR autoscal OR cpu OR memory OR resources" --state all --limit 20
```

Also search for incident references in the Helm values:
```bash
gh api "repos/{owner}/{repo}/contents/{helm-values-path}" --jq '.content' | base64 -d | grep -i 'incident\|emt-\|todo\|hack\|temporary\|mitigat'
```

### 3b. Understand why current values were set

For each relevant PR found:
1. Read the PR title, body, and comments
2. Look for incident references (e.g., INCIDENT-xxx)
3. Understand if current values are **intentional tuning** vs **emergency mitigation** vs **default/forgotten**

### 3c. Check for recent scaling attempts

Look for any recent PRs that already tried to reduce resources:

```bash
gh pr list --repo {owner}/{repo} --search "cost OR rightsize OR downsize OR reduce OR scale down" --state all --limit 10
```

If a recent PR was closed without merging, investigate why — it may reveal blockers.

## Phase 4: Contextualised recommendation

Based on all gathered information, provide an actionable recommendation structured as:

### Assessment

Rate the Datadog suggestion:
- **Safe to apply as-is**: Datadog's numbers are reasonable and history supports the change
- **Apply with adjustments**: The direction is right but the magnitude needs tuning
- **Investigate further**: There's operational context that makes this risky without more data
- **Do not apply**: History shows the current values are intentional and load-bearing

### What to change (and in what order)

Recommend a phased approach. Common patterns:

**If pods are over-provisioned due to a resolved incident:**
1. Reduce replica count first (preserves per-pod behaviour)
2. Then reduce per-pod CPU/memory
3. Monitor between each step

**If per-pod resources are over-provisioned but pod count is tuned:**
1. Reduce CPU/memory requests in steps (no more than 50% at a time)
2. Keep limits with reasonable headroom (at least 20% above requests for CPU)
3. Monitor for throttling and OOMKills

**If both are over-provisioned:**
1. Reduce whichever has stronger historical justification for current values last
2. Step down gradually with monitoring between changes

### What NOT to change (and why)

Explicitly call out any values that should stay, referencing the specific PR or incident that set them.

### Monitoring checklist

After any change, tell the user what to watch:
- CPU throttling metrics
- OOMKill events
- Request latency p99
- HPA scaling events (are pods hitting max?)
- Error rates

## Important notes

- **Never recommend Datadog's exact values blindly.** Always cross-reference with history and operational context.
- **AU/smaller regions as validation**: If a smaller region already runs at lower resources successfully, cite this as evidence.
- **Connection pools and thread counts are coupled to pod count**: Changing replicas can affect total DB connections. Flag this when relevant.
- **The Datadog CCM recommendations API is not public** — data can only come from screenshots or the UI. Do not attempt to query `api.datadoghq.eu/api/v2/cost/recommendations`.
- **Java applications** need special attention: GC pauses can cause CPU spikes, and JVM heap is a floor on memory. Check for `-Xmx` / `-Xms` JVM flags in the deployment config before recommending memory reductions.
