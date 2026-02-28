---
name: queue-enterprise-pip-pkg
description: >
  Publishes a new version of the litellm-enterprise pip package.
  Looks up the current version, suggests the next version, confirms
  with the user, then triggers the publish_enterprise.yml workflow.
license: MIT
compatibility: Requires gh (GitHub CLI) authenticated against BerriAI/litellm.
metadata:
  author: ishaan-jaff
  version: "1.0"
allowed-tools: Bash(gh:*) Bash(git:*)
---

# Queue Enterprise Pip Package

Trigger the litellm-enterprise PyPI publish workflow.

## Inputs

- **bump** (optional): `patch`, `minor`, or `major`. Defaults to `patch`.

## Instructions

### 1. Get the current published version

```bash
gh api repos/BerriAI/litellm/contents/enterprise/pyproject.toml \
  | python3 -c "import json,sys,base64,re; c=base64.b64decode(json.load(sys.stdin)['content']).decode(); print(re.search(r'^version = \"(.+?)\"', c, re.M).group(1))"
```

### 2. Suggest the next version

Parse the current version and increment based on bump type (default `patch`):

- `0.1.33` + patch → `0.1.34`
- `0.1.33` + minor → `0.2.0`
- `0.1.33` + major → `1.0.0`

### 3. Confirm with the user

**Always stop and confirm before triggering.** Present a summary and wait for explicit approval:

```
About to publish litellm-enterprise to PyPI:

  Workflow:   publish_enterprise.yml
  Bump type:  patch
  Current:    0.1.33
  New:        0.1.34

Confirm? (yes / specify a different bump type)
```

Do not proceed until the user confirms.

### 4. Trigger the workflow

```bash
gh workflow run publish_enterprise.yml \
  --repo BerriAI/litellm \
  --ref main \
  --field bump=<bump_type>
```

### 5. Verify it queued

```bash
gh run list --workflow publish_enterprise.yml --repo BerriAI/litellm --limit 3
```

Confirm the new run shows `queued` status.

## Output format

```
Queued litellm-enterprise publish:

  Run ID:      <run_id>
  Bump type:   patch
  Current:     0.1.33
  New:         0.1.34

Monitor: https://github.com/BerriAI/litellm/actions/runs/<run_id>
```

## Rules

- **Always confirm with the user before triggering** — never auto-trigger without explicit approval.
- **Default bump type is `patch`** unless the user specifies otherwise.
- If the workflow trigger produces no output, verify it queued with `gh run list` before reporting success.
