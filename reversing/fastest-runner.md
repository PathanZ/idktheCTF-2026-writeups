# The fastest runner receives the crown

- **Category:** Reversing (obfuscated JS)
- **Points:** 300
- **Author:** nulled
- **Flag:** `idkreversingbsfucatedjs` (lowercase, no wrapper)

## Challenge

> Did you know [Run 3](https://player03.com/run/3/beta/) was ported to HTML? My friends and I were racing to 100% the game when we mysteriously received the following numbers:
> `[22, 25, 18, 16, 2302, 2001, 2302, 27, 2, 32, 24, 0, 1, 21, 23, 10, 12, 4, 3, 2302, 2004, 13, 28]`

## Solve

The numbers are Run 3's internal **achievement IDs**, which fits "racing to 100%". Take the first letter of each achievement's name, in order.

Most IDs are in plain JSON files the game loads, e.g. `text/content/explore/earlyAchieve.json` and `text/content/infinite/infiniteAchieve.json`. I pulled those by running `fetch()` on the game's own resources from the page's JS context and regex-searching them. `performance.getEntriesByType('resource')` listed every JSON file loaded.

Eight IDs (0–4, 10, 22, 23) weren't in any JSON — they're hardcoded in the obfuscated `Run3.js`. To read them I extracted the script's own string-table decoder (`a0_0x3910`) plus its rotation IIFE into a `new Function(...)`, then replaced every `_0x...(0x...)` call with its decoded string. That revealed the constructor calls `new _0x40cbe2(id, "name")` for the missing achievements.

Mapping all 23 IDs to names and taking first letters:

| ID | Achievement | Letter |
|---|---|---|
| 22 | I Would Bounce 500 More | I |
| 25 | Dodge the Squares | D |
| 18 | Keep It Simple | K |
| 16 | Right Is Wrong | R |
| 2302 | Electrophobia | E |
| 2001 | Violation of Common Sense | V |
| 2302 | Electrophobia | E |
| 27 | Ramping Up | R |
| 2 | Slipping and Sliding to Victory | S |
| 32 | Isn't That Cheating? | I |
| 24 | Narrow Focus | N |
| 0 | Galactic Vandalism | G |
| 1 | Boldly Gone | B |
| 21 | Saved by His Noodly Light | S |
| 23 | Falling to Pieces | F |
| 10 | Unlimited Endurance | U |
| 12 | Coming Full Circle | C |
| 4 | A Journey of 1000 Light-Years | A |
| 3 | Thoroughly Lost | T |
| 2302 | Electrophobia | E |
| 2004 | Dark Is Not Evil | D |
| 13 | Just Being Thorough | J |
| 28 | Straight Forward | S |

That reads **IDKREVERSINGBSFUCATEDJS** — "IDK reversing (o)bsfucated JS". ("BSFUCATED" is what the IDs give; no achievement starts with "O", so the author dropped it.)

The event's flags for this one were lowercase and **unwrapped**, so the accepted answer was:

```
idkreversingbsfucatedjs
```

## Takeaways

- Mystery number lists in a game challenge are almost always internal IDs — levels, achievements, items.
- Obfuscated JS is readable: lift the script's own string-decoder function out and run it, then substitute decoded strings back in. The challenge's whole point was making you do exactly that.
- Always confirm the flag format. The solve was right the first time; only the case/wrapper was wrong.
