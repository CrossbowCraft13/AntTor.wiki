# 📱 Platforms & Devices

**AntTor is designed to install on any device.**

The core design goal is that installing AntTor should feel as easy as installing any normal application — whether that device is a phone in your pocket or a server in a data center.

---

## 👤 Client Devices

Any device can be a **client** — consuming the network without contributing infrastructure. No contribution is ever required to use AntTor.

- 📱 **Android & iOS** — phones and tablets are first-class clients, designed with battery awareness, data-cap awareness, and background operation in mind
- 💻 **Windows, macOS & Linux** — desktops and laptops, from a single connect button to an advanced network inspector for power users
- 📺 **Smart TVs & set-top boxes** — for streaming-oriented P2P applications

## 🌐 Home & Embedded

More capable home hardware can do more than just connect — it can contribute to the colony.

- 📡 **Routers (e.g., OpenWrt)** — always-on hardware that can act as a lightweight relay or cache node
- 🗄️ **NAS devices (e.g., Synology)** — plenty of always-on storage for cache nodes
- 🍓 **Raspberry Pi & single-board computers** — cheap, always-on community nodes

## 🖥️ Servers

Servers are where the heavy lifting happens.

- ☁️ **VPS & dedicated servers** — ideal for relays, cache nodes, and exit nodes
- 🏠 **Home servers** — spare capacity from machines you already run
- 🤝 **Existing Tor relay operators** — see [Running AntTor Alongside Tor](AntTor-with-Tor)

---

## 🧩 Device Roles at a Glance

| Device | Typical role | Notes |
| --- | --- | --- |
| Phone / tablet | Client | Battery- and data-aware |
| Laptop / desktop | Client | Optional cache contribution under user control |
| Router / NAS / Pi | Relay or cache | Always-on, low power |
| VPS / dedicated server | Relay, cache, or exit | High bandwidth, high availability |

> 🐜 The anthill philosophy applies to hardware too: no single device needs to carry the network — thousands of modest devices can.

---

*This page reflects the intended design and may change as the project evolves.*
