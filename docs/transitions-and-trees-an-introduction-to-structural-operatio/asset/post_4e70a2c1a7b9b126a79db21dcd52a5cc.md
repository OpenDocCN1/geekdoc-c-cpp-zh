
We need to deal with this phenomenon, which is known as *scope intrusion*. Our solution is to *rename* the bound occurrence of $b$ to another, different name that will eliminate the confusion. Notice the similarity to the treatment of name clashes in the treatment of call-by-name in Section 7.5. If we rename the bound $b$ to $d$, which does not occur anywhere in (8.2) and therefore is a *fresh name*, we get

$$ \underbrace{x(y).(\bar{y}z.\mathbf{0} \mid b(w).\mathbf{0})}_{P_1} \mid \underbrace{(\nu d)\bar{d}d.\mathbf{0}}_{P_2}. \quad (8.4) $$

After a communication along the channel named $x$, the resulting process is

$$ (\nu d)(\bar{d}z.\mathbf{0} \mid b(w).\mathbf{0}), \quad (8.5) $$

which cannot perform a communication. This systematic renaming of bound names is called *alpha-conversion*. We return to this in Chapter 12, where we introduce the same notion in our treatment of the $\lambda$-calculus (which is where the notion originally arose). If process $P_1$ can be obtained from process $P_2$ by a systematic renaming of some bound names (maybe none at all), we write $P_1 \equiv_\alpha P_2$.

## 8.6.5 Structural congruence

We introduce a notion of structural congruence in Table 8.6. This is not a behavioural equivalence; rather, as the name suggests, its purpose is to define which processes have ‘the same structure’.

The first rule, [ALPHA_STR], describes that alpha-convertible processes must be thought of as having the same structure.

Taken together, axioms [PAR-COMMUTE_STR] and [PAR-ASSOC_STR] tell us that the order of parallel composition does not matter, and [PAR-ABSORB_STR] tells us that empty parallel components do not matter.

From the point of view of algebra, these three axioms tell us that the set of processes form a *commutative semigroup with absorption* under parallel composition, where $\equiv$ is used to identify terms. From the point of view of parallel programming, the three axioms tell us that a process can be regarded as a ‘solution’ of ‘molecules’ analogous to the way in which a parallel system is viewed in the Chemical Abstract Machine (Berry and Boudol, 1992).

The axioms [RES-ABSORB_STR] and [RES-COMMUTE_STR] tell us that restrictions over empty processes can be omitted and that the order of successive restrictions will not matter.

Two central axioms are [REPLICATE_STR] and [EXTEND_STR]. The replication rule [REPLICATE_STR] tells us that a replicated process $!P$ should be regarded

| Rule | Expression |
| :--- | :--- |
| [ALPHA_STR] | $\frac{P_1 =_a P_2}{P_1 \equiv P_2}$ |
| [PAR-COMMUTE_STR] | $P_1 \mid P_2 \equiv P_2 \mid P_1$ |
| [PAR-ASSOC_STR] | $P_1 \mid (P_2 \mid P_3) \equiv (P_1 \mid P_2) \mid P_3$ |
| [PAR-ABSORB_STR] | $P_1 \mid \mathbf{0} \equiv P_1$ |
| [RES-ABSORB_STR] | $(\nu x)\mathbf{0} \equiv \mathbf{0}$ |
| [RES-COMMUTE_STR] | $(\nu x)(\nu y)P \equiv (\nu y)(\nu x)P$ |
| [RES-IF_STR] | $(\nu x)(\text{if } x = y \text{ then } P_1) \equiv \text{if } x = y \text{ then } (\nu x)P_1$, if $x \neq y$ |
| [RES-IFNOT_STR] | $(\nu x)(\text{if } x \neq y \text{ then } P_1) \equiv \text{if } x \neq y \text{ then } (\nu x)P_1$, if $x \neq y$ |
| [REPLICATE_STR] | $!P_1 \equiv P_1 \mid !P_1$ |
| [EXTEND_STR] | $((\nu x)P_1) \mid P_2 \equiv (\nu x)(P_1 \mid P_2)$ if $x \notin \text{fn}(P_2)$ |
| [REFLEX_STR] | $P_1 \equiv P_1$ |
| [SYMM_STR] | $\frac{P_1 \equiv P_2}{P_2 \equiv P_1}$ |
| [TRANS_STR] | $\frac{P_1 \equiv P_2 \quad P_2 \equiv P_3}{P_1 \equiv P_3}$ |
| [MATCH-CONG_STR] | $\frac{P_1 \equiv P_1'}{\text{if } x = y \text{ then } P_1 \equiv \text{if } x = y \text{ then } P_1'}$ |
| [MISMATCH-CONG_STR] | $\frac{P_1 \equiv P_1'}{\text{if } x \neq y \text{ then } P_1 \equiv \text{if } x \neq y \text{ then } P_1'}$ |
| [PAR-CONG_STR] | $\frac{P_1 \equiv P_2}{P \mid P_1 \equiv P \mid P_2}$ |
| [NEW-CONG_STR] | $\frac{P_1 \equiv P_2}{(\nu x)P_1 \equiv (\nu x)P_2}$ |
| [REPLICATE-CONG_STR] | $\frac{P_1 \equiv P_2}{!P_1 \equiv !P_2}$ |

