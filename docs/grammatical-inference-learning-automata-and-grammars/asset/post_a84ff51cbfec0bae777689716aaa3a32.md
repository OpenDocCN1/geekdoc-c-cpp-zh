
queries in polynomial time but depending on the size of the associated DFA (Yokomori, 1994). Juan-Manuel Vilar extends queries to translation tasks in (Vilar, 1996), and Oded Maler and Amir Pnueli (Maler & Pnueli, 1991) learn Büchi automata from queries over infinite strings.

A recent idea is that of combining membership queries and equivalence queries in some way. Correction queries (Beccara-Bonache, Birié & Horia Dediu, 2005, Beccara-Bonache, Horia Dediu & Trincau, 2006) correspond to strings that the learner hypothesizes as being in the language. The Oracle then presents correct correction of the string if the string does not belong to the language. There are many ways of defining such corrections, some being more theoretical and others (using the edit distance) closer to possible applications (Beccara-Bonache et al., 2008, Kinber, 2008, Trincau, 2008). Again, as in other questions, the problem of correctly defining a topology over the languages is of crucial importance, as the sort of correction one would expect is one of a string close to the queried string.

In practice, getting hold of equivalence queries is considered to be the hardest of problems. One way around this is to sample. An evolutionary algorithm following this line is proposed in (Bongard & Lipson, 2005).

One can also consider the case where the Oracle can answer probabilistic queries. We visit this question in the corresponding chapters (Chapter 10 for some negative results, and Chapter 16 for some positive ones). A typical idea is to introduce specific sampling queries in order to learn probabilistic machines (de la Higuera & Oncina, 2004).

### 13.4.3 Open problems and possible new lines of research

We proposed in Section 9.6.3 some problems relating to learning with queries. More generally, there is a number of reasons for which inventing new query-learning algorithms or making the existing ones more efficient (not just in time, but also in number of queries) are important issues, and our feeling is that more research in this area should be encouraged.

## Artificial intelligence techniques

> Si al cabo de tres partidas de póquer no sabes todavía quién es el tonto, es que el tonto eres tú.
Manuel Vicent

> The training program of an artificial intelligence can certainly include an informant, whether or not children receive negative instances.
E. Mark Gold (Gold, 1967)

In the different combinatorial methods described in the previous chapters, the main engine to the generalisation process is something like:

> If nothing tells me not to generalise, do it.

For example, in the case where we are learning from an informant, the negative data provide us with the reason why one should not generalise (which is usually performed by merging two states). In the case of learning from text, the limitations exercised by the extra bias on the grammar class are what avoid over-generalisation.

But as a principle, the 'do it if you are allowed' idea is surely not the soundest. Since identification in the limit is achieved through elimination of alternatives, and an alternative can only be eliminated if there are facts that prohibit it, the principle is mathematically sound but defies common sense.

There are going to be both advantages and risks to considering a less optimistic point of view, which could be expressed somehow like:

> If there are good reasons to generalise, then do it.

On one hand, generalisations will be justified through the fact that there is some positive ground, some good reason to make them. But on the other hand we will most often lose the mathematical performance guarantees. It will then be a matter of expertise to decide if some extra bias has been added to the system, and then to know if this bias is desired or not.

Let us discuss this point a little further. Suppose the task is learning DFAs from text, and the algorithm takes as a starting point the prefix tree acceptor, then performs different merges between states whenever this seems like a good idea. In this case the 'good idea' might be something like 'if it contributes to diminishing the size of the automaton'. Then you will have added such a heavy bias that your learning algorithm will always return the universal automaton that recognises any string! Obviously this is a simple example that would not fool anyone for long. But if we follow on with the idea, it is not difficult to come up with algorithms whose task is to learn context-free grammars, but whose construction rules are such that only grammars that generate regular languages can be effectively learnt!

As, when dealing with these heuristics, the option of identification does not make sense, it is going to be remarkably difficult to decide when a given algorithm has such a hidden bias and when it does not.

On the other hand, there are a number of reasons for which researchers in artificial intelligence have worked thoroughly in searching for new heuristics for grammatical inference problems:

- The sheer size of the search spaces makes the task of interest. When describing the set of admissible solutions as a partition lattice (see Section 6.3.4), the size of this lattice increases in a dramatic way (defined by the Bell formula) with the size of the positive data.
- We also saw in Chapter 6 that the basic operations related with the different classes of grammars and automata were intractable: the equivalence problem, the 'smallest consistent' problem.
- Furthermore the challenging nature of the associated NP-hard problems is also something to be taken into account. Even if NP is in theory a unique class, there are degrees of approximation that can be different from problem to problem, and it is well known by scientists working on the effective resolution of NP-hard problems that some can be tackled easier than others, at least in particular instances, or that the size of the tractable instances of the problem may vary from one problem to another. In the case of learning DFAs, the central problem concerns finding the 'minimum consistent DFA', a problem for which only small instances seem to be tractable by exhaustive algorithms, 'small' corresponding to less than about 30 states in the target.
- A fourth reason is that the point of view we have defended since the beginning, that there is a target language to be found, can in many situations not be perfectly adapted. In the case where we are given a sample and the problem is to find the smallest consistent grammar, this corresponds to trying to solve an intractable but combinatorially well-defined problem; there are finally cases where the data are noisy or where the target is moving.

The number of possible heuristics is very large, and we will only survey here some of the main ideas that have been tried in the field.

## 14.1 A survey of some artificial intelligence ideas

We will comment at the end of the chapter that more techniques could be tested; indeed one could almost systematically take an artificial intelligence text book, choose some meta-heuristic method for solving hard problems, and then try to adapt it to the task of learning grammars or automata. We only give the flavour of some of the better studied ideas here. In the next sections we will describe the use of the following techniques in grammatical inference:

- genetic algorithms,
- Tabu search,
- using the MDL principle,
- heuristic greedy search,
- constraint satisfaction.

We aim here to recall the key ideas of the technique and to show, in each case, through a very brief example, how the technique can be used in grammatical inference. The goal is certainly not to be technical nor to explain the finer tuning explanations necessary in practice, but only to give the idea and to point, in the bibliographical section, to further work with the technique.

## 14.2 Genetic algorithms

The principle of genetic algorithms is to simulate biological modifications of genes and hope that, via evolutionary mechanisms, nature increases the quality of its population. The fact that both bio-computing and grammatical inference deal with languages and strings adds a specific flavour to this approach here.

### 14.2.1 Genetic algorithms: general approach

Genetic algorithms maintain a population of strings that each encode a given solution to the learning problem, then (by defining the specific genetic operators, allow this population to evolve and better itself (through an adequacy to a given fitness function).

In the case where the population is made of grammars or automata supposed to somehow better describe a learning sample, a certain number of issues should be addressed:

- (i) What is the search space? Does it comprise all strings describing grammars or only those that correspond to correct ones?
- (ii) How do we build the first generation?
- (iii) What are the genetic operators? Typically some sort of mutation should exist: a symbol in the string can mutate into another symbol. Also a crossing-over operator is usually necessary: this operation takes two strings and mixes them together in some way to obtain the siblings for the next generation.
- (iv) What happens when, after an evolution, the given string does not encode a solution any more? One may consider having stopping sequences in the string so that non-encoding bits can be blocked between these special sequences. This is quite a nice idea leading to interesting interpretations about what is known as junk DNA.
- (v) What fitness function should be used? How do we compare the quality of two solutions?
