Persistence is one of the most important parts of Crossroads.

---

## 🗄️ Supported Backends

- **YAML**
- **SQLite**
- **MySQL**

---

## 📦 What Crossroads Saves

- homes by world profile
- warp and spawn profile data
- command cooldowns
- kit cooldowns
- ignore lists
- offline mail
- nicknames
- mute, shadow mute, freeze, ban, and jail state
- back locations
- jail definitions
- moderation logs and staff notes

---

## 🔄 Autosave

Crossroads can autosave persistent state on an interval.

```yml
persistence:
  autosave:
    enabled: true
    interval-seconds: 120
```

Crossroads also saves during clean shutdown.

---

## 🧠 Backend Recommendations

### YAML

Best for:

- small private servers
- testing
- lightweight installs

### SQLite

Best for:

- single-server production setups
- stronger persistence without running MySQL

### MySQL

Best for:

- larger communities
- shared infrastructure
- networked or multi-service setups

---

## 🛟 Crash Safety Notes

Crossroads uses safer file replacement for YAML and structured storage for SQL backends, but no plugin can guarantee zero data loss during a hard kill at the exact wrong moment.

For the strongest practical persistence:

- use SQLite or MySQL
- keep autosave enabled
- leave backups enabled

---

## 🗃️ Backups

Crossroads supports:

- startup backups
- shutdown backups
- manual backup creation

Manual backup command:

```text
/crossroads backup create
```
