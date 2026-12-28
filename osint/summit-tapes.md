# Summit Tapes

- **Category:** OSINT / Misc
- **Points:** 400
- **Author:** (idktheCTF 2026)
- **Flag:** `idk{g57xf_rgsy5_fec75}`

## Solve

The challenge audio is **SSTV** (slow-scan television) — an image encoded in sound. Decoding it reveals the next stage.

1. **Decode the SSTV.** I used the **Robot36** app on a phone to decode the transmission into an image. (The sandbox can't reach the audio/video source, so the phone app did the decode.)
2. **Vigenère with musical keys.** The decoded content is Vigenère-encrypted, and the keys come from two nursery rhymes / tunes referenced in the challenge: **Frère Jacques** and **Greensleeves**. Using those as the Vigenère keys recovers the flag.

## Flag

```
idk{g57xf_rgsy5_fec75}
```

## Takeaways

- Audio that sounds like warbling/scanning is usually SSTV. A phone decoder (Robot36) is the quickest tool.
- When a challenge name-drops specific songs, those are often the cipher keys. Here two tunes gave two Vigenère keys.
