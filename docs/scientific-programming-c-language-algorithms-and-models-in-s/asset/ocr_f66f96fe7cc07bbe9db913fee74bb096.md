# Gray codes

Even though they were already known in the XIXth century, these codes took their name after Frank Gray, the Bell labs researcher who patented them in 1953. The first one using these codes seems to be the French engineer Emile Baudot in 1878 to communicate with the telegraph. They also appear in the solutions to the “Tower of Hanoi” problem proposed in 1883 by the mathematician Édouard Lucas (box on page 453).

At the time when technological devices were mostly mechanical, the Gray codes were widely used to encode any position (for example, of a knob) in binary representation by closing and opening a series of electrical contacts. Due to the inevitable mechanical imprecisions of any apparatus, it is practically impossible to open and close two contacts contemporarily. Using the usual binary representation, passing from the value 001 to the next value 010, the device could take the wrong “intermediate” value (such as 000 or 011). Instead, using a Gray code, only one contact is opened or closed when passing from one position to the next one, thus, eliminating the problem of spurious intermediate states. The successive conversion in standard binary representation is carried out with an appropriate circuit.

# 18.4.3 A search by construction

Another strategy to find all configurations of a system consisting of $N$ binary variables is to _build_ each configuration, starting with all undefined variables and fixing one at a time. This process is easily represented with a so-called _search tree_<sup>10</sup>: its name derives from the main use of this strategy, namely finding a solution. In Figure 18.7 we show the search tree for the satisfiability problem defined by the formula (18.10).

In the tree root, none of the variables has been assigned. When descending from a node to one of its children, we fix the value of one of these undefined variables, taking on the two possible values in the two subtrees. The tree leaves correspond to the system configurations where all $N$ variables are fixed. Instead, all other nodes correspond to partial configurations, where some variables have not yet been assigned.

It is very natural to program this type of search with a recursive func-