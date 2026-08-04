# Niets · Board / Investor Dashboard

Password-protected management reporting for **investors & board**, served as a
single static, client-side-encrypted page on **GitHub Pages** at
`https://board.niets.co`.

> **Current edition:** July 2026 data · published 4 August 2026.

---

## What's in this pack

| File | Purpose |
|------|---------|
| `index.html` | The **published page** — an unlock screen plus the AES-GCM-encrypted dashboard. Safe to host publicly: the data is only readable with the password. |
| `CNAME` | Custom domain for GitHub Pages (`board.niets.co`). Remove it if you serve from the default `*.github.io` URL. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is (no Jekyll build). |
| `robots.txt` | Disallows all crawlers (the page also carries a `noindex` meta tag). |
| `404.html` | Branded "not found" page for unknown paths. |

**Not included on purpose — never commit these:**

- the **decrypted / unlocked** HTML (it contains the confidential figures in clear text),
- the **Excel update template** and any raw financial data,
- the **access password**.

If the repository is public, only `index.html` (encrypted) should ever hold the numbers.

---

## Deploy (first time)

1. Create a repository and put the contents of this folder at its **root**.
2. In **Settings → Pages**, set the source to the `main` branch, `/ (root)`.
3. Under **Custom domain**, enter `board.niets.co` and enable **Enforce HTTPS**
   (the `CNAME` file already sets this). Point the DNS `CNAME` record for
   `board` at `<your-user>.github.io` on your DNS provider (e.g. GoDaddy).
4. Wait for the green "Your site is published" banner, then open
   `https://board.niets.co` and unlock with the access password.

## Update each month

The dashboard is regenerated from the Excel update template, then re-encrypted
with the **same password**:

1. Fill the "Next update" columns of the update template (one tab per card).
2. Regenerate the encrypted `index.html` from the filled template.
3. Replace `index.html` in this repo and push:

   ```bash
   git add index.html
   git commit -m "Board update — <month> <year> data"
   git push
   ```

GitHub Pages redeploys automatically within a minute or two. The password does
not change, so recipients keep the same access.

---

## Security notes

- Encryption is **PBKDF2-HMAC-SHA-256 (300k iterations) → AES-GCM-256**, done in
  the browser via the Web Crypto API. The password is never stored or transmitted.
- Each regeneration uses a **fresh random IV** (nonce), which is required when the
  key stays the same.
- This protects **confidentiality of the figures on a public host**. It is not a
  substitute for access control on truly sensitive material — treat the password
  as a shared secret and rotate it if it leaks.

*Unaudited management accounts — confidential. © Niets Distillery BV · The Good Spirit Company.*
