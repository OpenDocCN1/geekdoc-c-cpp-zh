
a pair of adjacent cells. This adjacency graph is a hypercube [6]. This is because two Karnaugh map cells are adjacent if and only if their expressions differ in exactly one variable. The corresponding condition for two nodes of a hypercube to be connected is for the binary addresses of the two nodes to differ in exactly one bit. Karnaugh maps flatten and slice the hypercube to fit a two-dimensional depiction.

Figure 5.10 shows the adjacency graph for three- and four-variable Karnaugh maps. Figure 5.11 shows a five-variable Karnaugh map and the corresponding five-dimensional hypercube. It is not difficult to observe that the adjacency graphs of the three- and four-variable Karnaugh maps are, in fact, 2 x 4 and 4 x 4 tori. (Observe that these are the same graphs as three- and four-dimensional hypercubes.) One could now easily extend the small tori to a general R x C two-dimensional torus and an R x C two-dimensional mesh (torus without the wraparound connections). An extension to higher-dimensional meshes and tori is also possible. The mesh and torus are arguably among the most widely used topologies [6]. The IBM Blue Gene/L has a three-dimensional torus [19] connecting its processors. The Cray Seastar interconnect is also a three-dimensional torus [20], and the Fujitsu K computer uses a six-dimensional torus [21]. The planar structure of the two-dimensional mesh also makes mesh-like interconnects common in integrated circuit chips (e.g., in field-programmable gate arrays [22, 23]). Ring-based topologies (one-dimensional torus) are also common in local area networks and distributed computing frameworks [24, 25].

Instruction notes for Section 5.3: The relation of fan-in and fan-out circuits to directed trees easily generalizes to the relation of logic circuits to directed graphs. One could observe here that a main difference between combinational and sequential logic is the lack of feedback cycles in the former. This allows for the introduction of DAGs. However, introducing this term would be much more meaningful if one could tie it to the critical path, data hazards, and synchronization ideas. While this would probably require too much time for an in-class exposition, it holds the potential to explain and clarify slightly advanced digital logic ideas such as design optimization principles and fault tolerance; some of these may be explored in a design course/laboratory setting for digital logic.

Synchronization could be presented here as a method to keep signals with vastly different or unpredictable delays on the same page. This is in line with the barrier examples (game and voting) cited earlier, to which students would probably relate easily. Later in the context of sequential circuits, it would be beneficial to draw upon this intuitive understanding of synchronization to fully appreciate the advantage of clocked circuits.

Karnaugh maps should be presented as simply a different way of drawing a truth table, a way that allows us to see spatial relationships easily. An initial (obvious) reflection of this spatial relationship (for up to four-variable Karnaugh maps) is through a two-dimensional mesh (without the wraparound connections). The notion of adjacency (with the purpose of minimizing a function) for cells in these Karnaugh maps requires wraparound connections, and this naturally leads to a torus. All along the way the ideas of graphs and interconnection networks can also be easily reinforced.

The Karnaugh maps in Figures 5.10 and 5.11 number rows and columns according to the reflected Gray code sequence. This could be used to further reinforce recursive thinking.

Extension to a hypercube is difficult in a first digital logic course, but is not much more difficult than explaining adjacencies in five- and six-variable Karnaugh maps. In this context, we note that some texts view, for example, a five-variable Karnaugh map in terms of two four-variable maps, but without reflecting the indices of the second four-variable map. This will alter the edges along the fifth dimension in the corresponding hypercube in Figure 5.11b, but does not change the underlying idea.

## 5.4 COMBINATIONAL BUILDING BLOCKS

In this section we will use two commonly discussed combinatorial structures, adders and multiplexers, to illustrate several important concepts, including parallel prefix, and a variant of Amdahl's law.

### 5.4.1 ADDERS

Adders are one of the most commonly discussed combinatorial circuits in a course on digital logic and offer unique opportunities for exploring PDC topics. Consider the standard ripple-carry adder illustrated in Figure 5.12. The bottleneck of the ripple-carry adder's speed is the sequential generation of carry bits—that is, the longest path in the circuit traverses the carry lines. Students should note the important design principle of improving overall performance of a module by reducing its bottleneck (or critical path). This principle can also be seen as being somewhat similar to Amdahl's law [26, 27], which states that the part of an algorithm that is inherently sequential is the speed bottleneck in parallelizing this algorithm. For the ripple-carry adder (all of whose component full adders run in parallel) the carry generation used reflects an inherently sequential task. Here the speed of the circuit is bottlenecked by this sequential part (namely, ripple-carry generation).

![](img/3a2b81c338fc85031426a5c50f88eb20_111_0.png)

FIGURE 5.12 A four-bit ripple-carry adder. Each box labeled “FA” is a full adder accepting data bits $a_i$ and $b_i$ and carry-in bit $c_i$, and generating the sum bit $s_i$ and the carry-out bit $c_{i+1}$.

In the normal course of explaining a ripple-carry adder, one would note that for \( i \ge 0 \), the \( (i+1) \)th carry \( c_{i+1} \) is given by the following recurrence in which “+” and “\(\cdot\)” represent the logical OR and AND operations.

\( c_{i+1} = a_i \cdot b_i + (a_i + b_i) \cdot c_i = g_i + p_i \cdot c_i. \) (5.1)

Here \( a_i \) and \( b_i \) are the \( i \)th bits of the numbers to be added, and \( g_i \) and \( p_i \) are the \( i \)th carry-generate and carry-propagate bits. Given this first-order recurrence in which \( c_{i+1} \) is expressed using \( c_i \), a student in a first digital logic class (typically a freshman or sophomore) may incorrectly assume that carry computation (or for that matter any recurrence) is inherently sequential and that the adder circuit cannot overcome the delay of a ripple-carry adder. This presents the opportunity to use a carry-look-ahead adder (Figure 5.13) to show how seemingly sequential operations can be parallelized. In particular, one could introduce the idea of parallel prefix, a versatile PDC operation used in numerous applications ranging from polynomial evaluation and random number generation to the N-body problem and genome sequence alignment [28, 29]. Prefix computation: Let \( \otimes \) be any associative operation. A prefix computation with respect to \( \otimes \) on inputs \( \alpha_0, \alpha_1, \dots, \alpha_{n-1} \) produces outputs \( \beta_0, \beta_1, \dots, \beta_{n-1} \), where

\( \beta_i = \bigotimes_{j=0}^{i} \alpha_j = \alpha_0 \otimes \alpha_1 \otimes \cdots \otimes \alpha_i, \text{ for any } 0 \le i < n. \)

A prefix computation is a special case of a first-order recurrence in that \( \beta_i = \beta_{i-1} \otimes \alpha_i \). We now develop the relationship in the other direction and indicate how the first-order recurrence for the carry in Equation (5.1) can be expressed as a prefix computation.

Let \( x_1, y_1, x_2, y_2 \) be four binary signals. Define a binary operation \( \odot \) on two doubles (pairs) \( (x_1, y_1) \) and \( (x_2, y_2) \) to produce the doublet \( (x, y) = (x_1, y_1) \odot (x_2, y_2) \) defined as follows:

![](img/3a2b81c338fc85031426a5c50f88eb20_112_0.png)

FIGURE 5.13 A four-bit carry-look-ahead adder. Each box labeled “FA” is a modified full adder accepting data bits \( a_i \) and \( b_i \) and carry-in bit \( c_i \), and generating the sum bit \( s_i \) and the carry-generate and carry-propagate bits \( g_i \) and \( p_i \).
