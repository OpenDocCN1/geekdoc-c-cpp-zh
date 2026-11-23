
A few results derived earlier deserve attention in a context with recursion. First, recall Proposition 7.4.2 (Communication with the empty process). It shows under what conditions a communication with the empty process results in successful or unsuccessful termination. If a process has a 1 summand, then it can be derived that the communication of that process with the empty process results in the empty process, i.e., in successful termination. It cannot in general be derived that the absence of a 1 summand in the process results in inaction. However, the second part of Proposition 7.4.2, concerning the absence of a 1 summand, holds for guarded terms.

### Proposition 7.6.3 (Communication with the empty process) Assume that s is a guarded BCPrec(A, γ)-term. If term s does not contain a 1 summand, then BCPrec(A, γ) ⊢ 1 || s = 0.

Proof: Based on Proposition 7.6.1 (HNF property), let t be a head normal form such that BCPrec(A, γ) + s = t. It follows from Proposition 5.5.25 (Head normal forms) and the fact that s does not have a 1 summand, that there is a natural number n, and that there are, for any i < n, ai ∈ A and BCP(A, γ)-terms ti such that BCPrec(A, γ) ⊢ t = Σi<n ai.ti. It is now possible to prove that s satisfies the condition in the second property in Proposition 7.4.2. However, it also follows directly that BCPrec(A, γ) ⊢ 1 || s = 1 || t = 1 || Σi<n ai.ti = Σi<n 1 || ai.ti = Σi<n 0 = 0.

Second, recall Proposition 7.4.8 (Free-Merge Axiom), stating that the Free-Merge Axiom can be derived from the axioms of theory BCP(A, ∅) for all closed BCP(A, ∅)-terms. This proposition can be generalized to all guarded BCPrec(A, ∅)-terms in the current context with recursion. Also the Handshaking Axiom (see Table 7.3) is derivable for all guarded BCPrec(A, γ)-terms when γ is a handshaking communication function.

As an example of calculations with recursive specifications in BCPrec(A, γ), let us consider buffers of finite capacity. Recall Definition 7.3.1 (Standard communication). Assume that the set of data elements D is the set of bits {0, 1}. In the minimal theory MPT(A) with recursion, a one-bit buffer with input port i and output port o can be specified as follows:

```
Buf!1 = 1 + i?0.o!0.Buf!1 + i?1.o!1.Buf!1.
```

Note that in this specification, an empty buffer has an option to terminate. The reason to include this option is that an environment using the buffer can decide to terminate. Absence of this initial termination option would prevent such termination; see Exercise 7.6.7.

In general, a one-place buffer over a finite data set D is given as follows:

$$Buf\ 1 = 1 + \sum_{d \in D} i?d.o!d.Buf\ 1.$$

To describe a buffer with capacity two, a specification with two equations is needed (one parameterized with a data element, meaning that the actual number of equations in the recursive specification equals the cardinality of $D$ plus one):

$$Buf\ 2 = 1 + \sum_{d \in D} i?d.B_d \text{ and, for all } d \in D,$$
$$B_d = o!d.Buf\ 2 + \sum_{e \in D} i?e.o!d.B_e.$$

![](img/619ff34883e27f18a1edbc94b2635249_238_0.png)

Fig. 7.3. A sequence of two one-place buffers.

Consider now a communication network consisting of two buffers of capacity one, $Buf\ 1_{||l}$ with input port $i$ and output port $l$ (short for $link$), and $Buf\ 1_{l||o}$ with input port $l$ and output port $o$; see Figure 7.3. The two components are specified as above:

$$Buf\ 1_{||l} = 1 + \sum_{d \in D} i?d.l!d.Buf\ 1_{||l} \text{ and}$$
$$Buf\ 1_{l||o} = 1 + \sum_{d \in D} l?d.o!d.Buf\ 1_{l||o}.$$

It is interesting to consider the parallel composition of the two processes $Buf\ 1_{||l}$ and $Buf\ 1_{l||o}$. Assume communication is specified by the standard communication function $\gamma_S$ of Definition 7.3.1. To enforce communication in the parallel composition, encapsulation of halves of internal communication actions is required. Thus, put $H = \{l?d, l!d \mid d \in D\}$ and consider the process $\partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o})$. This process can be interpreted as a two-place buffer, with an internal communication port $l$. Values from $D$ are passed along this port, using the synchronous communication mechanism of the theory. A guarded recursive specification can be derived for this process. Let $X = \partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o})$ and, for each $d \in D$, let $X_d = \partial_H (Buf\ 1_{||l} \ ||\ o!d.Buf\ 1_{l||o})$.

