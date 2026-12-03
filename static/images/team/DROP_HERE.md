# Team photos

Headshots are served from `/images/team/<name>.jpg` and displayed on
`content/team/members/members.md`.

## Present

Extracted from `website Copy 2025.docx`, centre-cropped to 400x400 JPEG.

| File | Assumed to be | Displayed |
| --- | --- | --- |
| `ugur.jpg` | Uğur Bayındır | yes (current member) |
| `courtney.jpg` | Courtney Townend | yes (current member) — uploaded directly, identity confirmed by the uploader |
| `huseyin.jpg` | Huseyin Kir | yes (former member) |
| `caroline.jpg` | Caroline Eastwood | yes (former member) |
| `jasmine.jpg` | Jasmine Belfiore | yes (former member) |
| `alida.jpg` | Alida Avola | yes (former member) |

> **Identities are inferred, not confirmed.** The docx anchors each floating
> image in the *previous* person's paragraph; the mapping above follows that
> pattern consistently but has not been verified against a known photo of
> anyone. Check each face before this goes to `main`.

## Still needed

- `david.jpg` — David Osumi-Sutherland
- `maria.jpg` — Maria Keays
- Andrea Domínguez Rivera (former member) — no photo in the docx

Until a photo arrives, that person shows a teal disc with their initials, so
the page stays even. To add one: drop a square-ish JPEG in here at roughly
400x400, then in `members.md` swap

    <span class="cs-avatar cs-avatar-placeholder" aria-hidden="true">XY</span>

for

    <img class="cs-avatar" src="/images/team/<name>.jpg" alt="<Full Name>" width="112" height="112" loading="lazy">

(use width/height 84 for former members).

## Brand assets

- `static/images/logo.svg` — full logo with wordmark, for slides and posters.
- `assets/logo-mark.svg` — the glyph alone. The navbar renders it as a CSS mask
  (inlined as a data URI in `_custom.scss`) so it follows the text colour; edit
  both if the mark ever changes.
- `assets/favicon.png`, `favicon.svg`, `mask-icon.svg`, `cover.png` — generated
  from the same mark and palette.
