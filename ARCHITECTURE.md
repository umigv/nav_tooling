# UMARV Web Tooling — Architecture Specification

Status: **draft for team review** · Last updated: 2026-07-15

This repo is the unified monorepo for UMARV's team tooling: the web apps hosted at
`tools.umarv.com`, the artifact store (rosbags, model weights, test videos, draft
courses), and the `arv` CLI. It replaces the standalone `path-tracer` and
`course_creation_tool` repos and the Dropbox/Drive file-sharing workflow.

**Design constraints**

1. **No persistent servers.** Everything is static hosting + serverless
   (Cloudflare Pages/Functions/R2/D1). Nothing needs patching, monitoring, or a
   2 AM restart. The only real operational asset is the Cloudflare account.
2. **Survives student turnover.** Boring, mainstream tools; one repo to learn;
   metadata enforced by machines, not discipline; docs and decisions live here.
3. **No ROS dependency.** Nothing in this repo needs colcon, DDS, or a ROS
   distro to build, test, or run. Bags are parsed as plain files (MCAP); live
   robot access goes through a WebSocket bridge that lives in maverick.
4. **Matches team conventions.** pixi-pinned toolchain, `just` as the task
   runner, direnv — same as maverick and nav-environment.
5. **Robots never depend on the network at runtime.** All robot-side consumption
   is sync-ahead (`arv ... pull` before bringup); bringup reads local disk only.

---

## 1. System context

```mermaid
flowchart LR
    subgraph Browser["Browser (tools.umarv.com)"]
        PT[Path Tracer]
        CE[Course Editor / GPS Walker]
        BB[Bag Browser]
        LB[Field Logbook]
        RO[Run Overlay]
        DB[Dashboard / E-Stop]
    end

    subgraph CF["Cloudflare (free/near-free tier)"]
        PAGES[Pages: static assets]
        FN["Pages Functions (Hono API)"]
        D1[(D1: metadata)]
        R2[(R2: artifact bytes)]
    end

    subgraph Local["Team member machine"]
        ARV[arv CLI / Python lib]
        MAV["maverick checkout<br/>src/bringup/courses/*"]
    end

    ROBOT["Robot<br/>(rosbridge / foxglove_bridge<br/>+ MCAP recording)"]

    Browser -->|HTTPS| PAGES
    Browser -->|/api| FN
    FN --- D1
    FN -->|presigned URLs| R2
    Browser <-->|"presigned up/download"| R2
    CE -->|File System Access API| MAV
    ARV -->|/api| FN
    ARV <-->|presigned up/download| R2
    ARV -->|writes courses| MAV
    DB <-->|"WebSocket (LAN / Tailscale)"| ROBOT
    ROBOT -->|arv bag push| FN
```

Key property: artifact **bytes never pass through our backend**. Clients upload
and download directly against R2 via presigned URLs; Functions only do auth,
metadata, and URL minting. This keeps the backend serverless-sized regardless of
how big bags and depth videos get.

DNS: one CNAME, `tools.umarv.com` → Cloudflare Pages. The Wix site keeps the
apex `umarv.com` untouched.

---

## 2. Repository layout

```
web_tooling/
├── pixi.toml, pixi.lock        # pins node, pnpm, python for the whole repo
├── justfile                    # human entrypoint: just dev / test / deploy / ...
├── .envrc                      # direnv hook (pixi shell activation)
├── ARCHITECTURE.md             # this document
├── apps/
│   ├── site/                   # umarv.com public site (Astro; replaces Wix) — §3.7
│   └── tools/                  # ONE Vite + React app, client-side routed:
│       ├── src/routes/path-tracer/
│       ├── src/routes/courses/     # editor + GPS import + course walker
│       ├── src/routes/bags/        # artifact browser/search
│       ├── src/routes/logbook/
│       ├── src/routes/runs/        # run overlay / comparison
│       └── src/routes/dashboard/   # health check, param tuner, soft e-stop
├── packages/                   # TypeScript libraries (pnpm workspace)
│   ├── schemas/                # JSON Schemas — single source of truth (§5)
│   ├── geo/                    # datum↔ENU math, GPX/KML/CSV parsing
│   ├── course-io/              # File System Access read/write of a maverick checkout
│   ├── api-client/             # GENERATED from OpenAPI — do not hand-edit
│   └── ui/                     # shared components: canvas viewport, MapLibre widgets, nav
├── api/                        # Cloudflare Pages Functions (Hono + zod-openapi)
│   ├── src/routes/             # auth, artifacts, uploads, aliases
│   └── migrations/             # D1 SQL migrations (drizzle-kit)
├── cli/                        # Python: `arv` (library-first, Typer CLI on top)
│   ├── src/arv/client/         # ArtifactStore library (usable from notebooks/scripts)
│   ├── src/arv/commands/       # bag / course / model / dataset / setup / doctor / login
│   └── src/arv/_generated/     # GENERATED pydantic models from OpenAPI/schemas
├── e2e/                        # Playwright smoke tests
└── .github/workflows/          # ci.yml, deploy.yml, release-cli.yml, bootstrap-test.yml
```

