# ❓ Frequently Asked Questions

Quick answers to the questions people ask most. For the deep dives, follow the links or browse the [wiki home page](Home).

---

## What is AntTor?

AntTor is an open-source, community-operated privacy network designed for fast, decentralized, high-bandwidth peer-to-peer communication. It combines two cooperating networks: a **routing network** that keeps traffic private and a **cache network** that keeps it fast. See [How Data Moves Through AntTor](Data-Flow) for the full picture.

## Is AntTor the same as Tor?

No. AntTor is *inspired by* Tor's architecture and philosophy, but it's a separate project with a different focus: high-bandwidth P2P communication rather than general-purpose anonymous browsing. The two are designed to complement each other — you can even run both on the same machine without interference (see [Running AntTor Alongside Tor](AntTor-with-Tor)).

## Is AntTor a VPN?

Not in the traditional sense. A VPN routes your traffic through a centralized provider you have to trust. AntTor is decentralized — no single operator carries the network, and traffic travels through multiple independent nodes that each see only part of the picture. It installs onto the system and routes all traffic through it, so technically.

## Do I need to contribute to use AntTor?

No. Anyone can use AntTor as a client without contributing infrastructure. Contribution is entirely voluntary — relays, cache nodes, and exit nodes are run by community members who choose to give bandwidth, storage, or uptime.

## Is AntTor free?

Yes. The core network is intended to remain free to use — no premium privacy tiers, no paid anonymity, no bandwidth paywalls. AntTor is community infrastructure.

## Is AntTor anonymous?

AntTor is designed for *privacy*, not absolute anonymity. It will never claim to provide magical or complete anonymity — traffic correlation, compromised nodes (although few), endpoint behavior, and user mistakes can still exist. However, the project aims to hit 99% privacy with every release. The project's threat model will explicitly document what AntTor protects against, what protection is conditional, and what it cannot protect against.

## What can I use AntTor for?

P2P file transfer, decentralized applications, open-source software distribution, distributed storage, public datasets, authorized P2P media, and streaming. AntTor is designed to be protocol-agnostic — not permanently tied to any single application.

## What devices can run AntTor?

Almost any device: phones and tablets (Android/iOS), desktops and laptops (Windows/macOS/Linux), smart TVs, routers, NAS devices, Raspberry Pi, and servers. See [Platforms & Devices](Platforms-and-Devices).

## Do I need technical knowledge to use AntTor?

No. The goal is that installing and using AntTor feels like installing a normal application: **install, connect, use your P2P application.** Advanced users can inspect the network — ordinary users never have to.

## Is AntTor production-ready?

Not yet. AntTor is in the early research and specification phases — threat model, protocol design, and node architecture — and is being built incrementally. Nothing is production-ready until the underlying network demonstrates strong security, reliability, privacy, and performance.

## Is running an exit node legal?

Exit nodes connect AntTor to the public Internet and are a particularly sensitive role. Operators should opt in explicitly and understand the legal and operational implications in their jurisdiction. AntTor is designed to reduce what any individual exit knows and to spread retrieval across multiple nodes (see [Exit Nodes & the Retrieval Shield](Exit-Nodes)).

## Will AntTor work with Stremio?

Streaming integration with applications like Stremio is a long-term goal, but it's intentionally a later milestone — the network must prove itself first.

## How can I help?

Several ways:

- 🖥️ Run a relay or cache node
- 💾 Contribute bandwidth or storage
- 🔐 Review the design — threat model, protocol spec, architecture
- 🐛 Report issues and edge cases
- 📝 Help write documentation

Open an [issue](https://github.com/CrossbowCraft13/AntTor/issues) to get involved.

---

*This page reflects the intended design and may change as the project evolves.*
