<!-- markdownlint-disable -->

# Hardening Report: actionhippie--swap-space/v1.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actionhippie--swap-space/v1.0.2** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violated in step 'Create or resize swap space': GitHub expressions are interpolated directly into the run: script, unquoted. Offending lines: `export SWAP_FILE=${{ inputs.path }}` and `sudo fallocate -l ${{ inputs.size }} "${SWAP_FILE}"`. A caller-supplied input containing shell metacharacters (e.g. `; curl ... `) would be executed with sudo-capable shell. Move inputs to env: (e.g. SWAP_PATH, SWAP_SIZE) and reference them double-quoted ("$SWAP_PATH", "$SWAP_SIZE").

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

In the 'Create or resize swap space' step of action.yml, I moved inputs.path and inputs.size out of the script and into the step's env: block as INPUT_PATH and INPUT_SIZE. The script now uses them double-quoted ("${INPUT_PATH}", "${INPUT_SIZE}"). This is the same security change the previous harden made. I left out that patch's whitespace-only edits (removing blank lines and the YAML document markers). I did not run the action after the change.

