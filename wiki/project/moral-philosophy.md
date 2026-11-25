# Zach's Moral Philosophy

> Sources: Chat R "Moral philosophy, interpersonal perception and the cost of splitting", 2026-11-15; Chat U "Hand-built GOAP agents with bounded search", 2026-11-20
> Raw: [Chat R transcript](../../raw/chats/2026-11-15-chat-R.md); [Chat U transcript](../../raw/chats/2026-11-20-chat-U.md)
> Updated: 2026-11-24
> Kind: draft

## Overview

Zach's position: there is [no form of good, only each person's belief of what good is, built from experience by the active-inference-type loop](#^no-form), and this [extends to bad, right and wrong, just and criminal](#^extends). Rationality is [not a search for the form](#^not-form); people reach [locally rational conclusions that fit their cognitive need](#^local). Moral judgement is [input compared to prior reasoning, not pure sentiment](#^comparison), and whatever people think they track, [they track their own belief of good](#^own-belief). A person can still be [wrong relative to their own priors](#^internal-error) ([C+]).

Human morality rests on [innate trust circles and tribes shaped by survival pressure](#^trust-circle). [Reasoning alone, without punishment, concludes against betraying someone whose trust you value](#^reasoning), not as a contract but because [you want them to keep a good image of you and you don't want to offend them](#^image). That rests on [the conception of self](#^self): people want others to see them as they see themselves, and [offense signals that our view of them doesn't match their view of themselves](#^offense). Zach's [three views per person](#^three-views) match [Laing's three levels](#^laing). How this could run in the NPC architecture is on [GOAP agent architecture](../agents/goap-architecture.md#^laing-goap) ([C+]).

Chat U extends this to [deceit](#^deceit), [judging an act bad](#^judging-bad) (the gap between the observer's slot 4 and the actor's slot 1), [stubbornness as personality](#^stubborn) and [regret](#^regret).

## Canon

### Metaethics (R0, R2)

- There is no form of good and no real "good", only the personal belief of what good is, built from experience from the active-inference-type loop, which results in memory, belief, self, etc. [Z] (R) ^no-form
- This applies not just to good but to bad, right and wrong, just and criminal, etc. [Z] (R) ^extends
- Rationality, the ability to search for true belief through reason, is not equivalent to searching for that form. [Z] (R) ^not-form
- Each person's cognitive bias leads them to a conclusion that is locally rational. There is no place for a form because no one may search for it; they search for a conclusion that fits their cognitive need. [Z] (R) ^local
- If that need is to find truth (to be a philosopher), the answer likely relies on what you deem reliable sources more than on your belief, since you know belief is unreliable. Even a reliable source is just something you believe to be true, such that it rings true in your system of belief. [Z] (R) ^sources
- Moral judgement is not purely sentiment: it comes from the input, X being compared to prior reasoning. You can remember, to whatever degree (clarity/importance of the memory), the reason you acted. [Z] (R) ^comparison
- Mackie's error theory is beside the point: people may think they are tracking an objective good, but it doesn't change the fact that they are tracking their own belief of good. [Z] (R) ^own-belief
- A person can be wrong relative to their own priors (misremembering why they acted, or judging against what their own reasoning would support if recalled clearly), though not about an external good. [C+] (R) ^internal-error
  - Claude's question (R3); Zach: "yea" (R4).

### Human morality (R4–R10)

- Regardless of your belief, innate to humans are the core social groups guided by survival pressure: your trust circle and tribe. [Z] (R) ^trust-circle
- You don't steal from your in-group because that destabilizes your trust circle, but you can steal from another group if your group believes they have the right to, for whatever reason, due to tribal conflict. [Z] (R)
- Most often this stems from separate groups forming beliefs that conflict when the tribes rarely interact. [Z] (R)
- Even without violent punishment, through reasoning, one will invariably conclude that it is a bad idea to violate the trust of someone you value the trust of. [Z] (R) ^reasoning
- Not contractual: it just follows through reasoning that if you break trust (stealing, cheating, etc.) with someone you value the trust of (you want them to maintain a good image of you), you'd conclude not to do so; and not just so they think well of you, but also so that you do not offend them. [Z] (R) ^image
- It is about our conception of self: we like to imagine other people see us the same way we see ourselves. Some may want affirmation of that, but most do so by just seeking action that doesn't break trust, offend, etc. [Z] (R) ^self
- Offense, following from wishing people share our view of us, is a sign that our view of them doesn't match their view of themselves (we misjudged how they'd react). [Z] (R) ^offense

### Interpersonal perception (R12–R14)

- Each of two people ("me" and "you") has: my view of me; my opinion of your view of me; my view of you. Each person wants your views to match mine, and vice versa. [Z] (R) ^three-views
- Laing's three levels (direct perspective, metaperspective, meta-metaperspective; *Interpersonal Perception*, Laing, Phillipson & Lee, 1966) match what Zach was trying to say. [Z] (R) ^laing
- Self-verification (Swann: people want others to see them as they see themselves) and Goffman's "face" (offense as a face threat) match the conception-of-self and offense points; Zach's addition is placing offense in prediction, as an error in one's model of the other's self-model. [C+] (R)
  - Claude (R11); Zach builds on it with "yea each of two people" (R12).

### Deceit and judgment (U28–U36)

- Deceit is just one actor that believes they have reason to break the trust of another. [Z] (U) ^deceit
- An actor wouldn't be likely to deceive a peer, because the consequence of broken trust outweighs the gain of the deception; it's not purely contractarian: the actor has the interpersonal slots it wants to maintain. [Z] (U)
- In the opposite case, deceiving an actor you don't respect, have no use for the trust of, and whose consequent action won't affect your planning graph, the spoils of deceit win out. [Z] (U)
- The goal of deception needn't be malicious: deceit to flatter, or selectively withholding information, to align the slots of someone you trust. The believed "good" of the action is relative and selective. For a white lie to a friend, the gain wins because the consequence is so low. [Z] (U)
- In more manipulative or "malicious" deceit, the gain wins because it is higher than the consequence, either because the agent doesn't know of the consequence or believes it deserved. A shoplifter thinks of the necessity of the action to sustain themself, not the shop owner's harm; a thief or spy may think of the harm but justify it by a right to the gain. [Z] (U)
- No agent believes they are bad; the closest is that others may perceive them as bad. [Z] (U)
- Judging: when someone acts, you use slot 2 to give an opinion of the actor and slot 4 to infer from 2 why they acted that way. You think it bad because your inference of what they did and why conflicts with what you would have done given those preconditions: the gap between your 4 and their 1. [Z] (U) ^judging-bad
- For a more obvious harm, like capture or murder, it is good to the actor only if they hold the slot 1 that justifies it, and the other agent's perceived bad is obvious rather than needing verbose inference of slot 4. [Z] (U)
- The actor only sees themself as bad if their own actions lack justification: coercion, regret over past actions, disillusionment. [Z] (U)
- An agent can read slot 3 as negative, believing another holds a bad opinion of it. From someone you dislike, distrust or are a stranger to, that doesn't matter much; from a friend whose trust you value (or someone with a bias against you that you're trying to befriend), you try to change your 3, and if their 2 has good justification, you may need to change your 1. [Z] (U)
- That depends on how strong your justification of your current 1 is; you may be more stubborn on certain topics, which is essentially personality. [Z] (U) ^stubborn
- "Opposites attract" means people with differing specialties work better together because they're complementary. [Z] (U)
- Regret, and much of negative self-value, is the gap between your slot 4 for past-you (past-you's 1) and your current 1. [Z] (U) ^regret
- An excuse is remembering the justification you had and using it to forgive blame ("yea i used to pickpocket cuz i had no family, no support network. i did what i had to get by"). [Z] (U)
- "it was respectable back then" is the common excuse of prejudice. Most observers reject it, but the actor holds belief justified by their experience: a bigot who grew up in a genuinely, openly prejudiced community has genuine justification. [Z] (U)
- The agent is able to change and may form regret given proper justification. That isn't just information disproving their belief (debunking conspiracies won't change conspiracists' minds); it takes a valued friend who thinks badly of you and has good reason to. [Z] (U)

## Unconfirmed

### Established positions Claude matched (R1–R13)

- Closest single match: Nietzsche's perspectivism ("There are no facts, only interpretations"; the will to truth as one more drive). [C] (R)
- The locally-rational point matches Hume (reason "is, and ought only to be the slave of the passions"), bounded rationality (Simon), motivated reasoning (Kunda), and predictive processing / active inference (Friston, Clark). [C] (R)
- The reliable-source point is coherentism (Quine's web of belief, Neurath's boat); the regress is Agrippa's trilemma. [C] (R)
- Standard objection to prepare for: self-reference (is the conclusion itself only locally rational?). [C] (R)
- Humean constructivism (Sharon Street) fits better than sentimentalism: normative truths exist only from within an agent's evaluative standpoint; reasoning matters but there is no standpoint-independent good. Her Darwinian Dilemma matches priors shaped by survival. Related: agent relativism (Harman), particularism (Dancy). [C] (R)
- Mackie makes a claim about semantics; Zach's is a claim about psychology. [C] (R)
- The trust-circle view matches Greene's *Moral Tribes* ("tragedy of commonsense morality"), Dunbar's layers, reciprocal altruism (Trivers), Boehm's *Moral Origins*, parochial altruism (Choi and Bowles 2007), social identity theory (Tajfel), the contact hypothesis (Allport), Moral Foundations (Haidt) and Tomasello. [C] (R)
- Innate social priors explain why moral beliefs converge without a Form. [C] (R)
- Glaucon's Ring of Gyges is the classic test; Zach's model answers it: betrayal updates your own model of the relationship whether or not anyone finds out. [C] (R)
- Adam Smith (*The Theory of Moral Sentiments*: wanting to be praiseworthy, not just praised), care ethics (Noddings, Gilligan) and Foot's hypothetical imperatives fit the "valued trust" reasoning better than contract. [C] (R)
- Each person needs a fourth model, "my view of your view of you", to predict and avoid offense; trust-breaking is a mismatch at "your view of me", offense an error at "your view of you". [C] (R)
- Laing's names for kinds of match: agreement, understanding, being understood; modern term meta-accuracy (Kenny's Social Relations Model). [C] (R)

### From chat U (Claude)

- Three reasons the gain of deceit wins: low cost (the white lie as slot repair), unknown cost (the shoplifter, a planner-depth effect) and justified cost (the thief); deceit needs theory-of-mind depth, and lies are caught like any wrong sourced belief. [C] (U)
- A "bad" judgment has two sources: an inference gap (the fundamental attribution error, fixable by information) and a value gap; "What would I have done given those preconditions" reuses the agent's own planner (simulation theory of mind), and outcome-based versus intent-based judging tracks planner depth (Piaget, Cushman). [C] (U)
- Answering a negative slot 3: change their view, change yourself, or discount them (Festinger, Heider); stubbornness as per-topic precision. [C] (U)
- Durable friendships are similar values plus complementary skills. [C] (U)
- Past-you is reconstructed from sparse memory (hindsight bias); self-forgiveness is the excuse mechanism turned inward; doctrine camps read the parent's gap as guilt (camp A) or disapproval (camp B). [C] (U)
- Situational versus normative excuses; the normative excuse lets a changed person update without full regret. [C] (U)

## History

- Contractarianism (Gauthier's *Morals by Agreement*, Axelrod's iterated prisoner's dilemma) as the match for the trust-reasoning point. [X] (R)
  - Claude (R7). Replaced by: not contractual; it follows from reasoning about someone whose trust you value ([^image](#^image); Zach, R8). See [rejected-ideas row 51](../meta/rejected-ideas.md).

- "Bad" read as a property of how the actor sees themself, slot 2 against slot 4 (Claude's misreading, U29). [X] (U)
  - Replaced by: the observer's judging process, the gap between the observer's 4 and the actor's 1 ([^judging-bad](#^judging-bad); Zach, U30). See [rejected-ideas row 58](../meta/rejected-ideas.md).

## See Also

- [GOAP agent architecture](../agents/goap-architecture.md)
- [Reflection, belief and persuasion](../agents/reflection-and-persuasion.md)
- [Player agent and dialogue](../game/player-agent-and-dialogue.md)
- [Doctrine camps](../society/doctrine-camps.md)
- [Prior art](prior-art.md)

- [Reflection and persuasion](../agents/reflection-and-persuasion.md)
