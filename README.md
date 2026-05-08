# Claimary — Support

Static support page for the **Claimary** iOS app (*Claimary: Subscription Tracker* on the
App Store), served from this repository via GitHub Pages.

## Updating the support page

Edit `index.md`, commit, push. GitHub Pages rebuilds within ~30 seconds. The current copy
is placeholder — replace with real contact info, FAQ entries, and a privacy policy link
before App Store submission.

## Layout

```
index.md       Markdown content rendered as the public support page.
_config.yml    Jekyll theme + site title.
.gitignore     Standard Jekyll ignores.
```

No backend, no analytics, no per-user data. Just static HTML served by GitHub Pages.

## Privacy

The Claimary app does not make any outbound network calls during normal operation —
this support page is opened by the user via a link, not auto-fetched in the background.
