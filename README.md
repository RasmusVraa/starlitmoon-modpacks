# StarlitMoon Modpacks

Per-file modpacks for [starlitmoon-launcher](https://github.com/RasmusVraa/starlitmoon-launcher).

## Publish a pack

From the launcher repo (or any machine with the modpacks clone):

```powershell
.\scripts\publish-modpack.ps1 -Slug all-of-aeronautics -ZipPath D:\pack.zip -Push
```

Or use **Админка → Сборки → «В GitHub»** in the launcher (needs a local clone path).

Layout after publish:

```
packs/{slug}/manifest.json
packs/{slug}/mods/...
packs/{slug}/config/...
```

## Packs

- `all-of-aeronautics` — All of Aeronautics (NeoForge 1.21.1)