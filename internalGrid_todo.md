# internalGrid — Project Plan

> Screeps-aesthetic, language-agnostic programmable game.
> Rust backend · API-first · Multithreaded · Terraform + Ansible infra · No Docker.

---

## Vision

A real-time, tick-based game where players write code in **any language** to control
entities that roam a grid, gather resources, and compete or coexist. The visual style
is deliberately lifted from Screeps: dark terminals, monospace fonts, color-coded
entities, and a HUD that feels like a command-line overlay.

Performance target: Factorio-class throughput (millions of entities, multithreaded
simulation, deterministic tick rate), scalable horizontally across bare-metal nodes
from day one.

---

## Art Style Reference (Screeps DNA)

- Background: `#0d0d0d` — near-black
- Font: monospace throughout (Courier New / JetBrains Mono fallback)
- Grid cells: subtle `#1a1a1a` alternating, thin `#2a2a2a` grid lines
- **Plant matter:** `#00ff41` (matrix green) — Screeps energy color
- **Meat / critters:** `#ff2222` (hostile red)
- Player entity: `#ffcc00` (amber) — classic terminal cursor color
- HUD panels: semi-transparent dark overlays, `1px` solid `#333` borders
- Animations: `0` — no motion blur, hard pixel steps only (fits the grid)
- UI copy: ALL CAPS labels, minimal punctuation, dense information density

---

## Resource Types (PoC)

| ID | Name | Color | Behavior |
|----|------|-------|----------|
| `PLT` | Plant Matter | `#00ff41` | Stationary, spawns on empty tiles, regenerates over ticks |
| `MEA` | Meat | `#ff2222` | Dropped by critters on death; critters roam & flee |

---

## Milestone 0 — Repository & Workspace Bootstrap

- [ ] Create GitHub repo `internalGrid`
- [ ] Initialize Rust workspace (`Cargo.toml` with `[workspace]`)
- [ ] Crate layout:
  - `crates/engine` — core simulation (ECS, tick loop, world)
  - `crates/api` — HTTP + WebSocket server
  - `crates/protocol` — shared types, serialization (serde)
  - `crates/infra` — Terraform modules (HCL, not Rust)
  - `ansible/` — Ansible roles & playbooks
  - `client/` — web frontend (vanilla JS + Canvas, no framework)
- [ ] `.gitignore`, `rustfmt.toml`, `clippy.toml`
- [ ] `CLAUDE.md` — project context for AI-assisted sessions
- [ ] CI skeleton: GitHub Actions — `cargo check`, `cargo test`, `cargo clippy`

---

## Milestone 1 — Core Engine (PoC Simulation)

### World

- [ ] Fixed-size grid (`WorldMap`) — configurable width × height at startup
- [ ] `Tile` struct: terrain type, resource presence, occupant slot
- [ ] Chunked storage: world split into `N×N` chunks for parallel processing
- [ ] Deterministic world-gen seed (LCG or PCG, seeded per game instance)

### ECS

- [ ] Choose ECS crate: **`hecs`** (lightweight, no macros, fast) — evaluate vs `legion`
- [ ] Components: `Position`, `Health`, `Inventory`, `Faction`, `Script` (webhook URL)
- [ ] Systems run in parallel via `rayon` thread pool, chunk-partitioned
- [ ] System execution order locked each tick (no ordering surprises)

### Entities

- [ ] **Player Entity** (`@` symbol on client)
  - [ ] Move action: N/S/E/W — one tile per tick
  - [ ] Harvest action: collect PLT from adjacent tile
  - [ ] Attack action: deal damage to critter on adjacent tile
  - [ ] Collect action: pick up MEA from tile after critter death
  - [ ] Inventory: carries up to configurable stack of each resource
- [ ] **Critter** (NPC, `r` symbol)
  - [ ] Simple AI: random walk, flee when health < 50%
  - [ ] Drops MEA on death (quantity based on critter size)
  - [ ] Spawns at tick intervals in designated zones
