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
  No P&R route: no bridge connect, no unlock ladder, no Agent37, no
  Vercel Board, no Mission Control, no /build prompt. Scoped setups are
  a front door INTO the ecosystem — P&R arrives after the first win,
  never as a gate before it.
  **One named exception — Thank You Engine (Dave, 2026-12-03;
  reset 2026-12-07):**
  scoped **plus bridge-lite**. Its prompt routes the member through
  the gift link first (the token mint is gift-bound — plain
  /bridge-code does not attach a gift) and opens with a single
  bridge connect used for exactly three
  things: the attribution snapshot (who referred the member), the
  thanks.io signup-link resolution from the referrer's record, and
  saving a link the member volunteers for product setup (their own
  thanks.io link — product setup, not an affiliate-signup goal).
  Still no unlock ladder, no Agent37,
  no Mission Control, no /build prompt, no BYOK spend — the connect
  exists because a cold download of the public kit cannot resolve
  the signup link, and an unattributed signup cannot be fixed
  afterward. See entry 1.
- **`full`** — the Space is part of the Super Muse route. The handover
  is the Day-0 Handover Packet
  (`~/workspace/onboarding-playbook/DAY0-HANDOVER-PACKET.md`), which runs
  the `super-muse-onboarding` skill's full route, with this Space's kit
  link carried in the packet's paste block.


