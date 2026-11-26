# miplata-media

Public hosting for the images and videos that Mi Plata publishes on its
social networks (Instagram, X, TikTok).

## Why it exists

Posts go out through Buffer, and Buffer does not take file uploads: every
image or video is passed as a **public URL** that must keep working until the
post is published, because Buffer fetches the file at that moment. GitHub
Pages serves these files for free, at a fixed address and with the right
content type (`video/mp4`, `image/png`), which Instagram and TikTok require.

The pieces themselves are made in
[VE-VIDEOS-MI-PLATA-PROMO](https://github.com/EdderCastro28/VE-VIDEOS-MI-PLATA-PROMO),
where the whole publishing process is documented (`docs/redes-sociales/`).

## Rules

- **Everything here is public.** Only commit what is going to be published.
  No drafts, no screenshots with personal data, no keys.
- One folder per post: `posts/YYYY-MM-DD-<slug>/`, with the files that post
  uses. Example:

  ```
  posts/2026-11-26-version-1-5-0/reel.mp4
  posts/2026-11-26-version-1-5-0/cover.png
  ```

- Public URL of a file:
  `https://miplataenactec.github.io/miplata-media/<path>`.
- **Never delete or rename a file of a scheduled post** before it is
  published: Buffer would fetch a broken link.
- GitHub limits files to 100 MB. A 60-second 1080×1920 reel is well below.

## Setup (once)

Settings → Pages → *Deploy from a branch* → `main` / `/ (root)`.
