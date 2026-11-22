
![](img/704c4163085b3594b6cf3b05535f948a_55_0.png)

Figure 2.5 Graph of the Function $U'(\lambda)$

(Note that the case where the individually optimal rate equals zero is accommodated by defining $U'(0-) := \infty$). If $\pi = \pi(\lambda)$ for a value of $\lambda$ satisfying these conditions, then the system is in equilibrium: no individually optimizing customer acting unilaterally will have any incentive to deviate from its current action. In this case we have

> $U'(\lambda-) \ge \pi(\lambda) \ge U'(\lambda) .$ (2.15)

This is the equilibrium condition which uniquely defines the individually optimal arrival rate, $\lambda^*$. The equilibrium conditions have a unique solution since $\pi(\lambda)$ is strictly increasing and continuous. (To avoid trivialities again assume that $\lim_{\lambda \to \infty} U'(\lambda) < \lim_{\lambda \to \infty} \pi(\lambda)$.) Figures 2.6 and 2.7 illustrate the possibilities.

## 2.2.2 Upper Bound on Arrival Rate

Now suppose the feasible set for $\lambda$ takes the form $A = [0, \Lambda]$, where $\Lambda < \infty$. As we suggested in a comment following the definition of the utility function $U(\cdot)$, we can accommodate a finite upper bound on $\lambda$ by defining $U(\lambda) = U(\Lambda)$ (equivalently, $U'(\lambda) = 0$) for $\lambda \ge \Lambda$, at the possible cost of violating the assumption that $U(\cdot)$ is differentiable. Now that we have a mechanism for dealing with a nondifferentiable $U(\cdot)$, we can use this approach without additional conditions. In particular, we see that the system is in equilibrium

![](img/704c4163085b3594b6cf3b05535f948a_56_0.png)

Figure 2.6 Equilibrium Arrival Rate. Case 1: $U'(\lambda-) > \pi(\lambda) > U'(\lambda)$

![](img/704c4163085b3594b6cf3b05535f948a_56_1.png)

Figure 2.7 Equilibrium Arrival Rate. Case 2: $U'(\lambda-) = \pi(\lambda) = U'(\lambda)$

with \(\lambda^* = \Lambda\) if and only if

\(U'(\Lambda-) \ge \pi(\Lambda) \ge U'(\Lambda) = 0 .\) (2.16)

## 2.3 GI/GI/1 Queue with Probabilistic Joining Rule

In this section we consider a special case of our general model, in which we are able to give a precise behavioral interpretation of the individually optimal allocation of flow. This interpretation is based on the assumption that we have individually optimizing customers with heterogeneous utilities (random rewards). The customers behave like players in a noncooperative game, and we show that the individually optimal arrival rate (as defined in Section 2.1.1) is in fact the arrival rate corresponding to the (unique) Nash equilibrium of this game.

We first provide an informal description of the behavior of the customers. Later, we shall give a more formal development.

We assume that there is a stream of *potential* arriving customers with a fixed rate \(\Lambda\). Each potential customer may either join the system or balk. The customers who join the system constitute the *actual* arriving customers (or more simply the *arrivals*). Each potential arriving customer has an associated reward which it will receive if it joins the system and receives service.

Customers are self-optimizing. They cannot observe the congestion in the system, however, before deciding whether or not to join. Hence, they do not know the actual full price of admission before entering. We assume that customers form an estimate or prediction, \(\tilde{\pi}\), of the admission price, \(\pi\), and base their join/balk decision on this predicted price. (We shall discuss possible mechanisms for forming this prediction presently.) A potential arriving customer, seeking to maximize its net benefit, has an incentive to join the system if its reward exceeds the predicted price, \(\tilde{\pi}\). If its reward is less than the predicted price, then the customer will be indifferent between joining and balking. The resulting actual (or entrance) rate \(\lambda\) will then be the product of \(\Lambda\) and the proportion of potential arrivals that enter the system.

A predicted price \(\tilde{\pi}\) is *individually optimal* (a Nash equilibrium) if no customer has an incentive to deviate unilaterally from the join/balk decision based on \(\tilde{\pi}\). This will be the case if and only if \(\tilde{\pi} = \pi = \pi(\lambda)\), that is, the predicted price equals the actual price.

Here is a formal description of the system. Consider a single-server queueing facility. Customers are served according to a FIFO queue discipline, with i.i.d. service times distributed as a generic random variable \(S\). The service rate is \(\mu := (\mathbf{E}[S])^{-1}\). Potential arrivals occur according to a renewal process with rate \(\Lambda\). Suppose that each potential arriving customer places a certain value on entering the system and that the values of successive customers are independent and identically distributed random variables with distribution function, \(F(r) = P\{\mathbf{R} \le r\}, r \ge 0\). Thus the generic random variable \(\mathbf{R}\) represents the value (or reward) associated with an arbitrary potential arriving customer. This reward becomes known (realized) at the instant of the customer's potential arrival, but not before.

A customer with realized reward \( r \) may either join the system (and receive \( r \)) or balk (and receive nothing). We assume that a customer with reward \( r \) (called a type-\( r \) customer) joins the system with probability \( p(r) \), where \( p(r), r \ge 0 \), is a measurable function. These joining probabilities are decision variables. The decisions may be made by the customers themselves (individual optimality: see Section 2.3.1), by an agent operating on behalf of the collective of all customers (social optimality: see Section 2.3.2), or by the operator of the system (facility optimality: see Section 2.3.3). In each case the objective function is the appropriate one for the decision maker in question, as will become clear below.

Given a joining rule, \(\{p(r), r \ge 0\}\), the unconditional probability that a potential arriving customer enters is \(\int_0^\infty p(r) dF(r)\). The result is that customers enter the system according to a renewal process with mean rate

\(\lambda = \Lambda \int_0^\infty p(r) dF(r) . \quad (2.17)\)

We call \(\lambda\) the actual arrival rate or simply the arrival rate. The gross value or utility earned per unit time is given by

\(U = \Lambda \int_0^\infty r p(r) dF(r) .\)

Balanced against this value received is the (full) price of admission, \(\pi\), which customers must pay for use of the system. In the models considered in this chapter, the full price of admission is the sum of the admission fee and the waiting cost, which is a function of \(\lambda\). For the time being, however, we shall develop our results in the context of a general formulation, in which \(\pi\) is an arbitrary function of \(\lambda\):

\(\pi = \pi(\lambda) .\)

(Unless otherwise noted, we assume that \(\pi(\lambda)\) is continuous and strictly increasing in \(\lambda \ge 0\)). This will facilitate our use of the results of this section in the analysis of more complicated models which we shall consider in later chapters. Later we shall return to the special case, \(\pi = \delta + G(\lambda)\) and develop this case in more detail.

Among probabilistic joining rules, \(p(r), r \ge 0\), we shall be particularly interested in *probabilistic reward-threshold* rules. A rule of this type is characterized by a threshold value \(x\) and a probability \(p\) such that a type-\(r\) customer will enter:

- with probability \(p(r) = 0\) if \(r < x\) ;
- with probability \(p(r) = p\) if \(r = x\) ;
- with probability \(p(r) = 1\) if \(r > x\) .

The joining rate associated with the rule \((x, p)\) is given by

\(\lambda = \Lambda [\bar{F}(x) + p(\bar{F}(x-) - \bar{F}(x))] , \quad (2.18)\)

where \(\bar{F}(x) := 1 - F(x)\). Note that distinct joining rules can have the same associated joining rate. For example, if \(\bar{F}(x) = \bar{F}(x+h)\), the joining rules \((x, 0)\) and \((x+h, 0)\) both have associated joining rate \(\lambda\), where

\(\lambda = \Lambda[\bar{F}(x)] = \Lambda[\bar{F}(x+h)]\) .

Similarly, if \(\bar{F}(x-) = \bar{F}(x)\) (that is, if \(\bar{F}\) is continuous at \(x\)), then all joining rules of the form \((x, p)\) have the same joining rate, \(\lambda = \Lambda\bar{F}(x)\). In both examples, the point is that changing the joining probability \(p(r)\) for any or all \(r \in B\), where \(B\) is a set of \(F\)-measure zero, has no effect on the arrival rate.

### 2.3.1 Individual Optimality

We first consider the system from the point of view of individually optimizing customers. That is, we assume that each arriving customer makes a decision whether or not to enter and that the decision is based only on the rewards and costs that accrue to customer if it joins. In the language of game theory, the customers are players and the decision of each player takes the form of a randomized strategy, that is, a probability that the customer will join the system. We assume that all customers have the same information about the parameters of the system. It follows that all type-\(r\) customers will follow the same strategy; that is, each will choose the same probability, \(p(r)\), of entering the system. Since there may be an uncountably infinite number of types of customers (one for each \(r \in [0, \infty)\)), we have an example of what is sometimes called a nonatomic game.

The resulting set of strategies, \(\{p(r), r \ge 0\}\), therefore constitutes a probabilistic joining rule as defined above, with associated arrival rate \(\lambda\) given by (2.17). The full price paid for entrance, \(\pi(\lambda)\), is a given continuous and strictly increasing function of \(\lambda\). The payoff (expected net benefit) to a type-\(r\) customer who uses the randomized strategy \(p(r)\) is therefore

\(p(r)(r - \pi(\lambda)) \).

Borrowing again from the language of game theory, a joining rule (set of strategies) is said to be a Nash equilibrium if no player has any incentive to deviate from its strategy, assuming that all other players continue to follow their strategies. Thus, a joining rule, \(\{p(r), r \ge 0\}\), will be a Nash equilibrium if and only if no customer of any type \(r\) can increase its payoff by choosing an arrival probability different from \(p(r)\), assuming that the arrival rate remains equal to \(\lambda\).

Now, since all customers have the same information about the system, they will all form the same estimate or prediction, denoted \(\hat{\tau}\), of the price they will pay if they enter the system. Since the goal of a type-\(r\) customer is to maximize its expected net benefit, the joining rule based on \(\hat{\tau}\) will be a probabilistic reward-threshold rule, \((x, p)\), with \(x = \hat{\tau}\) and \(0 \le p \le 1\). That is, a type-\(r\) customer will join

- i. with probability \(p(r) = 0\) , if \(r < \hat{\tau}\) ;

