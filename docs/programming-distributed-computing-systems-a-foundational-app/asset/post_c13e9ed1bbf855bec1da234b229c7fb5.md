

before communication takes place and exit the channel after communication. The restriction that communication has to be localized to an ambient is similar to the local communication advocated by the join calculus, presented in chapter 5. All processes, as well as ambients representing channels, will be assumed to coexist at the top level of the ambient hierarchy.

Following is a possible encoding:

```
channel c ≜ c![ ]
c(x).P ≜ mv in c.(x).mv out c.P
cā ≜ mv in c.(a).
```

These definitions satisfy the expected π calculus reduction c(x).P | cā → P{a/x}, assuming the presence of a channel c as follows:

```
c(x).P | cā | channel c
≜ mv in c.(x).mv out c.P | mv in c.(a) | c![ ]
→* c![ ](x).mv out c.P | (a)
→* c![mv out c.P(a/x)]
→* P{a/x} | c![ ]
≜ P{a/x} | channel c.
```

The new channel operator in the π calculus, (νc)P, has to restrict the scope of the channel name c to P. This can be accomplished with the restriction operator in the ambient calculus as follows:

```
[[(νc)P]] ≜ (νc)c![ ] | [[P]].
```

We do not need to create ambients representing input-bound variables in the π calculus, such as x in the preceding example, since variable substitution during communication eliminates all free occurrences of these variables, so they cannot be directly used for communication, as in P{a/x} in the example. Furthermore, we already create an ambient for restriction-bound variables during translation from π calculus to ambient calculus, as shown in the definition of the restriction operator. Therefore, since variables in the π calculus can be bound only by the new channel and the input primitives, we only need to consider free variables in a π calculus expression, in order to create appropriate channels for communication.

Following is the full asynchronous \(\pi\) calculus encoding, where a \(\pi\) calculus expression \(P\) is translated as \(\llbracket P \rrbracket_{\mu(\pi)}\):

```
\(\llbracket P \rrbracket_S \triangleq \llbracket S \rrbracket \llbracket P \rrbracket\)
\(\llbracket \{c_1, \dots, c_n\} \rrbracket \triangleq c_1^\dagger[1] \mid \dots \mid c_n^\dagger[1]\)
\(\llbracket (\nu c)P \rrbracket \triangleq (\nu c)(c^\dagger[1] \mid \llbracket P \rrbracket)\)
\(\llbracket \mathbf{0} \rrbracket \triangleq 0\)
\(\llbracket P \mid Q \rrbracket \triangleq \llbracket P \rrbracket \mid \llbracket Q \rrbracket\)
\(\llbracket !P \rrbracket \triangleq !\llbracket P \rrbracket\)
\(\llbracket c(x).P \rrbracket \triangleq \text{mv in } c.(x).\text{mv out } c.\llbracket P \rrbracket\)
\(\llbracket \bar{c}\bar{a} \rrbracket \triangleq \text{mv in } c.(a).\)
```

Since it is possible to encode the choice-free synchronous \(\pi\) calculus and the \(\lambda\) calculus in the asynchronous \(\pi\) calculus, then these calculi can also be indirectly encoded by the ambient calculus (Cardelli and Gordon, 2000).

### 7.2.5 Summary

Figure 7.3 summarizes the minimum demonstrated expressive power of the different concurrency models we have studied in this part of the book.

## 7.3 Semantic Properties

In this section, we will study semantic properties of the different models of concurrent, distributed, and mobile computation. In particular, we will comparatively look at unbounded concurrency, composability, fairness, distribution, and mobility.

| Model | Illustrated Expressive Power |
|---|---|
| \(\pi\) calculus | \(\lambda\) calculus |
| Actors | \(\lambda\) calculus |
| Join Calculus | \(\lambda\) calculus |
| Mobile Ambients | \(\pi\) calculus |

Figure 7.3 Expressive power of different concurrency models.

### 7.3.1 Unbounded Concurrency

One of the key differences between earlier models of concurrency—such as Petri nets, calculus of communicating systems (CCS), or communicating sequential processes (CSP)—and more recent ones is the latter’s ability to model unbounded concurrency. As discussed in section 7.2.1, unbounded concurrency is a prerequisite to model nonlinear lambda calculus expressions, including recursive computation.

The pi calculus provides unbounded concurrency through the replication operator, !. For example, the expression

```
!x
```

represents a process that can write infinitely often name x over channel c.

The actor model uses the new primitive to create new concurrency units. Combined with recursion in the lambda calculus, it can create infinitely many actors. For example, the actor program

```
let r = rec (\b.lm.
    seq( send(new(b), m),
         ready(b)))
in send(new(r), nil)
```

lets r represent a reproductive program that upon message reception creates another reproductive actor and forwards the message indefinitely.

The join calculus allows for unbounded concurrency by using recursive reaction rules. For example, the expression

```
def r () > c (x) | r () in r ()
```

creates infinitely many replicas of the atom c (x) in the multiset of molecules of the corresponding chemical abstract machine.

