# NovaID (Netlify, 3-stage)

**Structure**
- `/` — Landing (first password)
- `/app/` — App: Add-to-Home-Screen hint + upload encrypted file + second password decrypt
- `/api/check` — Netlify Function: whitelist check (allow/deny)

**Configure**
- Edit `assets/config.js`:
  - `FIRST_PASSWORD` — landing password
  - `KDF_ITERATIONS` — PBKDF2 iterations for AES-GCM
  - `WHITELIST_SALT` — constant mixed with a unique field (e.g., `idNumber`) to make the whitelist hash
- Allowlist:
  - Set `ALLOWED_HASHES` env var in Netlify (comma-separated 64-hex), **or**
  - Edit `data/allowed.json` in the repo.

**App whitelist integration**
The app computes `SHA-256( uniqueValue + ':' + WHITELIST_SALT )` and calls `/api/check?hash=<hex>`. If false, the ID is not shown.

**Deploy**
- Drag this folder to Netlify (or import repo). No build command. Publish dir is root.
