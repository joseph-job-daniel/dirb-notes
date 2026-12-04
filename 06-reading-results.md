# 6. Reading results

Results from the practice lab:

```
+ http://127.0.0.1:8000/admin (CODE:301|SIZE:0)
+ http://127.0.0.1:8000/backup (CODE:301|SIZE:0)
+ http://127.0.0.1:8000/index.html (CODE:200|SIZE:5)
```

- `+` means something was found.
- `CODE` is the status code. `SIZE` is the reply size in bytes.
- Here `admin` and `backup` are folders. The `301` redirects to the address ending in `/`.

On some servers you will see `==> DIRECTORY:` instead. DIRB then scans inside that folder too, which is called **recursion**. This lab's Python server does not trigger it.

**Try it:** open each result in your browser and note what it contains.

---

[Previous](05-first-scan.md) | [Index](README.md) | [Next](07-wordlists.md)
