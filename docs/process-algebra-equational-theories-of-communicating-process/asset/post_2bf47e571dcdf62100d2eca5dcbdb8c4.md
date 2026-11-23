
The last equation gives the behavior of the non-empty queue. Comparing the present specification with the one of the stack in Section 5.6 shows obvious similarity. In Section 6.6.2, it has been shown that theory TSP(A) allows a finite guarded recursive specification of the stack. Therefore, it may come as a surprise that there is no finite guarded recursive specification for the queue over the signature of theory TCP(A, \(\gamma\)) when communication is restricted to hand-shaking communication, which is an extension of the signature of TSP(A). The proof of this fact is outside the scope of this text. The interested reader is referred to (Baeten & Bergstra, 1988). Exercise 7.7.10 shows that the queue is finitely definable over TCP(A, \(\gamma\)) when arbitrary communication is allowed, showing that the restriction to hand-shaking in the above is essential.

Another interesting aspect is that some extensions of theory TCP(A, \(\gamma\)) are more expressive than the basic theory TCP(A, \(\gamma\)) itself when considering finite guarded recursion. It turns out that there is a finite guarded recursive specification for the queue in this basic theory BCP\(_{rec}\)(A, \(\gamma\)) with handshaking communication extended with renaming operators (see Section 6.7), as the following shows. That is, the queue is finitely definable over theory (BCP + HA + RN)(A, \(\gamma\)). The specification assumes the standard communication function \(\gamma_S\) of Definition 7.3.1.

