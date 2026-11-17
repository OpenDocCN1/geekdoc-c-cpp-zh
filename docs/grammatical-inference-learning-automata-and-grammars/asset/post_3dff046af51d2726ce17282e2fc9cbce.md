
Section 7.2 is an attempt to cover the main results in identification in the limit, without entering in the algorithmic details. There have been two main lines of direction to study convergence in a formal manner: Gold's model of learning called identification in the limit, with two main variants: learning from text and learning from an informant (Gold, 1967, 1978). From these pioneer works alternative models have been proposed adding complexity constraints (de la Higuera, 1997), the possibility of interrogating an Oracle (Angluin, 1987a) or probabilistic issues. We may notice that the exposition here is through four criteria to define the problem, whereas more classically (Angluin & Smith, 1983, Gold, 1978) five have been proposed. The fifth (which we do not use) is about the type of learner we have, which could be machine or human.

We concentrate in Section 7.3 on the first model and follow lines close to complexity theory where reductions can be found allowing us to reduce one problem to another. By doing this we follow the work by Lenny Pitt and Manfred Warmuth (Pitt & Warmuth, 1988). The question of polynomial learning is also of interest. A first discussion has taken place in (Pitt, 1989), with discussions and further ideas in (de la Higuera, 1997) and (Yokomori, 2003). Many results relating the different classes of polynomial learning can be found in (de la Higuera, Janodet & Tantini, 2008).

Definition 7.2.5 is by E. Mark Gold (Gold, 1967). The insufficiencies of this definition alone were shown in (Pitt, 1989). Another definition which is shown to be insufficient by Lenny Pitt (Pitt, 1989) is Definition 7.3.2.

Definition 7.3.3 can be tracked back to several sources. It is de facto used in (Gold, 1978), formalised in the teaching setting by Sally Goldman and David Mathias (Goldman & Mathias, 1996), and studied in a systematic way in (de la Higuera, 1997).

Definitions 7.3.4 and 7.3.7 are also variations of definitions by Nick Littlestone (Littlestone, 1987), or by Lenny Pitt (Pitt, 1989) or Takashi Yokomori (Yokomori, 1995, 2003).

The commuting diagrams presented in Section 7.4 were introduced in (de la Higuera, 2005, Tantini, de la Higuera & Janodet, 2006). The safe languages are defined in (Alpern, Demers & Schneider, 1985) and their learnability (without reductions) is proved in (de la Higuera & Janodet, 2004). Even linear languages and grammars have been analysed in the context of grammatical inference in many papers, for instance (Koshiba, Mäkinen & Takada, 1997, Mäkinen, 1996, Sempere & García, 1994, Takada, 1988). There have been many results over learning from strings that have been adapted to the case where the data are trees. A very limited list can be found in (Ferran, 2002, Knuifta & Steiby, 1994, Sakakibara, 1987, 1990).

We shall study active learning in detail in Chapter 9. The main landmarks are the papers by Dana Angluin (Angluin, 1981, 1987a, 1987b, 1990). Most of the different results presented in Section 7.5 are all due to her work even if the formalism we propose here to deal with the complexity aspects is new. Between the special sorts of query we mention, extended membership queries were introduced in (Bergadano & Varricchio, 1996) and extended prefix language queries in (de la Higuera & Oncina, 2004). The relationships between PAC learning, equivalence queries and active learning have been studied in (Angluin & Kharitonov, 1991, Gavalda, 1993). Jose Balcázar et al. have studied the query complexities for different combinations of queries (Balcázar et al., 1994a, 1994b). Learning in noisy settings (Section 7.6) corresponds to work by Frédéric Tantini (Tantini, de la Higuera and Janodet, 2006) for the systematic noise, and by Marc Sebban and Jean-Christophe Janodet for the classification noise (Sebban & Janodet, 2003). There have also been attempts to learn a transducer to model the probabilistic edit distance (Bernard, Janodet & Sebban, 2006, Oncina & Sebban, 2006).

### 7.8.2 Some alternative lines of research

There are several alternative lines of research. The main one is followed by researchers in inductive inference, and specifically in algorithmic learning theory. Yet concrete complexity issues have not been explored.

### 7.8.3 Open problems and possible new lines of research

The paradigms described in this chapter are still not fully understood. Between the many possible open research lines, let us mention:

