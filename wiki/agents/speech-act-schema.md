# Speech-Act Schema

> Sources: Giglos Wiki Source, 2026-10-29; Chat T "Agent simulation architecture", 2026-11-20; Chat V "Agent communication languages and speech act theory", 2026-11-21
> Raw: [Giglos Wiki Source § Dialogue interpreter and realizer](../../raw/giglos/2026-10-29-giglos-wiki-source.md#Dialogue%20interpreter%20and%20realizer); [Giglos Wiki Source § Stub pages](../../raw/giglos/2026-10-29-giglos-wiki-source.md#Stub%20pages%20%28little%20or%20no%20material%20yet%29); [Chat T transcript](../../raw/chats/2026-11-20-chat-T.md); [Chat V transcript](../../raw/chats/2026-11-21-chat-V.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

Stub. What exists elsewhere: Claude's unconfirmed proposal of about 15 acts with typed slots ([dialogue interpreter](dialogue-interpreter.md), step 1); the stage-3 typed messages ([staged build plan](staged-build-plan.md)).

Chat T gives the information acts a shape. The core acts [request information](#^request) about preconditions, satisfiers or plans; [providing information is the other side of the same structure](#^provide), and [rarely given freely](#^rarely-free). Object metadata [lets full-depth agents encode the higher levels into language](#^metadata-depth); whether a finder can match a key without it rests on a [Z?] line.

## Canon

### Information acts (T28–T32)

- The core speech acts for requesting information let agents pass information about preconditions, satisfiers (either a goal that has information as the core precondition, or trade), or plans to satisfy preconditions. [Z] (T) ^request
- Providing information is just the other side of that same structure. [Z] (T) ^provide
- Rarely does anyone freely give information without requesting something. [Z] (T) ^rarely-free
- In the key case, giving information about its location would mean you don't need it, or want someone else to have it. [Z] (T)
- Rarely would an agent have the information about a precondition without having the goal attached to it, such as knowing about a key without knowing what it opens. [Z] (T)
- A more common case: the agent wants what's past the door, but not badly enough to plan to it, and would rather offer up the information to another agent so it opens it and the first can then enter if it wants to. [Z] (T)
- Metadata is what allows the full-depth agents that interact with the player to be realized well. For lower-depth agents the metadata is only necessary to meet conditions, but at full depth the agent uses it to properly encode the higher levels into language, as language is relatively compressed. [Z] (T) ^metadata-depth
- Important agents with fuller depth act on more implicit assumptions/epistemics: they predict the state of other agents and the world more. [Z] (T)

## Tentative

- Someone could stumble upon the key and keep that knowledge, but it is unlikely they would recognize that what someone asks for ("the key that opens that door") is "that key I saw", unless the key has other qualities/metadata, like shape/size, color, inscription. [Z?] (T) ^metadata
  - Zach: "Idk, the more it think about it" (T28).

## Unconfirmed

### From chat T (Claude)

- Arriving to an empty spot is informative: the agent learns "not here", not "doesn't exist", and replans toward asking around. [C+] (T)
  - Zach built on it (T26).
- An explanation query ("why isn't X where Y said?") is a different act from a location query: it carries the expectation and its source, so the listener knows which belief is challenged. [C] (T)
- Agents hold the descriptors they perceived (shape, size, colour, inscription, where seen), not true object IDs; descriptors passed in a request get matched, which also produces honest misidentification. Locks should expose perceivable features. [C+] (T)
  - Zach built on it (T30).
- At full depth, choosing descriptors is referring expression generation (Dale and Reiter's incremental algorithm), picking what tells the object apart for this listener; descriptors must be real world state from the start, not invented when an agent is promoted. [C+] (T)
  - Zach built on it (T32).
- Deep agents settle exchanges in fewer acts, can act on predictions without asking, and make honest errors from wrong assumptions; a deep speaker should phrase things more explicitly for a listener it expects to be slow. [C] (T)

### From chat V (Claude)

- Searle's felicity conditions map onto preconditions; Austin's locution, illocution and perlocution map onto the realizer's output, the planned act and the listener's independent response; FIPA-ACL performatives (inform, request, query-if, propose, refuse) are a starting list. [C] (V)
- Commitment-based semantics (Singh, Colombetti, Yolum), where an utterance changes the social state between agents, fit the trust slots better than mentalistic semantics. [C] (V)

## Open questions

- Exact act inventory. Stub. [OPEN] (source stub list)
- Missing: final act inventory and slots. [OPEN] (source stub list)

- Which acts does the first toy-society stage actually need? [OPEN] (V)

## See Also

- [Dialogue interpreter](dialogue-interpreter.md)
- [Staged build plan](staged-build-plan.md)
- [Communication as action](communication-as-action.md)

- [Communication as action](communication-as-action.md)
- [Simulation level of detail](simulation-lod.md)
