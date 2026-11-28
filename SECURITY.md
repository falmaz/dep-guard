# Security Policy

## Supported Versions

Security fixes are provided for the latest minor release of `dep-guard`:

| Version | Supported |
| :--- | :--- |
| `0.3.x` | Yes |
| `< 0.3.0` | No |

## Reporting a Vulnerability

Because `dep-guard` parses untrusted lockfiles, binary font files (`.ttf`, `.otf`, `.woff`), and runs inside coding-agent hooks and CI pipelines, we take security reports seriously (e.g., command injection, path traversal, malicious binary parser crashes, or hook escape issues).

**Please do not report security vulnerabilities in public GitHub issues.**

Instead, report them privately using GitHub Security Advisories:
- https://github.com/falmaz/dep-guard/security/advisories/new

### What to Include
- Description of the vulnerability and potential impact
- Minimal reproduction steps or sample input file
- Affected version (`dep-guard` commit/tag, Python version, OS)

### Response Expectations
- Initial acknowledgement within **72 hours**
- Status update and remediation plan once confirmed
- Coordinated disclosure after a patched release is published
