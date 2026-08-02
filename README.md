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

## Contact method

Both pages publish **`support@luistorres.app`** — an iCloud+ custom-domain
mailbox on a domain we own. The support page also offers GitHub Issues as a
public alternative.

Apple requires the support page to carry **working contact information**. A dead
address is a plausible rejection under Guideline 1.5, and worse than none,
because the sender believes they've been heard.

**It took three attempts to get here**, and the reasoning is worth keeping:

1. A personal Gmail — would have been indexed and scraped off a public page.
2. A dedicated Gmail — **disabled by Google hours after creation**, with no
   support line to appeal to.
3. `support@` on our own domain — nobody else can switch it off.

The same address is in `../dotMD/PRIVACY.md` and
`../dotMD/dotMD/Views/BugReport.swift`. All four move together:

```bash
grep -rn "support@luistorres.app" . ../dotMD/PRIVACY.md \
        ../dotMD/dotMD/Views/BugReport.swift
```

**Never a personal address.** These pages are public, indexed and scraped, and
it can't be recalled.

> **Keep the domain's auto-renew on.** The address is compiled into the app, so
> a lapsed domain doesn't just break mail — it can be re-registered by someone
> who would then receive users' bug reports.

Background in `../dotMD/SUPPORT-EMAIL-SETUP.md`.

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
