# Onboarding Kit — Plunder & Riffle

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

**Promotion sends no links.** Muse and Ralph do not send or post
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
     connections. Nothing from the full route leaks in — no five
     unlocks, no Board, no Mission Control, no /build prompt. **One
     named exception, Thank You Engine: its prompt opens with a single
     bridge-lite connect used only for attribution, signup-link
     resolution, and the member's own affiliate-code save, and its
     final step may name Fish Audio and Agent37 as starter offers.
     That exception is part of the scoped flow, not a leak.** The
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
(permanent bridge token, minted by the member at /bridge-code, entered
once on the secure card), the mail decision, the five unlocks, Agent37,
the Telegram agent, the Vercel Board, Mission Control + Affiliate
Manager, and first real work — every stage closed by read-back proof on
the member's own record.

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
