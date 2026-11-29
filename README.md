# 异世界勇者 — public preview

Playable HTML5 preview of the private Origin game, rebuilt from main and hosted here so a phone can open it over HTTPS.

This preview is **not** the official source repository. Built artifacts only; a few path rewrites are applied so assets resolve under rawcdn.githack.com (the site is not at the domain root).

- Source Origin commit: `cf31c0f802b51262ddf171fac9b3694fa46f2521` (layout rebuild to the original main-screen structure; also includes intermediate `c9f09240` and `a87eb7eb`)
- Build: `npx vite build --base=./`
- Fonts: self-hosted subsets (not jsDelivr)
- Sprites and audio: relative URLs via `document.baseURI`
- Service worker: registered and scoped from `document.baseURI` / `self.registration.scope`

Open the SHA-pinned githack URL for a stable snapshot of this commit.
