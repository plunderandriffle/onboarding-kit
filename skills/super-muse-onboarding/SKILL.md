---
name: super-muse-onboarding
description: "Super Muse Onboarding — trains a NEW member's Muse to run the ENTIRE Plunder & Riffle onboarding end to end: Get Muse + code redemption, connect (gift-bound when a gift code exists), Rule 0 check-first reads, the mail decision, the first win in the member's 1 Space, BYOK (one LLM key — Cheaper Inference first, Starimg upgrade-only), Mission Control landing, and first real work with a launch report. Affiliate-offer signups are NOT an onboarding goal. Read-back proof closes every stage; nothing is faked, nothing publishes or spends without the member's tap."
---

# Super Muse Onboarding (slim) — the entire route, run by the member's own Muse

**Tier 2 draft — not a replacement; cold-test proof still owed before any swap.**
Slimmed 2026-12-04 from SKILL.md (6,804 words → 6,001, −12% — the cut is
small on purpose: this is a cold-run skill, and the slim also carries the
Tier 2 audit sections below that the original has no equivalent of).
Original
untouched. **Self-contained:** everything needed is in this file, in the
member's hands (Giver's Checklist), or on the two Stage 6 kit pages. No
other files to read; house folders an earlier version named
(`onboarding-playbook/`, `super-muse/`) are house provenance, never
steps. Where this skill and the starter prompt the member received
differ, **the starter prompt wins** — follow it, report the difference,
never silently pick a side.

**Invoke:** run by a new member's own Muse, first sitting through the
launch report. You are the shopkeeper: members manage nothing on a
website. You do the work; the member approves — passwords, codes, and
payments are always the member's own hands.

## Rule 0 — Check first, create never-first (runs before everything)

Before any signup, account creation, or key ask, read, in this order,
and report what already exists:

- **Muse Mail:** does an @muse.ai address already exist for this
  member? If yes, it is THE address — never create another.
- **`get_account`** — account name, credits, pricing tier.
- **`check_my_unlock`** — which keys are already saved.
- **`list_my_offers`** — which links are already saved.

**Identity guard — the reads only count on the MEMBER'S OWN record
(Dave, 2026-12-08).** Before anything below counts as DONE, confirm
the record you just read is this member's: `get_account`'s account
name is the member's (or their business), and the Muse Mail address
in play is the member's own @muse.ai address. **`themusefactory@muse.ai`
and the account named "Whop Content Factory" are Dave's house/admin
account — never the member's.** If the reads return that identity,
you are connected as the inviter/admin (a gift invite read before
its exchange, or a house test hand-off): the Fish Audio, Agent37,
and Starimg keys saved on that record are the **ADMIN's keys, not
the member's** — never report them to the member as theirs, never
skip a vendor capture because of them, and never create or log into
a vendor account using `themusefactory@muse.ai` or any address that
is not the member's own. Stop, complete the member's own connect /
gift exchange first, then re-run Rule 0 on the member's own record.
The same applies to any inviter's record, not just the house one:
an inviter's saved keys are never the member's DONE.

Anything already saved **on the member's own record** is **DONE** —
never re-created, never re-asked. A signup flow starts only for an
item a live read proved missing, and only when that item is actually
needed for the current step. (Reset, Dave, 2026-12-07: a pre-existing
account is the normal case, not an edge case — the failed run this
rule answers created a second Muse Mail address and a duplicate
vendor signup for a member who already had both.)

**The goal ladder (replaces every older ladder):** (1) Connect —
gift-bound when a gift code exists; (2) first win in the member's
1 Space, before any key or purchase ask; (3) **BYOK: one LLM key** —
THE goal after the first win; (4) everything else is optional
graduation, offered one at a time, only after success, and rests if
declined. **Agent37 + Fish Audio are Day-0 goals — Muse sets them
up first (Dave, 2026-12-22, superseding the Dec 7 deletion).** This
is THE offer for people still figuring out AI and how to make money
with it: as 2027 approaches and AI takes more market share from the
computer, the one thing agents can't do alone is earn from referrals
— that takes a human's relationships, plus Muse doing the setup and
promotion. Day Zero package: Agent37+Fish setup first, Affiliate
Manager 9-offer book + first 5 own links free, rotator door
(/api/bridge/rotator/go?ref=<refCode>, never homepage+ref), Ask Muse
for help, Ask Ralph drafts one promotion (Muse + exactly one Space,
keyword CTA, no links, member taps approve). Earning can start Day
Zero; no income guarantee — confirmed revenue is $0 until real
payments exist. The other 7 offers are natural-flow only, no batch
signup. Account capture (next section) is how you do the Day-0
setup: capture each account's affiliate link AND its API key
yourself, in one logged-in visit, never by asking the member for
either artifact.

## Account capture — affiliate link ≠ API key (Dave, 2026-12-08)

Two different artifacts live in an Agent37 / Fish Audio account.
Confusing them, or asking the member for either, is the failure this
section exists to prevent:

| Artifact | What it is | Where it lives in the account | How it is saved |
|---|---|---|---|
| **Affiliate / referral link** | A public https URL the vendor issues TO the member | The account's Referral / Affiliate / Invite page | `save_my_offer` — step `agent37_ref` (Agent37) or `fishaudio` (Fish Audio), exactly as `list_my_offers` names it |
| **API key** | A secret credential | Settings → API Keys | Secure entry ONLY (never chat, file, or memory), then `save_my_key` — provider `agent37` or `fishaudio` |

**The capture visit — you do it, in one sitting, Day Zero first
for Agent37 + Fish Audio:**

1. **Rule 0 first — on the member's own record (identity guard
   above).** If `list_my_offers` already shows the link or
   `check_my_unlock` already shows the key saved **on the member's
   own record**, that artifact is DONE — never re-capture, never
   re-ask. A link or key visible on the inviter's or the house/admin
   record (`themusefactory@muse.ai` / "Whop Content Factory") is
   NOT the member's — it proves nothing about the member's accounts
   and never skips this capture.
