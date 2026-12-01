This review's description of our paper contains several errors. The learning protocol described here is not at all what we actually study. First of all, the two debaters are called the proposer and *responder*. The verifier is *not* a debater. The verifier is the human that judges the debate. 

The definition of "valid" mentioned here is also wrong (that is, different from our paper). We do not claim that a single set of proposer's messages works for all possible responder's responses, but we have an alternating sequence of $\exists$ and $\forall$'s. For example, the second message $p_2$ chosen by the proposer depends on the first message $r_1$ chosen by the responder. 

> The fact that the guess $\\hat{y}_t$ is fixed before the debate occurs seems odd, since then the learners cannot aggregate information that they learn from the debate in order to update their opinion.

This is part of the standard debate protocol as defined, for example, in the original "AI safety via debate" paper. The original motivation was to define a game between the proposer and the responder so that the proposer's strategy at equilibrium was to always propose the correct label along with a winning argument. The idea was that training would push the debaters towards this equilibrium and hence we would end up with a proposer that always proposed the correct label.

We _can_ define the alternate game you are suggesting where the proposer is allowed to propose another label at the end of the debate. But it's unclear whether this adds anything since the equilibrium behaviour of the original game already forces the proposer to propose the correct label.

Note also that your concern about the learners not aggregating information from the debate is answered in the next step of learning. Based on the feedback that the debaters get at $t$, they are going to try something more informed at $t+1$. 

> The space that the learners in the debate have access to also isn't well-formed; there is just an arbitrary space that messages in the transcript come from---it seems to me like their messages should be restricted computationally in some way? I.e. it isn't clear how the proposer should in practice pick what message to send to the responder. 

This is indeed a very good point. The computational aspects of debate are quite important, but out of scope for the present work. We think of the current work as the first step, and moreover, it already shows some problems with the debate protocol even if we allow infinite computation. For example, the results about misspecifications show that the problem becomes unlearnable in the presence of human errors even if the debaters are given infinite computational resources. Given this result, it might make sense to prioritize designing a protocol for scalable oversight that does not have this issue before investigating the computational aspects. 

We should also note that all our examples use specific instantiations of the certificate space, for example, assuming it to be ${0,1}$. The general $C$ has been used only in the definition. 

> There also seems to be a problem with the definition of the verifier, which is not impacted at all by the choice of $\\hat{y}$ and only has guaranteed behavior for one specific instantiation of the proposer's actions.

This comment is saying two things.

Regarding why the verifier doesn't take $\\hat{y}_t$ as input, the learning problem is equivalent to if we had defined the verifier to take $\\hat{y}_t$ as input, because the loss is modified accordingly. Our current definition says verifier takes $x_t$ and the debate transcript $\\bar{c}_t$ as input and outputs a label $\\widetilde{y}_t$. However, the proposer's loss is 1 if the verifier's output is different from the proposer's proposal. We could have defined the verifier as taking $x_t$, $\\hat{y}_t$, and the debate transcript $\\bar{c}_t$ as input and generating the *verdict of the debate* as its output. In that case the output of the verifier would directly be the loss of the proposer and we would end up with the same learning problem.

Regarding why the verifier has a guaranteed behaviour only for one specific proposer strategy, this is again part of the original debate literature and falls out of the complexity theory analogy described in the paper. However, we do think it is interesting to study other more relaxed definitions of the verifier that could potentially make learning more tractable, but that's for future work.

> Why can't the proposer update their prediction after debate?
> How are the proposer and verifier meant to generate their debate messages?

See above.

> How do the definitions incorporate learning via debate, since the definitions' achievability seems to be agnostic to the content of the debate?

One reading of the current debate literature is that it is making two separate claims:
1. That a $v$ as defined in our paper exists and can be implemented by a human judge.
2. Assuming #1, we can design training protocols where the proposer learns to propose the correct label.

One contribution of our paper is to explicitly separate out the two claims. We claim that it is better to start with #1 and then ask what kinds of learning algorithms can achive #2. We do not want to commit to a specific strategy of the debaters. Understanding the optimal learning strategy under assumption #1 is the whole point of this work. Thus "the definition's achievability being agnostic to the content of the debate" is by design. We want to first precisely identify the assumptions defining the learning problem and then design learning algorithms for the problem.



