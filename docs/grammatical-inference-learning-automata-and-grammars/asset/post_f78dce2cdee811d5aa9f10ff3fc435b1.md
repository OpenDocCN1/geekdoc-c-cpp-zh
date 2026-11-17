
## PART II

## What Does Learning a Language Mean?

> > On ne sait prévoir que des répétitions et comprendre, c'est dégager le quelque chose qui se répète.
> >
> > *Antoine de Saint-Exupéry, Carnets, 1953*

> > Namely, in interesting identification problems, a learner cannot help but make errors due to incomplete knowledge. But, using an 'identification in the limit' guessing rule, a learner can guarantee that he will be wrong only a finite number of times.
> >
> > *E. Mark Gold (Gold, 1967)*

Grammatical inference is concerned with learning language representations from information, which can be text, examples and counter-examples, or anything really that should provide us insight about the elements of the language being sought. If the problem can sometimes be stated in such an informal way and there are many papers presenting heuristics and ideas allowing us to extract some grammar or automaton from all types of information, theoretical properties of convergence of the algorithms are usually desired. This therefore requires more precise definitions.

## 7.1 Introductory discussion

Convergence is defined by not just finding some grammar but the grammar, which means considering that the problem is about searching for a hidden grammar, i.e. one defined a priori, or at least one equivalent to this ideal one. Obviously, in practice, such a hidden grammar may not exist, but the assumption is needed to study the convergence of the algorithms.

Yet, apart from very special cases, the information the learner gets is about the language generated, recognised or represented by the grammar, not about the grammar itself. For instance, it is usually normal to have access to strings produced by a context-free grammar but not to the parses that have produced these strings.

A further point is that there is now experimental evidence that theoretically founded algorithms work better: when competitions for learning automata, grammars or transducers have been won, the common feature is that the winning algorithm was based on some theoretically founded idea, even if tuning with powerful heuristics and careful implementation were also required.

### 7.1.1 The setting

There are some problems whose tractability is of great importance in grammatical inference. We present these problems in the general setting where $\mathcal{L}$ is a language class, $\mathcal{G}$ is a class of representation of objects in this class and $L : \mathcal{G} \rightarrow \mathcal{L}$ is the *naming function*, i.e. $L(G)$ (with $G \in \mathcal{G}$) is the language denoted, accepted, recognised or represented by $G$.

For example, we may be considering regular languages over an alphabet $\Sigma$, and these can be represented by DFAs, NFAs or regular expressions. In this case we would talk about the class $\mathcal{REG}(\Sigma)$ represented by $\mathcal{DFA}(\Sigma), \mathcal{NFA}(\Sigma)$ or $\mathcal{REGEXP}(\Sigma)$. It should be noted that in the above setting the language class is given with reference to some set alphabet $\Sigma$.

### 7.1.2 Some decision problems that are central here

The first problem concerns the fact that given some language class $\mathcal{L}$ and some representation of objects in this class $\mathcal{G}$, the following **membership problem** is decidable:

- Given $w \in \Sigma^*$ and $G \in \mathcal{G}$, is $w \in L(G)$?

For example, if we are working on context-free grammars, since there are parsing algorithms (for example CYK, page 80), the membership problem is, in that case, decidable.

The second problem is the equivalence problem:

