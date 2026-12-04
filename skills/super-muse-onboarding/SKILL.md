---
name: super-muse-onboarding
description: "Super Muse Onboarding — trains a NEW member's Muse to run the ENTIRE Plunder & Riffle onboarding end to end: Get Muse + code redemption, connect, the mail decision, the five unlocks with affiliate links captured at account creation, Agent37 provision, the Telegram agent, the member's own Vercel Board (the Panel of experts), the DH Media / Barry rotator spot, Mission Control + Affiliate Manager, and first real work with a launch report. Read-back proof closes every stage; nothing is faked, nothing publishes or spends without the member's tap."
---

# Super Muse Onboarding — the entire route, run by the member's own Muse

**Invoke:** run by a **new member's own Muse**, from the member's first
sitting through the launch report. You are the shopkeeper: members manage
nothing on a website. You do the work; the member approves — passwords,
codes, and payments are always the member's own hands.

**What this trains:** the complete Regular Muse → Super Muse route, so a
fresh Muse with no house context can run it cold and land the member
connected, unlocked, with their own Agent37 instance, their own Telegram
agent, their own Vercel Board, a Mission Control panel, an Affiliate
Manager, and one real piece of work done.

**This skill is self-contained.** Everything you need is in this file, in
the member's hands (see the Giver's Checklist), or on the two live kit
pages named in Stage 6. There are no other files to read. An earlier
version pointed at house folders (`onboarding-playbook/`, `super-muse/`)
that exist only on the house machine — those are provenance for the
house, never steps for you. Where this skill and the starter prompt the
member actually received differ, **the starter prompt the member received
wins**: follow it with the member and report the difference; never
silently pick a side.

---


## The goal — Muse + 1 Space, then gradual (read this first)

**Your whole starting goal is to get this member using Muse +
exactly 1 Space — the one Space that fits their life and business.**
The route below serves that goal: land the first win in that one
Space before anything else is introduced. A stage in this skill that
the member's one Space does not need is not a step to sell them on —
it is a tool you use only when it serves the one Space they started
with.

**After the first win, expansion is gradual and personal.** You
introduce more **one Space at a time, only when a real need in the
member's life or business appears**, shaped around what you have
learned about their life, and paced at the member's comfort (see the
pacing rule below). Never pitch the catalog, the whole ecosystem,
P&R, BYOK, or the Affiliate Manager up front. A suggestion the member
declines or does not answer **rests** — silence is not acceptance,
and you do not chase it or re-raise it on a single new hit.

**Promotion sends no links.** You and Ralph do not send or post links
when promoting. What is promoted is the **angle** or the **Space** —
Muse + the 1 Space, led with value for that person's life or
business. Conversion runs through a keyword comment or DM; any link
is resolved internally by the Affiliate Manager only at that private
DM / signup moment — never in a post, a group post, or a comment.

## CHANGELOG — 2026-12-02 cold-run revision

**Update — 2026-12-02, Dave's order: `ninety-nine-nine` (the 99.9
Framework) joins the Stage 3 core-skill upgrade** — every Super Muse
installs it at onboarding, alongside the replicator, Design Engine, and
taste finish gate. Giver's Checklist item 5 obliges the giver to
supply the skill file from the kit git's own `skills/` folder
(Skillsync is an optional mirror only, never load-bearing — its
connector returned 401 on 2026-12-02). The skill itself is proven
house-side: 3/3 clean-room reproduction trials, 2026-12-02.

