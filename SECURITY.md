# Security Policy

Linkvec is a peer-to-peer network tunneling and encrypted mesh connectivity system maintained by **Mainvec Inc.** Security is foundational to our architecture, and we appreciate responsible reports from security researchers and users.

## Supported Versions

Security fixes are released for the latest version on the current release channel (`https://downloads.linkvec.com/releases/latest/latest.json`).

| Version | Supported |
| --- | --- |
| Latest release | Yes |
| Older releases | No — please upgrade to the latest release |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues or discussions.**

Report vulnerabilities privately through either of the following channels:

1. **GitHub Private Vulnerability Reporting (Preferred):**  
   https://github.com/mainvec/linkvec-feedback/security/advisories/new
2. **Email:**  
   Send details to **security@linkvec.com**.

### What to Include
- A clear description of the vulnerability and affected component (e.g. QUIC/TLS 1.3 key pinning, ServerLet/NetLet/BrokerMesh admission controls, daemon API auth, `linkvec-tun-helper`, `linkvec-relay`, `linkvec-broker`, Desktop WebView guard, or release installers).
- Step-by-step reproduction instructions or a minimal proof of concept.
- Affected Linkvec version, operating system, and install method.
- Your assessment of potential security impact and any suggested remediation.

## Response & Disclosure Timeline

We follow coordinated vulnerability disclosure (90-day standard window):

- **Acknowledgement:** Within **48 hours** of receipt.
- **Initial Triage & Severity Assessment:** Within **5 business days**.
- **Status Updates:** At least every **14 days** while remediation is in progress.
- **Public Disclosure:** Coordinated with the reporter once a fixed release is available.

## Verifying Official Releases

Official desktop installers and CLI/daemon binaries are published exclusively from `https://downloads.linkvec.com`:

- **SHA-256 + ECDSA P-256 Checksums:** Every release includes `checksums.txt` and `checksums.txt.sig`, verified fail-closed by `https://downloads.linkvec.com/install.sh` and `https://downloads.linkvec.com/install.ps1`.
- **macOS:** Signed with Mainvec Inc. Developer ID Application certificate (`com.linkvec.desktop`, `com.linkvec.cli`, `com.linkvec.linkvecd`, `com.linkvec.tun-helper`), hardened runtime, and Apple notarized/stapled (`spctl --assess -vvv`).
- **Windows:** Authenticode signed and timestamped (`signtool verify /pa /v`). Upstream `wintun.dll` retains its WireGuard/WHQL driver signature.
