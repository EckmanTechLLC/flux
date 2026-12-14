# Flux Context for Claude

**Last Updated:** 2026-12-14
**Status:** Active — ADR-012 (connector reliability) in progress

---

## Quick Reference

**Project:** Flux - Persistent, shared, event-sourced world state engine
**Architecture:** Event ingestion → NATS (internal) → State Engine → WebSocket API
**Key Docs:**
- `/FLUX-DESIGN.md` - Complete vision and design principles
- `/docs/workflow/multi-session-workflow.md` - Development workflow
- Reference: `/projects/flux-reactor/` - SCADA implementation with similar patterns

---

## User Preferences (Apply Always)

- **Never be verbose** - clear, concise responses
- **Small, incremental changes** - don't build everything at once
- **Ask before expanding scope** - stay within defined task
- **Document as you go** - ADRs for decisions, session notes for progress
- **Show, don't just talk about it**
- **Always check the codebase** - read files, never rely on memory
- **Research before suggesting** - check docs/libraries, don't guess
- **Plan before implementing** - get approval on approach first

---

## Current Status

**2026-09-09 — Reliability work active. See `.odin/memory.md` for the full session log.**

Flux is a **free** service — no paying customers. `pure-jade` / `pure-ash` are friends'
namespaces, gratis. The site is moving from namespace *purchase* to *contact for a namespace*.
**The public API must stay public and read-only.**

Live: ~57.6k entities, 36 namespaces, ~10 eps. Fixed 2026-09-09: flux-spaceweather (dead 71
days, SWPC endpoint retired) and flux-earthquakes (8,534 stale entities tombstoned, 30d policy).
Blocked: flux-airquality (OpenAQ key suspended); ~21.7 GB disk cleanup awaiting user.

### Phase 1: State Engine MVP (COMPLETE ✅ 2026-02-11)
- [x] Git repository initialized
- [x] Previous work archived (branch: archive/event-backbone)
- [x] Clean slate for state engine implementation
- [x] ADR-001: State Engine Architecture
- [x] Task 1: Project structure & dependencies
- [x] Task 2: Event model & validation
- [x] Task 3: State engine core
- [x] Task 4: Event ingestion API
- [x] Task 5: WebSocket subscription API
- [x] Task 6: HTTP query API & integration
- [x] Task 7: Python client examples (publish, subscribe, query)
- [x] Task 8: Documentation (state model, architecture, API reference)

### Phase 2: Persistence & Recovery (COMPLETE ✅ 2026-02-13)
- [x] ADR-002: Persistence and Recovery
- [x] Task 1: Snapshot core (serialize, save/load)
- [x] Task 2: Sequence number tracking
- [x] Task 3: Snapshot manager (background loop, cleanup)
- [x] Task 4: Recovery on startup (load snapshot, replay events)
- [x] Task 5: Compression & atomicity (gzip, atomic writes)
- [x] Task 6: Documentation & configuration
- [x] Follow-up: Integrate SnapshotManager into main.rs (2026-02-13)

### Phase 3: Multi-tenancy & Authentication (COMPLETE ✅ 2026-02-13)
- [x] ADR-003: Multi-tenancy and Authentication
- [x] Task 1: Namespace model & registry
- [x] Task 2: Token generation & extraction
- [x] Task 3: Entity ID parsing (namespace/entity)
- [x] Task 4: Authorization middleware
- [x] Task 5: Namespace registration API
- [x] Task 6: Entity query filtering & discovery
- [x] Task 7: Configuration & documentation

### Phase 4A: Real-Time Metrics & Entity Management (COMPLETE ✅ 2026-02-14)
- [x] ADR-004: Real-Time Metrics and Deletion
- [x] Task 1: Metrics tracking core (lock-free counters, sliding window)
- [x] Task 2: Metrics broadcasting (separate channel, background task)
- [x] Task 3: WebSocket metrics integration (protocol, manager updates)
- [x] Task 4: Delete event handling (tombstone detection, entity removal)
- [x] Task 5: DELETE API endpoints (single + batch with filters)
- [x] Task 6: Configuration support (centralized config, TOML loading)
- [x] Task 7: UI updates (real-time metrics, removed fake calculations)
- [x] Task 8: Documentation (ADR, API reference, README)
- [x] Bugfix: WebSocket proxy field name + wildcard subscriptions (2026-02-14)

