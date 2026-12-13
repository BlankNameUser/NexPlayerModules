# NexPlayer Modules

Official signed `.nx` modules for NexPlayer phone. Modules install
inside the app from the Modules section, or by opening the `.nx`
file with NexPlayer. Phone only — modules do not run on TV.

## Modules

### Vault 1.0.3 — `vault-1.0.3.nx`

Private vault for files. PIN and biometric gate, encrypted private
storage, import and export through the system picker. Vault data
stays inside the module's private storage and is removed with it.

### NexPlayer Theme 1.0.3 — `nexplayer-theme-1.0.3.nx`

Theme builder. Load a wallpaper, icons and colours, choose blur or
solid, intensity and styles, preview in realtime, then apply.
Nothing is preloaded — the theme is built from chosen assets.

## Install

1. Download the `.nx` file from Releases.
2. Open it with NexPlayer, or add it from Modules **+**.
3. Signature is verified on install and on every load. The author
   key is pinned on first install; updates must match it.

## Build a module

Use the [Module Development Kit](https://github.com/BlankNameUser/NexplayerModuleDevelopmentKit):
API contract, templates, Gradle `packNx`, `nxpack` tools and a full
guide with permissions, slots and limits.

## Host

[NexPlayer](https://github.com/BlankNameUser/NexPlayer) — phone player.
[NexPlayer TV](https://github.com/BlankNameUser/NexPlayerTV) — TV player, no modules.
