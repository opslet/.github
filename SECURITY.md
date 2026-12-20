# Security Policy

## Supported Versions

Only the latest release and the default branch of each repository under the `opslet` organization receive security fixes.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues or pull requests.**

Because `opslet` components provide remote command execution, file transfer, and control-plane capabilities, responsible private disclosure is essential. Please report suspected vulnerabilities via either:

1. **GitHub Private Vulnerability Reporting** (preferred):
   Open a private security advisory in the affected repository (`https://github.com/opslet/<repo>/security/advisories/new`).
2. **Email**:
   `ztj1993@gmail.com`

### What to Include

- Affected repository, version / git commit, and environment (OS, architecture, runtime or build profile)
- Clear description of the vulnerability and potential impact
- Minimal reproduction steps or proof-of-concept
- Any suggested mitigation or patch (optional)

### Response Process

- We will review and respond to valid reports on a best-effort basis.
- Confirmed vulnerabilities will be fixed privately and disclosed with a security advisory once a patched release is available.
