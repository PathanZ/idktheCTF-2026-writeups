# When the Oracle is Sus

- **Category:** Misc / Crypto
- **Service:** `nc 0.cloud.chals.io 26791`
- **Flag:** `idk{h4x_d3c0de_3asyfl4g!}`

## Challenge

A network oracle you connect to with `nc`. It hands back a value; the theme hints that "every digit is false" / things are not what they seem.

> Note: from the sandbox, outbound raw TCP to non-443 ports is reset by the egress proxy, so the live `nc` session had to be run on my own Kali box.

## Solve

The oracle returns a **hex** string. Decoding it straight from hex to ASCII gives:

```
idk{h4x_d3c0de_3asyfl4g!}
```

That's the flag. It's an easy challenge with a deliberately misleading theme.

## The mistake (worth recording)

I overthought the "every digit is false" flavour text, applied a nine's-complement transform to the digits, and submitted `idk{h5x_d6c9de_6asyfl5g!}`. That was wrong and burned the single attempt. The plain hex decode was the real flag all along.

## Takeaways

- Try the simplest decode first and sanity-check whether it already reads as a valid flag before transforming it further.
- Flavour text is often a troll. When a plaintext-looking flag falls out of a basic decode, don't "fix" it based on a theme.
- Mind attempt limits — one wrong guess cost the easy points here.