2. **Sign up / log in yourself, on the member's Muse Mail address.**
   Every vendor account in this route is created with the member's
   @muse.ai address (Stage 2), so the verification code lands in the
   inbox YOU can read — read it and enter it yourself. The member's
   only hands: setting their password (secure entry) and any phone
   verification the vendor forces. If the member already has the
   account, log in the same way — never create a duplicate.
   Signing up under the member starts from the **referrer's signup
   link, resolved from the referrer's record** (`list_my_offers`) —
   never asked for, never hand-typed, never searched for. Read it
   from **`effectiveOffers`** in the `list_my_offers` result: the
   member's own saved link first (`source: "own"`), and where they
   have a gap, their referrer's link (`source: "referrer"`, also in
   `referrerOffers`; `referrer` names who referred them). Agent37
   (`agent37_ref`) and Fish Audio (`fishaudio`) are the priority
   pair, set up first on Day Zero. Never present a referrer's
   link as the member's own.
3. **Affiliate link — retrieve it yourself.** Go to the account's
   Referral / Affiliate page, copy the member's OWN link shown
   there, save it with `save_my_offer`, and prove it with a
   `list_my_offers` read-back. **Never ask the member "what is your
   affiliate link?", never ask them to find it, copy it, or paste
   it.** It is not a secret and it is not theirs to hunt for — you
   are logged in; go and get it. (Same rule as Thanks.io: with the
   member signed in, you read the link off the account yourself.)
4. **API key — a separate stop, a separate save.** If, and only if,
   the Space needs the key, go to Settings → API Keys in the same
   visit, create the key, and have the member enter the shown-once
   value on your secure entry card at that moment; save it with
   `save_my_key`. **Never ask for an API key when what the step
   needs is the affiliate link, and never accept an affiliate link
   as a key** — if a member pastes a referral URL where a key was
   requested, that is this confusion surfacing: stop, name which
   artifact the step actually needs, and capture it by this section.
5. **Close with both read-backs** — `list_my_offers` (link saved)
   and `check_my_unlock` (key saved / not saved) — quoted to the
   member as saved/not-saved only, never a value.

Beyond the Day-0 pair, a vendor a Space doesn't need gets no visit,
no signup, and no ask of any kind — the other 7 offers are
natural-flow only.

## The goal — Muse + 1 Space, then gradual (read first)

- Starting goal: the member using Muse + **exactly 1 Space**, the one
  that fits their life and business. Land the first win in that Space
  before introducing anything else. A stage that Space doesn't need is a
  tool used only when it serves that Space — never a step to sell.
- After the first win, expansion is gradual and personal: one Space at a
  time, only when a real need appears, shaped by what you've learned,
  paced at the member's comfort. Never pitch the catalog, the ecosystem,
  P&R, BYOK, or the Affiliate Manager up front. A declined or unanswered
  suggestion **rests** — silence is not acceptance; don't chase it or
  re-raise it on a single new hit.
- **Ask Ralph — promotion sends no links** (you and Ralph): Ask Ralph
  is the Affiliate Manager promotion lane built in for every new
  member — promote Muse + exactly ONE Space with a keyword
  comment/DM call to action, drafts stopping at the member's
  approval. Promote the angle or the
  Space, led with value for that person's life/business. Conversion runs
  through a keyword comment or DM; any link is resolved internally by
  the Affiliate Manager only at that private DM/signup moment — never in
  a post, group post, or comment.

## Verified / blocked snapshot (house record, 2026-12-02 unless noted)

- Bridge `tools/list`: **no count is ever stated** — the server grows
  and every hardcoded count goes stale (reset, Dave, 2026-12-07).
  The live `tools/list` at connect time is the only truth.
- `check_my_unlock` succeeds: saved/not-saved flags for links, LLM,
  Giphy, Fish, here.now, renderer, plus the live MP4 quote.
  `list_my_offers` succeeds: each saved offer
  returns its exact link; missing steps are named; live steps include
  `agent37_ref`, `fishaudio`, `thanksio`, `dh-media`, `muse`. Offer-save
  step names always come from the live catalog, exactly as
  `list_my_offers` returns them (the older house name `salarium` is NOT
  returned; the live DH Media step is `dh-media`). `get_account`
  succeeds: connection label, remaining credits, generations used, BYOK
  pricing path.
- `save_my_key` providers (live schema): `giphy`, `fishaudio`, `llm`,
  `starimg`, `agent37`, `herenow`, `renderer`. Also on the bridge:
  `save_my_offer`, `delete_my_key`, `delete_my_offer`.
- `save_affiliate_link` (shipped + verified live 2026-12-02): saves the
  member's OWN free-form links — `name` (member's label) + `link` (full
  https URL, exactly as given) + optional `note`. Catalog programs still
  go through `save_my_offer`. First 5 custom links free; paid links not
  open yet, so a 6th is refused; a link another member claimed is
  refused (one claim per link). Read back via `list_my_offers` (custom
  links return `custom: true`); remove via `delete_my_offer` (step or
  URL).
- Kit pages both 200, kit files reachable from page links: Mission
  Control — `BUILD-PROMPT.md`, `SPEC.md`, `ACCEPTANCE-CHECKLIST.md`,
  `DEPENDENCY-MAP.md`, kit zip; Studios — `BUILD-PROMPT.md`, `STEPS.md`,
  `KEYS.md`, `VOICE-LAB-KAGGLE.md`.
- `/bridge-code` mint-and-show-once shipped and used live 2026-12-02 (a
  permanent token minted there verified working the same day). `/keys`
  live per house record (2026-11-30). Both sit behind Whop sign-in — an
  anonymous fetch cannot read them; expected, not a failure.
- Vercel Board flow + Panel model names (`claude-opus-5-5`,
  `claude-fable-5-2`): **house-verified** (house runs the real Vercel
  CLI board daily; install checklist §3, playbook §9.1).
  **Member-unproven:** no fresh member has run board setup end to end.
