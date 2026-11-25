# Simulation Level of Detail

> Sources: Chat T "Agent simulation architecture", 2026-11-20; Chat U "Hand-built GOAP agents with bounded search", 2026-11-20; Chat V "Agent communication languages and speech act theory", 2026-11-21
> Raw: [Chat T transcript](../../raw/chats/2026-11-20-chat-T.md); [Chat U transcript](../../raw/chats/2026-11-20-chat-U.md); [Chat V transcript](../../raw/chats/2026-11-21-chat-V.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

How thousands of agents run at once. Off-screen agents [don't need their actions to play out](#^offscreen); they keep track of what changed so the area loads correctly. The agent [runs the same either way](#^same-agent): unloaded, it changes the structured state the world is loaded from. Planner depth [comes from importance](#^importance), meaning how much an agent's goals intersect the player's, plus [manually marked agents](#^marked). [Distance is still a parameter](#^distance): it sets [a floor for agents just out of range](#^floor), measured by [the player agent pathing to other agents](#^player-path) [within a distance limit](#^path-limit). A contested item [goes to the agent with the lower act cost at that level](#^contest), and the late agent [only learns when its travel timer ends or someone tells it](#^late-flag). Shallow agents are [tuned to match the distribution of deep agents' actions](#^match), including [agents working against the player without knowing of them](#^counter-player). Zach's first intuition, depth stepping down with distance, is tentative [Z?] and was refined by importance. The mind/executor split and most scaling machinery are Claude's [C].

## Canon

### Off-screen simulation (T0, U18)

- Agents that are off screen do not need their actions to actually play out; they just need to keep track of what changed so the agents are satisfied and so the off-screen area loads with the correct changes when the player navigates there. [Z] (T) ^offscreen
- This is the bottom layer of the GOAP hierarchy, where the agent/finite state machines, pathfinding and so on actually make changes/actions in the game engine. [Z] (T)
- The agent itself is separate and lives in its own world, planning to what it wants/needs, with layers going from high-level/abstract goals to low-level immediate goals. [Z] (T)
- The agent hierarchy can run and make/use/trade resources without running in the 3D game engine; it just reads state, using a structured readable format of the world interactions that are possible, and from that plans efficiently. [Z] (T)
- The agent still runs the same regardless; if unloaded it doesn't need to actually modify the world, it just changes the structured state that the world is loaded from. Realized speech is the same, just a different domain than engine actions. [Z] (U) ^same-agent

### Depth: importance and distance (T12–T20)

- Depth when communicating is based on agent importance: how much the agent's goals intersect the player's. If the player has interacted with an agent, it is important insofar as its plans rely on the player and vice versa. [Z] (T) ^importance
- Certain agents are manually marked as important, like the elites, and get player-like privilege, meaning agents that interact with them also get importance. [Z] (T) ^marked
- Distance/camera is still a parameter. [Z] (T) ^distance
- There is a distance-based floor, because agents just out of range should still be simulated well enough that their actions are plausible. [Z] (T) ^floor
- The player is an agent, so it can path to other agents. [Z] (T) ^player-path
- The player agent wouldn't path to every agent; it would have a distance limit, because that is unneeded computation. [Z] (T) ^path-limit
- Off-screen speech is only done at the planner depth it is provided (see [communication as action ^speech-depth](communication-as-action.md#^speech-depth)).

### Contested items and arbitration (T24–T26, U12–U16)

- When two agents plan to the same key, it depends on agent act cost at that level: the agent with a lower "distance" gets the item if there is no claim. [Z] (T) ^contest
- If the distances are similar, an agent interaction is likely; if different enough, one can leave before the other arrives. [Z] (T)
- At the far agent level they don't literally go there; the agents just barter or argue or whatever. [Z] (T)
- The key location flag isn't updated for the late agent until their travel timer ends or another agent alerts them. [Z] (T) ^late-flag
- Even at that level the key location was ascertained from somewhere, likely an agent, so the late agent has reason to believe the key exists and was supposed to be there; it has more reason to ask for its location, specifically why it isn't there, than to assume it doesn't exist or wasn't there. [Z] (T)
- Honest agents are assumed first; deceit is tackled later. [Z] (T)
- The player agent's "common ground" is checked for decision order, as in two agents pursuing the same key, where their agents decide which gets the key first and whether they end up interacting. This also applies to the player's agent. [Z] (U)
- Arbitration used this way is for off-screen interaction. An agent is arbitrated against the player only if the player leaves the scene before the agent's timer expires, so it is never fully loaded into the scene; in the other cases the agent loads in at full depth and the belief-based conversation happens. [Z] (U)
- If late, when the agent arrives (timer expires) it gains importance, because its plan to get the key is now to find the player. It probably doesn't know yet that the player took it, but gains the importance to search or converse to build the inference or gain a source that the player has it. [Z] (U)
- If the agent gets there before the player, the system loads the scene with the key gone when the player arrives. [Z] (U)
- The player leaving before the timer expires and the agent arriving late are the same case. [Z] (U)

### Matching shallow agents to deep ones (V8–V12)

- Actual plan intersection is used only for things like importance, for performance optimization. [Z] (V)
- The params and heuristics will be tuned so that shallower agent actions match the distribution of deep agent actions, because actions don't matter as much as the conditions being satisfied; the job is then making sure off-screen agents aren't too successful. [Z] (V) ^match
- The actions of agents counter to the player are the game's enemy. The game has no definite enemy type; all agents are identical, differing in priors and belief. [Z] (V)
- That is mostly covered by importance and marked agents (like party leaders), but the edge case must be protected: a shallow agent planning/acting counter to the player without explicitly intersecting the player's plans, such as an agent that doesn't know of the player. Those kinds of plans must be matched. [Z] (V) ^counter-player
- "Those kinds" is hard to define; one way to think of it is by analogy to a war game gaining territory, where the territory is belief. [Z] (V)

## Tentative

- The farther the agent is from the player, stepped, the lower the GOAP depth ("That part is just my intuition"). [Z?] (T)
  - Refined by [^importance](#^importance) and [^distance](#^distance) (T12–T14).
- Zach is not sure whether the player agent's predicted path cost to the key needs to factor into the arbitration, "but that param is there if needed". [Z?] (U)

## Unconfirmed

### From chat T (Claude)

- Mind and executor split: GOAP layers read a symbolic world model; the executor is either embodied (FSMs, pathfinding, engine) or an abstract resolver that applies an action's effects after its duration. Generating both from the same action schema keeps them from drifting apart. [C] (T)
- Event-driven, not tick-driven: a priority queue of "action completes at time T", and plans subscribe to the state keys they relied on, sleeping until a timer fires or a key changes. [C] (T)
- Materialization: the symbolic state is the source of truth and the engine scene a projection of it, with a per-region delta log over a baseline; the abstract resolver needs failure and variance models, or off-screen agents are strangely competent. [C] (T)
- Interaction without N² pairs: agents sit in abstract nodes and only co-located agents interact; trade can run partly as aggregate flows at the node level. [C] (T)
- Importance flows outward from the player and the marked agents along plan-dependency edges, weighted by how replaceable the other agent is and decaying per hop, like personalized PageRank; an edge disappears when the plan that referenced it completes. [C] (T)
- Allocate depth by importance rank within a global compute budget, not by fixed thresholds, so elite connections can't flood the budget. [C] (T)
- The distance floor is a ramp that reaches full depth at the load boundary, measured as time-to-enter, so refinement is mostly done before the agent is seen. [C+] (T)
  - Zach built on it: the player is an agent, so it can path to other agents (T18), with a distance limit (T20).
- One bounded shortest-path pass from the player agent over the node graph gives every ramp value and follows rooms and portals; a locked door costs what it costs the player to open it. [C] (T)
- The path horizon should be at least the load radius plus the fastest agent speed times refinement time, with a larger release radius than acquire radius. [C] (T)
- Allocation (distance field and importance) uses ground truth, never the player agent's beliefs, since it only drives compute. [C] (T)
- When conversation partners run at different depths, importance flowing along the conversation edge promotes the shallower one. [C] (T)
- Rough scaling estimate: of 5,000 agents, about 4,500 shallow ones replanning every 30 real seconds cost under 2% of one core, and it still fits if that figure is off by 10x. Risks are invalidation storms, beliefs about other agents (a hidden N² cost), double-spent items, loaded-room density and belief storage. Benchmark early, headless, at 1k, 5k and 20k agents. [C] (T)
- Contests settle on arrival through scheduled arrival events, which must be rescheduled when a plan changes mid-travel; gossip can overtake travel and make the late agent replan en route. [C] (T)

### From chat U (Claude)

- At timer expiry, two facts decide the mode: key gone and player gone means abstract arrival; key gone and player present means a full-depth load; key there and player present means a physical race in the engine; key there and player gone means the agent takes the key abstractly. [C+] (U)
  - Zach built on it, correcting what "engine" meant (U18).
- Three independent axes: planner depth (set by importance), effector domain (engine or state commit) and speech domain (realized or direct). The state has to represent in-progress actions (origin, destination, elapsed timer) to hand over cleanly at load. [C] (U)
- Importance for the late agent comes from ground truth, so it buys compute, not knowledge; nothing leaks. [C] (U)

### From chat V (Claude)

- Fit shallow agents per goal type to the deep agents' friction (sampled delays and failure rates, not just average success), and also match conservation of resources and how beliefs propagate. [C] (V)
- Define "those kinds" of counter-player plans by overlap between what an agent's plan writes and what the player's plan hierarchy reads, weighted by how high the dependency sits, with thresholds so not every agent counts. [C] (V)
- Belief territory as the population's distribution of beliefs along trust edges; opinion-dynamics models (bounded confidence, Deffuant, Hegselmann-Krause) and compartment models as aggregate prior art; shallow-layer conversion only when the deep agents' conditions hold. [C] (V)

## Open questions

- Is refinement cost roughly constant per agent, or does it grow with how much history the agent has accumulated at the coarse level? [OPEN] (T)
- Should importance edges also count what the player could do to an agent (a rival, a guard), not only dependency on the player? [OPEN] (T)
- Does the player agent's pathing treat other agents as moving targets, or as the nodes they were last observed at? [OPEN] (T)

## See Also

- [GOAP architecture](goap-architecture.md)
- [Communication as action](communication-as-action.md)
- [Speech-act schema](speech-act-schema.md)
- [Player agent and dialogue](../game/player-agent-and-dialogue.md)
- [Staged build plan](staged-build-plan.md)
- [Prior art](../project/prior-art.md)
