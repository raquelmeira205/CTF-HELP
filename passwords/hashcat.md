# hashcat — Offline Hash Cracking

> Placeholders: `<HASHFILE>` file with the hash(es), `<WORDLIST>` e.g. rockyou.
> "Offline" = you already have the hash(es); hashcat cracks them on your own machine with
> no contact to the target. (GPU-accelerated; `john` / John the Ripper is the CPU-friendly
> alternative with the same idea.)

## How to use it

**What hashcat does:** given a password *hash* (from a database dump, `/etc/shadow`, a
`.zip`, a captured handshake, …), it guesses passwords, hashes each guess the same way,
and compares — when two hashes match, it found the password. All the work is local, so
it's fast and can't lock anyone out (unlike [hydra](hydra.md)).

**The normal flow:**
1. **Identify the hash type.** This is the hard part — hashcat needs a numeric *mode*
   (`-m`) telling it the algorithm. Use `hashid`, `hash-identifier`, or match the shape
   (length, prefix like `$1$`, `$2y$`, `$6$`) to a known type.
2. Put the hash(es) in a file, one per line.
3. Pick an **attack mode** (`-a`): `0` = straight wordlist (most common), `3` = brute/mask.
4. Run; cracked results print and are saved. Re-run with `--show` to reprint them.

## Syntax
```
hashcat -m <MODE> -a <ATTACK> <HASHFILE> <WORDLIST|MASK> [options]
```

## Dictionary attack (most common)
```bash
hashcat -m <MODE> -a 0 <HASHFILE> <WORDLIST>
# with rules (mutate words: add digits, capitalise, leetspeak):
hashcat -m <MODE> -a 0 <HASHFILE> <WORDLIST> -r /usr/share/hashcat/rules/best64.rule
```

## Brute-force / mask attack
Each `?` is a character set: `?l` lower, `?u` upper, `?d` digit, `?s` symbol, `?a` all.
```bash
# exactly 6 lowercase letters:
hashcat -m <MODE> -a 3 <HASHFILE> ?l?l?l?l?l?l
# known prefix "Pass" then 4 digits:
hashcat -m <MODE> -a 3 <HASHFILE> Pass?d?d?d?d
```

## Common modes (`-m`)
| Mode | Hash |
|------|------|
| `0`     | MD5 |
| `100`   | SHA1 |
| `1400`  | SHA-256 |
| `1800`  | sha512crypt `$6$` (Linux `/etc/shadow`) |
| `500`   | md5crypt `$1$` |
| `3200`  | bcrypt `$2*$` |
| `1000`  | NTLM (Windows) |
| `22000` | WPA/WPA2 handshake |

## Useful options
- `--show`            reprint already-cracked hashes (hashcat remembers them in its potfile)
- `--username`        the file has `user:hash` lines — strip the username
- `-o cracked.txt`    write results to a file
- `--force`           ignore warnings (needed in some VMs with no real GPU)
- `-O` / `-w 3`       optimized kernels / higher workload (faster)

## Tips
- Start simple: `-a 0` with [rockyou](wordlists.md). Add `-r best64.rule` before resorting to brute-force.
- Wrong `-m` = it'll never crack. If unsure, confirm the type first.
- Cracked once → stays in `~/.local/share/hashcat/hashcat.potfile`; `--show` recalls it instantly.

> Online counterpart: [hydra](hydra.md) · Wordlists: [rockyou & friends](wordlists.md)
