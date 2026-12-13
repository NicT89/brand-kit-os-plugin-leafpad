# Changelog

## 1.11.1 - 2026-12-12

Verified the curated RSS feeds in `references/trusted-sources/default-sources.json` with feedparser and corrected or pruned the broken ones. Feed count 28 to 20.

- **Fixed (feed URL corrected and re-validated):**
  - First Round Review: `review.firstround.com/rss.xml` to `review.firstround.com/glossary/rss/`.
  - Ben's Bites: moved from the retired beehiiv feed to `bensbites.com/feed` (now on Substack).
  - Brand New (UnderConsideration): `brandnew/index.rdf` to `brandnew/atom.xml`.
- **Removed (no working public feed):** Anthropic Blog (no public RSS), LangChain Blog (dev blog retired; old feed redirects to a non-feed page), The Neuron (feed endpoint dead), Indie Hackers (no public RSS).
- **Removed the Reddit Communities category (all six feeds):** Reddit ended public RSS support on 2026-11-13 with no replacement for feeds outside a community you moderate, so the feeds no longer return entries. Also pruned the now-dead Reddit step from `/discover-sources` and the Reddit option from `/setup` seeding, and the Reddit RSS references in the trusted-sources and file-structure docs.
- **Added a Community / Discussion category** as the Reddit replacement: Hacker News front page (`hnrss.org/frontpage`) and Lobsters (`lobste.rs/rss`), both validated. There is no official RSS replacement for subreddits, so these cover the same community-discussion signal.
- **Kept as-is:** feeds that are live for real users but unreachable from the CI network due to rate-limiting or bot protection (VentureBeat AI, Marketing Week, Content Marketing Institute, a16z). These were not removed.

## 1.11.0 - 2026-11-19

Brand Kit OS MCP 3.0, accurate Leafpad scheduling, and a scheduled two-posts-a-week pipeline.

- **Brand Kit OS MCP 3.0.** 3.0 removed `get_brand_kit_summary`, `get_brand_kit_core`,
  `_personality`, `_expression`, `_governance`, `_audience`, `_products`, `_personas`,
  `list_knowledge_files` and `get_platform_expression`. Every agent, command, skill, reference,
  the SessionStart hook and the platform guides now use `get_agent_briefing`, `get_brand_kit`
  with `sections`, `get_brand_context_for_agent` (`task_type: "content_generation"` plus
  `platform`) and `get_knowledge_file`. `skills/brand-context/references/data-model.md` maps
  each removed tool to its replacement and lists the 3.0 write tools.
- **`check_draft` is mandatory.** Every draft is checked against the kit's anti-slop rules,
  banned terms and writing constraints before it is shown or sent; hard violations block.
- **Scheduler call shape fixed.** `leafpad-ai-scheduler` and `/ai-schedule` sent
  `scheduled_at`, `secondary_prompt` and `organization_id`, which do not exist. They now send
  `organization_slug` and `posts: [{ title, date, prompt, volume, kd, intent, post_type,
  parent_id, parent_scheduled_post_id }]`, and update a pending row for the same slot with
  `leafpad_update_scheduled_post` instead of adding a duplicate.
- **Leafpad queue tools.** Removed the claim that no queue-listing tool exists; the plugin uses
  `leafpad_list_scheduled_posts`, `leafpad_update_scheduled_post` and
  `leafpad_delete_scheduled_posts`.
- **Documented costs and behaviour.** A scheduled post costs $1 when it runs, and the
  `brand-kit-os` account auto-publishes at generation (observed 2026-11-18: row 1702 became
  live post 2198 three minutes after its slot). `leafpad_create_post` now defaults `published`
  to `false`. Digest-publisher links use `https://www.brandkitos.com/blogs/<slug>`.
- **New commands.** `/weekly-schedule` (Sunday: digest, kit, company data, Search Console gaps
  and research into two fully filled Tuesday and Thursday rows), `/post-qa` (Tuesday and
  Thursday: `check_draft`, link and CTA checks, `check_draft_seo`, safe fixes, publish if still
  a draft) and `/blog-analytics` (per-post Search Console and GA4 with topic and rewrite
  recommendations).
- **New references.** `references/scheduled-brief-template.md` (every field and the 11-part
  brief) and `references/pipeline-brands.json` (per-brand config; AutoLogs stubbed, disabled).
