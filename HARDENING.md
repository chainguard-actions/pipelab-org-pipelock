<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.10.1-preview.202701020212

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.10.1-preview.202701020212** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download Pipelock' writes a value taken from untrusted input to special environment files without the `printf '%s' ... | tr -d '\n\r'` sanitization. VERSION comes from inputs.version (via PIPELOCK_VERSION). If the version does not match the stable pattern, the step only prints a warning and keeps going, so the value is never strictly validated. It is then written with `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"`. The same step also writes an install dir built from the inherited RUNNER_TEMP with `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`, again without the newline strip.

Locations:

- `action.yml:268`
- `action.yml:267`

### github-env-injection (severity: high)

Step 'Run audit' writes the user-controlled config path (inputs.config -> PIPELOCK_CONFIG -> CONFIG) to $GITHUB_OUTPUT without stripping newlines: `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. A value containing a newline could add arbitrary extra output keys. Fix: apply `safe=$(printf '%s' "$CONFIG" | tr -d '\n\r')` before the write.

Locations:

- `action.yml:370`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

action.yml: in the 'Download Pipelock' step, INSTALL_DIR is now cleaned with printf '%s' | tr -d '\n\r' before it is written to $GITHUB_PATH, and VERSION the same way before it is written to $GITHUB_OUTPUT. In the 'Run audit' step, CONFIG is cleaned the same way before config_path goes to $GITHUB_OUTPUT. I also cleaned REPORT_DIR in the auto-generated config_path write, which wasn't listed in the findings. Each command runs on a variable that already holds its value, so no failing command's exit status gets hidden. I didn't run the action or its tests after these edits.

