# Tensions

> Sources: Giglos Wiki Source, 2026-10-29; Chat L transcript, 2026-11-02; Chat M transcript, 2026-11-04; Chat N transcript, 2026-11-07; Chat S "Small LLMs for speech act realization", 2026-11-19; Chat U "Hand-built GOAP agents with bounded search", 2026-11-20; Chat V "Agent communication languages and speech act theory", 2026-11-21
> Raw: [Giglos Wiki Source § Tensions to flag, not resolve](../../raw/giglos/2026-10-29-giglos-wiki-source.md#Tensions%20to%20flag%2C%20not%20resolve); [Chat A transcript](../../raw/chats/2026-09-23-chat-A.md); [Chat B transcript](../../raw/chats/2026-10-05-chat-B.md); [Chat C transcript](../../raw/chats/2026-10-12-chat-C.md); [Chat D transcript](../../raw/chats/2026-10-19-chat-D.md); [Chat E transcript](../../raw/chats/2026-10-22-chat-E.md); [Chat F transcript](../../raw/chats/2026-10-25-chat-F.md); [Chat L transcript](../../raw/chats/2026-11-02-chat-L.md); [Chat M transcript](../../raw/chats/2026-11-04-chat-M.md); [Chat N transcript](../../raw/chats/2026-11-07-chat-N.md); [Chat S transcript](../../raw/chats/2026-11-19-chat-S.md); [Chat U transcript](../../raw/chats/2026-11-20-chat-U.md); [Chat V transcript](../../raw/chats/2026-11-21-chat-V.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

Registry of contradictions. Recorded, never resolved. Only Zach marks a tension resolved, and says how. Entries T1–T8 are seeded from the source's "Tensions to flag, not resolve" list; T9–T10 come from chat L. T6 was resolved in chat M, T2 in chat N. T11 comes from chat V.

## T1. Protagonist premise vs later Founder lore

- Claim A [Z] (B): "over the city's history the head of the city-state-corporation kept a chain of command by split distance" ... "producing one perfect fascist leader and one" weak half, who becomes the protagonist.
- Claim B [Z] (C): "The original founder no longer exists"; and, retagged [C] (C) on 2026-10-29 (Claude's inference, chat C turn 43): "later lore says the original founder no longer exists and the Founder is a diluted lineage tip with memory but little skill, so the protagonist is half of that diluted ruler".
- Pages: [premise-and-protagonist](../game/premise-and-protagonist.md), [government-and-founder](../society/government-and-founder.md)
- Note: the source asks that this be shown as a refinement of the original premise, not a contradiction to resolve silently.
- Related (N): the protagonist, Glasgo, was created when a political feud decided the current "founder" tip had too many counter-doctrinal ideas and too much ability, and forced them to mitose into a safe figurehead [Z] (N20); the founder got the memory and experience, Glasgo got the skill [Z] (N18); the head is "the founder" in quotes, not literally the same being [Z] (N24).
- status: unresolved

## T2. Circulation

- Claim A [Z] (A): "No veins or bloodflow, which makes them G-force resistant."
- Claim B [Z] (A): "Zach later allowed that some nutrient and oxidizer carrier must circulate"
- Related (L): chat L lays circulation out further: "pressure to circulate the diffused air" [Z] (L42), and a sealed skin region supplied by "the circulation under the surface" [Z?] (L44). Zach, 2026-11-03 ingest review: the exact biology and circulatory system still need working out.
- Related (M): "baseline holding pressure circulated through the porous body tissue, fed by pores in skin" [Z] (M0).
- Pages: [body-and-growth](../biology/body-and-growth.md), [organs](../biology/organs.md)
- status: resolved by Zach, 2026-11-07 (chat N, N0): "Tension T2 in @wiki/meta/tensions.md gets replaced by the foam channel circulatory system with pore input and mouth exhaust output". Circulation is porous tissue that air flows through in any direction, seeded by pores, with the mouth as a filtered pressure relief valve ([organs ^foam-circulation](../biology/organs.md#^foam-circulation)). Both claims stay as written; the Disputed blocks on body-and-growth are replaced by a resolution note. Claim A is marked Outdated for its no-bloodflow part (Zach, wrap-up review); G-force resistance is kept.

## T3. Memory at a split

- Claim A [X] (A): "the earliest notes said both halves get" the same memories.
- Claim B [Z] (C): "a split keeps about half the memories and loses about half the learned skill"
- Pages: [mitosis](../biology/mitosis.md), [rejected-ideas](rejected-ideas.md)
- status: unresolved

## T4. NPC access to the player's blackboard

- Claim A [Z] (C): "NPCs can see it, so they interact with the player as a GOAP agent"
- Claim B [Z] (C): "NPCs experience things about the player, remember what you tell them, and build a model of you"
- Related [C] (C): "NPCs should read a modeled view of the player except inside trust or lineage groups"
- Related [Z] (V): "agents in my model dont share a blackboard, they predict each other's, following laing's levels" (V8). See T11.
- Related [Z] (U): "just like any agent-to-agent interaction, they cannot directly see each other's state" (U10)
- Pages: [player-agent-and-dialogue](../game/player-agent-and-dialogue.md), [goap-architecture](../agents/goap-architecture.md)
- status: unresolved

## T5. LLMs in dialogue

- Claim A [Z] (C): "High end: an LLM fed state, character background and a few candidate ideal dialogue-tree scripts."
- Claim B [Z?] (F): "Wants an LLM-style subword token scheme so foreign or coined words fit as subtoken clusters, but no actual LLM."
- Related [Z?] (S): "I think a small model would work" for a speech act realizer: "a small, quantized, and/or distilled LLM" (S0). Zach, 2026-11-24 review: the realizer is still up in the air; how neural it will be is undecided.
- Related [Z?] (U): "the encoding would still probably be neural, like the idea i floated for the realizer" (U2)
- Pages: [player-agent-and-dialogue](../game/player-agent-and-dialogue.md), [dialogue-interpreter](../agents/dialogue-interpreter.md)
- status: unresolved

## T6. Humid world vs open desert

- Claim A [Z] (C): Very humid atmosphere "is accepted as implied by the ecology"
- Claim B [Z] (E): the outer ring is "then barracks, slums and markets, ending in open desert"
- Pages: [ecology-and-evolution](../world/ecology-and-evolution.md), [the-city](../society/the-city.md), [giglos-world](../world/giglos-world.md)
- status: resolved by Zach, 2026-11-04 (chat M, M2): "The open desert is outdated." The atmosphere is too dense and wet to support a desert; most land would be covered in fungi-like flora. Claim B's desert part is marked Outdated on the-city and listed as rejected-ideas row 33.

## T7. Base form

- Claim A [Z] (A): "The glaggle look is the base or resting form"
- Claim B [Z] (D): "Likely a somewhat humanoid base form that can be changed beyond."
- Source note: Zach treats the ball as the fully relaxed or collapsed state and the glaggle face as the head.
- Related (M): giglians are supposed to look smooth, "so they can have a head that looks smiley/glaggle-esque" [Z] (M15).
- Pages: [body-and-growth](../biology/body-and-growth.md)
- status: unresolved

## T8. Dialogue lock-in

- Claim A [Z] (B): "Disco Elysium-style traits that lock which dialogue options are available later", plus the mitosis skill-point economy.
- Claim B [Z] (C): "Dialogue options are gated by what you have experienced and remembered this playthrough"
- Pages: [progression-and-skill-points](../game/progression-and-skill-points.md)
- status: unresolved

## T9. Pressure: metaphor vs biology

- Claim A [Z] (D): "The pressure language is a metaphor, only loosely literal through foam-inflation growth."
- Claim B [Z] (L): "there'd need to be pressure to circulate the diffused air, which is the Joy mechanism"; and "pressure can be related to body pressure because valence is also physical vigor"
- Also rests on Claim A: rejected idea #12 ("Pressure is a metaphor; real causes need treatment").
- Pages: [joy-and-mood](../society/joy-and-mood.md), [organs](../biology/organs.md)
- status: resolved by Zach, 2026-11-03 (ingest review of chat L): pressure is now more literal within their biology, with a baseline pressure from healthy joy and the forced pressure of holding your breath. Claim A is marked Outdated on joy-and-mood.

## T10. Founding: betrayal and slaughter vs a split group

- Claim A [Z?] (C): "the founder betrayed and slaughtered them at an opportune time so they could be the sole seed of the civilization"
- Claim B [Z?] (L): "they wouldn't need to betray, the group would need to just be split from the founder so they naturally share ideals"
- Zach note (2026-11-03 ingest review): unsure of the exact history, but there was definitely manipulation/confidence involved.
- Related (N): Zach (N24): chat N's founding hierarchy does not resolve T10, which is about whether the founding party was originally composed of people other than the founder; either way the outcome is a city composed of only the founder's lineage [Z] (N24).
- Pages: [government-and-founder](../society/government-and-founder.md), [history-and-timeline](../world/history-and-timeline.md)
- status: unresolved

## T11. Shared blackboards vs predicting each other's

- Claim A [Z] (M2): "GOAP-based game AI with inter-agent blackboard sharing that enables emergent cooperative behavior."
- Claim A2 [Z] (C): "NPC-to-NPC blackboard cooperation stays visible in the world, as in Boeda's multi-agent GOAP paper."
- Claim B [Z] (V): "agents in my model dont share a blackboard, they predict each other's, following laing's levels. Actual plan intersection is used only for stuff like importance, for performance optimization" (V8)
- Pages: [goap-architecture](../agents/goap-architecture.md), [player-agent-and-dialogue](../game/player-agent-and-dialogue.md)
- Related: T4 (NPC access to the player's blackboard).
- status: unresolved

## See Also

- [Rejected ideas](rejected-ideas.md)
- [Sources](sources.md)
