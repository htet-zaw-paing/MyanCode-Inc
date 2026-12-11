# MYANCODE INC.

## SECURITY & VULNERABILITY DISCLOSURE POLICY

**Document Reference:** MC-SEC-VDP-2026-V1  
**Effective Date:** December 12, 2026  
**Organization:** MyanCode Inc. (https://www.myancode.com), Yangon, Republic of the Union of Myanmar  
**Security Contact:** hello@myancode.com  

---

### 1. PURPOSE AND COMMITMENT

MyanCode Inc. (**"MyanCode"**) is committed to maintaining the confidentiality, integrity, and availability of our digital platforms, client infrastructure, and software products. We recognize the vital role that independent security researchers, developers, and customers play in identifying potential vulnerabilities. This policy establishes the official protocol for responsibly reporting security issues affecting MyanCode properties.

### 2. SUPPORTED PROPERTIES AND SCOPE

#### 2.1 In-Scope Assets
The following properties are actively monitored and eligible for security vulnerability reports:

| Asset / Platform | Scope Details | Status |
| :--- | :--- | :--- |
| **Primary Web Platform** | `https://www.myancode.com` and official public endpoints | Supported |
| **Community & Marketplace** | `https://www.myancode.com/marketplace/` | Supported |
| **Official Mobile Releases** | Latest official signed Android APK distributed via MyanCode Releases | Supported |
| **Commercial Templates** | Current production releases of MyanCode templates and modules | Supported |

#### 2.2 Out-of-Scope Activities and Findings
To protect our infrastructure and users, the following activities are **strictly prohibited** and out of scope:
* Denial-of-Service (DoS), Distributed Denial-of-Service (DDoS), or resource-exhaustion attacks;
* Automated high-volume vulnerability scanning, brute-forcing, or credential stuffing;
* Social engineering, phishing, pretexting, or physical attacks against MyanCode personnel, founders, contractors, or clients;
* Modifying, deleting, exfiltrating, or accessing data belonging to other users without explicit authorization;
* Vulnerabilities in third-party services, upstream hosting providers, or unsupported/deprecated software versions;
* Missing non-critical HTTP security headers or theoretical findings without a demonstrable security impact.

### 3. HOW TO REPORT A VULNERABILITY

**CRITICAL: DO NOT REPORT SECURITY VULNERABILITIES THROUGH PUBLIC GITHUB ISSUES, PULL REQUESTS, OR PUBLIC DISCUSSIONS.**

If you discover a potential security vulnerability, please submit a private report immediately via electronic mail:

* **Email:** `hello@myancode.com`
* **Subject Line:** `[SECURITY REPORT] <Brief Summary of Vulnerability>`

#### 3.1 Required Report Details
To assist our engineering team in rapidly triaging and reproducing the issue, please include:
1. A clear, technical description of the vulnerability and its potential impact;
2. The affected URL, endpoint, API route, or software version;
3. Step-by-step instructions to reproduce the issue (Proof of Concept, screenshots, or sanitized HTTP request/response logs);
4. Any suggested remediation or mitigation steps, if applicable.

### 4. RESPONSE TIMELINES AND DISCLOSURE PROTOCOL

Upon receipt of a valid security report, MyanCode Inc. commits to the following target response schedule:

* **Initial Acknowledgment:** Within **48 business hours** of receipt.
* **Triage & Validation:** Within **5 business days**, our security team will confirm reproducibility and assign a severity classification.
* **Remediation:** Confirmed vulnerabilities will be prioritized and patched based on severity, with status updates communicated to the reporter throughout the process.
* **Coordinated Disclosure:** Reporters must maintain strict confidentiality regarding the vulnerability until MyanCode confirms in writing that a fix has been deployed and verified across production systems.

### 5. GOOD-FAITH RESEARCH (SAFE HARBOR)

MyanCode Inc. will not initiate legal action or refer a matter to law enforcement against security researchers who conduct testing in good faith and in strict accordance with this policy, provided that the researcher:
1. Makes every reasonable effort to avoid privacy violations, service disruption, and data destruction;
2. Tests strictly against accounts they own or have explicit written permission to access;
3. Reports discovered vulnerabilities promptly and privately without public disclosure prior to remediation; and
4. Does not attempt to extort, ransom, or demand compensation in exchange for vulnerability details.

---

Copyright (c) 2026 MyanCode Inc. All Rights Reserved.