# A constructive proof of the general Lovász Local Lemma

Robin A. Moser*
Institute for Theoretical Computer Science
Department of Computer Science
ETH Zürich, 8092 Zürich, Switzerland
robin.moser@inf.ethz.ch

Gábor Tardos†
School of Computing Science
Simon Fraser University
Burnaby, BC, Canada
and
Rényi Institute
Budapest, Hungary
tardos@cs.sfu.ca

May 2009

# Abstract

The Lovász Local Lemma [17] is a powerful tool to non-constructively prove the existence of combinatorial objects meeting a prescribed collection of criteria. In his breakthrough paper [Be91], Beck demonstrated that a constructive variant can be given under certain more restrictive conditions. Simplifications of his procedure and relaxations of its restrictions were subsequently exhibited in several publications [Al69, MR98, CS00, Mos06, ST06, Mos08]. In [Mos09], a constructive proof was presented that works under negligible restrictions, formulated in terms of the Bounded Occurrence Satisfiability problem. In the present paper, we reformulate and improve upon these findings so as to directly apply to almost all known applications of the general Local Lemma.

Key Words and Phrases. Lovász Local Lemma, constructive proof, parallelization.

# 1 Introduction

Let $\mathcal{A}$ be a finite collection of mutually independent events in a probability space. The probability that none of these events happens is exactly $\prod_{A \in \mathcal{A}}(1 - \Pr[A])$. In particular, this probability is positive whenever no event in $\mathcal{A}$ has probability 1. László Lovász’s famous Local Lemma [Lov75] allows for limited dependence among the events, but still concludes that with positive probability none of the events happen if the individual events have bounded probability. Here is the lemma in a very general form.

**Theorem 1.1.** [17] Let $\mathcal{A}$ be a finite set of events in a probability space. For $A \in \mathcal{A}$ let $\Gamma(A)$ be a subset of $\mathcal{A}$ satisfying that $A$ is independent from the collection of events $A \setminus (\{A\} \cup \Gamma(A))$. If there exists an assignment of reals $x : A \rightarrow (0, 1)$ such that

```
\(\forall A \in \mathcal{A} : \Pr[A] \le x(A) \prod_{B \in \Gamma(A)} (1 - x(B)),\)
```

then the probability of avoiding all events in $\mathcal{A}$ is at least $\prod_{A \in \mathcal{A}}(1 - x(A))$, in particular it is positive.

*Research is supported by the SNF Grant 200021-118001/1
†Supported by NSERC grant 329527, and by OTKA grants T-046234, AT-048826 and NK-62321