# Security policy

## Reporting a vulnerability

Report a vulnerability privately through GitHub: open the repository **Security** tab and choose **Report a vulnerability** (private vulnerability reporting, under `security/advisories`). Do not open a public issue for it.

Include the affected version, the steps to reproduce and the impact you observed. You get an acknowledgement, and a fix or a decision is shared with you before any public disclosure.

## Supported versions

Fixes land on `main` and ship in the next tag. Only the latest tag is supported.

## Scope

go-lint runs analyzers over Go source you point it at and writes a golangci-lint configuration. It does not execute the code it analyzes. Treat a configuration or analyzer you did not write like any other code you run.
