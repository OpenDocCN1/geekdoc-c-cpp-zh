
Between CCS and CSP, there is some debate concerning the nature of alternative composition. Some say the + of CCS is difficult to understand (exemplified by the philosophical discussion on 'the weather of Milner'), and CSP proposes to distinguish between internal and external non-determinism, using two separate operators; see also (Hennessy, 1988a).

## Some other process theories

Around 1980, concurrency theory and in particular process theory is a vibrant field with a lot of activity world wide. There is research on Petri nets, partially ordered traces, and temporal logic, among others. Other process theories are trace theory and the invariants calculus. In particular, there is the metric approach by De Bakker and Zucker (De Bakker & Zucker, 1982a; De Bakker & Zucker, 1982b). It has a notion of distance between processes: processes that do not differ in behavior before the n-th step have a distance of at most 2^-n. This turns the domain of processes into a metric space, that can be completed. Recursive equations allow to specify unbounded process behavior. In the metric approach by De Bakker and Zucker, solutions to an important class of recursive equations, so-called guarded recursive equations, exist by application of Banach's fixed point theorem. This result later influenced the development of process algebra, in particular the development of ACF.

## ACP

Jan Bergstra and Jan Willem Klop started to work in 1982 on a question of De Bakker's as to what can be said about solutions of unguarded recursive equations. As a result, they wrote the paper (Bergstra & Klop, 1982). In this paper, the phrase 'process algebra' is used for the first time, with exactly the two meanings given in the first part of this chapter. The paper defines a process algebra with alternative, sequential, and parallel composition, but without communication. A model was established based on projective sequences, meaning that a process is given by a sequence of approximations by finite terms, and in this model, it is established that all recursive equations, both finite and unguarded, have a solution. In adapted form, this paper was later published as (Bergstra & Klop, 1992). In (Bergstra & Klop, 1984a), this process algebra, called PA, for Process Algebra, was extended with communication to yield the theory ACP, the Algebra of Communicating Processes. Textbooks on ACP are (Baeten & Weijland, 1990; Fokkink, 2000).

### 1.3 History

Comparing the three most well-known process algebras to date, CCS, CSP, and ACP, it can be concluded that there is a considerable amount of work and applications realized in all three of them. In that sense, there seem to be no fundamental differences between the theories with respect to the range of applications. Historically, CCS was the first with a complete theory. Compared to the other two, CSP has the least distinguishing equational theory. More than the other two, ACP emphasizes the algebraic aspect: there is an equational theory with a range of semantic models. Also, ACP has the most general communication scheme: in CCS, communication is combined with abstraction, and also CSP has a restricted communication scheme.

## Further developments

The development of CCS, CSP, and ACP was followed by the development of other process algebras, such as SCCS (Milner, 1983), CIRCAL (Milne, 1983), MEIJE (Austry & Boudol, 1984), and the process algebra of Hennessy (Hennessy, 1988a). Moreover, many process algebras were extended with extra features, such as timing or probabilities. A number of these extensions are also addressed in this book.

Over the years, many process algebras have been developed, each making its own set of choices in the different possibilities. The reader may wonder whether this is something to be lamented. In (Baeten et al., 1991), it is argued that this is actually a good thing, as long as there is a good exchange of information between the different research groups, as each different process algebra has its own set of advantages and disadvantages. The theoretical framework developed in this book is generic, in the sense that most features found in other process algebras can be defined in it. Throughout the book, it is indicated how this can be achieved.

## This book

This book follows the ACP approach in its emphasis on algebra. The main difference with the theory set out in (Bergstra & Klop, 1984a; Baeten & Weijland, 1990) is that successful termination is integrated in the theory almost from the beginning. As set out in (Baeten, 2003), this leads to some other changes in the theory. The basic theory starts with a prefixing operator as in CCS and CSP, and adds the sequential-composition operator, which is a basic operator in ACP, in a later chapter.

This book arose as a complete and thorough revision of the book (Baeten & Weijland, 1990). Although many changes have occurred, the approach and methodology remain the same. Also some parts of the text have remained almost unchanged. The book has been updated in many places to reflect the latest developments, making it the most complete and in-depth account of the state-of-the-art in process algebra at the time of writing.

