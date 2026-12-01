# Official Review of Submission365 by Program Committee Ekud

Official Review by Program Committee Ekud  
16 Nov 2026, 16:59 (modified: 30 Nov 2026, 18:10)  
**Readers:** Program Chairs, Senior Program Committee, Program Committee Submitted, Program Committee Ekud, Authors

## Summary

This paper studies learning through debate when the learners only receive a judge’s verdict and never directly observe the correct answers. It formulates this as an online learning problem with an unknown verifier drawn from a known class, and measures success through prediction mistakes.

The paper introduces a debate learning dimension that characterizes deterministic cooperative learnability. It also presents a general upper bound and a matching worst-case lower bound for learning with corrupted judge feedback, and examines whether optimizing individual debate objectives leads to good predictions.

## Critical Strengths and Weaknesses

I like the overall direction. Careful modeling of learning through debate seems important, and the distinction between the judge’s verdict and the true answer is useful. The paper makes the learning problem explicit and provides a framework for asking what can be learned from this feedback, including when the judge makes errors. That feels like a worthwhile direction for learning theory.

My main hesitation is whether this particular model captures enough of what makes debate interesting. The formal setup puts aside the computational gap between the debaters and the judge, and the cooperative setting effectively becomes a single learner choosing transcripts to query an unknown verifier. These are reasonable abstractions, but I wanted a clearer explanation of what they preserve about debate training and which conclusions we should expect to carry back to that setting.

Relatedly, I found the results more convincing as a way to organize the formal problem than as a source of broader insight about debate. The characterization gives a clean answer within the model, but the examples leave me unsure how useful it will be for understanding more structured learning problems. A stronger worked example, together with a clearer comparison to existing interactive-learning frameworks, would help establish what this formulation adds.

Some of the broader conclusions seem stronger than the analysis supports. For example, Theorem 10 shows that some regret-optimal strategies learn poorly, but the same example also admits successful regret-optimal competitive strategies: the Proposer can simply remember the label revealed on the first occurrence of $e$. The result therefore does not establish that cooperation is necessary. Overall, I appreciate the modeling effort, but I wanted a clearer demonstration of what the framework adds and more care in connecting the formal results to the broader claims about debate training.

**Soundness:** 2: Minor or fixable concerns.

**Presentation:** 2: Somewhat: mostly clear, but unclear in places.

**Value to the Community:** 2: Some: a useful contribution to its topic.

**Rating:** 2: Weak rejection

**Familiarity with the Topic:** 2: I know the broader area but not this specific topic.
