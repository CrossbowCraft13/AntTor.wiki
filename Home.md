# 🐜 AntTor Wiki

**The Tor for P2P.**

Private by design. Community powered. Built for P2P.

Welcome to the AntTor wiki — the technical home of the project. This is where all the moving parts live: the architecture, the protocols, the threat model, and the design decisions behind AntTor.

> **New here?** The [README](https://github.com/CrossbowCraft13/AntTor) is the short version. This wiki is where the detail lives.

---

## 🧠 Orientation

AntTor is an open-source, community-operated privacy network for fast, decentralized, high-bandwidth peer-to-peer communication. It combines two cooperating networks:

1. 🛡️ **Routing network** — multi-hop circuits that keep traffic private (`Entry → Relay → Relay → Exit → Destination`)
2. ⚡ **Cache network** — distributed, independently verifiable chunks that keep traffic fast

The routing layer answers *"how does this communication travel privately?"* The cache layer answers *"how does this communication travel efficiently?"* Together they form the foundation of AntTor.

---

## 🧭 Wiki Contents

| Page | What it covers |
| --- | --- |
| [📡 How Data Moves Through AntTor](Data-Flow) | The full path of a packet — circuits, chunks, and how the two networks cooperate |
| [🔐 Encryption & the Retrieval Shield](Encryption) | Layered encryption, encrypted cache chunks, and compromise resistance |
| [🗄️ Distributed Caching Architecture](Cache-System) | Chunking, replication, cold/warm/hot caching, and ephemerality |
| [🛡️ Exit Nodes & the Retrieval Shield](Exit-Nodes) | The most exposed role in the network, and how AntTor makes exits safer |
| [🛡️ Node Auditing, Reputation & Exit Verification](Audit-System) | How the network monitors itself without a central authority |
| [🧅 Running AntTor Alongside Tor](AntTor-with-Tor) | Coexistence mode for operators who already run a Tor relay |
| [📱 Platforms & Devices](Platforms-and-Devices) | AntTor installs on anything — phones, laptops, routers, NAS, and servers |
| [❓ FAQ](FAQ) | Quick answers to the most common questions |

---

## 🗺️ Planned Pages

These topics are on the roadmap and will land here as they're written:

- 🔐 **Threat Model** — what AntTor protects against, what's conditional, and what it can't
- 🧅 **Layered Routing & Circuit Construction** — how circuits are built and adapt to network conditions
- 🧩 **Node Roles** — client, relay, cache, exit, and bridge
- 🧬 **Distributed Data Layer** — chunking, content addressing, and Merkle verification
- 📺 **Streaming & Failure Recovery**
- 🚀 **Quick Start & Installation** — getting AntTor running on any device
- 🖥️ **Node Operator Guide** — running relays, caches, and exits responsibly
- 📊 **Performance & Benchmarks** — measuring the privacy/performance tradeoffs
- 🛠️ **Development Roadmap**

---

## 🤝 Contributing

AntTor is community infrastructure. Want to correct a page, expand a section, or add a new one? Open an [issue](https://github.com/CrossbowCraft13/AntTor/issues) to propose it.

---

*This wiki is a living document. Pages reflect the intended design and may change as the project evolves.*
