# Zach's Moral Philosophy

> Sources: Chat R "Moral philosophy, interpersonal perception and the cost of splitting", 2026-11-15
> Raw: [Chat R transcript](../../raw/chats/2026-11-15-chat-R.md)
> Updated: 2026-11-15
> Kind: draft

## Overview

Zach's position: there is [no form of good, only each person's belief of what good is, built from experience by the active-inference-type loop](#^no-form), and this [extends to bad, right and wrong, just and criminal](#^extends). Rationality is [not a search for the form](#^not-form); people reach [locally rational conclusions that fit their cognitive need](#^local). Moral judgement is [input compared to prior reasoning, not pure sentiment](#^comparison), and whatever people think they track, [they track their own belief of good](#^own-belief). A person can still be [wrong relative to their own priors](#^internal-error) ([C+]).

Human morality rests on [innate trust circles and tribes shaped by survival pressure](#^trust-circle). [Reasoning alone, without punishment, concludes against betraying someone whose trust you value](#^reasoning), not as a contract but because [you want them to keep a good image of you and you don't want to offend them](#^image). That rests on [the conception of self](#^self): people want others to see them as they see themselves, and [offense signals that our view of them doesn't match their view of themselves](#^offense). Zach's [three views per person](#^three-views) match [Laing's three levels](#^laing). How this could run in the NPC architecture is on [GOAP agent architecture](../agents/goap-architecture.md#^laing-goap) ([C+]).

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

## History

- Contractarianism (Gauthier's *Morals by Agreement*, Axelrod's iterated prisoner's dilemma) as the match for the trust-reasoning point. [X] (R)
  - Claude (R7). Replaced by: not contractual; it follows from reasoning about someone whose trust you value ([^image](#^image); Zach, R8). See [rejected-ideas row 51](../meta/rejected-ideas.md).

## See Also

- [GOAP agent architecture](../agents/goap-architecture.md)
- [Reflection, belief and persuasion](../agents/reflection-and-persuasion.md)
- [Player agent and dialogue](../game/player-agent-and-dialogue.md)
- [Doctrine camps](../society/doctrine-camps.md)
- [Prior art](prior-art.md)
