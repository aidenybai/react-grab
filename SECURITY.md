# Security Policy

## Supported Versions

Security fixes are released for the latest published version of each package in this repository (`react-grab`, `grab`, `@react-grab/cli`). Please upgrade to the latest version before reporting.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

Instead, email **aiden@million.dev** with:

- A description of the vulnerability and its impact
- The affected package(s) and version(s)
- Steps to reproduce, or a proof of concept
- Any suggested fix, if you have one

You should receive an acknowledgement within 72 hours. We'll keep you updated as we investigate and work on a fix, and will credit you in the release notes unless you'd prefer to remain anonymous.

## Scope

React Grab is a development tool and is intended to run only in local development environments. Issues that require React Grab to be deployed to production, or that depend on an already-compromised machine, are generally out of scope.

In scope:

- Code execution, data exfiltration, or privilege escalation through the `react-grab` runtime, `grab`, or `@react-grab/cli`
- Supply chain issues affecting published packages or release workflows
- The browser extension (`apps/web-extension`)
