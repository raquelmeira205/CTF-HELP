# Broken Authentication — Cheat Sheet

> Weaknesses in login, sessions, tokens, password reset, and access control that let you
> log in as someone else (usually `admin`) or skip auth entirely.

## 1. Credentials — try the easy wins first

- **Default / common creds:** `admin:admin`, `admin:password`, `admin:admin123`,
  `root:root`, `admin:<blank>`, `guest:guest`, `test:test`, product defaults
  (search "<app name> default credentials").
- **Creds found elsewhere:** from [information leakage](information-leakage.md) — source
  comments, `.git`, `.env`, config backups, JS files.
- **Username enumeration:** does "invalid username" differ from "invalid password"? Does
  signup say "user exists"? Timing differences? → build a valid user list, then brute pw.
- **Brute-force** with [hydra](../passwords/hydra.md) + [rockyou](../passwords/wordlists.md):
  ```bash
  hydra -l admin -P rockyou.txt <TARGET> http-post-form \
    "/login:user=^USER^&pass=^PASS^:Invalid"
  ```
- **SQLi login bypass** (often the intended path): `admin'-- -`,
  `' OR '1'='1'-- -` → see [SQL injection](sql-injection.md) §2.

## 2. Session & cookie attacks

- **Inspect cookies** (DevTools / Burp). Is the session token:
  - **Predictable / sequential?** (`user=2`, `id=1001`) → change it to another user/admin.
  - **Encoded, not encrypted?** base64-decode it — may contain `user=guest;role=user`.
    Flip to `role=admin` and re-encode:
    ```bash
    echo -n 'dXNlcj1ndWVzdA==' | base64 -d      # decode
    echo -n 'user=admin;role=admin' | base64     # re-encode
    ```
  - **A plain value** like `admin=false` or `isAdmin=0` → set it to `true`/`1`.
  - **Weakly hashed** (md5 of username/number) → forge it.
- **Missing flags:** no `HttpOnly`/`Secure`/`SameSite` → token theft via XSS.
- **Session fixation:** does the session ID stay the same before & after login?
- **Logout doesn't invalidate** the token → old cookie still works.

## 3. JWT (JSON Web Tokens) — common CTF target

A JWT is `header.payload.signature`, each base64url. Decode header+payload (they're *not*
encrypted) at jwt.io or:
```bash
echo '<payload_part>' | base64 -d 2>/dev/null   # add padding == if needed
```
Attacks:
- **`alg: none`** — change header to `{"alg":"none"}`, edit payload (`"role":"admin"`),
  drop the signature (keep the trailing dot). If the server accepts it → bypass.
- **Weak HMAC secret** — crack the signing key offline:
  ```bash
  hashcat -m 16500 jwt.txt rockyou.txt     # then re-sign a forged token with the key
  # or: john jwt.txt --wordlist=rockyou.txt
  ```
- **alg confusion (RS256→HS256)** — sign with the public key as the HMAC secret.
- **Unverified claims** — tamper `user`/`role`/`exp` and see if it's checked.
- Tool: `jwt_tool <token>` automates all of these.

## 4. Password reset / account recovery flaws
- **Token in URL** predictable or reusable; reset token not expired/invalidated.
- **Host header poisoning** — change `Host:` so the reset link points to your server
  (steals the victim's token).
- **Response leaks the token** or the new password.
- **No rate limit** on the "enter code" step → brute the 4–6 digit OTP.
- **Password reset for another user** by changing a `user`/`email` field in the request.

## 5. Access control / IDOR (often grouped here)
- Change an ID in the URL/body/cookie to access another user's data:
  `/account?id=1` → `id=2`, `/api/user/1001` → `/api/user/1`.
- **Forced browsing:** hit `/admin` directly — is it protected only by a hidden link?
- **Method/verb tampering:** `GET` blocked but `POST`/`PUT` allowed? Try changing method.
- **Mass assignment:** add `"role":"admin"` / `"isAdmin":true` to a profile-update request.

## 6. Multi-factor / logic bypass
- Skip the 2FA step by going straight to the post-login URL.
- Response manipulation: change `{"2fa":"fail"}` → `{"2fa":"pass"}` (Burp).
- Reuse/brute the OTP; check if it's rate-limited or reusable.

## 7. Exam checklist
- [ ] Default creds + any creds from information leakage.
- [ ] SQLi login bypass (`admin'-- -`).
- [ ] Decode the session cookie — base64? plaintext role? predictable ID?
- [ ] JWT? → try `alg:none`, crack the secret (`hashcat -m 16500`), tamper the role.
- [ ] Change your user ID to another's (IDOR) — in URL, body, and cookie.
- [ ] Hit `/admin` / protected pages directly (forced browsing).
- [ ] Password reset: token predictable/reusable? Host-header trick? OTP brute-able?

> Related: [SQL injection](sql-injection.md) (login bypass), [Information leakage](information-leakage.md) (leaked creds), [hydra](../passwords/hydra.md), [hashcat](../passwords/hashcat.md).
