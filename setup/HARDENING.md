<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.19.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.19.0** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression `${{ runner.os }}` is placed directly inside a run: script in step 'cache-meta': `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Pass it in through env (for example use $RUNNER_OS) instead.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

Step 'cache-meta' writes ACTION_REF (from github.action_ref) to $GITHUB_OUTPUT without stripping newlines first: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Run `printf '%s' "$ACTION_REF" | tr -d '\n\r'` before the write.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the env var ACTION_REF (from github.action_ref) is expanded without quotes in the build step: `run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. It should be quoted as "$ACTION_REF".

Locations:

- `action.yaml:31`

### script-injection (severity: high)

Rule (a): the expression `${{ steps.cache-meta.outputs.path }}` is placed directly inside a run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

The step output `steps.cache-meta.outputs.path` is written to $GITHUB_PATH without stripping newlines first: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass it through env and run `printf '%s' ... | tr -d '\n\r'` before the write.

Locations:

- `action.yaml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

action.yaml: the cache-meta step now uses $RUNNER_OS instead of an inline runner.os expression, and strips newlines from the OS and ACTION_REF before writing them to GITHUB_OUTPUT. The build step now stamps COMMIT from the upstream commit (44a71fc…, cut to 7 characters, quoted), because the action ref is the mirror's ref. The PATH step gets the cache path through env (CACHE_PATH) and strips newlines before writing it to GITHUB_PATH. Nothing was run to test this.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the cache-meta step of action.yaml, $HOME now passes through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_OUTPUT as path=${safe_home}/atlas-action. The output value is unchanged unless HOME contains a newline or carriage return.

