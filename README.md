# Web Application Security Lab

Codomax Digital Solutions – Internship, Module 03
Author: Usha Nandhini C

## Objectives

1. Understand how web applications work: HTTP, cookies, sessions, authentication/authorization.
2. Study the OWASP Top 10 vulnerabilities and their prevention.
3. Perform a hands-on SQL injection exercise in an authorized training lab (PortSwigger Web Security Academy).

## Contents

| File | Description |
|------|-------------|
| notes/web-app-security-notes.pdf | Learning notes: HTTP basics, OWASP Top 10, SQLi, XSS, CSRF, secure coding |
| screenshots/ | Evidence screenshot from the solved lab |

## Lab Performed

**Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
**Platform:** PortSwigger Web Security Academy (authorized training environment)
**Result:** Solved — bypassed a category filter using `' OR 1=1--` to retrieve all products instead of only the filtered category.
**OWASP category:** A03:2021 – Injection

## Findings

| # | Finding | Risk | Mitigation |
|---|---------|------|------------|
| 1 | Unsanitized input concatenated into SQL WHERE clause | High | Use parameterized queries / prepared statements |

## Ethics & Legal Note

Testing was performed only on PortSwigger's intentionally vulnerable training application, built for this purpose. No unauthorized targets were tested.

## Key Learning

- SQL injection lets an attacker alter a query's logic using crafted input.
- Parameterized queries prevent this by treating input strictly as data.
- Real-world testing must always stay within an authorized scope.
