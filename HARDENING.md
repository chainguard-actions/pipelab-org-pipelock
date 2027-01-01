<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.10.1-preview.202701010511

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.10.1-preview.202701010511** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download Pipelock' (composite run block) writes values derived from workflow-controlled input to special environment files without the required `printf '%s' ... | tr -d '\n\r'` sanitization: `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"` (line 245). VERSION comes from inputs.version through PIPELOCK_VERSION, and the version regex checks only print a warning when they fail, so they do not stop the write. `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` (line 244) has the same problem. INSTALL_DIR is built from the inherited process env var RUNNER_TEMP, which the check counts as workflow-controlled. Strip CR/LF from both values right before writing them.

Locations:

- `action.yml:245`
- `action.yml:244`

### github-env-injection (severity: high)

Step 'Run audit' writes `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"` without sanitizing it. CONFIG comes straight from inputs.config through PIPELOCK_CONFIG. A value with a newline in it could add arbitrary step outputs, and later steps consume config_path as CONFIG_PATH. The same step also writes `config_path=${REPORT_DIR}/suggested.yaml`, and REPORT_DIR is built from the inherited env var RUNNER_TEMP. Use `safe=$(printf '%s' "$CONFIG" | tr -d '\n\r')` before the write, and do the same for REPORT_DIR.

Locations:

- `action.yml:347`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed both findings in hardened/action/action.yml. Each value is now stripped of CR/LF with printf '%s' | tr -d '\n\r' right before it is written. In the 'Download Pipelock' step that covers INSTALL_DIR going to $GITHUB_PATH and VERSION going to $GITHUB_OUTPUT. In the 'Run audit' step it covers CONFIG and REPORT_DIR in the config_path output. Each value is sanitized in its own assignment on a plain variable, with no command substitution wrapped inside another call, so the errexit behaviour is unchanged. Nothing else was changed. The changes were not tested or run.

