<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.9.1-preview.202612240216

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.9.1-preview.202612240216** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

In the 'Download Pipelock' step, VERSION comes from inputs.version (through PIPELOCK_VERSION, with only the leading 'v' removed). It is written with `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"` without first running `printf '%s' ... | tr -d '\n\r'`. The same step also writes INSTALL_DIR to $GITHUB_PATH without stripping newlines. INSTALL_DIR is built from the inherited RUNNER_TEMP env var.

Locations:

- `action.yml:183`
- `action.yml:182`

### github-env-injection (severity: high)

In the 'Run audit' step, CONFIG comes from inputs.config (through PIPELOCK_CONFIG). It is written with `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"` without first running `printf '%s' ... | tr -d '\n\r'`. If the value contains a newline, extra outputs can be injected. REPORT_DIR, which is built from the inherited RUNNER_TEMP, is also written without sanitization (line 293).

Locations:

- `action.yml:285`
- `action.yml:293`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml I added newline and carriage-return stripping (printf '%s' ... | tr -d '\n\r') before four writes: INSTALL_DIR to $GITHUB_PATH and VERSION to $GITHUB_OUTPUT in the 'Download Pipelock' step, and CONFIG and REPORT_DIR to $GITHUB_OUTPUT as config_path in the 'Run audit' step. Each value is cleaned into its own variable first and then written, so the step's existing error handling is unchanged. Nothing else in the file was changed, and I haven't run the action to test it.