- [ ] **Plant Spawn** (static, `*` symbol)
  - [ ] Ticks to maturity, harvested in one action
  - [ ] Respawns after N ticks

### Tick Engine

- [ ] Fixed tick rate: **500ms** per tick (configurable, target ≥ 20 ticks/s at scale)
- [ ] Tick phases (in order, parallelized where safe):
  1. **Input collection** — fetch all queued player commands for this tick
  2. **Script dispatch** — fire webhook calls out to player bots (async, timeout 200ms)
  3. **Command validation** — bounds check, action legality
  4. **System execution** — movement, combat, harvest, spawn, regeneration
  5. **State snapshot** — diff since last tick serialized to broadcast queue
  6. **Persistence flush** — dirty chunks written to DB (async, non-blocking)
- [ ] Panic isolation: each player's command processing wrapped; one bad script cannot crash tick
- [ ] Tick wall-clock stats logged: total ms, phase breakdown, entity count

---

## Milestone 2 — API Layer

### Transport

- [ ] HTTP server: **`axum`** (tokio native, tower middleware, excellent ergonomics)
- [ ] WebSocket: axum's built-in WS upgrade — one connection per client
- [ ] TLS: terminate at load balancer (nginx/haproxy on the node), not in Rust binary

### REST Endpoints

```
POST   /v1/auth/register          — username + password, returns JWT
POST   /v1/auth/login             — returns JWT
GET    /v1/world/state            — full snapshot (paginated by chunk)
GET    /v1/world/tile/{x}/{y}     — single tile state
GET    /v1/entity/{id}            — entity state
POST   /v1/entity/{id}/webhook    — register player bot URL
DELETE /v1/entity/{id}/webhook    — unregister
GET    /v1/player/me              — player stats, inventory, score
GET    /v1/admin/tick             — current tick number, timing stats (auth: admin)
GET    /v1/admin/nodes            — registered game nodes, health (auth: admin)
GET    /v1/metrics                — Prometheus-format text (no auth, firewalled)
```

### WebSocket Protocol

```jsonc
// Server → Client (each tick)
{
  "type": "tick_update",
  "tick": 4201,
  "changes": [
    { "x": 3, "y": 7, "entity": "PLT", "op": "spawn" },
    { "x": 4, "y": 7, "entity": "@", "id": "eid-001", "op": "move" }
  ]
}

// Client → Server (command queue, processed next tick)
{
  "type": "command",
  "action": "move",
  "direction": "N"
}
```

### Player Bot Webhook Protocol

Each tick the server POSTs to the player's registered URL:

```jsonc
// POST https://player-bot.example.com/tick
{
  "tick": 4201,
  "entity": { "id": "eid-001", "x": 4, "y": 7, "health": 100, "inventory": {} },
  "visible": [ /* tiles in vision radius */ ],
  "cooldowns": {}
}

// Expected response (within 200ms)
{
  "action": "harvest",
  "target": { "x": 4, "y": 6 }
}
```

- [ ] Webhook call is fire-and-forget per tick; late responses queued for next tick
- [ ] Bot URL stored per entity in DB, validated on registration (HTTP reachability check)
- [ ] Rate-limit webhook failures: 5 consecutive timeouts → bot marked inactive

### Authentication

- [ ] JWT (HS256), 24h expiry, refresh token
- [ ] Passwords: Argon2id via `argon2` crate
- [ ] Admin role separate from player role
- [ ] Rate limiting: `tower_governor` — 60 req/min per IP on auth endpoints

---

## Milestone 3 — Frontend (Screeps Aesthetic)

- [ ] Single HTML file entry point, no build step for PoC (vanilla JS)
- [ ] Canvas 2D renderer
  - [ ] Grid drawn with `strokeRect` calls, chunk-culled to viewport
  - [ ] Entity symbols rendered as monospace glyphs on canvas (fillText)
  - [ ] Color map matches art style table above
  - [ ] Viewport pan (drag) + zoom (scroll wheel), integer scale only
