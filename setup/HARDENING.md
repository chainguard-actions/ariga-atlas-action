<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.18.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.18.6** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the cache-meta step puts an expression straight into the run script: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Pass runner.os through env (or use $RUNNER_OS) and quote it.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

The cache-meta step writes ACTION_REF (from github.action_ref) to $GITHUB_OUTPUT without first running printf '%s' ... | tr -d '\n\r'.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the build step expands workflow-controlled env var ACTION_REF without quotes: `make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Use "$ACTION_REF".

Locations:

- `action.yaml:30`

### script-injection (severity: high)

Rule (a): the PATH step puts an expression straight into the run script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass the value through env and quote it.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

The PATH step writes steps.cache-meta.outputs.path to $GITHUB_PATH without first running printf '%s' ... | tr -d '\n\r'.

Locations:

- `action.yaml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

All five findings are fixed in action.yaml. I edited the file but did not run the action.
- **Cache key step:** `runner.os` is now passed in through `env:` as RUNNER_OS_NAME. The OS name, ACTION_REF and HOME each have newlines stripped (`printf '%s' ... | tr -d '\n\r'`) before being written to $GITHUB_OUTPUT. ACTION_REF still feeds the cache key, as before.
- **Build step:** this step no longer reads the action's ref. The ref here is the mirror's, not upstream's, so cutting its first 7 characters would stamp the wrong commit into the binary's version. It now uses a fixed value, ACTION_COMMIT=a79e6bfebea72872d605698a65041d0bdfd72a39 (upstream's v1.18.6 commit), cut to 7 characters. The command substitution and the variable are quoted.
- **PATH step:** `steps.cache-meta.outputs.path` is now passed in through `env:` as ATLAS_BIN_PATH, with newlines stripped before it is written to $GITHUB_PATH.

