# Committee_Uprising

- **Category:** Crypto
- **Points:** 300
- **Author:** pork_roast / Highest-Climber
- **Flag:** `idk{D4y_0LD_R1ce_4Nd_mon050dIuM_G1uT4mAT3_73f75787210ff17178150}`

## Challenge

> As founder and CEO of idkthefriedrice, you've locked your secret recipe in a vault using Shamir's Secret Sharing, distributing shares among the original 100 committee members, requiring 41 to cooperate. Over the years the committee grew to 1,000 members, but still only 41 are needed. An uprising is coming — you collect everyone's shares, try 41 of them, and the vault won't open. You have no idea which shares you can trust.

Handout: `encrypt.py` and `public_info.json`. The JSON gives a prime `p = 2^255 − 19`, 1,000 shares `(x, y)`, and an AES-256-ECB `ciphertext`. `encrypt.py` shows the key is `f(0)`, where `f` is the degree-40 sharing polynomial.

## The trap

Each share is a point on a degree-40 polynomial, and the key is `f(0)`. Any 41 honest shares rebuild `f` — but a single fake share among your 41 ruins the result, and most of the 1,000 shares are fake.

- **Brute force is hopeless.** Only 230 of the 1,000 shares are genuine, so picking 41 good ones at random is about 1 in 10²⁷.
- **Standard error correction doesn't reach.** Shamir shares over a prime field *are* a Reed–Solomon code, and Berlekamp–Welch / Gao decoding can fix errors — but only up to 479 bad shares. There are 770 bad ones here.

The "original 100 members" line is a red herring: only 26 of the first 100 shares are genuine, so you must use all 1,000.

## Solve: Guruswami–Sudan list decoding

List decoding goes past the unique-decoding radius. It recovers any codeword agreeing with more than about √(n·(k−1)) points — here √(1000·40) ≈ 200 — and we have 230 genuine shares, just above the line.

1. **Interpolate.** Build a bivariate polynomial `Q(x, y)` passing through all 1,000 points with multiplicity `m` each (Kötter's algorithm).
2. **Factor.** If enough points lie on the real `f`, then `y − f(x)` divides `Q`. Root-finding in `y` (Roth–Ruckenstein) recovers `f`.
3. **Decrypt.** Use `f(0)` as the AES-256-ECB key.

The multiplicity controls how many good points you need:

| m | Good shares needed | Result |
|---|---|---|
| 1 | 263 | nothing |
| 2 | 236 | nothing |
| 3 | 224 | **recovered `f`** |

I wrote the interpolation in C over GF(2²⁵⁵−19) (about 8 s at m=3) and did the root-finding in Python with `python-flint`. The recovered polynomial matched exactly 230 of the 1,000 shares and the plaintext had valid AES padding — a wrong key would give neither.

Recovered key `f(0)`:

```
51542367379228688625819089433959686315796415232159176886160410037309019158171
```

## Flag

```
idk{D4y_0LD_R1ce_4Nd_mon050dIuM_G1uT4mAT3_73f75787210ff17178150}
```

## Takeaways

- Shamir's Secret Sharing is a Reed–Solomon code. "Which shares can I trust?" is error correction, not reconstruction.
- When the error rate is past the unique-decoding radius but you still have more than √(nk) good points, reach for Guruswami–Sudan list decoding. Raising the interpolation multiplicity lowers the number of honest points you need.
