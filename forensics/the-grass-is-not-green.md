# The Grass is not Green

- **Category:** Forensics / Stego
- **Points:** 200
- **Author:** Velta
- **Flag:** `idk{Th3_sK7_15_N0t_8Lu3}`

## Challenge

Hint: "All you need is a *shift* in perspective!!" (*shift* italicised). One file, `IMG_1483.png` — a surreal image of a man with a stack of CDs for a head, lemon-headed figures, a green hill and a starry sky.

## Solve

The image resisted the usual checks — clean metadata, no appended data, no edited height, no CRC errors, nothing on reverse image search, no low-bit text. What gave it away was **isolated single-bit pixel changes in the flat sky**, the signature of **OpenStego**.

The extraction chain:

1. **OpenStego** with a **blank password** extracts the hidden payload:
   ```bash
   openstego extract -sf IMG_1483.png -xd . -p ''
   ```
2. The payload is **Base64**; decode it.
3. The decoded text is **Vigenère** with key `FINE`; decrypt it.

That yields the flag.

> Note: installing OpenStego from its GitHub `.deb` (`openstego_0.8.6-1_all.deb`) and running with `-p ''` is what finally worked — a null/missing password crashes the `randomlsb` reader, and the "data is corrupt OR invalid password" error also shows up when the password is simply wrong.

## Flag

```
idk{Th3_sK7_15_N0t_8Lu3}
```

## Takeaways

- Isolated single-bit changes in flat colour regions point to LSB stego, and specifically to OpenStego.
- Stego challenges are usually layered: extract → decode → decrypt. The "shift" hint was pointing at the Vigenère step.
