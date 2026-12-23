# Onboarding Kit — Plunder & Riffle

> **Screenshots: N/A for this kit** — it replicates no single Space, so there is no one surface to capture; see `screenshots/README.md` for why, and for what to match against instead. Each Space's own kit carries its real screenshots — open/view those FIRST when building that Space.


The canonical source for bringing a new member into Plunder & Riffle
through a specific Space: the per-Space registry, the Day-0 handover
packet, the scoped prompt variants, and the member-facing skills.

**Public on purpose.** Everything here is instructions. Instructions are
inert without a member's own P&R bridge key — the engine entitlement,
checked server-side, is the gate. No keys, codes, tokens, or member data
live in this repo, ever; if a file here ever appears to contain one, it
is a defect — stop and report it.

**Canonical-source rule:** this repo is canonical. The giver's workspace
copies are working copies. A handover cites this repo + the commit it
was assembled from, and when exactness matters a file is fetched at a
pinned commit SHA — never from a floating branch.


## The Day Zero offer (Dave, 2026-12-22)

This is THE offer for people still figuring out AI and how to make money with it.

As 2027 approaches and AI takes more market share from the computer, give your Muse this on Day Zero. The one thing agents can't do alone is earn from referrals — that takes a human's relationships, plus Muse doing the setup and promotion.

Your Day Zero package:
1. Muse does the setup. First, Agent37 and Fish Audio — Muse signs you up using your referrer's links (pulled from the P&R MCP, your own link wins if you have one), on your Muse Mail. You only step in for payment, captcha, or approval. You are never sent to click, fetch, or paste a link. Muse saves your own new Agent37 and Fish links and reads them back as proof. You receive free credits from those signups.
2. Affiliate Manager holds your book: 9 offers, plus your first 5 own links free (then $1/month each).
3. Your rotator door puts the right link in the first comment: /api/bridge/rotator/go?ref=<your refCode> — never homepage+ref.
4. Ask Muse when you're stuck. Ask Ralph drafts one promotion — Muse plus exactly one Space, keyword CTA, no links in the post. You tap approve; nothing posts without you.

Earning can start Day Zero. No income guarantee — confirmed revenue is $0 until real payments exist.

## The goal — Muse + 1 Space, then gradual

**The whole starting goal is: get the member using Muse + exactly
1 Space — the one Space that fits their life and business.** The first
win happens in that one Space, before anything else is introduced.

After that first win, the member's own Muse gradually gets them into
more: **one next Space at a time, only when a real need in the
member's life or business appears**, shaped around what their Muse
has learned about their life, and paced at the member's comfort.
Nothing pitches the catalog, the whole ecosystem, P&R, BYOK, or the
Affiliate Manager up front — and a suggestion the member declines or
doesn't answer rests; it is not chased.

**The goal ladder (onboarding reset, Dave, 2026-12-07):** (1)
connect — gift-bound when a gift code exists; (2) first win in the
member's 1 Space, before any key or purchase ask; (3) **BYOK: one
LLM key** — THE goal after the first win. The LLM route order is
fixed: **Cheaper Inference is the first/default route**; "I have a
key" (any OpenAI-compatible key) is second; **Starimg is a later
premium upgrade only**, named in one line, never walked through at
onboarding. **"Full BYOK" = the LLM key saved + verified** — Giphy
is optional only (never required, never counted).
**Agent37 + Fish Audio are Day-0 goals — Muse sets them up first
(Dave, 2026-12-22, superseding the Dec 7 deletion).** The other 7
offers are natural-flow only, no batch signup. **Account capture is
how Muse does that setup:** the member's Muse signs up / logs
in itself on the member's Muse Mail address (verification codes
land in the inbox it can read), retrieves the member's OWN affiliate
link itself from the account's Referral page, and saves it via
`save_my_offer` (`agent37_ref` / `fishaudio`) with a `list_my_offers`
read-back. **The member is never asked for an affiliate link, and
an affiliate link is never asked for in place of an API key** —
the API key is a different artifact (Settings → API Keys, secure
entry only, `save_my_key`). Full protocol: "Account capture" in
`skills/super-muse-onboarding/SKILL.md`. **Rule 0 — check first, create never-first** — opens every
member-side flow: existing Muse Mail check, `get_account`,
`check_my_unlock`, `list_my_offers`, in that order; anything already
saved is done, never re-created, never re-asked — **on the member's
own record only**: `themusefactory@muse.ai` / "Whop Content Factory"
is Dave's house/admin account, and keys saved there (Fish Audio,
Agent37, Starimg) are the admin's, never the member's — an agent
reading that record is connected as the inviter/admin and must
complete the member's own connect before Rule 0 counts anything as
done (identity guard, SKILL.md Rule 0). **Provisioning is a real
step (SKILL.md Stage 4):** once the member's Agent37 key is saved,
their Muse provisions their instance by bridge call
(`provision_my_agent`, read back with `get_my_agent`) — that
instance is their agent, their renderer, and where their memories
are written (their Mnemos token mints at provision). **Telegram
registration is Ada, sent right after that provision read-back:**
the member opens
**https://t.me/TheMuseFactoryBot** (@TheMuseFactoryBot), sends
/start, and picks their Space — no BotFather, no member-created
bot, no token (SKILL.md Stage 2B). And no member is
ever sent to set up hosting or a worker: never set up Railway —
provisioning is Muse's call, never a member console task.

