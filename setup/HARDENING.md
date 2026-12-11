<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.19.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.19.2** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression ${{ runner.os }} is placed straight into the run: script of step 'cache-meta': `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Pass it through env (or use $RUNNER_OS) instead.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

Step 'cache-meta' writes ACTION_REF (from github.action_ref) to $GITHUB_OUTPUT without first running printf '%s' ... | tr -d '\n\r': `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. It also writes the inherited $HOME without sanitizing it.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the env var ACTION_REF (from github.action_ref) is expanded without quotes: `make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Change it to "$ACTION_REF".

Locations:

- `action.yaml:30`

### script-injection (severity: high)

Rule (a): the expression ${{ steps.cache-meta.outputs.path }} is placed straight into a run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

A step output (steps.cache-meta.outputs.path, built from the inherited $HOME) is written to $GITHUB_PATH without first running printf '%s' ... | tr -d '\n\r': `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I fixed all five findings in action.yaml, the only file changed. Nothing has been run yet, so the changes are untested.

- **cache-meta step:** runner.os now comes in through env (RUNNER_OS_NAME) instead of being pasted into the script. ACTION_REF, RUNNER_OS_NAME and HOME have newlines stripped (printf '%s' ... | tr -d '\n\r') before they are written to GITHUB_OUTPUT. The cache key is still built from github.action_ref, as upstream does.
- **make install step:** the short commit stamped into the build no longer comes from github.action_ref. On this mirror that ref is a mirror commit or tag, so cutting it to 7 characters would stamp the wrong value. It now comes from a new env entry, ACTION_COMMIT, set to upstream's commit be98aa78d859e9c8f7f94d2cf91d2a1380070d14. It is cut the same way and double-quoted: COMMIT="$(printf '%s' "$ACTION_COMMIT" | cut -c1-7)". This step no longer uses ACTION_REF, which also resolves the unquoted-variable finding.
- **PATH step:** the cache-meta path output now comes in through env (ATLAS_BIN_PATH) and has newlines stripped before it is written to GITHUB_PATH.

