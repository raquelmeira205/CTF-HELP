# ffuf — Fast Web Fuzzer

> Placeholders: `<URL>` target, `<WORDLIST>` path to a wordlist, `<DOMAIN>` a hostname.
> `ffuf` = "Fuzz Faster U Fool". Same job as gobuster but faster and more flexible,
> because you put the keyword **`FUZZ`** wherever you want values injected.

## How to use it

**What ffuf does:** you write a request with the literal word `FUZZ` somewhere in it, give
ffuf a wordlist, and it replaces `FUZZ` with each word in turn and sends the request. Then
you **filter** the results to keep only the interesting responses. Because `FUZZ` can go
*anywhere* — the path, a parameter, a header, the Host — ffuf does directory discovery,
parameter discovery, vhost brute-forcing and login brute-forcing with the same tool.

**The key idea — filtering:** a fuzz run returns thousands of responses. You hide the
boring ones by size / word-count / line-count / status:
- `-mc 200,301` — *match* only these status codes
- `-fc 404`     — *filter out* (hide) these status codes
- `-fs 1234`    — hide responses of this byte size (e.g. the generic "not found" page)
- `-fw` / `-fl` — hide by word / line count
Run once, see which size the "nothing found" page is, then `-fs` it away.

## Directory / file discovery
```bash
ffuf -u <URL>/FUZZ -w <WORDLIST> -mc 200,301,302,403
# with extensions:
ffuf -u <URL>/FUZZ -w <WORDLIST> -e .php,.txt,.bak,.html
```

## Virtual-host (vhost) brute-force
Find sites served by name on the same IP (e.g. `dev.site.htb`):
```bash
ffuf -u http://<DOMAIN>/ -H "Host: FUZZ.<DOMAIN>" -w <WORDLIST> -fs <SIZE_OF_DEFAULT>
```

## Parameter discovery
Find hidden GET parameters:
```bash
ffuf -u "<URL>/page?FUZZ=1" -w <WORDLIST> -fs <SIZE>
```
Find values for a known parameter:
```bash
ffuf -u "<URL>/page?id=FUZZ" -w <WORDLIST>
```

## POST / login brute (basic)
```bash
ffuf -u <URL>/login -X POST \
  -d "user=admin&pass=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w <WORDLIST> -fc 200   # hide the failed-login page
```

## Flags cheatsheet
- `-u`  target URL (put `FUZZ` where values go)
- `-w`  wordlist (`-w list.txt:KEYWORD` to rename the keyword; use multiple `-w` for clusterbomb)
- `-H`  add header (used for `Host:` vhost fuzzing)
- `-X` / `-d`  HTTP method / POST body
- `-e`  extensions
- `-mc/-ms/-mw/-ml`  match by code/size/words/lines
- `-fc/-fs/-fw/-fl`  filter (hide) by code/size/words/lines
- `-recursion`  auto-dive into discovered folders
- `-t 40` threads · `-o out.json` save

> Related: [gobuster](gobuster.md) does the directory/vhost subset of this.