### Features Intentionally NOT Implemented

These were in early design docs but deemed unnecessary (2026-02-14):

- **Replay from arbitrary point** - Current recovery (snapshot + recent events) sufficient
- **Client SDK libraries** - API simple enough, examples adequate, no user demand
- **Sharding/horizontal scaling** - No scale issues, YAGNI principle
- **Advanced queries** - Would violate domain-agnostic design principle

**Deployment Status:**
- Dev instance: /home/etl/projects/flux (Docker Compose, local)
- Public instance (since 2026-12-14 cutover): **etl-flux-universe, 192.168.50.72 (static)**,
  Proxmox VMID 130 on the R640 host (.19), at /home/etl/flux. Engine containers use Docker
  `restart: unless-stopped` (there is no flux.service on .72). 8 cores / 15 GB / 484 GB, `cpu: host`.
  - FLUX_AUTH_ENABLED=true, FLUX_ADMIN_TOKEN set in .env
  - api.flux-universe.com → Cloudflare tunnel (cloudflared on .72) → localhost:3000
  - All trackers, the genes (observer/learn/knowledge), flux-monitor and the scout feeds
    (`flux-scout@<ns>`, code in /opt/flux-scout/deployed/) run there as systemd units.
  - flux-airquality is installed but DISABLED until a new OpenAQ key arrives.
  - pay.flux-universe.com is retired: removed from tunnel ingress (returns 404); provisioner not
    running, DB kept on .72. Its Cloudflare DNS record still exists (dashboard).
  - Nightly flux-scout uses .17 models (gpt-oss-120b :8004, qwen3.6-coder :8002); .19 llama-server is gone.
  - Tracker + scout source: github.com/EckmanTechLLC/flux-trackers (re-synced from .72 on 2026-12-14).
- Old instance 192.168.50.107 (etl-flux): stood down 2026-12-14. Every unit is disabled and the
  NATS volume and snapshots are intact, so it can be rolled back. Must never run its tunnel or trackers again
  alongside .72 (a shared tunnel splits traffic; a second set of trackers uses the same API keys twice).
- Migration working notes: /home/etl/flux-migration/NOTES.md (on .13).
- Marketing site: flux-universe.com on Render (flux-site repo)
- Legacy etl-bot instance retired

**Public Instance (.107) Live Namespaces:**
- flux-iss: ISS position, details, crew
- flux-weather: 6 cities (new-york, london, tokyo, sydney, dubai, los-angeles)
- flux-crypto: bitcoin, ethereum, solana, bnb, xrp
- flux-stocks: AAPL, TSLA, NVDA, MSFT, SPY (Polygon prev-day OHLCV)

**Connector Auth Fix (2026-02-25):**
- Generic (Bento) and Named (Singer) runners now pass flux_namespace_token as
  Authorization: Bearer to Flux API — required for auth-enabled instances
- GENERIC_CONFIG_DB and NAMED_CONFIG_DB hardcoded to /data/ in docker-compose.yml

**ADR-009: Stripe Provisioner (COMPLETE ✅ 2026-02-26)**
- Private Python/Flask service on .107 at /home/etl/flux-provisioner/ port 3002
- pay.flux-universe.com → Cloudflare tunnel → localhost:3002
- Stripe webhook → provision namespace → SMTP2GO email → SQLite storage
- Word-pair namespace names (e.g. amber-river, swift-pine)
- Admin panel at pay.flux-universe.com/admin (token-gated)
- DELETE /api/namespaces/:name endpoint added to Flux
- See /docs/decisions/009-stripe-provisioner.md for full details

**flux-site (2026-02-26):**
- Astro marketing + docs site at /home/etl/projects/flux-site
- Deployed on Render, custom domain flux-universe.com
- API docs verified against codebase and corrected
- flux-interact OpenClaw skill source added to /skills/flux-interact/

**OpenClaw Skill:**
- Published at https://clawhub.ai/EckmanTechLLC/flux
- Source in /skills/flux-interact/ (SKILL.md, flux.sh, references/api.md)
- Defaults to https://api.flux-universe.com