**The goal every entry serves (Dave, 2026-12-03):** the starting
Space named here is not the first item in a catalog pitch — it is
**the member's 1 Space**. The goal is Muse + that 1 Space, with the
first win in it before anything else. Afterwards the member's own
Muse gradually introduces more, **one next Space at a time, only
when a real need in the member's life or business appears**, shaped
around what it has learned about their life and paced at the member's
comfort; a declined or unanswered suggestion rests. Promotion of any
entry sends no links — the angle or the Space is what is promoted,
conversion runs through a keyword comment or DM, and any link is
resolved internally by the Affiliate Manager only at that private
moment, never in a post, group post, or comment.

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
  PUBLIC (buildable kit — full source ships in-kit; inert without a
  member's own thanks.io account / Muse; the S2 visibility rule),
  kit **v1.1.5**,
  pinned commit `8d9fd991d353c591d291583826c6938bd034fc2a`
  (re-sync to the live Space's current build, 2026-12-06 —
  $10-free-credit line per Dave's 2026-12-04 ruling, clarified
  first-50-sends copy, bounded board loads (server 6s / gateway 6s /
  client 15s), Trifecta warm skin, fresh-member harness 25/25 +
  harness 19/19, MANIFEST verified 64/64, secret scan clean;
  supersedes the v1.1.3 pin `a6c7d7c402d8e2ba60111e1e31b9dae24fdf99d0`
  — v1.1.4 (Find Leads UNLIMITED + Telegram upsell card) shipped
  2026-12-05 without a registry re-pin. The v1.1.3 pin was the
  teeth-alignment commit, 2026-12-03 — docs only, no source change;
  see Verified (v1.1.3) below. It superseded the v1.1.2
  Phase E N-fix-cycle pin `efe48bff3fa4baed89a8373634812e467ec675a9`,
  which superseded the v1.1.1
  pin `69588723d6014dfff52d63e2c3f179ec52e8823a`: N1 vendor-client
  cold route, N2 paint-lane assets shipped in kit, N3 Find Leads dual
  gate enforced in code, N4 one-story outreach docs, N5 harness
  README; see Verified (v1.1.2) below. The v1.1.1 pin was the
  Phase E correction-cycle commit, 2026-12-03 — superseding the v1.1.0
  pin `8a21a5e6855d157f427f7e3c63a48849f340a428`: vendored SDK, shipped
  build configs + local harness, 50-lead caps, Find Leads find-only
  separation + dual gate, code-enforced draft constraints, Grow
  copy-CTA export; see Verified (v1.1.1) below. The v1.1.0 pin was the
  Phase B completion commit, 2026-12-03 — superseding the first v1.1.0
  pin `72cb444b02deb906aff6fd77120853f878d2e8e5`: actions.ts re-exported
  with the live bridge hardening + member-skills pin reference added)
  (v1.0.1 was `5922751e6ef4e4fdcc56afb54839a80a7b33b306`;
  v1.0.0 was `a9bc898fff258f4c7512257e10f8e751fb47b4f7`). Verified
  live 2026-12-03 from the anonymous side: repo page 200 + visibility
  `public`, README raw fetch at the pin 200 with bytes matching the
  local original, MANIFEST.json re-verified against the live repo
  at the pin (50/50 at the v1.1.0 pin — see Verified (v1.1.0) below;
  the 17/17 figure was the v1.0.2 instructions-only manifest), secret
  scan clean before the push. The kit carries the Gratitude
  Agent README, BUILD-PROMPT, SPEC/SCHEMA/EXECUTOR/KEYS, this Space's
  scoped prompt, the verbatim buildable `source/` export with
  ACTIONS/PRIVILEGED/AGENT/CATALOGS/VERIFY docs, the bundled `seo-gaps`
  skill, and real screenshots. **The
  handover stays prompt-only at `scoped` depth** — the repo is the
  kit's source of truth behind the handover, not a new route into it.
  No kit page yet (S3 not run — separate approval); no Whop product
  (Send is free).
- **Prompt variant:** scoped — `THANK-YOU-ENGINE-SCOPED-PROMPT.md`
  in this repo (canonical), with a byte-identical copy in the TYE kit
  at its pin (the member pastes it into their own Muse; it runs
  entirely there).
- **Required connections (this Space only):**
  1. Muse itself (download + the giver's invite code, redeemed inside
     the member's first 48 hours).
  2. The member's own customer list — CSV/spreadsheet, a list inside
     another tool, or names they dictate. Their Muse connects/imports
     and cleans it.
  3. The member's own Thanks.io account (their signup **through the
     link resolved from the referrer's record** — ladder in the
     bridge-lite note below and in Giver fill-ins; their hands on
     every password and payment), connected so their Muse can prepare
     orders in it. After signup, if the member volunteers their OWN
     thanks.io link, their Muse saves it on their own record, read
     back — product setup, not an affiliate-signup goal.
  **Plus bridge-lite (Dave, 2026-12-03 09:55, superseding the older
  "no P&R connection" line; gift routing reset 2026-12-07):** the member
  arrives through the gift link first (the gift invite carries the
  inviter; the token mint is gift-bound), so their Muse can resolve the INVITER's
  thanks.io link for the signup, snapshot the attribution, and save
  a thanks.io link the member volunteers after signup. Still NO BYOK spend,
  NO Mission Control requirement, NO full onboarding route.
- **First proof (day-0 win):** the first batch — drafts for real
  customers shown to the member with the exact total, approved by their
  tap, ordered in their Thanks.io account, and the order state read
  back. Trying it starts with the **$10 trial** (the exact mail cost
  settles at the preview total on the member's account; sending more
  takes more credits in their account). **No-upgrade allowance: the
  member's first 50 sends** — Muse-side drafting/list/search work
  on their own Muse, never gated, never pitched (Dave, 2026-12-03).
- **Giver fill-ins:** the giver's own Muse invite code — and that is
  the only fill-in (REFERRAL CHAIN, Dave 2026-12-03 09:52): the
  thanks.io signup link is NEVER filled in or handed over as a raw
  link; the member's Muse resolves the inviter's saved thanks.io
  link from the inviter's record at signup time (no referrer → admin
  default; inviter with no saved link → honest gap, member chooses,
  never a silent substitution).
