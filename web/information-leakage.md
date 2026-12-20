# Information Leakage — Cheat Sheet

> Finding secrets the app exposes by accident: comments, backups, configs, repos,
> error messages, headers, metadata. In a CTF the flag (or creds leading to it) is
> often just *sitting there* if you look in the right place.

## 1. First things to check (manual, 30 seconds)

- **View source** (`Ctrl-U`) — HTML comments, dev notes, hidden fields, API keys,
  credentials, flag left in a comment. Search the source for `flag`, `password`,
  `TODO`, `key`, `secret`.
- **`robots.txt`** → `http://site/robots.txt` — lists paths the dev wanted hidden.
- **`sitemap.xml`**, **`.well-known/`**.
- **JavaScript files** — endpoints, API keys, hardcoded creds, hidden params. Open each
  `.js` and search for `api`, `token`, `/admin`, `fetch(`.
- **Source maps** — if a `.js.map` exists, it rebuilds the original source.
- **Error messages** — trigger one (bad input, wrong type); stack traces leak paths,
  versions, SQL queries, framework names.

## 2. Files & folders that leak (fuzz for these)

Use [gobuster](gobuster.md)/[ffuf](ffuf.md) with these extensions & names:
```
-x txt,bak,old,zip,tar,gz,sql,db,log,conf,config,env,json,xml,php~,swp,git
```
High-value targets:
```
/.git/            ← exposed git repo → full source + history (see §3)
/.env             ← DB creds, API keys, secrets
/config.php /config.json /settings.py /web.config
/backup.zip /backup.sql /db.sql /dump.sql
index.php.bak  index.php~  .index.php.swp   ← editor backups
/.svn/ /.hg/ /.DS_Store
/phpinfo.php /info.php    ← full server config
/admin /dashboard /debug /test /dev /old /.htaccess /.htpasswd
```

## 3. Exposed `.git` — dump the whole source

If `/.git/` is accessible, you can reconstruct the source + read deleted secrets:
```bash
# check it exists
curl http://site/.git/HEAD           # returns "ref: refs/heads/..." if exposed

# dump it
git clone https://github.com/arthaud/git-dumper   # or: pip install git-dumper
git-dumper http://site/.git/ ./loot
cd loot && git log --all -p | grep -i -E 'pass|flag|key|secret'   # mine history
git stash list; git show <commit>    # deleted/old files live in history
```

## 4. HTTP response headers (leak tech & versions)

```bash
curl -I http://site/                 # just headers
curl -sv http://site/ 2>&1 | grep -i '^< '
```
Look for: `Server:`, `X-Powered-By:`, `X-AspNet-Version`, framework cookies
(`PHPSESSID`, `JSESSIONID`, `laravel_session`), `Set-Cookie` flags, custom `X-*` headers,
verbose `WWW-Authenticate`. Versions → search for known CVEs.

## 5. Other leakage spots
- **Directory listing** — if enabled, browsing a folder shows all files. Try bare dirs.
- **Metadata** in uploaded/served files (EXIF in images, author in PDFs/docs): `exiftool`.
- **Verbose APIs** — a JSON endpoint returning more fields than the UI shows (passwords,
  roles, internal IDs). Inspect raw API responses, not just the rendered page.
- **Comments in CSS/JS/HTML**, debug flags (`?debug=1`, `?test=1`), `X-Debug` headers.
- **Cache / autocomplete / local storage** — tokens stashed client-side.
- **Google dorks** (if the target is public): `site:target.com ext:sql OR ext:log`,
  `intitle:"index of"`, `inurl:admin`.

## 6. Tools
```bash
curl -I / -sv            # headers
gobuster / ffuf          # fuzz for the files in §2
git-dumper               # exposed .git
exiftool <file>          # metadata
whatweb http://site/     # fingerprint tech stack
nikto -h http://site/    # scanner that flags many of these automatically
```

## 7. Exam checklist
- [ ] View source + search for flag/password/TODO/key.
- [ ] `robots.txt`, `sitemap.xml`, every `.js` file.
- [ ] Fuzz for backups/configs: `-x bak,old,zip,sql,env,txt,~,swp`.
- [ ] `/.git/HEAD` → if present, `git-dumper` and mine the history.
- [ ] `curl -I` the headers; note server/framework/versions.
- [ ] Trigger an error → read the stack trace for paths & versions.
- [ ] Check raw API/JSON responses for extra hidden fields.

> Related: [OS injection](os-injection.md), [Broken authentication](broken-authentication.md).
