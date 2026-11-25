# GOAP Agent Architecture

> Sources: Giglos Wiki Source, 2026-10-29; Chat H "Wiki planning and agent design follow-up", 2026-10-29; Chat R transcript, 2026-11-15; Chat U "Hand-built GOAP agents with bounded search", 2026-11-20; Chat V "Agent communication languages and speech act theory", 2026-11-21
> Raw: [Giglos Wiki Source § GOAP agent architecture](../../raw/giglos/2026-10-29-giglos-wiki-source.md#GOAP%20agent%20architecture); [Chat G transcript](../../raw/chats/2026-10-27-chat-G.md); [Chat H transcript](../../raw/chats/2026-10-29-chat-H.md); [Chat I transcript](../../raw/chats/2026-10-07-chat-I.md); [Chat R transcript](../../raw/chats/2026-11-15-chat-R.md); [Chat U transcript](../../raw/chats/2026-11-20-chat-U.md); [Chat V transcript](../../raw/chats/2026-11-21-chat-V.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

The core bet ([C+], Claude's framing that Zach built on): [every agent runs the same GOAP code over its own state](#^core-bet), speech acts are ordinary planner actions, and text is only a renderer. [All agents share one architecture](#^identical); [status derives from several sources](#^status), weighed by [each observer's stake](#^stake). [Beliefs come from observation or trusted sources](#^beliefs), and memory is [sparse gist](#^gist) that is [hierarchical and consolidates upward](#^hier-memory) (chat H). Whether memory and the forward model are one store is open.

Chat R: Laing's levels of interpersonal perception could be [each agent's beliefs about other agents](#^laing-goap) ([C+]); Zach's own model is on [moral philosophy](../project/moral-philosophy.md#^three-views).

Chats U and V: [agents don't share a blackboard; they predict each other's](#^no-blackboard), which conflicts with the earlier blackboard-sharing lines (T11, unresolved). Search is [bounded and escalates to asking](#^bounded-search). Whether hand-built agents could beat learned ones at real-world tasks is a tentative [Z?] question.

## Canon

- The core bet: every agent runs the same GOAP code over its own state, speech acts are ordinary planner actions, and text or audio is only a renderer that never feeds back into the simulation. [C+] (G, M2) (was [Z], retagged 2026-10-29 after transcript check) ^core-bet

### Foundations

- GOAP-based game AI with inter-agent blackboard sharing that enables emergent cooperative behavior. LGOAP adds long-horizon plan influence. [Z] (M2)
  > **Status: Disputed**: vs [^no-blackboard](#^no-blackboard) (V8). See [tensions T11](../meta/tensions.md).
- Framed as a handwritten symbolic approximation of abstract goal-directed reasoning: emergent but interpretable. [Z] (M2)
- Was on hiatus; active again as of late October 2026. [Z] (M2)
- Decided against using Jev (his separate decision model over up to 255 labeled options) as a chooser inside GOAP; instead, everything runs on confidence values inside the GOAP system. [Z] (G)

### Identical agents and status

- Every agent is the same architecture; they differ only in skills, experience, status and so on. A general worldview-affirming goal applies to everyone. [Z] (G) ^identical
- Status derives from several sources: inherited position in the hierarchy (lineage), the beliefs and power of the agent's social circle, and recognition earned from respect-granting actions experienced by others. [Z] (G) ^status
- Position, power and consensus are mostly what elites like to think about to consider themselves high status (snobbery). How an observer weighs another's status depends on their own stake in the doctrine and their place in the hierarchy: aspirants (for example outer-middle workers in the inner ring trying to get in) take position, power and consensus for granted; low-stake agents rely on more nuanced recognition. [Z] (G) ^stake
- Stake comes from the agent's own goals; an aspirant's goals align with entering the inner ring because they believe it improves their core survival goals. [Z] (G)

Cross-link (rejected-ideas row 24, refined): the stake-weighting claim above and the [C+] [aspirant split](../society/resistance.md) refine the [Z] ["Middle-ringers are typically easier" claim](reflection-and-persuasion.md). All three stand.

### Beliefs and memory

- Everything an agent believes comes from real observation or a trusted source; that is how their "brain" works. [Z] (G) ^beliefs
- Memory is not an exact event log. It is sparse, storing what higher-order goal abstraction noticed (which goals were satisfied, what information toward goals was gained), so agents know notable things happened but not the detailed steps; gaps are filled by prediction and confabulation from priors. [Z] (G) ^gist
- Memory is hierarchical. The lower layers (action, procedural memory of what happened) hold immediate, precise memory. Over time memory propagates up and consolidates, so the precise detail fades into the higher, more abstract levels' interpretation, at whatever goal level and timescale. [Z] (H) (refines the sparse-gist claim above) ^hier-memory

### Interpersonal perception (R15–R17)

- Laing's levels could slot straight into the GOAP NPC design, as each agent's beliefs about other agents. [C+] (R) ^laing-goap
  - Claude (R15); Zach (R16): "oh thats so true". Zach's three views: [moral philosophy ^three-views](../project/moral-philosophy.md#^three-views).

### No shared blackboard (V4–V8)

- Agents don't share a blackboard; they predict each other's, following Laing's levels. [Z] (V) ^no-blackboard
  > **Status: Disputed**: vs blackboard sharing in [Foundations](#foundations) (M2) and [player agent](../game/player-agent-and-dialogue.md) (C). See [tensions T11](../meta/tensions.md).
- Social acts that change agent state call for complex agent state, and GOAP is an existing, well-known method to give agents complex state. [Z] (V)

### Search and hallucination (U0)

- GOAP-like agents infer positions from a direct chain of evidence, so hallucination is impossible; the closest thing is an intentional search state, the analog of blindly searching for the key. [Z] (U)
- Searching is the best choice only if the search is bounded, like knowing the key is in a certain area, building or room. Larger areas are permitted with patience: search the obvious spots where a cache might be, then the stores around the plaza, then ask if they have it or know the whereabouts. For many, asking someone who probably knows is the first choice. [Z] (U) ^bounded-search

## Tentative

- Hand-built agents could excel at agentic tasks more than natural language or code generation while still interacting with humans through the realizer and encoder: the final act (moving a robot arm to pick up a ball) broken into steps that result in exactly computed motor control, rather than motor control inferred directly by a trained network. [Z?] (U)
  - Posed as a question (U0).
- Patience implies a timer, but Zach doesn't think that is necessary much, "tho maybe useful for shallow agents with less inference capacity". [Z?] (U)

## Unconfirmed

### Identical agents and status

- The "swap test" (exchange two agents' state and behavior should swap). [C] (G)
- Persistence and openness derived, not dialed. [C] (G)
- Generate populations from simulated histories. [C] (G)
- Status as a per-observer readout of four sources. [C] (G)
- Legitimacy as a protected doctrine node. [C] (G)
- Decay on recognition to avoid rich-get-richer loops. [C] (G)
- Level of detail for pairwise beliefs. [C] (G)
- Exposure changes stake only through evidence. [C] (G)
- Disillusioned aspirants as prime recruits. [C] (G)
- New insiders becoming most zealous. [C] (G)

### Beliefs and memory

- A belief record of content, source (observed, told by, inferred), timestamp and hop count. [C] (G) (Split 2026-10-29: the probability and precision fields moved to History.)
- Testimony degrades per hop. [C] (G)
- Trust as a belief enabling retroactive discounting. [C] (G)
- Episodes gated by prediction error or goal relevance. [C] (G)
- Reconstruction as a planner query tagged inferred. [C] (G)
- Retelling drift and storing each telling. [C] (G)
- Source tags fading faster than content as a doctrine mechanism. [C] (G)
- Consolidation of repeated episodes into general beliefs. [C] (G)
- Where memory consolidates into higher levels, each level's memory may double as that level's prior for prediction, making memory and forward model one hierarchy. [C] (H) Bears on the [one-store-or-two question](#^one-store); not resolved.

### Interpersonal perception (from chat R, Claude)

- Each agent holds its view of itself once, and per known agent: its view of them, its view of their view of it, and its view of their view of themselves. [C] (R)
- A per-relationship trust weight (how much the agent values that person's trust); planned actions are costed by predicted damage to "their view of me", scaled by that weight, so betrayal is expensive inside the trust circle and cheap outside it with no "don't steal" rule; out-group theft can be licensed by a group belief. [C] (R)
- The worldview-affirming goal could include self-verification, keeping "their view of me" matched to "my view of me", so there is one goal rather than a separate moral system. [C] (R)
- Contempt asserts a view of the listener that contradicts their self-view, a mechanism for the [Z] [content-and-delivery reaction](reflection-and-persuasion.md#^reaction); respectful disagreement attacks the claim and leaves the self-view intact. [C] (R)
- For inner-ring agents doctrine is part of their view of themselves, so attacking doctrine attacks the self: a mechanical reason the stealth path is needed. [C] (R)
- Full Laing depth only for the close circle, only "my view of you" for acquaintances (level of detail). [C] (R)
- Bears on the open player questions: trust accumulating could be the trust weight plus a record of how well views have matched; a lie deliberately plants a false "their view of me", which costs the liar unless the relationship isn't valued. [C] (R)
- After a split, the doctrine camp decides whether relationship data transfers to a daughter as "mine" or "theirs". [C] (R)

### From chat U (Claude)

- Hallucination moves to the boundaries, perception and language encoding: unsupported claims are impossible and wrong-but-sourced claims are recoverable. [C] (U)
- Check search spots in order of probability over cost; patience falls out of comparing the cheapest remaining search with asking, replanning or abandoning. [C] (U)
- One nested belief store covers Laing's levels, with the subject a fact, an agent or the self; the default metaperspective copies the direct one and is stored only when it differs, each nested belief keeps its own provenance, and speech acts are defined by which slot they target. [C] (U)
- A debug inspector could measure how far each agent's slot 3 is from the other's actual slot 1. [C] (U)

### From chat V (Claude)

- With no shared blackboard, the fitting prior art is plan recognition as planning (Ramirez and Geffner), inverse planning (Baker, Tenenbaum), PsychSim and Thespian, the Recursive Modeling Method and I-POMDPs, and Rational Speech Act models; plan intersection is an engine-side signal that still changes behavior through depth. [C] (V)
- Classic GOAP assumes a flat world with complete knowledge; nested Laing slots make the state recursive, where epistemic planning (Bolander) is the nearest prior art. [C] (V)

## Open questions

- Is the forward model the same store as consolidated memory, or separate? (last open thread) [OPEN] (G) ^one-store
- Does the lineage prior on status decay as recognition accumulates? [OPEN] (G)
- Do agents track the original source of testimony or only the immediate teller (echo chambers)? [OPEN] (G)

- Does Giglian self-perception have a level humans lack: a daughter's "memory of your view of who I used to be", her own metaperspective or an inherited one? [OPEN] (U)

## History

- Earlier idea, now dropped: Jev picks which precondition to target each step so an agent can give up on a stuck branch. [X] (I) Replaced by: confidence-weighted GOAP action costs (rejected-ideas row 22, (G, M2)).
- Probability and precision as fields of the belief record (split from the belief-record line under Unconfirmed). [X] (G, H) (was [C], rejected 2026-10-29) See [rejected-ideas row 29](../meta/rejected-ideas.md).
- Exact event logs as memory [X] (G). Replaced by: sparse, goal-abstracted gist memory with confabulated gaps.

## See Also

- [Staged build plan](staged-build-plan.md)
- [Reflection and persuasion](reflection-and-persuasion.md)
- [Communication as action](communication-as-action.md)
- [Dialogue interpreter](dialogue-interpreter.md)
- [Jev](jev.md)
- [Player agent and dialogue](../game/player-agent-and-dialogue.md)
- [Resistance](../society/resistance.md)
- [Prior art](../project/prior-art.md)
- [Moral philosophy](../project/moral-philosophy.md)
- [Body and growth: neural network](../biology/body-and-growth.md#^no-central-brain) (the Giglian network has the same hierarchical shape)

- [Simulation level of detail](simulation-lod.md)