- **Hard boundary (RELAXED — Dave, 2026-12-03):** the Grow / Find New
  Customers side stays locked server-side behind the dual gate —
  the $19 Whop purchase AND a P&R bridge record, either alone stays
  locked — but the lock is NEVER pitched during onboarding: the
  member's Muse must not ask about the $19 package — not once, not
  repeatedly. The upgrade surfaces only when the member themselves
  tries to use Grow / Find Leads. **Send allowance is now 50 sends**
  with no upgrade ask (the work runs on the member's own Muse and
  search and their own Thanks.io account; mail costs still settle at
  the preview total on their account). The scoped prompt mentions
  the ecosystem once, as an invitation. The Thank You app is built
  BEFORE Mission Control. Outreach is NOT a Find Leads / Space
  feature: it is the member's own Muse working outside the Space
  (a capability armed by the kit's AGENT.md + skill pack) — search
  → DM + email drafts, approved per item and per channel, sending
  via the member's own channels; postal thank-you cards to
  prospects are retired. (The old Day-0 offer step is DELETED —
  affiliate signups are not an onboarding step, reset 2026-12-07.)
  The Gratitude Department layer
  (Muse managing the program ongoing) is priced by a custom
  onboarding fee quoted per customer — never a percentage, never
  quoted in this handover.
- **Whop front door (added 2026-12-03, Wave 1 Phase A):** Thank You
  Engine is the front door and Whop is its doorframe: the member
  arrives through Thank You Engine's Whop product (the TYE listing on
  Whop — Send free; the funnel's only Whop product is Find Leads,
  `prod_XHA3zkkuW2Xha` / `plan_d3hZGpI3ypT1I`, re-verified live on the
  Whop production API 2026-12-03: visible, $19 one-time) and/or the
  public front-door page https://www.plunderandriffle.com/thankyouengine.
  That arrival is attribution layer 2 (Whop) — it is captured at
  arrival and never merged with the vendor (thanks.io) layer or the
  P&R refCode layer; first arrival wins across all three. The member's
  Muse states, in the Step 0 checklist, which Whop surface the member
  arrived through and confirms it from the member's record where a
  read exists; where no read exists it says so plainly instead of
  assuming. No Whop purchase is required or pitched for Send — the
  only Whop fee in this funnel is Find Leads, which surfaces only at
  use (see the presentation rule below).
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
  **Find Leads scope (Dave, 2026-12-03 15:47–15:48):** Find Leads
  FINDS ONLY — 50 leads, unlimited worldwide, and it contacts no
  one. Outreach (contacting prospects) is not bundled in it and is
  not a Space feature — see the Hard boundary above.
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
- **Verified (v1.0.1, 2026-12-03):** the referral-chain + bridge-code
  gate release — kit v1.0.1 at pin
  `5922751e6ef4e4fdcc56afb54839a80a7b33b306`, read back anonymously:
  repo 200 + `public`, README at the pin byte-identical, live manifest
  re-verified **17/17**, S2 secret scan zero real hits before the push
  (incl. the `dashboard.thanks.io/r/` literal pattern and Dave's
  invite-code pattern), filtered AgentShield PASS. The paste-in
  `<<YOUR THANKS.IO SIGNUP LINK>>` fill-in is removed from the scoped
  prompt (both canonical copies, kept byte-identical). Run report:
  `~/workspace/thank-you-engine/KIT-V101-RUN-2026-12-03.md`.
- **Verified (v1.0.2, 2026-12-03):** the fold-in release — kit v1.0.2
  at pin `64018329e0fcab3cdaa18c970047ded0fb9d63aa`, read back
  anonymously: repo 200 + `public`, README + scoped prompt at the pin
  byte-identical, live manifest re-verified **17/17**, S2 secret scan
  zero real hits before the push, filtered AgentShield PASS. The
  scoped prompt's Day-0 Muse Mail lines + SEO Lite giver's-note
  bullet (added by parallel runs to the playbook copy only) are now
  folded into the kit, so the kit, playbook, and onboarding-kit
  copies of the prompt are byte-identical again; the v1.0.1
  referral-chain text is unchanged. Run report:
  `~/workspace/thank-you-engine/KIT-V101-RUN-2026-12-03.md` (v1.0.2
  section).

