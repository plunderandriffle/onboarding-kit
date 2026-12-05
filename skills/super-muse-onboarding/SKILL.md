---
name: super-muse-onboarding
description: "Super Muse Onboarding — trains a NEW member's Muse to run the ENTIRE Plunder & Riffle onboarding end to end: Get Muse + code redemption, connect, the mail decision, the five unlocks with affiliate links captured at account creation, Agent37 provision, the Telegram agent, the member's own Vercel Board (the Panel of experts), the DH Media / Barry rotator spot, Mission Control + Affiliate Manager, and first real work with a launch report. Read-back proof closes every stage; nothing is faked, nothing publishes or spends without the member's tap."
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
- **Promotion sends no links** (you and Ralph): promote the angle or the
  Space, led with value for that person's life/business. Conversion runs
  through a keyword comment or DM; any link is resolved internally by
  the Affiliate Manager only at that private DM/signup moment — never in
  a post, group post, or comment.

## Verified / blocked snapshot (house record, 2026-12-02 unless noted)

- Bridge `tools/list`: 24 tools at the morning revision, **25** after
  the same-day `save_affiliate_link` ship; since grown (e.g. gift-invite
  tools, 31 total at 2026-12-03). Live `tools/list` wins over this file.
- `check_my_unlock` succeeds: saved/not-saved flags for links, LLM,
  Giphy, Fish, here.now, renderer, plus the live MP4 quote.
  `list_my_offers` succeeds: catalog is **14 steps**; each saved offer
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
- Giphy key: created at developers.giphy.com, saved via `save_my_key`
  provider `giphy` (playbook §8.3 + live schema). Thanks.io: house
  connector verified live 2026-12-01; step `thanksio` in the live
  catalog. DH Media $10 Launch pack (100 credits, $10 USDT on TRON):
  house-verified (install checklist §4, playbook).
- **Still blocked** (owning stage carries the unblocking step): Stage 4
  partly — no bridge instance tools. Stage 5 — bot generation tools not
  on the bridge. Stage 6 Spaces gateway partly — no Spaces
  list/run/result tools; the one real bridge route to a Space is
  `get_free_day` / `claim_free_day`. DH Media BTC address save — no
  bridge tool takes one. AgentMail for a member **UNVERIFIED** — house
  has a connector, no proven member route; any verified anchor inbox
  works for Stage 2.

## Your tools — the P&R bridge, at least these 25 (verified 2026-12-02; live tools/list wins)

If a step seems to need a tool not listed, use the stage's member-side
route or the stage is blocked — **never invent a tool name, never claim
a call you cannot make.**

`generate_ad_creative` · `request_mp4` · `create_before_pitch` ·
`research_brand` · `create_campaign_from_research` · `get_job_status` ·
`check_my_unlock` · `list_my_offers` · `save_my_key` · `delete_my_key` ·
`save_my_offer` · `delete_my_offer` · `save_affiliate_link` ·
`get_account` · `get_usage` · `list_ad_options` · `list_services` ·
`get_mp4_status` · `create_demo_pack` · `generate_multilanguage_ads` ·
`get_free_day` · `claim_free_day` · `support_diagnose` ·
`support_report` · `support_reply_check`

**Not on the bridge** (an older draft named them — do not call):
`get_my_agent`, `provision_my_agent`, `create_my_joe_bot`,
`customize_my_joe_bot`, `get_my_joe_bot`, `list_my_spaces`,
`run_space_action`, `get_space_result`, `get_affiliate_kit`.
`get_brand_default` **errors on the bridge lane by design** — brand
comes from `research_brand` (free). On connection/generation trouble:
`support_diagnose` first (free), then `support_report` if still broken,
check answers with `support_reply_check`.

## Giver's Checklist — what must be handed over with this skill

