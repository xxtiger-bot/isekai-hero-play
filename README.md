# 异世界勇者 — public preview

Playable HTML5 preview of the private Origin game, rebuilt from main and hosted here so a phone can open it over HTTPS.

This preview is **not** the official source repository. Built artifacts only; a few path rewrites are applied so assets resolve under rawcdn.githack.com (the site is not at the domain root).

- Source Origin commit: `e38dba25ba39b2cad3ffdafa6eb108ef7ca7e462` (spread each wave across the field; fix filled-black ellipses and float damage beside the body)
- Build: `npx vite build --base=./`
- Fonts: self-hosted subsets (not jsDelivr)
- Sprites and audio: relative URLs via `document.baseURI`
- Service worker: registered and scoped from `document.baseURI` / `self.registration.scope`

Open the SHA-pinned githack URL for a stable snapshot of this commit.