- **Routines.** `docs/routines/weekly-3-articles.md` is replaced by
  `docs/routines/weekly-leafpad-scheduler.md`, with self-contained Routine prompts that work
  without the plugin loaded.
- **Leafpad requests.** `LEAFPAD_REQUESTS.md` records what shipped and adds requests for a
  draft option on scheduling, MCP access to Business Overview / Writing Style / Keywords / Blog
  Options, tags and SEO fields on scheduled posts, internal links that honor the base path and
  only link live slugs, and the Search Console domain property.
- **Version bump.** `1.10.0` to `1.11.0` (`/doctor` and `/setup` constants updated).

## 1.10.0 - 2026-11-11

Brand Kit OS signs in through the browser in Claude. No API key needed.

- **Sign-in instead of an API key.** The plugin no longer asks for a Brand Kit OS API key at
  install and no longer sends one. Claude signs in to Brand Kit OS with OAuth the first time it
  connects (Claude Code: `/mcp`, then Authenticate; Claude Desktop or Cowork: click Connect), the
  same way Leafpad already worked. Any Brand Kit OS plan works, including free.
- **Removed `brand_kit_api_key` from `userConfig`.** `publish_mode` is unchanged.
- **Docs.** README, `docs/install/claude.md`, `AGENTS.md` and `docs/setup/setup-spec.json` no
  longer say MCP needs a Base or Premium plan. Non-Claude hosts (Cursor, VS Code, Gemini and
  others) still connect with an API key header, which any plan can create.
- **`/doctor` and `/setup`** check the Brand Kit OS connection is signed in rather than that a
  key is set, and give sign-in steps for a `401`. Their version constants are now `1.10.0`.
- **Setup spec** makes the API key optional on Claude and adds a Brand Kit OS sign-in step.
- **Version bump.** `1.9.0` to `1.10.0`. Existing installs: after updating, run `/mcp` and
  Authenticate `brand-kit-os` once.

## 1.9.0 - 2026-10-15

Fixes for MCP servers being dropped at load and a failing session-start hook, plus content
merged in from the Brand Kit OS app so this repo is the single source for the Leafpad plugin.

- **MCP servers now load.** Both `brand-kit-os` and `leafpad` entries in `.mcp.json` now set
  `"type": "http"`. Without it, Claude Code parsed them as local (stdio) servers and silently
  dropped them, so neither MCP connected from the plugin.
- **Session-start hook fixed.** SessionStart only runs `command` hooks, so the `agent` hook
  errored on every startup. Replaced with `hooks/scripts/session-start.sh`, which tells Claude
  to load brand context on the first brand- or Leafpad-related request.
- **Digest publisher updated.** `cowork-digest-publisher` now uses the app's newer version
  (immediate and scheduled modes, voice calibration, Leafpad context, tiered publish fields),
  keeping this repo's citation-validator step for news-derived posts.
- **Data model reference expanded.** `brand-context/references/data-model.md` now documents
  the write tools (upsert/update/create) and live payload shapes, not just the read tools.

## 1.8.0 - 2026-08-12

Setup-first onboarding, guided source discovery, and a bundled trusted-sources library.

- **Doctor setup gate (Step 0).** `/doctor` now refuses to run health checks when
  `config.json` is missing and directs the user to `/setup`, instead of emitting confusing
  failures on an uninitialized install.
- **MCP gate in setup (Step 1).** `/setup` verifies both the Brand Kit OS and Leafpad MCPs are
  reachable before doing any work, and stops with an exact fix message if either is disconnected.
- **Cadence selection (Step 5).** `/setup` shows the default posting schedule (3 posts/week,
  Mon/Wed/Fri, 9:00 AM America/Chicago) and lets the user confirm or customize before writing
  `topic_cadence` to `sources.json`.
- **Source discovery.** New `/discover-sources` command scans Gmail for newsletters, accepts
  Substack/Reddit/website/competitor URLs, validates feeds with feedparser, scrapes non-RSS
  sites via Firecrawl or Apify, and merges results additively into `brands/<slug>/sources.json`.
  It runs inline during `/setup` and stands alone thereafter.
- **Topic-scout auto-scaffold.** When `sources.json` is missing, `topic-scout` now creates it
  from brand kit data and continues, instead of warning and stopping.
- **Trusted sources library.** New `references/trusted-sources/` (`default-sources.json` +
  `README.md`) bundles curated sources across five categories; `/setup` seeds the categories the
  user selects into their local registry.
