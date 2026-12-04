# 8. Common options

| Option | What it does | Example value |
|---|---|---|
| `-X` | Add file extensions to each word | `-X .txt,.php` |
| `-o` | Save results to a file | `-o results.txt` |
| `-r` | Do not scan inside found folders | `-r` |
| `-z` | Wait between requests (milliseconds) | `-z 200` |
| `-N` | Ignore a status code | `-N 403` |
| `-S` | Do not print each word being tested | `-S` |
| `-i` | Ignore upper/lower case | `-i` |
| `-a` | Set the browser name (User-Agent) | `-a "MyTest/1.0"` |

Find the lab's text file:

```bash
dirb http://127.0.0.1:8000/ -X .txt
```

Gentle scan with saved output:

```bash
dirb http://127.0.0.1:8000/ -r -z 200 -o results.txt
```

---

[Previous](07-wordlists.md) | [Index](README.md) | [Next](09-logins-and-proxies.md)
