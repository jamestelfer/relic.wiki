# Plan: Publish to Gist

> Source PRD: `plans/publish-to-gist.prd.md`

## Architectural decisions

- **Flag model**: `-o / --output` becomes a mode selector: `html` (default) | `gist` | `public-gist`. The file-path override moves to a new `--output-path` flag; `--output-path -` replaces the old `--output -` stdout shorthand.
- **`gist` package boundary**: `internal/gist` owns all `gh` invocation and URL construction. Exported surface: `Publish(html []byte, filename string, public bool) (gistURL, previewURL string, err error)`. The `gh` runner is injected via an interface so tests never shell out.
- **Render-to-memory for gist modes**: when mode is `gist` or `public-gist`, `execute()` renders into a `bytes.Buffer` and passes it to `gist.Publish`. No temp file on disk.
- **`gh` invocation**: `gh gist create --filename <name>.html [--public] -` with HTML piped to stdin. Gist URL parsed from `gh` stdout; Gist ID extracted to build preview URL.
- **Preview URL shape**: `https://gisthost.github.io/?{gist_id}/{filename}`
- **Create-only**: the tool never calls `gh gist edit`.

## Normalization notes

PRD requirements renumbered as stable EARS IDs:

| ID | EARS form |
|---|---|
| R1 | The `--output` flag shall accept `html`, `gist`, and `public-gist` as valid values. *(Ubiquitous)* |
| R2 | When `--output` is omitted, the tool shall default to `html`. *(Event-driven)* |
| R3 | When `--output html` is specified, the tool shall write the rendered HTML to a local file. *(Event-driven)* |
| R4 | When `--output gist` is specified, the tool shall publish the rendered HTML as a new secret GitHub Gist. *(Event-driven)* |
| R5 | When `--output public-gist` is specified, the tool shall publish the rendered HTML as a new public GitHub Gist. *(Event-driven)* |
| R6 | If `--output` is given an unrecognised value, then the tool shall exit with a non-zero status and display the list of valid values. *(Unwanted)* |
| R7 | When publishing to a Gist, the tool shall not write any local HTML file. *(Event-driven)* |
| R8 | When a Gist is created successfully, the tool shall print a `Gist:` line and a `Preview:` line to stdout. *(Event-driven)* |
| R9 | The gisthost preview URL shall be constructed as `https://gisthost.github.io/?{gist_id}/{filename}`. *(Ubiquitous)* |
| R10 | The Gist filename shall be derived from the session name by the same logic used for the local HTML output filename. *(Ubiquitous)* |
| R11 | The tool shall always create a new Gist; it shall never update an existing Gist. *(Ubiquitous)* |
| R12 | The tool shall delegate Gist creation to the GitHub CLI (`gh`). *(Ubiquitous)* |
| R13 | If `gh` is not found in `PATH`, then the tool shall exit with a non-zero status and a message directing the user to install and authenticate via `gh auth login`. *(Unwanted)* |
| R14 | If `gh` exits with a non-zero status, then the tool shall forward `gh`'s error output and exit with a non-zero status. *(Unwanted)* |

## P0 baseline and standard quality gate

Standard commands (from `justfile`):

```
just verify   # generate → tidy → fix → fmt → build → lint → test
```

- [ ] Run `just verify` as a P0 baseline before Phase 1; all steps must pass.
- [ ] If P0 fails, stabilize before starting planned phases.
- [ ] Re-run `just verify` before marking each phase complete.

---

## Phase 1: Flag refactor

**EARS requirements**: R1, R2, R3, R6

### Why this phase exists

The existing `--output <path>` flag must become a mode selector before any gist wiring can be added. This phase delivers a clean, validated flag API and preserves all current html-file behaviour under the new model, with nothing else changed.

### Locked decisions (non-negotiable)

- `--output` / `-o` accepts exactly: `html`, `gist`, `public-gist`. No other values.
- Default mode when flag is absent: `html`.
- Path override flag name: `--output-path`. Stdout shorthand: `--output-path -`.
- Unrecognised mode must list all three valid values in the error message.

### Flex zone (implementation choice allowed)

- Whether mode validation lives in the CLI layer or in `execute()`.
- Whether `--output-path` keeps the `-o` short alias or yields it to `--output`.
- Internal naming of the mode type (`outputMode`, `destination`, etc.).

### End-to-end behaviour to implement

`--output` is repurposed from a file path to a mode selector. Existing callers using `--output <path>` must migrate to `--output-path <path>`; `--output-path -` replaces `--output -`. All existing html-file output behaviour (derive path, explicit path, stdout) works identically via the new flag. Specifying an unrecognised mode prints a clear error listing valid values and exits non-zero.

### Acceptance criteria

- [ ] `[observable]` `relic session.jsonl` (no flags) produces an `.html` file at the derived path.
- [ ] `[observable]` `relic --output html session.jsonl` produces the same result as above.
- [ ] `[observable]` `relic --output-path out.html session.jsonl` writes to `out.html`.
- [ ] `[observable]` `relic --output-path - session.jsonl` writes HTML to stdout.
- [ ] `[observable]` `relic --output bad session.jsonl` exits non-zero and prints a message containing `html`, `gist`, and `public-gist`.
- [ ] `[structural]` `--output gist` and `--output public-gist` are accepted by the flag parser without error (even though gist logic is not yet wired — returning a "not implemented" error is acceptable here).

### Verification

