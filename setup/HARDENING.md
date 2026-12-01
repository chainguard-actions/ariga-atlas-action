<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.18.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.18.5** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression `${{ runner.os }}` is placed directly inside the run: script in the cache-meta step: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Use the $RUNNER_OS env var instead.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

The cache-meta step writes ACTION_REF (from github.action_ref) to $GITHUB_OUTPUT without first running it through `printf '%s' ... | tr -d '\n\r'`: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yaml:13`

### script-injection (severity: high)

Rule (b): the env var ACTION_REF (from github.action_ref) is expanded without quotes inside a command substitution: `run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Quote it as "$ACTION_REF".

Locations:

- `action.yaml:31`

### script-injection (severity: high)

Rule (a): the expression `${{ steps.cache-meta.outputs.path }}` is placed directly inside the run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass it through an env: variable instead.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

The step writes steps.cache-meta.outputs.path to $GITHUB_PATH without first running it through `printf '%s' ... | tr -d '\n\r'`: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

Fixed all five findings in action.yaml. In the cache-meta step, the inline ${{ runner.os }} is now $RUNNER_OS. That value and ACTION_REF both go through printf '%s' ... | tr -d '\n\r' before the key is written to GITHUB_OUTPUT. The install step used to take the commit from $ACTION_REF, which on this copy points at the mirror's ref, not upstream's. It now stamps the first 7 characters of the upstream commit, set in a new ACTION_COMMIT env entry (e1cf1eb098ea6d0764bc1365fe27c5c343213ad4), and the expansion is quoted. ACTION_REF stays in that step's env and still feeds the cache key, as upstream had it. In the PATH step, the cache path now comes in through an env var (CACHE_PATH) and has newlines stripped before it is written to GITHUB_PATH. Nothing was run to test these changes.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the cache-meta step, $HOME now has carriage returns and newlines stripped (safe_home) before the path is written to $GITHUB_OUTPUT. This matches how the ref and RUNNER_OS lines are already cleaned. The written path is unchanged when HOME contains no newline.

