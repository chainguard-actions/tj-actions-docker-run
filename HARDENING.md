<!-- markdownlint-disable -->

# Hardening Report: tj-actions--docker-run/v2.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--docker-run/v2.2.1** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Docker Run' step puts GitHub Actions expressions straight into the run: script. Line 31: `docker run -v "/var/run/docker.sock":"/var/run/docker.sock" --name ${{ inputs.name }} ${{ inputs.options }} ${{ inputs.image }} ${{ inputs.args }}`. Line 32: `echo "container_id=$(docker ps -a --filter name=${{ inputs.name }} -q)" >> "$GITHUB_OUTPUT"`. The runner substitutes these values into the script before bash parses it, so a value containing ';', '$(...)' or backticks runs as a command. Fix: map the inputs to env: variables and expand them in double quotes. inputs.options and inputs.args are lists separated by spaces, so they should be split into an array on purpose, for example with NAME=($VAR) and a shellcheck SC2206 directive.

Locations:

- `action.yml:31`
- `action.yml:32`

### github-env-injection (severity: high)

Line 32 writes `container_id=$(docker ps -a --filter name=${{ inputs.name }} -q)` to $GITHUB_OUTPUT. The value is built from inputs.name, which is not trusted, and the write has no `printf '%s' ... | tr -d '\n\r'` step before it. If inputs.name is injected into the command substitution, it can make the command print extra lines, and each line becomes a new key=value entry in the step outputs. Fix: pass the name through env:, quote it, and remove newlines from the result before writing it.

Locations:

- `action.yml:32`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.name }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.options }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:31`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.name }}" appears directly in run: block of step "Docker Run"; move to env: map

Locations:

- `action.yml:32`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

Moved inputs.name/options/image/args into env: in the Docker Run step. name and image are passed as quoted single arguments. options and args are list inputs that upstream pasted into the script as ${{ }}, so the shell honoured quotes in them; they are split into arrays with the quote-aware xargs method (guarded with -n, xargs -r, and an unmatched-quote check). container_id is captured with '|| true', which keeps upstream's behaviour where echo hid a docker ps failure. Newlines are stripped before it is written to GITHUB_OUTPUT.

