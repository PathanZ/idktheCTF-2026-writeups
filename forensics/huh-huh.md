# Huh? Huh!

- **Category:** Misc / Forensics
- **Points:** 100
- **Author:** Multiflora_Rose
- **Flag:** `idk{minecraft_is_the_most_fun_game}`

## Challenge

> 'Huh? Huh!'

Handout: `Hrmm.mp3`.

## Solve

The file's comment tag is the whole hint:

> `35 Minecraft mob sounds; 0.1 seconds of silence between characters`

So each character of the flag is one Minecraft mob sound, separated by 0.1 s of silence.

1. **Split on the gaps.** Decode to WAV and cut on the silent 0.1 s gaps → 35 clips (one very quiet 0.07 s fragment merges into the clip before it).
2. **Identify each mob.** Cross-correlate each clip against Minecraft's original mob sound files. 32 of 35 matched strongly. (Mojang's download servers are blocked from the sandbox, so the matching script was run locally.)
3. **Read it as a substitution cipher.** Each mob maps to one character — not by first letter, but as a fixed substitution. The structural mobs give it away: husk = `_`, illusioner = `{`, iron golem = `}`.

Decoding all 35 clips spells the flag.

## Flag

```
idk{minecraft_is_the_most_fun_game}
```

## Takeaways

- Read the metadata first. The comment tag told me the exact scheme.
- "One sound = one character" is a substitution cipher. Different recordings of the same mob still map to the same character, so cluster by what the sound *is*, not by waveform identity.
- Cross-correlation against a known sound library is a reliable way to label audio clips.
