<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.10.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.10.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

In the 'Download Pipelock' step, VERSION comes from inputs.version (through the PIPELOCK_VERSION env var, with only the leading 'v' stripped). It is then written with `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"`, and nothing runs `printf '%s' ... | tr -d '\n\r'` on it first. If the version value contains a newline, it can add extra output entries. The same step also writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` without sanitizing it. INSTALL_DIR is built from the inherited RUNNER_TEMP env var. Fix: sanitize both values before writing them, e.g. safe=$(printf '%s' "$VERSION" | tr -d '\n\r').

Locations:

- `action.yml:181`

### github-env-injection (severity: high)

In the 'Run audit' step, CONFIG comes from inputs.config (through the PIPELOCK_CONFIG env var). It is written with `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"` and is not passed through the `printf '%s' ... | tr -d '\n\r'` step first. If the config path contains a newline, it can add or change step outputs such as audit_failed and critical_count, which the 'Check results' gate reads. REPORT_DIR, built from the inherited RUNNER_TEMP env var, is also written to GITHUB_OUTPUT unsanitized (config_path=${REPORT_DIR}/suggested.yaml).

Locations:

- `action.yml:276`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

Both findings were in action.yml. I changed it so every value is cleaned up with printf '%s' ... | tr -d '\n\r' before it is written to GITHUB_OUTPUT or GITHUB_PATH. Nothing was run or tested after the edits.

- 'Download Pipelock' step: VERSION and INSTALL_DIR now have newlines and carriage returns removed before they are written to GITHUB_OUTPUT and GITHUB_PATH.
- 'Run audit' step: CONFIG and REPORT_DIR are cleaned the same way before config_path is written to GITHUB_OUTPUT.

Each cleanup works on a variable that already holds the value, so a failing command still stops the step as before (set -euo pipefail). The step logic is otherwise unchanged.

