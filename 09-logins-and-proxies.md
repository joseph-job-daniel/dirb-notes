# 9. Logins and proxies (advanced)

Use these only with accounts you are allowed to use. Replace the sample values.

```bash
# Site with a browser pop-up login (HTTP authentication)
dirb http://TARGET/ -u username:password

# Site where you are logged in with a session cookie
dirb http://TARGET/ -c "SESSIONID=your_value"

# Add a custom header
dirb http://TARGET/ -H "Authorization: Bearer YOUR_TOKEN"

# Send traffic through Burp Suite to inspect it
dirb http://TARGET/ -p 127.0.0.1:8080
```

---

[Previous](08-common-options.md) | [Index](README.md) | [Next](10-false-results.md)
