# Web Application Penetration Test — Lab Engagement

A black-box penetration test of an intentionally vulnerable training machine,
carried out as a university group project and written up as a formal client-style
report. This repository contains the **sanitised portfolio version** of that report.

## What this demonstrates

- Running a structured engagement end to end: reconnaissance → enumeration →
  exploitation → post-exploitation → reporting
- Mapping findings to a **CVSS-based risk matrix** and communicating them to both
  technical and non-technical audiences
- Writing clear, prioritised **remediation advice** tied to each finding
- Hands-on use of standard tooling: `nmap`, Nessus, Nikto, Skipfish, DIRB,
  Gobuster, CyberChef, `ltrace`, `netcat`

## My role

I led the group and was responsible for the exploitation phase. I also contributed
to enumeration and co-wrote the findings and remediation sections.

## Scope

A single black-box target in an isolated lab network. DoS, social engineering and
physical attacks were out of scope. The objective was to assess overall resilience
and locate two hidden flags with no prior knowledge of the system.

## A note on detail

This is a **deliberately sanitised** version. Working exploit payloads, recovered
credentials, captured flags and exact privilege-escalation triggers have been left
out on purpose — the target is a publicly available training machine, and
publishing a full walkthrough would spoil it for others and isn't good practice.
The report instead describes each weakness by **category, impact and fix**, which
is what matters in a real engagement.

## Contents

- [`report.md`](report.md) — the sanitised assessment report

---

*Lab/CTF engagement for educational purposes. All testing was authorised and
conducted within an isolated environment.*