- **Verified (v1.1.0, 2026-12-03):** the buildable-git release (Wave 1
  Phase B, completed + re-verified 2026-12-03) — kit v1.1.0 at pin
  `8a21a5e6855d157f427f7e3c63a48849f340a428`, read back anonymously:
  repo 200 + `public`, MANIFEST.json re-verified against the live repo
  at the pin **50/50** (sha256 + bytes), `source/` export 25/25 files
  byte-identical to the live Space tree, 64 actions / 14 migrations /
  12 privileged contracts counted identically in source, ACTIONS.md,
  PRIVILEGED.md and SPEC.md, secret scan clean, filtered AgentShield
  PASS, inert test re-run on the buildable contents PASS. The kit now
  carries the verbatim `source/` export plus ACTIONS.md, PRIVILEGED.md,
  AGENT.md, CATALOGS.md and VERIFY.md, the bundled `seo-gaps` skill,
  and a pinned reference to the member skill library
  (`plunderandriffle/member-skills` PRIVATE @
  `777d75af6e32b40264ac8f08a18d06d38f9ad180`). README still labelled
  **Unverified** — the fresh-account rebuild (Phase E) has not run.

- **Verified (v1.1.1, 2026-12-03):** the Phase E correction-cycle
  release — kit v1.1.1 at pin
  `69588723d6014dfff52d63e2c3f179ec52e8823a`, read back anonymously:
  repo `public`, MANIFEST.json re-verified against an anonymous clone
  at the pin **59/59** (sha256 + bytes, 0 bad / 0 missing), `source/`
  export 34 files byte-identical to the live Space tree except
  `source/package.json` (SDK dependency deliberately pointed at the
  vendored tarball `source/vendor/space-sdk.tgz`), 64 actions / 14
  migrations / 12 privileged contracts, secret-pattern scan 0 hits,
  filtered AgentShield PASS, inert test PASS (public, anonymous,
  nothing in the kit sends or spends on its own). Carries the fixes
  for all 9 Phase E defects + 5 inventions from the first cold-build
  run; the Phase E re-run at this pin is the gate for the Unverified
  label.

- **Verified (v1.1.2, 2026-12-03):** the Phase E N-fix-cycle release —
  kit v1.1.2 at pin `efe48bff3fa4baed89a8373634812e467ec675a9`, read back anonymously:
  repo `public`, repo page 200, MANIFEST.json re-verified against an
  anonymous clone at the pin **63/63** (sha256 + bytes, 0 bad /
  0 missing / 0 extra), 65 actions / 14 migrations / 12 privileged
  contracts / 19 tables, secret-pattern scan 0 hits, filtered
  AgentShield PASS, inert test PASS. Fixes the cold re-run's deeper
  findings in the shipped source: **N1** the privileged mail-vendor
  client resolves from the member's own environment
  (`THANKS_IO_CLIENT_PATH` / `SPACE_WORKSPACE_ROOT` + their
  custom.thanks-io connector registration) — no house path remains in
  the shipped server/client source; **N2** the four paint-lane
  style-reference paintings ship in the kit
  (`source/assets/style-references/`, byte-identical) with
  member-relative reference/executor dirs; **N3** the Find Leads dual
  gate is enforced in code — `recordFindLeadsEntitlement` records the
  member-Muse read-back of both legs ($19 Whop purchase + P&R
  bridge record), `startProspectRun` refuses readably with no record
  or one leg, Autopilot sweeps wait, `getBoard` exposes
  `find_leads_access`; VERIFY Fixture 5 added, harness executes the
  gate cases (**18/18 PASS** from the kit tree, after a cold
  `bun install`; server + client typechecks clean); **N4** VERIFY
  Fixture 2 + SPEC tell one story (outreach = member-Muse lane
  outside the unlock; Find Leads finds only, 50 leads); **N5**
  harness README kit-relative. Kit deviations from the live house
  Space are documented in the kit README (live Space unchanged, its
  deploy still held). README still labelled **Unverified** — Phase E
  Run 4 DID run at this pin (F0/F2/F3/F4 + dual gate PASS, harness
  18/18, 0 inventions) and a fresh-chat re-run on 2026-12-03
  re-confirmed it (manifest 63/63, typechecks clean, harness 18/18);
  F1 (agent-to-agent connect) and F5 (first win) have NOT run, and
  they are what the Unverified label now rests on.

