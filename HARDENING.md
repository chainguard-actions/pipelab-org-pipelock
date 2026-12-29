<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.9.1-preview.202612291712

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.9.1-preview.202612291712** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Download Pipelock' step writes `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"`. VERSION starts from PIPELOCK_VERSION (inputs.version) and only has its leading 'v' stripped. It is never passed through `printf '%s' ... | tr -d '\n\r'`, so a value containing a newline can add extra output entries. The same step also writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`. INSTALL_DIR is built from the inherited RUNNER_TEMP env var, which this script does not set, and that write is not sanitized either.

Locations:

- `action.yml:184`
- `action.yml:185`

### github-env-injection (severity: high)

The 'Run audit' step writes `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. CONFIG comes straight from PIPELOCK_CONFIG (inputs.config) and is not sanitized with `printf '%s' ... | tr -d '\n\r'` first. A newline in the input can add arbitrary step outputs, and later steps consume those outputs (for example, CONFIG_PATH from steps.audit.outputs.config_path). The fallback write `config_path=${REPORT_DIR}/suggested.yaml` also uses the inherited RUNNER_TEMP without sanitization.

Locations:

- `action.yml:281`
- `action.yml:289`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, every value written to $GITHUB_PATH or $GITHUB_OUTPUT in the 'Download Pipelock' and 'Run audit' steps now goes through printf '%s' ... | tr -d '\n\r' first. That covers INSTALL_DIR, VERSION, CONFIG and REPORT_DIR. Each value is cleaned separately on its own line from a plain variable, so no failing command's error gets hidden. Nothing else in the steps changed. I haven't run the action after these edits.