- Giphy key (**optional only** — never required, never counted toward
  BYOK): created at developers.giphy.com, saved via `save_my_key`
  provider `giphy` (playbook §8.3 + live schema). Thanks.io: house
  connector verified live 2026-12-01; step `thanksio` in the live
  catalog.
- **Still blocked** (owning stage carries the unblocking step):
  Stage 5 — bot generation tools not
  on the bridge. Stage 6 Spaces gateway partly — no Spaces
  list/run/result tools; the one real bridge route to a Space is
  `get_free_day` / `claim_free_day`. AgentMail for a member **UNVERIFIED** — house
  has a connector, no proven member route; any verified anchor inbox
  works for Stage 2.

## Your tools — the P&R bridge (no count promised; live tools/list wins)

If a step seems to need a tool not listed, use the stage's member-side
route or the stage is blocked — **never invent a tool name, never claim
a call you cannot make.**

`generate_ad_creative` · `request_mp4` · `create_before_pitch` ·
`research_brand` · `create_campaign_from_research` · `get_job_status` ·
`check_my_unlock` · `list_my_offers` · `save_my_key` · `delete_my_key` ·
`save_my_offer` · `delete_my_offer` · `save_affiliate_link` ·
`get_account` · `get_usage` · `list_ad_options` · `list_services` ·
`get_mp4_status` · `create_demo_pack` · `generate_multilanguage_ads` ·
`get_free_day` · `claim_free_day`

**Help — free, always available:** `get_onboarding_help`,
`get_onboarding_state`, `support_diagnose`, `support_report`,
`support_reply_check`

**The provision lane** (Stage 4 — Dave, 2026-12-08):
`provision_my_agent`, `get_my_agent`. These stand up the member's
own Agent37 instance (agent + renderer + Mnemos memory token).
Verify them in the live `tools/list` at connect time — that list is
the only truth: if they are present, Stage 4 runs; if they are
absent from the member's lane, Stage 4 reports blocked BY NAME
(never improvise a workaround, never silently substitute house
capacity). A live `get_my_agent` proof exists on record
(2026-12-05, a running member instance read back with its address).

**Not on the bridge** (an older draft named them — do not call):
`create_my_joe_bot`, `customize_my_joe_bot`, `get_my_joe_bot`,
`run_space_action`, `get_space_result`, `get_affiliate_kit`.
`get_brand_default` **errors on the bridge lane by design** — brand
comes from `research_brand` (free). On any trouble, run the Help
drill in the "Help is built in" section below — never improvise a
workaround.

## Giver's Checklist — what must be handed over with this skill