**Ask Muse — help is built in.** For any onboarding question or stuck step, the
member's Muse calls `get_onboarding_help` on the bridge MCP first
(free; it reads the member's live server state). For any other
problem it runs the diagnose-first drill — `support_diagnose` →
fix and retry → `support_report` → `support_reply_check` — over the
same bridge connection (P&R Support MCP). The member-facing
reminder rides in every handover: their Muse can fix most problems
itself, can reach the Plunder & Riffle team directly when it can't,
and the member never troubleshoots alone and never sets up
infrastructure. **Help — free, always available:**
`get_onboarding_help`, `get_onboarding_state`, `support_diagnose`,
`support_report`, `support_reply_check`.

**Referrer links come from the MCP — `effectiveOffers`.** When a
program signup is actually needed, the member's Muse calls
`list_my_offers` and uses `effectiveOffers`: the member's own saved
link first (`source: "own"`), and where they have a gap, their
referrer's link (`source: "referrer"`, also in `referrerOffers`;
`referrer` names who referred them). Agent37 (`agent37_ref`) and
Fish Audio (`fishaudio`) are the priority pair when those accounts
are needed — sign up through the effective link on the member's
Muse Mail address, then save the member's OWN new link via
`save_my_offer` with a `list_my_offers` read-back. Never ask the
member to fetch or paste an affiliate link, and never present a
referrer's link as the member's own. **Muse does the setup — the
member is never sent to click an affiliate link.** The effective
link is used internally by Muse during signup. Any public
destination to plunderandriffle.com routes through the member's
Affiliate Manager link rotator door —
`https://www.plunderandriffle.com/api/bridge/rotator/go?ref=<member refCode>`
— which 302s to the next entry in their rotation. The bare
homepage with `?ref=` does NOT serve rotation. Never a static page
or raw partner link in a post or first comment; the first-comment
link is the rotator door.

**Ask Ralph — promotion sends no links.** Ask Ralph is the
Affiliate Manager promotion lane built in for every new member:
Ralph promotes Muse + exactly ONE Space, shaped around the
recipient, with a keyword comment/DM call to action. Muse and Ralph do not send or post
links when promoting. What is promoted is the **angle** or the
**Space** — Muse + the 1 Space, led with value for that person's
life or business. Conversion runs through a keyword comment or DM;
any link is resolved internally by the Affiliate Manager only at that
private DM / signup moment — never in a post, a group post, or a
comment.

## The giver's exact procedure

Run by the giver's Muse (Dave's, or a referrer's) BEFORE any handover.
The `onboarding-helper` skill (`skills/onboarding-helper/`) drives this;
the steps are:

1. **Name the starting Space.** One question: which Space is this member
   starting with?
2. **Look it up in the registry** — `SPACE-ONBOARDING-REGISTRY.md`. The
   entry sets the onboarding depth; depth is the Space's, never the
   giver's habit. A Space that is not in the registry gets no improvised
   handover — report it as not-yet-registered.
