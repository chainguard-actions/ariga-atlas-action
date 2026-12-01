<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.18.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.18.4** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression ${{ runner.os }} is placed directly inside a run: script in step 'cache-meta': `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Fix: read the existing $RUNNER_OS environment variable instead.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

Step 'cache-meta' writes ACTION_REF (from github.action_ref) and runner.os to $GITHUB_OUTPUT without first passing them through `printf '%s' ... | tr -d '\n\r'`: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the variable ACTION_REF (from github.action_ref) is expanded without quotes inside a command substitution: `run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Fix: quote it as "$ACTION_REF" and quote the whole substitution.

Locations:

- `action.yaml:31`

### script-injection (severity: high)

Rule (a): the expression ${{ steps.cache-meta.outputs.path }} is placed directly inside a run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Fix: pass it in through an env: variable and quote that variable.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

A step output (steps.cache-meta.outputs.path) is written to $GITHUB_PATH without first passing it through `printf '%s' ... | tr -d '\n\r'`: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I fixed all five findings in action.yaml.

- **cache-meta step:** it now reads the built-in $RUNNER_OS variable instead of the inline runner.os expression. The OS, the ref and the path each have newlines stripped (printf | tr -d '\n\r') before they are written to GITHUB_OUTPUT.
- **make install step:** the commit is now stamped from a new ACTION_COMMIT env entry, set to upstream_commit 10d931f4e7e76ccc5488313e2ff659db29a5ff14. It is quoted and cut to 7 characters, so the version shows upstream's short SHA rather than one from the mirror. ACTION_REF is still in that step's env as before, and the cache key still uses it, as upstream does.
- **PATH step:** the cache path output now comes in through a BIN_PATH env variable, and newlines are stripped before it is written to GITHUB_PATH.

I haven't run the action after these edits, and no re-analysis pass has been done yet.