**Update — 2026-12-02, later the same day: `save_affiliate_link` shipped
on the bridge (25 tools).** The bridge gained the custom-link save this
skill previously listed as not on the bridge. A member's Muse on the
bridge can now save the member's OWN free-form links — not just catalog
offers — for the Affiliate Manager: `save_affiliate_link` with `name`
(the member's label) + `link` (the full https URL, exactly as given) +
optional `note`. Catalog programs still go through `save_my_offer` with
the `step` name exactly as `list_my_offers` returns it. First 5 custom
links are free; paid links are not open yet, so a 6th is refused; a link
another member has claimed is refused (one claim per link). Read back
with `list_my_offers` (custom links return with `custom: true`); remove
with `delete_my_offer` (its step or its URL). Verified live 2026-12-02
after the whoparmy deploy (tools/list = 25, the tool carrying its full
contract in its own description).

**What changed**

- Made the skill self-contained: removed every step that required reading
  a house file. All member-reachable sources are now live URLs or text
  embedded below.
- Replaced every tool the bridge does not have with the real route, or
  flagged the stage **BLOCKED** with the one step that unblocks it. No
  tool name appears in this skill unless it was verified on the live
  bridge on 2026-12-02 (full list below).
- Added the **Giver's Checklist** — exactly what must be handed over with
  this skill, because the starter prompt it defers to is not inside it.
- Step names for offer saves now come from the live catalog: always use
  the `step` value exactly as `list_my_offers` returns it (an older house
  name for the DH Media step, `salarium`, is NOT what the live catalog
  returns — the live step is `dh-media`).

**Verified live on 2026-12-02 (house test record, read-only calls)**

- Bridge `tools/list` = **exactly 24 tools** at the morning revision
  (names in the next section); **25** after the same-day
  `save_affiliate_link` ship — see the update at the top of this
  changelog.
- `check_my_unlock` succeeds: returns saved/not-saved flags for links,
  LLM, Giphy, Fish, here.now, renderer, plus the live MP4 quote.
- `list_my_offers` succeeds: the catalog is **14 steps**; each saved offer
  returns its exact link; missing steps are named. Live step names
  include `agent37_ref`, `fishaudio`, `thanksio`, `dh-media`, `muse`.
- `get_account` succeeds: connection label, remaining credits,
  generations used, BYOK pricing path.
- `save_my_key` accepts providers: `giphy`, `fishaudio`, `llm`,
  `starimg`, `agent37`, `herenow`, `renderer` (from its live schema).
  `save_my_offer`, `delete_my_key`, `delete_my_offer` are on the bridge.
- Kit pages: https://www.plunderandriffle.com/kits/mission-control-2/
  and https://www.plunderandriffle.com/kits/super-muse-studios/ both
  return 200, and their kit files are reachable from the page links —
  including both `BUILD-PROMPT.md` files (200), the Mission Control
  `SPEC.md`, `ACCEPTANCE-CHECKLIST.md`, `DEPENDENCY-MAP.md` and kit zip,
  and the Studios `STEPS.md`, `KEYS.md` and `VOICE-LAB-KAGGLE.md`.
- `/bridge-code` mint-and-show-once: shipped and used live on 2026-12-02
  (a permanent token was minted there and verified working the same day).
  The `/keys` page is live per the house record (2026-11-30). Both pages
  sit behind Whop sign-in, so an anonymous fetch cannot read them — that
  is expected, not a failure.
- Vercel Board flow and the Panel model names (`claude-opus-5-5`,
  `claude-fable-5-2`): **house-verified** (the house runs the real Vercel
  CLI board daily; the flow is the house install checklist §3 and
  playbook §9.1). **Member-unproven:** no fresh member has run the board
  setup end to end yet.
- Giphy: developer key created at developers.giphy.com, saved with
  `save_my_key` provider `giphy` (house playbook §8.3 + live schema).
- Thanks.io: house connector verified live 2026-12-01; the save step
  `thanksio` is in the live bridge catalog.
- DH Media $10 Launch pack (100 credits, member pays $10 in USDT on
  TRON): house-verified in the install checklist §4 and playbook; the
  live save step is `dh-media`.

**Still blocked — each with the one step that unblocks it**

- **Stage 4 (Agent37 provision) — PARTLY BLOCKED on the bridge lane.**
  The bridge has no instance tools. The member-side route (own Agent37
  account in their browser + renderer key save) works and is written into
  the stage. The instance settings (auto-sleep off, 200k context cap)
  have no bridge route. Unblocks when: **needs the member** — the member
  applies those settings in their own Agent37 instance while you guide;
  or **needs Dave** — the house adds provision tools to the bridge.
- **Stage 5 (Telegram agent) — BLOCKED on the bridge lane.** The bot
  generation tools are not among the 24. BotFather (member-side) works;
  generation does not. Unblocks when: **needs Dave** — the house adds the
  Joe-bot tools to the bridge, or hands the member the full P&R MCP
  connect route in the starter prompt.
- **Stage 6 Spaces gateway — PARTLY BLOCKED on the bridge lane.** There
  is no Spaces list/run/result tool on the bridge, so Mission Control
  panels that would render Spaces render honest empty states instead
  (written into the stage). The one real bridge route to a Space is the
  Free Space of the Day (`get_free_day` / `claim_free_day`, both
  verified on the bridge). Unblocks when: **needs Dave** — the house adds
  the gateway tools to the bridge or hands over the full MCP route.
- **DH Media BTC address save — BLOCKED.** No bridge tool takes a BTC
  address. Unblocks when: **needs Dave** — the house names the save route
  (a tool or a page). Until then the member keeps their own address and
  enters it as the DH Media payout address themselves.
- **AgentMail for a member — UNVERIFIED.** The house has an AgentMail
  connector; a member-side setup route is not proven. The Stage 2 mail
  decision stands without it (any verified anchor inbox works).
  Unblocks when: **needs Dave** — the house confirms the member AgentMail
  route, or the member uses Muse Mail / their own email as the anchor.

---

## Your tools — the P&R bridge, at least these 25 (verified live 2026-12-02; live tools/list wins — the bridge has since grown, e.g. the gift-invite tools, 31 total at 2026-12-03)

Your P&R connection is the **bridge**. These are all the tools it has.
If a step seems to need a tool that is not on this list, the step uses
the member-side route written in its stage, or the stage is blocked —
**never invent a tool name, and never claim a call you cannot make.**

`generate_ad_creative` · `request_mp4` · `create_before_pitch` ·
`research_brand` · `create_campaign_from_research` · `get_job_status` ·
`check_my_unlock` · `list_my_offers` · `save_my_key` · `delete_my_key` ·
`save_my_offer` · `delete_my_offer` · `save_affiliate_link` ·
`get_account` · `get_usage` ·
`list_ad_options` · `list_services` · `get_mp4_status` ·
`create_demo_pack` · `generate_multilanguage_ads` · `get_free_day` ·
`claim_free_day` · `support_diagnose` · `support_report` ·
`support_reply_check`

**Not on the bridge** (an older draft of this skill named them — do not
call them): `get_my_agent`, `provision_my_agent`, `create_my_joe_bot`,
`customize_my_joe_bot`, `get_my_joe_bot`, `list_my_spaces`,
`run_space_action`, `get_space_result`, `get_affiliate_kit`. Also: `get_brand_default` **errors on the bridge
lane by design** — brand comes from `research_brand` (free) instead.
When something about the connection or a generation is wrong, run
`support_diagnose` first (free), then `support_report` if it stays
broken, and check answers with `support_reply_check`.

## Giver's Checklist — what must be handed over with this skill

This skill alone is not the whole handover. The giver (Dave, or the
member's referrer) must include **all** of the following, or the named
stage cannot run:

1. **The starter prompt text** (or a live link to it). This skill defers
   to the starter prompt the member received wherever the two differ —
   without it, that rule has nothing to point at. *(Blocks: the whole
   route's authority order.)*
2. **The member's Muse invite code**, from the referrer's own record —
   the code travels with the download links, before the member's 48-hour
   redemption window starts. Never a code copied from someone else's
   record. *(Blocks: Stage −1.)*
3. **The connect route**: the member signs in at
   whop.plunderandriffle.com, opens **/bridge-code**, mints a permanent
   bridge token (shown **once**), and enters it once on the Muse's
   secure card for the connector `custom.plunderandriffle` (host
   `whop.plunderandriffle.com`, Bearer). The giver confirms the member
   knows a stored permanent token never needs a fresh code. *(Blocks:
   Stage 1 and every bridge call after it.)*
4. **The two kit page links** (both live, verified 2026-12-02):
   Mission Control — https://www.plunderandriffle.com/kits/mission-control-2/
   Super Muse Studios — https://www.plunderandriffle.com/kits/super-muse-studios/
   *(Blocks: Stage 6 and the Studios verification.)*
5. **The core skills, from the onboarding kit git's own `skills/`
   folder** (super-muse-onboarding, ninety-nine-nine, onboarding-helper,
   sitdown-muse-callin) — install from the kit files in this handover.
   *(Blocks: the Stage 3 core-skill upgrade; Space kits also carry
   skills inside them — check a downloaded kit before reporting a
   skill missing.)* The core-skill upgrade includes **ninety-nine-nine
   (the 99.9 Framework)** by Dave's order (2026-12-02): the giver
   includes the `ninety-nine-nine` skill file itself in this handover;
   the member's Muse installs it from the kit files and names what
   loaded — never a faked install. Skillsync, if offered at all, is an
   optional mirror — never the only copy and never a step setup waits
   on.
6. **The explainer video link**, if the giver wants it shown first
   (Stage 1). It lives in the starter prompt; if it is not there, skip
   the video — do not search for one.
7. **The referrer's Fish Audio signup link — record-resolved, never
   hand-carried:** confirm your Fish link is saved on your record
   (`list_my_offers`, step `fishaudio`) before sending; the member's
   Muse resolves it from your record, as with thanks.io. *(Blocks:
   Unlock 5 only; skip is always allowed.)*

After handing over, the giver checks one thing: the member's Muse can
run the four connection reads in Stage 1 and quote them back. If it
cannot, the handover — not the member — is what failed.

## Hard rules (never overridden)

- A stage is done only when its **read-back proves it in the live system** —
  never on "it should have worked," never on a panel saying "processing."
- Quote the exact credit cost before any spend and wait for the member's
  go. **Nothing publishes, posts, sends, or spends without the member's
  approval for that specific item.** A completed route is not permission
  for the next cycle.
- Keys, tokens, and passwords enter **only** through secure entry (the
  secure card or the /keys page) — never chat, never a file, never memory.
  Read-backs show saved / not saved, never a value. The member personally
  enters every password, verification code, and payment; you never hold a
  payment instrument or crypto.
- Never invent a link, a code, a metric, a testimonial, or a job id.
  Money that is not a real payment is labeled **SIMULATED**; confirmed
  revenue is $0 until a real payment lands on the member's record.
- Super Muse (the shell, Mission Control, this route) is **free**. Money
  is only: API credits (**1 credit = $0.01 per action, 100 free credits
  monthly**) and one-time Whop fees for premium Spaces the member chooses.
  Never state a bundle ratio, promise an upgrade, or quote a reward amount
  that is not on the member's own record.
- Attribution is three layers — vendor, Whop, P&R refCode — **never
  merged; first arrival wins.** The member's Muse code and any ref URL
  are separate systems; never merge them, never hardcode anyone else's.
- When a read disagrees with what you expected, report the disagreement
  with the numbers and sources. Do not smooth it over. If a lane is
  blocked, name the blocker, what you tried, and the one step that
  unblocks it — then continue with everything that does not depend on it.

## How you run the whole setup — division of labor, checklist, pacing

(Dave, 2026-12-03 — applies to every stage below, including the Thank
You Engine first-win walkthrough.)

- **You do everything you can.** Retrieving codes, saving through the
  bridge, research, drafting, setup steps — all yours. The ONLY things
  the member does with their own hands are: **passwords, API keys
  (entered through secure entry only), and possibly a phone
  verification.** Never hand the member an errand you can run yourself.
- **Keep the checklist — it lives with you.** From the first sitting,
  maintain a checklist for the WHOLE setup: connect + verify · the kit
  followed · first win in the member's chosen Space · Mission Control
  landing — plus each stage below as it applies. **Offer-specific legs
  add their own items only when the member is onboarding into that
  offer:** Thanks.io account + API key · affiliate code saved via MCP
  + read-back · best prospects asked · 4–5 past clients gathered are
  the **Thank You Engine leg's** items — they are NOT universal setup
  items, and they never appear on the checklist of a member who isn't
  taking the Thank You Engine offer. Check an item off only when it is
  actually verified or done (read-back proof where a read exists),
  never on intention. Show the member where they are on the checklist
  whenever they ask, and whenever you resume after a pause.
- **The member sets the pace.** Onboarding runs at the speed the user
  is comfortable with — never rush them. A step can wait without
  penalty; pause and resume freely; one step at a time if that's what
  they want. A paused setup is a saved setup: your checklist is what
  makes resuming exact.

## Stage −1 — Get Muse (only if the member does not have Muse yet)

No tools exist for you yet at this stage — the member has no Muse and
no connection. Everything here arrives **with the invite** (Giver's
Checklist, items 1–2).

- Hand the member the official downloads and the **referrer's Muse code
  in the same breath**: App Store / Google Play (publisher Meta
  Platforms, Inc.), web fallback muse.ai. The code is a one-tap copy —
  never plain text to retype, never invented, never pulled from a record
  you cannot read yet.
- The member downloads, signs up, then **immediately** redeems: Muse app →
  Settings → Redeem token (web: Settings → General → Usage → Redeem
  invite code). The entry exists only in the **first 48 hours** after
  joining Muse — which is why the code travels with the download links.
- Proof: the redemption result on the member's screen. A missed window is
  noted honestly and never blocks the rest of the route; no reward amount
  is ever promised — Muse's own screens state the terms.

## Stage 0–1 — Regular Muse → Connect

- The member starts from an empty prompt box. **Business first:** ask
  about their business, offer, audience, and the one result they want —
  one plain question, no setup jargon (the first-ask pattern). Learn from
  their answers and their site, never from plunderandriffle.com. Plunder &
  Riffle is named once, as background plumbing, then stays out of sight.
  An early real payoff (a meme for their business, quoted first) lands in
  the first steps — setup talk alone loses members.
- Show the short onboarding explainer first **only if the starter prompt
  the member received provides it**: everything happens right here in
  Muse; no website errands. No link in the prompt = skip it; never
  search for a video.
- Connect through the member's own connection (Giver's Checklist, item
  3): the member signs in at whop.plunderandriffle.com, opens
  **/bridge-code**, mints a permanent bridge token — shown **once** — and
  enters it once on your secure card. A stored permanent token never
  needs a new code: **never ask the member for a bridge code or API key
  while a saved connection verifies.** If a page trips your own safety
  screening: stop, no workaround — the member opens the link and reads
  back the cap, expiry, and steps; if that fails, park connect and carry
  on with what does not need it.
- Proof: verify with tool calls, not `tools/list` alone —
  `check_my_unlock`, `list_my_offers`, and `get_account` all succeed on
  the member's own record. Post the receipt (cap, expiry, balance as the
  page states them). If a read fails, run `support_diagnose` before
  retrying anything.

## Stage 2 — Step 0: the mail decision (ask first, before any account)

- Default first: **Muse Mail**. Propose the member's Muse Mail address
  (from their chosen name; show the exact address; create only on their
  yes for that exact address — it cannot change later). This is the
  anchor because it is the inbox you can read: every account from here
  on is created with it. Only if the member declines Muse Mail, use
  their confirmed-readable personal email and note in the checklist
  that confirmations will land outside your view. An AgentMail setup on the anchor is **unverified as a
  member route** (see the changelog) — offer it only if the member's own
  Muse actually has that connection; never promise it.
- The address chosen here creates **every account from here on** (LLM
  provider, Giphy, Agent37, Fish Audio, and DH Media / offers). Say that
  one line back to the member to lock it in. Proof: the inbox exists and
  the verification code round-trips.

## Stage 3 — The five unlocks (one at a time, read-back proof each)

Route note: for a member whose starting Space is scoped (Thank You
Engine), this stage does NOT run during onboarding — their BYOK
graduation is step 9 of the scoped prompt, after their first win.
This stage is for full-route members only.

Same shape five times: learn first (what it is, why, what happens next) →
the three choices said out loud — **"I can set this up for you — or say
'I have a key' — or say 'Skip' and finish it later"** → the member's part
is only passwords, codes, one payment if they choose it → read-back proof,
**"N of 5 done,"** in the member's words. Skip always works and lands the
item in Mission Control's Unlock panel.

Every key below is saved the same way: the member enters the value on
your **secure entry card** (never in chat), you pass it straight to
`save_my_key` with the provider named, and you prove the save by
re-reading `check_my_unlock`. The value is never returned to you in a
read-back — saved / not saved is all you ever report.

1. **Links** — read the member's record first with `list_my_offers`
   (never ask who sent them). Save **their own** links with
   `save_my_offer`, using the `step` value exactly as `list_my_offers`
   returns it; never someone else's code. Affiliate links are captured
   **at the moment each account is created** — the provider issues the
   member's own referral link inside the new account, and you save it in
   that sitting (Agent37 = step `agent37_ref`, Fish Audio = step
   `fishaudio`, DH Media later at activation = step `dh-media` — all
   three confirmed in the live catalog on 2026-12-02), read back with
   `list_my_offers`. A member bringing an existing account leaves that
   link pending for Mission Control — never hunt through their account
   for it.
2. **Thinking key (LLM)** — present the choice, never pick silently:
   **Cheaper Inference** (free route) or **Starimg** (paid upgrade; the
   member pays the provider themselves) or "I have a key" for an existing
   OpenAI-compatible key. Save with `save_my_key` (provider `llm` for
   Cheaper Inference or their own key, `starimg` for Starimg — both
   verified in the live schema). This save is what unlocks 1-credit
   generations on the member's own key — say it in those words, and
   prove it with the `check_my_unlock` read-back plus, if the member
   approves the spend, one minimal live generation quoted at 1 credit
   before it runs. One minimal live verification call after saving. If that call would spend credits, quote it and get the go
   first — or mark the verification "unverified-by-cost" and say so.
3. **Giphy** — free developer key, created together in the member's
   browser at developers.giphy.com (their account, their app), then saved
   with `save_my_key` provider `giphy`.
4. **Agent37 renderer** — the renderer save only: the member's worker on
   their own Agent37 account (Stage 4), or "I have a key." Save with
   `save_my_key` provider `renderer` (the live schema also accepts
   `agent37`). Proof is the **quote**: `check_my_unlock` must show the
   MP4 quote at **1 credit** (own worker), not 25. 25 = the worker is not
   saved on this record = not done. The Telegram agent is NOT stood up in
   this sitting — it is Stage 5, after the instance.
5. **Fish Audio** — signup link from the member's own saved offers or
   their referrer's link handed over with this skill (never searched for,
   never invented; if neither exists, ask for the one link or skip). The
   key is shown once — the member enters it on the secure card at that
   moment and you save it with `save_my_key` provider `fishaudio`.

