# Nmap — Port & Service Scanning

> Placeholders: replace `<TARGET>` with the IP or hostname.

## How to use it

**What nmap does:** it probes a host (or network) to answer three questions — *is it up?*,
*which ports are open?*, and *what software is listening on them?* It's almost always the
first thing you run on a new CTF/HTB box: the open ports tell you what to attack next
(port 80/443 → web, 21 → FTP, 22 → SSH, 445 → SMB, and so on).

**The normal flow:**
1. **Sweep every port** to see what's open — don't assume only the common ones:
   ```bash
   nmap -p- --min-rate 1000 -Pn <TARGET>
   ```
2. **Enumerate only the open ports** with version detection + default scripts — this is
   where you learn versions (to search for exploits) and script findings (titles, shares,
   anonymous logins):
   ```bash
   nmap -p <PORTS> -sC -sV -Pn <TARGET>
   ```
3. **Act on what you find:** feed web ports to gobuster/ffuf, note service versions to
   search for known CVEs, etc.

`-Pn` is almost always needed on CTF boxes because they block ping, so without it nmap
wrongly decides the host is down and scans nothing.

## Quick aggressive scan (from the box I captured)

```bash
nmap -v -A -Pn <TARGET>
```

- `-v`  — verbose (show progress / open ports as they're found)
- `-A`  — aggressive: OS detection, version detection, default scripts (`-sC`), traceroute
- `-Pn` — skip host discovery (treat host as up). Use when ICMP/ping is blocked, which is common on CTF/HTB boxes.

> Note: the original one-liner was `nmap -v -APn <TARGET>`. In nmap, `-A` and `-Pn`
> are two separate flags — write them as `-A -Pn` (as above) for clarity.

## Other useful variants

```bash
# Full TCP port scan (all 65535 ports), fast, then version-scan what's open
nmap -p- --min-rate 1000 -Pn <TARGET>
nmap -p <PORTS> -sC -sV -Pn <TARGET>      # -sC default scripts, -sV versions

# Top 1000 ports with scripts + versions (good first pass)
nmap -sC -sV -Pn <TARGET>

# UDP scan (slow — limit to top ports)
nmap -sU --top-ports 50 -Pn <TARGET>

# Save output in all formats (grep-able, xml, normal)
nmap -sC -sV -Pn -oA scans/<TARGET> <TARGET>
```

## Tips
- Start with a full `-p-` sweep to find every open port, *then* run `-sC -sV` on the
  exact ports found — much faster than scripting all 65535.
- `-oA <name>` writes `.nmap`, `.gnmap`, `.xml` at once — keep per-target scan output.
