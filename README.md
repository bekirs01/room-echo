# Room Echo site

Static legal site for the iOS app "Room Echo Meter: Reverb Test" (privacy policy and support page), planned for GitHub Pages at https://bekirs01.github.io/room-echo/.

- `/` landing, `/privacy/`, `/support/`
- English is written in the HTML (works without JavaScript); `assets/i18n.js` swaps in tr, en, es, de, fr, pt, it, ru, ja, zh, nl, pl, uk, ko, zh-Hant.
- Language: `?lang=xx`, otherwise the browser language, otherwise English.
- No external fonts, CDNs, cookies or trackers. `.nojekyll` disables Jekyll.

Publish: push this folder to a `room-echo` repository on GitHub and enable Pages (branch `main`, root). Not pushed yet.
