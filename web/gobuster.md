# Gobuster — Directory & File Brute-forcing

> Placeholders: replace `<URL>` (e.g. `http://10.10.10.10/`).

## How to use it

**What gobuster does:** a web server often has pages, folders and files that aren't
linked anywhere — admin panels, backups, config files, dev leftovers. gobuster finds them
by **guessing**: it takes a wordlist of common names and requests each one, then reports
which ones the server answers for (status 200, 301, 403, …). This is "content discovery".

**The normal flow:**
1. After nmap shows a web port, point gobuster at it in `dir` mode with a wordlist.
2. Add `-x` extensions so it also tries `name.php`, `name.txt`, `name.bak`, etc. — backup
   and source files are where secrets leak.
3. Look at the status codes: `200` = exists, `301/302` = redirect (often a real folder),
   `403` = exists but forbidden (still interesting — something's there).
4. Found a folder? Run gobuster again *inside* it (`-u <URL>/admin/`) to go deeper.

It never modifies the site — it only sends GET requests — but it's noisy (hundreds/
thousands of requests), which is fine on a CTF box.

## Directory scan (from the box I captured)

```bash
gobuster dir -u <URL> \
  -w /usr/share/wordlists/dirb/common.txt \
  -x txt,js,html,zip,bak
```

- `dir`              — directory/file enumeration mode
- `-u <URL>`         — target base URL
- `-w <wordlist>`    — wordlist of names to try
- `-x txt,js,html,zip,bak` — also try each name with these extensions
  (grab source/backup files: `.bak`, `.zip`, `.txt` often leak secrets)

## Wordlists worth knowing
```
/usr/share/wordlists/dirb/common.txt            # small, fast first pass
/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt   # bigger
/usr/share/seclists/Discovery/Web-Content/...   # SecLists (install: apt install seclists)
```

## Other useful variants
```bash
# More threads + show status, follow redirects, ignore 404 size noise
gobuster dir -u <URL> -w <wordlist> -t 50 -k

# Virtual-host / subdomain brute (needs a domain)
gobuster vhost -u http://<DOMAIN> -w <subdomains.txt>

# DNS subdomain brute
gobuster dns -d <DOMAIN> -w <subdomains.txt>
```

## Flags cheatsheet
- `-t 50` — threads (speed)
- `-k`    — skip TLS cert verification (self-signed HTTPS)
- `-s` / `-b` — whitelist / blacklist status codes
- `-o out.txt` — save results

> Alternatives for the same job: `feroxbuster`, `ffuf`, `dirsearch`.
