Regarding Theorem 10:

Our proof is correct and your example is NOT a counterexample to our theorem statement. Our claim is that regret minimization does not ensure optimum number of mistakes. To be more precise, if each debater plays a strategy that minimizes its regret against the worst case environment and the worst case opponent, then it is not necessary that the pair of strategies obtained will also lead to the optimum number of mistakes. To show this we only need to show that *there exist* regret-minimizing pairs of strategies that get suboptimal number of mistakes. This is what the theorem shows.

Your example points out that there also exist regret-minimizing pairs of strategies that get optimum number of mistakes. But mere existence of such strategies does not make "regret-minimization against worst-case opponent and environment" a valid way of obtaining an optimum number of mistakes. 

In other words, the hope in the debate literature is to show that at equiilbrium, the proposer gets an optimum number of mistakes. But our theorem says that there are multiple equilibria and only some of them give an optimum number of mistakes. This phenomenon is important to note and arises precisely because of carefully modeling the learning theoretic aspects of the problem. 

By the way, it's also not hard to construct examples where *no* regret-minimizing pairs of strategies get optimum mistakes. But we were trying to find the simplest example to demonstrate the point.

> Their main theorems establish a learning dimension for the cooperative version of the problem, a mistake bound that uses that learning dimension, and results that claim the insufficiency of the standard oppositional version of the problem.

We would also like to emphasize our results on misspecification, which we think is an important result for future work on debate. In particular, we show that if the human judge makes a mistake on a small number of rounds, then the problem becomes unlearnable (i.e., we don't get vanishing regret any more). This is very different from standard learning problems and indicates that the learning problem implicit within debate is fundamentally harder.

> The paper establishes cooperation as a technical necessity. However, the theorem that does so seems flawed. See questions to the authors.

As explained above, the theorem does exactly what it intends to, i.e., show that equilibrium behaviour of two competing debaters can lead to a large number (T/2) of mistakes even though a cooperative strategy would give at most 1 mistake.

> Philosophically, scalable oversight leverages the fact that certain functions like AI Safety determinations are difficult to articulate, but can be checked by a human from a debate transcript. This seems to cut against the assumptions of the SOA algorithm, which requires that a version space over candidate functions can be maintained and the mapping from verifier to hypothesis h can be made explicit.

Interpreting this comment as pointing out the computational difficulties of implementing the SOA algorithm, yes we agree that the current algorithm is computationally intractable and finding computationally efficient learners is an important direction for future work. At the same time, it should be noted that the current debate protocols come with no guarantees (either statistical or computational) on the learning problem at all.

> The verifiability of debate stems from the belief that human verification is easy when presented with two oppositional view points on the prediction. When the Responder is not adversarially attempting to disprove the Proposer, but actively colluding, and this is known to the human-verifier, it seems less likely that human-verification will remain easy.

The way we encode "human verification is easy when presented with two oppositional view points on the prediction" is by assuming the existence of the verifier $v$ that is implementable by a human. Once we make this assumption we have already captured the belief you are referring to. 

The question we are then posing is: what is the best learning strategy if we assume the existence of such a verifier. Why should the debater's learning strategy change the definition of $v$? Either a verifier $v$ (with the properties listed in the paper) exists or it doesn't. Once we assume its existence we can then figure out the most efficient way of extracting information out of it. Our results show that debate is *not* the most efficient way (at least information theoretically). 