as the same as the process $P \mid !P$, where an occurrence of $P$ exists as a separate parallel component. [EXTEND_STR] tells us that the scope of a bound name can be extended without causing any harm. The rest of the rules define closure properties of $\equiv$. The rules [REFLEX_STR], [SYMM_STR] and [TRANS_STR] express that structural congruence is an equivalence relation (Definition 2.16), and, taken together, the remaining rules (from [PAR-CONG_STR] onwards) express that structural congruence is a congruence relation for parallel composition, restriction and replication, i.e. is preserved by these constructs of the $\pi$-calculus.

## 8.6.6 Semantics

We now have everything necessary to present a semantics of the $\pi$-calculus. In fact, we present two semantics, a reduction semantics, which is simple but cannot describe communication capabilities, and a labelled semantics as seen elsewhere in this chapter.

In both of our semantics, we write $P\{y/x\}$ for $P$, where all free occurrences of the name $x$ have been substituted by the name $y$ in such a way that no name clashes between free and bound occurrences of $y$ occur.

**Problem 8.14** Give an inductive definition of the substitution operation $P\{y/x\}$.

### A reduction semantics

In the reduction semantics, configurations are just process terms from **Proc**. Transitions are of the form $P \rightarrow P'$, and we call such a transition a *reduction*.

The rules of Table 8.7 define the reduction relation. [COMMRED] tells us that, in a communication on channel $z$, the output name $y$ is received and the input name $x$ instantiated to it. [PARRED] tells us that, if a parallel component can reduce, then so can the entire system. [RESRED] tells us that reductions are allowed within the scope of a name. The rules [MATCHRED] and [MISMATCHRED] describe when a conditional process can proceed. Finally, [STRRED] tells us that processes that have the same structure also have the same reductions. It is the use of [STRRED] together with the axiom [EXTEND_STR] that will allow us to describe scope extrusion.

It is now easy to explain the behaviour of the process (8.1). First, since $a \notin \text{fn}((\nu d)x(z).\overline{z}d.0)$, we can use [EXTEND_STR] and then [SYMM_STR] and [PAR-CONG_STR] to get

$(\nu a)(\overline{a}a.0 \mid a(w).\overline{w}e.0) \mid (\nu d)x(z).\overline{z}d.0 \equiv (\nu a)(\overline{a}a.0 \mid (\nu d)x(z).\overline{z}d.0 \mid a(w).\overline{w}e.0).$

| Rule | Expression |
| :--- | :--- |
| [COMMRED] | \(\overline{z}y.P_1 \mid z(x).P_2 \rightarrow P_1 \mid P_2\{y/x\}\) |
| [PARRED] | \(\frac{P_1 \rightarrow P'_1}{P_1 \mid P \rightarrow P'_1 \mid P}\) |
| [RESRED] | \(\frac{P_1 \rightarrow P'_1}{(\nu x)P_1 \rightarrow (\nu x)P'_1}\) |
| [STRRED] | \(\frac{P_1 \equiv Q_1 \quad Q_1 \rightarrow Q'_1 \quad Q'_1 \equiv P'_1}{P_1 \rightarrow P'_1}\) |
| [MATCHRED] | \(\text{if } x=x \text{ then } P_1 \rightarrow P_1\) |
| [MISMATCHRED] | \(\text{if } x \neq y \text{ then } P_1 \rightarrow P_1\) |

### Table 8.7 Rules of the reduction semantics of the \(\pi\)-calculus

We then use [EXTEND_STR] again to get

\((\nu a)(\overline{a}a.\mathbf{0} \mid (\nu x)(\nu z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}) \equiv (\nu a)(\nu d)(\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0})\).

Note that we have now pushed the restrictions as far outwards as possible. By [COMMRED] we can then get that $\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \rightarrow \mathbf{0} \mid (\overline{z}d.\mathbf{0})\{a/z\} \equiv \overline{a}d.\mathbf{0}$. But then, by [PARRED], we have

$\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0} \rightarrow \overline{a}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}$

and we now apply [RESRED] twice to get

$(\nu a)(\nu d)(\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}) \rightarrow (\nu a)(\nu d)(\overline{a}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0})$.

**Problem 8.15** Find the next reduction step using the definitions in Tables 8.6 and 8.7.

### A labelled semantics

Our labelled semantics also has configurations that are process terms from **Proc**. The labels must now describe communication capabilities, so the set of labels is given by the formation rules

\(\alpha ::= \tau \mid \overline{a}x \mid a(x) \mid \overline{a}\nu x\).
