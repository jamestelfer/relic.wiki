# Publish to Gist

## Problem Statement

`relic` renders Claude Code sessions as self-contained HTML files, but sharing them requires the user to manually upload the file somewhere. There is no way to get a shareable URL directly from the tool.

## Solution

Extend the existing `--output` flag to accept `gist` and `public-gist` as destination modes alongside the default `html`. When either gist mode is specified, `relic` renders the HTML in memory, publishes it to a new GitHub Gist via the `gh` CLI, and prints two URLs to stdout: the Gist URL and a gisthost preview URL. No local file is written. Authentication is delegated entirely to the `gh` CLI.

Example:

```
$ relic --output gist session.jsonl
Gist:    https://gist.github.com/username/abc123def456
Preview: https://gisthost.github.io/?abc123def456/session.html
```

## Requirements

### Output mode

1. The `--output` flag shall accept `html`, `gist`, and `public-gist` as valid values.
2. When `--output` is omitted, the tool shall default to `html` (existing behaviour).
3. When `--output html` is specified, the tool shall write the rendered HTML to a local file (existing behaviour unchanged).
4. When `--output gist` is specified, the tool shall publish the rendered HTML as a new secret GitHub Gist.
5. When `--output public-gist` is specified, the tool shall publish the rendered HTML as a new public GitHub Gist.
6. If `--output` is given an unrecognised value, then the tool shall exit with a non-zero status and display the list of valid values.

### Publishing behaviour

7. When publishing to a Gist, the tool shall not write any local HTML file.
8. When a Gist is created successfully, the tool shall print a `Gist:` line containing the Gist URL and a `Preview:` line containing the gisthost preview URL to stdout.
9. The gisthost preview URL shall be constructed as `https://gisthost.github.io/?{gist_id}/{filename}`.
10. The Gist filename shall be derived from the session name by the same logic used for the local HTML output filename.
11. The tool shall always create a new Gist; it shall never update an existing Gist.

### Authentication

12. The tool shall delegate Gist creation to the GitHub CLI (`gh`).
13. If `gh` is not found in `PATH`, then the tool shall exit with a non-zero status and a message directing the user to install and authenticate the GitHub CLI via `gh auth login`.
14. If `gh` exits with a non-zero status, then the tool shall forward `gh`'s error output and exit with a non-zero status.

## Implementation Decisions

### Flag reconciliation

The existing `-o / --output` flag takes a file path. It is repurposed as the mode selector (`html`, `gist`, `public-gist`). The explicit output path override moves to a new `--output-path` flag; the stdout shorthand (`--output -`) becomes `--output-path -`.

### New `gist` package

Introduce an internal `gist` package with a single exported function:

```
Publish(html []byte, filename string, public bool) (gistURL, previewURL string, err error)
```

This package owns the `gh` invocation and URL construction, keeping the dependency isolated from `main`. The `gh` runner is injected via an interface to allow testing without a real `gh` binary.

### `gh` invocation

`gh gist create --filename <name>.html [--public] -` with the rendered HTML piped to stdin. The Gist URL is parsed from `gh`'s stdout (it prints the full URL on success). The Gist ID is extracted from that URL to construct the gisthost preview URL.

### Renderer pipeline for gist mode

When `--output gist` or `--output public-gist` is specified, `execute()` renders into a `bytes.Buffer` instead of a file, then passes the buffer contents to `gist.Publish`. No temp file is written.

## Testing Decisions

**`gist` package** — unit tests with a fake `gh` runner (injected interface):
- Successful secret publish: verify correct `gh` arguments, correct URL parsing, correct gisthost URL construction.
- Successful public publish: verify `--public` flag is passed to `gh`.
- `gh` not found: verify error message contains install instructions.
- `gh` non-zero exit: verify `gh`'s stderr is surfaced in the returned error.

**`main` / integration** — extend the existing integration test to cover `--output gist` with a stubbed `gh`, asserting no local file is created and both URLs are printed to stdout.

No tests run against real GitHub in CI.

## Verification

1. Run `relic --output gist session.jsonl`.
   - Confirm no `.html` file is written locally.
   - Confirm `Gist:` and `Preview:` URLs are printed to stdout.
   - Open the preview URL in a browser and confirm the session renders correctly.
   - Confirm the Gist is secret (not visible on the GitHub profile's public gist list).

2. Run `relic --output public-gist session.jsonl`.
   - Confirm the Gist is public (visible on the GitHub profile's public gist list).

3. Remove `gh` from `PATH` and run `relic --output gist session.jsonl`.
   - Confirm a clear error message referencing `gh auth login` is printed and the exit code is non-zero.

4. Run `relic --output bad-value session.jsonl`.
   - Confirm the valid values are listed and the exit code is non-zero.

## Out of Scope

- Updating or replacing an existing Gist.
- Accepting a pre-rendered `.html` file as input for publishing.
- Token or credential management within `relic` itself.
- Opening the preview URL automatically in the browser after publish.

## Further Notes

- `relic`'s rendered HTML is already fully self-contained (no external resource references), so no link-fixing JavaScript injection is needed — unlike simonw's `claude-code-transcripts`, which injects a script to fix relative links when served via gisthost.
- `gh gist create` reference: https://cli.github.com/manual/gh_gist_create
- gisthost preview URL format observed from simonw's tool: `https://gisthost.github.io/?{gist_id}/{filename}`.
