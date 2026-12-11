<div align="center">
  <img src="https://www.myancode.com/favicon.png" alt="MyanCode Logo" width="88">

  <h1>Security Policy</h1>

  <p><strong>Vulnerability Disclosure & Security Assurance.</strong></p>

  <p>
    Protecting MyanCode infrastructure, client platforms, and community data.
    <br>
    Responsible reporting. Rapid remediation.
  </p>

  <p>
    <a href="https://www.myancode.com">Website</a> ·
    <a href="https://www.myancode.com/legal/#privacy-policy">Privacy Policy</a> ·
    <a href="mailto:hello@myancode.com">Security Contact</a>
  </p>

  <img src="https://img.shields.io/badge/DOC%20REF-MC--SEC--2026--V1-111111?style=for-the-badge" alt="Document Reference">
  <img src="https://img.shields.io/badge/DISCLOSURE-PRIVATE%20ONLY-111111?style=for-the-badge" alt="Disclosure: Private Only">
  <img src="https://img.shields.io/badge/SLA-48H%20ACK-111111?style=for-the-badge" alt="SLA: 48h Ack">
</div>

---

## Scope & Supported Assets

MyanCode Inc. maintains active security monitoring and patch management across our production platforms and official releases.

| Asset / Service | Scope | Security Support Status |
| :--- | :--- | :--- |
| **MyanCode Production Website** | `https://www.myancode.com` | Active — Full Monitoring & Patching |
| **APIs & Edge Infrastructure** | `myancode.com` endpoints & proxies | Active — Full Monitoring & Patching |
| **MyanCode Android Application** | Latest official GitHub Release (`v1.2.x+`) | Active — Latest Version Only |
| **Commercial Templates & Packages** | Current active releases | Active — Supported Releases |
| **Legacy / Deprecated Releases** | Older archived builds | Unsupported — Please Upgrade |

---

## Reporting a Vulnerability

**Do not open a public GitHub Issue, Pull Request, or social media post for suspected security vulnerabilities.** Public disclosure before remediation puts users and client systems at unnecessary risk.

To report a vulnerability privately:

- **Direct Email** — Send a detailed report to `hello@myancode.com` with the subject line `[SECURITY REPORT] Brief Summary of Issue`.
- **GitHub Private Reporting** — If enabled on this repository, use the **Security → Advisories → Report a vulnerability** workflow.

### Required Report Details

To help our engineering team reproduce and resolve the issue quickly, please include:

- **Target & Location** — Exact URL, endpoint, application version, or repository path affected.
- **Vulnerability Classification** — e.g., XSS, CSRF, SSRF, Broken Access Control, RLS bypass, Authentication flaw, or Sensitive Data Exposure.
- **Reproduction Steps** — Clear, numbered step-by-step instructions or a minimal proof-of-concept (PoC).
- **Impact Assessment** — Practical security impact and potential attack scenario.
- **Supporting Evidence** — Non-destructive screenshots, sanitized HTTP request/response logs, or video capture.

---

## Response & Remediation Timelines

We treat all verified vulnerability reports with priority according to severity.

| Milestone | Target SLA |
| :--- | :--- |
| **Initial Acknowledgment** | Within 48 hours of receipt |
| **Triage & Severity Validation** | Within 3–5 business days |
| **Critical / High Remediation** | Immediate hotfix prioritized (target: 7–14 days) |
| **Medium / Low Remediation** | Scheduled in upcoming release cycle (target: 30 days) |
| **Coordinated Disclosure** | Only after fix verification and mutual written agreement |

---

## Rules of Engagement & Safe Harbor

MyanCode Inc. will not pursue legal action against security researchers who act in good faith and strictly follow these rules:

- **No Data Exfiltration** — Do not access, download, modify, or delete data belonging to other users or clients. Use only test accounts you own.
- **No Service Disruption** — Do not perform Denial-of-Service (DoS/DDoS), volumetric stress testing, or automated aggressive scanning that degrades platform performance.
- **No Social Engineering** — Do not conduct phishing, vishing, physical intrusion, or social engineering against MyanCode personnel, developers, or clients.
- **Confidentiality** — Keep all details of the vulnerability strictly confidential until MyanCode confirms remediation and approves disclosure.

---

## Out of Scope

The following findings are generally considered out of scope unless paired with a demonstrable, high-impact exploit:

- **Automated Scanner Noise** — Generic reports without verified exploitability (e.g., missing non-critical security headers or SSL/TLS cipher preferences).
- **Rate Limiting on Non-Critical Forms** — Lack of strict rate limiting on non-sensitive public forms without measurable abuse impact.
- **Third-Party Platforms** — Vulnerabilities residing solely within third-party infrastructure providers (e.g., GitHub, Cloudflare, Vercel, Supabase) should be reported directly to those vendors.
- **Self-XSS & Theoretical Bugs** — Issues requiring improbable user interaction or physical access to an unlocked device.

---

## Connect With Security

<div align="center">
  <a href="mailto:hello@myancode.com?subject=%5BSECURITY%20REPORT%5D%20Vulnerability%20Disclosure">
    <img src="https://img.shields.io/badge/REPORT%20PRIVATELY-hello%40myancode.com-111111?style=for-the-badge&logo=gmail&logoColor=white" alt="Report Vulnerability">
  </a>
  <a href="https://www.myancode.com/legal/#privacy-policy">
    <img src="https://img.shields.io/badge/PRIVACY-POLICY-111111?style=for-the-badge" alt="Privacy Policy">
  </a>
  <a href="https://www.myancode.com">
    <img src="https://img.shields.io/badge/WEBSITE-myancode.com-111111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website">
  </a>
</div>

---

<div align="center">
  <sub>© 2026 MyanCode Inc. All rights reserved.</sub>
  <br>
  <sub>Design. Develop. Dominate.</sub>
</div>
