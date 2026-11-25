# Communication as Action

> Sources: Giglos Wiki Source, 2026-10-29; Chat T "Agent simulation architecture", 2026-11-20
> Raw: [Giglos Wiki Source § GOAP agent architecture](../../raw/giglos/2026-10-29-giglos-wiki-source.md#GOAP%20agent%20architecture); [Chat G transcript](../../raw/chats/2026-10-27-chat-G.md); [Chat T transcript](../../raw/chats/2026-11-20-chat-T.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

[The verbal text system is mostly a renderer](#^renderer); text is rendered only near the player. [Rendering is keyed to the player's vicinity](#^vicinity) because TTS prosody carries belief signals. [Talking is just an action](#^action), with no separate conversation state.

Chat T: [speech off screen works exactly the same as on screen](#^offscreen-speech), at [the planner depth the agent is given](#^speech-depth), and [only rendered agents are realized](#^rendered-only). Speech is [a common action for gaining information](#^ask-around), as in the key-or-axe door. The earlier near/mid/far communication level of detail [C] is superseded (History).

## Canon

- The verbal text system is mostly a renderer for the expressive GOAP state. Background agents communicate without rendered text; text is rendered only for agents in range of the player. [Z] (G) ^renderer
- Rendering is keyed to the player's vicinity, not only the conversation partner, because a TTS system will take a prosody signal from the agent's beliefs and parameters so the player can infer beliefs; any extra signal added for that must also be visible to non-text agents. [Z] (G) ^vicinity
- Talking is just an action with no separate conversation state. An agent goes up to another, sends a signal to get attention, and the other, being in range, independently perceives and responds. [Z] (G) ^action

### Off-screen speech (T2–T16, T32)

- Speech off screen works exactly the same as on screen. The realizer is just for the player; the agents don't need it because they can communicate directly in speech acts. [Z] (T) ^offscreen-speech
- That is the point of the speech acts: a common action agents can use to gain information. An agent that wants into a room for whatever it holds goes to the door and reads the preconditions, key or axe; it knows how to make an axe, but that takes more steps, and it doesn't know where the key is. With speech, instead of blindly searching, it can ask around for someone who has one or knows where it is. [Z] (T) ^ask-around
- Off-screen speech is only done at the planner depth that it is provided. [Z] (T) ^speech-depth
- Only rendered agents are realized, never coarser acts. [Z] (T) ^rendered-only
- Hearing a conversation in another room would be done in-engine if needed, by preloading rooms, which you'd probably want to do anyway for the game visuals. [Z] (T)
- Important agents use fuller depth too, though they still aren't realized unless interacting with the player; the player eavesdropping on an inter-agent conversation counts as interacting. [Z] (T)

## Unconfirmed

- Communication level of detail (near: full text; mid: acts without realizer; far: batched exchanges). [C] (G)
  > **Status: Outdated (2026-11-24)**: superseded by Zach in chat T (T2, T10, T16); see History.
- Rendering is a pure function and a seed-replay test checks rendering on and off give identical state. [C] (G)
- A small paralinguistic vector on every act (confidence, certainty, valence, arousal, stance, focus) computed for all agents. [C] (G)
- Leakage of true state with masking as a costly action. [C] (G)
- Noisy, range-limited perception. [C] (G)
- Addressee inferred with a "was that for me" confidence. [C] (G)
- Recent-dialogue context kept in each agent's own beliefs. [C] (G)
- Turn-taking from action durations. [C] (G)
- Guarding against courtesy loops. [C] (G)

### From chat T (Claude)

- A speech act's duration must come from the act's content, not the rendered text, so an exchange runs at the same pace on and off screen. [C] (T)
- Perception (who hears what) becomes the real fidelity knob; limiting concurrent conversations per agent caps the cost. [C] (T)
- Knowledge is part of the planner state, so "know(key location)" becomes a subgoal that searching, recalling or asking can satisfy. Asking has uncertain cost and outcome, choosing whom to ask is a prediction problem, and asking leaks intent. [C] (T)
- Referral chains ("I don't know, ask X") emerge from the same act applied recursively; blackboard sharing is the degenerate case of speech with perfect trust and zero cost. [C] (T)
- Tells (vocabulary slips, paralinguistic leakage) only exist at depth, so exposing doctrine by a slip is only possible near the player. [C] (T)

## Open questions

- Is masking in the first version, or is leakage involuntary at first? [OPEN] (G)
- Addressee as an explicit act slot, or inferred from gaze and position? [OPEN] (G)
- Retroactive overhearing of recent act logs, or forward-only rendering? [OPEN] (G)

- How should an asker treat "I don't know" differently from "it isn't here"? [OPEN] (T)

## History

- Communication level of detail (near: full text; mid: acts without realizer; far: batched exchanges). [X] (G, T) (was [C]; superseded by Zach, chat T)
  - Replaced by: off-screen speech works exactly the same as on screen ([^offscreen-speech](#^offscreen-speech)), at the planner depth provided ([^speech-depth](#^speech-depth)); only rendered agents are realized ([^rendered-only](#^rendered-only)). See [rejected-ideas row 53](../meta/rejected-ideas.md).
- An unimportant bystander within earshot speaks coarse acts that the realizer renders as generic ambient chatter (Claude, T15). [X] (T)
  - Replaced by: only rendered agents are realized, never coarser acts (T16). See [rejected-ideas row 54](../meta/rejected-ideas.md).

## See Also

- [GOAP architecture](goap-architecture.md)
- [Dialogue interpreter](dialogue-interpreter.md)
- [Reflection and persuasion](reflection-and-persuasion.md)
- [Player agent and dialogue](../game/player-agent-and-dialogue.md)

- [Simulation level of detail](simulation-lod.md)
- [Speech-act schema](speech-act-schema.md)