Decisions embedded in this layout:

- **One app, many routes** — shared nav/auth/UI, one build, one deploy. A tool
  is a folder under `src/routes/`, not a new app or repo.
- **Clients live with the API contract.** The web `api-client` and arv's models
  are both generated from the API's OpenAPI spec in the same repo, so an
  endpoint change and both clients update in one PR. (This is also why arv does
  NOT live in maverick even though bags are recorded there — maverick installs
  arv as a versioned tool and stays ignorant of Cloudflare/HTTP.)
- **No Turborepo, no Storybook** — deliberately. One app and five packages
  don't need build orchestration, and a student team won't sustain a component
  catalog. Revisit only if the workspace grows past ~10 packages.

---

## 3. The apps

All apps are client-side React; none require an account except where they touch
the artifact store. Every app that reads/writes course data goes through
`packages/schemas` + `packages/geo` + `packages/course-io`.

### 3.1 Path Tracer (port of `umigv/path-tracer`)

Draw a metric-grid path, export a `ros2 topic pub` `nav_msgs/Path` command.
Migrates from CRA to Vite essentially as-is (it is one component today). No
backend interaction.

### 3.2 Course Editor (port of `course_creation_tool` + GPS features)

The pygame map editor rebuilt on Canvas 2D, plus the new GPS workflow.

- **Grid/obstacle/waypoint editing**: the render/interaction model from
  `map_editor.py` / `map_renderer_base.py` ports ~1:1 to a canvas render loop
  (cells, brush, pan/zoom, waypoint modes, undo/redo). Lives in `packages/ui`
  as a reusable viewport class.
- **GPS mode**: MapLibre GL (OSM/satellite tiles, no API key) with the course's
  datum anchoring the local frame. Import a GPX/KML/CSV file — or a whole list
  of them — via `packages/geo`; each import becomes editable waypoints with the
  `no_mans_land_enter/exit` / `ramp_approach` flags from the existing
  `gps.json` format.
- **Course Walker mode** (phone, on-site): uses the browser Geolocation API.
  Walk the physical course, tap to drop a waypoint at the current fix, tag
  flags as you go. UI shows live accuracy (phone GPS is 3–5 m) and supports
  stand-still averaging before committing a point.
- **Saving — three sinks, one schema**:
  1. **Local maverick checkout** (primary): `window.showDirectoryPicker()` →
     user picks their `maverick/` folder once → editor writes
     `src/bringup/courses/<name>/{gps.json,map.json}` directly. User reviews
     the git diff and opens a PR as usual. Chromium-only; requires HTTPS.
  2. **Download** (fallback for Firefox/Safari): zip of the course folder.
  3. **Draft to artifact store**: `course-draft` artifact, personal or team
     scope, for iteration before a PR. Promotion path:
     draft → `arv course pull` → maverick PR → canonical.

**Canonical courses live in maverick's git, not the store.** They are
kilobytes, safety-relevant (a bad waypoint drives the robot somewhere bad), and
git gives PR review, versioning tied to the consuming code, and guaranteed
presence at bringup. The store holds *drafts only*.

### 3.3 Bag Browser

Search/browse UI over the artifact store: filter by type, scope, tags, topics,
robot, course, date. Detail view shows extracted metadata and a "open in
Foxglove Studio" deep link. Download via presigned URL. Uploads of small
artifacts via drag-drop; big uploads belong in the CLI (§6).

### 3.4 Field Test Logbook

