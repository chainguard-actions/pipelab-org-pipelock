<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.7.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.7.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

'Download Pipelock' step: VERSION comes from inputs.version (through env PIPELOCK_VERSION, with only the leading 'v' stripped). It is written straight to GITHUB_OUTPUT with `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"` and never goes through `printf '%s' ... | tr -d '\n\r'`. If the value contains a newline, extra output keys can be injected. The line above, `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`, also writes to GITHUB_PATH a value built from the inherited RUNNER_TEMP env var, with no sanitization.

Locations:

- `action.yml:183`
- `action.yml:182`

### github-env-injection (severity: high)

'Run audit' step: CONFIG comes from inputs.config (through env PIPELOCK_CONFIG) and is written to GITHUB_OUTPUT with `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. Newlines are not stripped first (no `printf '%s' | tr -d '\n\r'`), so a newline in the value can inject other step outputs, such as audit_failed or critical_count, which the 'Check results' gate reads. `config_path=${REPORT_DIR}/suggested.yaml` is also unsanitized, and REPORT_DIR is built from the inherited RUNNER_TEMP.

Locations:

- `action.yml:285`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 544535b..7382c5f 100644
--- a/action.yml
+++ b/action.yml
@@ -179,8 +179,10 @@ runs:
 
         tar -xzf "${INSTALL_DIR}/pipelock.tar.gz" -C "$INSTALL_DIR" pipelock
         chmod +x "${INSTALL_DIR}/pipelock"
-        echo "$INSTALL_DIR" >> "$GITHUB_PATH"
-        echo "version=${VERSION}" >> "$GITHUB_OUTPUT"
+        SAFE_INSTALL_DIR="$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')"
+        SAFE_VERSION="$(printf '%s' "$VERSION" | tr -d '\n\r')"
+        echo "$SAFE_INSTALL_DIR" >> "$GITHUB_PATH"
+        echo "version=${SAFE_VERSION}" >> "$GITHUB_OUTPUT"
 
     - name: Verify binary
       shell: bash
@@ -282,15 +284,17 @@ runs:
 
         # Determine config path: user-provided or auto-generate
         if [ -n "$CONFIG" ]; then
-          echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"
+          SAFE_CONFIG="$(printf '%s' "$CONFIG" | tr -d '\n\r')"
+          echo "config_path=${SAFE_CONFIG}" >> "$GITHUB_OUTPUT"
         else
           # The human-readable report this call prints echoes repository file
           # names verbatim, and the runner treats any stdout line starting with
           # "::" as a workflow command. The suggested config is written to a
-          # file, so nothing on stdout is needed.
+          # file, so the console output is discarded.
           pipelock audit "$DIR" -o "$REPORT_DIR/suggested.yaml" "${EXCLUDE_ARGS[@]}" >/dev/null 2>&1 || true
           if [ -f "$REPORT_DIR/suggested.yaml" ]; then
-            echo "config_path=${REPORT_DIR}/suggested.yaml" >> "$GITHUB_OUTPUT"
+            SAFE_REPORT_DIR="$(printf '%s' "$REPORT_DIR" | tr -d '\n\r')"
+            echo "config_path=${SAFE_REPORT_DIR}/suggested.yaml" >> "$GITHUB_OUTPUT"
           else
             echo "config_path=" >> "$GITHUB_OUTPUT"
           fi

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

action.yml: in 'Download Pipelock', INSTALL_DIR and VERSION now go through printf '%s' | tr -d '\n\r' before being written to GITHUB_PATH and GITHUB_OUTPUT. In 'Run audit', CONFIG and REPORT_DIR are cleaned the same way before config_path is written to GITHUB_OUTPUT. This puts back the security changes from the previous harden. The only part of that patch not reapplied is a one-line comment rewording, which doesn't affect security.

