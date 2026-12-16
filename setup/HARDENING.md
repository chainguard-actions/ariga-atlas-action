<!-- markdownlint-disable -->

# Hardening Report: ariga--atlas-action--setup/v1.19.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ariga--atlas-action--setup/v1.19.2** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression ${{ runner.os }} is placed directly inside a run: script in step 'cache-meta': `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"`. Pass it in through env instead and read it as "$RUNNER_OS".

Locations:

- `action.yaml:13`

### github-env-injection (severity: high)

Step 'cache-meta' writes ACTION_REF (from github.action_ref) and the inherited $HOME to $GITHUB_OUTPUT without first running printf '%s' ... | tr -d '\n\r': `echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"` and `echo "path=$HOME/atlas-action" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yaml:13`
- `action.yaml:14`

### script-injection (severity: high)

Rule (b): ACTION_REF (from github.action_ref) is expanded without quotes inside a command substitution: `run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)`. Quote it as "$ACTION_REF".

Locations:

- `action.yaml:31`

### script-injection (severity: high)

Rule (a): the expression ${{ steps.cache-meta.outputs.path }} is placed directly inside a run: script: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`. Pass it in through env and quote the expansion.

Locations:

- `action.yaml:38`

### github-env-injection (severity: high)

A step output (steps.cache-meta.outputs.path, built from the inherited $HOME) is written to $GITHUB_PATH without the printf '%s' ... | tr -d '\n\r' step: `echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"`.

Locations:

- `action.yaml:38`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup/action.yaml b/setup/action.yaml
index 317b5f1..19afc91 100644
--- a/setup/action.yaml
+++ b/setup/action.yaml
@@ -8,36 +8,43 @@ inputs:
 runs:
   using: "composite"
   steps:
     - id: cache-meta
       run: |
-        echo "key=${{ runner.os }}-atlas-action-$ACTION_REF" >> "$GITHUB_OUTPUT"
-        echo "path=$HOME/atlas-action" >> "$GITHUB_OUTPUT"
+        safe_os=$(printf '%s' "$RUNNER_OS_NAME" | tr -d '\n\r')
+        safe_ref=$(printf '%s' "$ACTION_REF" | tr -d '\n\r')
+        safe_home=$(printf '%s' "$HOME" | tr -d '\n\r')
+        echo "key=${safe_os}-atlas-action-${safe_ref}" >> "$GITHUB_OUTPUT"
+        echo "path=${safe_home}/atlas-action" >> "$GITHUB_OUTPUT"
       shell: bash
       env:
-        ACTION_REF: ${{ github.action_ref }}
     - uses: actions/cache@668228422ae6a00e4ad889ee87cd7109ec5666a7 # v5.0.4
+        RUNNER_OS_NAME: ${{ runner.os }}
+        ACTION_REF: ${{ 'v1.19.2' }}
       id: cache
       with:
         key: ${{ steps.cache-meta.outputs.key }}
         path: ${{ steps.cache-meta.outputs.path }}
     - if: ${{ steps.cache.outputs.cache-hit != 'true' }}
       uses: actions/setup-go@4b73464bb391d4059bd26b0524d20df3927bd417 # v6.3.0
       with:
         go-version-file: ${{ github.action_path }}/../go.mod
         cache: false
         token: ${{ inputs.token }}
     - if: ${{ steps.cache.outputs.cache-hit != 'true' }}
-      run: make -C .. install COMMIT=$(echo $ACTION_REF | cut -c1-7)
+      run: make -C .. install COMMIT="$(printf '%s' "$ACTION_COMMIT" | cut -c1-7)"
       shell: bash
       working-directory: ${{ github.action_path }}
       env:
-        ACTION_REF: ${{ github.action_ref }}
+        ACTION_COMMIT: be98aa78d859e9c8f7f94d2cf91d2a1380070d14
         GOBIN: ${{ steps.cache-meta.outputs.path }}
     - run: |
         # Add the binary path to the PATH
-        echo "${{ steps.cache-meta.outputs.path }}" >> "$GITHUB_PATH"
+        safe_path=$(printf '%s' "$ATLAS_BIN_PATH" | tr -d '\n\r')
+        echo "$safe_path" >> "$GITHUB_PATH"
         # This ENV tell the shimjs to use the local binary instead of downloading it
         echo "ATLAS_ACTION_LOCAL=1" >> "$GITHUB_ENV"
       shell: bash
+      env:
+        ATLAS_BIN_PATH: ${{ steps.cache-meta.outputs.path }}
     - run: atlas-action --version
       shell: bash

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

I fixed all the findings in action.yaml and put back the security changes from the previous harden. 1) cache-meta step: runner.os now comes in through env as RUNNER_OS_NAME. Before ACTION_REF, RUNNER_OS_NAME and HOME are written to GITHUB_OUTPUT, each goes through printf '%s' | tr -d '\n\r' to strip newlines. ACTION_REF still comes from github.action_ref because it only feeds the cache key. 2) Build step: the commit stamped into the version is now a fixed ACTION_COMMIT env entry set to upstream_commit, cut to its first 7 characters inside quotes. This replaces the unquoted $ACTION_REF. 3) PATH step: steps.cache-meta.outputs.path now comes in through env as ATLAS_BIN_PATH, and newlines are stripped before it is written to GITHUB_PATH. Nothing was run or tested after these changes.

