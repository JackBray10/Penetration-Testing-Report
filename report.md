# Web Application Penetration Test Report

**Engagement type:** Black-box penetration test (lab environment)
**Target:** Intentionally vulnerable training web service
**Author role:** Group lead / exploitation

> **Sanitised portfolio version.** Payloads, recovered credentials, flag values and
> exact privilege-escalation triggers have been intentionally removed. Findings are
> described by category, impact and remediation.

---

## 1. Executive Summary

A black-box assessment of the target web service identified a chain of weaknesses
that, combined, allowed an external attacker to move from no access to full
administrative (root) control of the system with low effort and basic tooling.

The chain began with **sensitive information exposed in publicly accessible files**,
which leaked an account name and material that could be used to recover valid
credentials. Those credentials unlocked an administrative interface containing a
**command feature that did not safely validate input**, allowing system commands to
be run on the host. From that foothold, a **misconfigured privileged binary** was
used to escalate to root, after which **persistence** could be established so access
would survive partial fixes.

### Areas of weakness

- Sensitive files exposed through poor use of `robots.txt` and test directories
- Poor data-handling practices (secrets recoverable from public resources)
- Insufficient input validation and command controls
- Weak control over privileged system binaries
- Insufficient restriction of privileged operations

### Overall risk rating: **HIGH** (very likely × severe)

Exploitation required only a low skill level, was repeatable and reliable, and
resulted in complete system compromise with the potential for long-term,
low-visibility access.

---

## 2. Scope and Objectives

The client requested a comprehensive black-box test of a new system before
deployment to their web environment. Objectives were to evaluate overall resilience,
identify the host, exposed services and vulnerabilities, and locate two hidden flags
with no prior knowledge of the environment.

**Out of scope:** denial-of-service, social engineering, and physical attacks. All
testing was conducted within the agreed rules of engagement in an isolated network.

---

## 3. Methodology

| Phase | Activity | Tooling |
|-------|----------|---------|
| Reconnaissance | Host discovery, port/service/OS identification | `nmap` |
| Enumeration | Vulnerability scanning; web & directory discovery | Nessus, Nikto, Skipfish, DIRB, Gobuster |
| Analysis | Reviewing exposed content and recovering data | CyberChef |
| Exploitation | Gaining an authenticated foothold and host access | (validated, details withheld) |
| Post-exploitation | Privilege escalation and persistence review | `ltrace`, `netcat` |

A multi-tool approach was used during enumeration to reduce false positives and
broaden coverage.

---

## 4. Technical Findings

Three TCP services were exposed on the target (SSH, HTTP, HTTPS), and two virtual
host names were discovered during enumeration. The system was identified as Linux-based.

### 4.1 Identified vulnerabilities

| Finding | CVSS | Severity | Reference |
|---------|:----:|:--------:|-----------|
| Unsupported runtime (end-of-life language version) | 10.0 | Critical | — |
| Command injection in admin interface | 8.8 | High | — |
| Insecure SUID binary (privilege escalation) | 7.8 | High | — |
| Weak/reversible encryption of stored data | 7.5 | High | — |
| Credentials & key material stored in plaintext | 5.3 | Medium | — |
| SSL: untrusted / self-signed / expired certificate | 6.5 | Medium | — |
| SSH Terrapin prefix-truncation weakness | 5.9 | Medium | CVE-2023-48795 |
| HTTP TRACE/TRACK methods enabled | 5.3 | Medium | CVE-2003-1567 et al. |
| Directory listing exposed | 4.3 | Medium | CWE-548 |
| ICMP timestamp disclosure | 2.1 | Low | CVE-1999-0524 |

### 4.2 Finding summaries

**Sensitive data exposure (broken access control).**
Publicly accessible files and test directories exposed an account name and the
material needed to recover a valid password. No authentication was required to reach
them. *Impact:* an attacker gains valid credentials to the application.
*Fix:* restrict access to sensitive directories, remove public test data, and keep
test environments off public-facing infrastructure.

**Weak encryption of stored data.**
Stored messages were protected with a reversible scheme and a recoverable key,
allowing plaintext (including a credential) to be recovered. *Impact:* confidential
data and secrets are exposed. *Fix:* use a strong, modern algorithm with proper key
management.

**Command injection.**
An authenticated admin feature passed user input to the operating system without
adequate validation, allowing system-level commands to run on the host and remote
access to be obtained. *Impact:* remote code execution and full interactive access.
*Fix:* strict input validation and sanitisation; avoid passing user input to the
shell; apply least privilege; consider removing the feature or gating it behind MFA
and IP allow-listing, with egress filtering to limit outbound connections.

**Insecure SUID binary (privilege escalation).**
A custom binary carried the SUID bit and relied on externally controllable
dependencies, enabling escalation to root. *Impact:* full system compromise.
*Fix:* remove unnecessary SUID bits, audit SUID binaries regularly, and enforce
least privilege.

**Persistence.**
With root access, a new privileged account could be created and reached over the
exposed SSH service, maintaining access even after some fixes. *Impact:* durable,
low-visibility access. *Fix:* restrict and monitor remote access; disable
unnecessary services; alert on new privileged accounts.

**Lower-severity findings.**
Unsupported runtime, SSL/TLS certificate issues, SSH Terrapin, HTTP TRACE/TRACK,
directory listing and ICMP timestamp disclosure were identified via scanning but not
exploited. See the table above for references.

---

## 5. Recommendations

1. **Remove public test data and environments.** Keep test servers and sample data
   off web-accessible and internet-facing infrastructure (principle of least exposure).
2. **Lock down the admin command feature.** Remove it if not needed; otherwise enforce
   strict input handling, MFA/IP allow-listing, and egress filtering.
3. **Fix privilege escalation.** Remove the SUID bit from the custom binary and audit
   all SUID binaries; apply least privilege across users, processes and binaries.
4. **Address scanning findings.** Upgrade the end-of-life runtime and outdated web
   server, replace the certificate, disable TRACE/TRACK, and turn off directory listing.

---

## 6. Conclusion

The combination of exposed secrets, weak input controls and a misconfigured
privileged binary made full compromise achievable quickly and reliably. The most
valuable remediations are reducing the attack surface (test data, admin feature) and
enforcing least privilege. Addressed together, these break the chain at multiple
points.