- **Version bump.** `1.7.0` to `1.8.0`.
- No breaking changes: existing `config.json`, `sources.json`, and `history.json` schemas are
  forward-compatible; a legacy `registry.json` is detected and flagged, never deleted.

## 1.7.0 — 2026-07-12

Local file structure, per-brand sources, and a plugin self-update check — plus the release
tooling to keep versions and CI in sync. Merged via PRs #14 and #15.

- **Local file structure + per-brand config.** The plugin now reads and writes a
  `~/.brand-kit-os-leafpad/` runtime layout (per-brand `config.json` carrying `plugin_version`,
  sources registry, etc.). See `plugins/brand-kit-os-leafpad/references/file-structure.md`.
- **Per-brand sources registry + RSS.** Topic research can pull from a maintained sources
  registry, with RSS feeds parsed via `feedparser` instead of ad-hoc scraping.
- **Plugin version check in `/doctor`.** New step 7 fetches
  `GET /repos/NicT89/brand-kit-os-plugin-leafpad/releases/latest`, parses `tag_name` (leading
  `v` stripped), and reports 🟢 up to date / 🟡 update available / 🔴 check skipped — always last,
  never blocking the other checks. This is what makes publishing a release matter.
- **Release tooling.** `scripts/bump-version.sh <x.y.z>` bumps the version across all three
  CI-enforced manifest fields in one step; a `version-bump` CI job
  (`.github/scripts/check_version_bump.py`) enforces a monotonic bump and manifest-version
  consistency on every PR; and `docs/maintainers/releasing.md` documents the release + CI runbook.
- **Release automation (this version).** `.github/workflows/release.yml` now tags and publishes a
  GitHub Release automatically when a version bump merges to `main`, so `releases/latest` stays
  current for the `/doctor` check.

## 1.6.3 — 2026-06-25

Fixes and findings from a full live-test pass of the v1.6 features (draft, schedule, topic-scout, plan-week, doctor, citations, images, KB sync).

- **`citation-validator` → Firecrawl.** Verification now prefers Firecrawl `firecrawl_scrape` over built-in WebFetch. Finding: WebFetch returned **403** on every publisher tested (weforum.org, jasper.ai, azbigmedia.com) while Firecrawl scraped them cleanly with verbatim quotes. WebFetch remains a fallback.
- **Image generation: fallback chain + softened audit.** `leafpad_generate_image` returns **`Unauthorized`** server-side, so the pipeline now tries it first and **falls back to Gamma/Higgsfield** for a public image URL, embedded inline. The audit gate's **image check is now a Warning, not a hard block** — only body length (≥ 800) and title (8–12 words) block publish. Updated `publish-pipeline`, `quality-assurance`, `enforcement-checklist`, `seo-optimizer`, `leafpad-publisher`.
- **Documented Leafpad findings** (in `references/brand-to-leafpad-mapping.md` + `LEAFPAD_REQUESTS.md`):
  - `leafpad_generate_image` is `Unauthorized` while all read + write tools work with the same token; OAuth advertises no scopes → a Leafpad-side entitlement / token-propagation bug. A full report was prepared for the Leafpad team.
  - **Inline images on existing posts work** via `leafpad_update_post` (re-send the full `html_content` + `<img>`); there is **no featured-image field** — images are body-inline only. Filed requests for a `featured_image` field and a CDN image-upload tool.
  - **Gamma** is a usable image source: its `generate` result exposes the AI image's direct `cdn.gamma.app` PNG URL (hot-linked; prefer Leafpad CDN once fixed).
  - KB sync needs a separate `LEAFPAD_API_KEY` (REST); endpoint unverified; no replace → re-sync may duplicate.
  - Leafpad-AI-generated (scheduled) posts don't enforce our title/length rules — the `/sync-brand-to-kb` editorial-feedback doc is the lever to improve them.
- Bumped `1.6.2` → `1.6.3`.

## 1.6.2 — 2026-06-24

Versions the cross-platform work that merged via PR #11 without a version bump (it was mislabeled `1.5.0`, below main's `1.6.1`, which failed the version-bump check), plus follow-up consistency fixes.

