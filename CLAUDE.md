# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Mapa Territorios is a React + Vite web app for visualizing and managing "territory" assignments on an interactive Leaflet map, for a Jehovah's Witness-style congregation field-service tracking use case (territories, publishers, zones). It's protected by Google OAuth via Supabase, with an admin panel for user/role management. A read-only MCP server (`mcp-server/`) exposes the same territory data as natural-language-queryable tools.

## Commands

Run from repo root unless noted.

- `npm run dev` — start Vite dev server
- `npm run build` — regenerates `public/data/territories.json` from KML files (via `import-kml`), then builds with Vite. Always runs KML import first — this is required for the map to have data.
- `npm run import-kml` — standalone: converts `/kmlfiles/*.kml` → `public/data/territories.json` (`scripts/import-kmls.js`)
- `npm run lint` — ESLint (flat config, `eslint.config.js`)
- `npm run preview` — preview a production build
- `npm test` — `node --test` over `src/lib/dates.test.js` (date parsing, including the DST day-count case), `src/lib/completion.test.js` (the "last 12 months" logic) and `mcp-server/tools.test.js` (MCP tools against an inline fixture CSV served by a local HTTP server, plus the sheet-download failure modes). No browser/React tests exist; these three files are the whole suite. They need root `node_modules` (papaparse) but not `mcp-server/node_modules` — the tool tests deliberately avoid the MCP SDK by calling the registered handlers directly.
- `npm run auditar-12m [url-o-fichero] [--detalle]` — explains, territory by territory, *why* the dashboard counts it as worked in the last 12 months: which date won (the `lastCompletedDate` column or the history), and which territories are counted as worked on the column's word alone with no completion event in the history. That last list is the answer to "the panel looks too optimistic". Run it before assuming the code is wrong — most of the time the sheet is.
- `npm run auditar-fechas [url-o-fichero]` — runs `src/lib/dates.js` over every date cell of the live sheet (or a local CSV) and reports which values it can't parse and which it recovered as day/month-swapped. Use this after touching the parser, or when someone reports a wrong date: it names the territory and column to fix in the sheet.

### MCP server (`mcp-server/`)

Separate Node package, not part of the Vite app's dependency tree.

- `cd mcp-server && npm install`
- `npm start` (or `node index.js`) — runs the stdio MCP server directly
- Register with Claude Code: `claude mcp add territorios-mcp -- node "<abs-path>/mcp-server/index.js"`

### Evals (`scripts/eval/`)

Separate Node package, not part of the Vite app's dependency tree. Needs a root `.env` with the Langfuse, Anthropic, and MCP variables.

- `cd scripts/eval && npm install`
- `npm run seed` — upload `dataset.json` to the Langfuse dataset `ask-territorios-v1`
- `npm run eval` — run the experiment and print scores
- `node --env-file=.env scripts/langfuse-seed-prompt.mjs` (from repo root) — push the system prompt to Langfuse
- `node --env-file=.env scripts/langfuse-otel-spike.mjs` (from repo root) — debug the OTLP wire format when traces stop appearing

## Architecture

### Data pipeline: two independent sources merged at runtime

Territory data comes from two places that are merged client-side, not at build time:

1. **Geometry (KML → GeoJSON)**: `.kml` files in `/kmlfiles` are converted by `scripts/import-kmls.js` into `public/data/territories.json` as part of `npm run build`. Each feature gets a `sourceFile` property (e.g. `"TERRITORIO 1.kml"`) used later for ID matching.
2. **Status/assignment data (Google Sheets)**: `src/lib/sheets.js` fetches a published Google Sheet as CSV at runtime (client-side fetch, not build-time) and parses it into territory records — status (`free`/`assigned`), current publisher, assignment history, and a computed "expired" flag (assigned ≥ ~4 months / 122 days ago). The sheet has a fixed column layout: `id, zone, numViviendas, status, lastCompletedDate`, followed by repeating groups of 3 columns (`publisher, assignedDate, completedDate`) representing assignment history over time.
3. **Merge**: `src/lib/territories.js#mergeTerritoryData` joins the GeoJSON features to sheet rows by matching `feature.properties.name` (or an ID extracted from `sourceFile` via the `TERRITORIO (\d+)\.kml` pattern) against the sheet's `id` column. This merge happens in `App.jsx` on every data load, not as a build step — the sheet is the live source of truth for status, the KML is the live-enough source of truth for shape.

