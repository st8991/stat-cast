# Development rules

Rules for every person and coding agent changing this repo. They collect lessons from short engineering
and design videos (UI polish, plan review, side-bug logging, a 20-attack security checklist), turned into
standard practice. Where a rule here conflicts with CLAUDE.md, CLAUDE.md wins.

## 1. Owner rules (always)

- **No AI attribution.** Never add a `Co-Authored-By: Claude` trailer, a `Claude-Session` line or a
  "Generated with Claude Code" line to a commit, PR title or PR description. `.claude/settings.json`
  turns attribution off; if a tool appends one anyway, remove it before pushing.
- **Hard rules live in enforcement, not in prose.** Anything that must never happen (pushing to `main`,
  committing a secret, network calls in tests, reading a sealed test set) is enforced by a hook, a
  settings deny rule, branch protection or a CI check. Instruction files like this one hold guidance only.
- **The code is the memory.** When a lesson comes up, first try to turn it into a type, a lint rule, a test
  or a CI check, because those run every time and can't drift. Write a note only for what code can't hold
  (why a decision was made, a business rule).

## 2. Code

- **No `any` in TypeScript.** Strict mode, real types at every boundary; `unknown` plus a check when the
  shape is truly unknown.
- **Typed Python.** Type hints on every public function, checked by pyright or mypy in strict mode, with
  ruff for lint, all enforced in CI. Types carry the memory between agents.
- **Comments that earn their place.** No comments or docstrings that justify a quick fix. Public functions
  get a one-line purpose docstring; a "why" comment goes only where the code is truly non-obvious. A
  workaround gets a ticket id (`TODO(S-031)`), not a defence.

## 3. How agents work here

- **Plan review before building, in a fixed order.** Before an epic or a large change is built, review the
  plan as product (scope: expand, hold or reduce), then design (score each design area 0-10 and say what a
  10 looks like), then architecture last (data flow, edge cases, tests), so the last reviewer sees the final
  plan. Only matters of taste go to the owner as questions.
- **Log side bugs, don't fix them mid-ticket.** A bug, risk or debt noticed outside the current ticket goes
  to the findings ledger (`docs/FINDINGS.md`, created on first use) with file, line, a one-line repro, a short key (where plus
  what) and a `seen` count. A repeat bumps the count instead of adding a line. Findings are triaged at
  refinement (fix now, later, or won't fix with a reason); fix-now items become their own small tickets,
  each reviewed and tested. A reviewer sends back any diff that fixes something outside its ticket with
  "move this to findings".
- **Reflect, then propose; the owner approves.** At the end of a sprint or a large task, list what went
  wrong more than once and propose a lesson. A lesson is added only after the owner approves it, code
  first (section 1). Lessons that stop helping are removed. Later, past agent session logs (kept on the
  owner's machine) can be mined for corrections that repeat, and those become proposed rules too.
- **Count the tries.** When a result came from searching settings or retrying, report how many were tried
  next to the result, so "best of 300" is never read as "first try".

## 4. UI: don't let it look vibe coded

**Prompt with named design moves, never "make it modern" or "clean".** A ticket that touches a screen names:
1. Visual hierarchy: the one number or state that must be read first, and it is the largest thing.
2. A type scale: four fixed sizes (for example 72, 28, 16 and 14 px), nothing in between.
3. Spacing in multiples of 8 px (8, 16, 24 ...) with aligned columns.
4. Colour roles: one accent colour, one colour for danger, greys from one family, and one primary button
   per view.
5. Depth with restraint: layers only where they separate content; text stays solid and readable.
6. Light and background: any image or gradient sits behind empty space, never behind numbers or text.
7. States: empty, loading, error and refused, each written out.

**Checklist before a screen ships:**
- Everything lines up on one grid; every section has a title.
- One family of greys; no text under 13 px, no thin weights for body text; button labels on one line.
- Ids, hashes and codes in a monospace font with a slashed zero.
- The focus outline stays visible; every action works from the keyboard.
- No sideways scrolling at 375 px wide; no layout shift when data loads (reserve the space).
- Motion is smooth or absent, and off under `prefers-reduced-motion`.
- Errors say what went wrong and what to do next, never just "Failed".
- Quotation marks in pull quotes hang outside the text edge; things that belong together fade in together.
- Shadows, if the design uses any, are soft and tinted toward the surface colour, never pure black.

**Button feedback that earns its place:**
- Hold to confirm for destructive or costly actions, so a stray tap can't trigger them.
- A "Copied" state on anything copyable.
- A loading state until the server confirms, then the new state; never an optimistic "Done".
- A short shake plus a plain-words reason when a request is refused.
Skip decoration such as confetti or like bursts.

**Make the checklist testable.** Where CI can check a rule, it does: run axe and Lighthouse on the built
site and check the visible focus ring, colour contrast, no horizontal overflow at 375 px, reserved image
sizes (no layout shift), minimum font size and weight, inline error text next to the field, and Open Graph
title and image tags on public pages.

**Review pass.** Before a UI change ships, run a redline review in the style of the `unslop-ui` skill: first
list what looks generic or off (spacing, greys, type, empty states), then fix it.

**Components.** Ask the owner before adding a component library. If one is added to a React app, prefer shadcn/ui: its components are copied into the repo and owned there, with accessible focus and keyboard defaults.

## 5. Security checklist

Each row is a known attack with its standard fix. Code review (and a linter where named) blocks a change
that breaks one. Rows that don't apply to this repo's stack are left out; add them back if the stack changes.

| Attack | Fix |
|---|---|
| Postgres view skips row-level security | Postgres views run as their owner and ignore row-level security unless created `WITH (security_invoker = true)`. Test that one user or tenant can't read another's rows through any view. |
| Spoofed client IP header | Behind Cloudflare, trust only `CF-Connecting-IP`, never `X-Forwarded-For` or `X-Real-IP` from the request. Lock the origin so only Cloudflare can reach it. |
| Predictable tokens | Make every token, reset link, invite code and API key with a secure generator: `secrets` in Python, `crypto.getRandomValues` or `crypto.randomUUID` in JavaScript. Never `random` or `Math.random` (fine for visuals, never for secrets). |
| Timing attack on a secret check | Compare secrets, signatures and API keys in constant time: `hmac.compare_digest` in Python, `crypto.timingSafeEqual` in Node, or compare HMAC digests in Workers. Never `==`. |
| Template injection | Never build a template from user input. Keep autoescaping on, and sandbox any template a user can supply, including prompt templates. |
| Slow regex (ReDoS) | No nested quantifiers like `(a+)+` on user input; cap input length before matching; time out long matches. |
| Hand-rolled crypto (padding oracle) | Use authenticated encryption (AES-GCM or a vetted library's default); never write your own encryption or padding. |
| Cache poisoning | Never cache a response that depends on who is signed in or carries personal data (`Cache-Control: private, no-store`); key caches on every header that changes the response. |
| Prototype pollution | Never deep-merge or assign untrusted objects into plain objects; reject `__proto__`, `constructor` and `prototype` keys, or use `Object.create(null)` and `Map`. |
| Leaked source and business logic | Production builds strip comments and source maps (none served publicly); pricing, plan and permission logic stays on the server. |

Most relevant here: the warehouse is Neon Postgres and the web app runs on Cloudflare, so the row-level security, view and client-IP rows apply as soon as there is per-user data.
