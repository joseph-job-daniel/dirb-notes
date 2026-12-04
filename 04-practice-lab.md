# 4. Practice lab

Build a tiny website on your own computer. You need Python 3.

```bash
mkdir -p dirb-lab/admin dirb-lab/backup
cd dirb-lab
echo "home" > index.html
echo "admin page" > admin/index.html
echo "backup page" > backup/index.html
echo "demo settings" > config.txt
python3 -m http.server 8000 --bind 127.0.0.1
```

Leave this terminal open. `127.0.0.1` means "this computer only". Press `Ctrl + C` to stop the server later.

---

[Previous](03-install.md) | [Index](README.md) | [Next](05-first-scan.md)
