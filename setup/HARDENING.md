<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.19.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.19.4** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the cache-meta step puts an expression straight into its run: script: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Pass runner.os through an env var instead, or use the built-in "$RUNNER_OS".

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

The cache-meta step writes ACTION_REF (from github.action_ref) to $GITHUB_OUTPUT without first running it through printf '%s' ... | tr -d '\n\r'. Line: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the make step expands the workflow-controlled env var ACTION_REF (github.action_ref) without quotes: `run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Quote it as "$ACTION_REF" and quote the command substitution too.

Locations:

- `action.yaml:30`

### script-injection (severity: high)

Rule (a): the PATH step puts an expression straight into its run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass the value in through an env var instead.

Locations:

- `action.yaml:37`

### github-env-injection (severity: high)

The PATH step writes steps.cache-meta.outputs.path to $GITHUB_PATH without first running it through printf '%s' ... | tr -d '\n\r'. Line: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

cache-meta step: replaced ${{ runner.os }} with the built-in $RUNNER_OS, and ACTION_REF and the OS are now cleaned with printf | tr -d '\n\r' before being written to GITHUB_OUTPUT. The cache key still uses action_ref, as upstream did. make step: COMMIT now comes from the upstream commit 166a26c (cut to 7 characters), not the mirror's action_ref, and the command substitution is quoted. PATH step: the expression now arrives through the ATLAS_BIN_PATH env var and is cleaned of newlines before being written to GITHUB_PATH.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yaml step 'cache-meta', HOME is now sanitized with tr -d '\n\r' into safe_home before the path output is written to GITHUB_OUTPUT.