## Bibliographical remark

The historic overview of this section first appeared in (Baeten, 2005).

## Preliminaries

### 2.1 Introduction

This second chapter introduces the basic concepts and notations related to equational theories, algebras, and term rewriting systems that are needed for the remainder of the book. Throughout the book, standard mathematical notations are used, in particular from set theory. Notation $\mathbf{N} = \{0, 1, 2, \dots\}$ denotes the natural numbers.

### 2.2 Equational theories

A central notion of this book is the notion of an equational theory. An equational theory is a signature (defining a 'language') together with a set of equations over this signature (the basic laws). Every process algebra in this book is presented as a model of an equational theory, as outlined in the previous chapter.

### Definition 2.2.1 (Signature)

A signature $\Sigma$ is a set of constant and function symbols with their arities.

The objects in a signature are called constant and function symbols. The reason for doing so is to distinguish between these purely formal objects and the 'real' constants and functions they are meant to represent. In Section 2.3, where interpretations of equational theories are discussed, this point is elaborated further. Note that a constant symbol can also be seen as a function symbol of arity zero.

### Example 2.2.2 (Signature)

As an example, consider the signature $\Sigma_1$ consisting of the constant symbol 0, the unary function symbol s, and the binary function symbols a and m.

### Definition 2.2.3 (Terms)

The set of all terms over a signature \(\Sigma\) and a set of variables \(V\), notation \(T(\Sigma, V)\), is the smallest set that satisfies the following:

- (i) each variable in \(V\) is a term in \(T(\Sigma, V)\);
- (ii) each constant in \(\Sigma\) is a term in \(T(\Sigma, V)\);
- (iii) if \(f\) is an \(n\)-ary function symbol (\(n \ge 1\)) and \(t_1, \dots, t_n\) are terms in \(T(\Sigma, V)\), then \(f(t_1, \dots, t_n)\) is a term in \(T(\Sigma, V)\).

In this book, it is always assumed that there are as many variables as needed. Therefore, often, the set of variables is omitted from the notation \(T(\Sigma, V)\), yielding the notation \(T(\Sigma)\) for all the terms over signature \(\Sigma\). As a shorthand, terms over some signature \(\Sigma\) are also referred to as \(\Sigma\)-terms. A term that does not contain variables is called a _closed_ or _ground_ term. The set of all closed terms over signature \(\Sigma\) is denoted \(\mathcal{C}(\Sigma)\). To emphasize that arbitrary terms in \(T(\Sigma)\) may contain variables, they are often referred to as _open_ terms. Syntactical identity of terms is denoted by \(\equiv\).

### Definition 2.2.4 (Equational theory)

An equational theory is a tuple \((\Sigma, E)\), where \(\Sigma\) is a signature and \(E\) is a set of equations of the form \(s = t\) where \(s\) and \(t\) are terms over this signature (\(s, t \in T(\Sigma)\)). The equations of an equational theory are often referred to as _axioms_.

### Example 2.2.5 (Equational theory)

Table 2.1 gives equational theory \(T_1 = (\Sigma_1, E_1)\), where \(\Sigma_1\) is the signature of Example 2.2.2. The first entry of Table 2.1 lists the constant and function symbols in signature \(\Sigma_1\). The second entry of the table introduces a number of variables and lists the equations in \(E_1\). In this case, the equations of the equational theory contain variables \(x\) and \(y\). It is assumed that variables can always be distinguished from the symbols of the signature. The equations have been given names to facilitate future reference. The attentive reader might recognize that the equations conform to the well-known axioms of _Peano arithmetic_, see e.g. (Van Heijenoort, 1967); however, strictly speaking, the symbols in the signature and the equations are still meaningless.

The objective of an equational theory is to describe which terms over the signature of this equational theory are to be considered equal. As the example equational theory shows, the equations of an equational theory often contain variables. When trying to derive equalities from a theory, it is allowed to substitute arbitrary terms for these variables.

### Definition 2.2.6 (Substitution)

Let \(\Sigma\) be a signature and \(V\) a set of variables. A _substitution_ \(\sigma\) is a mapping from \(V\) to \(T(\Sigma, V)\). For any term \(t\) in \(T(\Sigma, V)\),
