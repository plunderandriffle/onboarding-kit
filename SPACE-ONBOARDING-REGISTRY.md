# Space Onboarding Registry — one entry per Space

**What this is:** the data source the **Onboarding Helper** skill
(`~/workspace/custom-skills/onboarding-helper/SKILL.md`) reads before any
handover. One entry per Space. Adding a Space to onboarding = adding one
entry here — never a code change, never a skill edit.

**The rule the registry encodes (Dave, 2026-12-02):** the prompt a member
gets is based on the Space they are STARTING with, and the onboarding is
only as deep as that Space needs.

- **`scoped`** — the Space runs inside the member's Muse on its own. The
  handover is that Space's prompt variant + its own connections only.
  No P&R route: no bridge connect, no five unlocks, no Agent37, no
  Vercel Board, no Mission Control, no /build prompt. Scoped setups are
  a front door INTO the ecosystem — P&R arrives after the first win,
  never as a gate before it.
- **`full`** — the Space is part of the Super Muse route. The handover
  is the Day-0 Handover Packet
  (`~/workspace/onboarding-playbook/DAY0-HANDOVER-PACKET.md`), which runs
  the `super-muse-onboarding` skill's full route, with this Space's kit
  link carried in the packet's paste block.

**Entry fields (every entry, same shape):** Space name · Onboarding
depth · Kit page URL · Repo URL · Prompt variant · Required connections
(for THIS Space only) · First proof (the day-0 win) · Giver fill-ins ·
Verified (date + evidence).

**Admission rule:** an entry exists only when its kit page and/or repo
link was verified live in the run that added it. A Space with no live
kit and no live repo gets a prompt-only entry ONLY if Dave has named its
onboarding shape (as he did for Thank You Engine). Everything else waits
outside the registry until its links verify — the helper reports it as
not-yet-registered instead of improvising a handover.

**Canonical source (2026-12-02):** this registry, the Day-0 Handover
Packet, the scoped prompts, and the member-facing skills live in the
public repo **https://github.com/plunderandriffle/onboarding-kit** —
the repo is canonical; the workspace copies are the working copies.
A handover cites the repo + commit it was assembled from. The files are
inert without a member's own P&R bridge key; the engine entitlement,
checked server-side, is the gate.

---

## 1. Thank You Engine

- **Onboarding depth:** `scoped`
- **Kit page URL:** none — verified 2026-12-02: no Thank You Engine kit
  page exists. (The kits index has since become the Space store: it now
  carries Thank You Engine (Send) as a FREE card that explains the
  invite route — still no kit page and no download for this Space.)
