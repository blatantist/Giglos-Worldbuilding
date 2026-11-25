# Player Agent and Dialogue

> Sources: Giglos Wiki Source, 2026-10-29; Chat T "Agent simulation architecture", 2026-11-20; Chat U "Hand-built GOAP agents with bounded search", 2026-11-20; Chat X "Fusion politics, the hunt for Glasgo and the predictive interpreter", 2026-11-24
> Raw: [Giglos Wiki Source § Game design: progression, dialogue, player agent](../../raw/giglos/2026-10-29-giglos-wiki-source.md#Game%20design%3A%20progression%2C%20dialogue%2C%20player%20agent); [Chat C transcript](../../raw/chats/2026-10-12-chat-C.md); [Chat F transcript](../../raw/chats/2026-10-25-chat-F.md); [Chat G transcript](../../raw/chats/2026-10-27-chat-G.md); [Chat T transcript](../../raw/chats/2026-11-20-chat-T.md); [Chat U transcript](../../raw/chats/2026-11-20-chat-U.md); [Chat X transcript](../../raw/chats/2026-11-24-chat-X.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

[The player is an actor under the same GOAP conditions as NPCs](#^same-conditions), [a full GOAP agent that cannot act on its own](#^shadow), scored against what the human does. NPCs [build a model of the player](#^model), though how much of the player's blackboard they see is tension T4. Zach wants [persuasion through actual talk](#^persuasion). The LLM dialogue tier is tension T5.

Chats T, U and X: the [hidden player agent](#^hidden-agent) scopes what the player can talk about. Agents [can't see each other's state](#^no-direct-state), which bears on T4, and they [plan around player capabilities they can't replicate](#^capability). Consequence travels [through the people the player works with](#^loose-lips), which [makes social interaction the main mechanic](#^social-core). [Metagaming makes agents suspicious](#^metagame) and is [a valid way to play](#^no-fun-police); the earlier retry alert is superseded (History).

## Canon

### Player as a GOAP agent

- The player is an actor under the same GOAP conditions as NPCs, but the human does not see the blackboard; they just play. [Z] (C) ^same-conditions
- The player's blackboard is hidden only from the human. NPCs can see it, so they interact with the player as a GOAP agent and speak in a way that feels intelligent, as if they see and remember. [Z] (C)

> **Status: Disputed**
> T4: vs NPCs building a model of you from observation (below); Claude argued for scoped access to avoid omniscience. Recorded in [tensions](../meta/tensions.md), unresolved.

- NPC-to-NPC blackboard cooperation stays visible in the world, as in Boeda's multi-agent GOAP paper. [Z] (C)
  > **Status: Disputed**: vs [goap-architecture ^no-blackboard](../agents/goap-architecture.md#^no-blackboard) (V8). See [tensions T11](../meta/tensions.md).
- NPCs experience things about the player, remember what you tell them, and build a model of you (predicting your goals). They do the same about each other; this is the general mechanism for cooperation. [Z] (C) ^model

> **Status: Disputed**
> T4: vs NPCs being able to see the player's blackboard (above). Recorded in [tensions](../meta/tensions.md), unresolved.

- Plan to make the hidden layer a theory-of-mind style layer. [Z] (M1) (was (C, M1); no chat-C turn says this, re-cited 2026-10-29)
- The player agent is a full GOAP agent that cannot act on its own. Its expected goals (the general NPC goal substrate plus the quest tree made into goals) and its preferred action can be scored against what the human actually does. [Z] (C) ^shadow

### NPC dialogue output

- Each character's dialogue is informed semi-procedurally by GOAP state. Low end: a non-neural interpreter of the state and blackboard that procedurally generates dialogue. High end: an LLM fed state, character background and a few candidate ideal dialogue-tree scripts. [Z] (C)

> **Status: Disputed**
> T5: vs "no actual LLM" for the interpreter in chat F ([dialogue interpreter](../agents/dialogue-interpreter.md)). Recorded in [tensions](../meta/tensions.md), unresolved.

- Later interpreter discussion leans away from LLMs (see [dialogue interpreter](../agents/dialogue-interpreter.md)). [Z] (F)

### Persuasion as play

- Zach wants a game where you actually talk to people to convince them to join, instead of a script assigning followers, with procedural input matching procedural output. [Z] (C) ^persuasion
- Recruiting: the player explains a goal, and the agent asks for clarification, justification or sources in a back-and-forth until convinced. [Z] (G)

### Hidden player agent and inference (T0, U6–U10)

- The player maintains its own hidden agent that records player actions and memory, so player utterance can be better translated to agent speech acts; the player agent scopes what the player is able to talk about. [Z] (T) ^hidden-agent
- There will inevitably be an unintended player action that is useful, and the agent may not be able to parse it. The agent sees the player do something it cannot replicate (this also applies to parseable actions it can't understand because it lacks priors), and it can plan around the capability; "magic" is a fine way to rationalize it. [Z] (U) ^capability
- If the agent saw the player make a large jump elsewhere that it cannot, and knows about a jump of similar difficulty to a key, it can infer the player could make it and tell the player about the jump and the key. This also works within intended mechanics, e.g. a jump upgrade the agent lacks; the condition of being able to move there is inferred regardless. [Z] (U)
- The player agent holds whether the player knows about the key (disallowing meta knowledge), but just like any agent-to-agent interaction, agents cannot directly see each other's state. Each only knows what it has seen, heard or been told about the other, by others or by that agent directly, under the same source trust. [Z] (U) ^no-direct-state
  - Bears on [T4](../meta/tensions.md).
- Each agent's inference is biased by what it knows of the other agent and its opinion of that agent's trust circle (friends, lineage, organization/employer, doctrinal group, and so on), and also appearance/qualification if needed. It then communicates to further its goals, which often requires resolving those inferences. [Z] (U)

### Consequence through other people (X31–X35)

- It's all tied to player action through the people they direct and interact with: the action of related people is tied to player needs, so the player could, for example, ration themself. [Z] (X)
- Usually consequence is tied more directly to player action: you can tell one NPC one thing and another something else without worrying about repercussions. In this game you have to worry about who you work with and talk to, because their goals may not align with yours and they may act counter to your want, like someone with loose lips. [Z] (X) ^loose-lips
- It basically makes social interaction, the common hard problem in games, the main game mechanic. [Z] (X) ^social-core

### Metagaming (X46–X48)

- If a player chooses to metagame, agents get suspicious and react: one could be in awe, thinking you're a prophet, another accusing you of being a spy. [Z] (X) ^metagame
- That becomes an unintended way to play the game, but a valid one nonetheless, and Zach shouldn't fun police. [Z] (X) ^no-fun-police

## Unconfirmed

- NPCs should read a modeled view of the player except inside trust or lineage groups (no omniscience). [C] (C)
- Plan recognition by scoring actions against each goal's plan. [C] (C)
- Surprise as a signal. [C] (C)
- An "exploring" bucket to avoid over-reading noise. [C] (C)
- Keep models per NPC to avoid railroading. [C] (C)
- Show locked options with reasons. [C] (C)
- Keep memory flags coarse. [C] (C)
- NPCs voice what they believe about you plus a journal for legibility. [C] (C)
- An LLM tier may talk but never decide. [C] (C)
- Hand-author plot-critical beats. [C] (C)
- Prototype with a menu of acts first; if persuasion is not fun with buttons, typing will not fix it. [C] (C)

### From chat U (Claude)

- A black-box capability edge in the player's planning graph ("from this kind of state, the player reaches that kind of state, at roughly this cost, with this reliability"), conservative at first and widened by varied observations. [C+] (U)
  - Zach built on it (U6, U8).
- Compare an observed feat and an obstacle in shared units (a dominance check); delegation candidates are what the player can reach and the agent can't. [C] (U)
- Arbitration uses ground truth while an NPC's decision to speak uses belief, which produces believable surprises. [C] (U)
- Group membership as a prior that personal evidence overrides (partial pooling), and speaking chosen by value of information against cost. [C] (U)

### From chat X (Claude)

- Rationing is a dial between Glasgo's growth and the helpers' supply trail; helpers whose plans depend on Glasgo gain importance and run at full depth. [C] (X)
- Legibility: players need to read others' goals before trusting them, and to trace a leak back afterward. [C] (X)
- Crusader Kings' secrets and hooks are the closest prior art for knowledge as a traded resource. [C] (X)
- The agent-human boundary (interpreter, realizer, player agent) is the riskiest piece and deserves early prototyping. [C] (X)
- Agents explain a player's impossible knowledge through their own priors: a party loyalist reaches for spy, a believer in the semi-divine founder for prophecy, a recordkeeper for stolen records. [C] (X)

## Open questions

- Is the shadow agent a hidden director shaping pacing, or only an analysis tool? [OPEN] (C)
- Can the player lie, and do false claims plant false models? [OPEN] (C)
- Does trust accumulate across encounters? [OPEN] (C)

- Should reading other people be fully diegetic, or should there be some UI for what Glasgo believes about someone? [OPEN] (X)

## History

- The player agent would probably show an alert if the player uses meta knowledge, asking to retry. [X] (T, X) (was [Z?], T0; superseded by Zach, X48)
  - Replaced by: metagaming makes agents suspicious ([^metagame](#^metagame)) and is a valid way to play ([^no-fun-police](#^no-fun-police)). See [rejected-ideas row 55](../meta/rejected-ideas.md).

## See Also

- [Progression and skill points](progression-and-skill-points.md)
- [GOAP architecture](../agents/goap-architecture.md)
- [Reflection and persuasion](../agents/reflection-and-persuasion.md)
- [Dialogue interpreter](../agents/dialogue-interpreter.md)
- [Communication as action](../agents/communication-as-action.md)

- [Simulation level of detail](../agents/simulation-lod.md)
- [Premise and protagonist](premise-and-protagonist.md)