The ambient calculus, similarly to the pi calculus, supports unbounded concurrency through a replication operator, !. For example, the expression

```
!n[]
```

creates infinitely many ambients named n.

Figure 7.4 summarizes the key operators for unbounded concurrency in the different concurrency models we have studied in this part of the book.

### 7.3.2 Composability

Composability is the ability to compose larger more complex systems from smaller simpler ones. A key desirable aspect is that reasoning be modular, that is, properties of the smaller systems should continue to hold after composition. How the smaller systems interact with each other is also of paramount importance.

| Model | Operator | Example |
| :--- | :--- | :--- |
| \(\pi\) calculus | ! | !\(\bar{x}\) |
| Actors | rec, new | rec(\(\lambda b.\lambda m.\text{seq}(\text{send}(\text{new}(b), m), \text{ready}(b))\)) |
| Join calculus | \(\triangleright\) | def \(r \triangleright c\langle x \rangle \{ r \} \text{ in } r \langle \rangle\) |
| Mobile ambients | ! | !n[] |

Figure 7.4 Unbounded concurrency operators in different concurrency models.

In the \(\pi\) calculus, composability is supported directly by using the process composition operator \(|\). For example, the expression

```
\(\bar{c}x.P \mid d(y).Q\)
```

represents the concurrent composition of two otherwise independent processes, assuming that their free name sets are disjoint, i.e., \(\text{fn}(P) \cap \text{fn}(Q) = \emptyset\).

More interestingly, though, we can compose systems that can then communicate through channels whose names are free. For example, the composition

```
\(\bar{c}x.P \mid c(y).Q\)
```

generally enables the interaction

```
\(\longrightarrow^P Q \mid x(y).\)
```

However, \(\alpha\) renaming has to be used when composing systems that can lead to name collisions. For example, consider \(P = 0\) and \(Q = c(x).\bar{x}y\); then

```
\(\bar{c}x \mid c(y).c(x).\bar{x}y\)
```

cannot evolve to

```
\(c(x).\bar{x}y\)
```

because the precondition \(\text{bn}(\alpha) \cap \text{fn}(Q) = \emptyset\) of the PAR rule in the \(\pi\) calculus operational semantics would not be satisfied (see figure 3.6). Therefore, we must first \(\alpha\)-rename \(Q\) to get \(c(x').\bar{x'}y\), and we can then proceed with the derivation:

```
\(\bar{c}x \mid c(y).c(x').\bar{x'}y\)
```

```
\(\longrightarrow c(x').\bar{x'}y\)
```

where the \(x\) in the original first process component remains free.

In the actor model presented in chapter 4, we chose not to present support for composability of actor configurations. However, Agha, Mason, Smith, and Talcott present a model for open distributed systems (Agha et al., 1997), where actor configurations explicitly model the interface with their environment as a set of names for receptionists, \(\rho\), and a set of names for external actors, \(\chi\), as follows:

```
\((\alpha \mid \mu)_\chi^\rho,\)
```

with the following syntactic restrictions:

- 1. \(\rho \subseteq dom(\alpha), dom(\alpha) \cap \chi = \emptyset\).
- 2. If \(a \in dom(\alpha)\), then \(frv(\alpha(a)) \subseteq dom(\alpha) \cup \chi\).
- 3. If \((a \Leftarrow v) \in \mu\), then \(frv(a) \cup frv(v) \subseteq dom(\alpha) \cup \chi\).

The actor operational semantics (in figure 4.6) is extended with two rules for interaction with the environment:

```
\(\frac{a \in \chi}{(\alpha \mid \{(a \Leftarrow v)\} \uplus \mu)_\chi^\rho \xrightarrow{\text{out}_a[v]} (\alpha \mid \mu)_\chi^{\rho \cup (frv(v) \cap dom(\alpha))}}\)

\(\frac{a \in \rho \quad frv(v) \cap dom(\alpha) \subseteq \rho}{(\alpha \mid \mu)_\chi^\rho \xrightarrow{\text{in}_a[v]} (\alpha \mid \{(a \Leftarrow v)\} \uplus \mu)_\chi^{\rho \cup (frv(v) - dom(\alpha))}}\)
```

Two actor configurations

```
\(\kappa = (\alpha \mid \mu)_\chi^\rho\)
```

and

```
\(\kappa' = (\alpha' \mid \mu')_{\chi'}^{\rho'}\)
```

are composable only if:

- 1. \(dom(\alpha) \cap dom(\alpha') = \emptyset\),
- 2. \(\chi \cap dom(\alpha') \subseteq \rho'\), and
- 3. \(\chi' \cap dom(\alpha) \subseteq \rho\).

The actor configuration composition \(\kappa \mid \kappa'\) is defined as

```
\((\alpha \cup \alpha' \mid \mu \uplus \mu')_{(\chi \cup \chi') - (\rho \cup \rho')}^{\rho \cup \rho'}\)
```

Agha, Mason, Smith, and Talcott show that actor configuration composition is associative and commutative with \(\kappa_\emptyset = (\emptyset \mid \emptyset)_\emptyset^\emptyset\) as the identity configuration:

