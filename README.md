# gh-failfocus

Find the useful error in a failed GitHub Actions run.

```text
$ gh failfocus 123456789 -R owner/repo
Run: https://github.com/owner/repo/actions/runs/123456789
Likely error: E   AssertionError: assert 403 == 401
Job: tests
Step: Run pytest
Log: https://github.com/owner/repo/actions/runs/123456789/job/987654321
Try locally: pytest tests/test_auth.py::test_expired_token
```

The extension reads failed-step logs, ranks recognizable errors above generic exit-code messages, and prints a local command only when it recognizes a pytest, Vitest, or Jest test failure. It does not send logs to an AI service.

## Requirements

- GitHub CLI (`gh`), signed in to the relevant GitHub host
- Node.js 20 or newer
- Bash for the extension launcher (Git for Windows includes Bash)

## Install

From a published repository named `gh-failfocus`:

```sh
gh extension install OWNER/gh-failfocus
```

For a local checkout:

```sh
gh extension install .
```

The root `gh-failfocus` launcher must have its executable Git bit set. On Windows, after adding the file to Git, run `git update-index --chmod=+x gh-failfocus` before committing.

## Usage

```sh
gh failfocus 123456789
gh failfocus 123456789 -R owner/repo
gh failfocus 123456789 --attempt 2 --json
```

For an offline log file or a quick demo:

```sh
node src/cli.js --log-file failed.log
node src/cli.js --log-file failed.log --json
```

The command reads GitHub Actions metadata and failed-step logs through `gh run view`. It does not modify runs, repositories, or local project files. The log URL points to the job when GitHub includes a job URL in the metadata; otherwise it points to the run. Do not share output without reviewing it if your CI logs may contain sensitive text.

## Scope

This first release recognizes common Python, JavaScript, and TypeScript error lines. It makes no claim to find the true root cause in every log. Local commands are suggestions, and may require the same environment, dependencies, or setup as CI. If no specific error is recognized, the command says so and leaves the run URL for inspection.

## Development

No package install is needed:

```sh
node --test
node src/cli.js --help
```

The code is available under the MIT license.
