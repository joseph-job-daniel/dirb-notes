# 11. Defence and reporting

**How to protect a website:**

- Remove old backups and test files from the server.
- Require login and permission checks on private pages. Hiding a URL is not security.
- Turn off directory listing.
- Limit request rates and watch logs for many 404 errors.

**How to report a finding:**

| Item | Example |
|---|---|
| What was found | `/config.txt` is publicly readable |
| How | `dirb <URL> -X .txt` |
| Risk | May expose settings or passwords |
| Fix | Remove it from the web folder or restrict access |

---

[Previous](10-false-results.md) | [Index](README.md) | [Next](12-quick-reference.md)
