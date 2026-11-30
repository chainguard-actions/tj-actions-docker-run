<!-- markdownlint-disable -->

# Hardening Report: tj-actions--docker-run/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--docker-run/v2.2.0** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are inserted directly into the composite step's run: script without quotes. Line 31: `docker run -v "/var/run/docker.sock":"/var/run/docker.sock" --name ${{ inputs.name }} ${{ inputs.options }} ${{ inputs.image }} ${{ inputs.args }}`. Line 32: `echo "container_id=$(docker ps -a --filter name=${{ inputs.name }} -q)" >> "$GITHUB_OUTPUT"`. A caller-controlled input containing shell metacharacters (;, $(), backticks) can run arbitrary commands. Fix: pass the inputs through env: variables and expand them in double quotes. For options/args, which are meant to hold several words, a hardened array expansion can be used.

Locations:

- `action.yml:31`
- `action.yml:32`

### github-env-injection (severity: high)

The step writes `container_id=$(docker ps -a --filter name=${{ inputs.name }} -q)` to $GITHUB_OUTPUT. The value comes from a command built with the untrusted inputs.name, and newlines are not stripped with `printf '%s' ... | tr -d '\n\r'` before the write. Since inputs.name is also inserted directly into the script, a crafted value can add extra key=value lines to the output file. Fix: put the value in a variable, sanitize it (safe=$(printf '%s' "$id" | tr -d '\n\r')), then write it.

Locations:

- `action.yml:32`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.name }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.options }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.name }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:32`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 0c5aca9..dd887aa 100644
--- a/action.yml
+++ b/action.yml
@@ -1,5 +1,5 @@
 name: Docker Run
-description:  Run steps using docker
+description: Run steps using docker
 author: tj-actions
 inputs:
   image:
@@ -15,22 +15,52 @@ inputs:
     description: 'Options to pass to docker run'
     required: false
     default: ''
-
 outputs:
   container-id:
     description: 'Container ID'
     value: ${{ steps.docker-run.outputs.container_id }}
-
 runs:
   using: 'composite'
   steps:
     - name: Docker Run
       id: docker-run
       shell: bash
+      env:
+        INPUT_NAME: ${{ inputs.name }}
+        INPUT_IMAGE: ${{ inputs.image }}
+        INPUT_OPTIONS: ${{ inputs.options }}
+        INPUT_ARGS: ${{ inputs.args }}
       run: |
-        docker run -v "/var/run/docker.sock":"/var/run/docker.sock" --name ${{ inputs.name }} ${{ inputs.options }} ${{ inputs.image }} ${{ inputs.args }}
-        echo "container_id=$(docker ps -a --filter name=${{ inputs.name }} -q)" >> "$GITHUB_OUTPUT"
-
+        opts=()
+        if [ -n "$INPUT_OPTIONS" ]; then
+          while IFS= read -r -d '' t; do opts+=("$t"); done \
+            < <(printf '%s' "$INPUT_OPTIONS" | xargs printf '%s\0')
+        fi
+        args=()
+        if [ -n "$INPUT_ARGS" ]; then
+          while IFS= read -r -d '' t; do args+=("$t"); done \
+            < <(printf '%s' "$INPUT_ARGS" | xargs printf '%s\0')
+        fi
+        docker run -v "/var/run/docker.sock":"/var/run/docker.sock" --name "$INPUT_NAME" "${opts[@]}" "$INPUT_IMAGE" "${args[@]}"
+        safe_name=$(printf '%s' "$INPUT_NAME" | tr -d '\n\r')
+        echo "container_id=$(docker ps -a --filter name="$safe_name" -q)" >> "$GITHUB_OUTPUT"
 branding:
   icon: refresh-cw
   color: white

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.name/image/options/args into env: vars. options and args are argument lists that upstream pasted in as expressions, so they are split with the quote-aware xargs form: an empty-value guard, a 'xargs -r true' check that fails on an unmatched quote, and the shell's built-in printf run via sh -c with a trailing 'sh'. name and image are single values and are now double-quoted. The container_id lookup is captured with '|| true' (upstream's echo hid a failing lookup the same way). Newlines are stripped before it is written to GITHUB_OUTPUT.