- [ ] HUD overlay (HTML over canvas, absolute positioned)
  - [ ] Top-left: TICK counter, server node ID
  - [ ] Top-right: Entity health bar (ASCII: `[██████░░░░]`), inventory counts
  - [ ] Bottom: scrolling event log (last 10 tick events for this entity)
  - [ ] Console panel (right sidebar): player can type manual commands for testing
- [ ] WebSocket client: reconnect with exponential backoff
- [ ] No framework, no bundler — just `<script type="module">` and native fetch
- [ ] Mobile: not in scope for PoC

---

## Milestone 4 — Persistence Layer

- [ ] Database: **PostgreSQL** (via `sqlx`, async, compile-time query verification)
- [ ] Schema:
  - `players` — id, username, password_hash, created_at
  - `entities` — id, player_id, x, y, health, inventory_json, webhook_url
  - `world_chunks` — chunk_x, chunk_y, tile_data (bytea, compressed)
  - `tick_log` — tick_number, duration_ms, entity_count (rolling 1000-tick window)
- [ ] Write strategy: dirty-flag on chunks, async flush every 5 ticks
- [ ] On startup: load all chunks from DB into memory (`Arc<RwLock<WorldMap>>`)
- [ ] Backup: `pg_dump` via Ansible cron, off-node storage

---

## Milestone 5 — Multi-Node Scalability

### Architecture

```
                    ┌─────────────────┐
  Players ──────▶   │   Load Balancer  │  (nginx, L7, sticky sessions)
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
         ┌────────┐    ┌────────┐    ┌────────┐
         │ Node A │    │ Node B │    │ Node C │
         │Sector 0│    │Sector 1│    │Sector 2│
         └────┬───┘    └────┬───┘    └────┬───┘
              └──────┬───────┘            │
                     ▼                    │
              ┌─────────────┐             │
              │  NATS JetS. │◀────────────┘
              │ (inter-node)│
              └──────┬──────┘
                     ▼
              ┌─────────────┐
              │  PostgreSQL  │
              │  (shared DB) │
              └─────────────┘
```

- [ ] Each node owns a set of world sectors (configurable at startup via env)
- [ ] **NATS JetStream** for inter-node messaging:
  - Entity handoff when crossing sector boundaries
  - Global event broadcast (chat, announcements)
  - Tick synchronization signal (coordinator node publishes tick heartbeat)
- [ ] Coordinator node: elected via simple NATS leader election (no Raft needed for PoC)
- [ ] Node registry: each node registers itself in `nodes` table on startup, heartbeat every 5s

### Terraform (Infrastructure)

- [ ] Provider: **Hetzner Cloud** (cost-efficient, API-rich) — swappable
- [ ] Modules:
  - `modules/game-node` — VM (CX41: 8 vCPU, 16GB RAM), firewall, SSH key
  - `modules/db-node` — VM (CX31) + attached volume for Postgres data
  - `modules/nats-node` — VM (CX21) for NATS cluster (3-node for HA)
  - `modules/lb` — Hetzner Load Balancer, health checks, SSL offload
  - `modules/network` — private VPC, firewall rules (game nodes → DB on private only)
- [ ] `environments/dev/` — single game node, single DB, no HA
- [ ] `environments/prod/` — N game nodes (variable), DB with replica, NATS cluster
- [ ] State: Terraform Cloud or S3-compatible (Hetzner Object Storage)

### Ansible

