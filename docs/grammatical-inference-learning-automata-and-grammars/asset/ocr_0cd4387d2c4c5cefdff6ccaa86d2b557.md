The advantages of the distance function being a metric are that alternative algorithms and data structures can be used for nearest neighbour algorithms (Chávez et al., 2001, Marzal & Vidal, 1993, Mićić, Oncina & Vidal, 1994). The triangular inequality can be used to avoid certain computations, resulting in more cost-effective algorithms (Rico-Juan & Mićić, 2003).

Section 3.5 closely follows work by Alexander Clark et al. (Clark et al., 2006, Clark, Florêncio & Watkins, 2006), and the book by John Shawe-Taylor and Nello Christianini (Shawe-Taylor & Christianini, 2004).

There has been an increasing amount of literature dealing with string kernels. An association of kernels based on automata has been introduced by Corinna Cortes et al. (Cortes, Kontorovich & Mohri, 2007).

From a formal language point of view it would seem that a kernel taking into account the size of the best alignment (and not the number of alignments) would be better. But it remains to be seen if such a kernel would comply with Mercer’s conditions and if the computation can be efficient enough. In the same way, counting through an automaton would be of real help.

# 3.8.2 Some alternative lines of research

Kernels are an alternative to distances; the links between the two still deserve more attention. The idea here is to count some similarities. More importantly certain mathematical properties have to be defined. We discuss these questions briefly in Section 3.5. The relationship between the edit distance and grammatical inference is not new, and there has been work on algorithms that try to use the distance as a generalisation criterion (Rulot, Prieto & Vidal, 1989), with applications to speech recognition (Chodorowski & Miclet, 1998). Another relationship can be found through parsing and smoothing (Dupont & Amengual, 2000). Using the edit distance to model noise (Tantini, de la Higuera & Janodet, 2006), or to deal with corrections (Becerra-Bonache et al., 2007) in an active learning setting have also been investigated.

Rough sets also represent an interesting alternative to represent strings more-or-less in or more-or-less out of a language. Some studies have been done (Yokomori & Kobayashi, 1994).

# 3.8.3 Open problems and possible new lines of research

There are still several open questions of research dealing with the topological issues for strings. For instance, the notions of compactness or of convexity remain to be properly defined, and proposing rational expressions that somehow preserve this compactness would be of great help when dealing with noisy settings.

The edit distance has been adapted for trees and graphs, but if in the first case they just introduce complex but tractable definitions, this is not true for graphs. Also, taking into account the gaps in between the symbols that are not aligned is an important question.