The same sheet-parsing logic (`fetchTerritoryData`) is reused as-is by `mcp-server/data.js` (imported directly from `../src/lib/sheets.js`), so the MCP server and the web app share identical parsing/expiry logic. The MCP server adds a 60s in-memory cache on top, and honours `TERRITORIOS_SHEET_URL` to point at a different CSV (used by the tests).

**"Worked in the last 12 months" has exactly one definition, in `src/lib/completion.js`.** It used to have three, which is why the dashboard could contradict itself on one screen: the stat cards read only the `lastCompletedDate` column, the frequency chart next to them read only the history (`completionCount12m`), `Map.jsx` computed months with `Math.abs` (so a mistyped future year painted a territory as *just worked*), and only the MCP crossed both sources. The module settles it: the last completion is the **maximum** of the column and the history (in a hand-filled sheet either can be ahead of the other), and a date later than today is a typo, not a completion — it is discarded and counted separately so it can be shown. `Dashboard.jsx`, `Map.jsx`, `TerritoryDetails.jsx`, `sheets.js` and `mcp-server/query.js#ultimaFinalizacion` all go through it. Don't reintroduce a local "is this recent?" check.

**Loading the sheet: `loadTerritoryData` throws, `fetchTerritoryData` swallows.** `loadTerritoryData` rejects on a non-2xx response and on an HTML body (what Google serves when the sheet stops being published); `fetchTerritoryData` is the old tolerant wrapper that returns `[]`, kept only for compatibility. New code — and anything a person or the agent reads as fact — must use `loadTerritoryData`: an empty list is indistinguishable from "no territories", which is how the map once turned all-red and the MCP answered "nothing expired" with confidence during an outage. `App.jsx` shows an error screen with a retry button; `mcp-server/data.js` never caches a failure, serves the last good copy if it has one, and otherwise throws (the MCP SDK turns that into `isError`). The production CSV URL lives once, as `SHEET_CSV_URL` in `sheets.js`.

`parseTerritoryCsv` drops rows with a blank territory number, because the sheet ends in a totals row (`TOTAL 42911` in the households column) that otherwise parses as a 181st territory — and counts as *assigned*, since its empty status cell isn't `LIBRE`. `sheets.js` splits `fetchTerritoryData` (download) from `parseTerritoryCsv` (column mapping) so the audit scripts can run against a local CSV, and it cache-busts the published CSV URL — Google serves `/pub?output=csv` with caching, which made edits to the sheet look like the app "wasn't updating".

**The service-year view is a different question from the 12-month view, on purpose.** Its calendar arithmetic (`MES_INICIO_ANYO_SERVICIO`, `anyoServicioDe`, `rangoAnyoServicio`) lives in `src/lib/dates.js`, because `resolvePeriodo` needs it for the `anyo_servicio` / `anyo_servicio_pasado` periods and `dates.js` can't import from `completion.js` without a cycle; `completion.js` re-exports all three, so existing imports still work, and the coverage logic stays there. The service year runs 1 Sept → 31 Aug, so it is a *closed period with a deadline* ("do we finish the year with everything covered?"), while the 12-month window is a *rolling* one ("has any territory gone too long untouched?"). They coexist as separate views rather than one replacing the other. Coverage is `cubierto` / `en-curso` (not covered but currently assigned) / `sin-cubrir` (not covered and free) — the last one is the work list. `fechasFinalizacion` unions the column with the history and **deduplicates by day**, because the column normally repeats the history's last row and counting it twice would inflate coverage; `finalizacionesUltimos12Meses` deliberately stays history-only so `auditar-12m` can still spot territories that count as worked on the column's word alone. Don't merge the two.

**Dates are hand-typed and must go through `src/lib/dates.js`.** The sheet is filled in by hand, so the same column can hold `3/6/2026`, `03-06-26`, `2026-06-03`, `3 de junio de 2026`, a compact `03062026` or a spreadsheet serial number. `parseSheetDate` is the single tolerant parser (day-first convention, 2-digit years, swapped day/month recovery flagged as `ambigua`); `sheets.js` and every MCP tool use it. Don't add another inline `split('/')` date parse — that's exactly what this module replaced. The same file resolves relative ranges (`resolveRango`/`resolvePeriodo`/`resolveMes`), which is deliberate: the agent doesn't know today's date, so periods like "la semana pasada" are resolved server-side and echoed back as `rangoResuelto`.

