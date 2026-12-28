# Ghost Machine

- **Category:** Reversing
- **Points:** 500
- **Author:** Zemi
- **Flag:** `idk{e5c10859fcdd5a058a5bc9280b6461ac}`

## Challenge

An ELF binary plus a `.gvm` image file. The binary is a custom bytecode virtual machine; the `.gvm` is the program/state it runs. The flag is produced by running the VM, but the VM scrambles its own execution so you can't just read it off.

## Solve

The core trick is that the VM shuffles execution per "epoch" — the mapping between opcodes/addresses and what actually runs changes over time, which defeats a naive static read of the `.gvm`.

1. **Model the VM.** Work out the opcode set, the register/memory layout, and how each instruction behaves from the ELF's interpreter loop.
2. **Find the shuffle.** The VM applies a per-epoch permutation to its state. Recover the permutation rule.
3. **Invert it.** Undo the epoch shuffle so the real sequence of operations becomes visible, then run the recovered program to produce the flag.
4. **Verify against the binary.** Cross-check the reconstructed execution against the real ELF so the output isn't a guess — the binary itself is the oracle.

Running the inverted VM yields the flag.

## Flag

```
idk{e5c10859fcdd5a058a5bc9280b6461ac}
```

## Takeaways

- For an obfuscated VM, the winning framing is "find the step that can be undone." A per-epoch shuffle is reversible once you've characterized it.
- Always validate a reconstructed interpreter against the original binary rather than trusting your own model — the attacker's own code is the ground truth.