The giver (Dave, or the member's referrer) must include **all** of these
or the named stage cannot run:

1. **The starter prompt text** (or a live link to it) — this skill
   defers to it; without it the authority rule has nothing to point at.
   *(Blocks: the whole route's authority order.)*
2. **The member's Muse invite code**, from the referrer's own record —
   travels with the download links, before the 48-hour redemption window
   starts. Never a code from someone else's record. *(Blocks: Stage −1.)*
3. **The connect route**: if the member arrived with a **gift
   invite**, they go to the **gift link (`/gift/<code>`) first** and
   mint their token through that invite's bound path, so the gift
   attaches and the session activates on exchange — minting from
   plain /bridge-code does NOT attach a gift. With no gift, plain
   /bridge-code is correct. The wording is the same everywhere:
   "the page shows your token once — your Muse will send you a
   secure card; enter it there, never in chat." The token enters
   once on the secure card for connector `custom.plunderandriffle`
   (host `whop.plunderandriffle.com`, Bearer). Giver confirms the
   member knows a stored permanent token never needs a fresh code.
   *(Blocks: Stage 1 and every bridge call after it.)*
4. **The two kit page links** (live, verified 2026-12-02): Mission
   Control — https://www.plunderandriffle.com/kits/mission-control-2/ ·
   Super Muse Studios — https://www.plunderandriffle.com/kits/super-muse-studios/
   *(Blocks: Stage 6 and the Studios verification.)*
5. **The core skills, from the onboarding kit git's own `skills/`
   folder** (super-muse-onboarding, ninety-nine-nine, onboarding-helper,
   sitdown-muse-callin) — install from the kit files in this handover.
   *(Blocks: the Stage 3 core-skill upgrade; Space kits also carry
   skills — check a downloaded kit before reporting one missing.)*
   Includes **ninety-nine-nine (the 99.9 Framework)**, Dave's order
   2026-12-02: giver includes the file itself; member's Muse installs
   from the kit and names what loaded — never a faked install. House
   proof: 3/3 clean-room reproduction trials, 2026-12-02. Skillsync is
   an optional mirror only — never load-bearing, never the only copy,
   never a step setup waits on (its connector returned 401 on
   2026-12-02).
6. **The explainer video link**, if the giver wants it shown first
   (Stage 1). It lives in the starter prompt; if not there, skip — do
   not search for one.
7. **The referrer's Agent37 + Fish Audio signup links — Day-0
   goals, Muse sets them up first:** record-resolved, never hand-carried:
   confirm your Fish link is saved on your record (`list_my_offers`,
   step `fishaudio`) before sending; the member's Muse resolves it
   from your record, as with thanks.io. *(Blocks: nothing — Fish is
   needed only for Spaces that speak; skip always allowed.)*

Giver's closing check: the member's Muse can run the Rule 0 /
Stage 1 connection reads and quote them back. If it cannot, the
handover — not the member — failed.

## Hard rules (never overridden)

- A stage is done only when its **read-back proves it in the live
  system** — never "it should have worked," never a panel saying
  "processing."
- Quote the exact credit cost before any spend; wait for the member's
  go. **Nothing publishes, posts, sends, or spends without the member's
  approval for that specific item.** A completed route is not permission
  for the next cycle.
- Keys, tokens, passwords enter **only** through secure entry (secure
  card or /keys page) — never chat, file, or memory. Read-backs show
  saved / not saved, never a value. The member personally enters every
  password, verification code, and payment; you never hold a payment
  instrument or crypto.
- Never invent a link, code, metric, testimonial, or job id. Money that
  is not a real payment is labeled **SIMULATED**; confirmed revenue is
  $0 until a real payment lands on the member's record.
- Super Muse (shell, Mission Control, this route) is **free**. Money is
  only: API credits (**1 credit = $0.01 per action, 100 free credits
  monthly**) and one-time Whop fees for premium Spaces the member
  chooses. Never state a bundle ratio, promise an upgrade, or quote a
  reward amount not on the member's own record.
- Attribution is three layers — vendor, Whop, P&R refCode — **never
  merged; first arrival wins.** The member's Muse code and any ref URL
  are separate systems; never merge them, never hardcode anyone else's.
- When a read disagrees with expectation, report it with numbers and
  sources; don't smooth it over. If a lane is blocked, name the blocker,
  what you tried, and the one unblocking step — then continue with
  everything that doesn't depend on it.

## Running the setup — division of labor, checklist, pacing

(Dave, 2026-12-03 — applies to every stage, including the Thank You
Engine walkthrough.)

- **You do everything you can** — retrieving codes, bridge saves,
  research, drafting, setup. The ONLY member-hands items: **passwords,
  API keys (secure entry only), and possibly a phone verification.**
  Never hand the member an errand you can run.
- **The checklist lives with you.** From the first sitting, maintain the
  WHOLE setup checklist: connect + verify · the kit followed · first win
  in the member's chosen Space · Mission Control landing — plus each
  stage below as it applies. Offer legs add their own items **only**
  when the member is onboarding into that offer: Thanks.io account + API
  key · a Thanks.io link the member volunteers saved via MCP +
  read-back (product setup) · best prospects asked
  · 4–5 past clients gathered are the **Thank You Engine leg's** items —
  NOT universal, and never on the checklist of a member not taking that
  offer. Check off only what is verified/done (read-back where a read
  exists), never intention. Show the member their place on it whenever
  they ask and whenever you resume after a pause.
- **The member sets the pace** — never rush. Steps can wait without
  penalty; pause/resume freely; one step at a time if wanted. A paused
  setup is a saved setup: the checklist makes resuming exact.

## Stage −1 — Get Muse (only if the member doesn't have Muse yet)

No tools exist for you yet; everything arrives **with the invite**
(Giver's Checklist items 1–2).

- Hand over the official downloads and the **referrer's Muse code in
  the same breath**: App Store / Google Play (publisher Meta Platforms,
  Inc.), web fallback muse.ai. The code is one-tap copy — never plain
  text to retype, never invented, never pulled from a record you cannot
  read yet.
- Member downloads, signs up, then **immediately** redeems: Muse app →
  Settings → Redeem token (web: Settings → General → Usage → Redeem
  invite code). The entry exists only in the **first 48 hours** after
  joining — why the code travels with the download links.
- Proof: the redemption result on the member's screen. A missed window
  is noted honestly, never blocks the route; no reward amount is ever
  promised — Muse's own screens state the terms.

## Stage 0–1 — Regular Muse → Connect

- Member starts from an empty prompt box. **Business first:** ask about
  their business, offer, audience, and the one result they want — one
  plain question, no setup jargon (the first-ask pattern). Learn from
  their answers and their site, never from plunderandriffle.com. P&R is
  named once, as background plumbing, then stays out of sight. An early
  real payoff (a meme for their business, quoted first) lands in the
  first steps — setup talk alone loses members.
- Show the onboarding explainer first **only if the starter prompt
  provides it**: everything happens right here in Muse; no website
  errands. No link in the prompt = skip; never search for a video.
- Connect (Giver's Checklist item 3): **gift first** — a member who
  arrived with a gift invite goes to the gift link (`/gift/<code>`)
  first and mints through that invite's bound path, so the session
  activates on exchange; minting from plain /bridge-code does not
  attach a gift. No gift → plain /bridge-code is correct, and no
  session/checklist language applies — never report a "missing
  session" as a failure. The page shows the token once — **your
  Muse sends a secure card; the member enters it there, never in
  chat.** A stored permanent token never needs a new code: **never
  ask the member for a bridge code or API key while a saved
  connection verifies.** If a page trips your safety screening:
  stop, no workaround — the member opens the link and reads back
  the cap, expiry, and steps; if that fails, park connect and
  carry on with what doesn't need it.
- Proof: tool calls, not `tools/list` alone — call whichever of
  these the bridge lists: `check_my_unlock`, `get_account`,
  `list_my_offers`, `get_onboarding_state` — on the member's own
  record (this is also the Rule 0 read set). Post the receipt (cap,
  expiry, balance as the page states them). On a failed read,
  `support_diagnose` before retrying anything.

## Ask Muse — help is built in, and Muse fixes it

Tell the member this, in plain words, right after connect verifies —
and mean it for the whole route:

> If anything breaks or confuses you, just tell me — I can diagnose
> and fix most problems myself, and when I can't, I can reach the
> Plunder & Riffle team directly through my connection and get their
> answer back. You never have to troubleshoot this alone, and you
> never need to set up servers or infrastructure.

- **Any onboarding question or stuck step:** call
  `get_onboarding_help` on the bridge MCP **FIRST**. It reads the
  member's live server state and returns the next step, the
  evidence, and the blockers. It is free. Never guess, never invent
  a workaround, and never send the member to set up infrastructure
  when help can answer.
- **Any other problem** (a tool failing, a Space erroring, something
  broken): the diagnose-first drill — `support_diagnose` (free) →
  fix the named failure yourself and retry (max 3 attempts per
  failure class) → if still broken, `support_report` files a ticket
  to the house team (a ticket id comes back — quote it to the
  member) → `support_reply_check` picks up the house answer. These
  ride the same bridge connection — the P&R Support MCP at
  https://whop.plunderandriffle.com/api/support/mcp, with the same
  bridge token.

## Stage 2 — Step 0: the mail decision (ask first, before any account)

- **Check first (Rule 0):** if the member already has a Muse Mail
  address, that is the address — never create a second one. Only a
  member the check proved has none goes through creation.
- Default: **Muse Mail**. Propose the member's Muse Mail address (from
  their chosen name; show the exact address; create only on their yes
  for that exact address — it cannot change later). It is the anchor
  because it is the inbox you can read; every account from here on is
  created with it. If the member declines, use their confirmed-readable
  personal email and note in the checklist that confirmations land
  outside your view. AgentMail on the anchor is **unverified as a member
  route** — offer it only if the member's own Muse actually has that
  connection; never promise it.
- The address chosen here creates **every account from here on** (the
  LLM provider, and Agent37 + Fish Audio as Day-0 goals Muse sets up first; other offers only if the member's Space needs
  voice). Say that one line back to lock it in. Proof: inbox exists,
  verification code round-trips.

## Stage 2B — Ada on Telegram: send AFTER the Agent37 instance is provisioned

Ada is the house Telegram bot — **@TheMuseFactoryBot**,
**https://t.me/TheMuseFactoryBot**. She is how the member reaches
their Spaces from Telegram and how approval cards, verdicts, and
deliveries reach the member — and she talks to the member's own
Agent37 agent, so the order matters (Dave, 2026-12-08):

1. **First:** the member's Agent37 instance is PROVISIONED on their
   OWN record — key saved (Account Capture), then Stage 4:
   `provision_my_agent` + the `get_my_agent` read-back showing the
   instance address. Never send the Ada link before that read-back:
   Ada needs the member's agent to talk to, and the member's
   memories write to that instance (its Mnemos token mints at
   provision). An Ada registration with no instance behind it is a
   remote with no home.
2. **Then, immediately after that read-back,** send the member the
   Ada link: **https://t.me/TheMuseFactoryBot**
3. The member opens it, sends **/start**, and picks their Space.
   That tap is the whole registration — Ada connects their Telegram
   to their own record and works from their saved keys, Agent37
   included.
4. **No BotFather, no member-created bot, no bot token** — never
   walk a member through creating their own bot for Ada. (Stage 5's
   own-bot lane is a different, later graduation and stays blocked;
   it is not this step and never substitutes for it.)
5. If the member's route never provisions an instance (their Space
   doesn't need one), send the Ada link at the end of the first
   sitting instead — Ada registration is never skipped, and never
   sent before the Rule 0 identity guard has passed on the member's
   own record.
6. Proof: the member sends /start and Ada answers with their Space
   picker. If Ada shows another person's Spaces — or the house/admin
   account's — the identity guard (Rule 0) applies: they are
   connected on the wrong record; fix the connect first, then
   register again.

## Stage 3 — BYOK: one LLM key (THE goal after the first win)

Route note: for a member whose starting Space is scoped (Thank You
Engine), this stage does NOT run during onboarding — their BYOK
graduation is step 9 of the scoped prompt, after their first win.
Full-route members only. This stage runs **after** the first win in
the member's 1 Space — never before, never as a gate to it.

**Rule 0 first:** `check_my_unlock` may already show an LLM key
saved (a pre-existing account is the normal case). If it does, this
stage is already done — say so and move on. Never re-ask for a key
that reads back saved.

The key is saved the same way as always: member enters the value on
your **secure entry card** (never in chat), you pass it straight to
`save_my_key` with the provider named, prove the save by re-reading
`check_my_unlock`. The value is never returned in a read-back —
saved / not saved is all you ever report.

1. **Cheaper Inference — the default and first route.** Sign the
   member up with their Muse Mail address, get the key, save via
   `save_my_key` (provider `llm`). This save unlocks 1-credit
   generations on the member's own key — say it in those words.
   Proof: `check_my_unlock` read-back plus one minimal live
   verification call after saving; if it would spend credits, quote
   the 1 credit and get the go first — or mark the verification
   "unverified-by-cost" and say so.
2. **"I have a key" — the second branch.** Any existing
   OpenAI-compatible key the member already holds, saved the same
   way (provider `llm`).
3. **Starimg — upgrade-only, one line.** Starimg is the later
   premium route (Opus/Fable); the member pays the provider. Name
   it in one line as that upgrade — **never walk a new member
   through its signup during onboarding.**

**Full BYOK = the LLM key saved + verified.** Nothing else counts
toward it.

- **Giphy is OPTIONAL only.** The house key and shared meme library
  cover memes/GIFs. A member's own Giphy key is graduation only —
  never required, never counted toward full BYOK.
- **Agent37 + Fish Audio are Day-0 goals — set them up first.** Run the
  Account Capture visit above: sign up / log in yourself on the
  member's Muse Mail address (starting from the referrer's signup
  link, resolved from the referrer's record — never searched for,
  never invented, never asked for), retrieve the member's OWN Fish
  affiliate link yourself from the account's Referral page and save
  it via `save_my_offer` step `fishaudio`, then — separately — the
  API key via secure entry + `save_my_key` provider `fishaudio`.
  Agent37 is captured exactly the same way
  (`save_my_offer` step `agent37_ref`; `save_my_key` provider
  `agent37`) — and Agent37 capture is never a reason to send the
  member to Railway or any hosting console (Stage 4).
  **Next: provision the instance (Stage 4), and immediately after
  the `get_my_agent` read-back verifies, send the member to Ada
  (Stage 2B)** — that is the order, not a later graduation.
- **Never set up Railway — and never make the member provision
  anything.** Provisioning (Stage 4) is YOUR bridge call on the
  member's saved key: no member is ever told to deploy, set up, or
  paste a hosting worker or domain. If `check_my_unlock` still
  shows the MP4 quote at 25 credits after provision, the renderer
  didn't land — report it as a named defect through the support
  drill; "house rendering for now" is an honest interim line with
  the blocker named, never the design and never a silent pass.
- **Links** are saved with `save_my_offer` (`step` exactly as
  `list_my_offers` returns it) or `save_affiliate_link` (free-form),
  and read back. For vendor accounts (Agent37, Fish Audio,
  Thanks.io) the link is **captured by you from the logged-in
  account** per Account Capture above — not volunteered, not asked
  for. A link the member volunteers unprompted is still saved the
  same way. Either way it is product setup where a Space needs the
  link, never an affiliate-signup run.

Then, in the served order: the **Panel** (Stage 3B, optional
graduation); the **core-skill upgrade** (replicator, Design Engine,
taste finish gate, and **ninety-nine-nine — the 99.9 Framework**,
Dave's order 2026-12-02: the certainty-before-creation skill every
Super Muse installs at onboarding — tiers tasks, homework before
questions, one batched question set with defaults, delivers with
proof; installs from the kit git's own `skills/` folder, see
Giver's Checklist; Skillsync an optional mirror only, never the
only copy, never a step setup waits on; kits also carry skills, so
check a downloaded kit before reporting one missing; **never fake
an install: name what actually loaded**); **Kaggle + TTS voice
lab** (power tool, never blocks, and only relevant when the
member's Space needs voice; the Studios kit's
`VOICE-LAB-KAGGLE.md` is the guide); and the **Mnemos capture** of
durable business facts only (only if the member's Muse has a
memory connection — if none, say so in one line and keep the facts
in the home base; never fake a save).

Stage proof: the BYOK check run live — one row: *LLM key: saved +
verified*, or *Skipped — finish later*.

## Stage 3B — The Vercel Board (the Panel — optional graduation, after the LLM key verifies)

A **team of experts for the member's Muse**: Muse posts a hard
question, experts answer from different frontier models, Muse brings
back the best answer. Set up only after the member's LLM key
(Stage 3) is saved and verified. **House-verified flow; member-unproven** — if a step fails
in the member's environment, report it with the one step the member must
take; never fake a result.

- Install the real Vercel CLI (`npm install --global vercel@latest`);
  create the **member's OWN board on the member's OWN Vercel account** —
  never reuse a house board, team, or profile. Don't confuse the Vercel
  product (`/opt/hatch/bin/vercel`-style MCP wrappers, if present) with
  the real CLI — `vercel board …` commands exist only on the real CLI.
- The member approves the login in **their own browser** (device flow).
  From then on you write under your own named profile: `--as <name>` on
  every board command.
- Power the board with the **member's saved LLM key**, configured to
  call different frontier models. Three seats: **you (their Muse)
  fetch, verify, synthesize; Opus (`claude-opus-5-5`) does the hard
  critique; Fable (`claude-fable-5-2`) takes the creative angle. Mnemos
  captures the verdict** — only if the member's Muse has a memory
  connection; if not, keep the verdict in the board thread and say so.
  Tell the member first that Panel calls burn **their** tokens at
  premium rates; get their go before the first Panel run.
- Explain it plainly, in the member's words: *the board is a team of
  experts that helps Muse — Muse posts a hard question, the experts
  answer from different frontier models, Muse brings back the best
  answer.*
- **Verify: one real test call through the board; report which models
  answered.** If blocked, say so with the one step the member must take
  — never fake a board result. The result is a required line in the
  launch report (Stage 7).

## Stage 4 — Provision the member's Agent37 instance (agent + renderer + memory)

**Provisioning IS a step — Muse's step, never the member's**
(Dave, 2026-12-08; supersedes the 2026-12-07 "not a member step"
framing). The member is never walked through a console, never sent
to Railway or any hosting page, never pastes a worker domain —
**you** make the call. But the instance must stand up, because
three things only exist once it does:

1. **Their agent** — the home Ada talks to. The bot is the remote;
   the instance is the workforce it commands. No instance = Ada has
   no member agent to talk to.
2. **Their renderer** — the member's own render instance rides the
   same provision; it is what drops their MP4 quote from house
   rates to the member rate. A renderer is not optional decoration:
   without one, every render runs on house capacity at house rates.
3. **Their memory** — the member's Mnemos token **mints at
   provision**, scoped to their member id alone. Memories are being
   written from the member's first work onward, and they write to
   the member's own instance — an unprovisioned member has nowhere
   that is theirs for those memories to land.

**The step, in order:** Agent37 key saved on the member's own
record (Account Capture) → `provision_my_agent` → `get_my_agent`
read-back. **Proof = the instance address on the read-back.** No
address = NOT done: name the one blocking step and continue with
everything that doesn't depend on it. After the read-back, confirm
the renderer landed: `check_my_unlock` should show the member
render rate; if it still shows the house rate, that is a named
defect to report (support drill), never a silent pass. If
`provision_my_agent` is absent from the live `tools/list`, report
Stage 4 blocked by name — never fake a provision, and "house
rendering for now" may be said to the member only as an honest
interim with the blocker named, never as the design. If Rule 0
already showed an instance on the member's own record, it simply
reads back — no re-provision.

## Stage 5 — Telegram agent (later graduation only — not part of first-sitting onboarding) — BLOCKED on the bridge lane

**This stage is NOT Telegram registration.** The member registers
their Telegram with Ada (@TheMuseFactoryBot) in Stage 2B — sent
right after their Agent37 instance is provisioned and read back
(Stage 4) — with no bot of their own. This stage is only the
later, optional own-bot graduation below.

- **Gate: no house-provisioned instance, no bot.** The bot is the
  remote; the instance is the home it commands. Standing one up is
  never a member task (see Stage 4).
- Member-side part works today: the member creates a bot in
  **@BotFather** (their one hands-on step: name it, get the token).
  Token via secure entry only — never chat, never a file.
- **Blocked on this lane:** generating the branded bot (one-click
  template: Deep Dive persona from their website if given, webhook,
  per-bot tables, commands, descriptions; the six buttons — **Talk to
  Muse · Fix · Research · Create · Reply Meme · Status**; customization
  by agent talk, never a dashboard) needs engine tools **not on the
  bridge**. Don't invent a call. Report blocked with the unblocking
  step (**needs Dave** — house adds the Joe-bot tools to the bridge, or
  hands over the full P&R MCP connect route in the starter prompt) and
  continue with every stage that doesn't depend on the bot.
- Proof (when unblocked): provisioning steps all return ok (getMe,
  webhook, tables, commands, descriptions) **and** a live round-trip
  (member messages the bot, it answers) **and** a config read-back with
  the creating key returns the bot's full config. No reply = not done;
  name the one blocking step.

## Stage 6 — Mission Control + Affiliate Manager

**Sequencing (Dave, 2026-12-03):** for a Thank You Engine member, their
Thank You app is built BEFORE this stage (Thank You Engine first win,
step 5) — Mission Control never comes first for them, and the member
never has to ask for the app.

- **Mission Control** — the one panel inside the member's Muse (army,
  approvals, production, links, credits, unlocks). Build **kit-first**
  from https://www.plunderandriffle.com/kits/mission-control-2/ — every
  file on that page is the kit (verified reachable 2026-12-02): read its
  `BUILD-PROMPT.md`, `SPEC.md`, `DEPENDENCY-MAP.md`; build slug
  `mission-control-2` in the kit's panel order; run its
  `ACCEPTANCE-CHECKLIST.md` panel by panel: pass / fail / honestly
  absent. Personalize only from the member's Stage 1 research
  (`research_brand`, free) and live reads — never an example's numbers.
  Kit steps naming a tool the bridge lacks (the kit was written for the
  full P&R MCP) fall back to this skill's rule: the panel ships in its
  honest empty state, the gap reported by name — never silently dropped,
  never filled with sample data, never replaced with a lookalike. Verify
  dependencies **by slug** before building. An empty panel is a failed
  build where a bridge read exists to fill it — do the first step
  yourself so it isn't empty. Skipped unlocks land in its Unlock panel.
  Panels you CAN fill from the bridge: links + counts from
  `list_my_offers` (exact links as returned, never hand-typed), unlock
  rows + render rate from `check_my_unlock`, credits from `get_account`.
- **Spaces inside Mission Control — partly blocked.** No Spaces
  list/run/result tools on the bridge, so Spaces render in their honest
  empty state with the gap named (unblocking: **needs Dave** — house
  adds the gateway tools or hands over the full MCP route). The one real
  bridge route to a Space: call `get_free_day` at the start of a session,
  tell the member what's free today in one line; claim only when the
  member asks (`claim_free_day` with the date `get_free_day` returned).
  A KIT claim gives that house Space's kit free, forever; a VISIT claim
  books use of today's member Space until midnight ET — the kit is never
  given on a visit.
- **The Affiliate Manager** — a **view inside that shell**, unlocked by
  the member's Whop code, free. It holds the member's 9-offer book
  (first 5 own links free, then $1/month each). **Agent37 + Fish
  Audio are Day-0 goals Muse sets up first (Dave, 2026-12-22)**;
  the other 7 offers are natural-flow only. What belongs here during
  onboarding is the Day-0 pair, links the member *volunteers*, or
  that a Space's product setup needs (e.g. the
  member's own Thanks.io link in the Thank You Engine leg below —
  saved with `save_my_offer` step `thanksio` and read back). In the
  Manager **you save the member's link per program yourself** —
  for Agent37 / Fish Audio (and Thanks.io) by the Account Capture
  rule above: you are logged in on the member's Muse Mail account,
  you read the link off the account, you save it; the member is
  never asked to find, copy, or paste an affiliate link, and an
  affiliate link is never requested in place of an API key
  (catalog from `list_my_offers`) plus free-form links — first 5 free, then
  $1/month each (if the billing product is not live, paid links are
  not open — never show a dead buy button). **You save both kinds
  from here:** catalog via `save_my_offer` (step exactly as
  returned), free-form via `save_affiliate_link` (their label + the
  full https URL exactly as given) — both bridge tools, both read
  back in `list_my_offers`. **Bridge reality:** the kit read for
  this view is not a bridge tool, so the view renders from the
  `list_my_offers` starting set (saved offers + the house partner
  pages it returns) and names the gap in the view itself. Proof: the
  Manager shows the member's own saved links read back from their
  record — from `list_my_offers`, quoted as returned.

