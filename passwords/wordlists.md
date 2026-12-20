# Wordlists — rockyou & friends

A wordlist is just a text file with one candidate per line. It's the fuel for every
guessing tool here: [hydra](hydra.md), [hashcat](hashcat.md), [ffuf](../web/ffuf.md),
[gobuster](../web/gobuster.md), sqlmap, etc.

## rockyou — the default password list

**What it is:** `rockyou.txt` is a list of ~14 million real passwords leaked in the 2009
RockYou breach. Because they're *real* human passwords, it cracks a huge share of weak
hashes and is the go-to first wordlist for password attacks. It is **not** a directory/
path list — don't use it for web content discovery.

**Where it lives (Kali / Parrot):**
```
/usr/share/wordlists/rockyou.txt         # ready to use
/usr/share/wordlists/rockyou.txt.gz      # on some installs it ships gzipped
```
If you only have the `.gz`, unzip it once:
```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
# or keep the original: gunzip -k ...
```
Not installed? `sudo apt install wordlists` (Kali), or grab it from SecLists.

**Using it:**
```bash
hashcat -m 0 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt
hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://<TARGET>
```

## Other wordlists worth knowing

### Passwords
| List | Notes |
|------|-------|
| `/usr/share/wordlists/rockyou.txt` | default, ~14M real passwords |
| SecLists `Passwords/` | many themed lists (common, leaked, by service) |

### Web content (directories / files) — use these, NOT rockyou
| List | Notes |
|------|-------|
| `/usr/share/wordlists/dirb/common.txt` | small, fast first pass |
| `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` | bigger dir list |
| `/usr/share/seclists/Discovery/Web-Content/...` | SecLists, the big collection |

### Usernames / subdomains / vhosts
| List | Notes |
|------|-------|
| `/usr/share/seclists/Usernames/...` | login brute-forcing |
| `/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt` | vhost/DNS |

## Installing SecLists (the big toolbox)
```bash
sudo apt install seclists          # Kali, installs to /usr/share/seclists
# or: git clone https://github.com/danielmiessler/SecLists.git
```

## Tips
- Match the list to the job: passwords → rockyou; paths → dirb/SecLists Web-Content;
  subdomains → SecLists DNS. Using the wrong kind wastes a lot of time.
- Bigger is slower, not always better — start small, escalate only if nothing hits.
- Make your own: `cat` targets together, or use `cewl <URL>` to scrape a site into a
  custom wordlist, then feed it to hashcat/hydra.
