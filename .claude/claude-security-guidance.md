# Security guidance — UpStone / Uri Constructions Tracker

This file tells the in-session security reviewer what matters in THIS codebase.
It is additive to the plugin's built-in checks. Rules are guidance for the
reviewer, not hard guardrails — pair with hooks or CI for hard enforcement.

Source of truth for the full discipline: `~/.claude/CLAUDE.md` domain checklists.
This is the distilled, enforce-while-coding subset.

## Money & financial integrity (highest priority)
- Every total, subtotal, variance, and KPI must sum its visible rows exactly.
  Flag any aggregate that cannot be reconciled to the rows it claims to total.
- No floating-point money math that can drift. Use integer minor units or a
  decimal type; never compare or round money with naive floats.
- A wrong subtotal usually means a wrong KPI elsewhere — flag the cascade.
- Currency, timezone, and date-boundary handling must be explicit, never implicit.

## Multi-tenant isolation (lender → owner → builder, plus LP)
- Every data read and write must be scoped to the correct party. Flag any query
  that returns rows without an owner/tenant/org filter (e.g. `.objects.all()`,
  unfiltered `select *`, missing `where org_id = ...`).
- One party (builder, owner, LP) must never see another party's financial data.
- Payment flow has float between levels (lender→owner→builder). Flag logic that
  could leak, double-count, or misattribute funds across levels.

## Database / RLS (Supabase)
- Every table must have RLS enabled. Flag a new table or migration without it.
- Every view needs explicit grants; `revoke all` before `grant select`.
- `SECURITY DEFINER` functions must set `search_path = pg_catalog, public`,
  own as `postgres`, and use `(select auth.uid())`.
- The browser must never write directly. All writes go through server RPCs or
  server actions. Flag client-side code that writes to the database directly.

## Secrets
- No hardcoded secrets, API keys, tokens, or connection strings in code.
  Flag literal `sk_live_`, `AKIA`, service-role keys, or `.env` values inline.
- The Supabase service-role key must NEVER appear in client code or client bundles.
- Base44 / third-party credentials load from a secret manager, not source.

## External APIs (Base44, payment data, any fetch)
- Every outbound call needs a timeout and defined error handling. Flag fetches
  with no timeout and no catch.
- Validate and constrain any URL that comes from data, not code (SSRF).
- Never leak stack traces, keys, or internal IDs in error responses.

## Injection & unsafe APIs
- No SQL/command/template injection from unsanitized input.
- No `eval`, `new Function`, `os.system`, `child_process.exec` on dynamic input.
- No `innerHTML =`, `dangerouslySetInnerHTML`, or `document.write` with
  user/data-derived content. Use safe DOM APIs or proper escaping.

## Imports / file upload (when ingesting Excel/CSV the project relies on)
- Guard against formula injection, zip bombs, path traversal, oversized files.
- Duplicate detection at the DB level (hash index), not only in app code.

## AI / LLM features
- Treat any model-readable content (uploaded PDFs, scraped pages, user text) as
  untrusted. Validate model output against a schema before it touches the DB or
  triggers an action. Cost caps and timeouts on every model call.