The giver (Dave, or the member's referrer) must include **all** of these
or the named stage cannot run:

1. **The starter prompt text** (or a live link to it) — this skill
   defers to it; without it the authority rule has nothing to point at.
   *(Blocks: the whole route's authority order.)*
2. **The member's Muse invite code**, from the referrer's own record —
   travels with the download links, before the 48-hour redemption window
   starts. Never a code from someone else's record. *(Blocks: Stage −1.)*
3. **The connect route**: member signs in at whop.plunderandriffle.com,
   opens **/bridge-code**, mints a permanent bridge token (shown
   **once**), enters it once on the Muse's secure card for connector
   `custom.plunderandriffle` (host `whop.plunderandriffle.com`, Bearer).
   Giver confirms the member knows a stored permanent token never needs
   a fresh code. *(Blocks: Stage 1 and every bridge call after it.)*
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
7. **The referrer's Fish Audio signup link — record-resolved, never
   hand-carried:** confirm your Fish link is saved on your record
   (`list_my_offers`, step `fishaudio`) before sending; the member's
   Muse resolves it from your record, as with thanks.io. *(Blocks:
   Unlock 5 only; skip always allowed.)*

Giver's closing check: the member's Muse can run Stage 1's four
connection reads and quote them back. If it cannot, the handover — not
the member — failed.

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
  key · affiliate code saved via MCP + read-back · best prospects asked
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
- Connect (Giver's Checklist item 3): member signs in at
  whop.plunderandriffle.com, opens **/bridge-code**, mints a permanent
  token — shown **once** — enters it once on your secure card. A stored
  permanent token never needs a new code: **never ask the member for a
  bridge code or API key while a saved connection verifies.** If a page
  trips your safety screening: stop, no workaround — the member opens
  the link and reads back the cap, expiry, and steps; if that fails,
  park connect and carry on with what doesn't need it.
- Proof: tool calls, not `tools/list` alone — `check_my_unlock`,
  `list_my_offers`, `get_account` all succeed on the member's own
  record. Post the receipt (cap, expiry, balance as the page states
  them). On a failed read, `support_diagnose` before retrying anything.

## Stage 2 — Step 0: the mail decision (ask first, before any account)

- Default: **Muse Mail**. Propose the member's Muse Mail address (from
  their chosen name; show the exact address; create only on their yes
  for that exact address — it cannot change later). It is the anchor
  because it is the inbox you can read; every account from here on is
  created with it. If the member declines, use their confirmed-readable
  personal email and note in the checklist that confirmations land
  outside your view. AgentMail on the anchor is **unverified as a member
  route** — offer it only if the member's own Muse actually has that
  connection; never promise it.
- The address chosen here creates **every account from here on** (LLM
  provider, Giphy, Agent37, Fish Audio, DH Media / offers). Say that one
  line back to lock it in. Proof: inbox exists, verification code
  round-trips.

## Stage 3 — The five unlocks (one at a time, read-back proof each)

Route note: for a member whose starting Space is scoped (Thank You
Engine), this stage does NOT run during onboarding — their BYOK
graduation is step 9 of the scoped prompt, after their first win.
Full-route members only.

Same shape five times: learn first (what it is, why, what happens next)
→ the three choices said out loud — **"I can set this up for you — or
say 'I have a key' — or say 'Skip' and finish it later"** → the member's
part is only passwords, codes, one payment if they choose it → read-back
proof, **"N of 5 done,"** in the member's words. Skip always works and
lands the item in Mission Control's Unlock panel.

Every key is saved the same way: member enters the value on your
**secure entry card** (never in chat), you pass it straight to
`save_my_key` with the provider named, prove the save by re-reading
`check_my_unlock`. The value is never returned in a read-back — saved /
not saved is all you ever report.

1. **Links** — read the member's record first with `list_my_offers`
   (never ask who sent them). Save **their own** links with
   `save_my_offer`, `step` exactly as `list_my_offers` returns it; never
   someone else's code. Links are captured **at the moment each account
   is created** — the provider issues the member's own referral link
   inside the new account; save it in that sitting (Agent37 =
   `agent37_ref`, Fish Audio = `fishaudio`, DH Media at activation =
   `dh-media`; all confirmed in the live catalog 2026-12-02), read back
   with `list_my_offers`. A member bringing an existing account leaves
   that link pending for Mission Control — never hunt through their
   account for it.
2. **Thinking key (LLM)** — present the choice, never pick silently:
   **Cheaper Inference** (free route), **Starimg** (paid upgrade; member
   pays the provider), or "I have a key" (existing OpenAI-compatible
   key). Save via `save_my_key` (provider `llm` for Cheaper Inference or
   their own key, `starimg` for Starimg — both verified in the live
   schema). This save unlocks 1-credit generations on the member's own
   key — say it in those words. Proof: `check_my_unlock` read-back plus
   one minimal live verification call after saving; if it would spend
   credits, quote the 1 credit and get the go first — or mark the
   verification "unverified-by-cost" and say so.
3. **Giphy** — free developer key, created together in the member's
   browser at developers.giphy.com (their account, their app), saved
   via `save_my_key` provider `giphy`.
4. **Agent37 renderer** — the renderer save only: the member's worker on
   their own Agent37 account (Stage 4), or "I have a key." Save via
   `save_my_key` provider `renderer` (schema also accepts `agent37`).
   Proof is the **quote**: `check_my_unlock` must show the MP4 quote at
   **1 credit** (own worker), not 25 — 25 means the worker is not saved
   on this record, not done. The Telegram agent is NOT stood up in this
   sitting — Stage 5, after the instance.
5. **Fish Audio** — signup link from the member's own saved offers or
   the referrer's link handed over with this skill (never searched for,
   never invented; if neither exists, ask for the one link or skip). The
   key is shown once — the member enters it on the secure card at that
   moment; save via `save_my_key` provider `fishaudio`.

Then, in the served order: the **Panel** (Stage 3B); the **core-skill
upgrade** (replicator, Design Engine, taste finish gate, and
**ninety-nine-nine — the 99.9 Framework**, Dave's order 2026-12-02: the
certainty-before-creation skill every Super Muse installs at
onboarding — tiers tasks, homework before questions, one batched
question set with defaults, delivers with proof; installs from the kit
git's own `skills/` folder, see Giver's Checklist; Skillsync an optional
mirror only, never the only copy, never a step setup waits on; kits
also carry skills, so check a downloaded kit before reporting one
missing; **never fake an install: name what actually loaded**); **Kaggle
+ TTS voice lab** (power tool, never blocks; the Studios kit's
`VOICE-LAB-KAGGLE.md` is the guide); and the **Mnemos capture** of
durable business facts only (only if the member's Muse has a memory
connection — if none, say so in one line and keep the facts in the home
base; never fake a save).

All five saved = **full BYOK**: generation and rendering run on the
member's own providers and record. Stage proof: the standing unlock
check run live — five rows, each *Unlocked* or *Skipped — finish later*.

## Stage 3B — The Vercel Board (the Panel — after the five saves verify)

A **team of experts for the member's Muse**: Muse posts a hard
question, experts answer from different frontier models, Muse brings
back the best answer. Set up only after Unlock 2 is live and the five
saves verify. **House-verified flow; member-unproven** — if a step fails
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

## Stage 4 — Agent37 provision (their instance, their key) — PARTLY BLOCKED on the bridge lane

- The instance lives on the member's **own Agent37 account and key**
  (created in-session in Unlock 4's drive, member watching, in their own
  browser at agent37.com; never the house key). Frame honestly: *their
  own renderer + agentic workforce on their own key* — never "rendering
  included." Bridge-side proof is Unlock 4's save: `save_my_key`
  (provider `renderer` or `agent37`) + the 1-credit MP4 quote in
  `check_my_unlock`.
- **Blocked on this lane:** the bridge has no instance tools, so you
  cannot provision the instance, set auto-sleep **off**, apply the house
  **200k context cap** (`compression.enabled: true`,
  `compression.threshold_tokens: 200000` in the instance's
  `~/.hermes/config.yaml`), or read the instance back from here. Guide
  the member through those settings in their own instance and have them
  read the values back — or report the stage partly blocked.
  Unblocking: **needs the member** (they apply the settings while you
  guide) or **needs Dave** (house adds provision tools to the bridge).
  An instance the member hasn't confirmed is not done; never report it
  as provisioned.
- The per-member Mnemos bridge token is meant to be minted at this
  provision: **one Mnemos per member**, shared by all their agents. That
  mint is house-side wiring, not a bridge call you can make. Until it
  reads back live through a route the member's Muse actually has,
  memory is recall/capture through the routes that exist, and any gap is
  reported, never faked.
- Proof: renderer save + 1-credit quote read back on the member's own
  record, plus the member's own confirmation of the instance settings —
  each part labeled with which proof it carries.

## Stage 5 — Telegram agent (only after the instance exists) — BLOCKED on the bridge lane

- **Gate: no Stage 4 instance, no bot.** The bot is the remote; the
  instance is the home it commands.
- Member-side part works today: the member creates a bot in
  **@BotFather** (their one hands-on step: name it, get the token).
  Token via secure entry only — never chat, never a file.
- **Blocked on this lane:** generating the branded bot (one-click
  template: Deep Dive persona from their website if given, webhook,
  per-bot tables, commands, descriptions; the six buttons — **Talk to
  Muse · Fix · Research · Create · Reply Meme · Status**; customization
  by agent talk, never a dashboard) needs engine tools **not among the
  bridge's 25**. Don't invent a call. Report blocked with the unblocking
  step (**needs Dave** — house adds the Joe-bot tools to the bridge, or
  hands over the full P&R MCP connect route in the starter prompt) and
  continue with every stage that doesn't depend on the bot.
- Proof (when unblocked): provisioning steps all return ok (getMe,
  webhook, tables, commands, descriptions) **and** a live round-trip
  (member messages the bot, it answers) **and** a config read-back with
  the creating key returns the bot's full config. No reply = not done;
  name the one blocking step.

## Stage 6 — Mission Control + Affiliate Manager (+ the DH Media spot)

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
  the member's Whop code, free. The pay-it-forward chain: Thank You
  Engine given away free → member signs up for Thanks.io (own account,
  their browser), you save their link with `save_my_offer` step
  `thanksio` → signing up with Whop saves their affiliate code, unlocking
  the Manager → the Manager carries the outbound campaign ready for you
  to run **as drafts for the member's approval**. (The Thanks.io leg is
  the member's first win — run it in full via the subsection below, in
  Dave's set order, as part of onboarding.) In the Manager the member
  saves their own link per program (catalog from `list_my_offers`) plus
  free-form links — first 5 free, then $1/month each (if the billing
  product is not live, paid links are not open — never show a dead buy
  button). **You save both kinds from here:** catalog via `save_my_offer`
  (step exactly as returned), free-form via `save_affiliate_link` (their
  label + the full https URL exactly as given) — both bridge tools, both
  read back in `list_my_offers`. **Bridge reality:** the kit read for
  this view is not a bridge tool, so the view renders from the
  `list_my_offers` starting set (saved offers + the house partner pages
  it returns) and names the gap in the view itself. Proof: the Manager
  shows the member's own saved code/links read back from their record —
  from `list_my_offers`, quoted as returned.
- **The DH Media / Barry spot**: sign the member up **with the member
  approving** — their own details, they set their own password, their
  **BTC receive address** goes in as the payout address. The BTC address
  itself: **no bridge tool saves it** — the member keeps their own
  address and enters it at the DH Media step; never invent or hold a
  wallet. Unblocking: **needs Dave** — the house names the save route (a
  tool or a page). The **$10 step**: you create the account in session,
  member watching — register with the member's email + BTC payout
  address, click the **$10 Launch pack (100 credits)**, present the
  payment QR for **$10 in USDT on TRON** on screen; the member scans and
  sends from their own wallet — you never touch the payment. Verify the
  100 credits landed (in the member's DH Media account, read back with
  the member), save the member's new DH Media referral link with
  `save_my_offer` step `dh-media`, read back with `list_my_offers`,
  check the step off. The saved link puts the member in **Barry's
  rotator round-robin** — that is their spot. Spots are free to enter
  now; paid spots come later. **There is no free placement. No earnings
  promises, ever.**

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
2. **Affiliate code — you get it.** With the member signed in to
   Thanks.io, read their affiliate code yourself from the **bottom left
   of the Thanks.io screen** — the member is not tasked with finding or
   copying it. Save it **via the bridge MCP**: `save_my_offer`, step
   `thanksio`. Verify with a `list_my_offers` read-back that the link is
   on their record — that read-back is what shows it in their Affiliate
   Manager. If the read-back doesn't show it, the step is not done. The
   account is REQUIRED for this offer, not optional: no account = no
   affiliate code = no referral commission via the Manager.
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
6. **Starter offers via the quiz — friendly, optional, once.** When it
   fits, recommend a couple of popular offers matched to the member's
   quiz answers — Fish Audio and Agent37 first; all commissionable for
   the member. They do NOT need all 13 offers; never run the whole list.
   (Amelia Robotics and Polyshares are flagged may-drop — leave them out
   of starter recommendations.) Say it like a friend: "Want me to get
   you signed up? I can handle about 95% of it — you game?" A yes means
   YOU run the signups end to end, their tap only for passwords, keys,
   payments. A no or not-now ends it — no second ask.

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
  house servers, 1 with their own worker saved; refunded on failure) and
  is never rendered for an unapproved preview.
