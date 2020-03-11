
### Vault creation

    gringotts.createvault:
      default: true

Allow players to create any type of vault.

---

    gringotts.createvault.admin:
      default: op

Allow players to create vaults for other players.

---

    gringotts.createvault.player:
      default: true

Allow players to create vaults for their own account.

---

    gringotts.createvault.faction:
      default: true

Allow players to create vaults for their faction (Factions only).

---

    gringotts.createvault.town:
      default: true

Allow players to create vaults for their town (Towny only).

---

    gringotts.createvault.nation:
      default: true

Allow players to create vaults for their nation (Towny only).

---

    gringotts.createvault.worldguard:
      default: true

Allow players to create vaults for WorldGuard regions they are member of.

### Vault usage

    gringotts.usevault
      default: true

Use player inventory and player's enderchest as vault when player is online.

---

    gringotts.usevault.inventory
      default: true

Use player inventory as vault when player is online.

--- 
    gringotts.usevault.enderchest
      default: true

### User commands

Use Gringotts commands.

    gringotts.command
      default: true

---
 
Allow transfer command (pay)

    gringotts.transfer:
      default: true

---

Allow withdrawal of money from chest storage to inventory via `/money withdraw`.
    
    gringotts.command.withdraw:
      default: true
    
---

Allow deposit of money to chest storage from inventory via `/money deposit`.
    
    gringotts.command.deposit:
      default: true

### Admin permissions

Allow players to transfer money to other accounts via `/money pay`

    gringotts.admin:
      default: op

Allow use of all `/moneyadmin` commands
