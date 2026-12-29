# FiveM-Images

Public asset CDN for FiveM resources, served through [jsDelivr](https://www.jsdelivr.com/)'s
GitHub-backed CDN rather than `raw.githubusercontent.com` (which is rate-limited and not
intended for this).

Repo: https://github.com/lGodHatesMel/FiveM-Images

Base URL:

```
https://cdn.jsdelivr.net/gh/lGodHatesMel/FiveM-Images@main/<Folder>/<file>
```

Folder names are capitalized (`Animations`, `Vehicles`, `Clothing`) and jsDelivr paths are
case-sensitive — match the case exactly or the request 404s.

Pin to a tag instead of `@main` once a folder's contents are stable — jsDelivr caches `@main`
aggressively, so a tagged version is the reliable way to force a refresh after replacing files.

## Layout

```
FiveM-Images/
  Animations/   emote preview clips (see below)
  Vehicles/
  Clothing/
```

## Animations/

Preview clips for the WHIP emote menu (transparent VP9 `.webm`, 192x288), one folder per group:

```
Animations/Emotes/  Animations/PropEmotes/  Animations/Dances/  Animations/Walks/  Animations/Custom/
```

## Vehicles/ and Clothing/

Not wired up to anything yet. Layout to be decided before first use — vehicle previews will
likely need a model-hash-based key, clothing likely component+drawable+texture, neither of
which is the name-based scheme Animations/ uses.
