# Nestling — website (GitHub Pages)

Live at **https://nestling-co.github.io/** (org repo `nestling-co/nestling-co.github.io`).

```
index.html                 → landing one-pager
privacy/index.html         → privacy policy  (https://nestling-co.github.io/privacy/)
cards/*.png                → real product cards (site gallery)
downloads/*.pdf            → free lead-magnet printable
```

## To go fully live (2 quick steps)

### 1. Custom domain  (unblocks Pinterest)
Pinterest needs the privacy policy on **your own domain**. Once you have one (e.g. `nestlingco.com`):
- Add a `CNAME` file here containing the domain (or set it in repo Settings → Pages → Custom domain).
- At your registrar, point the domain at GitHub Pages (apex `A` records to GitHub's IPs, or a `CNAME` for `www`/a subdomain → `nestling-co.github.io`).
- Then the privacy URL becomes `https://yourdomain/privacy/` → paste that into the Pinterest app.

### 2. Email capture (MailerLite/Kit)
The freebie form in `index.html` is a placeholder. To capture emails:
- Create a free MailerLite (or Kit) account + an embedded form.
- Replace `action="REPLACE_WITH_MAILERLITE_FORM_ACTION"` with your form's action (or paste MailerLite's embed in place of the `<form>`).
- Set the welcome automation to deliver `downloads/inhale-peace-exhale-tension-affirmation.pdf` (this is `[printable_link]` in `../marketing/email-sequences.md`).

Until then, the "Download the free print" link delivers the printable directly, so the page works today.
