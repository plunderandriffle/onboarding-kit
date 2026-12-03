---
name: sitdown-muse-callin
description: "Produce a Sitdown + Muse Call-In — the Space-demo sitdown format proven 2026-12-03: Joe hosts at the night-show desk watching a clip (or a Space demo) on the TV beside him, responds in performed segments, then Muse CALLS IN on a beveled phone and joins the conversation, and a guest character (default College Kid) closes. THE format for Space demos and explainers: any demo footage plays ON THE TV SCREEN, never on the phone — the phone is Muse's call-in face only. Fixed beat grammar, character locks, the clean single-encode audio chain, QA gates, temp-page delivery. Use when asked to make a sitdown with Muse calling in, a Space demo video, a Joe-watches-a-demo piece, or to demo/showcase a Space on video."
when_to_use: sitdown with muse calling, muse call-in, space demo video, demo on the tv, joe watches a demo, showcase a space on video, sitdown-muse-callin
---

# Sitdown + Muse Call-In — the Space-demo sitdown (format locked 2026-12-03, Dave's order)

**First production (the proof + worked example):** `~/workspace/video-engine/projects/sitdown-manners-thankyou-2026-12-03/` — SCRIPT.md (locked script + cut plan), QA-NOTES.md (every gate, incl. the two flagged defects), `final-v2.mp4` (86.99s, the audio-clean rebuild). Read it before your first run.

**Companion specs (they win on any conflict):** Sitdown composite recipe + Shot A bank = `~/workspace/video-engine/projects/joe-sitdown-proof/BUILD-NOTES.md`; performed-segment rules = `~/workspace/video-engine/PRODUCTION-ENGINE.md` (Studio 30 / Sitdown v7 base, Gate L, Story Gate, prompt lint); character locks = `~/workspace/video-engine/characters/joe.md` + `joe-sheet/CHARACTER-SHEET.md`, `super-muse.md`, and the guest's card.

## What this format is for

**Space demos and explainers (Dave, 2026-12-03: "use it for Spaces").** When a Space needs a demo video, this is the format: Joe hosts, the demo plays on his TV, Joe reacts, Muse calls in to join, a guest closes. It also works for ordinary clip sitdowns where Dave wants Muse in the piece.

## The two screens — never swap them