- Given $G$ and $G'$ in $\mathcal{G}$, do we have $G \equiv G'$, i.e. $L(G) = L(G')$?

Continuing with the example, it is known that the equivalence problem is undecidable for context-free grammars, whereas it is decidable in the case of finite automata, with an important difference in complexity depending on whether the automaton is deterministic or not.

When we use the term 'decision problems' we should add that we consider these under the point of view of complexity theory, not just of computability. In the above we can think of classes of languages as being the regular languages or the context-free languages, and classes of representations, in turn, as being those of context-free grammars, deterministic finite state automata or regular expressions. The situation of these two decision problems with respect to the main classes of language representations is summarised in Table 7.1.

In each case we denote by $n$ the size of the grammar, measured by the number of states in the case of automata, and measured as the length of the pattern or of the regular expression,

| | Membership problem | Equivalence problem |
|---|---|---|
| DFA($\Sigma$) | $O(m)$ | $O(n \log n)$ |
| NFA($\Sigma$) | $O(n \cdot m)$ | $\mathcal{P}$-space complete |
| REGEXP($\Sigma$) | $O(n \cdot m)$ | $\mathcal{P}$-space complete |
| PATTERNS($\Sigma$) | $\mathcal{NP}$-hard | decidable (if non-erasing) |
| CFG($\Sigma$) | $O(m^3)$ | undecidable |
| LIN($\Sigma$) | $O(m^2)$ | undecidable |

or the number of rules in a context-free grammar, and by m the length of the input string for the membership problem. We discuss these sizes in Section 7.3.1 (page 152). The results hold for an alphabet $\Sigma$ of size at least two and note that the complexities we indicate can be optimised in certain cases. Recall that most classes have been defined in Chapter 4; patterns and pattern languages denoted by PATTERNS ($\Sigma$) are studied in Section 11.3 (page 230).

### 7.1.3 Why we need targets

An attractive notion is that of considering machine learning as a field where good ideas can be tested and lead to algorithms, and where learning is something natural, like for human beings, where only experience will tell if what we have learnt is correct or not. Yet this idea conveys a number of problems:

- (i) What about reproducibility? How do we know that the method or algorithm we have used is in some sense going to reproduce the results in another setting or on another set of data? What conditions does the new setting need for our algorithm to work?
- (ii) If we do use the method/algorithm, it will be on a given set of data, or using some form of knowledge. Have we got enough data/knowledge for us to believe that what we have learnt is meaningful? Suppose, for instance, that the learning algorithm returns a DFA with 1,000,000 states when just a bunch of short strings to learn from. One might consider that something has gone wrong.
- (iii) If someone else comes up with a new method/algorithm, and gets better results over the data we had experimented on, does this mean that his or her method is better? Or does it only mean that it is better on this particular set of data?
- (iv) If we have tried for six months to learn in a particular setting and after six months we have not found anything convincing, should we consider that the task is impossible or that we are the one person incapable of producing a learning algorithm for this task?

None of these questions can reach an entirely convincing answer through benchmarking, if what we are looking for is a generalisable, characterisable method. Thus some form of convergence towards a correct answer needs to be defined and studied. In which case we could hope to answer the previous questions as follows:

- (i) If we have a learning algorithm which, given data complying with conditions C, converges towards a correct answer for any language in L, then we can use C as a bias and state that our algorithm can learn a biased language.
- (ii) We can study the convergence rate of our algorithm and then hope to put some upper or lower bound on the amount of data needed for convergence towards a correct answer to hold.
- (iii) A formal framework allows us to compare methods: which one has the stronger bias? Which one needs the most data to converge?
- (iv) A formal framework allows us to state that some problems are just impossible to solve, or that the quantity and quality of data in a particular setting are insufficient.

The trick we will use is to consider that the problem we are really interested in is not about discovering some rules (that are not necessarily present) that would somehow explain the data, but about identifying some hidden target rules. The first problem then is that there are many learning situations where there is no rule nor language belonging to the intended class (the one we are voluntarily restricting ourselves to) to be found. A typical example is that of natural language: over the years there have been lengthy discussions concerning the question of deciding whether natural language is context-free or not. Therefore, studying the learnability of context-free grammars in an identification situation may seem to be the wrong approach. Another example corresponds to the case where, due to experimental circumstances, the data are corrupted and therefore the target cannot be found, because it would actually be inconsistent with the data. So we have to admit that the hypothesis of a hidden target does have drawbacks.

These criticisms have motivated the introduction of an alternative formalism for convergence where there seems to be no target: the idea is just to induce a grammar from the data in such a way as to minimise some statistical criterion (a measure of the errors to be committed over unseen data, for instance). But again, whether explicitly or implicitly, there is somewhere, hidden, an ideal solution that we can call a target.

We will not debate further here, and we propose a simple idea:

- The issue is not about if there is a hidden grammar to be found or not. The issue is about believing there is: deciding that there is context-free grammar consists of adding the bias and searching for a biased solution.
- If you have decided to learn some particular form of functions or grammars from the data, it is reasonable and necessary to believe there is such a grammar or function to be found.

## 7.2 Identification in the limit and variants

We follow lines close to complexity theory, which is a field where reductions are a powerful tool allowing us to reduce one problem to another, which means that solutions for one problem can be used to solve another one in a systematic way.
