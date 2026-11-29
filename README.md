# 异世界勇者 — public preview

Playable HTML5 preview of the private Origin game, rebuilt from main and hosted here so a phone can open it over HTTPS.

This preview is **not** the official source repository. Built artifacts only; a few path rewrites are applied so assets resolve under rawcdn.githack.com (the site is not at the domain root).

- Source Origin commit: `2327d9fee32b34b018578cce53d0f16313e16bc1` (A2 meadow art pack on the swordsman slice; also includes intermediate `64a7c96f`)
- Build: `npx vite build --base=./`
- Fonts: self-hosted subsets (not jsDelivr)
- Sprites, A2 art, and audio: relative URLs via `document.baseURI`
- Service worker: registered and scoped from `document.baseURI` / `self.registration.scope`
- Growth preview (早/中/晚): in the page console run `localStorage.setItem('isekai-growth','1'); location.reload()` — buttons appear on the battle tab and only swap the drawn loadout, they do not write a save.

Open the SHA-pinned githack URL for a stable snapshot of this commit.