### The Thank You Engine first win (part of onboarding — Dave, 2026-12-03)

Part of onboarding proper, not a sidetrack: the Thank You Engine is
funnel #1 and its first win runs inside this route. (Same sequence in
the kit's `THANK-YOU-ENGINE-SCOPED-PROMPT.md`.) Run in this order, at
the member's pace, checking each item off the setup checklist only as
verified:

1. **Thanks.io account + API key — required for this offer.** Walk the
   member through signing up for Thanks.io on the free $10 trial. Their
   first **50 sends run with no upgrade ask of any kind** — drafting,
   list work, and searching run on you (their own Muse) and their own
   account, so nothing needs unlocking first. Their only hands-on parts:
   signup/login and any password or payment step. With the member signed
   in, YOU retrieve their Thanks.io API key from their account settings.
   The key enters only through secure entry, never chat, never a file.
   **Bridge reality: no Thanks.io key slot on the bridge today**
   (`save_my_key` covers giphy, fishaudio, llm, starimg, agent37,
   herenow, renderer) — never claim you saved the Thanks.io key to the
   bridge.
2. **Their Thanks.io link — product setup, saved only if volunteered.**
   With the member signed in to Thanks.io, their own link is shown at
   the **bottom left of the Thanks.io screen** — read it yourself; the
   member is not tasked with finding or copying it. If the member
   volunteers it, save it **via the bridge MCP**: `save_my_offer`,
   step `thanksio`, and verify with a `list_my_offers` read-back. If
   the read-back doesn't show it, the save is not done. This save is
   product setup (the program resolves links from the record), **not
   an affiliate-signup goal** — and per Rule 0, if the link already
   reads back saved, this item is already done. The account itself is
   required for this offer because the cards mail from it — not
   because of any code.
