This page covers the full Crossroads command set for players, staff, and administrators.

---

## 🏠 Travel Commands

| Command | Description |
| --- | --- |
| `/home [name]` | Teleport to one of your homes |
| `/sethome [name]` | Save your current location as a home |
| `/delhome [name]` | Delete a saved home |
| `/homes` | List your saved homes |
| `/warp [name]` | Open the warp menu or teleport directly |
| `/setwarp [profile:]<name>` | Create a warp |
| `/delwarp [profile:]<name>` | Delete a warp |
| `/warps` | List visible warps |
| `/spawn` | Teleport to the current spawn profile |
| `/setspawn [profile]` | Set a spawn profile |
| `/back` | Return to your previous saved location |

---

## 🌍 Teleport Request Commands

| Command | Description |
| --- | --- |
| `/tpa <player>` | Request to teleport to a player |
| `/tpahere <player>` | Ask a player to teleport to you |
| `/tpaccept` | Accept a teleport request |
| `/tpdeny` | Deny a teleport request |
| `/tpacancel` | Cancel your outgoing teleport request |
| `/rtp` | Randomly teleport to a safe location |

---

## 💬 Social Commands

| Command | Description |
| --- | --- |
| `/msg <player> <message>` | Send a private message |
| `/reply <message>` | Reply to the last private message |
| `/ignore <player>` | Ignore or unignore a player |
| `/mail inbox` | View your offline mail |
| `/mail send <player> <message>` | Send offline mail |
| `/mail read <id>` | Read a specific mail entry |
| `/mail clear <id|all>` | Delete one or all mail entries |
| `/nick <name|off>` | Set or clear your nickname |

---

## 📖 Text and Info Commands

| Command | Description |
| --- | --- |
| `/motd` | View the message of the day |
| `/help [page]` | View a help page |
| `/info [page]` | View an info page |
| `/rules` | View the server rules |

---

## 🎒 Kit Commands

| Command | Description |
| --- | --- |
| `/kit [name]` | Open the kit menu or claim a kit directly |

---

## 🛠️ Staff Commands

| Command | Description |
| --- | --- |
| `/fly` | Toggle flight |
| `/vanish` | Toggle vanish |
| `/staffmode` | Enter or leave staff mode |
| `/socialspy` | View private messages as staff |
| `/invsee <player>` | View a player's inventory |
| `/endersee <player>` | View a player's ender chest |
| `/seen <player>` | Check a player's last recorded activity |

---

## 🛡️ Moderation Commands

| Command | Description |
| --- | --- |
| `/freeze <player> [reason]` | Freeze a player |
| `/unfreeze <player>` | Remove a freeze |
| `/mute <player> <duration> [reason]` | Mute a player |
| `/unmute <player>` | Remove a mute |
| `/warn <player> [category] <reason>` | Log a warning |
| `/kick <player> [reason]` | Kick a player |
| `/tempban <player> <duration> [reason]` | Temporarily or permanently ban a player |
| `/unban <player>` | Remove a Crossroads ban |
| `/setjail <name>` | Save a jail location |
| `/jail <player> <jail> [duration] [reason]` | Jail a player |
| `/unjail <player>` | Release a player from jail |
| `/shadowmute <player>` | Toggle shadow mute |
| `/staffnote <player> <note>` | Add a private staff note |
| `/stafflog <player> [limit]` | View moderation history |
| `/history <player> [limit]` | Alias for `/stafflog` |

---

## 🧰 Admin Commands

| Command | Description |
| --- | --- |
| `/crossroads about` | View Crossroads status and integration info |
| `/crossroads reload` | Reload config and content |
| `/crossroads modules` | List loaded modules |
| `/crossroads backup create` | Create a manual backup |
| `/crossroads import essentials` | Import supported Essentials data |

---

## 📝 Notes

- Homes and warps can use scoped names like `global:home` or `survival:market`.
- Duration values support `s`, `m`, `h`, `d`, `w`, and `perm`.
- `/warp` and `/kit` may open GUI menus depending on your config.
