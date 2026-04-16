If something is not working as expected, this page should help narrow it down quickly.

---

## 🚫 A Feature Is Not Working

Check these first:

- the relevant feature is enabled in `config.yml`
- the player has the right permission
- the command is not on cooldown
- the correct world profile is being used

---

## 💰 Economy Costs Do Not Work

Check:

- `features.economy` is enabled
- `economy.mode` is set correctly
- Coffers or a Vault provider is installed if using `money`
- AegisGuard is installed if using `aegis_claim_blocks`

Use `/crossroads about` to view the active economy provider.

---

## 🧩 Placeholders Are Blank

Check:

- PlaceholderAPI is installed
- `features.placeholders` is enabled
- the placeholder requires a player context

---

## 🌍 RTP Keeps Failing

Possible causes:

- the world is listed in `rtp.disabled-worlds`
- Crossroads cannot find a safe location
- protection compatibility is skipping protected claims, plots, regions, or town blocks
- one or more protection providers are enabled in `protection.providers.*`

---

## 🛡️ Teleports Are Being Blocked

Crossroads can now respect supported protection plugins when teleports would land inside protected areas.

Check:

- `protection.enabled`
- `protection.teleport-respect-entry`
- the relevant entries under `protection.providers.*`
- whether the destination is inside a protected claim, plot, region, land, residence, or town block
- whether the player has access in the relevant protection plugin

Use `/crossroads about` to see which protection providers Crossroads currently detected.

---

## 🔗 A Protection Plugin Is Installed But Not Being Used

Check:

- the plugin is installed and enabled before Crossroads finishes startup
- the adapter is enabled under `protection.providers.*`
- the plugin name matches one of the supported providers
- Crossroads startup diagnostics mention the detected protection providers

If the provider is missing from diagnostics, Crossroads did not hook into it successfully.

---

## ⚠️ Paper Login Warning

If you see a Paper warning about `HorriblePlayerLoginEventHack`, Crossroads should no longer be the cause in the current build. If the warning remains, another plugin is likely still using `PlayerLoginEvent`.

---

## 💾 Data Seems Missing After Restart

Check:

- the selected storage backend
- file or folder write permissions
- whether the server was hard-killed
- autosave settings
- console warnings related to storage or save failures

For stronger persistence, use SQLite or MySQL instead of YAML.

---

## 🧱 Crossroads Will Not Start

Check:

- Java version
- Paper or Spigot version
- broken config formatting
- integration settings that no longer match installed plugins

Always review the first Crossroads stack trace in console if startup fails.
