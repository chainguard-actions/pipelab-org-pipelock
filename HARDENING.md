<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.7.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.7.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download Pipelock' writes values from workflow-controlled sources to special environment files without the `printf '%s' ... | tr -d '\n\r'` sanitization. `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"` writes VERSION, which comes from PIPELOCK_VERSION (inputs.version) or from the GitHub API response. `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` writes a path built from the inherited RUNNER_TEMP env var. If either value contains a newline, it can inject extra output keys or PATH entries. Strip CR/LF from both values right before writing them.

Locations:

- `action.yml:187`
- `action.yml:188`

### github-env-injection (severity: high)

Step 'Run audit' writes `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`, where CONFIG comes from PIPELOCK_CONFIG (inputs.config), with no newline stripping. A value with an embedded newline can inject arbitrary step outputs. Other writes in this step also go unsanitized: `score=${SCORE}`, which jq parses from the audit report of the scanned repository, and `config_path=${REPORT_DIR}/suggested.yaml`, where REPORT_DIR is built from the inherited RUNNER_TEMP. Run each value through `printf '%s' "$VAR" | tr -d '\n\r'` before writing.

Locations:

- `action.yml:237`
- `action.yml:282`
- `action.yml:290`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 544535b..59473b7 100644
--- a/action.yml
+++ b/action.yml
@@ -1,11 +1,9 @@
 name: 'Pipelock Agent Security Scan'
 description: 'Scan your project for AI agent security risks. Pattern-based detection of credentials and misconfigurations with tailored config generation. See docs for coverage details.'
 author: 'luckyPipewrench'
-
 branding:
   icon: 'shield'
   color: 'green'
-
 inputs:
   version:
     description: 'Pipelock version to use. Defaults to latest release.'
@@ -35,7 +33,6 @@ inputs:
     description: 'Paths to exclude from findings (one per line). Supports globs (*.generated.go) and directory prefixes (vendor/).'
     required: false
     default: ''
-
 outputs:
   score:
     description: 'Risk score (0-100) based on pattern-matched findings. Higher means more issues detected. Not an absolute security rating.'
@@ -52,10 +49,9 @@ outputs:
   audit-failed:
     description: 'Whether the audit command itself failed to run (fail-closed).'
     value: ${{ steps.audit.outputs.audit_failed }}
-
 runs:
   using: 'composite'
   steps:
     - name: Download Pipelock
       id: download
       shell: bash
@@ -180,12 +176,11 @@ runs:
         tar -xzf "${INSTALL_DIR}/pipelock.tar.gz" -C "$INSTALL_DIR" pipelock
         chmod +x "${INSTALL_DIR}/pipelock"
         echo "$INSTALL_DIR" >> "$GITHUB_PATH"
-        echo "version=${VERSION}" >> "$GITHUB_OUTPUT"
-
+        safe_version="$(printf '%s' "$VERSION" | tr -d '\n\r')"
+        echo "version=${safe_version}" >> "$GITHUB_OUTPUT"
     - name: Verify binary
       shell: bash
       run: pipelock version
-
     - name: Run audit
       id: audit
       shell: bash
@@ -282,7 +277,8 @@ runs:
 
         # Determine config path: user-provided or auto-generate
         if [ -n "$CONFIG" ]; then
-          echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"
+          safe_config="$(printf '%s' "$CONFIG" | tr -d '\n\r')"
+          echo "config_path=${safe_config}" >> "$GITHUB_OUTPUT"
         else
           # The human-readable report this call prints echoes repository file
           # names verbatim, and the runner treats any stdout line starting with
@@ -295,7 +291,6 @@ runs:
             echo "config_path=" >> "$GITHUB_OUTPUT"
           fi
         fi
-
     - name: Validate config
       if: inputs.config != ''
       shell: bash
@@ -310,7 +305,6 @@ runs:
         pipelock check --config "$PIPELOCK_CONFIG" || rc=$?
         echo "::${stop_token}::"
         exit "$rc"
-
     - name: Test scanning coverage
       if: inputs.test-vectors == 'true'
       shell: bash
@@ -322,7 +316,6 @@ runs:
         else
           echo "::notice::Skipping test vectors (no config available)"
         fi
-
     - name: Scan PR diff
       if: inputs.scan-diff == 'true' && github.event_name == 'pull_request'
       shell: bash
@@ -388,15 +381,13 @@ runs:
         else
           echo "No secrets found in diff."
         fi
-
     - name: Upload audit report
       if: always()
       uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a  # v7.0.1
       with:
         name: pipelock-audit-report
         path: ${{ runner.temp }}/pipelock-reports/
         if-no-files-found: ignore
-
     - name: Check results
       if: inputs.fail-on-findings == 'true'
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

In action.yml, every value the findings named is now run through printf '%s' | tr -d '\n\r' right before it is written to a GitHub file. In 'Download Pipelock' that is INSTALL_DIR (written to GITHUB_PATH) and VERSION (written to GITHUB_OUTPUT). In 'Run audit' it covers SCORE, FINDINGS, CRITICALS, CONFIG and REPORT_DIR (the suggested.yaml path), all written to GITHUB_OUTPUT. This re-applies the previous harden's version and config sanitization and adds the writes that harden had missed. Each command's output is still captured on its own line first, and the cleanup only ever applies to a variable, so a failing command still stops the step under set -e. The upload-artifact step was already pinned to a commit SHA and needed no change. I haven't run the action to test these edits.

