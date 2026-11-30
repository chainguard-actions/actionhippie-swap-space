<!-- markdownlint-disable -->

# Hardening Report: actionhippie--swap-space/v1.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actionhippie--swap-space/v1.0.1** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Create or resize swap space' step puts GitHub Actions expressions straight into the run: script: `export SWAP_FILE=$(sudo mktemp ${{ inputs.path }}/swap.XXXXXXXXXX)` and `sudo fallocate -l ${{ inputs.size }} "${SWAP_FILE}"`. The expressions are filled in before the shell runs and are not quoted, so a caller-supplied input can run arbitrary commands, and they run with sudo. Fix: pass inputs.path and inputs.size through env: variables (e.g. SWAP_PATH, SWAP_SIZE) and use them double-quoted ("${SWAP_PATH}/swap.XXXXXXXXXX", "${SWAP_SIZE}").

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
index 2662c1b..6046fde 100644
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
       Swap path if no swap exists, defaults to `/tmp`
     required: false
     default: '/tmp'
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
-              export SWAP_FILE=$(sudo mktemp ${{ inputs.path }}/swap.XXXXXXXXXX)
-          else
-              sudo swapoff "${SWAP_FILE}"
-              sudo rm "${SWAP_FILE}"
-          fi
+        if test -z "${SWAP_FILE}"; then
+            export SWAP_FILE=$(sudo mktemp "${INPUT_PATH}/swap.XXXXXXXXXX")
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

I fixed the script-injection finding in the 'Create or resize swap space' step of action.yml. The two inputs, inputs.path and inputs.size, now reach the script through the step's env: block as SWAP_PATH and SWAP_SIZE. The script uses them in double quotes: "${SWAP_PATH}/swap.XXXXXXXXXX" when creating the swap file, and "${SWAP_SIZE}" for the size. This is the same security change the previous harden made. I haven't run the action, so the change is untested.

