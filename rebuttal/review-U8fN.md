# Official Review of Submission365 by Program Committee U8fN

Official Review by Program Committee U8fN  
27 Nov 2026, 00:09 (modified: 30 Nov 2026, 18:10)  
**Readers:** Program Chairs, Senior Program Committee, Program Committee Submitted, Program Committee U8fN, Authors

## Summary

This work proposes a characterization of learnability in multi-agent "debates". The two agents, the "proposer" and "verifier" interact in rounds over days. On day $t$, the proposer first gives their best guess $\\hat{y}_t$ for the true label. Then the proposer and verifier debate for $n$ rounds, exchanging $2n$ messages $(p^1, r^1, \\ldots, p^n, r^n)$. Finally, a verifier outputs a new prediction $\\tilde{y}_t$, taking in both the context $x$ and the debate transcript for the day as inputs. No agent learns the true label.

A verifier $v$ is said to be "valid" wrt to hypothesis $h$ if there exists a collection of the proposers' messages $(p^1, p^2, \\ldots, p^n)$ within a debate transcript such that for *any* collection of responses the output of the verifier is equal to the true label $y$.

In the first part of the paper, the authors consider a proposer and verifier who are collaboratively learning. This collaborative transcript and the verifier class induces a tree over transcripts, which they use to bound the number of mistakes possible. They then consider an adversarial setting and bound regret of the learner.

## Critical Strengths and Weaknesses

The motivation is interesting; how to best theoretically model debate in the context of language model interactions would be a useful tool to generate principled guarantees for AI safety.

However, I am not entirely convinced by the modeling choices the authors use here or their results. The fact that the guess $\\hat{y}_t$ is fixed before the debate occurs seems odd, since then the learners cannot aggregate information that they learn from the debate in order to update their opinion. The space that the learners in the debate have access to also isn't well-formed; there is just an arbitrary space that messages in the transcript come from---it seems to me like their messages should be restricted computationally in some way? I.e. it isn't clear how the proposer should in practice pick what message to send to the responder. There also seems to be a problem with the definition of the verifier, which is not impacted at all by the choice of $\\hat{y}$ and only has guaranteed behavior for one specific instantiation of the proposer's actions.

**Soundness:** 2: Minor or fixable concerns.

**Presentation:** 2: Somewhat: mostly clear, but unclear in places.

**Value to the Community:** 2: Some: a useful contribution to its topic.

## Questions for Authors

Why can't the proposer update their prediction after debate? How do the definitions incorporate learning via debate, since the definitions' achievability seems to be agnostic to the content of the debate? How are the proposer and verifier meant to generate their debate messages?

**Rating:** 2: Weak rejection

**Familiarity with the Topic:** 3: I am familiar with this topic and its literature.
