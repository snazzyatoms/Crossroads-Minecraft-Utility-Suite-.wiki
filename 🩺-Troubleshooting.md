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
- AegisGuard compatibility is skipping protected plots

---

## 🛡️ Teleports Are Being Blocked

If AegisGuard is installed, Crossroads can respect plot entry restrictions.

Check:

- `aegisguard.teleport-respect-entry`
- whether the destination is inside a protected plot
- whether the player has access to that plot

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