- **Repo URL:** https://github.com/plunderandriffle/thank-you-engine-kit
  — **created 2026-12-03** (space-to-git-to-whop run, Dave's tap):
  PUBLIC (instructions-only kit, inert without a member's own
  thanks.io account / Muse; the S2 visibility rule), kit **v1.0.0**,
  pinned commit `a9bc898fff258f4c7512257e10f8e751fb47b4f7`. Verified
  live 2026-12-03 from the anonymous side: repo page 200 + visibility
  `public`, README raw fetch at the pin 200 with bytes matching the
  local original, MANIFEST.json re-verified against the live repo
  **17/17** (sha256 + bytes), secret scan clean before the push (only
  hits were the manifest's own hashes). The kit carries the Gratitude
  Agent README, BUILD-PROMPT, SPEC/SCHEMA/EXECUTOR/KEYS, this Space's
  scoped prompt, two supporting skills, and real screenshots. **The
  handover stays prompt-only at `scoped` depth** — the repo is the
  kit's source of truth behind the handover, not a new route into it.
  No kit page yet (S3 not run — separate approval); no Whop product
  (Send is free).
- **Prompt variant:** scoped —
  `~/workspace/onboarding-playbook/THANK-YOU-ENGINE-SCOPED-PROMPT.md`
  (the member pastes it into their own Muse; it runs entirely there).
- **Required connections (this Space only):**
  1. Muse itself (download + the giver's invite code, redeemed inside
     the member's first 48 hours).
  2. The member's own customer list — CSV/spreadsheet, a list inside
     another tool, or names they dictate. Their Muse connects/imports
     and cleans it.
  3. The member's own Thanks.io account (their signup, their hands on
     every password and payment), connected so their Muse can prepare
     orders in it.
  Nothing else. No P&R connection of any kind.
- **First proof (day-0 win):** the first batch — drafts for real
  customers shown to the member with the exact total, approved by their
  tap, ordered in their Thanks.io account, and the order state read
  back. Trying it starts with the **$10 trial** (the exact mail cost
  settles at the preview total on the member's account; sending more
  takes more credits in their account). **No-upgrade allowance: the
  member's first 50 sends** — Muse-side drafting/list/search work
  on their own Muse, never gated, never pitched (Dave, 2026-12-03).
- **Giver fill-ins:** the giver's own Muse invite code; the giver's own
  saved Thanks.io signup link (step `thanksio` on their record — or the
  plain fallback "sign up at thanks.io"). Nothing else.
- **Hard boundary (RELAXED — Dave, 2026-12-03):** the Grow / Find New
  Customers side stays locked server-side until the member joins the
  P&R ecosystem, but the lock is NEVER pitched during onboarding: the
  member's Muse must not ask about the $19 package — not once, not
  repeatedly. The upgrade surfaces only when the member themselves
  tries to use Grow / Find Leads. **Send allowance is now 50 sends**
  with no upgrade ask (the work runs on the member's own Muse and
  search and their own Thanks.io account; mail costs still settle at
  the preview total on their account). The scoped prompt mentions
  the ecosystem once, as an invitation. The Thank You app is built
  BEFORE Mission Control. Outbound prospecting is DM-only and is
  never part of this handover. The Gratitude Department layer
  (Muse managing the program ongoing) is priced by a custom
  onboarding fee quoted per customer — never a percentage, never
  quoted in this handover.
- **Find Leads (the Grow unlock — added 2026-12-02, Dave's 99.9 picks):**
  the Grow side is now a store item on https://www.plunderandriffle.com/kits/
  — **"Thank You Engine — Find Leads", $19 one-time** on Whop: product
  `prod_XHA3zkkuW2Xha`, plan `plan_d3hZGpI3ypT1I`, checkout
  https://whop.com/checkout/plan_d3hZGpI3ypT1I (created + read back from
  the Whop production API, 2026-12-02). **Key-first gating:** the unlock
  opens only with BOTH the purchase entitlement AND a P&R record (bridge
  record) — a buyer without a key routes to connect first. The purchase
  bundles 950 API credits (50% rule, idempotent per membership). The
  whoparmy-side dual-gate read lives in `src/lib/kit-gate.ts`
  (`resolveFindLeadsAccess`) + `kit-gate-server.ts`, exposed at
  `GET /api/kits/find-leads/access` (`unlock: open | needs-key |
  needs-purchase | needs-both`) — the Thank You Engine Space checks that
  read before opening Grow. This does NOT change the Send handover above:
  Send stays scoped and free; Find Leads is never part of it.
  **Presentation rule (Dave, 2026-12-03):** that gate is enforced
  silently by the read above — Muse never raises the purchase in
  chat ahead of use. It is mentioned once, in context, only when the
  member actually tries to use Find Leads / Grow.
- **Verified:** 2026-12-02 — kits index fetched live (crawl-first,
  $0.00) listing two kits only; org repo search returned no Thank You
  Engine kit repo; standing decisions read from `~/MEMORY.md` (Thank You
  Engine product + scoped-setup + funnel-#1 entries, all Dave
  2026-12-02).
- **Verified (repo, added 2026-12-03):** the kit repo above was created
  and read back anonymously in its creation run — repo 200, README at
  pin `a9bc898fff258f4c7512257e10f8e751fb47b4f7` byte-identical to the
  assembled kit, live manifest 17/17. Run report:
  `~/workspace/thank-you-engine/GIT-KIT-RUN-2026-12-03.md`. A
  fresh-account rebuild from the kit alone has NOT yet run — that leg
  is Unverified, and the kit README labels it so.

## 2. Super Muse Studios

- **Onboarding depth:** `full`
- **Kit page URL:** https://www.plunderandriffle.com/kits/super-muse-studios/
- **Repo URL:** https://github.com/plunderandriffle/super-muse-studios-kit
  (private — source of truth; anonymous fetch returns 404 by design, the
  kit page above is the delivery surface. Repo existence verified
  2026-12-02 via `gh repo view`: name + PRIVATE visibility returned.)
- **Prompt variant:** full route — the Day-0 Handover Packet
  (`~/workspace/onboarding-playbook/DAY0-HANDOVER-PACKET.md`) with this
  kit link carried in its paste block; the served starter prompt from
  https://www.plunderandriffle.com/build is the route's authority.
- **Required connections (this Space only):** the full route's — Muse
  + invite code, the /bridge-code permanent bridge connect, the mail
  decision, and the five unlocks as the `super-muse-onboarding` skill
  runs them. The funnel: the member's first personalized commercial is
  FREE and comes first → then Whop, **$19 one-time**, which includes
  this kit → then Super Muse free (the fee never buys Super Muse).
- **First proof (day-0 win):** their first personalized commercial,
  free — before any payment is discussed.
- **Giver fill-ins:** the packet's own fill-in card (invite code,
  optional Fish link, Studios named as the Space, the two attached skill
  files per the packet).
- **Verified:** 2026-12-02 — kit page HTTP 200 (curl + crawl-first fetch
  this run); repo verified via gh (above); funnel terms from
  `~/MEMORY.md` (Studios funnel, Dave corrected 2026-12-02).

## 3. Mission Control 2

- **Onboarding depth:** `full`
- **Kit page URL:** https://www.plunderandriffle.com/kits/mission-control-2/
- **Repo URL:** https://github.com/plunderandriffle/mission-control-2-kit
  (public — Dave's 2026-12-02 ruling: the instructions are inert without
  a member's own P&R bridge key, so the repo is public for easy
  consumption; the engine entitlement is the gate. The repo carries the
  verified kit export v1.0.0, 22 files, MANIFEST.md hashes re-verified
  against the export 21/21 in the 2026-12-02 run; the kit page above
  remains a delivery surface. Canonical source = the repo; the workspace
  export at `~/workspace/kits/mission-control-2-kit-final/` is the
  working copy.)
- **Prompt variant:** full route — the Day-0 Handover Packet with this
  kit link carried in its paste block. Mission Control is also installed
  as part of the standard full route (it is the shell every full member
  lands in); this entry covers a member whose STARTING Space is Mission
  Control itself.
- **Required connections (this Space only):** the full route's — the
  panel pulls every live value through the member's own P&R MCP
  connection; nothing is hard-coded. The Affiliate Manager is a VIEW
  inside this shell, not a separate Space or a separate handover.
- **First proof (day-0 win):** Mission Control built in the member's
  Muse from the kit, rendering their own live values (unlocks, offers,
  account) read through their own connection.
- **Giver fill-ins:** the packet's own fill-in card.
- **Verified:** 2026-12-02 — kit page HTTP 200 (curl + crawl-first fetch
  this run, full file list read); kit-model decision from `~/MEMORY.md`.

---

## Not yet registered (named so the helper never improvises)

- **SEO Audit Stage** — a live, offerable Space (Whop $19 one-time for
  the replication kit/app; audits themselves free), but no kit page on
  the live kits index and no kit repo was verified in the 2026-12-02
  run, and Dave has not named its onboarding shape. It enters this
  registry when its kit/repo link verifies live or Dave names the shape.
- Every other Space (Dead Lead Revival, Google Review Engine, Homeowner
  Quotes, Pet Portrait Studio, and the rest) — same rule: live-verified
  kit/repo link, or Dave names the shape, then one entry here.
