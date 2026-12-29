# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### qino 3.5.23

The bundled qino-os server is rebuilt from qinolabs-repo main `b0e2bb08b`, which includes qino-os iteration 85 (qinolabs/qinolabs-repo#2087) and three earlier changes.

#### Changed

- **The server runs on the v2 MCP SDK** (iter 85) and answers clients of both protocol generations: 2026-07-28 and the older ones that open with `initialize`. The tools, their arguments and their results are the same. An unknown tool name is now a protocol error instead of an error result, and messages about invalid arguments are worded differently.
- **`read_slots` reads a squash-merged branch as `landed`** instead of `diverged`, and names its worktree as removable instead of advising a rebase (qinolabs/qinolabs-repo#1992). A branch merged long ago can still read `diverged`.

#### Fixed

- **A stdio server exits when its client hangs up.** It could stay running before.
- **Node dates are right in a workspace made of symlinked clones**, and a cached search model loads without the network (qinolabs/qinolabs-repo#1982).

### qino 3.5.22

The bundled qino-os server is rebuilt from qinolabs-repo main `3bc7e2838`, which includes qino-os iteration 84 (qinolabs/qinolabs-repo#1961).

#### Changed

- **Tidying no longer moves a node's `updated`.** Closing, shelving or re-opening an existing annotation doesn't count, nor does a note written in the same edit. A node that is `composted` now keeps the date from before it was composted, whatever is written with the composting or after it; setting another status lifts that. New annotations, annotation body edits without a status change, and `story.md` / `content/` changes on live nodes still count.
- **The recency check leaves the same edits out**, so a gardening sweep is raised only for content it rewrote.
- The search index rebuilds once on first use (schema 6).

### qino 3.5.21

The bundled qino-os server is rebuilt from qinolabs-repo main `38ec7e307`, which includes qino-os iterations 82 and 83 (qinolabs/qinolabs-repo#1935, #1939).

#### Changed

- **A node's `updated` comes from git, not node.json** (iter 83). It is when the node's content last landed: the newest committer date among the commits on the checked-out branch's first-parent line that changed its `story.md`, `content/**` or `annotations/*.md`, skipping commits listed in the repo's `.git-blame-ignore-revs`, else its `created`. A stored `updated` is ignored. The field keeps its name in every response (`read_node`, `read_graph`, the fingerprint, search hits).
- **The landing page sees composed recency** (iter 82). `subtreeUpdated`, which the UI reads first, carries the git date and the uncommitted-edit lift, compared as instants.
- **Writers no longer stamp.** `add_edge`, `create_node`, `write_annotation` and `resolve_annotation` leave `updated` alone.

#### Added

- **Recency check** in `read_activity`'s health section (`recencyCheck`): recent commits that changed existing content in 12+ nodes and are not marked mechanical or authored. Raised for discussion, never a gate.

#### Removed

- **`touch_node`** (MCP tool and HTTP route). Committing content is what moves a node's recency, in every workspace.

#### Note

In client mode the bundle delegates to a running `:4020`; that server must run post-#1939 code for the derived recency and the missing `touch_node` to match.

### qino 3.5.20

#### Fixed

- **`os` agent description no longer routes to a retired agent.** The frontmatter `description`, which the agent router reads, still sent multi-thread session-deck proposal synthesis to `ecosystem-awareness`. That agent and session decks were retired on 2026-09-05, and 683c918 had fixed only the body. The description now matches the body: all graph reading, including cross-thread "what calls?" readings, routes to `qino:os`.

### qino 3.5.19

The bundled qino-os server is rebuilt from qinolabs-repo main `4f382c750`, which includes qino-os iteration 79 (qinolabs/qinolabs-repo#1674).

#### Added

- **`dormant` annotation status** (iter 79). `resolve_annotation` accepts `dormant`: set aside, not decided. A dormant proposal or tension leaves action items, signal dots and the recent-signal feeds, like a resolved one, and keeps `resolvedAt` as "left the live set at".
- **Re-open.** `resolve_annotation` also accepts `open`, which re-opens an annotation and clears `resolvedAt`.

#### Note

In client mode the bundle delegates every operation to a running `:4020`. A `dormant` write succeeds only when that server also runs post-#1674 code.

### qino 3.5.18

The bundled qino-os server is rebuilt from qinolabs-repo main `6ac7fea17`. It replaces the 2026-09-27 build, which predated iterations 77 and 78. Sessions served by the bundle now get the same read shape as the local source server.

#### Changed

- **`read_node` returns an index** (qino-os iter 77, qinolabs/qinolabs-repo#1438). Annotations come one line each (title, signal, status, dates, opening, `refs`); bodies come through `read_content(nodeId, "annotations/<file>")`.
- **A compact front that names its server** (iter 78, #1439). The JSON is compact, `identity.edges` that the neighbourhood repeats are dropped, empty fields are omitted, and annotation dates are cut to the day. `read_node`, `read_graph` and `read_node_fingerprint` carry `readShape: "qino-os iter 78"`.
- **`write_annotation` asks for the claim first** (#1439). It also takes optional `source`, `origin` and `status: "open"` and writes them into frontmatter (#1440).

#### Verified

The bundle was driven over stdio in both modes.
- **Delegating to a running `:4020`:** qino-os is 53,780 characters and qino-world 206,198, with no bodies and no `identity.edges`, and `readShape` is present.
- **Standalone (`PORT=4199`):** `read_node` and `read_content` of an annotation both work.

Standalone semantic ranking stays off, as before: the native onnx binding isn't shipped (qino-os annotation 031).

### qino 3.5.17

Guidance for qino-os iteration 77 (qinolabs/qinolabs-repo#1438), where MCP `read_node` returns annotations as an index and bodies come through `read_content`.

#### Changed

- **`os` agent**: the tool table, a new rule, and "On exploring a node" say that `read_node` returns an annotation index (title, signal, status, dates, opening, `refs`), that the index is not the record, and that bodies come through `read_content(nodeId, "annotations/<file>")`.
- **`references/deck-actualization.md`**: the temporal anchor is read from the index (`kind`, `created`). The bodies of annotations since the anchor are fetched with `read_content`.
- **`qino` skill**: the node-exploration route names the body fetch.
- **`os` agent, `readShape`** (qino-os iter 78): read payloads name the server's read shape. A payload without it comes from an older build.
- **`os` agent, "On annotation"**: open with the claim, since the index line shows only the heading and ~240 characters. Provenance comes after it, and related records are cited by number so `refs` find them.

#### Not in this release

- **The bundled server (`servers/dist`) is not rebuilt.** It predates iter 77 and still returns full annotation bodies. A session served by a current local qino-os gets the index. A rebuild from qinolabs-repo main is a separate release.

### cf-monorepo-base 3.6.0

The decisions from the May 2026 dependency-steward experiment, which until now lived only in a hand-placed local copy of the agent (`qinolabs-repo/implementations/cf-monorepo-base/content/dependency-steward-experiment-synthesis.md`). The plugin had shipped the control arm's format, the one the owner found unworkable.

#### Changed

- **The drift survey and per-package records read as consultation, not reference.** They're described as qualities, not a fixed template: a one-line orientation, clustering by whichever axis fits the catalog, hygiene findings in their own breakout, prose then bullets, the recommendation in bold, and no empty categories. Tables appear only where columns compare something.

#### Added

- **`propose <name>: <text>`** in the per-package consultation. It writes a `signal: proposal` annotation on each consumer node of the package, for an opportunity worth carrying into iteration planning. Safety invariant 9 and the session summary now name these annotations.

### cf-monorepo-base 3.5.0

`dependency-steward` now works from a repo's scheduled dependency watch when it has one (`implementations/dependency-landscape-watch/`, overhauled 2026-10-22 in qinolabs-repo). Without a watch, nothing changes.

#### Changed

- **Startup reads the watch**: its usage profiles, latest report, `notesReadThrough` state, and the open proposal annotations it wrote. Open proposals show up per group in the survey and in each package's decision record.
- **Relevance comes from the usage profile, where a cluster has one.** The stack-keyword filter stays as the fallback. A keyword set catches "this touches D1" but misses a new option on an API the repo calls everywhere: tRPC's `maxBatchSize` matched no keyword.
- **Every Breaking item gets a measured exposure**: a grep of the changed API with a file count.
- **After a bump, the steward advances `notesReadThrough`** in the watch's state, so the next run doesn't re-read the same release notes. It is the one write the steward makes outside the catalog, the lockfile and `tech-debt.md`.
- **Changelog fetch falls back to WebFetch on GitHub release pages** where `gh` is unavailable.

---

## [3.5.16] - 2026-09-27

### qino

A security release for the bundled qino-os server. The server has no authentication, and until now it listened on every network interface and answered cross-site browser requests. It now listens on this machine only (qinolabs-repo#976; `implementations/qino-os` annotation 038). Bundle rebuilt from qinolabs-repo main `74809161f`.

#### Security

- **The server binds loopback only** (`127.0.0.1` and `::1`). Before this release, anyone on the same network could reach the viewer, the read-write `/api/*` routes and every MCP tool at `/mcp`: creating and deleting nodes, writing annotations, and posting to the agent message channel. To expose it on purpose, pass `--host <addr>` or set `QINO_HOST`; the server logs a warning when you do.
- **Cross-site and DNS-rebinding requests get a 403.** A request whose `Host` isn't localhost is refused, and so is a browser request from any origin other than the server's own or the dev UI (`localhost:3020`). The wildcard `Access-Control-Allow-Origin: *` is gone, and no CORS headers are sent at all.

#### Changed

- **A source dev server asks a running plugin instance to yield before it binds.** Binding `127.0.0.1` doesn't collide with an older instance on the wildcard address, so without asking first the dev server would never trigger the port yield, and the old, exposed instance would keep running beside it.

**After updating, restart every session.** Each running session's plugin instance keeps the old wildcard listener until it restarts.

---

## [3.5.15] - 2026-09-26

### qino

A bundled-server release that makes graph discovery agree everywhere: search, the landing and the graph build now find the same graphs, by walking the node tree (qinolabs-repo#928, #933; `implementations/qino-os` annotations 033–035). Bundle rebuilt from qinolabs-repo main `a4b125de3`.

#### Fixed

- **`search` reaches sub-graph nodes.** The semantic index read only one level deep, so 149 nodes in sub-graphs were invisible to search: docs children, concept facets, explorations (#928).
- **`read_activity` and the viewer landing no longer list session worktrees.** The landing found sub-graphs with a filesystem scan that walked into `.claude/worktrees`, so 5,782 of 6,206 rows were worktree duplicates. It also showed a duplicate "Implementations" graph row from a leftover marker. The landing now lists sub-graph nodes at their own sub-graph `graphPath`: 576 rows, 455 KB instead of 2.66 MB (#933).
- **Tool docs give a real sub-graph address.** The `graphPath` example in every node and graph tool still named `qinolabs-repo/implementations/sound-lab/explorations`, an address gone since iter 47. It is now `qinolabs-repo/implementations/sound-lab`.

#### Changed

- **The graph build builds only what a reader can reach.** The server's startup pass and `graph:build --all` discover graphs by the node tree instead of a filesystem-wide search for markers. `graph:build --all` warns about any `.qino-graph.json` no reader reaches, unless it is inside another checkout or declared under the new `offTreeGraphs` config key (#933).
- **Sub-graph nodes appear among recent nodes** in `read_activity` and on the landing, for the first time.

---

## [3.5.14] - 2026-09-18

### qino

A bundled-server release making the retrieval layer's failure mode audible, and giving the source dev server precedence on :4020 (qinolabs-repo#842; `implementations/qino-os` iteration 65, annotation 031).

#### Fixed

- **`pnpm dev:os` can take :4020 back from a plugin instance.** The bundled server decided its transport from a stdin-TTY heuristic that `concurrently` defeats (the child's stdin is a pipe), so a source dev server booted believing it was a stdio MCP server, found the plugin instance on :4020, and delegated to it instead of binding — leaving every session on the bundle's lexical-only search. Transport is now explicit (`--stdio` / `--http`, or `QINO_TRANSPORT`; the plugin's `.mcp.json` passes `--stdio`), and an http-mode server that finds its port held asks the holder to yield: a stdio instance releases the port and continues as a direct MCP server, sessions delegating to :4020 land on the dev server transparently, and anything that will not yield is named before the newcomer exits.
- **A cold boot whose on-disk index is stale serves it** instead of answering the first search with `index unavailable` — the bundle has no embedder to rebuild with, and a stale answer beats none.

#### Changed

- **Semantic degradation is loud, everywhere an agent reads.** The MCP instructions open with a *Retrieval status* section (ON / **OFF** with the classified reason and the remedy / UNKNOWN when delegating to an older server); every `search` response leads with a `retrieval` block naming the ranking that actually ran, and the tool output prepends a prose banner when it is lexical-only; the boot log says why. The trailing `warning` field that nobody noticed is gone. Permanent embedder failures are cached instead of re-parsing the tokenizer on every degraded search.
- **`GET /api/server-info`** reports the answering instance (pid, transport, source build, uptime, workspace, retrieval status); the delegation log line now says who it is delegating to and whether semantic ranking is on there.

---

## [3.5.12] - 2026-09-08

### qino

A bundled-server release making qino-os startup robust, after Claude Desktop and Claude Code sessions hit "server disconnected" errors that traced to the bundled server's cold boot (qinolabs-repo#727; `implementations/qino-os` startup-robustness iteration).

#### Fixed

- **The MCP handshake no longer races the graph build.** The bundled server used to run its whole graph.json ensure + semantic-retrieval-index load *before* answering the client, and the index load has a long synchronous stretch that starved the event loop for ~15s on a cold boot — longer than the client's connect timeout, so the connection was dropped ("restart before the graph builds → disconnect"). The server now binds and connects the MCP transport first, then warms the index behind it; a cold standalone handshake lands in well under a second (measured ~0.5s, was ~15s). Tools that need the index report "unavailable" until it warms.
- **A contended port no longer crashes the server.** When the UI port (4020) was already held — by a warm dev server or a parallel session's instance — and the probe missed it, the HTTP server's `EADDRINUSE` was unhandled and killed the whole process, surfacing as a bare "Server disconnected". It's now caught: a standalone stdio server reads the filesystem directly and needs no HTTP server of its own, so it keeps serving and only forgoes its local UI port.

#### Changed

- **Startup emits an immediate diagnostic banner** on stderr — mode, workspace dir, port, and per-phase `(+Nms)` timings — so a slow or misconfigured boot names its cause instead of failing silently.
- **Semantic search degrades cleanly in the bundle.** The native embedding backend (`onnxruntime-node`) can't be inlined into the single-file plugin bundle, so semantic search is unavailable there by design; the server now says so plainly (graph + lexical search stay active; run a dev server for semantic search) instead of leaking a raw `listSupportedBackends is not a function`.

---

## [3.5.6] - 2026-08-24

### qino

A bundled-server release carrying two qino-os changes that landed in `qinolabs-repo` since the v3.5.5 sync: annotation writes now move a node's recency, and the viewer's type is aligned with qino-world.

#### Fixed

- **`write_annotation` / `resolve_annotation` now bump the node's `updated`.** Both wrote the annotation file and returned without ever touching `node.json`, so annotation activity never moved recency — even though the protocol's own pre-commit stamp scope already counts `annotations/*.md`. The effect was worst in the hookless workspaces (`qino-concepts`, `qino-research`, `qino-evaluation`, root `nodes/`), where no commit hook exists and this is the *only* stamp: annotation-led capture nodes — whose entire live surface between distillation sittings is annotations by design — read as dormant on every "what moved lately" surface (`read_activity`, `subtreeUpdated` grouping) precisely while most active. The stamp now lands at write time, tied to the annotation's own timestamp, through a single primitive shared with the pre-commit hook so the two can't drift on format or timestamp source. (`create_node` was audited and was already correct.)

#### Changed

- **Viewer type aligned with qino-world** — SUSE Mono for display, Overpass Mono for body, replacing Plus Jakarta Sans. The graph viewer now reads in the same typographic register as the rest of the ecosystem.

---

## [3.5.5] - 2026-07-30

### qino

A bundled-server release carrying the **temporal-awareness** improvements to graph-wide `search`, plus the os-agent persona work accumulated since v3.5.0. It closes the two "running blind" gaps observed in graph-wide knowledge work — blindness to *time* (this release) and, earlier in the range, blindness to *structure* (edges).

#### Added

- **Per-hit `updated` timestamp in `search` results.** Every node/chunk hit now carries the node's last-content-edit timestamp, so an agent can weigh a hit's recency at the point of use instead of making a follow-up `read_node`. `search` still ranks by relevance only — this surfaces recency, it does not reorder.

#### Changed

- **`search` tool description — temporal awareness (RECENCY).** Status is not the only staleness signal: a hit can be superseded by a later iteration or a more canonical node while its own status still reads `active`. The description now instructs agents to read each hit's `updated`, look for superseding work (a later iteration, a "genesis, not canonical" edge, a correcting annotation), and weigh canonical over genesis before citing a hit as current — internal discipline by default.
- **os agent — "On the graph as a timeline" principle.** The persona weighs node/content age and supersession in graph-wide work (search, synthesis, pointing a user at found material), reads the edge context for the disposition, and prefers canonical over genesis.
- **os agent — "present the offered field" (search menu-first).** When searching on the user's behalf, present the ranked field as a recognition menu rather than silently consuming the top hit.
- **os agent — edges are the record; point, don't restate.** Guidance against duplicating edge data into node prose, which drifts as the graph grows.
- **Agent routing — `search` vs `lookup_node` by name-certainty**, worktree-write awareness, and iteration-template guidance.

#### Internal

- Retrieval index `SCHEMA_VERSION` 1 → 2 — stale indexes rebuild automatically to include per-hit `updated`.
- Formalizes the untagged 3.5.1–3.5.4 plugin bumps into a tagged release.

---

## [3.5.0] - 2026-04-12

### qino

A bundled-server release carrying two qino-os improvements that landed in `qinolabs-repo` since the v3.4.0 sync (iterations 37 + inline-index fix).

#### Added

- **`get_viewer_link` tool** — a cheap MCP tool that builds scoped viewer deeplinks without loading node contents. One tool call instead of three for "show me the link" requests. Useful for agents that want to hand the user a viewer URL without paying the cost of `read_node`.

#### Changed

- **MCP instructions audit** — drop false `search_nodes` `_links` claim, remove redundant Links section, complete the Tools list (6 tools were missing from the documentation section), ungate "search_nodes before grep" guidance for reader mode, document the messages section in `read_activity`, replace retired navigator example type.
- **Inline index previews sorted by recency** — the node detail page's inline index now sorts the combined file list by mtime so recently-edited unnumbered notes surface ahead of stale numbered files. The full index dialog still groups by ordered/unordered for taxonomy browsing.

### Graph

#### Added

- **`knowledge-layers` reference node** — tracks the 2026-04-08 memory-to-graph principle promotion audit. Six edges to destination nodes where principles were placed (dialogue-quality, agentic-substrate-inquiry, docs, evaluation-loop, metalogue-writing-pipeline, ecosystem-design-principles).
- **Annotation on `qino-os-mcp-frictions`** — documents the viewer link friction pattern where agents need a full `read_node` call just to get a URL, motivating the `get_viewer_link` tool above.

---

## [3.4.0] - 2026-04-09

### cf-monorepo-base

A new plugin for Cloudflare Workers pnpm monorepos that follow the `cf-monorepo-base` template pattern — TanStack Start frontend + Hono/tRPC backend + D1 + Drizzle + Vitest workers pool, with shared dependencies in `pnpm-workspace.yaml` `catalog:`. The plugin exists because maintaining a shared template across downstream repos over time is a different kind of work from writing app code — version drift accumulates silently across dozens of packages, breaking changes in `@cloudflare/*` packages need careful reading before bumping, and `^0.x.y` caret ranges turn passive `pnpm update` into a trap (a caret on a 0.x version only spans the patch segment, so `^0.8.71` never matches `0.9.0`, which means six minor versions' worth of breaking changes can accumulate unnoticed). That work wants a consultative, methodical companion, not a "run `pnpm update` and pray" script.

#### Added

- **dependency-steward agent** — interactive, consultative steward for the pnpm catalog. Surveys drift across every catalog entry, groups packages by ecosystem (namespace scope + shared `repository.url` from npm metadata — no hardcoded ecosystem lists, so the grouping stays accurate as ecosystems evolve), fetches CHANGELOGs per package, categorizes entries as breaking / bug fix / new feature / opportunity / skip against the consuming repo's stack patterns (discovered from `CLAUDE.md` and `.claude/rules/*.md` at startup), consults the user per bump, edits the catalog, runs `pnpm install` and `pnpm typecheck`, commits only with explicit approval. Writes new `DEBT-NNN` entries in `.claude/tech-debt.md` for deferred cross-major or breaking-minor upgrades. **One group per session** to keep commits bounded and the audit trail clean — if you want to work through multiple ecosystems, start a new session for each.
- **Safety invariants hard-coded in the agent prompt** — never `pnpm update` / `upgrade` / `add` (all updates happen via catalog edits); never bump `^0.x.y` across a minor boundary without showing the user the full CHANGELOG diff; never bump across a major boundary in-session (always propose as a DEBT entry); never commit without explicit user approval; never `git add -A` / `.` (stage by explicit path); never `--no-verify`. The agent refuses to violate these regardless of prompt contents.
- **README with planned additions** — the plugin is a home for future cf-monorepo-base template maintenance tooling: `template-sync-steward` (consultative template sync into downstream repos), `test-triage-assistant` (loader → mock → assertion dependency-order triage when a sync exposes pre-existing failures), reference docs for the catalog hygiene rule and `^0.x.y` semver gotcha that consuming repos can inline into their own `.claude/rules/`. None shipped in 3.4.0 — file an annotation on the `cf-monorepo-base` node in a consuming repo if you want one prioritized.

---

## [3.3.2] - 2026-04-09

### qino

A bundled-server + agent-prompt release fixing a drift in how agents refer to the qino-os viewer. The qino skill and other agents loading the plugin were fabricating bare workspace-root graph URLs like `http://localhost:4020/qinolabs-repo/graph` from scratch instead of using the scoped `_links` URLs returned by `read_graph` / `read_node` / `search_nodes`. Fabricated URLs drop the query parameters (`?at`, `?highlight`, `?section`) that narrow the view, so they rendered every node on disk under the graph's `nodesDir` as a flat catalog — unusable as an orientation surface. The fix lands in both the agent prompt and the MCP server instructions so it reaches all agents that touch qino-os, not just the qino skill.

#### Fixed

- **Agents no longer fabricate graph viewer URLs** — the qino-os agent prompt (`plugins/qino/agents/os.md`) gains an explicit "On URL references" section placed before "On read-aloud requests" that mandates the use of `_links.self` / `_links.nodes[id]` from the most recent `read_graph` / `read_node` / `search_nodes` tool response and forbids URL construction by concatenating the base with a workspace or node ID. If no tool response is in context, the agent is instructed to run the appropriate read tool first or describe the target in prose without a link — no guessing.
- **MCP initialize instructions reinforce the same rule** — the Viewer and Links sections in `mcp-instructions.ts` (bundled server) now explicitly name the failure mode: a bare workspace root like `/qinolabs-repo/graph` renders every node on disk rather than a curated slice, because `readGraph()` walks the filesystem under `nodesDir` instead of honoring the `graph.json` `nodes` registry. Both sections point agents at the `_links` URLs with their scoping query parameters (`?at`, `?highlight`, `?section`) as the correct pattern. This reaches every agent connecting to the MCP server, not just the qino skill's os agent.
- **Context** — fix originated in `qinolabs-repo` iteration 36 phase 1 (`b2a5e9d5`), which also deferred a larger structural gardening pass after discovering that moving node directories between graphs cascades into ~18 edge-target rewrites across three git repositories. See `implementations/qino-os/content/36-orientation-layer-gardening.md` and proposal annotation 004 (`implementations/qino-os/annotations/004-node-move-cascades-edge-rewrites.md`) for the architectural finding about `readGraph()` filesystem discovery and the next gardening pass's prerequisites.

---

## [3.3.1] - 2026-04-08

### qino

A small bundled-server-only release that closes the discoverability gap on qino-os: agents loading the plugin now get explicit guidance on when to reach for the graph tools ambiently — not just when the qino skill activates. Plus two stale references in the MCP instructions get refreshed.

#### Changed

- **MCP instructions: ambient-use guidance** — the qino-os MCP server's `initialize` instructions now include a "When to reach for qino-os" section establishing the tools as ambient (available in every session that loads the plugin, not just qino-skill-routed conversations) and naming the three behaviors worth nudging: `search_nodes` before filesystem grep when given a node by name, `read_node` for a specific node's full context (story + content + neighborhood + signals in one call), and `write_annotation` for observations worth keeping (a tension, a connection, a proposal for the next iteration). Includes the temporal asymmetry framing: *the conversation is ephemeral, the graph is durable*. Section is gated on `mode === "full"` so read-only consumers don't see write-tool guidance for tools they don't have. Adds ~140 tokens to the per-session initialize cost.
- **Stale MCP instruction references refreshed** — the Orientation section no longer mentions "active navigators" (retired at v3.2.0); replaced with the actual `read_activity` section list (workspaces, recent changes, action items, arcs) and `read_node on a deck node` as the entry-point pattern. The Protocol section's edge-type example moves from `'curates' for view membership` (views unwired at v3.2.0) to `'composes' for deck membership` (`composes` is the current system-reserved edge type backing deck member references). The trailing `"Views are curated attention subsets of a graph"` sentence is dropped.

### Documentation

#### Changed

- **Two follow-up commits from the v3.3.0 evening session ride along** — `d9bb7d0` (the proposal annotation on `gesture-review` capturing two debts: modernize attune/compare agents, rename `references/dev/`) and `7aa541a` (executes Debt A: rename `references/dev/` → `references/build/` to match the v3.2.0 agent rename, with 11 callsite updates across `build.md`, `iteration.md`, and `new-app.md`). Both are mechanical or organizational; no plugin behavior changes from them.

---

## [3.3.0] - 2026-04-08

### qino

The bundled qino-os server and viewer absorb five iterations (31–35) of upstream work between v3.2.0 and now. What this means for a practitioner: decks stopped being a parallel draft layer and became first-class graph nodes, deck signal dots switched from a calendar-based metric to a living delta tied to actualization, the graph started bumping node timestamps only when content actually changes, timestamps became precise enough to not stamp yesterday at 1am, and agents got a cheap way to tell whether a cached node read is still fresh.

#### Added

- **Deck deletion** — hover-revealed delete affordance on pinned deck tiles, with confirmation dialog. Decks are first-class graph nodes from the moment they're created, so deletion uses the regular `deleteNode` path instead of a special draft layer (iter 31).
- **`delete_node` MCP tool + DELETE `/api/nodes/:nodeId`** — node deletion exposed as a first-class operation via MCP and HTTP (iter 31).
- **Content recency auto-bump** — the file watcher now bumps `node.json`'s `updated` field automatically when content bytes actually change, using a content hash to distinguish real edits from git-checkout mtime churn. Startup scan seeds missing `contentHash` fields across every node without false bumps. This is the principled revisit of iter 29's rejected file-watcher option — the content hash was the missing primitive (iter 32).
- **`scan-stale-nodes` audit script** — read-only script that reports nodes whose content files are newer than `node.json`'s `updated`. Supports `--with-git` to use commit dates instead of filesystem mtimes, filtering git-operation noise (validated on qinolabs-repo: 62 mtime candidates collapsed to 1 real drift). Complementary to iter 32's preventive approach.
- **`read_node_fingerprint` MCP tool + `revision` envelope** — a ~150-byte freshness check plus `contentHash` (per-node) and `workspaceRevision` (per-workspace) on every `read_node` / `read_graph` response. Agents can reuse earlier reads when content hasn't changed. The os agent persona absorbs the reuse-and-freshness contract with an explicit post-mutation exception: always re-read after `write_annotation`, `touch_node`, or file edits (iter 33).
- **`kind: actualization` frontmatter discriminator** — `write_annotation` now accepts (and deck actualization requires) `kind: "actualization"` as a frontmatter field on annotations that serve as deck temporal anchors. Moves the machine discriminator from body prefix (`## Actualization:`) to structured frontmatter, letting the viewer keep the human-readable header while the parser uses the reliable field. Without `kind`, the deck stays "never actualized" forever — the os agent reference flags this as an explicit footgun (iter 34 A).
- **Deck dots as actualization delta** — deck tile signal dots now count *open annotations since the deck's latest actualization marker* instead of a 7-day rolling window. Dots become a "may be worth revisiting" indicator that clears when actualization runs or the underlying annotations resolve, not when time passes. Never-actualized decks surface all open annotations as a "first reading needed" signal (iter 34 B).
- **Deck tile overflow indicator, tooltip, and deck-detail anchor** — tiles render `+N` after the dots when the delta exceeds the visible cap (eight-px tertiary weight so it qualifies without competing). Hovering a tile shows `"last actualized 14d ago"` or `"never actualized"`. The deck detail page displays the same anchor right-aligned next to the Doorway header, priming the practitioner at the moment they're about to run actualization (iter 34 C).
- **`migrate-actualization-markers` one-shot script** — idempotent migration that finds legacy body-prefix markers missing the `kind` field and adds it. Dry run across every real workspace found 0 candidates; kept as a safety net for markers from older qino-claude versions (iter 34 D).
- **ISO 8601 timestamps with local offset** — `updated`, `created`, and `resolvedAt` now write as full ISO 8601 with the host's local offset (e.g. `2026-04-08T00:29:37+02:00`) instead of UTC-sliced bare `YYYY-MM-DD`. The old pattern stamped yesterday for early-morning writes in any positive-offset timezone; with Asia travel ahead, the affected window expanded from ~2h in CEST to ~9h in JST. Parser still accepts legacy bare dates as local midnight — reads are backward compatible. New `src/shared/protocol-time.ts` module holds pure functions importable by server and UI. `touch_node` gains an `at` parameter for full-ISO override (iter 35).

#### Changed

- **Decks are first-class graph nodes from creation** — the draft-then-promote two-layer pattern is gone. `.qino/decks.json` deleted; `deck-store.ts` removed; `promoteDeck` retired. `read_decks` synthesizes `DeckSummary[]` directly from `landing.deckNodes` enriched with story previews and resolved `composes`-edge member refs. `useDeckDrafting` → `useDeckCreation` with a smaller surface (`landing-route` loses ~80 lines). `read_decks` MCP tool description rewritten for the new shape (iter 31).
- **Deck tile cosmetics** — uniform sizes across all pinned decks, "threads" wording dropped, cross-workspace `memberCount` flowing through the landing route, dismissable delete dialog, improved error display. Signal dots now center below the title with `mt-2.5` separation instead of left-hugged `items-start` crowding (iter 31 followups + fbe403fc).
- **`NavigatorEntry` → `DeckNodeEntry`** — type rename to reflect that decks superseded navigators at v3.2.0 (iter 31).
- **Deck actualization anchor discovery** — the os agent's `deck-actualization.md` reference now looks for `kind: actualization` in annotation frontmatter instead of `## Actualization:` in the body title. The body still carries the human-readable header; the frontmatter carries the machine discriminator (iter 34 A).
- **Node detail inline index** — now sources from numbered content files first, falling back to unnumbered files only when no numbered files exist. Previously the 6-item slice buried recent iteration files (e.g. `80-`, `81-`, `82-.md`) behind unnumbered grouped content (fbe403fc).

#### Removed

- **`.qino/decks.json`** — the draft-layer storage is gone; decks live in the graph as nodes from creation (iter 31).
- **`deck-store.ts` and `promoteDeck`** — the promotion pipeline is gone along with the draft layer (iter 31).

### Documentation

#### Changed

- **Single-source plugin versioning** — per-plugin `version` fields removed from both `marketplace.json` files. Plugin versions live exclusively in `plugins/<plugin>/.claude-plugin/plugin.json`. Prevents the silent-override trap the Claude Code docs warn about (*"the plugin manifest always wins silently, which can cause the marketplace version to be ignored"*). The top-level `metadata.version` in `.claude-plugin/marketplace.json` (catalog version) stays. `release.md` and `CLAUDE.md` updated to document the convention and the version-keyed cache behavior that makes post-launch version bumps load-bearing.
- **CLAUDE.md slimmed to non-derivable facts** — dropped from 161 to 40 lines by removing stale catalogs (plugin list, repository tree, per-plugin agent/workflow enumerations that had already drifted at v3.2.0 by still referencing the retired `concept`/`dev`/`research` agents and 17 deleted workflows). What survives: the Plugin Versioning section and the qino-os bundle rebuild procedure — both carry institutional knowledge not discoverable from the filesystem. The opening framing sets the rule for future edits: README is the front door for humans (philosophy, install, feel); CLAUDE.md is its complement, carrying operational facts an agent cannot derive by reading the filesystem.

---

## [3.2.0] - 2026-04-07

### qino

#### Added

- **Workspace setup workflow** — "set up a workspace" or `/qino setup` walks the user through workspace creation as a real conversation; detects code-vs-ideas orientation, surfaces the together-or-separate decision for software projects with honest tradeoffs, and calls `init_workspace` with the right `repoType` and optional `nodesDir` (critical for implementation workspaces that live inside existing codebases with conventional directories like `implementations/`)
- **`nodesDir` in graph.json** — workspaces can now configure where node directories live; defaults to `nodes/`, but implementation workspaces inside existing codebases can use e.g. `implementations/` without silent "graph looks empty" failures
- **Plugin-level reference documents** — `references/deck-actualization.md`, `references/ecology-lenses.md`, and `references/experiment-methodology.md` extract specialized knowledge the os agent consults on demand instead of carrying it all in persona
- **Protocol workspace at repo root** — qino-claude now tracks its own work as a qino-protocol graph; the gesture-review node records the architectural cleanup that became this release, and the qino-os-mcp-frictions node captures MCP graphPath/cache/README inaccuracies worth resolving in future qino-os iterations
- **Read-aloud routing** — "read this to me", "read this aloud", or "narrate this" routes through the os agent, which presents the viewer deeplink for the node holding the content; the viewer's built-in TTS handles playback with "Read aloud" + "Audio summary" options and pause/resume controls in the navbar. Replaces the dedicated speech plugin

#### Changed

- **Two agents, not three** — `concept` → `os` (the qino-os MCP interface, primary conversational surface) and `dev` → `build` (implementation work); `research` retired and absorbed into the os agent persona plus the experiment-methodology reference. Agent names now reflect what they actually do, not historical workspace types
- **os agent persona rewritten** — full rewrite (774 → 252 lines) centered on MCP tool fluency; behavioral principles for arrival, exploration, capture, deck actualization, concept creation, inquiry, ecology lenses, annotation, and bug filing are absorbed directly into the persona instead of scattered across workflow files
- **Skill routing simplified** — `SKILL.md` reduced from 10 routing tables to 3 paths: build intent spawns the build agent, setup intent runs the setup workflow through the os agent, everything else is os agent inject mode
- **Captures are now nodes** — captures are created via `create_node` with type `capture`; the flat-file `.qino/captures/` convention is gone. Status `composted` replaces the old `notes-archive.json` pattern
- **Ecology tests → ecology lenses** — renamed for consistency with voice lenses and the broader ecosystem vocabulary; lens framing better fits how the test workflow is actually used (a way of seeing, not a pass/fail check)

#### Removed

- **17 workflow files** — `home`, `explore`, `capture`, `orientation`, `lab`, `bug`, `test`, `concept-init`, `research-init`, `concept-setup`, `dev-setup`, `research-setup`, `workspace-init`, `navigate`, and the `protocol/` duplicates all dissolved into os agent persona + MCP tool calls. These workflows procedurally reimplemented what qino-os MCP provides as structural features (`read_activity`, `read_node`, `create_node`, `write_annotation`); keeping them as files just added drift risk
- **Arc workflows** — `arc`, `arc-open`, `arc-link`, `arc-close` retired; arc work moved to qino-lingo tooling
- **Attune / compare / import workflows** — stale or redundant; the Compare/Attune capabilities are paused pending a graph-native redesign
- **Legacy concept/research references** — `concept-spec.md`, `design-philosophy.md`, `manifest-project-spec.md`, `revisions-guide.md`, `arc-spec.md`, `research-spec.md` removed; the manifest-era knowledge they encoded either lives in the os agent persona now or has been retired along with the manifest format
- **`references/templates/` scaffolding** — 33 files of pre-protocol workspace skeletons (concepts, research, implementation, workspace templates); workspace setup goes through `init_workspace` now, not file copying. The templates had also silently drifted from their canonical source files — exactly the duplication hazard the cleanup was meant to address
- **`plugins/speech/`** — superseded by qino-os's built-in `speak_text` MCP tool and the viewer's TTS controls; now that read-aloud routes through the os agent to the viewer, the dedicated plugin was redundant
- **17 archived tools** (`tools/archived/`) — dev-assistant, design-sprint, qino-attune, qino-concept, qino-dev, qino-eval, qino-lens, qino-relay, qino-research, qino-scribe (three versions), qino-universal, qino-util, qino-world, updater — pre-plugin-architecture code kept for reference too long

### design-adventure

#### Changed

- **Marked paused, pending graph-native redesign** — seven-perspective design exploration is kept in the marketplace as a reminder, but the current implementation predates the graph-native protocol and needs to be rethought to work with the graph instead of alongside it

### Documentation

#### Changed

- **README rewrite (protocol-as-center framing)** — qino-os now presented as the active environment, not just an installation step: type hints, config-as-vocabulary, ecological design, workspace archetypes, deck concept, natural language interaction. Gestures reframed as invisible patterns the os agent recognizes rather than named commands. Claims verified against implementation via sub-agents
- **Companion Repos section** — qino-lingo and related research/evaluation repositories separated from core plugin documentation so they don't confuse installation
- **Deep Work section hedged** — Compare and Attune explicitly marked `(paused, pending graph-native redesign)`

#### Removed

- **Speech section** — redundant with qino-os's built-in TTS; install block no longer references the speech plugin

---

## [3.1.0] - 2026-04-05

### qino

#### Added

- **Bundled qino-os MCP server + viewer** — the qino plugin now ships a self-contained graph server and browser UI at `localhost:4020`; no separate installation needed — it starts automatically when the plugin is active
- **Deck actualization workflow** — "read this deck", "actualize [deck]", or `/qino deck [name]` reads a session deck and actualizes its threads against current graph state; skips actualization when no delta exists
- **Graph-aware agents** — agents now read the node neighborhood on arrival: signal awareness (open annotations on current node), edge context, and no-relationship mode when a node has no connections yet
- **Protocol spec: edges in node.json** — edges can now be declared directly in `node.json` alongside identity; `graph.json` edges become a computed index assembled from all node-level edge arrays; adds `label`, `weight`, and `created` fields
- **Structure decision guide** — new reference helping agents choose between edges, sub-graphs, and content files for structuring material

#### Changed

- **Graph edge discovery replaces config paths** — workspace resolution now uses `"concept grounds"` edges in `graph.json` instead of `conceptsRepo`/`researchRepo`/`implementationRepo` fields in `qino-config.json`; research workspace discovery falls back to common sibling locations (`../qino-research`)
- **qino-os viewer** — signal panel with recency grouping, collapsed agent notes with dialog detail, NavIslands workspace navigation, landing page layout fixes

### qino-prose

#### Changed

- **Research workspace discovery** — scribe-prep and transmit workflows now discover research workspaces via sibling directory convention instead of `researchRepo` config field

### Documentation

#### Added

- **qino-os installation section in README** — documents the bundled MCP server and graph viewer that ships with the qino plugin
- **Figure/figure thread terminology** — README updated to use current domain language (figure as local presence, figure thread as cross-context identity pattern)

---

## [3.0.0] - 2026-03-16

### qino

#### Added

- **Lab workflow** — UI-mediated development through qino-lab; activate with "use the lab" or "lab mode" to annotate the graph in real-time as work happens; findings, proposals, and tensions appear in the browser at `localhost:4020` while conversation continues in chat
- **Autonomous grant mode** — "research this autonomously" lets the agent work at natural breakpoints while surfacing findings via graph annotations
- **Bug filing workflow** — "file a bug" or `/qino bug` creates `finding` type nodes in the implementation graph with observed/expected behavior, key discriminator, investigation notes, and handover context for future sessions
- **Protocol references** — unified `protocol.md` for agent consumption (operations-first ordering), `information-model.md` distinguishing structure vs trail, and expanded `protocol-spec.md` with full data model
- **Proposal awareness in dev agent** — before planning iterations, dev agent checks for open proposal annotations accumulated from prior sessions
- **Structured decision UI** — 11 decision points across workflows (routing disambiguation, navigator selection, composting triage, concept sync, drift recognition, iteration planning) now use AskUserQuestion for clearer branching; conversational workflows (orientation, arc, capture, compare) intentionally unchanged

#### Changed

- **Graph-native navigators** — navigators are now graph nodes (type: `navigator`) managed through MCP tools (`read_node`, `create_node`) instead of standalone markdown files; routing, creation, and session logging all work through the graph
- **Captures as independent records** — captures are now flat files at `{workspace}/.qino/captures/` instead of graph nodes; lighter weight for raw thinking, pull-based composting into the graph when ready
- **Protocol-aware skill routing** — workspaces with `protocol: "qino"` in `.claude/qino-config.json` automatically route home, capture, explore, and dev workflows to graph-native versions; dev-init and dev-work now have protocol-specific workflows with legacy versions removed
- **Dev workflows use graph.json** — iteration tracking and app registration now read/write `graph.json` instead of legacy `manifest.json`
- **Plugin structure aligned to Claude Code skill discovery** — SKILL.md files moved into `skills/{name}/SKILL.md` with colocated workflows

### qino-prose

#### Changed

- **Structured decision UI** — key workflow decision points now use AskUserQuestion
- **Plugin structure aligned to Claude Code skill discovery**

### qino-art

#### Changed

- **Plugin structure aligned to Claude Code skill discovery**

### design-adventure

#### Changed

- **Plugin structure aligned to Claude Code skill discovery**

### Documentation

#### Added

- **Lab section in README** — collaboration surface documentation with screenshots showing graph view, node detail, and root workspace; explains protocol structure, signal types, navigators, and views
- **qino-lab screenshots** — root view, graph view, and rich node detail images

#### Changed

- **Marketplace metadata** — source format updated to match official plugin schema
- **Installation section** — plugin listing now uses table format

---

## [2.1.0] - 2026-02-01

### qino

#### Added

- **Navigator workflow** — living orientation documents for cross-cutting possibility spaces; activate with "use the active navigator", "navigate [territory]", or "map this concept"; navigators map terrain with meaning, carry reading order, track open questions, and accumulate session logs
- **Navigator routing in SKILL.md** — navigation signals now route to `qino:dev` agent with spawn mode for heavy reading and terrain mapping

#### Changed

- **Testing guidance strengthened** — dev workflow now explicitly requires writing tests for new behavior (especially AI generation, orchestration logic, service methods); "Test Before Moving On" clarified to mean both `pnpm test` and manual verification
- **Iteration template** — added note that tests written during an iteration should pass before moving on
- **Stale arc vocabulary fixed** — corrected outdated terminology in arc-related workflows
- **Workspace init simplified** — streamlined Getting Started guidance and fixed command issues

### qino-prose

#### Fixed

- **Reader journey guide** — minor correction in transmission reference

### Documentation

#### Changed

- **README rewritten** — major overhaul focusing on territory over mechanics; qinoOS section rewritten to show what each space feels like; consolidated story sections; enhanced ecological testing descriptions
- **Marketplace metadata** — added `marketplace.json` with owner and version tracking

---

## [2.0.0] - 2026-01-18

### Major: qinoOS Distribution System

qino now includes a complete operating system for developing ideas — **qinoOS**. Instead of manually forking templates, one command scaffolds coordinated workspaces.

#### qino

##### Added

- **qinoOS workspace scaffolding** — `/qino init workspace` creates coordinated multi-repo workspaces with one command
- **workspace-init workflow** — programmatic workspace creation with type selection (minimal/standard/full), git initialization prompts, and progressive setup support
- **Workspace awareness in all setup workflows** — concept-setup, dev-setup, and research-setup now detect parent workspace and register themselves automatically
- **Template repository foundation** — reference templates in `references/templates/` power both GitHub template repos and skill scaffolding
- **Active arc workflows** — arc-open, arc-link, arc-close for tracking emergence across sessions
- **Facets directory support** — concepts can now organize explorations in `facets/` subdirectory
- **Ecosystem directory structure** — support for cross-cutting patterns in `concepts-repo/ecosystem/`
- **Repository conventions reference** (`references/dev/repo-conventions.md`) — documents structural patterns for implementation, concept, and research repositories; uses convention over configuration to avoid path drift

##### Changed

- **Progressive setup model** — start minimal (concepts only), add repos later (research, implementations); skill detects existing structure and offers enhancement
- **Dual-mode welcome messages** — workflows show different messages for standalone vs workspace-coordinated contexts
- **Convention over configuration** — repo-conventions.md documents structural patterns; agents verify via filesystem instead of hardcoded paths
- **Template copying pattern** — all setup workflows copy from single source (`references/templates/`) instead of recreating structure manually
- **Git initialization philosophy** — all workflows prompt user with recommended default (Y/n) instead of forcing or skipping
- **Reference-based architecture** — agents and workflows reference ecosystem documentation (repo-conventions.md, template-guidance.md) instead of duplicating structure knowledge
- **Dev workflow alignment** — `dev-work.md` and `dev-init.md` workflows now reference ecosystem documentation structure (implementations/docs/), learnings capture patterns, and template guidance
- **Dev agent documentation awareness** — `dev.md` agent now reads repo-conventions.md for structure resolution; uses conventions + filesystem verification instead of hardcoded paths
- **Generic template paths** — workflows use `.claude/references/qino-dev/templates/` instead of machine-specific paths for portability
- **Cross-app pattern guidance** — dev-work workflow includes guidance for when to create ecosystem documentation in implementations/docs/

#### Documentation

##### Changed

- **README reframed with qinoOS introduction** — "Get Started" section added after philosophy (line 88); shows `/qino init workspace` command before deep ecosystem explanation
- **Progressive disclosure** — flow is now: philosophy → quick start → ecosystem (grounded in actual directories) → tools → installation reference
- **Directory structure shown** — concrete workspace tree displayed alongside conceptual diagrams
- **Config files explained as auto-created** — workspace-config.json and qino-config.json described as created during setup, not manual configuration
- **qinoOS branding** — consistent use of "qinoOS" (not "qino-os") throughout
- **Ecosystem section renamed** — "An Ecology of Mind: The Ecosystem Map" → "qinoOS: An Ecology of Mind"

### qino-prose

#### Changed

- **Agent documentation refinements** — scribe-prep, scribe-prose, scribe-editorial, relay-prose, relay-editorial reference improvements

### qino-art

#### Changed

- **Workflow documentation improvements** — all visual content workflows updated for clarity

---

## [1.1.0] - 2026-01-14

### qino

#### Added

- **Hybrid execution modes** — workflows now execute in one of two modes: *inject* (dialogue workflows run in main conversation with persona principles) or *spawn* (synthesis workflows run in isolated subagent). Dialogue stays natural; heavy work stays contained.
- **Draft-revision workflow** — concept exploration now separates working state from settled state. Explore creates a draft; original concept.md is preserved. User always chooses when to settle. Revisions archive snapshots in `revisions/YYYY-MM-DD-NNN.md`.
- **Drift signals documentation** — new reference documenting how the dev agent recognizes concept-level changes during implementation work

#### Changed

- **Home workflow** — now oriented around anchor principles: orientation, repair, and confidence. Best-effort recent activity via git + manifest. Never asks "what do you want to do?" — always receives.
- **Orientation workflow** — invitation-first approach. Offers genuine engagement before jumping to task.
- **Arc workflow** — shifts from form-filling to dialogue-based gathering. Uses internal lenses for scanning. Proposes settling point, follows resonance. Includes transcript awareness for compacted conversations.
- **Explore workflow** — now draft-aware with settling flow. Substantial work triggers draft creation.
- **Test workflow** — improved grounding with ecology-based testing approach

### Documentation

#### Changed

- **README Figure section** — aligned with evolved domain language: "identity is resonance, not reference." Examples now show figures as emergent patterns, not stored forms.
- **Ecology table** — Figure focus changed from "Shape & boundary" to "Resonance"
- **CLAUDE.md** — updated to reflect hybrid execution architecture

---

## [1.0.2] - 2026-01-08

### qino

#### Added

- **Momentum detection** — skill now detects when conversation already carries energy and direction; passes MOMENTUM block to agents with what user has already surfaced; agents skip alive-thread questioning when momentum exists
- **Momentum check in explore workflow** — before standard flow, explore checks for momentum and goes directly to proposing integration when user has already shown what's alive

#### Changed

- **Agent naming simplified** — dropped `-agent` suffix for cleaner invocation: `qino:concept`, `qino:dev`, `qino:research` (was `qino:concept-agent`, etc.)
- **Agent files renamed** — `concept-agent.md` → `concept.md`, `dev-agent.md` → `dev.md`, `research-agent.md` → `research.md`

### Documentation

#### Changed

- **README and CLAUDE.md** — updated for plugins-based architecture

---

## [1.0.1] - 2026-01-07

### qino

#### Fixed

- **Agent workflow execution** — agents now properly read and follow workflow files with dialogue phases; previously agents would skip dialogue and rush to implementation
- **CRITICAL section in all agents** — concept-agent, dev-agent, and research-agent now have explicit instructions to read workflow files and respect WAIT points

#### Added

- **dev-work workflow** — new workflow for "work on [app]", plan iterations, and build intents

#### Changed

- **Agent naming simplified** — agent files renamed from `qino-*-agent.md` to `*-agent.md` (e.g., `concept-agent.md`); internal names and subagent_type references updated to match (e.g., `qino:dev-agent` instead of `qino:qino-dev-agent`)
- **SKILL.md agent execution pattern** — added explicit instructions that workflows must be executed by spawning agents, not running directly in main conversation

### Architecture

#### Removed

- **Manifest system** — `tools/manifest.json` and `scripts/sync-manifest.sh` removed; plugins are now self-contained and don't need a central registry
- **Duplicate tools/ directories** — `tools/{qino,qino-art,qino-prose,design-adventure,fabric-reference}/` removed; `plugins/` is now the single source of truth for active tools
- **Outdated sync commands** — removed `sync-dev-assistant.md` and `sync-design-sprint.md`

#### Changed

- **Release command** — updated to discover plugins from `plugins/` directory instead of manifest
- **Add-command and Verify commands** — updated for plugins-based architecture

---

## [1.0.0] - 2026-01-07

### Breaking Changes

This is a major architecture shift from command-based to skill-based interaction.

- **Skills replace commands** — tools are now described by what they do, not what you type; routing happens through natural language intent
- **Plugin marketplace** — tools now install via marketplace; the updater and manual file copying are deprecated
- **Consolidated tools** — many individual tools merged into unified skills (see below)

### Architecture

#### Added

- **Natural Language Skill System** — describe what you want; SKILL.md files route intent to workflows
- **Plugin Marketplace Infrastructure** — `plugins/` directory with standardized distribution format
- **SKILL.md pattern** — each tool's skill file maps user intent to specialized workflows

### qino (Unified Skill)

Consolidates: qino-concept, qino-dev, qino-research, qino-universal

#### Added

- **Unified routing** — single skill handles concept exploration, dev implementation, research inquiry, and universal commands (home, capture, test, attune, compare, arc)
- **20 workflows** — arc, attune, capture, compare, concept-init, concept-setup, dev-init, dev-setup, explore, home, import, orientation, research-init, research-setup, test, and more
- **Orientation workflow** — context-aware ecology overview; shows where you are and what else exists; available from any workspace via "orient me" or "what can qino do"
- **Bidirectional discovery** — implementation workspaces can now discover concepts and vice versa

### qino-prose (Unified Plugin)

Consolidates: qino-scribe, qino-relay, qino-lens into a single self-contained plugin

#### Added

- **Chronicle, transmission, and lens capabilities** — one plugin for all prose-related work
- **8 workflows** — chapter, survey, diagnose, rewind, visual-style, transmit, narrator, wanderer
- **Shared references** — lens sensitivities (wanderer, narrator, newcomer, student, companion) bundled within the plugin
- **Self-contained** — all internal references use relative paths; no cross-plugin dependencies

### qino-art

#### Changed

- **Warm Hand-Drawn Abstraction** — aesthetic aligned with qino ecosystem philosophy
- **Skill activation** — now activated through natural language ("create a visualization", "make a header image")
- **14 workflows** — mermaid, technical diagrams, taxonomies, timelines, frameworks, comparisons, annotated screenshots, recipe cards, aphorisms, maps, stats, comics, and general visualization

### design-adventure

#### Changed

- **Skill activation** — now activated through natural language ("explore this design challenge", "run a design adventure")

### Archived

The following tools have been archived to `tools/archived/`:

- **qino-concept** — functionality now in unified `qino` skill
- **qino-dev** — functionality now in unified `qino` skill
- **qino-research** — functionality now in unified `qino` skill
- **qino-universal** — functionality now in unified `qino` skill
- **qino-scribe** — functionality now in `qino-prose` skill
- **qino-relay** — functionality now in `qino-prose` skill
- **qino-lens** — references now in `qino-prose` skill
- **qino-util** — project-specific commands moved to `.claude/commands/`
- **updater** — replaced by plugin marketplace

### Migration

For existing installations:

1. **Remove old tools** — delete `.claude/commands/qino*/`, `.claude/agents/qino*/`, `.claude/references/qino*/`
2. **Install plugins** — use Claude Code plugin marketplace to install qino, qino-art, qino-prose, design-adventure
3. **Natural language** — instead of `/qino-concept:explore`, describe what you want: "let's explore this concept"

---

## [0.22.4] - 2026-01-05

### qino Relay

#### Added

- **Ecosystem concept marking** — mark ecosystem terms with `[display text](qino:concept/id)` syntax; readers see hoverable terms with shape (stable) + context (per-transmission)
- **Editorial Pass 6: Concept Coverage** — flags unmarked ecosystem terms for author review
- **concepts.md registry management** — transmit command now updates the concepts registry when new ecosystem terms appear
- **Concepts registry input** — prose agent receives available concepts for marking guidance

#### Changed

- **Lean manifest format** — `journal/manifest.json` now stores IDs only (not objects with prose); all context/essence lives in transmission frontmatter
- **Prose-only frontmatter** — transmission frontmatter contains prose only (arcs, threads, concepts with context); metadata (number, slug, title, date) now lives in manifest
- **relay_version tracking** — manifest includes `relay_version` field for version tracking
- **Architecture clarification** — manifest answers "where does X appear?" / transmission answers "what does X mean here?" / concepts.md answers "what is X?"

### Updater

#### Added

- **v0.22.4 migration guide** — documents lean manifest format change for existing journals

---

## [0.22.3] - 2026-01-04

### qino Relay

#### Added

- **Encounter Mode** — the Student now encounters arc material rather than just translating it; reader witnesses the encounter through texture shifts, dialogue with phrases, and inhabited edges
- **Source moments** — `source-moments.md` reference for working with specific passages that have their own voice
- **Being Affected** — relay-prose and relay-editorial now assess whether the Student is genuinely affected by material, not just processing it

#### Changed

- **Phrase syntax in transmissions** — specific patterns for encountering phrases ("'Meaning-searching versus meaning-finding.' There's something in that hyphen...")
- **Inhabited coda** — "Where I Am Now" section now requires genuine stops rather than marked openness
- **Reference paths** — all cross-references now use `.claude/references/` prefix for correct resolution in target workspaces

#### Fixed

- **Prose coda template** — relay-prose agent now uses prose coda (staying in material) instead of structured labels that contradicted spec

### qino Scribe

#### Fixed

- **Reference paths** — all references to qino-lens and qino-scribe files now use `.claude/references/` prefix

### qino Util

#### Fixed

- **Reference paths** — template references now use `.claude/references/` prefix

### Updater

#### Added

- **Bash sync script** — `sync-qino-tools.sh` replaces ~35 tool invocations with a single deterministic script; handles manifest parsing, version comparison, file copying, and -dev suffix marking

#### Changed

- **Simplified command** — `/update-qino-tools` now bootstraps and runs the script rather than orchestrating file-by-file

---

## [0.22.2] - 2026-01-04

### qino Lens

#### Added

- **Student lens** (`references/student.md`) — reusable sensitivity authority for reader companionship; extracted from qino-relay as a shared lens alongside wanderer, narrator, newcomer, and companion

#### Changed

- **Lens table in README** — now documents all five lenses with their sensitivities and consumers

### qino Relay

#### Added

- **craft.md** — transmission-specific craft guidance: variation across transmissions (openings, structures, closings), pacing through structure, returning to moments, coda freshness, diagnostic questions
- **Material Sensitivity** — relay-prose now adjusts posture based on arc type: conceptual (more grounding), technical (show stakes), personal (more presence), connection (show before name)
- **Pattern Detection** — relay-editorial Pass 4 catches phrase repetition, move repetition, questions resolving too fast, and missing presence

#### Changed

- **Student voice extracted to qino-lens** — voice.md is now a thin wrapper referencing `qino-lens/references/student.md`; relay-specific guidance (threading, closings) remains
- **Coda made optional** — "Where I Am Now" section is now optional emphasis, not required summary; skip if body closes itself
- **Companion moves with variety** — voice guidance now emphasizes "one use maximum per transmission" for characteristic phrases; includes "when NOT to" guidance for each move

---

## [0.22.1] - 2026-01-04

### qino Relay

#### Changed

- **student.md structure documented** — each section now has explicit format, flow-to destination, and lifecycle guidance; clarifies which sections appear in transmission codas vs prose agent context only

---

## [0.22.0] - 2026-01-04

### qino Concept

#### Added

- **`:setup` command** — one-time workspace scaffolding (previously what `:init` did)
- **`:init` command for concept creation** — create a new concept from an impulse or name; asks for real-world impulse then generates the concept with appropriate ID prefix (qino-, app-, cli-, tech-, sys-)
- **Arrival surface in `:explore`** — visible grounding box shows concept state, impulse, held threads, and connected notes before asking "what feels alive"

### qino Dev

#### Added

- **`:setup` command** — one-time workspace scaffolding; creates `implementations/` structure and config
- **Grounding surface for concept-linked apps** — visible box showing essence, surfaces, and smallest version when starting from a concept

#### Changed

- **`:init` now creates apps** — requires `:setup` first; works with or without concept link

### qino Research

#### Added

- **`:setup` command** — one-time workspace scaffolding for research; creates `inquiries/`, `qualities/`, `arcs/` structure

#### Changed

- **`:begin` renamed to `:init`** — consistent naming pattern across namespaces

### qino Universal

#### Changed

- **Command references updated** — `/qino-research:begin` → `/qino-research:init` across `:home`, `:arc`, and `:capture` commands

### Breaking Changes

- **Command naming standardization** — each namespace now follows `:setup` (workspace) + `:init` (create item) pattern
  - `/qino-concept:init` (workspace) → `/qino-concept:setup`
  - `/qino-dev:init` (workspace + app) → `/qino-dev:setup` + `/qino-dev:init`
  - `/qino-research:begin` → `/qino-research:init`
- See `tools/updater/migrations.md` for migration guide

---

## [0.21.0] - 2025-12-30

### qino Concept

#### Added

- **`implementation.md` as concept companion** — technical conceptual notes now live alongside `concept.md`; concept.md holds user experience (how it feels), implementation.md holds system shape (how it works); same alive-thread approach applies to both

#### Fixed

- **Origins boundary** — explicit prohibition on reading origin files (`concepts/<id>/origins/`) unless user explicitly engages with a held thread offering; the `held_threads` index exists so the agent can offer without reading — theme is enough to ask "does that still have warmth?"

### qino Relay (New Tool)

#### Added

- **Research transmissions through the Student's voice** — share meaningful findings in a voice that walks alongside readers, helping them approach demanding material with curiosity and delight
- **`/qino-relay:transmit`** — create a research transmission from specific arcs; generates Student-voiced prose with reader journey notes
- **Reader Journey Notes** — instead of a full prep layer, relay uses reader journey notes: what readers won't know, will struggle with, would ask; the prose agent sees everything plus these notes
- **Two-agent architecture** — `relay-prose.md` (voices arc material through the Student) and `relay-editorial.md` (reviews voice integrity and reader-companionship)

#### The Student's Evolution

The Student has evolved from "genuine uncertainty" (v0.20.0 qino-journal concept) to "reader companionship":
- No longer pretending not to know — they *have learned* the material
- Walks alongside readers encountering research, not alongside researchers learning
- Remembers what it was like not to know, and voices that remembered uncertainty for the reader
- Creates bridge through questions, not gap through uncertainty

| The Wanderer | The Student |
|---|---|
| Knows more than they say | Remembers what it was like not to know |
| Creates gap through silence | Creates bridge through questions |
| Reader recognizes what's unsaid | Reader feels accompanied |

#### References

- `references/qino-relay/voice.md` — Student's voice patterns
- `references/qino-relay/student-guide.md` — how the Student works
- `references/qino-relay/transmission-format.md` — format specification
- `references/qino-relay/reader-journey-guide.md` — reader journey prep guide

### Breaking Changes

- **qino-journal renamed to qino-relay** — `/qino-journal:transmit` → `/qino-relay:transmit`

---

## [0.20.0] - 2025-12-29

### qino Util (New Tool)

#### Added

- **Development utilities for tool authors** — new tool to automate the workflow of adding commands and detecting drift
- **`/qino-util:add-command`** — guided workflow for adding a new command with optional agent scaffolding; auto-updates README, syncs manifest, offers version bump
- **`/qino-util:verify`** — detect drift between files, manifest, and READMEs before releases; catches manifest entries pointing to missing files or commands missing documentation

### qino Research

#### Changed

- **Restructured to three research types** — explorations → inquiries, calibrations → qualities, experiments/graduation removed
- **`/qino:arc` command added** (in qino-universal) — captures emergence patterns: how inquiry moved through the ecosystem, what touched what, what crystallized
- **Scribe integration** — research arcs can now inform chapter prep when `researchRepo` is configured; reveals what inquiry was happening alongside code changes

#### Removed

- **`/qino-research:experiment`** — removed (controlled experiments pattern deprecated)
- **`/qino-research:graduate`** — removed (graduation to concepts now happens through notes)

### qino Scribe

#### Changed

- **Research arc integration** — scribe-prep agent now queries research arcs by date range; if arcs overlap with chapter commits, their context can inform scene seeds and world behavior
- **Prep checkpoint enhanced** — inquiry context line added when research arc illuminates the period being chronicled

#### Removed

- **success-patterns.md** — content previously merged into voice.md (cleanup)

### qino Universal

#### Added

- **`/qino:arc [title]`** — capture emergence patterns in research workspace; conversational gathering of chain, essence, span, and related artifacts

#### Changed

- **`/qino:capture` enhanced** — improved routing and context detection
- **`/qino:home` enhanced** — better context awareness across repo types

---

## [0.19.0] - 2025-12-26

### qino Scribe

#### Added

- **Visual style configuration** — new `visual-style.md` file for author-controlled image aesthetics; structured frontmatter (style, fidelity, palette) plus prose sections (direction, references, avoid); replaces AI-distilled style guessing with intentional aesthetic choices
- **Visual style command** (`/qino-scribe:visual-style`) — interactive creation of visual-style.md with guided prompts for rendering approach (cinematic, illustrated, painterly, atmospheric, stylized), detail level, color philosophy, and artistic references
- **Visibility annotations** — world tokens can now include annotations like *(unspecified)*, *(glimpsed)*, *(partial)* to preserve narrative mystery in image generation; prevents the image system from visualizing deliberately mysterious elements as concrete objects
- **WIP directory naming** — chapter directories use NNN-wip during creation, renamed to NNN-slug after title is known; prevents guessing at slug before chapter content exists

#### Changed

- **Prep agent enhanced** — expanded instructions for disturbance layer and character analysis
- **Layers reference refined** — clarified checkpoint structure and world layer details

---

## [0.18.0] - 2025-12-25

### qino Scribe

#### Added

- **Editorial agent** — new `scribe-editorial.md` agent reviews prose output with complete separation from prep context; sees only the draft chapter file, evaluating execution on its own terms
- **Disposition configuration** — world hospitality is now configurable in world-seed.md via `disposition` field (hospitable, guarded, indifferent, hostile); moved from universal principle to world-specific setting
- **Diagnostic command** (`/qino-scribe:diagnose`) — assess system integrity after changes; checks seven categories: Specificity/Universality, Proportionality, Signal/Noise, Principle/Example Coherence, Agent Architecture, Terminology Consistency, Reference Authority
- **Calibration notes** — working document capturing craft devices discovered through prose exploration: Temporal Quality, Negative Space, Meaningful Gesture, Parallel Action, Restraint
- **Craft devices in voice.md** — five new craft techniques for rendering experience, with structure templates, quality markers, and ask questions
- **Chapter-level patterns** — Continuous Dream, Movement, Crowding/Leaping, World Presence, Balance of Modes, Rhythm; patterns for evaluating whole-chapter quality
- **Connection moments** — guidance for stranger encounters, shared attention, and unspoken recognition

#### Changed

- **Merged voice.md and success-patterns.md** — unified voice reference with line-level and chapter-level patterns, plus diagnostic questions
- **Editorial architecture clarified** — layers.md now reflects three-agent architecture (prep, prose, editorial) with clear context boundaries
- **Hospitality removed from principles** — disposition is now a world configuration, not a universal storytelling principle
- **Reference paths normalized** — agents now use consistent `references/qino-scribe/` paths

#### Removed

- **Archived scribe versions** — cleaned up `tools/archived/qino-scribe-command` and `tools/archived/qino-scribe-v1`
- **success-patterns.md** — content merged into voice.md

### qino Lens

#### Changed

- **Enhanced companion sensitivity** — richer guidance for world filtered through relationship, attention split between task and person
- **Enhanced wanderer sensitivity** — expanded examples for friction, consequence, and embodied presence

### General

#### Changed

- **docs/tools-overview.md rewritten** — updated for current tooling landscape

---

## [0.17.0] - 2025-12-23

### qino Scribe

#### Added

- **Setting Foundation** — structured YAML frontmatter in world-seed.md enables consistent image generation across chapters; 13 fields capture the world's visual vocabulary: genre, subgenre, scale, geography, era, architecture, lighting, technology, transport, flora, fauna, inhabitants, magic
- **foundation.md reference** — comprehensive guide to Setting Foundation fields with examples showing how explicit positive descriptions prevent image generation drift

#### Changed

- **Renamed theme.md to world-seed.md** — clearer name reflects its purpose: the seed from which the chronicle grows, not a theme to apply
- **First chapter initialization enhanced** — now includes Setting Foundation checkpoint where user reviews and confirms proposed foundation fields before chronicle creation
- **Migration path for existing chronicles** — when world-seed.md lacks frontmatter, chapter command prompts to add foundation fields based on existing prose

---

## [0.16.1] - 2025-12-23

### qino Scribe

#### Added

- **Story Lenses** — twelve lenses (Arrival, Journey, Return, Discovery, Confrontation, Crisis, Loss, Vigil, Ritual, Complication, Work, Gathering) that shape how the prose agent perceives for each chapter
- **Lens sensitivities** — each lens foregrounds specific qino-lens sensitivities with paths to reference files
- **Territories** — creative directions within each lens (e.g., The Arrival has "warmth before understanding", "invited deeper", etc.)
- **Theme as seed** — theme.md is generative grammar, not container; chronicle develops its own life with new locations and characters
- **Newcomer's Eyes** — World Layer now captures "what a newcomer would notice that locals walk past"
- **Strangeness field** — prep.md and checkpoints now include the world's particular quality

#### Changed

- **Prose agent receives theme.md** — now reads both prep.md (constraint) and theme.md (seed); continuity preserved via world.md and arcs.md
- **Story types renamed** — now called "Story Lenses" with expanded structure including sensitivities, territories, and craft notes
- **Final checklist enhanced** — "Strangeness" check added: does the world's particular quality appear at least once?

### qino Lens

#### Added

- **Newcomer sensitivity** (`references/newcomer.md`) — finding what inhabitants have stopped seeing; the question "what would someone notice on their first day here?"
- **Companion sensitivity** (`references/companion.md`) — world filtered through relationship; attention split between task and person

#### Changed

- **Now distributed** — qino-lens added to manifest for installation via updater
- **Craft guidance** — enhanced examples in narrator.md and wanderer.md with structural agency and resonance patterns

---

## [0.16.0] - 2025-12-22

### fabric-reference (New Tool)

#### Added

- **Fabric pattern library** — comprehensive integration of Daniel Miessler's Fabric patterns for AI-augmented workflows
- **170+ patterns** — including extract_wisdom, summarize, improve_writing, create_art_prompt, and many more
- **Pattern update script** — `update-patterns.sh` syncs patterns from upstream Fabric repository

### qino-art (New Tool)

#### Added

- **Visualization workflows** — 13 specialized workflows for creating diagrams, comparisons, timelines, and visual explanations
- **TypeScript tools** — `generate-prompt.ts` and `generate-ulart-image.ts` for programmatic image generation
- **Workflow categories** — Mermaid diagrams, annotated screenshots, comics, frameworks, maps, taxonomies, stats, recipe cards, aphorisms, comparisons, technical diagrams, timelines, and general visualization
- **SKILL.md reference** — comprehensive guide to the art tool's capabilities and philosophy

### qino-lens (New Tool)

#### Added

- **Qualities of Attention** — library of lenses to perceive text through specific sensitivities
- **Wanderer lens** — views text through sensitivity to friction, consequence, and embodied presence
- **Narrator lens** — perceives structural agency (architecture exerting will)
- **Core principles** — Contextual Density, Indirect Action, Resonance (Body Echo), Structural Agency
- **Example-driven learning** — each lens includes concrete examples showing before/after transformations

### qino Scribe

#### Added

- **Survey command** (`/qino-scribe:survey`) — assess git history before writing chapters; supports advance mode (from last chapter), retroactive mode (full history), and specific range queries
- **World behavior domains** — six dimensions for translating disturbance into world action: material, spatial, temporal, creature, object, human background
- **Contextual Density principle** — three examples (The Gate, The Map, The Injury) showing how objects carry relational history
- **Resonance (Body Echo)** — wanderer's physical sensations as response to world presence
- **Structural Agency** — architecture and environment as actors exerting will
- **Complete Transformation** — responses that finish the meaning without spelling it out
- **Diff filtering guidance** — comprehensive framework for distinguishing signal from noise in git changes

#### Changed

- **Voice guide restructured** — from verbose Execute/Instead-of sections to concise "Ask" prompts and anti-examples; now a checklist to hold during writing
- **Disturbance layer reframed** — from "what weather matches this shape?" to "what would the world DO if it felt this way?"; weather marked as "easy reach — try others first"
- **Prose agent identity restored** — comprehensive author philosophy added; transformation from technician to author with full wanderer guidance
- **Checkpoint streamlining** — from 6 checkpoints to 3 interactive checkpoints (Scene Seeds, Angles, Directions+Opening combined); post-prose updates now automatic
- **Mutual Seeing renamed** — now "Mutual Revealing" with enhanced principle definition
- **Lens integration** — scribe-prose now references qino-lens authorities for embodied presence techniques

### qino Research

#### Changed

- **Enhanced workspace detection** — improved cross-repo support with automatic workspace discovery
- **Command documentation** — clearer guidance in begin, experiment, and graduate commands for multi-workspace scenarios
- **Research spec updated** — expanded documentation for workspace handling and cross-repo research flows

### qino Universal

#### Changed

- **Compare process clarified** — "parallel mirror" pattern: find something that looks like it should fit the same pattern; if it doesn't, reveals difference between sources
- **Attune process enhanced** — Phase 3 now defines "from hunch to sources" process where sources are hypotheses inferred from the hunch; Phase 4 gives agent iteration control; Phase 5 extracts teachable craft from which sources worked
- **Calibrate workflow simplified** — clearer agent-driven iteration with explicit feedback loops

### Updater

#### Added

- **Dev mode** — `toolsLink` parameter in qino-config.json enables testing with local tool checkouts instead of GitHub releases
- **Version tracking** — added version.json to track updater tool version

#### Changed

- **Command documentation** — enhanced with dev mode usage instructions

### General

#### Added

- **Manifest sync script** — `scripts/sync-manifest.sh` automates manifest validation and regeneration from directory structure
- **Design Sprint archived** — moved to tools/archived/, marked as archived in manifest; use design-adventure instead

---

## [0.15.0] - 2025-12-19

### qino Universal (New Tool)

#### Added

- **Universal ecology commands** — the connective tissue between spaces; `/qino:home`, `/qino:capture`, `/qino:test`, `/qino:attune`, `/qino:compare`
- **Context sensitivity** — commands detect `repoType` in `qino-config.json` and adapt behavior automatically
- **Static hints system** — universal/confirmation commands show cross-space hints; space-specific commands show in-space hints
- **Research landscape in home** — `/qino:home` now shows explorations, calibrations, and experiments when in research workspace
- **Fragment routing** — `/qino:capture` routes to `fragments/` when inside an exploration directory
- **Flexible test targets** — `/qino:test` accepts any target: concept, exploration, file, or conversation context
- **Calibration integration** — `/qino:compare` offers to append insights to `transformations.md` in calibration context

### qino Concept

#### Changed

- **Command namespace** — concept-specific commands moved from `/qino:*` to `/qino-concept:*` (`explore`, `import`, `init`)
- **Universal commands extracted** — `home`, `capture`, `test` now live in qino-universal
- **Research context awareness** — `/qino-concept:explore` gracefully redirects to `/qino-research:begin` when run in research workspace

### qino Research

#### Changed

- **Command namespace** — commands renamed from `/research:*` to `/qino-research:*`
- **Home absorbed** — `/qino-research:home` removed; use `/qino:home` which detects research context automatically
- **Updated hints** — all commands now show navigation hints with correct namespaces

### qino Scribe

#### Changed

- **Command namespace** — commands renamed from `/scribe:*` to `/qino-scribe:*`
- **Disturbance reading redesign** — checkpoint format improvements for staged workflow

### qino Attune

#### Changed

- **Archived** — merged into qino-universal; commands now available as `/qino:attune` and `/qino:compare`

### Updater

#### Changed

- **Migration documentation** — comprehensive guide for namespace rename and context sensitivity changes

---

## [0.14.0] - 2025-12-19

### qino Scribe

#### Added

- **Two-agent staged architecture** — prep agent handles World, Disturbance, Beat layers; prose agent writes from constraint (receives only prep.md)
- **Three interactive checkpoints** — scene seeds, angles, directions; user steers story discovery through choices
- **Ten relational principles** — Mutual Seeing, Relationship as Lens, What Remains Unspoken, The World Has Been Watching, and more; embedded as active constraints in each layer
- **Relational fields in prep.md** — "The relationship", "Mutual seeing", "What's unsaid" are required, not optional
- **World.md relational tracking** — "Has been watching" for characters, "What remains unspoken" for wanderer
- **`/scribe:rewind` command** — restore world state to before the last chapter for regeneration
- **Six verification checks** — added mutual seeing and response completes (was 4)

#### Changed

- **Hard cut between prep and prose** — prose agent cannot access previous context; constraint breeds originality
- **Layer-based workflow** — World, Disturbance, Beat layers replace seven-phase process
- **Reference architecture reorganized** — `layers.md` (layer flow), `voice.md` (prose craft), `principles.md` (relational wisdom), `craft.md` (format)
- **Options as vocabulary** — even rejected checkpoint options help users articulate what they're sensing

#### Removed

- **Single agent architecture** — `qino-scribe-agent.md` replaced by `scribe-prep.md` and `scribe-prose.md`
- **process.md** — replaced by `layers.md`
- **voice-guide.md** — replaced by `voice.md`

---

## [0.13.4] - 2025-12-18

### qino Scribe

#### Changed

- **Voice guide transformed** — all "Avoid" bullet lists converted to "Instead Of" sections with concrete before/after examples; shows what breaks and what works side by side using the → pattern
- **Reference navigation clarified** — agent file now explicitly directs: start with `process.md` for workflow, consult `craft.md` and `voice-guide.md` during writing phase
- **Fixed broken reference** — process.md checklist now points to qino-scribe-agent.md instead of archived soul.md

---

## [0.13.3] - 2025-12-18

### qino Scribe

#### Added

- **Scale as Presence** — location tokens now carry the wanderer's felt experience of scale; triggers include approach from outside, first impression of size, and relationship to surroundings

#### Changed

- **Token sync enrichment** — world.md entries for existing characters and locations can now be enriched when a chapter reveals something significant, not just created when new

---

## [0.13.2] - 2025-12-18

### qino Scribe

#### Changed

- **Negative examples restructured** — "What Breaks It" sections replaced with ❌ inline markers and contrast pairs to prevent LLMs from extracting failure patterns as templates
- **High-risk patterns now show alternatives** — wanderer naming, character voice variation, tour-guide chapters, and explanation-as-dialogue now use "Instead of X → Y" format
- **17 guidance sections converted** — all negative examples now bound to their corrections with em-dash pattern

---

## [0.13.1] - 2025-12-18

### qino Scribe

#### Added

- **Character Voice Variation** — new voice-guide principle: not everyone speaks wisdom; characters have varied registers from polished insight to struggle and deflection
- **Theme section in craft.md** — guidance on distilling detailed user themes to brief atmosphere; implied locations extract to world.md's Unexplored section
- **First chapter guidance** — grounding, felt experience, participation, and seeds; special weight for the world's birth
- **Strangeness pass** — editorial step after draft: look for organic moments where the wanderer's nature might surface, add nothing if nothing feels right

#### Changed

- **Wanderer naming clarified** — "the wanderer" is narrative voice only, never spoken in dialogue; don't write scenes where they're asked their name
- **Wanderer strangeness isn't an arc** — explicit guidance against tracking it; accumulation through external observation is the mechanism
- **Expanded "what to avoid"** — tour-guide chapters, atmosphere without stakes, wanderer as camera

---

## [0.13.0] - 2025-12-17

### qino Attune (New Tool)

#### Added

- **Training perception through difference** — based on Bateson's principle: "information is a difference that makes a difference"
- **`/attune:compare`** — place two artifacts side by side and discover what makes the difference; works with prose, code, designs, or concepts
- **`/attune:calibrate`** — refine a vague aesthetic quality (like "otherworldliness" or "tension") into concrete craft through iterative feedback
- **Compare session process** — fresh reading, felt sense, specific moments, parallel mirror, synthesis
- **Calibrate process** — find candidates, calibrate through feedback, build inspiration index, transform iteratively, extract principles

### qino Scribe

#### Changed

- **Wanderer strangeness calibration** — refined guidance to prevent strangeness from collapsing into local mystery; added "calibrating principle" and explicit what-works/what-breaks examples
- **Reader's vehicle test** — new constraint: the wanderer must never feel like they're withholding from the reader
- **Voice guide expanded** — comprehensive examples for wanderer strangeness execution: negative space, world responds, simultaneity, world awakening patterns

### qino Eval

#### Changed

- **Archived** — moved to `tools/archived/`; replaced by qino-attune which provides a cleaner operation model (compare and calibrate)

---

## [0.12.0] - 2025-12-16

### qino Scribe

#### Added

- **Token sync workflow** — World Tokens that are characters or locations now sync to world.md, enabling hover cards in future chapters even without new tokens; Phase 6 includes sync decision guidance
- **Scribe version tracking** — manifest.json now includes `scribe_version` field to track which version wrote each chapter

#### Changed

- **Cleaner chapter format** — removed HTML comment metadata block from chapter template; metadata lives in manifest.json where it belongs

---

## [0.11.0] - 2025-12-16

### qino Scribe

#### Added

- **Chapter snapshots** — chapters now live in directories (`NNN-slug/chapter.md`) with `world.md` and `arcs.md` snapshots taken at write time; enables accurate retroactive image generation using chapter-time world state
- **Phase 7 (Snapshot)** — new process phase for creating world state snapshots after chapter completion
- **Six story types** — expanded story discovery with Quiet Shift, Arrival, Departure, Return, Tension, and Resolution patterns
- **Grounding guidance** — prevents abstraction drift by staying in specific, sensory details

#### Changed

- **Unified arcs registry** — arcs now tracked in single `arcs.md` file with motion states
- **Deepened wanderer character** — richer guidance for the wanderer's interiority and presence
- **Voice guidance distilled** — refined from style research into actionable craft patterns

### qino Concept

#### Added

- **Ecology test command** (`/qino:test`) — validate concept coherence through structured testing
- **Ecology tests reference** — framework for testing concept relationships

#### Removed

- **Ecosystem scope** — simplified API by removing separate ecosystem commands; functionality absorbed into existing commands
- **`/qino:ecosystem` command** — use `/qino:home` instead
- **ecosystem-spec.md, manifest-ecosystem-spec.md** — consolidated into existing specs

---

## [0.10.0] - 2025-12-15

### qino Scribe

#### Changed

- **Agent architecture** — the scribe now has embodied identity rather than loaded instructions; `qino-scribe-agent.md` holds who the scribe is, commands invoke the agent
- **permissionMode: acceptEdits** — chapter writing flows without permission interrupts for file operations
- **Simplified references** — `soul.md` archived (content lives in agent); remaining references are `craft.md`, `process.md`, `voice-guide.md`

#### Removed

- **soul.md** — identity now embodied in agent file, not loaded as reference

### Updater

#### Changed

- **Migration guide** — added v0.10.0 migration for soul.md removal

---

## [0.9.1] - 2025-12-14

### qino Scribe

#### Changed

- **Immersion test replaces mapping table** — soul.md now teaches contextual recognition ("is this word from the story world or leaking from source material?") instead of mechanical term substitution; the same word can be fine or breaking depending on context
- **Examples as patterns, not templates** — voice-guide.md now explicitly frames examples as craft principles to learn from, not phrases to copy; added meta-instruction and dialogue variations
- **Single source of truth** — removed redundant prose examples from soul.md that duplicated voice-guide.md; added cross-references instead
- **Verification checklist updated** — process.md now references "Immersion Test" instead of "Transformed"

---

## [0.9.0] - 2025-12-14

### qino Dev (New Tool)

#### Added

- **Implementation companion** — translates concept essence into technical reality; concept holds what the thing _is_, implementation holds how to _build_ it
- **`/qino-dev:init`** — initialize from a concept with a 15-minute translation exploration; creates `implementation.md`, first iteration, and per-app arrival command
- **`/qino-dev:<app>`** — generated arrival command following the home pattern; shows concept link, stack, current iteration, and observations grounded in git state
- **Turn-taking iterations** — AI implements to spec, user tests and reviews, feedback flows before next phase; each iteration has scope, goals, and test criteria
- **User-land artifacts** — `implementations/` directory (visible, version-controlled) alongside concepts/ and chronicle/
- **Templates** — implementation-template.md, iteration-template.md, app-command-template.md

### qino Concept

#### Added

- **Remote workspace support** — operate against a remote concepts-repo via `.claude/qino-config.json`; captures flow directly to source of truth without duplication
- **Auto-tagged captures** — when capturing from implementation context, notes automatically reference the linked concept with scope and context metadata
- **Linked concept default** — `/qino:home` defaults to the linked concept when run from an implementation project

### Dev Assistant

#### Changed

- **Archived** — moved to `tools/archived/`; replaced by qino-dev which offers a simpler interface and better integration with qino-concept

### qino Scribe

#### Changed

- **Craft reference refined** — minor updates to craft.md based on ongoing chronicle work

---

## [0.8.0] - 2025-12-13

### qino Scribe

#### Added

- **Voice guide** — new `voice-guide.md` bridges philosophy to execution; shows _how_ to write at the sentence level what `soul.md` describes at the conceptual level
- **Four chapter options** — discover phase now generates Expected, Unexpected, Complication, and Wild Card options (was 3)
- **Specific craft patterns** — sustaining interiority across scenes, completing meaning without spelling it out, avoiding the feature-list trap

#### Changed

- **Refined reference documentation** — `craft.md`, `process.md`, and `soul.md` updated with clearer guidance based on evaluation learnings

### qino Eval

#### Added

- **Three new compare dimensions** — Relationship (human connection), Reader Entry (immersion quality), and Aftermath (what lingers)
- **Expanded compare session** — 9 phases (was 7); new parallel mirror and aftermath phases
- **Anti-pattern detection** — identifies thematic echo, frictionless success, and paraphrase loops
- **Arc shapes** — progression lens now evaluates movement type: hidden, motion, building, between, calling
- **Pressures tracking** — documents what builds between chapters for continuity

---

## [0.7.0] - 2025-12-12

### qino Scribe

#### Changed

- **Adventure over observation** — complete architecture overhaul merging qino-world into qino-scribe; chapters now emerge from action, stakes, and wanderer participation rather than tour-guide observation
- **Ground before observe** — scribe inhabits the world before looking at git changes, preventing the diff from narrowing vision
- **Three options per chapter** — generates Expected, Unexpected Location, and Complication options; chooses the most alive
- **Pressures tracked in world.md** — the world now tracks what's building and what's about to break; pressures fuel future chapters
- **One explanatory exchange maximum** — everything else emerges through behavior, environment, and consequence
- **New reference architecture** — `soul.md` (who the scribe is), `craft.md` (format reference), `process.md` (six-phase workflow) replace previous agent/reference structure

#### Removed

- **Agent file** — `qino-scribe-agent.md` removed; behavior now guided by three focused reference files
- **Previous reference files** — `voice-guide.md`, `chapter-format.md`, `chronicle-spec.md`, `theme-guide.md` archived

### qino Eval (New Tool)

#### Added

- **Chapter comparison** (`/eval:compare`) — side-by-side evaluation of two chapters using 7-dimension framework (Action, Stakes, Discovery, World, Theme, Character, Thread)
- **Progression evaluation** (`/eval:progression`) — evaluate movement between chapters using 6-dimension felt lens (Pull, Meet, Weight, Shape, Cost, Echo)
- **Learning loop** — insights flow back to scribe architecture; problems become fixes in `process.md`, patterns become reinforcement in `soul.md`
- **Felt sense as data** — frameworks articulate what the felt sense is responding to, not override it

### General

#### Added

- **Adapters pattern documented** — README explains how the repository uses its own tools via adapter commands
- **chapters-to-write.md** — documents git ranges for each chronicle chapter

---

## [0.6.1] - 2025-12-11

### qino Scribe

#### Added

- **The Wanderer section** — each chapter now includes a dedicated first-person reflection after the closing breath; the shift from third to first person creates intimacy as the wanderer metabolizes what happened
- **Wanderer tracking in world.md** — chronicles now track the wanderer separately: what's emerged about them, what they carry, where they were last seen, and what remains unspoken
- **The strangeness** — the wanderer's between-world nature surfaces through rare, subtle moments; accumulated in "what remains unspoken" across chapters
- **Comprehensive wanderer voice guidance** — new sections covering vulnerability, emergence, and how character crystallizes through chapters

#### Changed

- **World Tokens exclude the wanderer** — the wanderer has their own dedicated section; they are no longer listed among other tokens
- **Editorial pass expanded** — now includes a second check: "Is this reflection or summary?"

### Updater

#### Changed

- **Selective updates** — compares local vs remote version.json and only downloads files for tools that have new versions; tools already up to date are skipped

### General

#### Added

- **Release git ranges** — `docs/release-ranges.md` documents git ref ranges for each release

---

## [0.6.0] - 2025-12-10

### qino Scribe

#### Added

- **Environmental-relational storytelling** — the world is now a participant, not backdrop; it acts, responds, and shapes what can happen
- **"The World's Breath"** — `world.md` now tracks the environment's current mood: what it's doing, what it offers, what it withholds
- **Character perception bias** — entries now include what each character notices (and misses), making perceptual habits part of their identity
- **Tension tracking** — `world.md` captures tensions between characters, between places, between what is and what wants to be
- **Theme dwelling** — before writing, the scribe now spends time in the theme as a living place, not just vocabulary to extract

#### Changed

- **Git diff excludes chronicle directories** — avoids the recursive problem of chronicling the chronicle
- **Streamlined editorial pass** — simplified to one question: "Does this world ask something of the reader?"
- **Voice guide renumbered** — sections 4-16 become 5-17 to accommodate new "World in Conversation" section

---

## [0.5.2] - 2025-12-09

### qino Scribe

#### Added

- **Agent permission mode** — agent frontmatter now includes `tools` and `permissionMode: acceptEdits`, so the scribe can write chapters without prompting for file operation confirmations

### qino Concept

#### Added

- **Agent permission mode** — same as above

### Design Adventure

#### Added

- **Agent permission mode** — same as above

### Design Sprint

#### Added

- **Agent permission mode** — same as above

---

## [0.5.1] - 2025-12-09

### qino Scribe

#### Added

- **Editorial pass** — mandatory self-review before presenting chapters, checking for wanderer agency, technical names, explanatory dialogue, collective character texture, mystery calibration, and warmth balance
- **Retroactive chapters** — optional `from_ref` and `to_ref` arguments let you chronicle specific historical ranges, useful for regenerating chronicles or covering missed periods

#### Changed

- **Streamlined confirmations** — story beat approval (or theme selection for first chapter) is now the single confirmation point; chapters write immediately after, presenting content and "chapter written" together
- **Terminology** — "fantasy world" → "story world" throughout documentation

---

## [0.5.0] - 2025-12-09

### qino Scribe

#### Added

- **World Tokens** — chapters now end with crystallized presences from the story: characters, locations, phenomena, each with 2-3 lines of essence that capture their embodied nature
- **Theme seeding** — new chronicles begin with world-seed selection from a curated spectrum spanning ancient/mythic to cosmic/quiet; theme stored in `chronicle/theme.md`
- **Theme guide** — comprehensive reference for generating spacious world-seeds with inherent tension

#### Changed

- **Git diff observation** — scribe now reads actual file changes (`git diff`) alongside commit messages, improving narrative accuracy when commit messages are incomplete

### qino Concept

#### Changed

- **Renamed `/qino:note` to `/qino:capture`** — the word "capture" better conveys the gentle urgency of holding a thought before it fades

### General

#### Changed

- **Normalized "qino" capitalization** — consistent lowercase styling across all tool documentation

---

## [0.4.0] - 2025-12-08

### qino Concept

#### Added

- **New `/qino:note` command** — capture quick observations without leaving context; notes must be anchored to at least one concept or ecosystem before saving
- **Multi-reference notes** — one note can be relevant to multiple concepts and ecosystem simultaneously; each reference has its own scope, context, and status
- **Note surfacing during explore** — agent offers relevant notes when user's alive-thread echoes a note's theme
- **Reference removal flow** — during exploration, agent can suggest removing stale references with user confirmation
- **The Mirror principle** — expanded design philosophy: dialogue as interface for encountering yourself

#### Changed

- **Unified notes structure** — all notes now live in single `notes/` directory at project root; manifest version bumped to 2
- **Renamed `/qino:add-notes` to `/qino:import`** — clearer distinction between importing external material and capturing observations
- **Manifest consolidation** — ecosystem notes merged into root `manifest.json`; separate ecosystem manifest deprecated
- **Descriptive status** — note reference status is now natural language (not enum), enabling richer agent interpretation

#### Removed

- **Separate ecosystem manifest** — `ecosystem/manifest.json` deprecated; notes now use unified structure with `"ecosystem"` as reserved scope value

### Updater

#### Changed

- **Migration entry for v0.4.0** — documents the add-notes→import rename and new note command

### General

#### Changed

- **Release command now manifest-driven** — validates manifest consistency before release, blocks on drift, discovers tools dynamically instead of using hardcoded lists

---

## [0.3.0] - 2025-12-07

### qino Scribe (New Tool)

#### Added

- **Chronicle your ecosystem as a story world** — qino Scribe transforms evolution into story: characters appear when concepts arrive, locations reveal hidden rooms when ideas deepen
- **One command**: `/scribe:chapter` — observe what changed, shape the narrative together, write the next chapter
- **World memory** — `world.md` tracks characters, locations, and arcs so the story builds on itself

### qino Concept

#### Changed

- **Ecosystem signals recognized during explore** — the `/qino:explore` command now listens for phrases like "hold that for ecosystem" or "this hints at something bigger" and seamlessly captures them with the `∴` pattern

### Updater

#### Changed

- **qino Scribe added to update command** — running `/update-qino-tools` now includes the new chronicling tool

### General

#### Changed

- **Release command** now includes tool version bump step

---

## [0.2.1] - 2025-12-07

### qino Concept

#### Fixed

- **Internal reasoning no longer leaks into output** — strengthened guidance to prevent model from outputting its deliberation process (assessment summaries, context analysis, reasoning chains)

### General

#### Changed

- Refined README structure and release command workflow

---

## [0.2.0] - 2025-12-07

### qino Concept

#### Added

- **Ecosystem-level thinking** — capture thoughts that reach beyond individual concepts with `∴` acknowledgment pattern
- **Ecosystem command** (`/qino:ecosystem`) — see the whole ecology of concepts and accumulated notes
- **Ecosystem manifest** — separate `ecosystem/manifest.json` for ecosystem-scoped tracking

#### Changed

- **Simplified home command** — now focused on arriving at concepts; ecosystem view moved to dedicated command
- **Two realities design** — structural separation (files) with experiential fluidity (seamless capture)
- **Consistent manifest spec naming** — `manifest-project-spec.md` and `manifest-ecosystem-spec.md`

### Updater (New Tool)

#### Added

- **Update command** (`/update-qino-tools`) — fetch latest tool files from GitHub with a single command
- **Version tracking** — `version.json` in each tool's references directory
- **Migration support** — automatic handling of file renames, deletions, and breaking changes
- **Selective updates** — detects which tools are installed and updates only those

### General

#### Added

- **Changelog** — track meaningful changes across releases
- **Release command** (`/release`) — coordinate changelog generation and GitHub releases

---

## [0.1.0] - 2025-12-02

First public release. A collection of Claude Code tools for thoughtful software development.

### qino Concept

A gentle facilitator for developing app concepts through alive-thread dialogue.

#### Added

- **Alive-thread principle** — always work with what feels alive, not "the whole thing"
- **Four commands**: home, explore, add-notes, init
- **Concept structure** with seven sections: Real-World Impulse, Glowing Connections, Primary Surfaces, Tone & Communication, Ecosystem Integration, Scoped Features, Build Plan
- **Explore modes**: expand, deepen, restructure, inhabit
- **Inhabit mode** — voice the concept, discover its tone through moments
- **Held threads** — material from origins that stays available for later exploration
- **Manifest system** — lightweight ecosystem index tracking concepts and held threads

#### Design Philosophy

- Structure lives in files, process lives in commands, aliveness emerges in dialogue
- Human-led, AI-supported creativity
- Nonlinearity as a feature, not a bug
- The best facilitation disappears

### Design Adventure

Multi-perspective design exploration through emergent dialogue.

#### Added

- **Seven personas**: Skeptic, Synthesizer, Embodied Thinker, User Advocate, Architect, Explorer, and The World
- **The World as participant** — thinks through environment while others think through words
- **Emergent questions** — questions surface from dialogue, not imposed templates
- **Four-file output**: enter.md, dialogue.md, questions.md, synthesis.md
- **Atmospheric entry** — "the room after the conversation, chairs still warm"

#### Design Philosophy

- Form rhymes content
- Friction teaches — resistance creates insight
- The World participates, not decorates
- Questions teach how to think about the problem

### Dev Assistant

Transform app concepts into vision-aligned development environments.

#### Added

- **Project initialization** through guided 15-20 minute exploration
- **Five core commands** generated per project, plus project guide
- **Iteration planning** — separate phase for roadmap development
- **Complexity budgeting** — track and manage complexity across development
- **Vision protection** — natural alignment through intelligent tooling

### General

#### Added

- Repository structure as multi-tool hub under `tools/`
- MIT License
- Release pipeline with automated zip builds
- GitHub Actions for Claude-assisted code review
- Comprehensive documentation and READMEs

### Deprecated

- **Design Sprint** — replaced by Design Adventure with richer persona system

---

## Pre-release Development

### October-November 2025

- Restructured from single-tool to multi-tool hub
- Introduced qino Concept Agent with full specification
- Developed Design Adventure from Design Sprint foundations
- Established reference document system for agent behavior

### July-September 2025

- Initial Dev Assistant development
- Exploration-based onboarding approach
- Template system for architectural guidance
- Monorepo support and improved developer ergonomics

---

_This changelog captures meaningful evolution, not just commits. Generated with Claude's understanding of the system's development._