$$\text{BCP}_{\text{rec}}(A, \gamma_S) \vdash$$
$$X = \partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o}) + \partial_H (Buf\ 1_{l||o} \ ||\ Buf\ 1_{||l})$$
$$= \partial_H \left( \sum_{d \in D} i?d.(l!d.Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o}) \right) + 0 + 1$$

= 1 + \sum_{d \in D} i?d.\partial_H(l!d.Buf_{1||l} \parallel Buf_{1l||o}) + Buf_{1l||o} \parallel l!d.Buf_{1||l} + l!d.Buf_{1||l} \parallel Buf_{1l||o}) = 1 + \sum_{d \in D} i?d.(0 + 0 + l!d.\partial_H(Buf_{1||l} \parallel o!d.Buf_{1l||o})) = 1 + \sum_{d \in D} i?d.\partial_d.X_d

and

BCP_{rec}(A, \gamma_S) \vdash X_d = \partial_H (Buf_{1||l} \parallel o!d.Buf_{1l||o}) + \partial_H (o!d.Buf_{1l||o} \parallel Buf_{1||l}) = \sum_{e \in D} i?e.\partial_H (l!e.Buf_{1||l} \parallel o!d.Buf_{1l||o}) + o!d.\partial_H (Buf_{1||l} \parallel Buf_{1l||o}) + 0 = \sum_{e \in D} i?e.o!d.(0 + 0 + l!e.\partial_H (Buf_{1||l} \parallel Buf_{1l||o})) + o!e.Buf_{1l||o})) + o!d.X = \sum_{e \in D} i?e.o!d.\partial_e.X_e + o!d.X

Thus, a system of two connected one-place buffers is given by recursive specification:

X = 1 + \sum_{d \in D} i?d.\partial_d.X_d \text{ and, for all } d \in D, X_d = o!d.X + \sum_{e \in D} i?e.o!d.\partial_e.X_e.

Recall from Section 6.7 the concept of skip operators. It can be seen that skipping the internal communication actions in this specification gives the two-place buffer between ports i and o, i.e., with I = {l?d, l!d | d \in D},

((BCP + Id)_{rec} | RSP)(A, \gamma_S) \vdash \varepsilon_I (\partial_H(Buf_{1||l} \parallel Buf_{1l||o})) = Buf2.

The next chapter introduces a notion of abstraction, which can be used to obtain a similar result (in a conceptually more elegant way); see Exercise 8.8.1.

This example once more shows the general form of a system describing a communication network: a number of component processes, in the scope of an encapsulation operator that blocks isolated send and receive actions on internal ports. This allows only communication actions on these internal ports and blocks interaction with the environment over these ports.

The following considers an example of a recursive specification of a process in BCP_{rec}(A, \emptyset), i.e., the theory with a free merge where communication is not possible. Notwithstanding, standard notation for inputs and outputs (send and receive actions) established earlier is used. The process bag of unbounded

## 7.6 Recursion, buffers, and bags

capacity is able to input arbitrary elements of a finite data set D at port i and output elements that have been input previously in any order, at port o. Thus, input order is not important, but the number of specific elements present has to be kept track of. To keep things simple, first consider only bits, so D = {0, 1}. This means there are input actions i?0 and i?1, and output actions o!0 and o!1.

An (infinite) recursive specification over the signature of the minimal theory MPT(A) has variables $B_{n,m}$ that denote the state of the bag with n zeroes and m ones. The following equations exist for all $n, m \ge 0$, and together form the (linear) recursive specification E.

- $B_{0,0} = 1 + i?0.B_{1,0} + i?1.B_{0,1},$
- $B_{0,m+1} = o!1.B_{0,m} + i?0.B_{1,m+1} + i?1.B_{0,m+2},$
- $B_{n+1,0} = o!0.B_{n,0} + i?0.B_{n+2,0} + i?1.B_{n+1,1},$
- $B_{n+1,m+1} = o!0.B_{n,m+1} + o!1.B_{n+1,m} + i?1.B_{n+1,m+1} + i?0.B_{n+2,m+1} + i?1.B_{n+1,m+2}.$

![](img/619ff34883e27f18a1edbc94b2635249_240_0.png)

Fig. 7.4. The transition system of a bag of bits.

Figure 7.4 visualizes the transition system of the above specification of the bag of bits, using obvious abbreviations for input and output actions.

The following gives a finite recursive specification F of a bag, in BCP(A, $\emptyset$) with recursion. Bag.

- $Bag = 1 + i?0.(Bag \| o!0.1) + i?1.(Bag \| o!1.1).$

It can be seen immediately that this is a guarded recursive specification.

### Proposition 7.6.4 (Bags)

$(BCP + FMA + E + F + RSP)(A, \emptyset) \vdash Bag = B_{0,0}.$