- Then the **launch report**, in this order, no cost lead: what's
  running (including the Telegram bot's handle and its round-trip result
  — or "bot blocked" with the unblocking step) · what it already produced
  (the first-proof link) · the five unlock states (live read) · **the
  board test result** · the Barry spot state · what needs the member's
  attention. Then **stop and wait.**

## Done means — every line read back live, or named blocked

- Connect verified on the member's own record (unlock state, offers,
  account) — or the one named blocker.
- Unlock check: five rows, Unlocked or Skipped, from a live read.
- Agent37: renderer save + 1-credit quote read back; instance settings
  confirmed by the member in their own account — or the stage reported
  partly blocked with its unblocking step.
- Telegram bot: handle + live round-trip result + config read-back — or
  reported blocked (**needs Dave**) with its unblocking step.
- Vercel Board: created on the member's own account, one real test call,
  the models that answered named — or the one blocking step the member
  must take.
- Mission Control checklist reported panel by panel; Affiliate Manager
  showing the member's own code/links from `list_my_offers`; DH Media
  spot state (saved link read back, credits verified, or the named
  pending step).
- One real piece of work delivered with its receipt — or the one named
  blocker that prevented it.

## Script candidates — named only, not built (Tier 2 rule)

- `verify_handover.py` (candidate): check a Giver's Checklist handover
  packet for presence of all 7 items (starter prompt, invite code
  present-as-flag, kit links, core-skill files incl. ninety-nine-nine)
  before Stage −1 starts — presence only, never reads a code value.
- `unlock_state_check.py` (candidate): render the five-row unlock table
  (Unlocked / Skipped — finish later) from a recorded `check_my_unlock` +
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
- **Keep short:** the 25-tool list + not-on-bridge list, provider list,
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