- **THE TV (beside Joe) is the demo/clip surface.** The guest clip — or, for a Space demo, the REAL capture of the Space running (screen recording / live run capture supplied per job as the demo source) — is composited into the TV's green screen with the BUILD-NOTES recipe (perspective warp into the measured quad, alphamerge mask, guest/demo audio is the track on those beats).
- **THE PHONE is Muse's face only.** Muse calls in ON a beveled phone (house beveled-phone form: tapered metal frame, side buttons, Dynamic Island, screen glare) propped on Joe's desk. The phone never carries a demo, a UI, or a Space screen. (This supersedes the Super Muse card's green-screen-phone demo route FOR THIS FORMAT: in a call-in piece, demos go on the TV.)
- **No real demo source → no demo beat.** Nobody generates a fake UI or a lookalike Space screen for the TV. Without a capture, the piece runs talk-only (clip sitdown grammar) or waits for the capture.

## Fixed beat grammar (9:16, hard cuts only)

1. **Shot A — clip/demo chunk 1 in the TV (~15s).** Joe watches NEUTRAL: calm profile, mouth closed, faint smile max, hands flat. Banked take only (original proof take `shot-a-raw.mp4`, or the rotation bank per BUILD-NOTES — never waiting-02, never exaggerated faces). Guest/demo audio is the track; Shot A is muted.
2. **JOE S1 — the reaction (~10s, performed).** Shortest strong lines only, no full restatement of the clip. Frontal lock, already speaking, native performed voice.
3. **Shot A — clip/demo chunk 2 in the TV (~15–21s)** when the source earns a second chunk (ping-pong the clean half of the watching take per the recipe). Skip if the piece is tighter without it.
4. **JOE S2 — the turn (~10s, performed).** The piece's specific beat (a translation, a story, the objection-and-turn — rotates per the Joe writer card; never the same opener twice running).
5. **JOE S3 — the Factory setup (~10s, performed).** Joe tees up the call: the offer of the piece in one line, ending on the call arriving ("…and that's Muse, calling in now."). Product/verdict is EARNED here, never in the open (Story Gate).
6. **MUSE CALLS IN (~10s, performed).** Muse (character block verbatim from `characters/super-muse.md`, fresh from `super-muse-reference.webp` — never snapshot-chained) appears on the beveled phone screen in Joe's studio world and JOINS the conversation: he answers Joe, adds the one thing only Muse can add (for a Space demo: what the demo on the TV just did for the owner), and carries his standing rule in character — **"Nothing goes out without your yes"** or its beat-equivalent. Known drift family (flag, don't hide): the model pulls in the Super form (cape + chest panel) from the reference sheet and may add nose/brows or draw call-UI text on the phone screen; word-exactness + the phone's beveled form are the pass bar, form drift is Dave's call.
7. **GUEST CLOSE (~10s, performed).** Default guest: the College Kid at THE DORM DESK (block verbatim from `characters/college-kid.md`, fresh from his reference still). His shape: recognition → the plain-language translation of the piece → the payoff line, for real. Another cast member may take this slot when Dave casts them (their card's montage/sitdown rules ride along). The guest's line is where the piece's Chekhov payoff lands.
8. **END CARD (post only, 1.5s).** One short line burned in over the guest's settled final frame or a plain card. Never rendered by a generation model.

Total: ~75–90s with two clip chunks, ~60s with one. Generation budget: **5 performed generations** (Joe ×3, Muse, guest) + the lane's one silent retry each; Shot A is banked, never generated.

## Locks that ride every run

- **Joe:** verbatim character block + FIXED PRODUCTION SPEC word-for-word from the character sheet; every take starts FRESH from the master still (`~/workspace/spokesman/retro-pitchman-reference.webp`) — snapshot-chaining banned; frontal lock, already-speaking start, head-sync ≤150ms, settled close (mouth closed, still) — **Gate L: any laughter at/after the final scripted word, Joe's or canned, is a FAIL and a re-roll.**
- **Muse:** verbatim block (plain form unless the script spins him super), fresh from the series sheet every take.
- **Guest:** verbatim block, fresh from their reference still, their set lock (Kid = Dorm Desk).
- **Prompt lint** every prompt before spend (`video-engine/scripts/prompt-lint.mjs`); locked verbatim material is exempt-by-record — note it in QA, don't edit the locks.
- **Claims honesty:** no invented results, metrics, or testimonials for the Space being demoed; the demo on the TV is the proof, the lines are the take. Muse never promises a hosted capability in a lane that doesn't have it.

## THE AUDIO CHAIN — clean single-encode (mandatory; the v1 glitch lesson, 2026-12-03)

The first production's v1 sounded glitchy throughout: its audio had been **lossy-encoded four times** (opus→AAC→AAC→AAC→AAC) through the chunk/normalize/join/loudnorm steps, and its loudnorm dragged the Muse and guest segments ~5 dB under Joe. Dave's ear caught what the meters passed. The v2 rebuild is the format's audio spec:

1. Build the track from the **earliest source of every piece**: guest/demo audio decoded straight from the original download/capture; each performed take from its raw generation file. **Decode once, to 48kHz WAV.**
2. Per segment, in WAV: highpass 60Hz → gentle denoise (`afftdn`) → **level-match** (measure RMS, gain to a common target, peak-safe; segments must land within ~2.5 dB of each other) → **25ms fades at both edges** so no join can click.
3. Concatenate the WAVs. **One** loudnorm — two-pass LINEAR with measured values (never single-pass dynamic; it pumps breaths/room tone up ~40 dB).
4. **One** AAC encode, 192k, at the final mux. No other lossy step exists anywhere in the chain.
5. Audio gate on the exact delivered file: stream present, mean > −24 dB, per-section RMS table in the QA notes.

## QA gates (all recorded in the project's QA-NOTES.md)

Probe (aspect = brief, audio present) · frame reads against the brief · **TV quad check** at 0.5/mid/end of each Shot A (demo fills the screen, 0 green visible, Joe neutral, hands flat) · **Joe contact sheet** (mid-take frame per Joe segment + master still: same man / framing / wardrobe / grade / set) · **ASR word-exact** per performed segment (foreign-language lines checked by structure + English words; a segment that drops scripted words is REPORTED, and ships only as the closer take with the miss named — never silently) · **Gate L** tail check per take · **cutaway check** per take (0 internal cuts) · audio gate + section-RMS table (above).

## Delivery

Temp page via here.now (index.html + MP4, plays inline, state the ~24h expiry) — never a bare chat attachment, never another host. Banked MP4 + SCRIPT.md + QA-NOTES.md stay in `~/workspace/video-engine/projects/<slug>/`. **Nothing posts anywhere without Dave's approval for that specific piece.**
