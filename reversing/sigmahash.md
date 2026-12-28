# SigmaHash

- **Category:** Reversing
- **Points:** 500
- **Author:** Zemi
- **Flag:** `idk{d4mn_5cr4tch_R3_1s_he11_o7!}`

## Challenge

A **Scratch** project implementing a custom hash, used to gate an AES-encrypted flag. You have to reverse the Scratch blocks, find a preimage that satisfies the hash, and use it to decrypt.

## Getting the project

Scratch projects aren't always downloadable directly. The route that worked:

1. `api.scratch.mit.edu` gives the project's `project_token`.
2. The token unlocks the full project JSON at `projects.scratch.mit.edu`.

A plain `curl` returned nothing useful, so I fetched it through a browser's JS context instead.

## Solve

1. **Reimplement the hash.** The Scratch blocks implement a MurmurHash-style mixing function. Port it to a real language so you can run it millions of times.
2. **Meet-in-the-middle preimage.** Rather than brute-forcing the whole input, split it and meet in the middle to find an input that produces the required hash.
3. **AES-decrypt.** The recovered preimage is the AES key; decrypting the embedded ciphertext gives the flag.

## Flag

```
idk{d4mn_5cr4tch_R3_1s_he11_o7!}
```

## Takeaways

- Scratch is a legitimate reversing target — the blocks are just a visual program, and the project JSON behind `project_token` is fully readable.
- Custom hashes built from standard mixing primitives (Murmur, FNV, etc.) are usually invertible with meet-in-the-middle once you've reimplemented them at native speed.
