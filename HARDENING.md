<!-- markdownlint-disable -->

# Hardening Report: pipelab-org--pipelock/v3.9.1-preview.202612280345

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pipelab-org--pipelock/v3.9.1-preview.202612280345** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download Pipelock' writes values from untrusted sources to special environment files without the sanitization step (printf '%s' ... | tr -d '\n\r'). The first is `echo "version=${VERSION}" >> "$GITHUB_OUTPUT"`. VERSION comes from inputs.version (env PIPELOCK_VERSION), or from the GitHub API response when the input is 'latest'. A newline in the input would add extra output entries. The second is `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`. INSTALL_DIR is built from the inherited process env var RUNNER_TEMP, which the calling workflow can set. Sanitize both values before writing, e.g. safe=$(printf '%s' "$VERSION" | tr -d '\n\r').

Locations:

- `action.yml:183`
- `action.yml:182`

### github-env-injection (severity: high)

Step 'Run audit' writes values from untrusted sources to $GITHUB_OUTPUT without the sanitization step. The first is `echo "config_path=${CONFIG}" >> "$GITHUB_OUTPUT"`. CONFIG comes from inputs.config (env PIPELOCK_CONFIG), so a newline in the input would add arbitrary output entries, including a fake audit_failed or critical_count that later steps rely on. The second is `echo "config_path=${REPORT_DIR}/suggested.yaml"`, where REPORT_DIR is built from the inherited RUNNER_TEMP env var. The score, findings_count and critical_count values also come from audit.json, which is produced from repository content, and are written without stripping newlines. Apply printf '%s' ... | tr -d '\n\r' before each write.

Locations:

- `action.yml:285`
- `action.yml:293`
- `action.yml:233`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed both github-env-injection findings in action.yml. Every value that came from an input, from RUNNER_TEMP or from audit.json now has newlines and carriage returns stripped (printf '%s' ... | tr -d '\n\r') before it is written. Nothing was run or tested after the edits.

- **Download Pipelock:** the install directory written to GITHUB_PATH and the `version` written to GITHUB_OUTPUT are now sanitized.
- **Run audit:** `score`, `findings_count` and `critical_count` (read from audit.json), and both `config_path` writes (the user's config, and the generated suggested.yaml under REPORT_DIR) are now sanitized.

Each sanitize runs on a variable that was already filled, not around the command that fills it. So a failing jq or curl still stops the step as it did before, and the original variables used elsewhere (such as the job summary) are unchanged. The fixed literal writes (`audit_failed=false/true`, the `0` fallbacks and the empty `config_path=`) can't carry injected text, so I left them alone.

