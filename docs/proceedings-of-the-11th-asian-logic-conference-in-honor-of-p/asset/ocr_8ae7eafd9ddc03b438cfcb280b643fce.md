+   (1) If the input x is exhausted then accept and terminate.

+   (2) If the input y is exhausted then reject and terminate.

+   (3) Read the current symbol a of the input x and the current symbol b of the input y.

+   (4) If a < b then accept and terminate.

+   (5) If b < a then reject and terminate.

+   (6) Go to (1).

Note that this algorithm also accepts if both words are equal; so it accepts if x <=lex y and rejects if y <lex x. Furthering, the algorithm produces an early decision, when possible. So when comparing 25880 with 2593 the algorithm would already make the decision after having read 258 from 25880 and 259 from 2593. Such an early decision is permitted for easier formulations of the algorithms, although formally the algorithm has to scan the full input.

Besides automatic relations like the lexicographic ordering, one can also define automatic functions where the automaton recognises a function f as follows: it reads convolution of x and y and accepts iff x is in the domain of f and y = f(x). An automatic family is a structure with the following properties: One has a domain D and an index domain I which are both regular sets plus an automatic relation on I x D defining a family {L_i : i \in I} such that x \in L_i iff the underlying relation contains (i,x). Such a family defines a class of subsets of D and two families have the same range iff they contain the same languages. In many cases it is also handy to have that the indexing is a one-one indexing, that is, L_i != L_j for different i,j \in I. However, this property is not mandatory within the present work. An important result from the early days of automatic structures [8, 9, 17] is that whenever a relation or function is first-order definable using other automatic relations or functions then it is itself automatic. Furthermore, the first-order theory of automatic structures is decidable. These two results give this field some importance in model checking and similar applications and the two results are also frequently used when constructing learners in inductive inference. The next examples of automatic families illustrate the concept.

# Example 1.1: Let \Sigma = {0, 1, 2} and D = \Sigma*.

The family of all L_i = \Sigma^{|i|}, where i \in {0}*, is an automatic family. The automaton recognising the family accepts conv(i,x) iff i and x have the same length.