Consider two renaming functions f, g : A -> A. For all data elements d in D, f(o!d) = l!d, and f leaves all other atomic actions unchanged; g(l?d) = o!d, for each d in D, and g leaves all other atomic actions unchanged. Consider the following recursive specification with variables Queue2 and Z, with H = {l!d, l?d | d in D}:
Queue2 = 1 + \(\sum_{d \in D} l?d.\rho_k(\delta_M(\rho_f(Queue2) \| o!d.Z),\)
Z = 1 + \(\sum_{d \in D} l!d.Z.\)

The proposition below proves that ((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) Queue1 = Queue2. In order to gain some more intuition about the specification of Queue2, consider the following. An unbounded queue can be imagined as a one-element buffer connected to an unbounded (sub)queue. Although this may seem strange at a first glance, it does work. The fact that the queue is unbounded is crucial. The first element put into the queue (through an l?d action) is put into the one-place buffer; all following elements are put into the sub-queue. The output port of the subqueue is some internal port l (which explains the renaming via function f of the recursive occurrence of Queue2 in the specification). This port is watched over by a guard Z, that becomes activated only if the one-element buffer is emptied (through an o!d action). By encapsulating isolated communication actions over the internal port l and renaming successful communications over this internal port to old actions, this guard makes sure that the elements of the subqueue are forwarded to the outside world over port o as old actions in the right order. Of course, the subqueue is itself again built from a one-element buffer and a subqueue ..., see Figure 7.6.

![](img/619ff34883e27f18a1edbc94b2635249_250_0.png)

Fig. 7.6. The intuition behind the specification of Queue2.

### Proposition 7.7.4 (Queues)

((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) Queue1 = Queue2.

Proof By RSP, it is enough to show that process Queue2 is a solution of the recursive specification of Queue1. In order to do so, it is necessary to find an expression in terms of Queue2 for each variable Q_sigma (with sigma in D*) in the specification of Queue1. These expressions are defined inductively as follows.

Expressions R_sigma^n, for each n in N and each sigma in D*, are defined by induction on n. So, first of all, the expressions R_sigma^0 are defined, by induction on sigma:

R_sigma^0 = Queue2, and, for all sigma in D*, d in D,
R_sigma d^0 = \rho_k(\delta_P(\rho_f(R_sigma^0) \| o!d.Z)).

Next, given the expressions R_sigma^n, for all n in N and sigma in D*, expressions R_sigma^(n+1) are defined as follows:

R_sigma^(n+1) = \rho_H(\delta_H(\rho_f(R_sigma^n) \| Z)).

Using the equations in the specification for Queue2, the following can be derived, for each n in N and each d in D, sigma in D*:

(BCP + HA + RN)\(_{rec}\)(A, \(\gamma\)) \(\vdash\)
R_epsilon^n = 1 + \sum_{d \in D} l?d.R_d^n,
R_sigma d^n = o!d.R_sigma d^(n+1) + \sum_{e \in D} l?e.R_sigma de^n.

Following the reasoning in Example 5.5.13 (Recursion principle RSP), it can be inferred that ((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) R_sigma^n = Q_sigma for all n \in \mathbf{N}, \sigma \in D^*, and so in particular ((\text{BCP} + \text{HA} + \text{RN})_{\text{rec}} + \text{RSP})(A, \gamma) \vdash Queue2 = R_\epsilon^0 = Q_\epsilon = Queue1. \square

### Exercises

- **7.7.1** Develop theory TCP(A, \(\gamma\)). That is, prove elimination and conservation results, and give a term model proving soundness and ground-completeness.

- **7.7.2** Prove Theorem 7.7.1 (Standard concurrency).

- **7.7.3** Prove that the following identities can be derived from TCP(A, \(\gamma\)):
  (a) \(x \| 0 = x : 0\);
  (b) \(x \| y = 0 : x . 0 \| y = (x \| y) . 0\);
  (c) \(x \| y \| 0 = x . 0 \| y = (x \| y) . 0\) .

- **7.7.4** Prove that, for all closed TCP(A, \(\theta\))-terms p and actions \(a \in A\), TCP(A, \(\theta\)) \(\vdash p.a.1 \| a.1 = (p \| a.1) \cdot a.1\).
(Note that this equality expresses a property about the free merge (i.e., without communication) and its interaction with sequential composition. It cannot be derived from the other axioms of TCP(A, \(\theta\)) for arbitrary open terms, not even in the presence of the Free-Merge Axiom FMA of Table 7.2. This is similar to the earlier results obtained for the Axioms of Standard Concurrency. A consequence of this result is that (TCP + FMA)(A, \(\theta\)) is not \(\omega\)-complete (see Section 2.3).)

- **7.7.5** Consider Example 7.7.2 (CSP parallel composition and communication). Show that the given equality \(b.a.b.a.1 \|_{S}^{C} a.c.1 = b.a.(b.c.0 + c.b.0)\) can be derived from the theory (TCP + RN)(A, \(\gamma\)) extended with the defining axiom for CSP parallel composition.

- **7.7.6** Consider the so-called laws of CSP in (Hoare, 1985). Which of the laws concerning parallel composition can be derived in the theory (TCP + RN)(A, \(\gamma\)) extended with the defining axiom for CSP parallel composition in Example 7.7.2 (CSP parallel composition and communication)?

- **7.7.7** Consider a vending machine K, where coffee costs 35 cents. Three coins, of 10, 10, and 5 cents, need to be inserted (in arbitrary order) and then coffee is dispensed. Describe K by means of a recursive equation, using the merge operator without communication.

- **7.7.8** Sketch the transition system of the queue for the case D = {0, 1}.

- **7.7.9** Derive the recursive specification for the expressions \(R_d^Q\) given in the proof of Proposition 7.7.4 (Queues) from the equations of the specification for Queue2.

- **7.7.10** The queue is finitely definable over theory BCP(A, \(\gamma\)) when non-binary communication is allowed. Suppose there are actions k(d), m(d) \(\in\) A (for d \(\in\) D) such that \(\gamma(o(d), k(d)) = m(d)\) and \(\gamma(m(d), k(d)) = o(d)\); let H = {o(d), m(d), k(d) | d \(\in\) D} and K = {m(d), k(d) | d \(\in\) D}. Show that the queue can be defined by the following recursive specification:

```
Queue3 = 1 + \sum_{d \in D} i?d.\delta_K(Z \parallel \delta_H(Queue3 \parallel m(d).Z)),
Z = 1 + \sum_{d \in D} k(d).Z.
```

## 7.8 Specifying the Alternating-Bit Protocol

This section presents a more elaborate example of an algebraic specification, namely the specification of a communication protocol. This protocol is often referred to as the Alternating-Bit Protocol in the literature. It concerns the transmission of data through an unreliable channel in such a way that - despite the unreliability - no information will get lost. The communication network used in the example is shown in Figure 7.7.

![](img/619ff34883e27f18a1edbc94b2635249_252_0.png)

Fig. 7.7. The Alternating-Bit Protocol: communication network.

The following describes the components of this network. In Figure 7.7, S is the sender, sending data elements d \(\in\) D, with D a finite data domain, to the receiver R via the unreliable channel K. After having received a certain data element, R will send an acknowledgement to S via channel L which is unreliable as well. (In practice, K and L are usually physically the same medium.) The problem now is to define processes S and R such that no information will get lost; that is, the behavior of the entire process, apart from the communications at the internal ports sk, kr, rl, and ls, satisfies the equation

```
Buf1_io = 1 + \sum_{d \in D} i?d.o!d.Buf1_io.
```

i.e., the process behaves externally as a one-place buffer with input i and output o (see Section 7.6).

A solution can be formulated as follows. The sender S reads a datum d at port i and passes on a sequence d0, d0, d0, ... of copies of this datum with an appended bit 0 to K until an acknowledgement 0 is received at port ls. Then,
