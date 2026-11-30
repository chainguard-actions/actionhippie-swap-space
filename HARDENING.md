<!-- markdownlint-disable -->

# Hardening Report: actionhippie--swap-space/v1.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actionhippie--swap-space/v1.1.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Create or resize swap space' step puts expressions straight into the run: script, without quotes: `export SWAP_FILE=${{ inputs.path }}` (line 37) and `sudo fallocate -l ${{ inputs.size }} "${SWAP_FILE}"` (line 43). The calling workflow controls these inputs, and shell metacharacters in them would run as commands. Fix: map them to env vars (e.g. SWAP_PATH: ${{ inputs.path }}, SWAP_SIZE: ${{ inputs.size }}) and use them double-quoted ("$SWAP_PATH", "$SWAP_SIZE").

Locations:

- `action.yml:37`
- `action.yml:43`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Create or resize swap space"; move to env: map

Locations:

- `action.yml:37`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.size }}" appears directly in run: block of step "Create or resize swap space"; move to env: map

Locations:

- `action.yml:43`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 75eb9a9..a3e7b0e 100644
--- a/action.yml
+++ b/action.yml
@@ -1,8 +1,6 @@
----
 name: 'swap-space'
 description: 'Resize or create swap space'
 author: 'actionhippie'
-
 inputs:
   size:
     description: |
@@ -14,11 +12,26 @@ inputs:
       Swap path if no swap exists, defaults to `/swapfile`
     required: false
     default: '/swapfile'
-
 runs:
   using: 'composite'
-
   steps:
     - name: Swap space before modification
       shell: bash
       run: |
@@ -27,25 +40,26 @@ runs:
         echo
         swapon --show
         echo
-
     - name: Create or resize swap space
       shell: bash
+      env:
+        INPUT_PATH: ${{ inputs.path }}
+        INPUT_SIZE: ${{ inputs.size }}
       run: |
-          export SWAP_FILE=$(swapon --show=NAME | tail -n 1)
+        export SWAP_FILE=$(swapon --show=NAME | tail -n 1)
 
-          if test -z "${SWAP_FILE}"; then
-              export SWAP_FILE=${{ inputs.path }}
-          else
-              sudo swapoff "${SWAP_FILE}"
-              sudo rm "${SWAP_FILE}"
-          fi
+        if test -z "${SWAP_FILE}"; then
+            export SWAP_FILE="${INPUT_PATH}"
+        else
+            sudo swapoff "${SWAP_FILE}"
+            sudo rm "${SWAP_FILE}"
+        fi
 
-          sudo fallocate -l ${{ inputs.size }} "${SWAP_FILE}"
-
-          sudo chmod 600 "${SWAP_FILE}"
-          sudo mkswap "${SWAP_FILE}"
-          sudo swapon "${SWAP_FILE}"
+        sudo fallocate -l "${INPUT_SIZE}" "${SWAP_FILE}"
 
+        sudo chmod 600 "${SWAP_FILE}"
+        sudo mkswap "${SWAP_FILE}"
+        sudo swapon "${SWAP_FILE}"
     - name: Swap space after modification
       shell: bash
       run: |
@@ -54,5 +68,3 @@ runs:
         echo
         swapon --show
         echo
-
-...

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.path and inputs.size into the step's env: as INPUT_PATH and INPUT_SIZE, and used them double-quoted in the 'Create or resize swap space' script. This is the same security change the previous harden made. I left out its whitespace and YAML marker edits because they were cosmetic. Not tested.

