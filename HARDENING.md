<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.9.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.9.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download Pipelock' writes values from workflow-controlled sources to special environment files without the `printf '%s' ... | tr -d '\n\r'` sanitization step. Line: `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"`. VERSION comes from inputs.version (through PIPELOCK_VERSION), or from the GitHub API response, and its newlines are never stripped. A value containing a newline could inject extra output entries. The same step also writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`. INSTALL_DIR is built from the inherited RUNNER_TEMP env var and is also unsanitized.

Locations:

- `action.yml:181`
- `action.yml:182`

### github-env-injection (severity: high)

Step 'Run audit' writes the user-supplied config path to $GITHUB_OUTPUT without stripping newlines. Line: `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. CONFIG = $PIPELOCK_CONFIG = inputs.config. If the value contains a newline, it can inject arbitrary step outputs, such as audit_failed=false or critical_count=0. Those outputs drive the 'Check results' gate and the config path used by later steps. The fallback write `echo "config_path=${REPORT_DIR}/suggested.yaml"` also uses the inherited RUNNER_TEMP without sanitization. Fix: `safe=$(printf '%s' "$CONFIG" | tr -d '\n\r')` before the write.

Locations:

- `action.yml:268`
- `action.yml:276`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed both github-env-injection findings in action.yml. Each value now goes through printf '%s' | tr -d '\n\r' before it is written to the environment files. Download step: INSTALL_DIR is stripped before it goes to $GITHUB_PATH, and VERSION before it goes to $GITHUB_OUTPUT. Run audit step: CONFIG and the fallback REPORT_DIR/suggested.yaml path are stripped before they are written as config_path. Each stripped value is stored in its own variable first (plain assignment, so errexit still applies), and the original variables are unchanged everywhere else. Nothing was run or tested.

