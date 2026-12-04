# 10. False results (advanced)

Some servers reply "200 Found" even for pages that do not exist. Then DIRB reports many things that are not real.

How to check:

1. Open a nonsense address such as `/zzqx123`.
2. If you get a normal page instead of 404, expect false results.
3. Compare the `SIZE` values. Many results with the same size are suspicious.
4. Verify important results by hand.

Other options:

- `-v` also shows "not found" replies.
- `-f` fine-tunes 404 detection.
- `-w` continues scanning despite warnings.

DIRB is simple but slow compared with newer tools. After learning it, try **ffuf** or **Gobuster**, which give more speed and filtering control.

---

[Previous](09-logins-and-proxies.md) | [Index](README.md) | [Next](11-defence-and-reporting.md)
