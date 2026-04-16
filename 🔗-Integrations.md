Crossroads includes optional integration support for economy plugins, protection plugins, placeholders, migration tooling, and external modules.

---

## 🛡️ Protection Plugins

Crossroads now includes a shared protection compatibility layer for the major protection plugins server owners commonly run.

Currently supported providers:

- AegisGuard
- WorldGuard
- GriefPrevention
- Lands
- Residence
- Towny
- PlotSquared

When one or more of these plugins are present, Crossroads can:

- respect protected destinations during `/home`, `/warp`, `/spawn`, `/back`, and teleport request travel
- keep `/rtp` away from protected claims, plots, regions, or town blocks when enabled
- report detected providers in startup diagnostics and `/crossroads about`
- expose protection provider placeholders through PlaceholderAPI

Protection behavior is controlled in `config.yml` under:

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

### 🛡️ AegisGuard Extras

AegisGuard still has additional Crossroads-specific extras beyond the shared protection layer.

When AegisGuard is installed, Crossroads can also:

- expose AegisGuard placeholders through Crossroads
- use AegisGuard ClaimBlocks as an optional cost source

---

## 💰 Coffers

Coffers is the preferred economy integration when present.

Crossroads can use Coffers for:

- teleport costs
- RTP costs
- kit costs
- balance formatting

If Coffers is installed, Crossroads prefers it over Vault.

---

## 🏦 Vault

Vault works as a fallback economy bridge.

This keeps Crossroads compatible with many traditional economy plugins when Coffers is not installed.

---

## 🧩 PlaceholderAPI

Crossroads registers placeholders when PlaceholderAPI is present and enabled.

Examples:

- `crossroads_storage`
- `crossroads_economy_provider`
- `crossroads_protection_plugins`
- `crossroads_protection_count`
- `crossroads_protection_here`
- `crossroads_protection_here_plugin`
- `crossroads_nick`
- `crossroads_mail_unread`
- `crossroads_muted`
- `crossroads_shadow_muted`
- `crossroads_jailed`
- `crossroads_balance`
- `crossroads_aegis_enabled`
- `crossroads_aegis_version`
- `crossroads_aegis_claimblocks_available`
- `crossroads_aegis_plot_name`
- `crossroads_aegis_plot_owner`

---

## 📥 Essentials Import

Crossroads can import supported Essentials data with:

```text
/crossroads import essentials
```

Supported data:

- homes
- warps
- spawn
- nicknames

---

## 🔌 Modules

Crossroads supports external module jars placed in:

```text
plugins/Crossroads/modules
```

Module loading requires `features.modules: true`.
