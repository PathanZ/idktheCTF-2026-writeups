# Come on.. not Island Man again!

- **Category:** Forensics
- **Points:** 300
- **Author:** zemi
- **Flag:** `idk{41n7_n0_w4y_th3_b1g_5te1n_c0mm1t3d}`

## Challenge

> Investigate the PDF for hidden data he may have stored inside.

Handout: a 95-page PDF (`contracts.pdf`). Analysed with `pdfinfo`, `pikepdf`, `PyMuPDF`, `qpdf` and image tooling.

## Solve

The PDF chains several hiding spots together:

1. **A key on a page.** Page 94 shows the text `XOR_KEY GHISLAINE`.
2. **A commented password.** A commented-out line just before `%%EOF`, `% /Hidden (hex)`, holds hex that, XORed with the key, gives the password `stormcellardoor42`.
3. **A blob after EOF.** 133 bytes sit **after** `%%EOF` — a GPG symmetric-encrypted blob. Decrypt it with `stormcellardoor42`.
4. **A final rotation.** The decrypted text is ROT18; undoing it gives the flag.

My first pass wrongly reported `flag{stormcellardoor42}` and claimed nothing else was hidden — the password is *not* the flag. Looking past `%%EOF` for the trailing GPG data was what cracked it.

## Flag

```
idk{41n7_n0_w4y_th3_b1g_5te1n_c0mm1t3d}
```

## Takeaways

- A PDF has many hiding spots: page text, comments (`%` lines), and bytes after `%%EOF`. Check all of them.
- A recovered password is often a step, not the answer. Keep going until you have something in the actual flag format.
- This one mirrors PragyanCTF 2026's "epstein files" challenge in structure.
