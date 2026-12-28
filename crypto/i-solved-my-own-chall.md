# I solved my own chall

- **Category:** OSINT / Crypto
- **Points:** 400
- **Author:** Qu1ck5h0t
- **Flag:** `idk{c0pP3rsm1th_o3ly_usef00l_iff_yo_a_d4m_Ghub_L4rp3r}`

## Challenge

> I made this really cool crypto chall that I solved but now I can't find it anywhere lololol

No files, no link — just that line. The "can't find it anywhere" is the whole clue: the author published something and then deleted it.

## Step 1 — OSINT

The author's handle, `Qu1ck5h0t`, is also his GitHub username. He keeps a writeup site in the repo `Qu1ck5h0t/qu1ck5h0t.github.io`. The commit history showed he added `ctf/writeups/writeup.html` and then deleted it 39 seconds later, about two hours before the CTF started.

Deleting a file in Git doesn't remove it — it's still in history:

```bash
git clone https://github.com/Qu1ck5h0t/qu1ck5h0t.github.io
cd qu1ck5h0t.github.io
git show 22c40b0:ctf/writeups/writeup.html > writeup.html
```

## Step 2 — Read the recovered writeup

The page is a mock writeup where the author "gives up" on his own RSA challenge. The text:

- `N` and `C` from a **2048-bit RSA** key — `N = p·q`, `C` is the encrypted flag.
- A line about using **"c********h's method"** — Coppersmith's method.
- "I'm just gonna take a peek at the key…" — one of the embedded screenshots shows **part of a prime**.

The flag isn't in the text; it's in the screenshots, which are embedded as base64 in the HTML:

```python
import re, base64
s = open("writeup.html").read()
for i, (ext, d) in enumerate(re.findall(r'data:image/(\w+);base64,([A-Za-z0-9+/=]+)', s), 1):
    open(f"img{i}.{ext}", "wb").write(base64.b64decode(d))
```

## Step 3 — Coppersmith

The author redacted only the last ~46% of a prime `q`, leaving the top ~54% visible. Coppersmith's method recovers the small unknown root when you know enough of the high bits of a factor: set `q = known_high_bits + x`, solve for the small `x` via LLL, and confirm `N % q == 0`. With `q` known, build the private key and decrypt `C`. SageMath's `small_roots()` does the heavy lifting.

The script decrypts to:

```
b'idk{c0pP3rsm1th_o3ly_usef00l_iff_yo_a_d4m_Ghub_L4rp3r}'
```

Submit what's between the quotes.

## Flag

```
idk{c0pP3rsm1th_o3ly_usef00l_iff_yo_a_d4m_Ghub_L4rp3r}
```

## Takeaways

- **Deleting a secret from Git doesn't remove it.** A leaked key or password has to be rotated, not just deleted.
- **Partial redaction of an RSA prime is no redaction.** With roughly half of one prime's bits, Coppersmith's method gives you the rest of the key in polynomial time.