**Infrastructure Ports (dev docker-compose):**
- NATS client: 4223 (external) / 4222 (internal Docker network)
- NATS monitoring: 8223
- Flux API (HTTP + WebSocket): 3000
- Connector Manager API: 3001 (loopback only — `curl localhost:3001` over SSH; ADR-013)

**VM Ownership (changed 2026-09-09):**
- Claude has SSH + passwordless sudo on .72 (`ssh etl@192.168.50.72`), the live VM, and on .107.
  Root SSH to the Proxmox host .19 also works (`qm` commands).
- .72 cloud-init: any Proxmox config change to VMID 130 makes cloud-init treat the VM as new
  and regenerate the SSH host keys. Network config is pinned (cloud-init network disabled).
- Run docker/systemd commands directly. The old "always tell the user what to run" rule is retired.
- EXCEPTION: destructive commands over SSH (`rm`, `prune`, `truncate`, `volume rm`, `compose down`)
  are blocked by the auto-mode classifier. Hand those to the user rather than working around it.
- Still take a pre-flight snapshot/entity-count baseline before anything that restarts flux.

**Docker Rules:**
- Always use --no-cache for Rust services or changes won't apply.
- After any code change, tell the user to rebuild AND restart — both steps required.
- When in doubt, rebuild everything: `docker compose build --no-cache && docker compose up -d`
- Commands (run from /home/etl/projects/flux):
  - `flux`: `docker compose build --no-cache flux && docker compose up -d flux`
  - `connector-manager`: `docker compose build --no-cache connector-manager && docker compose up -d connector-manager`
  - All: `docker compose build --no-cache && docker compose up -d`
  - `nats`: `docker compose up -d nats` (stock image, no build)

**Docker Gotchas (learned the hard way):**
- `rust:latest` builds against glibc 2.39 — runtime base must be `ubuntu:24.04` (not debian:bookworm-slim)
- Workspace Cargo.toml requires ALL members present in build context — Dockerfiles must COPY all workspace members
- Workspace members do NOT have their own Cargo.lock — only root Cargo.lock exists, do NOT reference connector-manager/Cargo.lock in Dockerfiles
- Binary output goes to workspace `/app/target/release/` NOT to `/app/connector-manager/target/release/`
- Build success does not mean container restarted — always run `docker compose up -d` after build
- Verify new code is running by checking logs for expected startup messages

**Tests:** 142 Flux core + 43 connector-manager + 3 doc tests

**ADR-007 Phase 3A COMPLETE ✅ 2026-02-21 (tested in production)**

### ADR-006: Security Hardening (COMPLETE ✅ 2026-02-20)
- [x] Runtime config + Admin API
- [x] Body size limits
- [x] Rate limiting (token bucket, per-namespace)
- [x] WebSocket auth — REMOVED 2026-02-23 (WS is read-only, must stay open)
- [x] Admin Config UI panel

### Bugfix: NATS durable consumer replay (2026-02-20)
- [x] On restart without snapshot, existing durable consumer was reused at its ack offset, losing pre-restart entities. Fixed by deleting and recreating consumer when no snapshot exists.

### ADR-005: Connector Framework (SUPERSEDED by ADR-007)
- [x] Phase 1: Framework infrastructure
- [x] Phase 2: GitHub connector (validated in production)
- [ ] Phase 3+: Superseded by ADR-007

### ADR-007: Universal Connector Framework (COMPLETE ✅ 2026-02-21)
- [x] Connector-manager refactor: builtin/generic/named runner modules separated (runners/)
- [x] ConnectorType enum added to types.rs
- [x] Phase 3A: Generic (Bento) connector — config storage, runner, API, UI, tested in production
- [x] Phase 3B: Named (Singer) connector — tap catalog, NamedRunner, SQLite config, API, UI
- [x] Phase 3C: Auto-install taps (pip + --break-system-packages), manual sync trigger
- [x] Bugfixes: rate_limit_resources, --properties vs --catalog, stream name sanitization, Bento port 4195, Ubuntu 24.04 pip

---

## What Flux IS

**Flux is a persistent, shared, event-sourced world state engine.**

It ingests immutable events, derives live in-memory state from them, and exposes that evolving world to agents, services, and humans through subscriptions and replay.

**Critical Distinction:** Flux owns state derivation and persistence semantics, not just event forwarding. Consumers receive state updates from Flux, not raw events. Flux maintains the canonical world state.