- [ ] Roles:
  - `common` — hostname, timezone, unattended-upgrades, fail2ban, sysctl tuning
  - `postgres` — install, configure `pg_hba.conf`, create DB + user, backup cron
  - `nats` — install NATS server binary, systemd unit, cluster config
  - `game-node` — deploy `internalGrid` binary, systemd unit, env file, log rotation
  - `nginx` — install, configure reverse proxy + TLS (Let's Encrypt via certbot)
- [ ] Playbooks:
  - `site.yml` — full environment setup
  - `deploy.yml` — rolling deploy of new game binary (zero-downtime via systemd)
  - `scale-out.yml` — add new game node, register in DB, update LB
  - `scale-in.yml` — drain sector, migrate entities, deregister node
- [ ] Secrets: Ansible Vault for DB passwords, JWT secret, API keys
- [ ] Inventory: dynamic inventory from Terraform output (JSON)

---

## Milestone 6 — Monitoring (Design Ready, Implement Later)

> Instrumented from day one; dashboard and alerting in a future milestone.

### Data Strategy

- [ ] All game nodes expose `GET /v1/metrics` in **Prometheus text format**
- [ ] Metrics are **firewall-restricted** (private network only)
- [ ] Central Prometheus scrapes all nodes via private IPs (discovered from DB node registry)

### Per-Node Metrics (game-specific, all labeled with `node_id`, `sector`)

```
ig_tick_duration_ms{node_id, phase}     — histogram, per tick phase
ig_entity_count{node_id, type}          — gauge
ig_resource_count{node_id, type}        — gauge (PLT / MEA on ground)
ig_active_players{node_id}              — gauge
ig_webhook_latency_ms{node_id}          — histogram
ig_webhook_timeout_total{node_id}       — counter
ig_commands_per_tick{node_id}           — histogram
ig_nats_messages_in{node_id}            — counter
ig_nats_messages_out{node_id}           — counter
ig_chunk_dirty_writes{node_id}          — counter
```

### Standard Infrastructure Metrics (via node_exporter)

- [ ] CPU, memory, disk I/O, network — collected by Prometheus `node_exporter`
- [ ] Postgres metrics via `postgres_exporter`

### Future: Grafana dashboards

- World heatmap (entity density per sector)
- Tick timing breakdown
- Player activity over time
- Node health summary

---

## Milestone 7 — Polish & PoC Hardening

- [ ] Graceful shutdown: drain in-flight tick, flush DB, deregister from NATS
- [ ] Config: all tunables via env vars (no config files in binary) — 12-factor
- [ ] Structured logging: `tracing` crate, JSON output, log level via `RUST_LOG`
- [ ] Binary size: `cargo build --release` with LTO, strip debug symbols
- [ ] Load test: `k6` script simulating 100 concurrent bots, target ≥ 500 entities at 500ms tick
- [ ] README: quickstart, API reference, art style guide, bot example (Python + curl)

---

## Non-Goals for PoC

- Authentication federation (OAuth, SSO)
- In-game economy / trading
- Persistent progression / seasons
- Mobile client
- Voice/chat system
- Anti-cheat (bot detection)
- Docker / Kubernetes

---

## Tech Stack Summary

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Simulation | Rust + `hecs` ECS + `rayon` | Zero-cost parallelism, deterministic |
| HTTP/WS | `axum` + `tokio` | Async, tower-native, production-ready |
| Serialization | `serde` + `serde_json` | Universal, fast |
| DB | PostgreSQL + `sqlx` | ACID, compile-time queries, proven |
| Messaging | NATS JetStream | Lightweight, fast, no ZooKeeper |
| Auth | JWT + Argon2id | Standard, secure |
| Infra | Terraform (HCL) | Declarative, provider-agnostic |
| Config Mgmt | Ansible | Agentless, YAML, widely understood |
| Metrics | Prometheus text format | Universal compatibility |
| Frontend | Vanilla JS + Canvas | No build step, no framework churn |

---

## Open Questions (Decide Before Milestone 2)

1. **Sector size**: How large is one sector (tiles)? Affects chunk sizing and node memory.
2. **Vision radius**: How many tiles can a player entity see per tick? Affects diff payload size.
3. **Critter AI budget**: Max ms per tick reserved for NPC pathfinding?
4. **Bot timeout policy**: Hard kill at 200ms or grace period with stale-command replay?
5. **World persistence granularity**: Per-chunk or per-tile? Per-chunk is faster but coarser.
6. **Public or private game instances**: Single shared world or isolated rooms (like Screeps private servers)?
