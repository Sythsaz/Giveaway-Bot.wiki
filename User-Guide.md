# User Guide

Comprehensive manual for operating the Giveaway Bot.

> **Note**: For installation instructions, see the **[Deployment Guide](Deployment-Guide)**.

---

## 🏁 The Giveaway Lifecycle

Every giveaway follows this simple 4-step cycle:

### 1. **Open** (`!start` / `!giveaway start`)
- **What happens**: The bot starts accepting entries.
- **Notifications**:
    - **Live Chat**: "🎉 Giveaway is now OPEN! Type !enter to join!"
    - **Display**: OBS Overlay appears (if configured).
    - **Toast**: Windows notification "Giveaway Started".

### 2. **Enter** (`!enter` / `!join`)
- **Users**: Viewers type the command in chat.
- **Validation**:
    - Checks cooldowns (`MaxEntriesPerMinute`).
    - Validates user requirements (Subscriber, Account Age).
    - Checks for duplicate entries.
- **Confirmation**: Bot replies "✅ {User}, you're entered!" (optional).

### 3. **Draw** (`!draw` / `!giveaway draw`)
- **What happens**: The bot picks a random winner from the pool.
- **Process**:
    - **Wheel of Names**: If enabled, the browser opens and spins the wheel.
    - **Direct**: If wheel is disabled, the winner is picked instantly.
- **Announcement**:
    - **Live Chat**: "🏆 WINNER is {User}!"
    - **Toast**: Windows notification "Winner Selected: {User}".
- **Winner Tracking**: Detailed winner info is logged to `dumps/Winners.txt`.

### 4. **Close** (`!end` / `!giveaway end`)
- **What happens**: Entries are locked. No new users can join.
- **Cleanup**: Entry list is cleared (unless persistent mode is on).
- **Notifications**:
    - **Live Chat**: "❌ Giveaway is CLOSED."

---

## 🔔 Toast Notifications

The bot sends Windows "Toast" notifications (pop-ups near the system tray) to keep you informed while you are gaming or streaming.

### Enabled Events
By default, you get notified for:
- **Giveaway Opened**: Confirms the start command worked.
- **Winner Selected**: Shows the winner's name immediately.
- **Giveaway Closed**: Confirms the end command.
- **Security Alerts**: Warnings about potential bot attacks or errors.

To disable these, see the **[Configuration Reference](Configuration-Reference#toastnotifications)**.

---

## ⚙️ Commands Overview

Full command list is available in the **[Commands Reference](Commands)**.

| Command | Usage | Description |
| :--- | :--- | :--- |
| **!enter** | Public | Join the specific active giveaway. |
| **!start** | Mod | Opens the default "Main" profile. |
| **!draw** | Mod | Picks a winner for the active profile. |
| **!end** | Mod | Closes the giveaway. |
| **!giveaway** | Mod | Master command system (see below). |

### Master Command (`!giveaway`)

Use `!giveaway help` to see all options.

- `!giveaway list`: Show all winners this session.
- `!giveaway config reload`: Reloads `giveaway_config.json` without restarting bot.
- `!giveaway profile <name>`: Switch active profile (e.g., `!giveaway profile Weekly`).

---

## 📂 Configuration & Advanced Features

- **[Configuration Reference](Configuration-Reference)**: Detailed JSON settings.
- **[Advanced Configuration](Advanced-Configuration)**: Tweaking performance and security.
- **[FAQ](FAQ)**: Common issues and troubleshooting.

---

**[← Back to Home](Home)**
