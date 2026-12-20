# hydra — Online Login Brute-forcing

> Placeholders: `<TARGET>` IP/host, `<USER>` a username, `<USERLIST>`/`<WORDLIST>` files.
> "Online" = it attacks a **live service**, trying username/password combos against it.

## How to use it

**What hydra does:** it hammers a login service (SSH, FTP, HTTP forms, RDP, SMB, …) with
username/password guesses until one works. Unlike hashcat (which cracks hashes you already
have, offline), hydra talks to the real service — so it's slower, noisy, and can lock
accounts. Use it when you have a login prompt but no credentials.

**The normal flow:**
1. Identify the service + port (from nmap).
2. Pick your lists: a single known user (`-l`) or a userlist (`-L`), and a password
   wordlist (`-P`, usually [rockyou](wordlists.md)).
3. Choose the right module (`ssh`, `ftp`, `http-post-form`, …).
4. Run; hydra prints `[port][service] host: ... login: ... password: ...` on a hit.

## Syntax
```
hydra [-l user | -L userlist] [-p pass | -P passlist] <TARGET> <module> [module-args]
```
- `-l` single login   · `-L` login list
- `-p` single pass    · `-P` password list
- `-t 4` parallel tasks (lower for SSH, it rate-limits) · `-f` stop on first hit · `-V` verbose

## Common services
```bash
# SSH
hydra -l <USER> -P <WORDLIST> ssh://<TARGET>

# FTP
hydra -L <USERLIST> -P <WORDLIST> ftp://<TARGET>

# HTTP Basic Auth
hydra -l <USER> -P <WORDLIST> <TARGET> http-get /protected/
```

## HTTP login form (the tricky one)
For `http-post-form` you describe the request as `"path:body:failure-string"`:
```bash
hydra -l <USER> -P <WORDLIST> <TARGET> http-post-form \
  "/login.php:username=^USER^&password=^PASS^:Invalid credentials"
```
- `^USER^` / `^PASS^` — where hydra injects each guess.
- Last field = a string that appears **on failure** (so hydra knows a login *failed*).
  If you only have a success string, prefix it with `F=` → use `S=` for success instead.
- Grab the exact field names and path from the form's HTML or a Burp capture.
- HTTPS form → use `https-post-form`.

## Tips
- Start with a *small* targeted list — full rockyou against SSH takes forever and may lock you out.
- If creds reuse is likely, try found passwords as usernames and vice-versa.
- Account lockouts are real: in CTFs usually fine, elsewhere get authorization first.

> Offline counterpart: [hashcat](hashcat.md) · Wordlists: [rockyou & friends](wordlists.md)
