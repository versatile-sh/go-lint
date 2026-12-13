# Contributing to go-lint

Thank you for helping. Build, test and run commands are in the [README](README.md). Open an issue before a large change, keep a pull request to one concern, and make sure the checks in the README pass locally.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Outside contributors

The maintainers listed in [CODEOWNERS](.github/CODEOWNERS) merge their own pull requests once `mise run check` is green and the change is proven; they do not review each other, and they use the short [template](.github/PULL_REQUEST_TEMPLATE.md). Everyone else follows these rules.

1. **Issue first.** Open an issue (bug or feature) and wait until a maintainer labels it `status: ready`. A pull request for an issue that is not `status: ready` is closed with a pointer back to the issue. Typo and docs-only fixes are exempt.
2. **Open the pull request** with the [outside template](.github/PULL_REQUEST_TEMPLATE/outside.md): add `?template=outside.md` to the compare URL. The `contributor-gate` check reads the body and fails when the `Closes #N` line, a section or the AI disclosure is missing, when it has more than two commits, or when the issue is not `status: ready`.
3. **Evidence.** The pull request states:
   - the intention: the problem, for whom, and what the change guarantees;
   - how the change was found: where you looked, why you looked there, the decision and the alternatives you rejected, with the numbers that rejected them;
   - proof: a test that fails before and passes after, and output identical to before except where intended. An analyzer change adds fixtures under `testdata/` that show the finding and the case it must not report;
   - an independent review done before opening, with its findings.
4. **Review.** A maintainer reviews before merge, and every comment is acted on or answered. A pull request without proof, or without a reply for 14 days after a maintainer asked for one, is closed; it can be reopened when the proof is there.

### What needs an accepted issue first

Anything outside the table below changes through a normal pull request that follows the rules above. These areas change only when an accepted issue (`status: ready`) names them and says why; the `contributor-gate` check warns when a pull request touches one:

| Area | Why it is protected |
| --- | --- |
| `mise.toml` | The pinned toolchain and the check command |
| `golangci/shared.yml` | The shared config every repository generates its lint config from |
| `.golangci.yml, .golangci-fast.yml, .revive.toml` | This repository own generated lint config |
| `LICENSE` | The licence text |
| `.github/` and `tools/` | Workflows, templates and ownership, and the gate scripts |

### AI assistance

Disclose any AI assistance in the pull request: the tool, which parts, and that you verified every line. You are responsible for everything you submit. The Intention and How this was found sections are written by you, not by a model; AI text anywhere else is marked as a quote block. A pull request that reads as autonomous or unreviewed AI output is closed, and repeated cases lose the right to contribute. Maintainer replies follow the shared [saved replies](https://github.com/versatile-sh/.github/blob/main/SAVED_REPLIES.md).

### Checks on the gate

`mise run pr-body:test` runs the tests of `tools/pr-body-check.sh`, the script behind the `contributor-gate` check.

## Security

Do not open a public issue for a vulnerability; follow [SECURITY.md](SECURITY.md).

## Licence

go-lint is published under the MIT License. By submitting a contribution you agree that it is licensed under the same terms. No contributor licence agreement is required.