- **Verified (v1.1.3, 2026-12-03):** the teeth-alignment release —
  kit v1.1.3 at pin `a6c7d7c402d8e2ba60111e1e31b9dae24fdf99d0`, read
  back anonymously: repo `public`, MANIFEST.json re-verified against
  an anonymous clone at the pin **63/63** (sha256 + bytes). Docs
  only, no source change: README, KEYS.md and the scoped prompt now
  speak the live teeth build's language — the bridge code is bound
  to the invite, the exchange claims attribution server-side and
  returns the `onboarding` grant (`grant.attribution.vendorLink`),
  and the Day-0 checklist is server-tracked
  (`get_onboarding_state` / `complete_onboarding_step` /
  `get_onboarding_help`, with `prepare_gift_handoff` reporting the
  giver's link state). The scoped prompt in this repo and in the
  TYE kit at this pin are byte-identical. Still **Unverified** —
  F1/F5 remain, as above.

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
  + invite code, the permanent bridge connect (gift-bound via the
  gift link when a gift exists, else /bridge-code), the Rule 0
  check-first reads, the mail
  decision, and BYOK — one LLM key, Cheaper Inference first — as the
  `super-muse-onboarding` skill
  runs it, after the first win. The funnel: the member's first personalized commercial is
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
- **KEYLESS-USER WARNING (added 2026-12-03, KEY-GATE audit):**
  Mission Control 2 is a **full route — a P&R bridge key is
  required** (the kit is inert without the member's own bridge key,
  and every panel value reads through that connection). **Keyless
  scoped users (e.g. a Thank You Engine Send or SEO Lite member who
  has not yet had their first win) must NOT be sent here** — they
  will stall at the connect step. Mission Control arrives after the
  first win, as a graduation step, never as a Day-0 door. (Labelling
  inside the Space UI itself is a separate deploy, not yet done.)

## 4. SEO Lite

- **Onboarding depth:** `scoped`
- **Kit page URL:** none — free kit, no catalog/kit page (decided in
  the 2026-12-03 build run: free Spaces get no Whop product and no
  kit page in this pipeline pass).
- **Repo URL:** https://github.com/plunderandriffle/seo-lite-kit
  — **created 2026-12-03** (Git Agent run, Dave's tap): PUBLIC
  (inert rule: instructions + a stdlib-only scanner; no keys, no
  P&R call, no credits — it runs entirely inside the member's own
  Muse), kit **v1.0.0**, pinned commit
  `36051797c942b5c93cf325645f607ff0c1a6bbc2`. Verified live
  2026-12-03 from the anonymous side: repo page 200 + visibility
  `public`, raw README at the pin byte-identical to the local
  original, MANIFEST.json re-verified against the live repo
  **8/8** (sha256 + bytes), secret scan + filtered AgentShield
  clean before push. Recorded on the P&R record via
  `save_affiliate_link` (step `custom_seo_lite_kit_repo`,
  `list_my_offers` read-back confirmed).
- **Prompt variant:** scoped —
  `SEO-LITE-SCOPED-PROMPT.md` inside the kit repo (the member pastes
  it into their own Muse; it runs entirely there).
- **Required connections (this Space only):** Muse itself — and
  nothing else. No P&R key, no bridge, no Mission Control, no
  account, no credits. The scanner fetches public web pages only.
- **First proof (day-0 win):** the audit itself — the member's Muse
  runs the bundled seo-gaps scanner twice on the one confirmed site
  and hands back the tier-labelled report (`live_confirmed` facts
  vs `replay_stable` reproduced signals) plus the +14/+30-day
  retest contract. Proof run at build time (2026-12-03, on
  plunderandriffle.com, from the assembled kit): run 1 = 81/B,
  11 findings; run 2 = 82/B, 10 findings — 10/11 codes reproduced;
  the one difference was the timing-derived `slow-ttfb`, exactly
  the flap the tier rules exist for.
- **Giver fill-ins:** none. The repo link + pin is the whole handover.
- **Hard boundary:** SEO Lite never mentions the hosted SEO Audit
  Stage beyond one closing line in the scoped prompt, never edits
  the member's site, and never publishes/sends a report without the
  member's approval. Fresh-account rebuild from the kit is
  **Unverified** (desk-checked only at build time).

---

## 5. Song Studio

- **Onboarding depth:** `full` — decided from the S1 audit: this is a
  hosted store Space on the Day-0 route (bridge connect → entitlement
  → the Space in the member's shell), the same shape as Super Muse
  Studios, not a member-accounts-only scoped build like Call Desk.
- **Landing page URL:** https://www.plunderandriffle.com/songs —
  LIVE (200 read back 2026-12-05, whoparmy deploy dc6d416; the page
  carries the bridge-code CTA and no form).
- **Kit page URL:** https://www.plunderandriffle.com/kits/song-studio/
  — LIVE (200 read back 2026-12-05; signed-out file route refuses
  401; the page's Buy href is the Whop checkout URL below, verified
  character-for-character against the plan read-back).
- **Repo URL:** https://github.com/plunderandriffle/truth-bomb-studio-kit
  — LIVE, PUBLIC, pinned commit
  `67566e3a35d81ae58c2aa74be4569db0c0240dba` (kit v1.0.0; MANIFEST.json
  re-verified 19/19 from the public side at the pin). Naming follows
  the `<space-slug>-kit` rule from the Space slug `truth-bomb-studio`;
  catalog slug `song-studio`. The kit is instructions + the buyer's
  own engine connection — inert without a member's own P&R bridge
  key; the engine entitlement, checked server-side, is the gate.
- **Whop:** product `prod_NOZ3a6H1AFw7m` ("Song Studio"), plan
  `plan_lMvZtbhYyFswu` — $19 one-time, visible, buy-now, read back
  from Whop production 2026-12-05. Checkout:
  https://whop.com/checkout/plan_lMvZtbhYyFswu. Access only — no
  credits are bundled with the purchase (the bundle was retired
  2026-12-04).
- **Prompt variant:** full route — the Day-0 Handover Packet with this
  kit link carried in its paste block; the kit's own `BUILD-PROMPT.md`
  carries the starter prompt for a direct build.
- **Required connections (this Space only):** the P&R bridge
  connection (the hosted Space + house-engine renders run through it).
  Optional graduations, never gates: the member's own GPU lane
  (their own account; the house registers only the lane's app URL +
  app secret via secure capture — the account token is never
  collected). The funnel: the member's first song is **FREE** on the
  public studio page and comes first → then Whop, **$19 one-time**,
  which includes this kit → then Super Muse free (the fee never
  buys Super Muse).
- **First proof (day-0 win):** their first real generated song,
  heard — free, before any payment is discussed.
- **First-win lane:** `plain` — decided from the S1 audit: the first
  win is delivered on the public front door with no account and no
  connection at all, so it lives on the plain side of the split; the
  connection is the graduation after the win, never the gate. (The
  Space's deeper use — Ralph threads on the member's record, the
  saved library, in-Space generation — is the connected side.)
- **Giver fill-ins:** none named yet.
- **Verified:** S0 end-to-end in the house Space, 2026-12-05 (create →
  Ralph chat with draft edit → Generate → engine render → `ready`
  read back in the Space with a playable audio URL; audio verified
  30.000s). S2–S5 read-backs 2026-12-05 (repo public at the pin;
  kit page + /songs live; Whop product + plan read back; catalog
  wired, kit-gate tests 9/9). Fresh-account leg **unproven** — closes
  with the S7 fresh-account coupon purchase proof (a buyer tap on a
  non-owner account; no coupon exists for this product yet).

---

## Not yet registered (named so the helper never improvises)

- **SEO Audit Stage (hosted)** — **P&R-KEY-REQUIRED / graduation-only,
  never a Day-0 door** (KEY-GATE audit, Dave 2026-12-03): audits run
  as a P&R call at 1 credit on the member's EXISTING BYOK/P&R key,
  so a keyless user sent here gets stuck. "Free audit" means free
  to the prospect, not free to run. It is a live, offerable Space
  (Whop $19 one-time for the replication kit/app), but it has no
  kit page and no kit repo, and it stays OUT of every scoped/Day-0
  handover. The free Day-0 SEO door is **SEO Lite** (entry 4 above).
  The hosted Stage enters this registry as a full-route entry only
  when its kit/repo link verifies live or Dave names its shape.
- Every other Space (Dead Lead Revival, Google Review Engine, Homeowner
  Quotes, Pet Portrait Studio, and the rest) — same rule: live-verified
  kit/repo link, or Dave names the shape, then one entry here.