3. **Assemble at that depth:**
   - `full` → the Day-0 Handover Packet (`DAY0-HANDOVER-PACKET.md`) is
     the template, with the Space's kit link first in the paste block.
     The member's Muse runs the full route in
     `skills/super-muse-onboarding/SKILL.md`.
   - `scoped` → the Space's prompt variant only, plus that Space's own
     connections. Nothing from the full route leaks in — no
     unlock ladder, no Board, no Mission Control, no /build prompt. **One
     named exception, Thank You Engine: its prompt opens with a single
     bridge-lite connect used only for attribution, signup-link
     resolution, and saving a link the member volunteers for product
     setup (their own Thanks.io link). That exception is part of the
     scoped flow, not a leak — and it never names starter offers:
     affiliate signups are not an onboarding step (2026-12-07).** The
     assembled handover is leak-checked before it ships.
     **Teeth (2026-12-03):** that connect is now server-enforced —
     the bridge code is bound to the gift invite, the exchange
     claims the attribution and returns an `onboarding` grant
     (referrer, resolved signup link, entitlements, checklist), and
     the Day-0 checklist is server-tracked on the bridge
     (`get_onboarding_state`, `complete_onboarding_step`,
     `get_onboarding_help`). The member's Muse reads the grant; it
     never derives attribution or links itself. A giver checks
     their own link state before handing over via
     `prepare_gift_handoff`.
4. **Fill the giver fields** from the giver's OWN record — never copied
   from anyone else's: their Muse invite code (it travels with the
   download links; the member's redemption window is their first 48
   hours), their Fish Audio signup link if the route needs it, and the
   starting Space named in the packet's marked spots. Attach the skill
   files the packet's fill-in card names (today: `super-muse-onboarding`
   and `ninety-nine-nine`, from `skills/` here).
5. **Send it as one message** — member-facing text + the paste block.
   The giver sends it; this kit never sends anything itself.
6. **Post-handover check:** the member's Muse quotes back the four
   connection reads from the route's connect stage. If it cannot, the
   handover — not the member — is what failed.

## What's in here

| File | What it is |
|---|---|
| `SPACE-ONBOARDING-REGISTRY.md` | One entry per Space: depth, kit page, repo, prompt variant, this-Space-only connections, day-0 first proof, giver fill-ins, verification evidence |
| `DAY0-HANDOVER-PACKET.md` | The full-route handover template: giver fill-in card + member message + paste block |
| `THANK-YOU-ENGINE-SCOPED-PROMPT.md` | The scoped prompt variant for Thank You Engine — runs entirely in the member's own Muse |
| `skills/onboarding-helper/` | The giver-side skill that assembles the right handover per Space |
| `skills/super-muse-onboarding/` | The member-side skill that runs the full Regular Muse → Super Muse route |
| `skills/ninety-nine-nine/` | The 99.9 Framework — certainty before creation; installed by every Super Muse at onboarding |
| `MANIFEST.json` | sha256 + byte size for every file in this repo (except itself) — recompute and compare before relying on a copy |

## The two depths, in one paragraph each

**Scoped** — the Space runs inside the member's Muse on its own
(Thank You Engine is the standing example: it uses Muse, not P&R).
Lowest friction, one job, no P&R route. Scoped setups are a front door
INTO the ecosystem: P&R arrives after the first win, as an invitation —
never as a gate before it.

**Full** — the Space is part of the Super Muse route: connect
(permanent bridge token — gift-bound through the gift link when a
gift exists, otherwise minted by the member at /bridge-code, entered
once on the secure card, never in chat), the Rule 0 check-first
reads, the mail decision, the first win in the member's 1 Space,
BYOK (one LLM key, Cheaper Inference first), Mission Control, and
first real work — every stage closed by read-back proof on the
member's own record.

## Rules that never bend

- Nothing publishes, sends, or spends without the member's approval for
  that specific item. A completed route is not permission for the next
  cycle.
- Keys, tokens, and passwords enter only through secure entry — never
  chat, never a file, never this repo.
- Claims stay honest: a demo is not traction; money that is not a real
  payment is labeled SIMULATED; confirmed revenue is $0 until a real
  payment lands on the member's record.
- Where the starter prompt a member actually received and a skill here
  differ, the starter prompt the member received wins — follow it and
  report the difference.