One entry per test session: course, location, weather, attendees, what broke,
what changed. Bags/videos from the store are linked automatically by timestamp
overlap plus manual attach. Entries are rows in D1 (they are text, not blobs).
This is the institutional-memory app: bags with context instead of Discord
archaeology.

### 3.5 Run Overlay / Comparison

Overlays actual driven GPS tracks on the course's satellite map, against the
intended waypoints, multiple runs side-by-side. Tracks come from push-time
extraction (§6) stored as compact JSON metadata — the browser normally never
opens the bag. For deeper digs it can stream specific topics straight from R2:
MCAP files carry an internal index, so `@mcap/core` + HTTP range requests can
read just `/gps/fix` out of a multi-GB bag without downloading it.

### 3.6 Dashboard (phone-first; LAN)

Connects directly to the robot's bridge WebSocket (`roslibjs` against
`rosbridge_suite`, or `@foxglove/ws-protocol` against `foxglove_bridge`). The
page is *served* from the internet but the data path is phone → robot on the
robot's network (or over the team Tailscale tailnet, which makes "remote" look
like LAN without any relay infrastructure).

- **Health check**: green/red board — GPS fix quality, sensors publishing, TF
  complete, battery — plus the pre-run / competition-inspection checklist.
- **Param tuner**: browse/set ROS 2 parameters live (costmap, controller),
  then export the winning set as YAML to commit into maverick.
- **Soft e-stop**: publishes the stop topic/service over the bridge.
  **Non-negotiable safety stance: this complements and never replaces the
  hardware e-stop.** No internet relay is ever on the stop path.
- **Replay remote**: scrub bar / ±5 s jump for `ros2 bag play` via the
  rosbag2 player services (`/rosbag2_player/seek`, `pause`, `set_rate`,
  `play_next`) over the bridge — for replaying bags *into the live graph*.
  Visual bag *review* (scrubbing camera/plots) is delegated to Foxglove
  Studio, not rebuilt.

### 3.7 Team website (`apps/site` — replaces Wix)

The public `umarv.com` brochure site (home, about, team, gallery, sponsors,
join, past projects) rebuilt with **Astro**: content lives as markdown/JSON
collections (a sponsor or team member = one file, so updates are one-file PRs),
zero JS shipped by default, deployed as a second Cloudflare Pages project on
the apex domain. Replaces the ~$200/yr Wix plan, the 600 KB Wix homepages, and
the `copy-of-*` URL rot — and moves the last team asset off an account tied to
an individual. If non-technical members need to edit content, add Decap CMS
(free, git-backed web editor); every edit still lands as a commit.

Fully independent of everything else in this repo; can ship any time.

---

## 4. Artifact store (backend)

### 4.1 Concepts

- **Artifact**: immutable blob in R2 + metadata row in D1. Types:
  `bag`, `course-draft`, `model`, `dataset` (e.g. depth-video test data).
  New types are a schema PR, not a new system.
- **Namespace**: per subteam — `nav/`, `cv/`, ... Each subteam owns its type
  schemas via PRs to `packages/schemas`.
- **Scope**: `personal` (owner-managed, subject to retention policy) or
  `team` (kept; deletion requires elevated role).
- **Lineage**: metadata may reference other artifact IDs
  (`trained_on: <dataset-id>`, `finetuned_from: <model-id>`,
  `recorded_on_course: <course-name>`). Answers "what data produced the weights
  on the robot" without ceremony.
- **Aliases**: mutable pointers like `cv/lane-seg@stable` for humans.
  **Deployments pin exact artifact IDs in the consuming repo**; promoting a
  model moves the alias, upgrading the robot is a reviewed one-line PR changing
  the pinned ID. Robots never pull `@latest`.
- **Dedup**: artifacts are content-addressed (SHA-256 recorded at finalize);
  pushing identical bytes reuses the stored object.

### 4.2 API (Cloudflare Pages Functions, Hono + zod-openapi)

Route sketch (OpenAPI spec is generated from these definitions and is the
source for both generated clients):