Run each acceptance criterion manually against `dist/relic` after `just build`. Confirm exit codes with `echo $?`. Confirm file creation with `ls`. Confirm stdout output with `| cat`.

### Replan triggers

- Flag library (`urfave/cli/v3`) cannot cleanly support the mode + path separation — reassess flag shape.
- Existing integration tests fail after the flag rename and cannot be quickly updated.

---

## Phase 2: Gist publish

**EARS requirements**: R4, R5, R7, R8, R9, R10, R11, R12, R13, R14

**Carry-forward**: Before starting, re-run `just verify` and manually verify all Phase 1 acceptance criteria still pass.

### Why this phase exists

Delivers the end-user outcome: a single command that renders a session and returns a shareable preview URL with no manual upload step.

### Locked decisions (non-negotiable)

- `internal/gist` package with exported signature: `Publish(html []byte, filename string, public bool) (gistURL, previewURL string, err error)`.
- `gh` runner injected via interface; no direct `exec.Command` calls in test paths.
- Gist mode renders to `bytes.Buffer`; no temp file written.
- `--public` flag passed to `gh` only for `public-gist` mode; omitted for `gist` mode (secret by default).
- Preview URL constructed as `https://gisthost.github.io/?{gist_id}/{filename}`.
- `gh` not in PATH error message must reference `gh auth login`.
- Output lines: `Gist:    <url>` and `Preview: <url>` (aligned, to stdout).

### Flex zone (implementation choice allowed)

- How the Gist ID is extracted from the URL returned by `gh` (regex, `path.Base`, `strings.Split`, etc.).
- Whether `gist.Publish` takes an `io.Reader` or `[]byte`.
- Internal test double shape (function value vs interface vs struct).
- Column alignment width of the output labels.

### Open questions / risk burn-down

- **`gh` stdout format**: `gh gist create` prints the Gist URL on success — verify the exact format (`https://gist.github.com/{user}/{id}`) hasn't changed in recent `gh` versions. Spike: run `gh gist create --filename test.html - <<< '<p>hi</p>'` and observe output before implementing the parser.
- **Stdin piping from Go**: confirm `exec.Cmd` stdin pipe works as expected with `gh` on the target platform. Low risk but worth a quick manual check before writing tests.

### End-to-end behaviour to implement

When `--output gist` or `--output public-gist` is specified, `execute()` renders to memory, calls `gist.Publish`, and writes two lines to stdout. No local file is created. If `gh` is absent or fails, a clear error is printed and the process exits non-zero.

### Acceptance criteria

- [ ] `[observable]` `relic --output gist session.jsonl` prints `Gist:` and `Preview:` URLs to stdout and creates no local `.html` file.
- [ ] `[observable]` `relic --output public-gist session.jsonl` creates a public Gist (visible on profile).
- [ ] `[observable]` `relic --output gist session.jsonl` with `gh` removed from `PATH` exits non-zero and the error message mentions `gh auth login`.
- [ ] `[observable]` The `Preview:` URL matches the pattern `https://gisthost.github.io/?{id}/{filename}` where `{id}` matches the Gist ID in the `Gist:` URL.
- [ ] `[observable]` No `.html` file exists in the working directory or input file directory after a successful gist publish.
- [ ] `[structural]` `gist.Publish` unit tests pass with a fake `gh` runner covering: secret publish args, public publish args, `gh` not found, `gh` non-zero exit.

### Verification

1. `just build` then run `dist/relic --output gist testdata/fixture.jsonl` against a real authenticated `gh`. Observe both URL lines. Visit the preview URL in a browser and confirm the session renders.
2. Run `dist/relic --output public-gist testdata/fixture.jsonl`. Confirm the Gist appears in the public gist list on the GitHub profile.
3. `PATH= dist/relic --output gist testdata/fixture.jsonl` — confirm non-zero exit and `gh auth login` in the message.
4. `just verify` passes cleanly.

### Regression watchpoints

- `--output html` (Phase 1) and the default no-flag path must still write local files correctly — gist wiring must not touch those code paths.
- `--output-path -` stdout mode must still work after `execute()` gains the render-to-buffer branch.

### Replan triggers

- `gh gist create` stdout format differs from `https://gist.github.com/{user}/{id}` — URL extraction logic needs rework.
- `gh` stdin pipe behaves differently than expected (e.g. requires a file argument) — switch to temp-file approach and update R12 note.
- gisthost URL format changes — update R9 and preview URL construction.

---

## Requirements coverage matrix

| Requirement ID | Phase(s) | Notes |
|---|---|---|
| R1 | Phase 1 | Flag accepts all three values |
| R2 | Phase 1 | Default mode when flag absent |
| R3 | Phase 1 | html-file write preserved under new flag model |
| R4 | Phase 2 | Secret Gist creation |
| R5 | Phase 2 | Public Gist creation |
| R6 | Phase 1 | Unrecognised value error |
| R7 | Phase 2 | No local file written in gist mode |
| R8 | Phase 2 | Gist: + Preview: printed to stdout |
| R9 | Phase 2 | gisthost URL construction |
| R10 | Phase 2 | Gist filename derivation |
| R11 | Phase 2 | Create-only enforced by never calling gh gist edit |
| R12 | Phase 2 | gh CLI delegation |
| R13 | Phase 2 | gh not in PATH error + auth hint |
| R14 | Phase 2 | gh non-zero exit forwarding |
