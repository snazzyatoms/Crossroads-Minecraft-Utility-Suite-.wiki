Crossroads permission nodes are grouped below by access level.

---

## 👤 Player Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `crossroads.home` | `true` | Use home commands |
| `crossroads.warp` | `true` | Use warp commands |
| `crossroads.spawn` | `true` | Use spawn and teleport request commands |
| `crossroads.back` | `true` | Use `/back` |
| `crossroads.msg` | `true` | Use messaging, reply, ignore, mail, and nick |
| `crossroads.kit` | `true` | Use kit commands |
| `crossroads.kit.starter` | `true` | Claim the starter kit |
| `crossroads.kit.builder` | `true` | Claim the builder kit |
| `crossroads.kit.adventurer` | `true` | Claim the adventurer kit |
| `crossroads.rules` | `true` | View server rules |
| `crossroads.teleport` | `true` | Use teleport request commands |

---

## 🛠️ Staff Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `crossroads.staff` | `op` | Use staff utility commands |
| `crossroads.staff.see` | `op` | See vanished staff members |
| `crossroads.inspect` | `op` | Use inspection commands |
| `crossroads.moderation` | `op` | Use moderation commands and logs |

---

## 🧰 Admin Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `crossroads.admin` | `op` | Use administrative Crossroads commands |
| `crossroads.home.unlimited` | `op` | Bypass the home limit |
| `crossroads.cooldown.bypass` | `op` | Bypass command cooldowns |

---

## 📦 Suggested Groups

### Players

- `crossroads.home`
- `crossroads.warp`
- `crossroads.spawn`
- `crossroads.back`
- `crossroads.msg`
- `crossroads.kit`
- `crossroads.rules`

### Staff

- All player permissions
- `crossroads.staff`
- `crossroads.inspect`
- `crossroads.moderation`
- `crossroads.staff.see`

### Admins

- All staff permissions
- `crossroads.admin`
- `crossroads.home.unlimited`
- `crossroads.cooldown.bypass`

---

## 📌 Notes

- `crossroads.admin` acts as a broad override for most Crossroads checks.
- Kit permissions can be extended further with custom permission nodes in `kits.yml`.