```
POST   /api/auth/github/...          # browser OAuth flow (umigv org gate)
POST   /api/auth/device/...          # CLI device flow
POST   /api/tokens                   # scoped machine tokens (CI, robot)
GET    /api/artifacts?type=&ns=&tag=&topic=&after=...   # search
GET    /api/artifacts/:id            # metadata + lineage
POST   /api/artifacts                # create: validates metadata against type
                                     #   schema → returns presigned upload
POST   /api/artifacts/:id/parts      # additional presigned part URLs (multipart)
POST   /api/artifacts/:id/finalize   # complete multipart, verify checksum
GET    /api/artifacts/:id/download   # presigned GET
DELETE /api/artifacts/:id            # policy-gated
GET/PUT /api/aliases/:ns/:name       # e.g. cv/lane-seg@stable
GET/POST /api/logbook/...            # field-test sessions
```

**Metadata is enforced server-side.** `POST /api/artifacts` validates the
submitted metadata against the required-fields schema for that artifact type
and rejects non-conforming pushes. No client can bypass it; the CLI merely
makes compliance cheap (§6). Uploads that are never finalized are garbage-
collected by a scheduled Worker.

**Uploads are multipart + resumable** (R2 S3-compatible multipart via presigned
part URLs). A 25 GB depth video interrupted at 80% resumes from the last
completed part. This is a hard requirement — without resume, large-file users
go back to Drive.

### 4.3 Data (D1, via drizzle-orm; migrations in `api/migrations/`)

```
users      (id, github_login, role, created_at)
tokens     (id, user_id, name, scope, hash, last_used)
artifacts  (id, ns, type, scope, owner_id, name, size, sha256,
            status[uploading|ready|deleted], created_at,
            meta JSON  -- type-specific, schema-validated)
links      (from_id, relation, to_id)          -- lineage edges
aliases    (ns, name, artifact_id, updated_by, updated_at)
sessions   (logbook: id, date, course, conditions, notes, ...)
session_artifacts (session_id, artifact_id, how[auto-time|manual])
```

Type-specific required metadata (defined in `packages/schemas`, enforced by the
API):

| Type | Required (beyond auto) | Auto-extracted |
|---|---|---|
| `bag` | robot, course, purpose | topics, duration, msg counts, GPS track (via `rosbags`) |
| `course-draft` | name, datum | waypoint count (schema-validated content) |
| `model` | task, architecture, training git commit, `trained_on` lineage | framework/opset, input size, embedded ONNX metadata |
| `dataset` | sensor, scene/conditions description | resolution, duration, format (ffprobe / SVO metadata) |

### 4.4 Auth

- **Humans**: GitHub OAuth, authorized iff member of the `umigv` org — the team
  roster is managed where it already lives. Browser: session cookie. CLI:
  GitHub device flow (`arv login`).
- **Machines**: scoped tokens (`ci-readonly`, `robot-push`) created via the API,
  stored as GitHub Actions secrets / on the robot. Built day one — retrofitting
  machine auth is painful, and CI bag-replay tests (§7) need it.
- CLI sends a version header; API responds with an update nudge when stale
  (turnover guarantees stale robots).

### 4.5 Cost & retention

R2 ≈ $0.015/GB·month, **zero egress** (the deciding factor: the whole team
pulls multi-GB bags). Depth videos will dominate the bill within a semester —
set at launch: personal-scope artifacts auto-flagged for deletion after N
months (owner notified), team-scope kept until explicitly deleted. A scheduled
Worker enforces it.

---

## 5. Shared schemas — the one-source-of-truth chain

`packages/schemas` holds JSON Schema for: `gps.json`, `map.json`, and each
artifact type's metadata. From these plus the API's zod-openapi spec:

```
packages/schemas (JSON Schema)  ─┬─→ zod types (API validation, apps)
                                 └─→ pydantic models (arv), via datamodel-codegen

api (zod-openapi route defs) ──→ OpenAPI spec ─┬─→ packages/api-client (TS)
                                               └─→ cli/src/arv/_generated (Python)
```

Codegen runs via `just generate`; CI fails if generated output is dirty.
Result: `gps.json` has exactly one definition across the web editor, the API,
arv, and (via `arv course validate` in maverick CI) the robot repo.

### 5.1 Cross-repo schema contract (maverick is a consumer)

One source file, distributed as versioned artifacts, consumed at pinned
versions — never two hand-maintained copies:

- **Ownership with veto**: schemas live here, but `CODEOWNERS` makes maverick
  maintainers required reviewers on `packages/schemas/` — the robot team must
  sign off on contract changes.
