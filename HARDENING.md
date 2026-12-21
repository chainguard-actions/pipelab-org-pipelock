<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.8.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download Pipelock' writes workflow-controlled values to special environment files without the `printf '%s' ... | tr -d '\n\r'` sanitization step. `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"`: VERSION comes from `inputs.version` (through env PIPELOCK_VERSION) or from the GitHub API response. `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`: INSTALL_DIR is built from the inherited `RUNNER_TEMP` env var. A value containing a newline could add extra output entries or PATH entries. In practice, the download and checksum steps before these writes make this hard to exploit, but under the check's rules each write still needs sanitization.

Locations:

- `action.yml:186`
- `action.yml:187`

### github-env-injection (severity: high)

Step 'Run audit' (id: audit) writes `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. CONFIG is copied straight from `inputs.config` (env PIPELOCK_CONFIG) with no `printf '%s' "$CONFIG" | tr -d '\n\r'` sanitization. A config value with a newline in it could inject extra step outputs, such as audit_failed=false or critical_count=0, which the later 'Check results' gate reads. Other values written to GITHUB_OUTPUT here (SCORE from tool JSON output, REPORT_DIR from RUNNER_TEMP) are also not sanitized.

Locations:

- `action.yml:285`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a46723f..019ab72 100644
--- a/action.yml
+++ b/action.yml
@@ -179,8 +179,10 @@ runs:
 
         tar -xzf "${INSTALL_DIR}/pipelock.tar.gz" -C "$INSTALL_DIR" pipelock
         chmod +x "${INSTALL_DIR}/pipelock"
-        echo "$INSTALL_DIR" >> "$GITHUB_PATH"
-        echo "version=${VERSION}" >> "$GITHUB_OUTPUT"
+        safe_install_dir=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')
+        safe_version=$(printf '%s' "$VERSION" | tr -d '\n\r')
+        echo "$safe_install_dir" >> "$GITHUB_PATH"
+        echo "version=${safe_version}" >> "$GITHUB_OUTPUT"
 
     - name: Verify binary
       shell: bash
@@ -282,7 +284,8 @@ runs:
 
         # Determine config path: user-provided or auto-generate
         if [ -n "$CONFIG" ]; then
-          echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"
+          safe_config=$(printf '%s' "$CONFIG" | tr -d '\n\r')
+          echo "config_path=${safe_config}" >> "$GITHUB_OUTPUT"
         else
           # The human-readable report this call prints echoes repository file
           # names verbatim, and the runner treats any stdout line starting with
@@ -290,7 +293,8 @@ runs:
           # file, so nothing on stdout is needed.
           pipelock audit "$DIR" -o "$REPORT_DIR/suggested.yaml" "${EXCLUDE_ARGS[@]}" >/dev/null 2>&1 || true
           if [ -f "$REPORT_DIR/suggested.yaml" ]; then
-            echo "config_path=${REPORT_DIR}/suggested.yaml" >> "$GITHUB_OUTPUT"
+            safe_report_dir=$(printf '%s' "$REPORT_DIR" | tr -d '\n\r')
+            echo "config_path=${safe_report_dir}/suggested.yaml" >> "$GITHUB_OUTPUT"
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

I fixed every finding in `action.yml`. Every value the action writes to `$GITHUB_PATH` or `$GITHUB_OUTPUT` now has newlines stripped first with `printf '%s' "$VAR" | tr -d '\n\r'`. Nothing was run or tested after the edits.

- **Download Pipelock step:** the install directory and the version are cleaned before they are written. This is the same change the previous harden made, applied again.
- **Run audit step:** the `config` input and the report-directory path for `config_path` are cleaned, again matching the previous harden.
- **Beyond the previous harden:** in the Run audit step I also clean the score, findings count and critical count before they are written. The score comes from the tool's JSON output, so these values are no longer written as-is.

