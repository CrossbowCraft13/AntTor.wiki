<html>
<body>
<!--StartFragment--><html><head></head><body><h2>🧅 Running AntTor Alongside an Existing Tor Relay</h2><p>Already operating a Tor relay? You can contribute to AntTor <strong>without replacing, modifying, or interfering with your existing Tor node.</strong></p><p>AntTor is designed to coexist with normal Tor infrastructure on the same physical machine. The two networks remain logically separate while sharing available hardware and bandwidth.</p><h3>How It Works</h3><p>When AntTor detects an existing Tor relay, it automatically enables <strong>Tor Coexistence Mode</strong>.</p><pre><code class="language-text">                    YOUR SERVER
                        │
                 ┌──────┴──────┐
                 │ Resource    │
                 │ Controller  │
                 └──────┬──────┘
                        │
              ┌─────────┴─────────┐
              │                   │
          TOR RELAY            ANTTOR NODE
              │                   │
        Protected capacity    Opportunistic
                              capacity
              │                   │
              └─────────┬─────────┘
                        │
                     Internet
</code></pre><p>Your Tor relay continues operating normally. AntTor runs as an independent service with its own identity, connections, storage, and network resources.</p><p><strong>AntTor never needs to inspect, modify, or route Tor traffic.</strong></p><h3>🛡️ Tor Gets Priority</h3><p>The most important rule of coexistence is simple:</p><blockquote><p><strong>AntTor must never degrade the Tor relay it is sharing a machine with.</strong></p></blockquote><p>AntTor therefore uses a combination of configured limits and dynamic resource management.</p><p>For example, a server with a 1 Gbps connection could operate like this:</p><pre><code class="language-text">1 Gbps available
│
├── Tor protected capacity
│      └── 400 Mbps
│
├── AntTor opportunistic capacity
│      └── Up to 500 Mbps
│
└── System reserve
       └── 100 Mbps
</code></pre><p>The numbers are configurable. AntTor does not permanently consume its entire allocation.</p><p>If Tor becomes busy, AntTor automatically backs off:</p><pre><code class="language-text">Tor demand increases
        ↓
AntTor reduces bandwidth
        ↓
Tor receives its protected capacity
        ↓
AntTor resumes when capacity becomes available
</code></pre><p>When the Tor relay is quiet, AntTor can make use of otherwise unused capacity.</p><p>This means adding AntTor does <strong>not</strong> require an operator to sacrifice their existing Tor bandwidth allocation.</p><h3>⚡ Easy Installation</h3><p>For an existing Tor operator, setup should be intentionally simple:</p><pre><code class="language-text">$ anttor install

✓ Existing Tor relay detected
✓ Tor configuration preserved
✓ Hardware resources detected
✓ Network capacity detected

AntTor Coexistence Mode
────────────────────────────────
Tor priority:        ENABLED
Dynamic balancing:   ENABLED
System protection:   ENABLED

AntTor will use available capacity
without interfering with your Tor relay.

[ Enable AntTor ]
</code></pre><p>AntTor creates its own service and configuration rather than modifying the Tor installation.</p><p>The operator can then adjust the AntTor policy at any time:</p><pre><code class="language-text">AntTor Host Policy

Tor Protection       [ ON ]
Dynamic Balancing    [ ON ]
CPU Protection       [ ON ]
Memory Protection    [ ON ]

AntTor Maximum       [ 200 Mbps ]
System Reserve       [ 10% ]

Mode                 [ Strict Tor Priority ]
</code></pre><h3>🔒 Two Networks, One Machine</h3><p>Running both does <strong>not</strong> turn the Tor relay into an AntTor node or the AntTor node into a Tor relay.</p><p>They remain separate:</p>
  | Tor Relay | AntTor Node
-- | -- | --
Network | Tor | AntTor
Identity | Tor identity | AntTor identity
Traffic | Tor traffic | AntTor traffic
Storage | Tor-managed | AntTor-managed
Resource policy | Existing Tor configuration | AntTor coexistence controller
Can inspect the other network's traffic? | No | No
Can share the same hardware? | Yes | Yes

<p>This separation is intentional. An existing Tor installation should continue functioning exactly as it did before AntTor was installed.</p><h3>🧩 No Special Hardware Required</h3><p>AntTor Coexistence Mode is designed for ordinary Tor operators.</p><p>A dedicated server is not required.</p><p>A separate internet connection is not required.</p><p>A second physical machine is not required.</p><p>If your existing Tor relay has spare CPU, memory, storage, bandwidth, or connection capacity, AntTor can make use of those resources while respecting the limits you configure.</p><h3>🤝 Help Two Networks With One Server</h3><p>For existing Tor operators, AntTor provides a simple way to contribute additional infrastructure without abandoning the network they already support.</p><p><strong>Keep your Tor relay. Add AntTor beside it. Let the resource controller handle the rest.</strong></p><p>The goal is not to make Tor operators choose between networks.</p><p>The goal is to make the same hardware useful to <strong>both</strong>.</p></body></html><!--EndFragment-->
</body>
</html>