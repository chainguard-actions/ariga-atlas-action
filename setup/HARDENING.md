<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.19.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.19.3** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the step 'cache-meta' puts a GitHub expression straight into the run script: `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Any ${{ }} inside a run block counts, whatever context it reads from. Use "$RUNNER_OS" instead.

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

The step 'cache-meta' writes untrusted values to $GITHUB_OUTPUT without the `printf '%s' ... | tr -d '\n\r'` step. These are ACTION_REF (from github.action_ref) and runner.os on line 13, and the inherited $HOME on line 14. A newline in any of them could add extra output keys, and those outputs set the cache key and path.

Locations:

- `action.yaml:13`
- `action.yaml:14`

### script-injection (severity: high)

Rule (b): ACTION_REF holds github.action_ref but is expanded unquoted in `run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. It should be quoted: `COMMIT="$(printf '%s' "$ACTION_REF" | cut -c1-7)"`.

Locations:

- `action.yaml:30`

### script-injection (severity: high)

Rule (a): a step output is put straight into the run script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass it through an env: variable and quote it.

Locations:

- `action.yaml:37`

### github-env-injection (severity: high)

steps.cache-meta.outputs.path is written to $GITHUB_PATH without the `printf '%s' ... | tr -d '\n\r'` step: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. That output comes from $HOME, which is inherited from the calling workflow.

Locations:

- `action.yaml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

All the fixes are in hardened/action/action.yaml. I haven't run the action since making them.

- cache-meta step: runner.os now comes in through an env variable (RUNNER_OS_NAME) instead of being written straight into the script. The key and path values have newlines stripped before they go to $GITHUB_OUTPUT. They are built from runner.os, github.action_ref and $HOME.
- make install step: COMMIT is now taken from a fixed env value, ACTION_COMMIT, set to upstream's commit 348e15266d93bc1b06f1573c4c33d52fbec444cb, and the expansion is quoted. It used to come from ACTION_REF. That ref belongs to the mirror, so it would have stamped a short SHA or tag upstream never published. The cache key still uses ACTION_REF, as upstream does.
- PATH step: the steps.cache-meta.outputs.path value now comes in through an env variable (ATLAS_BIN_PATH). Newlines are stripped and it is quoted before being written to $GITHUB_PATH.

