# 7. Wordlists

A **wordlist** is a text file with one name per line. DIRB's lists are usually in `/usr/share/dirb/wordlists/`.

```bash
ls /usr/share/dirb/wordlists/
dirb http://127.0.0.1:8000/ /usr/share/dirb/wordlists/big.txt
```

Start with `common.txt` (the default). Use `big.txt` when you need wider coverage and can wait longer.

Make your own list:

```bash
printf "admin\nbackup\nconfig\nsecret\n" > mylist.txt
dirb http://127.0.0.1:8000/ mylist.txt
```

---

[Previous](06-reading-results.md) | [Index](README.md) | [Next](08-common-options.md)
