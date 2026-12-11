# FINN CMP XSS — GitHub Pages PoC

DOM XSS on **`www.finn.no`** via the Sourcepoint CMP notice postMessage chain.

## URLs

After deploying this folder to the root of `ehpavan.github.io`:

```
https://ehpavan.github.io/finn/
https://ehpavan.github.io/finn/read-pii/
https://ehpavan.github.io/finn/update-name/
```

| Path | Proof | What it does |
|---|---|---|
| `/finn/read-pii/` | **C — Confidentiality** | Triggers the XSS, reads `/job/profile/your-cv.data` (email, name, phone, headline, CSRF token length), and shows the raw response on the PoC page. |
| `/finn/update-name/` | **I — Integrity** | Reads the real form `csrfToken` via a same-origin iframe, changes only the first name to `Xss-pwned-by-pavan`, verifies it, and leaves it changed so you can verify it on your FINN profile. Other fields are preserved. |

The availability impact (`DELETE /job/profile/settings/delete.data`) is documented in the report
and **deliberately not included** here — it would destroy the account.

## Deploy

Copy the `finn/` directory to the **root** of your `ehpavan.github.io` repository, then:

```bash
git add finn
git commit -m "FINN CMP XSS PoC"
git push
```

GitHub Pages serves it at `https://ehpavan.github.io/finn/`.

Files:

```
finn/
├── index.html                  # landing page (links to both PoCs)
├── exploit.js                  # shared CMP chain driver (popup + postMessage)
├── signed_msg.json             # valid FINN-signed consent message (public)
├── read-pii/index.html         # C: PII read + raw response
└── update-name/index.html      # I: name change
```

## One-click behavior

- If the triager **clicks a link** to the PoC page (report/chat), the page auto-opens the FINN
  popup on load using the click's activation. Everything else is automatic.
- If they **paste the URL**, Chrome blocks the popup; the page shows a full-page
  **“Click anywhere to continue”** gate. That click opens the popup and starts the PoC.
- No “Run” button, no consent click. The consent notice is forced with
  `?_sp_vendor_list_additions=true&_sp_legal_basis_changes=true`, and the attacker page sends
  `sp.choiceAction` itself.

## Requirements

- Be **logged in to FINN** in the same browser (the PoC reads *your own* account data).
- Allow popups for `ehpavan.github.io` (the gate handles this).
- `signed_msg.json` must be present (the valid FINN-signed message). If FINN rotates the signing
  key or message schema, regenerate it from
  `GET https://cmpv2.finn.no/wrapper/v2/messages` with a no-consent `campaigns.gdpr.consentStatus`
  body; only `message_json_string` + `signature` are needed.

## What it proves

1. `cmpv2.finn.no` notice app: `loadPreloadedMsg` has an inverted origin check
   (`!(b.v.indexOf(e.origin) > -1)`) and trusts the unsigned `message_choice`.
2. `handleMessages` accepts `sp.choiceAction` from any origin and forwards the unsigned choice to
   `window.parent` as `sp.hideMessage`.
3. `www.finn.no`'s `wrapperMessagingWithoutDetection.js` uses the unsigned
   `message_choice.iframe_url` as an iframe `src` → `javascript:` executes on the authenticated
   `www.finn.no` origin.
4. From there: read PII (`/job/profile/your-cv.data`), read the form `csrfToken`, and modify PII
   with the full form-encoded body; the PoC leaves the first name changed so it can be verified.

## Safety

- No data is sent to any third party; the page is static and has no analytics.
- The read PoC only reads the logged-in account's own data.
- The write PoC changes only `firstName`; other fields are sent
  back with their current values so they are preserved.
- The destructive delete endpoint is **not** executed.

## Verified results (test account)

- Read PII: `email`, `firstName`, `lastName`, `phone`, `headline`, `csrfTokenLen` from
  `/job/profile/your-cv.data` (raw response ~79 KB).
- Integrity: `Pavan → Xss-pwned-by-pavan`, POST **202**, token 108 chars,
  `othersPreserved: true`.
