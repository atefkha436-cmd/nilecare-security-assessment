# NileCare — Web Application Security Assessment

Final penetration testing project by **Atef Khaled** (Edrak For AI, Tips Hindawi internship).

- **Target:** NileCare, a school and medical services web application
- **Main tool:** Burp Suite Professional
- **Full write-up:** [REPORT.md](REPORT.md)

| # | Finding | Category | Severity |
|---|---------|----------|----------|
| 1 | Illogical dates and negative IDs accepted | Input validation / logic | Medium |
| 2 | Stored XSS in reviews and booking notes | Cross-site scripting | High |
| 3 | Token and session data exfiltration | Sensitive data exposure | High |
| 4 | `null` Origin / Referer accepted | CORS / header validation | Medium |
| 5 | Admin account takeover | Broken authentication | Critical |

This is a sanitized version: screenshots, hostnames, IP addresses, account emails, tokens and working payloads are removed.
Testing techniques described here must only be used on systems you are authorized to test.