- **Cross-platform install docs.** Added [`docs/install/`](docs/install/README.md) with a
  compatibility matrix and explicit per-platform guides for Claude, Cursor, OpenAI Codex CLI,
  ChatGPT (Developer Mode), Gemini CLI, Manus, and Perplexity — each with the exact MCP config for
  Brand Kit OS (HTTP + `Authorization: Bearer`) and Leafpad (HTTP + OAuth). Flags two caveats: the
  Brand Kit OS host allowlist (`403` = allowlist, not a bad key) and Codex needing an `mcp-remote`
  bridge for Leafpad's OAuth.
- **Full intelligence port to native formats.** The brand-voice enforcement + publish-pipeline
  logic is now reproduced outside the Claude plugin as a canonical [`AGENTS.md`](AGENTS.md) (Codex
  and the source of truth) with derived mirrors: [`GEMINI.md`](GEMINI.md),
  [`.cursor/rules/brand-kit-os-leafpad.mdc`](.cursor/rules/brand-kit-os-leafpad.mdc), and a
  pasteable [`docs/portable/custom-instructions.md`](docs/portable/custom-instructions.md) for
  ChatGPT / Perplexity / Manus.
- **Guided setup.** New `/brand-kit-os-leafpad:setup` command plus a machine-readable interview
  ([`docs/setup/setup-spec.json`](docs/setup/setup-spec.json)) so an agent can detect the platform,
  collect the API key and publish mode, write the right config, and verify — without the user
  reading the README.
- **PDF toolchain fix.** Added `scripts/ensure-pdf-toolchain.sh` (reinstalls `cffi` and ensures
  `fpdf2` imports) so document generation works in containers that ship LibreOffice core only
  (no `libreoffice-writer`, which made `soffice` HTML→PDF fail). See
  [`docs/proposal/README.md`](docs/proposal/README.md) for the optional SessionStart hook.
- **Partnership proposal.** Added `docs/proposal/` with the Brand Kit OS × Leafpad native-
  compatibility proposal PDF and its generator.
- **Platform-details verification note.** `docs/install/README.md` now flags that host-side
  install steps drift and should be checked against each platform's current documentation, with a
  per-platform authoritative-source table.
- **Consistency fixes.** README command cheat sheet now lists `/brand-kit-os-leafpad:setup` (it
  shipped in the merge but was missing from the sheet; count corrected to 9); CHANGELOG re-ordered
  monotonically; manifests bumped `1.6.1` → `1.6.2`.

## 1.6.1 — 2026-06-16

