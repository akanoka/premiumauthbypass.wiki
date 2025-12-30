# 📘 Detailed Command Functionality

This page explains in detail how each command provided by **PremiumAuthBypass** works, what it does internally, and when it should be used.  
All commands are designed to be simple to use for players, while enforcing strict security rules behind the scenes.

---

## ⌨️ Command Structure

PremiumAuthBypass uses a single root command:

`/premium`

All subcommands are player-only and cannot be executed from the console.  
This design ensures that each action is directly linked to the player’s identity and IP address.

---

## ✅ `/premiumbypass accept`

### Purpose

This command allows a player to **manually authorize their current IP address** for AuthMe bypass.

It is the **only way** to enable the bypass system and must be executed **after** the player has successfully authenticated using AuthMe.

---

### How it Works

When the player runs `/premium accept`, the plugin performs several checks:

- Verifies that the command sender is a player  
- Ensures the player is currently authenticated via AuthMe  
- Retrieves the player’s current IP address  
- Checks whether this IP is already authorized  
- Stores the IP in the player’s authorized IP list if valid  

Once completed, the IP is permanently linked to the player until it is manually revoked.

---

### Result

- The current IP becomes trusted  
- Future connections from this IP will automatically bypass AuthMe  
- The player will be logged in instantly on join  

This process does **not** affect other IPs and does **not** remove AuthMe itself.

---

## ❌ `/premium revoke`

### Purpose

This command removes the **current IP address** from the player’s list of authorized IPs.

It is useful when a player changes network, moves location, or wants to remove access from a previously trusted connection.

---

### How it Works

When executed, the plugin:

- Identifies the player’s current IP  
- Checks if the IP exists in the authorized list  
- Removes the IP if found  
- Updates the stored data immediately  

If the IP was not previously authorized, no changes are made.

---

### Result

- The current IP is no longer trusted  
- AuthMe will no longer be bypassed from this IP  
- The player must authenticate normally on the next login  

Other authorized IPs remain unaffected.

---

## 🚫 `/premium revoke all`

### Purpose

This command completely **resets the bypass state** for the player by removing **all authorized IP addresses**.

It is intended for security resets or situations where all trusted connections should be invalidated at once.

---

### How it Works

Upon execution, the plugin:

- Clears the entire IP list associated with the player  
- Updates the data file instantly  
- Disables bypass eligibility entirely  

This action is irreversible unless new IPs are manually accepted again.

---

### Result

- No IPs remain authorized  
- AuthMe bypass is fully disabled  
- The player must authenticate normally from all locations  

This command provides the highest level of control for the player.

---

## 📊 `/premium status`

### Purpose

This command allows the player to **view their current bypass status** and see which IPs are authorized.

It provides transparency and helps players manage their trusted connections.

---

### How it Works

When executed, the plugin:

- Retrieves the player’s stored IP list  
- Checks whether bypass is currently active  
- Displays each authorized IP clearly  

If no IPs are authorized, the plugin informs the player that bypass is disabled.

---

### Result

- The player knows exactly which IPs are trusted  
- No data is modified  
- No security state is changed  

This command is purely informational.

---

## 🔐 Security Notes

- All commands require the player to be authenticated via AuthMe  
- Commands cannot be used by the console  
- IP changes immediately affect bypass eligibility  
- Bypass is never enabled by default  

Players using VPNs or unstable networks may experience frequent IP changes, which can reduce the effectiveness of the bypass system.

---

## 🧠 Summary

PremiumAuthBypass commands are intentionally minimal but powerful:

- **`accept`** grants trust  
- **`revoke`** removes trust  
- **`revoke all`** resets trust completely  
- **`status`** provides visibility  

This approach ensures a secure, transparent, and user-controlled AuthMe bypass system.
