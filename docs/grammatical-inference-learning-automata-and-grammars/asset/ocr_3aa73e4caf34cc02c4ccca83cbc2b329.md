(vi) Finally, an interesting line of research was proposed in (Sakakibara & Muramatsu, 2000), where the learning data were partially structured, i.e some brackets were given. Although the purpose of the paper was to prove that the number of generations of the genetic learning algorithm was lower when more structure was given, the more general question of how much structure is needed to learn is of great interest.

(vii) Most importantly, there is a real need for good context-free grammar-learning algorithms. There are three such algorithms used in computational linguistics (Adriaans & van Zaanen, 2004) we have not described here, in part because they rely on too many different complex algorithmic mechanisms:

+   • Algorithm EMILE, by Pieter Adriaans and Marco Vervoort (Adriaans & van Zaanen, 2002) relies on substitutability as its chief element: can a string be substituted by another? Is a context equivalent to another? Graph clustering techniques are used to solve these questions.

+   • Algorithm ABL (alignment-based learning) by Menno van Zaanen (van Zaanen, 2000) relies on aligning the different sentences in order to then associate non-terminals with clusters of substrings.

+   • Algorithm ADIOS, by Zach Solan et al.(Solan et al., 2002) also represents the information by a graph, but aims to find the best paths in the graphs.

+   • The key idea of substitutability (which is essential in the above works) is studied in more detail by Alexander Clark and Rémi Eyraud (Clark & Eyraud, 2007). Two substrings are congruent if they can be replaced by each other in any context. This allows us, by discovering this congruence, to build a grammar. This powerful mechanism enables us to assemble context-free grammars, and corresponds to one of the most promising lines of research in the field.