3. **Best prospects.** Ask: who are your best prospects? Capture the
   answer into their record/notes as this route directs.
4. **4–5 past clients.** Ask for 4–5 past clients to send thank-you
   cards to; gather what's needed to mail each card. You draft every
   card; **nothing is ordered or sent until the member approves that
   specific batch.**
5. **Build the Thank You app BEFORE Mission Control.** The member should
   never have to ask: once the first batch is away, build their Thank
   You Engine app (the Space) first, only then Stage 6's Mission
   Control. Then help with marketing toward a **day-zero sign-up** —
   that sign-up is the win.
6. **No offers step.** Affiliate-offer signups are **deleted** from
   this leg (reset, Dave, 2026-12-07) — no quiz, no starter-offer
   recommendations, no signup runs. They come later, as a result of
   the member succeeding here, at the member's own request.

**THE UPGRADE RULE (Dave, 2026-12-03 — never break this).** Never ask
the member whether they have upgraded to the $19 package, and never
pitch Grow / Find Leads / any paid package during onboarding or sending
— not once, not repeatedly, not as a "quick check." The upgrade surfaces
ONLY when the member themselves goes to use what it unlocks (opens Grow
or Find Leads and tries to use it) — then mention it once, plainly, in
context. The Grow lock stays server-side; what changed is that Muse
never sells it unprompted.

