<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.19.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.19.1** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): an expression is put straight into a run: script in the cache-meta step: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Pass runner.os through an env var, or use $RUNNER_OS.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

The cache-meta step writes ACTION_REF (from github.action_ref) to $GITHUB_OUTPUT without first running printf '%s' | tr -d '\n\r' on it: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the env var ACTION_REF (from github.action_ref) is expanded without quotes inside a command substitution, and the substitution itself is also unquoted: `make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Quote both: COMMIT="$(printf '%s' "$ACTION_REF" | cut -c1-7)".

Locations:

- `action.yaml:30`

### script-injection (severity: high)

Rule (a): an expression is put straight into a run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass it through an env var instead.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

The step writes steps.cache-meta.outputs.path to $GITHUB_PATH without first running printf '%s' | tr -d '\n\r' on it: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

cache-meta step: uses $RUNNER_OS instead of the runner.os expression, and strips newlines from the OS and ACTION_REF before writing the key to GITHUB_OUTPUT. The cache key is still built from the ref, as upstream does. Make step: COMMIT now comes from the upstream_commit literal (ACTION_COMMIT, e463fe1…), quoted, using printf and cut -c1-7. On the mirror, the action ref is not an upstream commit. PATH step: steps.cache-meta.outputs.path now goes through env (CACHE_PATH), and newlines are stripped before it is written to GITHUB_PATH.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the cache-meta step of action.yaml, $HOME is now passed through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_OUTPUT as the path output.

