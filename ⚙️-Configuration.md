Crossroads is built to be highly configurable, so server owners can keep the parts they want and disable the rest.

---

## 📂 Main Config Files

- `config.yml`
- `kits.yml`
- `motd.yml`
- `help.yml`
- `info.yml`

---

## 🎛️ Feature Toggles

Enable or disable major systems from `config.yml`.

```yml
features:
  homes: true
  warps: true
  spawn: true
  teleports: true
  back: true
  messaging: true
  kits: true
  rules: true
  welcome: true
  staff-tools: true
  inspection: true
  moderation: true
  text-pages: true
  economy: true
  placeholders: true
  signs: true
  gui: true
  backups: true
  modules: true
```

---

## 🌍 World Profiles

World profiles let multiple worlds share the same Crossroads behavior.

```yml
world-profiles:
  aliases:
    survival:
      - world
```

World profiles affect:

- homes
- warps
- spawn profiles
- kits
- placeholders and message context

---

## 💾 Storage

Crossroads supports:

- `YAML`
- `SQLITE`
- `MYSQL`

```yml
storage:
  type: YAML
```

---

## ⏱️ Cooldowns

Command cooldowns are persistent and configurable.

```yml
cooldowns:
  commands:
    home: 5
    warp: 5
    spawn: 10
    back: 15
    tpa: 20
    tpahere: 20
    rtp: 120
```

---

## 💰 Economy

Crossroads supports both standard economy mode and AegisGuard ClaimBlocks mode.

```yml
economy:
  mode: money
  costs:
    home: 0.0
    warp: 0.0
    spawn: 0.0
    back: 0.0
    tpa: 0.0
    tpahere: 0.0
    rtp: 0.0
```

Supported modes:

- `money`
- `aegis_claim_blocks`

---

## 🎯 Random Teleport

```yml
rtp:
  min-radius: 64
  max-radius: 1500
  max-attempts: 12
  disabled-worlds: []
```

---

## 🛡️ Protection Compatibility

Crossroads can respect external protection plugins during teleports and RTP.

```yml
protection:
  enabled: true
  teleport-respect-entry: true
  rtp-avoid-protected-areas: true
  providers:
    aegisguard: true
    worldguard: true
    griefprevention: true
    lands: true
    residence: true
    towny: true
    plotsquared: true
```

What these settings do:

- `enabled`: turns the protection compatibility layer on or off
- `teleport-respect-entry`: blocks Crossroads teleports into protected destinations the player should not enter
- `rtp-avoid-protected-areas`: makes `/rtp` skip protected destinations when possible
- `providers.*`: enables or disables individual adapters without removing the rest

---

## 🛡️ AegisGuard Compatibility Settings

Older AegisGuard-specific keys still exist for backward compatibility and AegisGuard-specific extras.

```yml
aegisguard:
  teleport-respect-entry: true
  rtp-avoid-protected-plots: true
```

Crossroads now prefers the shared `protection.*` settings for general protection behavior.

---

## 🧩 GUI and Sign Settings

```yml
gui:
  warps:
    enabled: true
  kits:
    enabled: true
```

Sign support is controlled through the main feature toggles.

---

## 🎨 Message Theme

Crossroads uses semantic message colors so the whole plugin can be re-themed easily.

Available palette keys:

- `error`
- `success`
- `warn`
- `info`
- `accent`
- `text`
- `subtle`
- `muted`
- `highlight`

---

## 👋 Welcome Messages

Welcome messages support:

- first join
- returning players
- per-world overrides

This allows different server areas to feel distinct without needing another plugin.