**Core Characteristics:**
- **Event-sourced** - State is derived from immutable events
- **Persistent** - Events stored, state survives restarts
- **Shared** - Multiple systems observe the same world state
- **Real-time** - Updates propagate immediately to subscribers
- **Replay-capable** - Can reprocess history from any point
- **Domain-agnostic** - Works for any use case without encoding domain semantics
- **State-owning** - Flux derives and maintains state, consumers observe it

---

## What Flux IS NOT

To maintain focus and clarity:
- ❌ Just a message broker (it maintains state, not just routes messages)
- ❌ Just an event log (it derives current state from events)
- ❌ An event forwarder (consumers don't process events themselves, they observe Flux's state)
- ❌ Domain-specific (not for agents, SCADA, or any single use case)
- ❌ A query database (state is derived, not indexed for complex queries)
- ❌ A decision engine (no business logic, workflows, or interpretation)
- ❌ A protocol adapter (doesn't integrate with specific systems)

**Key principle:** Flux owns state semantics. Consumers observe Flux's canonical state, not raw events.

Flux is infrastructure. Applications define semantics.

---

## Key Decisions

**Architecture Pattern (from flux-reactor):**
- Event ingestion → NATS (internal) → State Engine → Subscription APIs
- NATS is internal transport, NOT exposed to consumers
- State engine in Rust (performance, safety, no GC)
- Generic entity/property model (domain-agnostic)
- WebSocket for real-time state updates
- HTTP REST for queries and operations

**Technology Stack:**
- **State Engine:** Rust (DashMap for lock-free reads, Tokio async)
- **Event Transport (Internal):** NATS with JetStream
- **APIs:** Rust with Axum framework
- **Persistence:** Snapshots + event replay
- **Deployment:** Docker Compose (initial), Kubernetes (future)
- **Client Libraries:** Python, JavaScript (future)

**Event Model:**
- Fixed envelope: `eventId`, `stream`, `source`, `timestamp`, `key`, `schema`, `payload`
- UUIDv7 event IDs (time-ordered)
- Opaque payload (domain-agnostic)
- Events stored in NATS (internal only)

**State Model:**
- Generic entities with properties: `Entity { id, properties: Map<string, value>, last_updated }`
- No built-in entity types or schemas
- State derived from events
- Snapshots + event replay for persistence

**Related Projects:**
- `/projects/flux-reactor/` - SCADA-specific implementation with similar state engine patterns
- Flux generalizes flux-reactor's state engine for any domain

**Development Environment:**
- This is a shared dev server with multiple active projects
- Must not disrupt other running services
- Use specific ports, document resource usage
- Easy to start/stop without affecting other projects
- Docker Compose must be non-invasive

---

## What NOT to Do

- Don't implement without explicit plan approval
- Don't guess at solutions - research first (check flux-reactor for patterns)
- Don't use memory - always read files
- Don't add features not requested
- Don't be verbose in responses or documentation
- Don't interpret event payloads (Flux is payload-agnostic)
- Don't add schema validation (out of scope)
- Don't expose NATS to consumers (internal only)
- Don't make Flux domain-specific (keep it generic)

---

## Implementation Session Checklist

**For EVERY code change, follow this checklist:**

### 1. READ FIRST
- [ ] Read CLAUDE.md (this file) to understand context
- [ ] Read relevant ADR(s) for the feature area
- [ ] Read existing code files you'll modify
- [ ] Verify your understanding of current state

### 2. VERIFY ASSUMPTIONS
- [ ] Check if files/functions exist where you expect
- [ ] Verify API endpoints/interfaces match your assumptions
- [ ] Confirm dependencies are available
- [ ] List what you'll change BEFORE making changes

### 3. MAKE CHANGES
- [ ] Make ONE logical change at a time
- [ ] Keep changes small and focused
- [ ] Follow existing code patterns and style
- [ ] Add/update tests for changed behavior
- [ ] Update relevant documentation

### 4. TEST & VERIFY
- [ ] Tests pass, no regressions
- [ ] Document expected test results
- [ ] Provide test commands for user to run

### 5. DOCUMENT
- [ ] Update session notes with what was done
- [ ] Note any issues encountered and how resolved
- [ ] List files created/modified
- [ ] Update CLAUDE.md if status changed

### 6. REPORT
- [ ] Provide concise summary to user
- [ ] Report any blockers or questions
- [ ] Confirm scope was not exceeded
- [ ] List next steps if applicable

**If you skip any step, you're doing it wrong.**

---

## Session Start Protocol

1. **User provides task**: Specific, bounded scope
2. **You confirm**: Restate task, list files you'll touch, ask for approval
3. **You work**: Follow checklist above
4. **You report**: Summary + session notes location
5. **Foundation verifies**: Reads files, confirms correctness
6. **Next task**: Foundation provides prompt for next session

---

## Phase 1 Scope (State Engine MVP)

**Goal:** Working state engine that derives and exposes state from events

**Core Deliverables:**
1. **State Engine Core** (Rust)
   - In-memory state storage (DashMap, entity/property model)
   - Event ingestion (validate, generate UUIDv7, persist to NATS)
   - State derivation (read events from NATS, apply to state)
   - State change broadcasting

2. **Subscription API** (Rust/Axum)
   - WebSocket API for real-time state updates
   - Subscribe to entities/properties
   - Receive state change events (not raw events)
   - HTTP REST for queries (get entity, get all entities)

3. **Infrastructure**
   - Docker Compose (Flux + NATS, non-invasive)
   - NATS internal only (not exposed)
   - Port allocation (avoid conflicts)
   - Easy start/stop

4. **Client Examples** (Python)
   - Publish events (HTTP or WebSocket)
   - Subscribe to state updates (WebSocket)
   - Query current state (HTTP)

5. **Documentation**
   - Getting Started (run Flux, publish events, observe state)
   - API documentation (WebSocket messages, HTTP endpoints)
   - State model specification
   - Architecture diagram

**What We're NOT Building (Phase 1):**
- ❌ Snapshot/recovery (state rebuilds from events on restart)
- ❌ Advanced auth (basic or none)
- ❌ Client SDK libraries (examples only)
- ❌ Replay from arbitrary point (start from beginning only)
- ❌ Monitoring dashboard
- ❌ Multi-tenancy

**Language Decision:**
- **State Engine + APIs:** Rust (based on flux-reactor patterns)
- **Client Examples:** Python

---

## Architecture: State Engine Pattern

**Flux is a state engine**, not an event forwarder.

**Architecture Flow:**
```
Producer → Event Ingestion (validate, persist)
                ↓
           NATS Stream (internal)
                ↓
        State Derivation (read events, apply to state)
                ↓
          State Engine (in-memory, DashMap)
                ↓
      Subscription Manager (broadcast state changes)
                ↓
           WebSocket API
                ↓
    Consumers (receive state updates)
```

**Key Components:**

**1. Event Ingestion**
- Validates event envelope
- Generates UUIDv7 if missing
- Publishes to NATS (internal stream)
- Returns confirmation to producer

**2. NATS (Internal Transport)**
- Persists events (JetStream)
- NOT exposed to consumers
- State engine reads from it
- Enables replay and recovery

**3. State Engine**
- In-memory state (Rust DashMap)
- Generic entity/property model
- Subscribes to NATS event stream
- Applies events to derive state
- Broadcasts state changes

**4. Subscription Manager**
- Manages WebSocket connections
- Filters state updates per subscription
- Pushes state changes (not raw events)

**5. APIs**
- WebSocket: Real-time state updates
- HTTP REST: Query current state

**Key Principle:** Consumers observe Flux's state, they never see raw events.

**Why this matters:**
- Single source of truth (Flux owns state)
- Consumers don't reimplement state logic
- Consistent world view across all observers
- State semantics controlled by Flux

---

## Known Issues

None

## Previous Work

Previous implementation (event backbone approach) archived in Git:
- Branch: `archive/event-backbone`
- Reason: Created tech debt (wrong consumer interface, no state engine)
- Pivot: Building state engine from scratch using flux-reactor patterns

---

## Code Quality Standards

**General:**
- No TODOs in code (track in issues/ADRs)
- No commented-out code
- Clear variable/function names
- Keep functions small (<100 lines)

**Example Code (Python/Go/Rust):**
- Follow language conventions
- Include error handling
- Add inline comments for complex logic
- Provide usage examples in README
