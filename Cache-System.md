<html>
<body>
<!--StartFragment--><html><head></head><body><h2>🗄️ Distributed Caching Architecture</h2><p>One of AntTor's biggest architectural differences from traditional Tor is its <strong>distributed caching layer</strong>.</p><p>If you're coming from Tor, it is important to understand that AntTor caching nodes are <strong>not ordinary relays, exits, or permanent parts of a circuit</strong>. They operate as a separate layer alongside the routing network and can be contacted through that network when cached data can satisfy a request.</p><h3>🧅 Two Complementary Layers</h3><p>AntTor separates <strong>privacy routing</strong> from <strong>content caching</strong>.</p><p>The normal routing network is responsible for moving encrypted traffic through independent nodes:</p><pre><code class="language-text">User
  │
  ▼
Entry
  │
  ▼
Relay
  │
  ▼
Relay
  │
  ▼
Exit
  │
  ▼
Internet
</code></pre><p>The caching network exists outside of this normal topology:</p><pre><code class="language-text">                 ┌──────────────────────────────┐
                 │      AntTor Routing Layer    │
                 │                              │
User ───────────►│ Entry → Relay → Relay → Exit │
                 │                              │
                 └──────────────┬───────────────┘
                                │
                         cache interaction
                                │
                                ▼
                 ┌──────────────────────────────┐
                 │       AntTor Cache Layer     │
                 │                              │
                 │  Dynamic encrypted chunks   │
                 │  Demand-driven replicas      │
                 │  Temporary storage           │
                 └──────────────────────────────┘
</code></pre><p>A caching node therefore does <strong>not</strong> become part of the standard Entry → Relay → Relay → Exit structure simply because it is storing data.</p><p>It is another network resource that the routing system can reach when appropriate.</p><h3>🗄️ What a Caching Node Actually Does</h3><p>A caching node temporarily stores encrypted pieces of data that are being requested by the network.</p><p>It does not maintain a permanent copy of everything that passes through it.</p><p>Instead, its contents continuously fluctuate according to demand.</p><pre><code class="language-text">                Request
                   │
                   ▼
             Is data cached?
              /          \
            YES            NO
             │              │
             ▼              ▼
       Retrieve cache    Normal retrieval
             │              │
             │              ▼
             │          Origin / Exit
             │              │
             │              ▼
             │        Cache useful chunks
             │              │
             └──────┬───────┘
                    ▼
             Return through
             AntTor routing
                    │
                    ▼
                  User
</code></pre><p>When something is requested frequently, caching nodes can retain the relevant encrypted chunks for longer.</p><p>When demand decreases, those chunks can expire or be evicted to make room for data that is currently more useful.</p><p>This makes the cache <strong>self-adjusting</strong> rather than static.</p><h3>🔄 Cold → Warm → Hot Data</h3><p>AntTor's cache can naturally develop different levels of demand.</p><p><strong>Cold data</strong> has little or no existing cache presence. A first request may need to retrieve the data from its origin through the normal routing and exit infrastructure.</p><p><strong>Warm data</strong> has begun accumulating cache replicas because multiple requests are occurring.</p><p><strong>Hot data</strong> is being requested frequently enough that multiple caching nodes may retain portions of it, allowing subsequent users to retrieve those chunks without repeatedly reaching the original source.</p><pre><code class="language-text">FIRST REQUEST
     │
     ▼
Origin → Exit → Routing Network → User
              │
              └──► Cache useful encrypted chunks

                     ↓

SUBSEQUENT REQUESTS
     │
     ▼
Routing Network → Available Cache
     │
     ▼
Cached chunks → User

                     ↓

DEMAND DROPS
     │
     ▼
Cache entries expire / are evicted
</code></pre><p>This means AntTor's cache is not a traditional static CDN.</p><p>It is a <strong>distributed, demand-driven cache that continuously changes according to what the network actually needs</strong>.</p><h3>🌐 The Exit Node Has a Different Job</h3><p>The distinction between a cache node and an exit node is especially important.</p><p>An <strong>exit node is the boundary between AntTor and the outside Internet</strong>. When data must be retrieved from an external destination, the request can ultimately leave the AntTor network through an exit.</p><p>A <strong>cache node does not replace the exit</strong>.</p><p>Instead, the cache can reduce how often the exit and the external destination need to be contacted.</p><p>For example:</p><pre><code class="language-text">                COLD REQUEST

User
 │
 ▼
Entry → Relay → Exit → Internet Origin
                         │
                         ▼
                    Data retrieved
                         │
                         ├──► User
                         │
                         └──► Cache layer
</code></pre><p>Once useful encrypted chunks have been cached:</p><pre><code class="language-text">                WARM REQUEST

User
 │
 ▼
Entry → Relay ─────────────► Cache
 │                            │
 │                            ▼
 │                       Cached chunks
 │
 └───────────────► Exit only when needed
                         │
                         ▼
                    Internet Origin
</code></pre><p>The cache therefore <strong>supplements the exit infrastructure rather than competing with it</strong>.</p><p>The first retrieval may require the outside Internet.</p><p>Later retrievals may be satisfied by cached data without requiring the same origin request again.</p><h3>🔐 Cached Data Remains Protected</h3><p>Caching does not mean that cache nodes become trusted storage servers containing readable copies of user traffic.</p><p>AntTor's cached data is stored as <strong>encrypted chunks</strong>, following the network's encryption-envelope model.</p><p>A cache node can therefore retain useful data without necessarily being able to interpret the complete underlying content.</p><p>Cached chunks are also independent rather than representing one giant permanent file.</p><p>This allows AntTor to distribute and retrieve pieces of frequently requested data while keeping the cache layer separate from the user's identity and routing path.</p><h3>⚡ Why This Is Different From Tor</h3><p>Traditional Tor is fundamentally a <strong>privacy-preserving relay network</strong>.</p><p>Its nodes primarily forward traffic through circuits.</p><p>AntTor retains that fundamental privacy-routing concept but adds another mechanism:</p>
Component | Responsibility
-- | --
Entry | Introduces traffic into the AntTor routing network
Relay | Forwards traffic through the privacy network
Exit | Provides controlled connectivity to the outside Internet
Cache Node | Temporarily stores useful encrypted data
Cache Layer | Dynamically distributes and expires cached data

<p>The important distinction is:</p><blockquote><p><strong>Relays move traffic. Exits connect the network to the outside world. Caches retain useful encrypted data.</strong></p></blockquote><p>These responsibilities are intentionally separated.</p><h3>🐜 A Network That Learns What Is Useful</h3><p>AntTor's caching architecture is designed to behave more like a distributed colony than a static storage system.</p><p>No single cache node needs to know everything.</p><p>No cache needs to permanently retain everything.</p><p>Instead, nodes independently respond to demand, storing portions of data when those portions are useful and releasing them when they are no longer needed.</p><p>As requests change, the cache changes with them.</p><pre><code class="language-text">             Network Demand
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
      Cache A    Cache B    Cache C
        │          │          │
        ▼          ▼          ▼
     Hot data   Warm data   Cold data
        │          │          │
        └──────────┼──────────┘
                   ▼
             Demand changes
                   │
                   ▼
          Cache contents change
</code></pre><p>This creates a <strong>continuously fluctuating distributed cache</strong> whose contents are determined by actual network demand rather than a predetermined dataset.</p><p>The result is a network where privacy routing and content distribution can work together:</p><p><strong>the routing layer protects how traffic moves, the exit layer provides outside connectivity when necessary, and the caching layer reduces unnecessary retrieval by keeping useful encrypted data close to where demand exists.</strong></p></body></html><!--EndFragment-->
</body>
</html>