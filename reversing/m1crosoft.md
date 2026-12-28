# M1cro$oft

- **Category:** Reversing
- **Points:** 500
- **Author:** Multiflora_Rose
- **Flag:** `idk{791e4da650212d4b62bcf3e3775643945cfafb0338933f8edae8ba9e83c0034f}`

## Challenge

> The hardware simulator license has expired, but the spreadsheet still holds a trace of the transmission. Recover it.
> Flag format: `idk{<64 lowercase hexadecimal characters>}`

Handout: `m1crosoft.xlsx`.

## Recon

An `.xlsx` is a zip. Unpacking it, the real content is in `xl/worksheets/sheet1.xml`. Parsing cells with a regex (address, formula, cached value) was far more practical than any spreadsheet library:

```bash
unzip -o m1crosoft.xlsx -d x
# pull address / formula / cached value triples out of sheet1.xml into cells.txt
```

The `Terminal` sheet's **hidden rows** hold a complete **gate-level circuit** — roughly 14,000 NAND/NOR/NOT gates and 692 flip-flops, clocked entirely through cell formulas. This is a hardware simulator built in Excel.

## Understanding the machine

- Column **J** carries a **64-frame serial transmission**, 57 ticks per frame.
- Each frame has two lanes, **A** and **B**, and a `ROUTE` cell selects which lane is used that frame.
- Both lanes independently pass per-frame CRC checks, so CRC isn't the real constraint.
- The real gate is a **sticky error flag** (flops 1411/1412): choose the wrong lane on any frame and it latches, blocking all output from then on.

So the challenge is to find the 64-bit route (one A/B choice per frame) that keeps the error flag clear and produces valid output.

## Solve

Brute-forcing 2⁶⁴ routes is impossible, but the design leaks structure:

1. **Compile the netlist to C.** I turned the ~14k-gate network into C and traced dependencies, which exposed a 32-byte state `S`, four 16-bit digest accumulators, and a 5-bit register.
2. **Use the checkpoints.** The digest accumulators checkpoint every 12 frames, and frames 48–51 reveal the expected checkpoint values. That splits the 2⁴⁸-ish route search into staged searches between checkpoints instead of one flat search.
3. **Search.** A bit-parallel (AVX-style) C search with state deduplication found the routes that hit each checkpoint, then a full cycle-accurate run confirmed the single route that passes every stage.

Recovered route:

```
AAAAAAABABAAAAABBBABAABBBBBBBBBBABBABABBBBABBAABAAABBAABBBABABBB
```

### Verifying in Excel itself

Set `B15` to the route, `BATCH` = 1, `TARGET` = 3682, toggle `RESET` from 1 to 0, and recalc until the sheet shows `RX OK`. (I confirmed the solve in C; I didn't run this path in Excel myself.)

## Flag

```
idk{791e4da650212d4b62bcf3e3775643945cfafb0338933f8edae8ba9e83c0034f}
```

## Takeaways

- A spreadsheet can hide a real circuit. Hidden rows + formula-clocked gates is a genuine simulator, not a gimmick.
- When a huge search has intermediate checkpoints, use them: staged search between revealed checkpoint values turned an infeasible 2⁴⁸ search into something that finishes.
- Lift an opaque gate network to C and let the compiler and vectorization do the work.
