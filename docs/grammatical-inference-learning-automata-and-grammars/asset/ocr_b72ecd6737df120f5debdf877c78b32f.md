what one wants to learn is the class of the DFA. In Chapter 12 we describe two important algorithms, GOLD and RP NI.

Learning with queries is dealt with in Chapter 13. The most important algorithm in this setting is called LSTAR, and is used to learn deterministic finite automata from membership and strong equivalence queries.

Grammatical inference is linked with cognitive questions; furthermore the combinatorial problems associated with the usual questions are intractable. This justifies that Artificial intelligence techniques (Chapter 14) have been used in many cases: genetic algorithms, heuristic searches, tabu methods, minimum description length ideas are some ideas that have been tried and that we briefly present here.

Learning context-free grammars has been an essential topic in grammatical inference since the beginning. We study the learnability of context-free grammars (but also of subclasses) and show some algorithms and heuristics in Chapter 15.

When what we want is to learn a distribution over strings, then it may be the case that this distribution is represented by an automaton or a grammar. Learning the automaton or the grammar is then the problem. One line of research consists of supposing the formal syntactic model given and concentrating on estimating the probabilities. Grammatical inference has provided algorithms to learn the structure as well as the probabilities. Some of these algorithms are described in Chapter 16 about Learning probabilistic finite automata.

One special case we need to analyse is when the structure of the automata is known and the task consists of Estimating the probabilities of an automaton or of a grammar. This is the theme of Chapter 17.

There are many cases where learning one language is not enough, and where we have to manipulate two languages at the same time. Automatic translation is just one of such tasks. A very simple translation device is a transducer, which is a finite state machine. We extend the results on learning finite automata to Learning transducers in Chapter 18.

In each chapter we end by providing a small list of exercises, of variable difficulty. Their purpose is to allow anyone wanting to check how much they have understood to do so and also to assist anyone wanting to build a course using grammatical inference. The exercises also give an idea of some difficulties that are not discussed in the text.

A discussion in three parts ends each chapter: the first is a bibliographical survey of the theme of the chapter, in which the references corresponding to the main results are given. The second part concerns some alternative routes to similar problems that have been taken by researchers. In the third part we comment upon some open problems and research directions one could take.

# 1.6 Conclusions of the chapter and further reading

We summarise, recall the key issues and discuss the bibliographical background.

In Section 1.1 we discussed some of the important historical landmarks. Ray Solomonoff (Solomonoff, 1960, 1964) is considered as the inspiring figure for work in inductive