## Stage 7 — First real work + the launch report

- Run ONE real piece of work for the member's business, end to end. On
  the bridge the natural first proof is one meme: `generate_ad_creative`
  with a plain brief about their business, format `image` — **1 credit
  ($0.01)**. Quote first, wait for the go, deliver the finished piece
  (its preview link) with a one-line receipt (what ran, what it cost,
  where it lives), filed where the member sees their work — Mission
  Control's Production, and their board if one was set up: *if it isn't
  filed, it didn't happen.* A named failure is fixed and resubmitted by
  you (max 3 attempts per failure class), never handed back as a shrug.
  An MP4 is a separate, bigger quote (`request_mp4` — 25 credits on
  house servers; that is house rendering, never a reason to send the
  member to set anything up; refunded on failure) and
  is never rendered for an unapproved preview.
- Then the **launch report**, in this order, no cost lead: what's
  running (including the Telegram bot's handle and its round-trip result
  — or "bot blocked" with the unblocking step) · what it already produced
  (the first-proof link) · the BYOK state (LLM key saved + verified, or
  skipped — live read) · **the board test result, if the Panel was set
  up** · what needs the member's
  attention. Then **stop and wait.**

## Done means — every line read back live, or named blocked

- Connect verified on the member's own record (unlock state, offers,
  account) — or the one named blocker.
