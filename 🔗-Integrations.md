Crossroads includes optional integration support for several external plugins.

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

## 🛡️ AegisGuard

Crossroads supports **AegisGuard `1.2.7`** at runtime.

When AegisGuard is installed, Crossroads can:

- respect protected plot entry rules during Crossroads teleports
- avoid protected plots during RTP
- expose AegisGuard placeholders through Crossroads
- use AegisGuard ClaimBlocks as an optional cost source

---

## 🧩 PlaceholderAPI

Crossroads registers placeholders when PlaceholderAPI is present and enabled.

Examples:

- `crossroads_storage`
- `crossroads_economy_provider`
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
