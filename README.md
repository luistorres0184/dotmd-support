# dotMD — support site

Two pages, no build step, no dependencies. They exist to fill the two URLs App
Store Connect requires:

| App Store Connect field | Page | Required? |
| --- | --- | --- |
| **Support URL** | `index.html` | Yes |
| **Privacy Policy URL** (App Privacy section) | `privacy.html` | Yes |
| Marketing URL | either, or leave blank | No |

Both fields are editable **any time without submitting a build**, so hosting on
GitHub Pages now costs nothing later — point them at your own domain when you
buy one and the listing updates immediately.

---

## Contact address

Both pages publish `support.luistorres.apps@gmail.com` — a dedicated mailbox,
meant to be public. Apple requires the support page to carry **up-to-date contact
information**; a page with nowhere to write is a plausible rejection under
Guideline 1.5.

**Never swap in a personal address.** These pages are public, indexed by search
engines and scraped by address harvesters, and it can't be recalled afterwards.

The same address also appears in `../dotMD/PRIVACY.md` and
`../dotMD/dotMD/Views/BugReport.swift`. All four move together:

```bash
grep -rn "support.luistorres.apps" . ../dotMD/PRIVACY.md \
        ../dotMD/dotMD/Views/BugReport.swift
```

**Still to do once:** send a test message to the address and confirm it arrives.
Mail to a Gmail account that was never created is discarded silently — no bounce
to the sender, no notification to you, and from the outside that's
indistinguishable from nobody having written in. Full note in
`../dotMD/SUPPORT-EMAIL-SETUP.md`.

---

## Publishing on GitHub Pages

1. Create a **public** repo — `dotmd-support` is a good name.
2. Upload `index.html` and `privacy.html` to the root (drag them into the web
   uploader, or `git push`).
3. **Settings → Pages → Source: Deploy from a branch**, branch `main`, folder
   `/ (root)`. Save.
4. Wait a minute or two. Your URLs are:

   ```
   https://<username>.github.io/dotmd-support/
   https://<username>.github.io/dotmd-support/privacy.html
   ```

5. **Open both in a private window before pasting them into App Store Connect.**
   A Support URL that 404s at review time is a rejection, and Pages is silent
   when the branch or folder is set wrong.

### Later, on your own domain

Add a `CNAME` file containing the domain, point a DNS `CNAME` record at
`<username>.github.io`, then update the two URLs in App Store Connect. No
resubmission needed.

---

## Keeping the privacy page honest

`privacy.html` is a hand-converted copy of `../dotMD/PRIVACY.md`. They will drift
if you let them. **PRIVACY.md is the source of truth** — when it changes, mirror
the change here and bump the date in both.

The claims in it are load-bearing: "no network requests of its own" is why the
App Store listing declares no data collection, and it's why the in-app bug
reporter opens Mail instead of posting to a server. Don't weaken the page to
match a feature; change the feature.

---

## What's on the support page

The FAQ answers were checked against the shipping build on 1 August 2026 — menu
paths included, since a support page that names a button which doesn't exist is
worse than no support page:

- Where notes are stored · setting up folder sync
- **"My library looks empty after an update"** — the reassuring answer, pointing
  at *Settings › Sync*. Worth keeping near the top: an unreachable synced folder
  is the one failure that looks like data loss but isn't.
- Restoring from **Trash** (the sidebar row is "Trash", not "Recently Deleted")
- Opening existing `.md` files · pasting from an AI
- Offline / no account · **Settings › Privacy & Security** for App Lock

If the UI changes, re-check these. Wrong instructions generate more support mail
than none.
