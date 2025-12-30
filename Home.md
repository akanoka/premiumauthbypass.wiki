# 🔐 PremiumAuthBypass

## 🧩 Overview

**PremiumAuthBypass** is a Minecraft plugin designed for **Paper / Spigot** servers using **AuthMe Reloaded**.  
It allows premium players to enable a **secure AuthMe bypass**, based on **manual authorization** and strict **IP verification**.

The plugin is built to work reliably across multiple versions of AuthMe by using **reflection**, ensuring maximum compatibility without depending on a specific API.

---

## 🎮 Purpose

On hybrid servers (premium + non-premium), AuthMe is essential but can be cumbersome for premium players who must log in manually every time they join.  

PremiumAuthBypass provides a balanced solution:  
- players remain protected by AuthMe  
- bypass is never automatic  
- each IP must be explicitly authorized by the player  
- server administrators maintain full control  

The result is a smooth experience for premium players without compromising server security.

---

## 🧠 Plugin Philosophy

PremiumAuthBypass is built on three core principles:

- **No blind trust**: bypass must be manually accepted  
- **IP-based security**: every connection is verified  
- **Maximum compatibility**: supports multiple AuthMe APIs  

A player can only benefit from the bypass if they:  
- have already authenticated via AuthMe  
- have explicitly authorized their IP  
- reconnect from a previously registered IP

---

## ⚙️ How it Works

When a player joins the server, the plugin follows this logic:

- If the player’s IP matches a previously authorized IP:  
  - AuthMe is automatically bypassed  
  - the player is logged in instantly
- If no IP matches:  
  - AuthMe functions normally  
  - the player is prompted to authorize their IP after authenticating  

This system allows **multiple IPs per player** while maintaining clear traceability.

---

## ⌨️ Main Commands

PremiumAuthBypass provides a single, simple command structure:

- `/premiumbypass accept`  
  Authorizes the current IP for AuthMe bypass

- `/premiumbypass revoke`  
  Removes the current IP from authorization

- `/premiumbypass revoke all`  
  Removes all authorized IPs for the player

- `/premiumbypass status`  
  Shows the list of currently authorized IPs

All actions are logged and secure.

---

## 🔐 Built-in Security

The plugin includes multiple security measures:

- Bypass impossible without prior authentication  
- Bypass strictly linked to the player’s IP  
- Automatic bypass deactivation if no IPs are authorized  
- No default bypass activation  
- Clear messages inform the player about their access status  

Using VPNs or unstable networks is **strongly discouraged** to avoid frequent IP changes.

---

## 📂 Data Management

Data is stored locally in a `linked.yml` file, associating:  
- the player’s name  
- the list of authorized IPs  
- the validation status  

No unnecessary data is collected.  
The plugin remains lightweight, fast, and privacy-friendly.

---

## 🔌 Compatibility

- Paper: compatible  
- Spigot: compatible  
- AuthMe Reloaded: required  
- Multiple AuthMe versions supported via reflection  
- Java 17+ recommended (Java 21 supported)

---

## 🚀 Why Choose PremiumAuthBypass?

PremiumAuthBypass does not replace AuthMe.  
It **enhances AuthMe intelligently**, offering a solution that is:  

- secure  
- transparent  
- controlled  
- suitable for serious servers  

It is designed for both administrators seeking control and premium players who want a smooth, hassle-free experience.

---

Welcome to the **PremiumAuthBypass wiki**.  
Following pages will cover detailed functionality, commands, security, installation, and configuration.