**The 4-month expiry rule has one home: `DIAS_VENCIMIENTO` in `src/lib/sheets.js` (122 days).** Never re-derive it as "four months": four calendar months is 122 days only by coincidence, so an assignment on 07/07 expires on 06/11, not 07/11. The MCP hands the agent `fechaCaducidad`/`diasParaCaducar` (`query.js#caducidad`) precisely so it never does that arithmetic itself — it used to, and it was off by a day.

### Auth & authorization (`src/context/AuthContext.jsx`)

- Supabase Google OAuth. `AuthProvider` wraps the app; `useAuth()` exposes `user`, `profile`, `isAdmin` (`profile.role === 'admin'`), `isActive` (`profile.is_active === true`).
- Profile fetch has built-in retry with exponential backoff (handles the DB trigger race where a new user's `profiles` row hasn't been created yet by a Postgres trigger).
- The `onAuthStateChange` callback defers its work with `setTimeout(…, 0)`: supabase-js runs that callback while holding its auth lock, and awaiting another Supabase call (the profile fetch) inside it can deadlock. `INITIAL_SESSION` is ignored there because `init()` already handled the session via `getSession()`. A per-event counter drops results from superseded events.
- On a failed profile re-fetch, the previous profile is deliberately kept (not cleared) to avoid kicking an already-authenticated user out due to a transient network blip — see the `prevProfile` fallback logic. Don't "simplify" this away.
- `App.jsx` gates rendering on `authLoading` → `!user` (LoginPage) → `!isActive` (AccessPending) → main app, in that order.

### Admin operations go through Supabase Edge Functions, not the client directly

