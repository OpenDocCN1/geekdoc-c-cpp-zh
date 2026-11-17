3.18 Another possible idea to take into account the lengths is to divide by the product of both lengths. In order to deal with the special case where one of the strings is the empty string we have to add o. d(x, v) = \frac{d_{ed}(x, v)}{1+|x||v|}. Is this a metric?

3.19 Build an algorithm that computes the longest common subsequence of two strings u and v, and modify this algorithm to check if the longest common sequence is unique or not.

# 3.8 Conclusions of the chapter and further reading

# 3.8.1 Bibliographical background

Most of the definitions and techniques from this chapter can be found in typical textbooks for formal language theory (Harrison, 1978, Hopcroft & Ullman, 1979, Simon, 1999, Sakarovitch, 2004). More specifically, the book by Maxime Crochemore et al. (Crochemore, Hancart & Lecroq, 2007) offers most of what should be known in stringology.

The mathematical notations and algorithmic conventions we use are standard. The definitions concerning alphabets, strings and languages are also well known. Between the different choices made, we have preferred to write the empty string as \lambda rather than \epsilon, because of possible confusion in the context of distribution-free learning. One might also point out that the \lambda refers to the German leer, which means empty.

We have very briefly given, as extensions, definitions for the infinitary case because of some very specific grammatical inference in this setting (de la Higuera & Janodet, 2004, Maler & Pnueli, 1991, Saoudi & Yokomori, 1993).

In the same sense we have proposed some basic definitions concerning trees.

The study of algorithms for finding patterns in strings is important. Several research papers deal with the question of finding the longest common subsequence or checking if a string is a substring of another. A good starting point is (Aho, 1990).

The definitions concerning distances over strings come from a number of places. If the early definition was by Vladimir Levenshtein (Levenshtein, 1965), the algorithm was introduced in (Wagner & Fisher, 1974). Discussions concerning the variants can be found in a number of places including (Crochemore, Hancart & Lecroq, 2001, Gusfield, 1997, Luceaux, 1992, Mielot, 1986). The complexity of the algorithm is an issue, for applicative reasons, heuristics have been proposed (Rico-Juan & Mico, 2003). The cited problem that the median and centre string problems were intractable was proved in (de la Higuera & Casacuberta, 2000), and there have been several heuristics to try to solve the problem, albeit in an approximative way. But a number of authors argue that in practice, having to rewrite twice on a string of length 2 is not the same as having to rewrite twice on a string of length 200 (Navarro, 2002). For such reasons, several ideas have been proposed to try to relate (in an inverse way) the lengths of the strings with the distance (de la Higuera & Mico, 2008, Yujian & Bo, 2007).