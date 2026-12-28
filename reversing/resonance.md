# Resonance

- **Category:** Reversing
- **Points:** 400
- **Author:** Zemi
- **Flag:** `idk{zjngb}`

## Challenge

> A lab has recovered recordings from an acoustic computing apparatus. The notes are sparse and the machine has no conventional instruction stream. Reconstruct the synchronized state transitions from its measurements and recover the flag.

Handout: lossless multichannel recordings plus experimental notes, including the input schedule.

## Solve

The "acoustic computer" encodes its state in the carriers of the recording. The chain:

1. **Decode per-block carrier amplitude and phase.** Each block of audio carries a small amount of state in the amplitude and phase of its carrier, not in any audible signal.
2. **Undo neighbour-lane mixing (mod 8).** Adjacent lanes bleed into each other; the mixing is a mod-8 relation that can be inverted block by block.
3. **Fit the update rule.** With the lanes demixed and the input schedule known, fit the state-transition rule the machine follows, then run it forward to read out the final state.

The recovered state decodes to the flag.

## Flag

```
idk{zjngb}
```

## Takeaways

- "No conventional instruction stream" means the computation lives in the signal itself — amplitude/phase per block rather than opcodes.
- When lanes are mixed by a simple modular relation, the mixing is reversible; recover the clean per-lane values first, then fit the dynamics.
