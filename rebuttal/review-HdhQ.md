# Official Review of Submission365 by Program Committee HdhQ

Official Review by Program Committee HdhQ  
17 Nov 2026, 09:48 (modified: 30 Nov 2026, 18:10)  
**Readers:** Program Chairs, Senior Program Committee, Program Committee Submitted, Program Committee HdhQ, Authors

## Summary

An approach in the literature for AI safety is scalable oversight, where a Proposer and Responder provide arguments for and against some label to an input, which is ultimately evaluated by a human. The authors seek to develop a learning theory for scalable oversight. They pivot from the standard version, where the Proposer and Responder are in opposition to one another, to a cooperative version where the Responder seeks to provide critical arguments that push the verifier towards accepting the Proposer’s arguments most-efficiently. Their main theorems establish a learning dimension for the cooperative version of the problem, a mistake bound that uses that learning dimension, and results that claim the insufficiency of the standard oppositional version of the problem.

## Critical Strengths and Weaknesses

Weaknesses

- The paper establishes cooperation as a technical necessity. However, the theorem that does so seems flawed. See questions to the authors.
- Philosophically, scalable oversight leverages the fact that certain functions like AI Safety determinations are difficult to articulate, but can be checked by a human from a debate transcript. This seems to cut against the assumptions of the SOA algorithm, which requires that a version space over candidate functions can be maintained and the mapping from verifier to hypothesis h can be made explicit.
- The verifiability of debate stems from the belief that human verification is easy when presented with two oppositional view points on the prediction. When the Responder is not adversarially attempting to disprove the Proposer, but actively colluding, and this is known to the human-verifier, it seems less likely that human-verification will remain easy.

**Soundness:** 1: Significant concerns that do not appear easy to address.

**Presentation:** 2: Somewhat: mostly clear, but unclear in places.

**Value to the Community:** 1: Little: limited value to researchers working on this topic.

## Questions for Authors

Theorem 10 seems incorrect to me. The number of mistakes is defined as `M(T) = sum_t 1[hat{y}_t \ne y_t]`, which is independent of who wins the debate. Consider the predictor that predicts `\hat{y} = 0` whenever `x_t in N`. Otherwise, it predicts `\hat{y}` uniformly at random the first time `t*` it sees `x = e`, memorizes `tilde{y}` (which is equal to `b` by construction) from round `t*`, and predicts `tilde{y}` for any subsequent round where it sees `x = e`. This predictor would make at most 1 mistake. At the same time, we can have this predictor select `p_t` uniformly at random on rounds where `x_t in N`. Its regret dominates the strategy in the proof of Theorem 10, and it makes at most one mistake. Am I missing something?

**Rating:** 1: Clear rejection

**Familiarity with the Topic:** 3: I am familiar with this topic and its literature.