`supabase/functions/send-invitation` and `supabase/functions/delete-user` are Deno edge functions that perform privileged operations (inviting users, cascading account deletion) using the Supabase service-role key. They independently re-verify the caller is an **active** admin (via the caller's own JWT against `profiles.role` and `profiles.is_active` — deactivating an admin leaves `role='admin'`) before using the admin client — the client-side `isAdmin` check is UI-only and must not be trusted as the authorization boundary. Any new privileged admin action should follow this same pattern (edge function + server-side re-check), not a direct client-side Supabase call.

### Observability (Langfuse)

The `ask-territorios` agent is traced to Langfuse Cloud EU.

- **Transport**: `supabase/functions/_shared/langfuse.ts` hand-builds OTLP/HTTP JSON and POSTs it to `/api/public/otel/v1/traces`. It has **zero dependencies on purpose** — it runs in the Deno edge runtime. Do not "improve" this by pulling in the Langfuse SDK or an OTEL stack.
- **Langfuse v4 wire contract — three rules a hand-built exporter must keep.** All three were verified against the live project by sending the same trace both ways and reading it back through `GET /api/public/v2/observations`; the file's header comment records the evidence.
  1. Send `x-langfuse-ingestion-version: 4`. Without it the POST still answers `200` (and returns a queued job), but the trace never reaches v4's read model — two different payloads were still missing 25 minutes later, while the same trace with the header showed up in seconds. There is no error to notice.
  2. The overall input/output belongs to the **root observation** (`langfuse.observation.input` / `.output`, root marked with `langfuse.internal.is_app_root`). `langfuse.trace.input` / `.output` are deprecated and the v4 path **discards** them. Rules 1 and 2 ship together by force: adding only the header, keeping the old attributes, is the one change that makes things worse, because the v3 path did populate the root's input/output.
  3. What identifies and groups (`user.id`, `session.id`, trace name, tags, environment, `langfuse.trace.metadata.*`) goes on **every** observation, not just the root — that is what `propagateAttributes` does in the SDK, and `propagar()` at flush time here. If `session.id` is missing from the generation, that generation's cost does not count towards the session's cost.
- **Reads use the v2 observations API.** `GET /api/public/traces`, `/api/public/traces/{id}` and `/api/public/observations` are v3 and Langfuse Cloud shuts them down on **16 November 2026**; `/api/public/v2/observations` is also the only real-time read path (the rest of the public API can lag ~10 minutes). In v4 there is no separate trace object carrying input/output — a "trace" is its root observation (`isRootObservation`) plus its descendants, and paging is by opaque cursor, not page number. `scripts/auditar-trazas.mjs` is the consumer that had to change. `POST /api/public/ingestion` (v3 batch ingestion) is not used here and must not be reintroduced.
- **`scripts/langfuse-otel-spike.mjs` is the regression test for all of the above**, not just a debugging aid: it posts one hand-built trace and asserts 16 things about what comes back, including that the ingestion was accepted as version `4`, that the root carries the input/output, and that the generation carries the session id. Run it after touching `langfuse.ts`; its exit code is the contract.
- **Never blocks**: the flush runs via `EdgeRuntime.waitUntil` after the response is returned, and every Langfuse call is wrapped in try/catch. If `LANGFUSE_PUBLIC_KEY`/`LANGFUSE_SECRET_KEY` are absent, all tracing silently no-ops so local dev works without Langfuse. Preserve both properties.
- **Tool observations are reconstructed**, not measured. Anthropic's MCP connector executes tools on its own servers, so we only get `mcp_tool_use`/`mcp_tool_result` blocks back — name, args, result, but no latency. They are recorded with zero duration and `metadata.reconstructed=true`. Trace context also cannot cross the MCP connector, which is why `api/mcp.js` is deliberately not instrumented.
- **System prompt lives in Langfuse** (`ask-territorios-system`, label `production`), fetched by `supabase/functions/_shared/prompt.ts` with a 60s module-scope cache. `FALLBACK_SYSTEM_PROMPT` in that file is the safety net and must stay in sync with the seeded prompt — `scripts/langfuse-seed-prompt.mjs` pushes it.
- **Evals**: `scripts/eval/` is an isolated Node package (like `mcp-server/`) so `@langfuse/client` stays out of the Vite app's tree. It tracks the current JS SDK major (`@langfuse/client` / `@langfuse/otel` 5.x, the v4-compatible generation) on top of `@opentelemetry/sdk-node` 0.222+; `@langfuse/otel` peers on OTEL core 2.x, so an older `sdk-node` drags in a second, incompatible OTEL core. `npm run seed` uploads `dataset.json`; `npm run eval` runs the experiment. `expectedOutput` in the dataset is a **grading rubric, not a literal answer**, because territory data is a live Google Sheet and frozen answers would rot. The dataset must never contain real publisher names.
- **Known duplication**: `MODEL`, `MAX_TOKENS` and `MAX_CONTINUACIONES` exist in both `supabase/functions/ask-territorios/index.ts` and `scripts/eval/agent.mjs`. Change both together.
- **`pause_turn`**: the MCP connector runs tools in a server-side loop at Anthropic; when that loop runs out of iterations the response comes back with `stop_reason: "pause_turn"` and no final text. Both the edge function and the eval agent re-send the paused assistant turn (up to `MAX_CONTINUACIONES`) — never add a "continue" user message. An empty final answer is returned as an error, not as a blank `200`.
- **Env vars**: `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_BASE_URL`, `LANGFUSE_ENVIRONMENT` — set as Supabase secrets for the deployed function and in a gitignored root `.env` for the scripts.

### RLS / DB performance note (from README)

Row Level Security policies use an `is_admin()` function with `SECURITY DEFINER` and a fixed `search_path` to avoid recursive-policy slowdowns. If adding new RLS policies that need an admin check, reuse `is_admin()` rather than inlining a subquery against `profiles`. `is_admin()` requires `role = 'admin'` **and** `is_active = true`; it must stay executable by `authenticated` (policies evaluate it with the caller's privileges) but not by `anon`.

Only one migration lives in the repo (`supabase/migrations/20260926115421_harden_rls_profiles_audit_is_admin.sql`); the earlier ones were applied from the Supabase dashboard and exist only in the project's migration history. Current policy intent: a user reads only their own profile and admins read all; `audit_logs` inserts must carry the caller as `actor_id`, and non-admins may only log `user_logout`; trigger functions are not executable by any API role (triggers don't check `EXECUTE` when firing).

### MCP server (`mcp-server/`)

Read-only stdio MCP server (`@modelcontextprotocol/sdk`) exposing 8 tools, all defined in `mcp-server/tools.js` and shared with the remote HTTP endpoint (`api/mcp.js`):

- **State**: `territorios_listar`, `territorios_buscar_por_id`, `territorios_vencidos` (assigned >4 months ago), `territorios_estadisticas`.
- **Time**: `territorios_actividad` — what was assigned/completed in a date range, with `evento` (asignados/completados/ambos) and `agrupar` (mes/zona/publicador/territorio). When `agrupar !== 'ninguno'` it deliberately omits the event list and returns only group totals, to keep the answer inside Haiku's token budget.
- **People**: `territorios_buscar_por_publicador` (everything about one publisher; `soloActuales` defaults to `true` only when no date filter is given), `publicadores_listar` (who exists, name resolution, ranking).
  **Names match by substring on purpose** (so "nuria" finds "Núria" and a bare surname finds whoever carries it) — but when a query resolves to more than one canonical publisher, the tool sets `resumen.ambiguo` and returns `resumen.porPublicador[]` with **every joint figure nulled**. It used to aggregate across people behind a ⚠️, and the model quoted the merged number anyway: a warning next to a wrong figure loses to the figure. Don't reintroduce a combined total for an ambiguous name, and don't "fix" this by tightening `coincideTexto` — `publicadores_listar({buscar})` depends on the loose match to resolve half-typed names.
- **Staleness**: `territorios_sin_trabajar` — longest since last completion, free or assigned. Not the same as `territorios_vencidos`; the tool descriptions say so explicitly because the model conflates them otherwise.

`mcp-server/query.js` holds the shared query logic (event extraction from history, publisher indexing, pagination, output date formatting). Two invariants worth preserving: raw sheet strings never reach the output (`fechaNormalizada` emits ISO in `structuredContent`, `DD/MM/YYYY` in text, and says so explicitly when a date is unreadable), and publisher names are always cited via `nombreCanonico` so the same person isn't spelled two ways across answers.

It has its own `package.json`/`node_modules`, separate from the root app. Its only coupling to the main app is importing `fetchTerritoryData` from `src/lib/sheets.js` and the helpers in `src/lib/dates.js` — keep those stable, or update `mcp-server/data.js`, `query.js` and `tools.js` accordingly. Note the zod version skew: `mcp-server/node_modules` has zod 4 but `api/mcp.js` resolves zod 3 from the root; stick to schema APIs valid in both. All tools are annotated `readOnlyHint: true` and must stay read-only (the sheet itself is never written to by this codebase).

## Notes

- Entry point is `src/App.jsx` via `src/main.jsx`. `Dashboard` (which pulls in recharts) and `AdminPanel` are `React.lazy` chunks so the first load — the map — doesn't download them.
- `scripts/import-kmls.js` is the only KML importer (the old one-off `convert-kml`/`process-kmls`/`debug-*`/`process-logo` scripts were removed). It writes compact JSON with 2-D coordinates rounded to 6 decimals, in natural file order, so regenerating it is deterministic.
- **Sheet content is untrusted HTML-wise.** Anything interpolated into a Leaflet popup or `divIcon` string goes through `escapeHtml` in `Map.jsx` — Leaflet sets those as `innerHTML`, and anyone with edit access to the sheet controls the text. React-rendered text is already escaped.
- Deployment is Vercel with SPA rewrites (`vercel.json`); the build step's KML→JSON conversion runs automatically on each deploy.
- **Supabase keepalive**: the Free plan pauses a project after 7 days without activity. A Vercel Cron (`crons` in `vercel.json`, daily at 06:17 UTC — Hobby allows at most one run a day) calls `api/keepalive.js`, which runs a real PostgREST query (`profiles?select=id&limit=1`) with the anon key: RLS returns `[]`, but the query reaches Postgres. Daily rather than weekly on purpose — a 7-day interval against a 7-day threshold has no margin. It reads `SUPABASE_URL`/`SUPABASE_ANON_KEY`, falling back to the `VITE_` variables the build already has, and enforces `CRON_SECRET` only when it is set (Vercel sends it as a Bearer token). It answers 502 when Supabase fails, so a failed run shows up as an error in Vercel's cron logs. Crons only run on the production deployment. **Backup**: `.github/workflows/supabase-keepalive.yml` runs the same query straight against Supabase daily at 18:43 UTC (plus `workflow_dispatch`), independent of Vercel; it fails the job — and GitHub emails — when Supabase doesn't answer 2xx. It needs repo secrets `SUPABASE_URL` and `SUPABASE_ANON_KEY`, only runs from the default branch, and GitHub disables scheduled workflows in a public repo after 60 days without repo activity (re-enable from the Actions tab).
- The app and README are in Spanish (territory/zone/publisher domain terms: "territorio", "zona", "publicador", "vencido" = expired). Keep user-facing strings and MCP tool descriptions in Spanish for consistency with the existing codebase.
