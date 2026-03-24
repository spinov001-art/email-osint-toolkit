# 📧 Email OSINT Toolkit

> Email intelligence — breach checking, domain validation, reputation scoring. Uses free APIs (HIBP, Hunter, EmailRep).

## Quick Start

```python
import requests

email = "test@example.com"

# Check email reputation (free, no auth)
rep = requests.get(f"https://emailrep.io/{email}").json()
print(f"Email: {email}")
print(f"Reputation: {rep.get('reputation', 'unknown')}")
print(f"Suspicious: {rep.get('suspicious', False)}")
print(f"Details: {rep.get('details', {}).get('deliverable', 'unknown')}")
```

## Features

| Script | What It Does |
|--------|-------------|
| `email_rep.py` | Check email reputation via EmailRep.io |
| `breach_check.py` | Check HIBP for data breaches |
| `domain_verify.py` | Verify email domain (MX, SPF, DKIM) |
| `bulk_validate.py` | Validate 1000+ emails from CSV |
| `disposable_check.py` | Detect disposable/temp email addresses |

## Free APIs Used

- **EmailRep.io** — Email reputation (free, no auth)
- **Have I Been Pwned** — Breach database
- **Hunter.io** — Email verification (free tier: 25/mo)
- **DNS lookup** — MX/SPF/DKIM validation

## Related Projects

- [whois-lookup-tools](https://github.com/spinov001-art/whois-lookup-tools) — Domain OSINT
- [python-security-tools](https://github.com/spinov001-art/python-security-tools) — Security scripts
- [awesome-free-apis-2026](https://github.com/spinov001-art/awesome-free-apis-2026) — 100+ free APIs

## 📫 Custom OSINT & Security Tools

**Email:** Spinov001@gmail.com | **Portfolio:** [spinov001-art.github.io](https://spinov001-art.github.io)

## License

MIT
