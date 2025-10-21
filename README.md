# 🛰️ PBS Server — FreeSWITCH on Docker

### 📖 Overview
The **PBS Server** project is a modular FreeSWITCH-based SIP server built and tested inside Docker on macOS.  
It enables **VoIP call routing**, **extension-based communication**, and **softphone interoperability** (Zoiper, Linphone, etc.) for local development and research.

This repository contains all configuration files required to run a fully functional internal FreeSWITCH setup, complete with SIP profiles, user directory, and dialplan routing.

---

## ⚙️ Features

- 🧱 **Dockerized FreeSWITCH Environment**  
  Clean, container-based setup using the `safarov/freeswitch:latest` image.

- ☎️ **Internal Profile Routing**  
  Configured to handle SIP registration and routing for extensions in the `2000–2099` range.

- 🔁 **Local Extension Bridging**  
  Direct SIP-to-SIP calling between local users without an external gateway.

- 💬 **Zoiper Desktop + iPhone Integration**  
  Seamless registration and calling using LAN IPs.

- 🧩 **Custom Dialplan + Directory**  
  All XML configurations modularized for maintainability.

---

## 🧑‍💻 Environment Setup

### 1. Clone Repository
```bash
git clone https://github.com/Vinwin266/PBS_Server.git
cd PBS_Server
