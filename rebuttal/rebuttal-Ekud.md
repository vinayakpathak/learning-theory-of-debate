Thank you for the thoughtful comments.

> The paper makes the learning problem explicit and provides a framework for asking what can be learned from this feedback, including when the judge makes errors.

Yes, this was exactly the point of the paper!

> The formal setup puts aside the computational gap between the debaters and the judge

I wouldn't say we put aside the computational gap. We *are* saying that the human judge is constrained because all it can do is evaluate $v$ whereas the actual function is $h$. We then ask when is this $h$ learnable with this limited feedback. In fact, the way $v$ and $h$ are connected allows $h$ to be a PSPACE-complete function while $v$ is in P. Thus the computational gap is very much present. 

However, for learnability we require not only computational tractability, but also _statistical_ tractability (i.e. good mistake bounds). In this paper we demonstrate that obtaining good mistake bounds poses challenges other than just computational tractability. Thus even if the debaters have infinite compute, several simple problems are unlearnable if the only feedback they have available is evaluations of $v$. We give debaters infinite compute, but constrain the human judge. Of course we are modeling a computational gap.

> what they preserve about debate training and which conclusions we should expect to carry back to that setting

The way we see it is that the debate literature (and scalable oversight literature more generally) makes two kinds of claims:
1. A claim about what kind of feedback is a human able to provide to the learner. For debate, the feedback is close to an implementation of the verifier $v$ defined in our paper.
2. A claim about a training protocol that should work under that feedback.

Not a lot of theoretical guarantees are known for #2 and the usual hope is that an implementation using neural networks and gradient descent should work in practice. 

To be clear, the goal of our paper is NOT to prove bounds on these gradient descent based algorithms used in practice. The goal is to understand the limits of learnability under the feedback model assumed in #1. We think both positive and negative results on learnability should give us some insights on debate learning (and scalable oversight) in practice. For example, we do think our negative result on misspecification (Theorem 12) carries over to debate training in practice. It shows limits of learnability due to human errors even if the debaters have infinite compute and are free to use any pair of strategies. Thus if we constrain the debaters to be computationally tractable and to play an equilibrium strategy then the same limitations will hold.

We also believe our positive results on cooperative debaters should provide useful intuition for designing learning algorithms for scalable oversight in the future. The algorithm in the paper is not computationally tractable and therefore isn't immediately practical. However, the idea that we do not need to constrain ourselves to competing debaters should be remembered for future developments in the field.

> For example, Theorem 10 shows that some regret-optimal strategies learn poorly, but the same example also admits successful regret-optimal competitive strategies

This seems like a common point of confusion and we will try to make it more clear in the paper. Our goal was to show that equilibrium doesn't ensure optimum number of mistakes. For this it is sufficient to show that there _exist_ equilibria with a poor mistake bound, which is what we show in the theorem. Thus we cannot be assured that any equilibrium that the debaters find will actually be a good equilibrium and give us a small number of mistakes. This is in contrast to the main claim of the debate literature and appears precisely because of bringing the learning problem inherent in debate to centre stage. 

As mentioned in response to another reviewer, it is not hard to show examples where _none_ of the equilibria achieve optimum mistakes, but we went with the simplest example to demonstrate out point.




