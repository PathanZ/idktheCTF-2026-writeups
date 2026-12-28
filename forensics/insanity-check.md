# Insanity Check

- **Category:** Misc / Forensics
- **Points:** 400
- **Author:** ___jason___
- **Flag:** `idk{` + the 208-bit binary string (submitted undecoded)

## Challenge

> Free points. Just read my handwriting.
> Flag format: `idk{...}`

Handout: a PNG of handwriting that reads `idk{fake_flag}`.

## The decoys

The "free points" framing is a trap. The image hid several layers, and most of them are dead ends:

- The handwriting `idk{fake_flag}` is a decoy.
- The **least significant bits** of the first pixels (R, G, B order) spell `ez_peasy` — a password.
- There's a **password-protected ZIP** embedded in the PNG's EXIF data (right after an embedded thumbnail). `ez_peasy` opens it and yields `qr_broken.png`.
- The **QR code** had its three finder squares and timing lines erased. Redrawing them made it scan as `https://idk-flags.world168158.workers.dev/`.
- The EXIF thumbnail has faint text the main image lacks: `/get-flag/17354671904`.
- Combining them, `https://idk-flags.world168158.workers.dev/get-flag/17354671904` serves `idk{s0rry_404_noT_f0und}`.

That last flag **and** the site's list of 10,000 flags are all decoys. The real flag is elsewhere.

## The real flag

There are **111 odd-looking bytes after the end of the PNG** (past `IEND`). The number from the thumbnail path, `17354671904`, is the key:

1. **XOR** the 111 trailing bytes with `17354671904`.
2. **Raw-DEFLATE decompress** the result.

That gives a 208-bit binary string. The accepted answer was `idk{` wrapped around that **binary string submitted as-is** — the ASCII decode of it (`take_a_step_back_and_relax`) was *rejected*.

## Flag

```
idk{<208-bit binary string>}
```
(submitted undecoded; the ASCII form was not accepted)

## Takeaways

- A "free points" challenge with a visible flag is almost always layered decoys. Here there were at least three dead ends before the real payload.
- Always check for data **after** `IEND` / `%%EOF`. Trailing bytes are a classic hiding spot.
- Submit exactly what's asked. Here the author wanted the raw binary string, not its decoded text — decoding it "helpfully" burned an attempt.
