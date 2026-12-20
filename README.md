# CTF-HELP

My personal CTF knowledge base — tools, commands, and payloads I've learned while
solving challenges. Commands are written in **general form** with `<PLACEHOLDERS>`
so I can copy-paste and swap in the real target.

## Index

### 🎯 Web Exploitation Exam (quick links)
The four exam categories — each is a self-contained cheat sheet with an exam checklist:
| Category | Cheat sheet |
|----------|-------------|
| Information Leakage | [information-leakage.md](web/information-leakage.md) |
| SQL Injection | [sql-injection.md](web/sql-injection.md) (manual) · [sqlmap.md](web/sqlmap.md) (tool) |
| OS Injection | [os-injection.md](web/os-injection.md) |
| Broken Authentication | [broken-authentication.md](web/broken-authentication.md) |

### 🔍 Recon
| Tool | What it's for | Notes |
|------|---------------|-------|
| [nmap](recon/nmap.md) | Port & service scanning | `nmap -v -A -Pn <TARGET>` |

### 🌐 Web
| Tool | What it's for | Notes |
|------|---------------|-------|
| [gobuster](web/gobuster.md) | Directory / file / vhost brute-forcing | dir mode with extensions |
| [ffuf](web/ffuf.md) | Fast web fuzzer (dirs, params, vhosts, logins) | `FUZZ` keyword + filtering |
| [sqlmap](web/sqlmap.md) | Automated SQL injection | fingerprint → tables → dump |
| [sql-injection](web/sql-injection.md) | Manual SQLi payloads | detect, bypass, UNION, blind |
| [os-injection](web/os-injection.md) | OS command injection | separators, blind, bypasses |
| [information-leakage](web/information-leakage.md) | Finding exposed secrets | .git, backups, headers |
| [broken-authentication](web/broken-authentication.md) | Auth/session/JWT flaws | bypass, cookies, IDOR |

### 🔑 Passwords / Credentials
| Tool | What it's for | Notes |
|------|---------------|-------|
| [hydra](passwords/hydra.md) | Online login brute-force (SSH, FTP, HTTP forms…) | attacks a live service |
| [hashcat](passwords/hashcat.md) | Offline hash cracking | needs the right `-m` mode |
| [wordlists (rockyou)](passwords/wordlists.md) | Wordlists & where they live | rockyou = default passwords |

### 📚 References
| Resource | What it's for |
|----------|---------------|
| [PayloadsAllTheThings — SQL Injection](references/PayloadsAllTheThings/SQL%20Injection/) | Manual SQLi payloads per DBMS (MySQL, MSSQL, Postgres, Oracle, SQLite, …) |

## Layout

```
CTF-HELP/
├── README.md              ← this index
├── recon/                 ← enumeration & scanning tools
│   └── nmap.md
├── web/                   ← web-app attack tools & exam cheat sheets
│   ├── gobuster.md
│   ├── ffuf.md
│   ├── sqlmap.md
│   ├── sql-injection.md          (exam)
│   ├── os-injection.md           (exam)
│   ├── information-leakage.md    (exam)
│   └── broken-authentication.md  (exam)
├── passwords/             ← credential attacks & wordlists
│   ├── hydra.md
│   ├── hashcat.md
│   └── wordlists.md
└── references/            ← third-party cheatsheets (not my own notes)
    └── PayloadsAllTheThings/   (sparse clone: SQL Injection folder)
```

## Conventions
- Each tool gets its own `.md` file: the exact command I used (labelled *"from the
  box I captured"*), a flag-by-flag breakdown, and useful variants.
- Placeholders: `<TARGET>`, `<URL>`, `<PARAM>`, `<TABLE>`, `<DOMAIN>`.
- `references/` holds other people's material cloned from upstream — keep my own
  notes outside it.

## Adding a new tool
1. Drop a `tool.md` in the right category folder (make a new folder for a new
   category, e.g. `crypto/`, `pwn/`, `forensics/`).
2. Add a row to the table above.
3. Keep the real command, then generalise it with placeholders.

## Updating the PayloadsAllTheThings reference
```bash
cd references/PayloadsAllTheThings && git pull
```
