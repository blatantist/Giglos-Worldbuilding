# Dialogue Interpreter and Realizer

> Sources: Giglos Wiki Source, 2026-10-29; Chat H "Wiki planning and agent design follow-up", 2026-10-29; Chat S "Small LLMs for speech act realization", 2026-11-19; Chat U "Hand-built GOAP agents with bounded search", 2026-11-20; Chat X "Fusion politics, the hunt for Glasgo and the predictive interpreter", 2026-11-24
> Raw: [Giglos Wiki Source § Dialogue interpreter and realizer](../../raw/giglos/2026-10-29-giglos-wiki-source.md#Dialogue%20interpreter%20and%20realizer); [Chat C transcript](../../raw/chats/2026-10-12-chat-C.md); [Chat F transcript](../../raw/chats/2026-10-25-chat-F.md); [Chat G transcript](../../raw/chats/2026-10-27-chat-G.md); [Chat H transcript](../../raw/chats/2026-10-29-chat-H.md); [Chat S transcript](../../raw/chats/2026-11-19-chat-S.md); [Chat U transcript](../../raw/chats/2026-11-20-chat-U.md); [Chat X transcript](../../raw/chats/2026-11-24-chat-X.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

The interpreter turns player text into GOAP-compatible speech acts; the realizer turns acts back into text. Zach's direction here is tentative [Z?]: symbolic speech acts with a subword token scheme and no LLM (see T5). [The game is English only](#^english). From chat H: [dialogue planning is hierarchical](#^hier-dialogue) so the realizer is close to a direct translation, and [vocabulary is the realizer's job](#^vocab) while doctrine lives in the plans above it.

Chats S, U and X: Zach sees the realizer as [a neural filter rather than generative AI](#^filter); a small LLM realizer is tentative [Z?] and bears on T5. [The player agent interprets the player's utterance and does the communicating](#^player-agent-speaks), using its predictions as [a few-shot prior on a general text-to-act transfer function](#^few-shot-prior), and the decoded acts are [checked for where the player's information came from](#^source-check), not naively.

## Canon

- Wondering whether players could convince people with real text input, via a manual text interpreter (worried it could be clunky or restrictive) or a neural interpreter that turns text into GOAP-compatible communication. [Z] (C)
- The game is English only; Giglian is never an NLP target. [Z] (F) ^english

### Hierarchical dialogue planning (chat H)

- Dialogue planning is hierarchical, like everything else including memory. The agent plans higher-level, nuanced, more syntactic dialogue state, so the realizer is close to a direct translation. [Z] (H) ^hier-dialogue
- Actual vocabulary is handled by the realizer. Doctrine and the like are inherent to the plans in the layers above, and are reflected in wording through the agent's communicative system. [Z] (H) ^vocab
- Example: an agent can speak directly about a doctrinal subject to someone who shares the belief, or speak about doctrine through a lens that doesn't raise suspicion in a non-follower. The choice comes from the agent's prediction of what the other agent is planning, and from the goal of the conversation (keeping the upper hand, not getting caught, or whatever it is). [Z] (H)

### Realizer and encoder (S2, U2–U4)

- The realizer falls under neural filter territory more than generative AI, although the line is murky. [Z] (S) ^filter
  - Zach, 2026-11-24 review: how neural the realizer will be is still undecided (see [^small-llm](#^small-llm)).
- The realizer is just one type of encoder, to natural language; the reverse is needed too. [Z] (U)
- The player (or more generally the human user) has their own agent to better facilitate agent-human interaction, so agents can infer the human state in the form of agent state. [Z] (U)
- In the general case a principal agent can't always run in the background mirroring the human. In the game it works because the player exists in a digital world, so player state is known, and human intent is bounded by the actions possible in the game world, which are the same actions covered by agent state. [Z] (U)
- Player actions that break the mold of what the developer intended may not be parseable by agents, but everything agents care about, and everything the player needs to complete the game as intended, is covered. [Z] (U)

### Predictive interpretation (X37–X42)

- The player agent interprets the player's utterance, and then the player agent does the communication to the other agent. [Z] (X) ^player-agent-speaks
- Because the player agent knows what the player knows in the game, it can try to predict what the player will ask as speech acts; the interpreter uses the predictions (multiple possibilities of what the player is likely to do) and the text input to infer the speech acts. [Z] (X)
- The interpreter does not just choose the best-fit prediction, which would break when the player acts unpredictably. The predictions act as a few-shot prior for the output: without that prior it has a general implicit transfer function from text to speech acts, and the prior reins it in. [Z] (X) ^few-shot-prior
- The decoded acts are compared through the player agent to see if the player is trying to say what they shouldn't know. This can't be a naive check, because the player can infer things that are true, so it is more about checking where the player's source for that information came from. [Z] (X) ^source-check

## Tentative

- The interpreter turns player text into GOAP-compatible speech acts and the realizer turns acts back into text; Zach's direction is tentative ("throwing shit at the wall") but leans toward symbolic speech acts with a subword token scheme and no LLM. [Z?] (F)
- Likes speech acts as planning operators with structured state and an abstract syntax, plus ideas from Cicero. [Z?] (F)
- Wants an LLM-style subword token scheme so foreign or coined words fit as subtoken clusters, but no actual LLM. [Z?] (F)

> **Status: Disputed**
> T5: vs the high-end LLM dialogue tier in chat C ([player agent and dialogue](../game/player-agent-and-dialogue.md)). Recorded in [tensions](../meta/tensions.md), unresolved.

- Interested in a hierarchical interpreter that goes from raw text to implicit meaning in a way one pass cannot. [Z?] (F)

- For a speech act realizer, a small, quantized and/or distilled LLM could take the speech acts, already organized with a grammar/syntax compatible with English, and choose the words; it doesn't need long context, only the local slice and the current speech acts. [Z?] (S) ^small-llm
  - Zach: "I think a small model would work". Bears on [T5](../meta/tensions.md).
  - Zach, 2026-11-24 (chat X ingest review): the whole idea of the realizer is still up in the air; how neural it will be is undecided, to discuss next session.
- The encoding (language to agent) would still probably be neural, like the realizer idea. [Z?] (U)
  - Bears on [T5](../meta/tensions.md).

## Unconfirmed

### Claude's proposed design

1. Define the act schema first: about 15 acts (inform, ask, request, promise, threaten, appeal, and similar) with typed slots (agent, belief, goal, item), restricted to in-scope entities. [C] (F)
2. Robust input: fastText-style character n-grams for typos and coined names, plus an entity linker matching spans against in-scope names and aliases. [C] (F)
3. Hierarchical layers: surface tokens and entities, then literal content (slot frame), then literal act, then intended act. The last step uses the NPC's plan recognition, the same module as threat labeling, which mirrors predictive coding (literal parses up, goal expectations down). Return ranked candidates; ask for clarification when confidence is low. [C] (F, G)
4. Test whether layers 1 to 3 in one classifier handle most input before building the top-down layer. [C] (F)
5. Realization from templates or a Grammatical Framework-style grammar so parse and generate share one abstract syntax; round-trip tests (realize, parse, compare). [C] (F)
6. The abstract syntax can be Giglian-native semantics, with English as one concrete syntax and other languages added later for localization; each doctrine camp's word for a split is a different linearization chosen by the speaker's beliefs. [C] (F)
7. A realizer request is (act, slots, paralinguistic vector); text hedges come from the same confidence value as TTS prosody so they never disagree. [C] (G)
8. From Talk of the Town's grammar: act metadata on grammar symbols, middle-out expansion from mid-level symbols, preconditions gated on speaker state, runtime variables that read beliefs, story sampling as the dev loop. Do not adopt its obligation-based dialogue manager. [C] (G)
9. The model, if any, translates and never decides; NPC paraphrase ("so you're promising me food?") lets players correct misparses. [C] (C)

### From chat H

- The realizer's input is content plus framing plus the paralinguistic vector. The planner chooses framing; the realizer only picks words that honor it. [C] (H)
- A speaker's default vocabulary is their own doctrine's, so holding a neutral lens costs effort. Tired, angry or careless agents slip, which makes vocabulary a tell. [C] (H)

### From chat S (Claude)

- Dialogue-act-to-text generation is an established subfield (SC-LSTM, SC-GPT, E2E NLG, Schema-Guided Dialogue with T5 rewriting templated act linearizations), and Elder et al. (2019) split symbolic planning from neural realization to cut hallucination. [C] (S)
- The hard part is semantic fidelity, not fluency: verify after generation by parsing the output back to acts and falling back to the template, and constrain decoding with grammar-masked logits so the model chooses words, never structure. [C] (S)
- A filter's output is nearly a function of the input's content and only chooses form; round trip and underdetermination measure where a model sits between filter and generator. [C] (S)
- Blend template and model output per clause, with a fidelity score as the mask. [C] (S)
- Realization granularity: per act, per utterance, or a sliding window with a committed prefix; side inputs such as speaker register and listener knowledge. [C] (S)

### From chat U (Claude)

- "Principal" is the general term for the party an agent acts on behalf of. [C] (U)
- Encoding is inverse planning and underdetermined, so the encoder should output ranked candidate acts with an explicit "unknown" outcome that triggers clarification. [C] (U)
- Free training data: sample agent states, realize them into text, and train the encoder to recover them, with round-trip consistency as a test and paraphrase augmentation for real human text. [C] (U)
- What the player does is stronger evidence of their state than what they say. [C] (U)

### From chat X (Claude)

- Noisy-channel framing: a prior from the player agent's knowledge and open goals, a likelihood from the text. [C] (X)
- Conditioned models over-copy their examples (Zhao et al. 2021, "Calibrate Before Use"), so train with prediction sets that are wrong or missing the true act, making predictions evidence rather than answers. [C] (X)
- The realizer can generate the interpreter's training data from the act grammar, with human paraphrases added later. [C] (X)
- Asserted acts carry an evidential (seen, told, inferred, guessed), tying the source check to the conlang's provenance markers; an exposure check on referents catches blatant cases cheaply, and inference gets the benefit of the doubt. [C] (X)
- Plausible but unsupported content is downgraded to a guess, and listeners react in-world ("How do you know that?"). [C+] (X)
  - Zach: "that is actually fun, agents reacting to the player for knowing too much" (X44).

## Open questions

- Shared grammar for parsing and generation, or templates out with a learned input? [OPEN] (F)
- How much indirect speech do players produce vs direct asks? [OPEN] (F)
- Is the high-end LLM realizer from chat C still on the table given the no-LLM interpreter preference? [OPEN] (C, F)
- Is the lexicon global, or per agent (learned, inherited unevenly at splits)? [OPEN] (H)
- Exact act inventory: see [speech-act schema](speech-act-schema.md).

- Should the player see the interpreted act before it is sent? [OPEN] (X)
- Realization granularity: per act, per utterance, or a sliding window? [OPEN] (S)

## History

- Jev was once floated as the speech-act picker; the later decision to run choices on GOAP confidence values instead makes its role here doubtful. [X] (C, G) Replaced by: confidence-weighted GOAP action costs.
- Giggle intensity as the game's native NLP output [X] (F). Replaced by: the game is English; Giglian is worldbuilding only.

- The interpreter chooses the best-fitting predicted act from the candidates (Claude, X39). [X] (X)
  - Replaced by: predictions as a few-shot prior on a general transfer function ([^few-shot-prior](#^few-shot-prior); Zach, X40). See [rejected-ideas row 57](../meta/rejected-ideas.md).
- A hard alert for referents the player agent was never exposed to (Claude, X43, X47). [X] (X)
  - Replaced by: metagaming handled through in-world reactions, a valid way to play ([player agent ^no-fun-police](../game/player-agent-and-dialogue.md#^no-fun-police); Zach, X48). See [rejected-ideas row 56](../meta/rejected-ideas.md).

## See Also

- [Speech-act schema](speech-act-schema.md)
- [Communication as action](communication-as-action.md)
- [Player agent and dialogue](../game/player-agent-and-dialogue.md)
- [Jev](jev.md)
- [Conlang](../language/conlang.md)
- [Identity doctrines](../society/identity-doctrines.md)
- [Prior art](../project/prior-art.md)

- [Simulation level of detail](simulation-lod.md)
- [Conlang](../language/conlang.md)