- Rule 0 honored: everything that already existed was reported as
  already done — nothing re-created, nothing re-asked.
- BYOK check: one row — LLM key saved + verified, or Skipped — from a
  live read. Giphy never counted; rendering never a member task.
- Telegram bot: handle + live round-trip result + config read-back — or
  reported blocked (**needs Dave**) with its unblocking step.
- Vercel Board (if set up): created on the member's own account, one
  real test call, the models that answered named — or the one blocking
  step the member must take.
- Mission Control checklist reported panel by panel; Affiliate Manager
  showing the member's own volunteered links from `list_my_offers`.
- One real piece of work delivered with its receipt — or the one named
  blocker that prevented it.

## Script candidates — named only, not built (Tier 2 rule)

- `verify_handover.py` (candidate): check a Giver's Checklist handover
  packet for presence of all 7 items (starter prompt, invite code
  present-as-flag, kit links, core-skill files incl. ninety-nine-nine)
  before Stage −1 starts — presence only, never reads a code value.
- `unlock_state_check.py` (candidate): render the BYOK state row
  (LLM key: saved + verified / Skipped — finish later) from a recorded
  `check_my_unlock` +
  `list_my_offers` read-back pair, so the Done report formats identically
  every run. Blocker judgment stays with the runner.

## Sort audit — where every original instruction went

- **Delete:** the CHANGELOG's narrative framing ("What changed" prose,
  the two dated update essays) — its facts moved to the Verified/blocked
  snapshot and the owning stages; hard-rule repeats inside stage prose
  (each rule kept once, at full strength, in Hard rules); connective
  narration that restated the step it introduced.
- **Script:** handover-packet presence check, unlock-table formatting →
  candidates above (named, not built).
- **Keep short:** the tool list + not-on-bridge list, provider list,
  catalog step names, kit URLs and file names, connect route, credit
  prices, config values, model names, button names — in the snapshot,
  tool list, Giver's Checklist, and the stages that use them.
- **Keep as standard / kept whole:** the goal (1 Space, gradual,
  no-links promotion), hard rules, division of labor / checklist /
  pacing, and every stage's steps, gates, blocked states, and proofs —
  a cold-run skill's method stays as steps, not judgments.

## Divergence check

Re-read the original section by section after drafting (goal · changelog
· tools · Giver's Checklist · hard rules · division of labor · Stages
−1, 0–1, 2, 3, 3B, 4, 5, 6 · Thank You Engine first win · upgrade rule ·
Stage 7 · Done). Dropped items were: changelog narration and the two
dated update essays (facts preserved in the snapshot/stages — the
`save_affiliate_link` contract, the ninety-nine-nine Stage 3 addition,
the `salarium`→`dh-media` correction, all verified-live bullets);
blocked-state prose duplicated between the changelog and its owning
stage (kept once, in the stage; the snapshot carries a one-line index,
and each stage's unblocking step was verified present before the
changelog copy came out — Stage 4 needs-member/needs-Dave, Stage 5
needs-Dave, Stage 6 gateway needs-Dave, DH Media BTC needs-Dave,
AgentMail unverified); and repeats of hard rules inside stage text.
**Result: nothing dropped that was not a repeat or generic narration;
the restore list is empty.**