- The question of reducing from strings to trees is puzzling. There are many papers with complex proofs to export a result on learning classes of strings to an equivalent one on trees. Yet there is no general transformation. Is there one? Can we show an example where something is feasible with strings but not with trees?
- Relating the models to each other is important. Where are the implications?
- Several researchers (Castro, 2001, Watanabe, 1994) have noticed that expecting exponentially long counter-examples in query learning was a problem. In the same sense, one can argue that some grammars are too small for strings: if the grammar is of logarithmic size in the size of the basic strings it generates, we will say that this grammar does not have characteristic samples. Developing a nice model for this is of real interest.
- Noise is a topic where little has been studied theoretically. There is room for new classes of languages, motivated by topological questions, by algorithmic considerations and, if possible, based on the knowledge we have of formal language theory.
- Correction queries were introduced as a nice alternative to equivalence queries (Becerra-Bonache, 2006, 2006, Becerra-Bonache, Horia Dediu & Timacua, 2006, Becerra-Bonache and Yokomori, 2004). These are a compromise between equivalence and membership queries. Along the same lines, studying alternative types of query is of interest.

## Learning from text

No quería componer otro Quijote -lo cual es fácil- sino el Quijote. Intuía agregar que no encaro nunca una transcripción mecánica del original: no se proponía copiarlo. Su admirable ambición era producir unas páginas que coincidieran palabra por palabra y línea por línea con las de Miguel de Cervantes. Mi empresa no es difícil, esencialmente leo en otro lugar de la carta. Me bastaría ser inmortal para llevarla a cabo.

> Jorge Luis Borges, Pierre Menard: autor del Quijote, Ficciones © 1995. Maria Kodama. All rights reserved.

> Laurent Miclet (on grammatical inference) on (Miclet, 1990)

Learning from text consists of inferring from a presentation of examples that all come from the target language. The learner is asked to somehow generalise from the data it sees while not having counter-examples that would help it refrain from over-generalising.

### 8.1 Identification in the limit from text

Since the initial problem is considered by many to be the essence of language learning. It is in a sense the initial problem, the one with least constraints, and the one that, once we show it cannot be solved, allows us to consider making the problem easier by adding some helpful information like negative examples, knowledge about the structure or the possibility to interrogate an Oracle.

We survey the problem, give alternative ways of seeing it and give conditions that have to be met for learning to be possible. We also discuss the issue of polynomial learning from text.

### 8.1.1 Why is this a hard problem?

> Given only text, that is, strings from a language, guess this language.

This can be considered as the most pure problem of grammatical inference or at the very least as the basic problem from which the others are derived. In many cases the other questions are specialisations of this one; they could be called learning with extra help.

Furthermore there are arguments, in many applications, that negative information or added bias are not always available. Take the very much discussed question of language acquisition by children: while it is clear that text is presented to the child (by the mother), it is quite unreasonable to hope for labelled negative examples, especially if we require a presentation of all possible counter-examples. Even if this point deserves a longer discussion (one alternative being to describe an interactive learning setting where some sort of corrections are given, which should be returned in an exploratory dialogue), the general agreement is that learning from text is the paradigm in which we should study language acquisition.

Another argument is that even in those cases where negative data may exist, there are many reasons to believe that these negative strings arrive in a biased way: it is obviously not the same to learn from near-misses as from random strings that are not in the language. Taking again the case of language acquisition, a negative example could be a string that is slightly wrong, 'this is car', a string in a different language, 'ceci est ma voiture', a random set of words that cannot be parsed, 'car when cooking whereas', or even any sequence of symbols, 'gyglcfiq saauas cfjaeafae'.

Another point worth discussing concerns the type of convergence that we may want or hope for. Identification in the limit is in this case the better candidate, but trying to add complexity criteria is again going to be an issue. PAC learning is possible but not very exciting as noted in Section 10.4: only positive data are given for the inference yet positive and negative data could be used in testing. As soon as there are instances of data for which there are two different consistent minimal (for inclusion) languages, this proves to be impossible.

### 8.1.2 About languages and grammars

Most of the results in this section have been obtained inside the algorithmic learning theory community and by inductive inference specialists. In many cases the words 'grammar' and 'language' are interchangeable. We will try to avoid following this trend as we are not only concerned with learnability but also by 'efficient' learnability, and in this case we will consider with care the question of the representations of the languages.

Adapting from Section 7.2:

Definition 8.1.1. Let L be a class of languages over an alphabet Sigma. A TEXT presentation of a language L is a function phi : N -> Sigma* where phi(N) in L. If L = phi(N) then we will say that phi is a presentation of L. TEXT(L) = {phi : N -> Sigma* : phi(N) = L}.
