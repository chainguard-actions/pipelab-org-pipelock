<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.9.1-preview.202612301815

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.9.1-preview.202612301815** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Install pipelock' step writes VERSION to $GITHUB_OUTPUT with `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"` and never strips newlines first. VERSION comes from inputs.version through PIPELOCK_VERSION, and only a leading 'v' is removed. The value is used in download URLs, but a version containing a newline could still add extra output entries if a matching release asset existed, and the gap remains either way. The fix is to sanitize before the write, e.g. `safe=$(printf '%s' "$VERSION" | tr -d '\n\r')`. The same step also writes INSTALL_DIR, built from the inherited RUNNER_TEMP, to $GITHUB_PATH (line 182) without the newline strip.

Locations:

- `action.yml:183`
- `action.yml:182`

### github-env-injection (severity: high)

The 'Run audit' step writes the user-supplied config path to $GITHUB_OUTPUT with `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. CONFIG comes from inputs.config through PIPELOCK_CONFIG and is not passed through `printf '%s' ... | tr -d '\n\r'` first. A value with a newline could add arbitrary step outputs, such as forging audit_failed or critical_count, which a later step uses to decide pass or fail.

Locations:

- `action.yml:285`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed both github-env-injection findings in action.yml. Each value now has newlines and carriage returns removed (`printf '%s' "$VAR" | tr -d '\n\r'`) before it is written:
- 'Install pipelock' step: INSTALL_DIR before it goes to $GITHUB_PATH, and VERSION before it goes to $GITHUB_OUTPUT.
- 'Run audit' step: the user-supplied CONFIG before it goes to $GITHUB_OUTPUT as config_path.
- 'Run audit' step, beyond the findings: the auto-generated config_path. Its directory comes from RUNNER_TEMP, so I cleaned it the same way.

Each cleaned value is captured in its own variable assignment first, not wrapped around a command, so `set -e` still stops the step if something fails. I didn't change anything else. Nothing was run or tested.

