# CinaaaROokit

- **Category:** Forensics
- **Points:** 200
- **Author:** Yuu-chan
- **Flag:** `idk{f0r3ns1cs_r3v_c1naaa_r00k1t??????...lol_easy???...}`

## Challenge

> A compromised file server was snapshotted during an incident response. The attackers left behind a "kernel module" that doesn't quite behave like one, and the better part of their second stage vanished from the filesystem. What remains is a raw disk image.

Handout: `challenge.img` (a raw ext filesystem).

## Solve

### 1. Extract the filesystem

`debugfs` reads files, including deleted ones, straight out of the image:

```bash
debugfs -R "rdump / ./out" challenge.img    # dump live tree
debugfs -R "lsdel" challenge.img            # list deleted inodes
```

### 2. The "kernel module" is a VM

`abyss_smb.ko` isn't a kernel module — it's an ordinary ELF implementing a custom virtual machine, run as `runvm <codefile> <hexseed>`.

### 3. Carve the deleted second stage

The attacker's 83-byte VM program was deleted but still sat in free block 841. Carving it gave MD5 `37fd3ed14ad0e76d13e2789836969326`, matching the hash recorded in `bootkit.log` — confirmation it's the right payload.

### 4. Derive the key

```
key = boot_mirror  XOR  MD5("abyss-smb-incident-2026")  XOR  0x42 (conf byte)
    = 9f3a71c4d2e8b506
```

### 5. Decrypt the rules

Reverse the `smbtool -r` shuffle on `rules.dat`, then XOR with the VM keystream, skipping the 4-byte seal `a3731847`. That produces the flag.

**Decoys and traps:** `rules.old` and `rules.bak` are decoys, and `smbtool` has anti-debugging (checks `TracerPid`) — running it under `gdb` or `strace` silently produces wrong output, so the attackers' own binaries had to be run clean as the oracle.

## Flag

```
idk{f0r3ns1cs_r3v_c1naaa_r00k1t??????...lol_easy???...}
```
(the `?` and `.` runs are genuinely part of the flag)

## Takeaways

- `debugfs` (`rdump`, `dump`, `lsdel`) is the fast path for pulling live and deleted files out of an ext image.
- A `.ko` isn't always a kernel module — check what the ELF actually does.
- Deleted ≠ gone: the real payload lived in a free block and matched a hash in the logs.
- Watch for anti-debugging. When a tool misbehaves under a tracer, run it clean and treat its output as the ground truth.