Reconciles the parallel v1.6.x line onto the verified v1.4.5 foundation (resolves PR #8).

- **Kept main's verified foundation** — `.claude-plugin/plugin.json` manifest location, `hooks/hooks.json`, **direct HTTP `.mcp.json` transport** (`url` + `headers`), `references/brand-to-leafpad-mapping.md`, and the CI `--strict` + version-bump checks. The earlier 1.6.1 draft had reverted `.mcp.json` to the stdio `mcp-remote` proxy on the assumption that HTTP fails plugin validation; that is not the case — the HTTP transport passes `claude plugin validate --strict` and is confirmed working in Claude Desktop CoWork & Chat.
- **userConfig** keeps the spec-required `type` + `title`; `capabilities` and the unsupported `enum` stay removed.
- Retains the v1.4.5 audit gate, on-brand image generation, and corrected scheduled-mode behavior.
- Both plugin and marketplace manifests pass `claude plugin validate --strict`.

## 1.6.0 — 2026-06-16

Research-driven planning, citations, AI scheduling, Knowledge Base sync, a health check, docs, and portability — all additive on top of the existing pipeline.

- **`topic-scout` agent** — proposes ranked, brand-relevant topics from user themes, company updates, trusted feeds, content-gap analysis, and trending search (0–100 brand-fit score + provenance).
- **`citation-validator` agent** — adds 2–4 outbound citations, each WebFetched and confirmed to support its claim before insertion; drops unverifiable candidates.
- **`leafpad-ai-scheduler` agent** + **`/ai-schedule`** — hands Leafpad a brand-aware brief (title + voice/governance/audience prompt) to generate a future post via `leafpad_add_scheduled_posts`.
- **`/plan-week`** + **`/execute-calendar`** — build an editorial calendar via `topic-scout` and schedule or hand-craft it.
- **`/sync-brand-to-kb`** — pushes Brand Kit OS context into the Leafpad org's Knowledge Base so all Leafpad-AI posts are brand-aware.
- **`/doctor`** — read-only health check of MCP connections, brand-kit completeness, Leafpad readiness, and the sources registry.
- **`topic-sourcing` skill** + a user-editable sources registry (`registry.json` + JSON Schema).
- **Docs** — `docs/getting-started.md`, `docs/routines/`, `docs/integrations/` (Claude Desktop, VS Code, Cursor, generic MCP), `LEAFPAD_REQUESTS.md`, and `schemas/rich-article.schema.json` for portability beyond Claude Code.

## 1.4.5 — 2026-06-16

- **Hard SEO/structure audit gate (blog posts).** `quality-assurance` now runs a measured, blocking pre-publish audit: body **≥ 800 words (target 900+)**, **title 8–12 words**, an embedded image, external sources cited, and 2–4 internal links. Body under 800 or a title outside 8–12 words is a Critical fail that blocks publish. Codified in the enforcement checklist; `content-generation` writes to these targets.
- **On-brand images.** The pipeline now generates a feature image via `leafpad_generate_image` (which applies the org's brand palette) from `seo-optimizer`'s image prompt and embeds it in the body. (Note: `leafpad_create_post` has no featured-image field, so the image lives in the body.)
- **Web research step.** `/publish-pipeline` step 1 now gathers 3–5 credible external sources (Firecrawl `firecrawl_search` when available, else built-in web search) and cites them as external links. Never fabricates sources.
- **Scheduled mode corrected.** `leafpad-publisher`, the mapping reference, and `/publish-pipeline` now use the real `leafpad_add_scheduled_posts` shape — `posts: [{ title, date (ISO-8601 UTC), prompt }]` for Leafpad to **generate** on the date — instead of a finished article + nonexistent `scheduled_at`. Verified format: `2026-06-23T14:00:00Z`.

## 1.4.4 — 2026-06-14

- **Fix (blocking marketplace install): invalid `author`.** `plugin.json` had `author` as a string; the plugin schema requires an object. `claude plugin validate` failed on it, so a marketplace install loaded no components/data. Changed to `{ "name", "url" }`. Both plugin and marketplace manifests now pass `claude plugin validate --strict`.
- **Fix: reference doc parsed as an agent.** Moved `agents/references/brand-to-leafpad-mapping.md` to `references/brand-to-leafpad-mapping.md` (plugin root) so it is no longer scanned as a frontmatter-less agent. Updated the relative links in `content-generation`, `seo-optimizer`, and `leafpad-publisher` to `../references/…`.
- **CI: plugin checks.** Added `.github/workflows/plugin-checks.yml` — runs `claude plugin validate --strict` on the marketplace and plugin, and (on PRs) fails if any plugin file changed without a version bump. Enable it as a required check in branch protection to enforce the bump rule.

## 1.4.3 — 2026-06-13

- **Fix (blocking): plugin manifest location.** Moved `plugin.json` to `.claude-plugin/plugin.json`. Claude Desktop's "Upload plugin" rejected the previous root-level manifest with `Invalid plugin: missing .claude-plugin/plugin.json`. This is the spec-required location for both direct upload and marketplace install.
- **Fix: hooks auto-discovery.** Moved `hooks.json` to `hooks/hooks.json` (the convention Claude Code auto-discovers). At the old root path the SessionStart brand-summary hook never fired.
- **Leafpad schema calibration (verified against the live MCP, 2026-06-13).** Rewrote `agents/references/brand-to-leafpad-mapping.md` and `agents/leafpad-publisher.md` to the **actual** `leafpad_create_post` schema:
  - Real accepted fields: `organization_slug`, `name`, `slug`, `html_content` (HTML, not markdown), `post_type`, `published`, `seo_title`, `seo_description`, `seo_keywords` (comma string), `tags` (comma string).
  - `published` defaults to `true` — drafts must send `published: false`.
  - Removed unsupported "candidate" fields (`excerpt`, `feature_image`, `og_image`, `categories`, `author_name`, `canonical_url`, `visibility`, `content_format`, `reading_time`, nested `seo{}`). Feature images are a separate `leafpad_generate_image` call; `author` is auto-set from the OAuth identity.
  - `leafpad_update_post`: SEO fields are co-required (send the full `seo_title`/`seo_description`/`seo_keywords` trio); tags are immutable after creation.
  - Verified live: tag reuse works (the older "tags return `[]`" caveat did not reproduce); SEO description must be raw text (not HTML-escaped).
- **Manifest hardening (spec audit).** Added the spec-required `type` + `title` to each `userConfig` option (`brand_kit_api_key`, `publish_mode`); removed the undocumented/inert `capabilities` field and the unsupported `enum` key on `publish_mode` (valid values now documented in its description). Confirmed `${user_config.brand_kit_api_key}` substitution in `.mcp.json` headers is valid per the plugin spec (no change needed).
- **Docs reconciled to the verified schema.** Updated `README.md` (field-mapping table, tool lists incl. `leafpad_generate_image`, known-limitations), `agents/seo-optimizer.md` (which fields actually reach Leafpad), and the test protocol header so they no longer reference unsupported Leafpad fields.

## 1.4.2 — 2026-06-11

- **Endpoint change**: Brand Kit OS MCP server moved to `https://www.brandkitos.com/mcp` (was `https://fupwpcqmyykfiuakjxxc.supabase.co/functions/v1/mcp-server`).
- **Transport change**: both MCP servers now use direct HTTP transport (`url` + `headers`) instead of the `mcp-remote` stdio proxy. This is faster, drops the Node-subprocess dependency, and matches the format Claude Desktop and VS Code natively expect. Leafpad's OAuth handshake is now handled by the host's MCP runtime rather than `mcp-remote`.
- Docs: test protocol and README updated to the new transport shape.

## 1.4.1 — 2026-06-11

- **Fix**: `.mcp.json` referenced `@anthropic-ai/mcp-remote` which does not exist on npm; corrected to `mcp-remote` (v0.1.38+). Without this fix the plugin's MCP servers cannot launch on install.
- **Docs**: `README.md` Prerequisites now lists Node 18+ and notes that Leafpad uses OAuth on first connect.
- **Docs**: new test protocol at `docs/testing/claude-desktop-test-protocol.md` for end-to-end validation in Claude Desktop Chat.

## 1.4.0 — 2026-06-11

- Full-depth **Brand Kit OS → Leafpad field mapping** — `/publish-pipeline` now pulls every relevant brand section (`core`, `personality`, `expression`, `governance`, `audience`, `products`, `personas`, knowledge files) and maps it into a rich-article object covering all candidate Leafpad fields (excerpt, feature_image, og_image, author, categories, visibility, content_format, reading_time, canonical_url, and more)
- New canonical reference at `agents/references/brand-to-leafpad-mapping.md` documenting every Brand Kit source → Leafpad field
- `leafpad-publisher` adds **strip-on-reject schema adaptation** — sends the rich payload, automatically removes any field the user's Leafpad instance rejects, and reports `schema_fit: { accepted, stripped, auto_generated }` so the user can refine the mapping for their instance
- `seo-optimizer` upgraded to emit excerpt, feature/og image briefs (prompt + alt + caption), categories from brand kit `content_categories`, computed reading time, and optional canonical URL — all distinct from the SEO meta block
- `content-generation` blog template now returns a rich-article object and consumes the full breadth of brand sections (mission, personality, products, knowledge files) for higher-quality long-form output

## 1.3.0 — 2026-06-11

- New command `/brand-kit-os-leafpad:publish-pipeline` — end-to-end orchestrator that drafts, optimizes for SEO, runs QA, and publishes to Leafpad in one call
- New agent `seo-optimizer` — builds the `seo` block, suggests internal links from existing Leafpad posts, and proposes tags (without rewriting the body)
- New agent `leafpad-publisher` — generic publisher that encapsulates field mapping, mode dispatch, and failure handling
- New `publish_mode` userConfig (`draft` | `published` | `scheduled`, default `draft`) — controls default publishing behavior
- Per-run override flags `--draft`, `--publish`, and `--schedule <iso>` on `/publish-pipeline`
- Refactor: `cowork-digest-publisher` now delegates its publish step to `leafpad-publisher` (no behavior change for digest users)

## 1.2.0 — 2026-04-18

Initial public marketplace release.

- 2 MCP servers: Brand Kit OS and Leafpad (both via `mcp-remote`)
- 2 skills: `brand-context`, `brand-voice-enforcement`
- 5 agents: `content-generation`, `brand-review`, `audience-adaptation`, `quality-assurance`, `cowork-digest-publisher`
- 2 commands: `/brand-kit-os-leafpad:enforce-voice`, `/brand-kit-os-leafpad:create-content`
- SessionStart agent hook that auto-loads brand summary when exactly one brand kit exists
- Brand Kit OS API key prompted at install via `userConfig` and injected into `.mcp.json` via `${user_config.brand_kit_api_key}`