- **Consumption layers in maverick** (weakest → strongest):
  1. `arv course validate` in maverick CI on every PR touching courses; the
     pinned arv version is bumped by Renovate, so schema updates arrive as
     reviewable PRs, never silent drift.
  2. Python course loaders import arv's generated pydantic models
     (`from arv.schemas import GpsCourse`) instead of hand-parsing — the
     parser *is* the generated artifact; skew is visible in `pixi.lock`.
  3. **Contract tests**: maverick keeps fixture course files exercising every
     feature (no-man's-land, ramp, datum edges) parsed by its real loader in
     CI. A breaking schema change surfaces as a red check on the Renovate
     bump PR — before any robot sees it.
- **Evolution rules**: every course file carries `"schema_version"`. Within a
  version, changes are additive-only (new optional fields). Remove/rename/
  retype ⇒ version bump, and that PR does not merge until maverick has a
  loader for it. Loaders assert supported versions and fail loudly.
- **Published schema URLs**: schemas deploy as static files
  (`tools.umarv.com/schemas/gps.v1.json`); course files include `"$schema"`
  pointing at them, giving hand-editors VS Code validation for free.

---

## 6. `arv` CLI

Python ≥3.11 · Typer + httpx + pydantic · **library-first**: everything is
importable (`from arv.client import ArtifactStore`) so training scripts and
notebooks push/pull programmatically; the CLI is a thin veneer.

```
arv login                      # GitHub device flow
arv setup / arv doctor         # environment bootstrap & checks (§6.2)
arv bag  record [--push]       # wraps `ros2 bag record` (staging dir → stop →
                               #   REQUIRED name + purpose → keep/discard);
                               #   --recover lists crash-orphaned recordings
arv bag  push <dir> --robot --course --tags ...    # extracts metadata via
arv bag  pull <id|query>                           #   pure-Python `rosbags`
arv bag  search --topic /gps/fix --after 2026-06-01
arv bag  trim <id|path> --start 2:00 --end 2:30 [--push]
arv bag  extract <id|path> --topics /gps/fix,/tf [--push]
                               # pure-file MCAP surgery (no ROS); pushed output
                               #   gets a derived_from lineage link + inherited
                               #   metadata. `record` is the one command that
                               #   discovers the `ros2` CLI at runtime (like
                               #   ffprobe) — arv still has no ROS dependency.
arv course push/pull/list      # drafts <-> store; pull materializes into
                               #   maverick src/bringup/courses/ (sync-ahead)
arv course validate <path>     # schema-check gps.json/map.json (used by maverick CI)
arv model push/pull            # weights + lineage; pull by pinned ID or alias
arv dataset push/pull          # depth videos etc.; multipart resume built in
```

Key properties:

- **No ROS required anywhere.** `rosbags` (pure Python) reads MCAP/bag
  metadata; ffprobe handles videos. `arv bag push` works on a Mac that has
  never seen a ROS install.
- Metadata prompts are minimal because everything extractable is extracted;
  `--meta k=v` flags and a sidecar `meta.yaml` support scripted pushes.
- Distribution: published to **PyPI** (trusted publishing / OIDC — no API token
  to lose at graduation); installed via `uv tool install arv-cli`. From any
  other repo's perspective arv is just a versioned tool on PATH, like `just`.

### 6.2 Bootstrap: nav-environment shim → `arv setup`

The rustup pattern. nav-environment keeps only a frozen ~10-line shim (its URL
is baked into wikis and must never change):

```
curl -LsSf <bootstrap-url> | sh
  └─ installs uv (static binary; fetches its own Python)
  └─ uv tool install arv-cli
  └─ exec arv setup
```

`arv setup` — real, tested Python — does what bootstrap.sh does today: installs
pixi/just/direnv, SSH key walkthrough, shell config, clones team repos, drives
the WSL2 path on Windows. `arv doctor` runs the same checks read-only; setup is
"doctor + fix", hence idempotent. A weekly CI job runs the full bootstrap in a
clean Ubuntu container and macOS runner — bash bootstraps are never tested;
this one is.

### 6.3 Boundary with `just` (important cultural rule)

**`just` runs tasks defined *by a repo*; `arv` does things defined *across*
repos or against services.** `arv build` wrapping maverick's build is
explicitly rejected: build logic must live in the repo it builds, in sync with
every checkout, editable without a CLI release. Justfile recipes may call arv
(`just bag-push` → `arv bag push` with maverick defaults); never the reverse.

---

## 7. maverick / other-repo integration (thin, by design)

maverick contributes exactly:

1. **Record bags as MCAP** (`ros2 bag record --storage mcap`). MCAP embeds
   message schemas + an index → browser/CLI parsing without ROS, ranged reads
   from R2, native Foxglove. sqlite3 bags do not embed schemas — the switch is
   a prerequisite.
2. **Bridge in bringup launch**: `rosbridge_suite` or `foxglove_bridge` — the
   dashboard's only robot-side requirement.
3. **Justfile recipes**: `just record` (→ `arv bag record` with the robot's
   topic list / robot / course defaults), `just bag-push`, `just courses-pull`,
   `just replay <bag>` (player with services enabled, for the replay remote).
4. **CI**: `arv course validate` on every PR touching
   `src/bringup/courses/`; later, golden-bag regression tests — pinned bag IDs
   pulled via a `ci-readonly` token and replayed against the nav stack.

CV team: same store, `cv/` namespace, owns `model`/`dataset` schemas.
Experiment tracking (metric curves, sweeps) is out of scope — use W&B academic
tier for that; `arv model push` distributes the blessed winner.

---

## 8. Toolchain, dependencies, workflows

### 8.1 Pinned toolchain

| Layer | Tool | Notes |
|---|---|---|
| Env pinning | pixi (`pixi.toml`) | pins node, pnpm, python; direnv activates |
| Task runner | just | `just dev / test / generate / deploy / e2e` |
| JS workspace | pnpm workspaces | apps/* + packages/* |
| Web build | Vite + React 19 + TypeScript (strict) | |
| Lint/format TS | Biome | one tool, pre-commit hook |
| Python | ruff + pyright + pytest | matches maverick conventions |
| Hooks | pre-commit | same framework as other team repos |

### 8.2 Principal dependencies

| Component | Depends on |
|---|---|
| apps/tools | react, react-router, zustand, maplibre-gl, roslibjs, @mcap/core + @foxglove/rosmsg*, workspace packages |
| api | hono, @hono/zod-openapi, zod, drizzle-orm (D1), aws4fetch (R2 presign) |
| cli | typer, httpx, pydantic, rosbags; ffprobe at runtime for video metadata |
| dev/deploy | wrangler (local D1/R2 emulation + deploy), drizzle-kit, playwright, vitest, datamodel-codegen, openapi client generators |

### 8.3 Local development

`just dev` = `wrangler dev` (Functions + local D1 + local R2) alongside Vite.
The **entire system runs on a laptop with zero cloud credentials** — anyone can
hack on the bag browser without Cloudflare access.

### 8.4 CI/CD (GitHub Actions)

| Workflow | Trigger | Does |
|---|---|---|
| `ci.yml` | PR | Biome, tsc, vitest; ruff, pyright, pytest; `just generate` dirty-check; Playwright smoke on the built app |
| `deploy.yml` | merge → main | build; D1 migrations; wrangler deploy Pages + Functions. **PR preview deploys** give every PR its own URL — frontend review is "click and draw" |
| `release-cli.yml` | tag `cli-v*` | build + PyPI trusted publish |
| `bootstrap-test.yml` | weekly | full shim→uv→`arv setup` in clean Ubuntu + macOS |

Renovate keeps dependencies moving so the repo doesn't fossilize the year after
its maintainer graduates. Sentry (free tier) on app + API for field-time stack
traces. Errors at a competition should not be "it broke, idk".

---

## 9. Build order

| Phase | Delivers | Unblocks |
|---|---|---|
| 1 | Repo scaffold (pixi/just/pnpm/CI), migrate path-tracer, `tools.umarv.com` live | proves the whole pipeline end-to-end |
| 2 | `packages/schemas` + `geo` + `course-io`; course editor with GPS import + FS-Access save into maverick | kills the current course-creation pain; maverick adds `arv course validate` later |
| 3 | Artifact store API + D1/R2 + auth; `arv` (login/bag/course); bag browser. MCAP switch in maverick | retires Dropbox; CV onboarding (`model`/`dataset` types) lands here — it's schemas + multipart, no new infra |
| 4 | `arv setup`/`doctor`; nav-environment shim swap; PyPI publishing | onboarding becomes tested code |
| 5 | Logbook, run overlay | institutional memory; built entirely on phase-3 metadata |
| 6 | Dashboard (health/params/e-stop); bridge in maverick bringup; Tailscale tailnet | field ops |

Each phase ships something usable; nothing later reworks anything earlier.

## 10. Operational ownership & succession

The architecture has exactly two irreplaceable assets: the **team Cloudflare
account** and the **`umarv.com` domain**. Rules:

- Cloudflare account rooted on a **team role email** (shared inbox the org
  controls), never a member's personal or personal-.edu address. (The
  Cloudflare for Students program is deliberately NOT used for the team
  account: it binds to one enrolled student's .edu billing email and expires
  in 12 months — fine for members' personal experiments, wrong for shared
  infrastructure. This stack fits the free tier; Workers Paid is $5/mo if
  ever needed.)
- **No shared passwords**: leads' own Cloudflare logins are added as account
  members/admins; officer transition = add new lead, remove old lead.
- 2FA on the role inbox and Cloudflare; recovery codes in the team password
  manager.
- CI uses **scoped API tokens** (GitHub Actions secrets), never account
  credentials; rotatable without ceremony.
- Domain registration moves to **Cloudflare Registrar** under the same account
  once off Wix — domain, DNS, hosting, storage, API behind one team-owned
  login with documented succession.
- R2/domain billing card is a treasurer matter; swapping the card never
  touches infrastructure.

## 11. Non-goals

- Persistent servers, internet e-stop relays, or any component needing 24/7 ops.
- Canonical course storage outside maverick's git.
- Experiment tracking (W&B exists), CI/build orchestration via arv (just owns
  repo tasks), docs hosting for other repos (docs live with their content).
- Turborepo/Storybook/etc. until scale demonstrably demands them.

## 12. Decision log

| Decision | Rationale (short) |
|---|---|
| Cloudflare Pages/Functions/R2/D1 | static-first, ~free, zero egress on R2 (bags!), functions live in the same repo/deploy |
| One React app, routed tools | shared auth/nav/UI; a tool = a folder |
| Canonical courses in git, drafts in store | review + versioning + offline bringup for safety-relevant data |
| File System Access for maverick writes | zero backend; user reviews the git diff; download fallback for non-Chromium |
| arv lives here, not maverick | client lives with its API contract; distributed as a versioned tool via nav-environment |
| arv ≠ task runner | repo tasks live in justfiles, in sync with checkouts; no CLI release to fix a build step |
| MCAP recording format | embedded schemas + index → ROS-free parsing, ranged reads, Foxglove-native |
| Bytes via presigned R2, multipart+resume | backend stays serverless at any file size; big uploads survive campus Wi-Fi |
| Server-side metadata enforcement | discipline doesn't survive turnover; schemas do |
| Pin artifact IDs, alias for humans | reproducible robot deployments; promotion = reviewed one-line PR |
| GitHub org as auth root | roster already lives there; no password database |
| rustup-style bootstrap (shim → `arv setup`) | frozen URL, churning logic becomes tested Python |
| R2 over Dropbox-edu as byte store | browser CORS + ranged reads (MCAP streaming), wrangler-local dev, no dependency on university quota policy; Dropbox backend remains a documented fallback if budget forces it (loses browser streaming + local dev) |
| Astro site replaces Wix | ~$200/yr → $0, content in git, kills copy-of-* URL rot, removes last individually-owned account; Decap CMS if non-technical editors need a UI |
| Schema contract via pinned arv + contract tests | maverick consumes generated artifacts at Renovate-bumped pins; breaking changes fail visibly in maverick CI, never silently on a robot |
| Team Cloudflare account, not student program | student perk binds to one enrolled student + 12 mo expiry; team account on role email with member-based access survives turnover |
| Bag tooling split by graph-vs-file | file ops (record wrapper, trim, extract) live in arv where store metadata/lineage is enforced; graph ops (replay seek) are a dashboard remote over rosbag2 player services; visual bag review is Foxglove, not rebuilt |
