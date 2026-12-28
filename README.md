# idktheCTF 2026 — Write-ups

My write-ups for **idktheCTF 2026** (run by idktheflag, flag format `idk{...}`, ended Dec 27, 2026). I played as **CyberBear** with Unit 7300, finishing **40th with 12,060 points**.

These are posted after the event closed. Each write-up covers one challenge: the category and points, how I read the challenge, the full solve path, and the lesson I took from it.

## Challenges

### Crypto
| Challenge | Points | Summary |
|---|---|---|
| [Committee_Uprising](crypto/committee-uprising.md) | 300 | Shamir shares as a Reed–Solomon code; Guruswami–Sudan list decoding past the error limit |
| [I solved my own chall](crypto/i-solved-my-own-chall.md) | 400 | OSINT → deleted Git writeup → Coppersmith on a half-redacted RSA prime |

### Reversing
| Challenge | Points | Summary |
|---|---|---|
| [M1cro$oft](reversing/m1crosoft.md) | 500 | A gate-level circuit hidden in a spreadsheet; recover the routing that passes the checks |
| [Ghost Machine](reversing/ghost-machine.md) | 500 | Invert an epoch-shuffled ELF bytecode VM |
| [SigmaHash](reversing/sigmahash.md) | 500 | Reverse a Scratch hash, meet-in-the-middle preimage, then AES |
| [Resonance](reversing/resonance.md) | 400 | Reconstruct state transitions from multichannel acoustic recordings |
| [The fastest runner receives the crown](reversing/fastest-runner.md) | 300 | Run 3 achievement IDs → a message hidden in obfuscated JS |

### Forensics / Misc
| Challenge | Points | Summary |
|---|---|---|
| [Insanity Check](forensics/insanity-check.md) | 400 | Decoy flag, LSB password, an EXIF ZIP, and a hidden DEFLATE payload |
| [Come on.. not Island Man again!](forensics/island-man.md) | 300 | A PDF hiding a GPG blob after `%%EOF` |
| [The Grass is not Green](forensics/the-grass-is-not-green.md) | 200 | OpenStego → Base64 → Vigenère |
| [CinaaaROokit](forensics/cinaaarookit.md) | 200 | A fake kernel module that's really a VM, and a carved deleted payload |
| [Huh? Huh!](forensics/huh-huh.md) | 100 | 35 Minecraft mob sounds as a substitution cipher |

### OSINT
| Challenge | Points | Summary |
|---|---|---|
| [Summit Tapes](osint/summit-tapes.md) | 400 | SSTV audio → Vigenère with nursery-rhyme keys |
| [Ocean Source Intelligence](osint/ocean-source-intelligence.md) | 300 | Geolocating a dive site from one photo |
| [fortnite world tour](osint/fortnite-world-tour.md) | 200 | Fortnite place names dropped as joke pins on real-world maps |

### Web / Pwn
| Challenge | Points | Summary |
|---|---|---|
| [Relic Duel (hard / Oracle)](web/relic-duel.md) | — | A reveal-timing desync in a WebSocket card game, cracked from the WASM |
| [When the Oracle is Sus](web/oracle-is-sus.md) | — | A hex-decode oracle, and a lesson in not overthinking |

## A note on tooling

idktheCTF allowed AI assistance as long as the player directed the solve, and banned fully autonomous solving. I used AI (Claude) heavily for scripting, reversing, and reasoning through these, with me driving the direction and running the final steps. These write-ups are written from my own solve notes.