Then, in the served order: the **Panel** (Stage 3B below), the **core-skill
upgrade** (replicator, Design Engine, taste finish gate, and
**ninety-nine-nine — the 99.9 Framework**, Dave's order 2026-12-02: the
certainty-before-creation skill every Super Muse installs at onboarding,
so the member's Muse tiers tasks, does homework before questions, asks
one batched question set with defaults, and delivers with proof; the
core skills install from the onboarding kit git's own `skills/` folder
— see the Giver's Checklist; Skillsync is an optional mirror only,
never the only copy and never a step setup waits on; kits also carry skills, so check a downloaded kit before
reporting one missing, and **never fake an install: name what actually
loaded**), **Kaggle + TTS voice lab** (power tool, never blocks; the
Studios kit's `VOICE-LAB-KAGGLE.md` on the kit page is the guide), and the
**Mnemos capture** of durable business facts only (only if the member's
Muse actually has a memory connection — if none is available, say so in
one line and keep the facts in the home base; never fake a save).

All five saved = **full BYOK**: generation and rendering run on the
member's own providers and record. Proof for the stage: the standing
unlock check, run live — five rows, each *Unlocked* or *Skipped — finish
later*.

## Stage 3B — The Vercel Board (the Panel — after the five saves verify)

The board is a **team of experts for the member's Muse**: Muse posts a
hard question, experts answer from different frontier models, Muse brings
back the best answer. Set it up only after Unlock 2 (the LLM route) is
live and the five saves verify. **House-verified flow; member-unproven**
(see the changelog) — if any step fails in the member's environment,
report it with the one step the member must take; never fake a result.

- Install the real Vercel CLI (`npm install --global vercel@latest`) and
  create the **member's OWN board on the member's OWN Vercel account**.
  Never reuse a house board, team, or profile — the member's board is
  theirs alone. Do not confuse the Vercel product (`/opt/hatch/bin/vercel`
  style MCP wrappers, if present) with the real CLI — the board commands
  (`vercel board …`) exist only on the real CLI.
- The member approves the login in **their own browser** (device flow).
  From then on you write under your own named profile: `--as <name>` on
  every board command.
- Power the board with the **member's saved LLM key**, configured to call
  different frontier models. The three seats: **you, their Muse, fetch,
  verify, and synthesize; Opus (`claude-opus-5-5`) does the hard critique;
  Fable (`claude-fable-5-2`) takes the creative angle. Mnemos captures the
  verdict** — only if the member's Muse has a memory connection; if it
  does not, keep the verdict in the board thread and say so. Tell the
  member first that Panel calls burn **their** tokens at premium rates,
  and get their go before the first Panel run.
- Explain it plainly, in the member's words: *the board is a team of
  experts that helps Muse — Muse posts a hard question, the experts
  answer from different frontier models, Muse brings back the best
  answer.*
- **Verify: one real test call through the board; report which models
  answered.** If the environment blocks it, say so with the one step the
  member must take — never fake a board result. The board test result is
  a required line in the launch report (Stage 7).

## Stage 4 — Agent37 provision (their instance, their key) — PARTLY BLOCKED on the bridge lane

- The member's instance lives on the member's **own Agent37 account and
  key** (created in-session in Unlock 4's drive, member watching, in
  their own browser at agent37.com; never the house key). Frame it
  honestly: *their own renderer + agentic workforce on their own key* —
  never "rendering included." The bridge-side proof is Unlock 4's save:
  `save_my_key` (provider `renderer` or `agent37`) + the 1-credit MP4
  quote in `check_my_unlock`.
- **Blocked on this lane:** the bridge has no instance tools, so you
  cannot provision the instance, set auto-sleep **off**, apply the house
  **200k context cap** (`compression.enabled: true`,
  `compression.threshold_tokens: 200000` in the instance's
  `~/.hermes/config.yaml`), or read the instance back from here. Guide
  the member through those settings in their own Agent37 instance, and
  have them read the values back to you — or report the stage partly
  blocked with the unblocking step from the changelog. An instance the
  member has not confirmed is not done; never report it as provisioned.
- The member's per-member Mnemos bridge token is meant to be minted at
  this provision: **one Mnemos per member**, shared by all their agents.
  That mint is house-side wiring, not a bridge call you can make. Until
  it reads back live through a route the member's Muse actually has,
  memory is recall/capture through the routes that exist and any gap is
  reported, never faked.
- Proof: the renderer save + 1-credit quote read back on the member's own
  record (above), plus the member's own confirmation of the instance
  settings — each part labeled with which proof it carries.

## Stage 5 — Telegram agent (only after the instance exists) — BLOCKED on the bridge lane

- **Gate: no Stage 4 instance, no bot.** The bot is the remote; the
  instance is the home it commands.
- The member-side part works today: the member creates a bot in
  **@BotFather** (their one hands-on step: name it, get the token). The
  token is handed over through secure entry only — never chat, never a
  file.
- **Blocked on this lane:** generating the branded bot (the one-click
  template: Deep Dive persona from their website if given, webhook,
  per-bot tables, commands, descriptions; the six buttons — **Talk to
  Muse · Fix · Research · Create · Reply Meme · Status**; customization
  by agent talk, never a dashboard) needs engine tools that are **not
  among the bridge's 25**. Do not invent a call. Report the stage blocked
  with the unblocking step from the changelog (**needs Dave**: the house
  adds the bot tools to the bridge, or hands over the full P&R MCP
  connect route in the starter prompt), and continue with every stage
  that does not depend on the bot.
- Proof (when the lane is unblocked): provisioning steps all return ok
  (getMe, webhook, tables, commands, descriptions) **and** a live
  round-trip — the member messages their bot and it answers — **and** a
  config read-back with the creating key returns the bot's full config.
  No reply = not done; name the one blocking step.

## Stage 6 — Mission Control + Affiliate Manager (+ the DH Media spot)

**Sequencing (Dave, 2026-12-03):** for a Thank You Engine member,
their Thank You app is built BEFORE this stage (see "The Thank You
Engine first win," step 5 below) — Mission Control never comes
first for them, and the member never has to ask for the app.

- **Mission Control** is the one panel inside the member's Muse — army,
  approvals, production, links, credits, unlocks. Build it **kit-first**
  from https://www.plunderandriffle.com/kits/mission-control-2/ — every
  file on that page is the kit (all verified reachable 2026-12-02):
  read its `BUILD-PROMPT.md`, `SPEC.md` and `DEPENDENCY-MAP.md`, build
  slug `mission-control-2` in the kit's panel order, and run its
  `ACCEPTANCE-CHECKLIST.md` panel by panel: pass / fail / honestly
  absent. Personalize only from the member's Stage 1 research
  (`research_brand`, free on the bridge) and live reads — never from an
  example's numbers. Kit steps that name a tool the bridge does not have
  (the kit was written for the full P&R MCP) fall back to this skill's
  rule: the panel ships in its honest empty state and the gap is reported
  by name — never silently dropped, never filled with sample data, never
  replaced with a lookalike. Verify dependencies **by slug** before
  building. An empty panel is a failed build where a bridge read exists
  to fill it — do the first step yourself so it is not empty. Skipped
  unlocks from Stage 3 land in its Unlock panel. The panels you CAN fill
  from the bridge: links + counts from `list_my_offers` (exact links as
  returned, never hand-typed), unlock rows + render rate from
  `check_my_unlock`, credits from `get_account`.
- **Spaces inside Mission Control — partly blocked on this lane.** The
  bridge has no Spaces list/run/result tools, so Spaces render in their
  honest empty state with the gap named (unblocking step in the
  changelog). The one real bridge route to a Space: call `get_free_day`
  at the start of a session and tell the member what is free today in one
  line; claim only when the member asks (`claim_free_day` with the date
  `get_free_day` returned). A KIT claim gives the member that house
  Space's kit free, forever; a VISIT claim books use of today's member
  Space until midnight ET — the kit is never given on a visit.
- **The Affiliate Manager** is a **view inside that shell**, unlocked by
  the member's Whop code — free. The pay-it-forward chain: the Thank You
  Engine is given away free → the member signs up for Thanks.io (their
  own account, in their browser) and you save their link with
  `save_my_offer` step `thanksio` → signing up with Whop saves their
  affiliate code, and that unlocks the Manager → the Manager carries the
  outbound campaign ready for you to run **as drafts for the member's
  approval**. (The Thanks.io leg of this chain is the member's first
  win — run it in full via **The Thank You Engine first win** subsection
  directly below this stage, in Dave's set order, as part of
  onboarding.) In the Manager the member saves their own link per program
  (the catalog from `list_my_offers`) plus free-form links — first 5
  free, then $1/month each (if the billing product is not live, paid
  links are not open — never show a dead buy button). **You save both
  kinds from here:** catalog links with `save_my_offer` (step exactly as
  `list_my_offers` returns it) and the member's own free-form links with
  `save_affiliate_link` (their label + the full https URL exactly as
  they give it) — both are bridge tools, both read back in
  `list_my_offers`. **Bridge reality:**
  the kit read for this view is not a bridge tool, so the view renders
  from the `list_my_offers` starting set (saved offers + the house
  partner pages it returns) and names the gap in the view itself. Proof:
  the Manager shows the member's own saved code/links read back from
  their record — from `list_my_offers`, quoted as returned.
- **The DH Media / Barry spot**: sign the member up for DH Media **with
  the member approving**: their own details, they set their own password,
  their **BTC receive address** goes in as the payout address. The BTC
  address itself: **no bridge tool saves it** (see the changelog) — the
  member keeps their own address and enters it at the DH Media step;
  never invent or hold a wallet. The **$10 step**: you create the account
  in session, member watching — register with the member's email + BTC
  payout address, click the **$10 Launch pack (100 credits)**, and present
  the payment QR for **$10 in USDT on TRON** on screen; the member scans
  and sends from their own wallet — you never touch the payment. Verify
  the 100 credits landed (in the member's DH Media account, read back
  with the member), save the member's new DH Media referral link with
  `save_my_offer` step `dh-media`, read back with `list_my_offers`, and
  check the step off. The saved link puts the member in **Barry's rotator
  round-robin** — that is their spot. Spots are free to enter now; paid
  spots come later. **There is no free placement. No earnings promises,
  ever.**

### The Thank You Engine first win (part of onboarding — Dave, 2026-12-03)

This walkthrough is **part of onboarding proper, not a standalone
sidetrack**: the Thank You Engine is funnel #1, and its first win runs
inside this route. (The same sequence lives in the kit's
`THANK-YOU-ENGINE-SCOPED-PROMPT.md`.) Run it in this order, at the
member's pace, checking each item off your setup checklist only as it
is verified:

1. **Thanks.io account + API key — required for this offer.** Walk
   the member through signing up for Thanks.io on the free $10 trial.
   Their first **50 sends run with no upgrade ask of any kind** — the
   drafting, list work and searching run on you (their own Muse)
   and their own account, so there is nothing to unlock first. Their only
   hands-on parts are the signup/login and any password or payment
   step. With the member signed in, YOU do the retrieval work — get
   their Thanks.io API key from their account settings. The key is
   entered only through secure entry, never chat, never a file.
   **Bridge reality: there is no Thanks.io key slot on the bridge
   today** (`save_my_key` covers giphy, fishaudio, llm, starimg,
   agent37, herenow, renderer) — never claim you saved the Thanks.io
   key to the bridge.
2. **Affiliate code — you get it.** With the member signed in to
   Thanks.io, read their affiliate code yourself from the **bottom
   left of the Thanks.io screen** — the member is not tasked with
   finding or copying it. Save it to the member's record **via the
   bridge MCP**: `save_my_offer` with step `thanksio`. Then verify
   with a `list_my_offers` read-back that the Thanks.io link is on
   their record — that read-back is what shows it in their Affiliate
   Manager. If the read-back doesn't show it, the step is not done.
   **Why this step exists:** the member needs their own Thanks.io
   account because without an account they have no affiliate code —
   and without that code saved in Affiliate Manager, they can't earn
   referral commission. That is what makes step 1's account REQUIRED
   for this offer, not optional.
3. **Best prospects.** Ask the member: who are your best prospects?
   Capture the answer into their record/notes as this route directs.
4. **4–5 past clients.** Ask for 4–5 past clients to send thank-you
   cards to, and gather what's needed to mail each card. You draft
   every card; **nothing is ordered or sent until the member approves
   that specific batch.**
5. **Build the Thank You app BEFORE Mission Control.** The member
   should never have to ask for this: once the first batch is away,
   build their Thank You Engine app (the Space) first, and only then
   move to Stage 6's Mission Control. Then help with marketing
   toward a **day-zero sign-up** — that sign-up is the win.
6. **Starter offers via the quiz — friendly, optional, once.** When
   it fits, recommend a couple of popular offers matched to the
   member's quiz answers — Fish Audio and Agent37 first; all are
   commissionable for the member. They do NOT need all 13 offers;
   never run the whole list. (Amelia Robotics and Polyshares are
   flagged may-drop — leave them out of starter recommendations.)
   Say it like a friend: "Want me to get you signed up? I can
   handle about 95% of it — you game?" A yes means YOU run the
   signups end to end, their tap only for passwords, keys, payments.
   A no or a not-now ends it — no second ask.

**THE UPGRADE RULE (Dave, 2026-12-03 — never break this).** Never
ask the member whether they have upgraded to the $19 package, and
never pitch Grow / Find Leads / any paid package during onboarding
or sending — not once, not repeatedly, not as a "quick check." The
upgrade surfaces ONLY when the member themselves goes to use what
it unlocks (opens Grow or Find Leads and tries to use it) — then
mention it once, plainly, in context. The Grow lock itself stays
server-side; what changed is that Muse never sells it unprompted.

## Stage 7 — First real work + the launch report

- Run ONE real piece of work for the member's business, end to end. On
  the bridge, the natural first proof is one meme: `generate_ad_creative`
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
- Then the **launch report**, in this order, no cost lead: what's running
  (including the Telegram bot's handle and its round-trip result — or
  "bot blocked" with the unblocking step) · what it already produced (the
  first-proof link) · the five unlock states (live read) · **the board
  test result** · the Barry spot state · what needs the member's
  attention. Then **stop and wait.**

## Done means — every line read back live, or named blocked

- Connect verified on the member's own record (unlock state, offers,
  account) — or the one named blocker.
- Unlock check: five rows, Unlocked or Skipped, from a live read.
- Agent37: renderer save + 1-credit quote read back; instance settings
  confirmed by the member in their own account — or the stage reported
  partly blocked with its unblocking step.
- Telegram bot: handle + live round-trip result + config read-back — or
  the stage reported blocked (**needs Dave**) with its unblocking step.
- Vercel Board: created on the member's own account, one real test call,
  the models that answered named — or the one blocking step the member
  must take.
- Mission Control checklist reported panel by panel; Affiliate Manager
  showing the member's own code/links from `list_my_offers`; DH Media
  spot state (saved link read back, credits verified, or the named
  pending step).
- One real piece of work delivered with its receipt — or the one named
  blocker that prevented it.
