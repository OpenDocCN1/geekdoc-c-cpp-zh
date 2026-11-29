
$x = x_2 + x_1 \cdot y_2, \text{ and } y = y_1 \cdot y_2,$

where $+$ and $\cdot$ denote the OR and AND operations. The operation $\bigcirc$ can be proved to be associative. It can be shown that for $j \ge 0$ and doublets $(x_j, y_j)$,

$\bigcirc_{j=0}^i (x_j, y_j) = (G_i, P_i) \text{ where } G_i = \sum_{j=0}^i x_j \left( \prod_{k=j+1}^i y_k \right) \text{ and } P_i = \prod_{j=0}^i y_j. \text{ (5.2)}$

Notice that this represents a prefix computation on the doublets $(x_i, y_i)$ with respect to the operation $\bigcirc$.

Coming back to the carry recurrence, let $x_0 = g_0, y_0 = c_0 p_0$, and for all $i > 0$ let $x_i = g_i, y_i = p_i$. Let bits $G_i$ and $P_i$ be obtained by a prefix computation as described in Equation (5.2). It can be shown that the $i$th carry is $c_i = G_i + P_i$. In other words, the carry bits can be computed by a prefix computation.

The ripple-carry circuit corresponds to a very slow prefix computation. A carry-look-ahead adder employs a fast prefix computation circuit to generate the carry bits. In general, by adopting different prefix circuits for carry generation, one could create adders with different cost-performance trade-offs. In Section 5.5.1 we will revisit prefix computations in the context of counters. It should also be noted that, in general, any linear recurrence can be converted to a prefix computation [30, 31].

## 5.4.2 MULTIPLEXERS

Earlier, we introduced recursive thinking in the context of number representations (Section 5.1), expressed fan-in and fan-out recursively (Section 5.2.1), and discussed carry look-ahead in terms of a recurrence relation (Equation (5.1)). We will show in Section 5.5.1 that prefix computation circuits (which compute a recurrence relation) also lend themselves to recursive decomposition. In this section, we will use multiplexers to reinforce recursive decomposition. It is well known that large multiplexers can be constructed using smaller multiplexers (see Figure 5.14). However, the construction is often not cast recursively or in terms of a divide-and-conquer strategy. For example, the multiplexer in Figure 5.14 can be viewed as follows. The problem is to select one input out of a set of 64 inputs. Partition the 64-input problem into four subproblems, each with 16 inputs. Then, recursively solve these four subproblems to obtain one (intermediate) selection from each subproblem. Finally, select one of the four intermediate selections using a 4-to-1 multiplexer. Similar decompositions can be illustrated through one-hot decoders and priority encoders (which are typically taught with multiplexers).

These ideas can be generalized to the task of recursively constructing a $2^n$-to-1 multiplexer using $2^r$-to-1 multiplexers for $r < n$. Observe that this recursive decomposition corresponds to a 2-ary tree and should be related to the ideas in Section 5.1. It should also be observed that this recursive decomposition is an algorithmic notation. It is applied here to a piece of hardware, but can equally apply to software. For example, merge sort [9] provides a classic illustration of such a

![](img/3a2b81c338fc85031426a5c50f88eb20_114_0.png)

FIGURE 5.14
A 64-to-1 multiplexer constructed out of 21 4-to-1 multiplexers. Portions outlined in dashed lines indicate recursively constructed 16-to-1 multiplexers.

recursive decomposition in a divide-and-conquer algorithm. In the context of PDC, the merge sort example can also be expressed in terms of a DAG with an initial divide phase to run smaller sorting instances on individual processors, then merging the sorted sequences in the conquer phase; this merge can also illustrate synchronization.

The fact that important algorithmic paradigms such as divide and conquer apply broadly is an important abstraction for computer science and engineering students.

**Instruction notes for Section 5.4:** Normally, instruction on adders will cover the recurrence relation of Equation (5.1) and the linear delay of ripple-carry adders. It is easy to include in this a discussion of how the carry propagation bottlenecks the performance of the entire adder. Before getting to the carry-look-ahead adder, one may find a brief detour into prefix computations worthwhile. A simple example of prefix AND has several benefits: (1) by the instructor representing it as a recurrence, students can appreciate structural similarity to carry-propagation, (2) by the instructor providing the simple circuit for prefix AND (e.g., from Figure 5.15), students can see the similarity to ripple-carry, (3) from Figure 5.16, students can see that the seemingly sequential nature of a recurrence can be misleading, and (4) these prefix circuits can be used later in the context of counters in Section 5.5.1. Although one could go into additional details, it may suffice to indicate that the carry-propagation recurrence can be cast as a prefix computation. Some of these details would surface in the course of discussing carry-look-ahead adders.

The recursive decomposition in multiplexers and decoders is covered in the normal course of a digital logic course. One could direct students to notice that the solution to the larger problem is in terms of smaller instances of the same problem. One could use other circuits, such as a barrel shifter, to similar effect.

![](img/3a2b81c338fc85031426a5c50f88eb20_115_0.png)

**FIGURE 5.15**
A four-bit counter. Typically p0 is the counter-enable signal and p0 is the “ripple carry-out” signal used for counter expansion.

![](img/3a2b81c338fc85031426a5c50f88eb20_116_0.png)

FIGURE 5.16 A prefix AND circuit for an eight-bit counter. For clarity, the ripple carry-out signal p8 has not been generated.

## 5.5 COUNTERS AND REGISTERS

In this section we use counters to reinforce prefix computation and shift registers to illustrate pipelining.

### 5.5.1 COUNTERS

Counters are an important sequential building block, not just because of their utility in logic circuits, but also as a vehicle to explain concepts in digital logic (e.g., a counter's operation lends itself to a simple and intuitive introduction to state diagrams and transition expressions). Here we cast counters in a direction that we expect will help the student grasp both counters and prefix computations better. We will also use asynchronous (ripple) counters to illustrate the benefits and pitfalls of synchronous and asynchronous computation environments.

Prefix computations in counters: An n-bit binary counter gets to the next state by incrementing (modulo 2^n) the binary representation of the current state. This boils down to complementing bits up to the least significant 0 in the current state (and leaving the remaining higher bits unchanged). For instance, let the current state of an eight-bit counter be 10110111. Here the least significant 0 (underlined) is in position 3. The next state is 10110111+1 = 10111000. Determining the position of the least significant 0 reduces to computing the prefix AND of the bits.

Specifically, let the current state (or count) be $Q_i = q_{n-1}q_{n-2}\cdots q_1q_0$ (in binary). We now construct an n-bit 'prefix' sequence $P = (p_{n-1}, p_{n-2}, \ldots, p_1, p_0)$ in which $p_0 = 1$ and for $0 < i < n$ we have $p_i = q_0 * q_1 * \cdots * q_{i-1} = p_{i-1} * q_{i-1}$, where '*' denotes the logical AND operation. Let $0 \le i_0 \le n$ be the position of the least significant 0 ($i_0 = n$ indicates that $q_i = 1$ for all $0 \le i < n$). Then $p_i = 1$ if and only if $i \le i_0$. It is easy to show that the result of incrementing $Q_t = q_{n-1}q_{n-2} \cdots q_{i_0+1}q_{i_0}q_{i_0-1} \cdots q_1q_0 = q_{n-1}q_{n-2} \cdots q_{i_0+1}01 \cdots 11$ is $Q_{t+1} = \underbrace{q_{n-1}q_{n-2} \cdots q_{i_0+1}}_{\text{complemented}} q_{i_0}q_{i_0-1} \cdots q_1q'_0 = q_{n-1}q_{n-2} \cdots q_{i_0+1}10 \cdots 00$. Noting that for the exclusive-OR operation $\oplus$ and any variable $v$ we have $v \oplus 1 = v'$ and $v \oplus 0 = v$, one could say that $Q_{t+1} = Q_t \oplus P$ (using bitwise exclusive-OR operations). That is, given the current state $Q_t$, the next state is easily computed if $P$ is available. Figure 5.15 shows a standard four-bit counter circuit in this mold.

Notice that the clocking rate for an $n$-bit counter constructed along the lines of Figure 5.15 must accommodate at least $n-1$ AND gate delays. Clearly, this does not scale for large $n$ (in much the same way that a ripple-carry adder does not scale for large addends). Standard textbook solutions include using larger-input AND gates such as the design shown in Figure 5.16 for an eight-bit counter. Here the delay is that of an $n$-input AND gate and the delay for fanning a signal out to $n$ places; this delay typically grows sublinearly with $n$. One could replace the circuit in Figure 5.16 by any other prefix circuit (see, e.g., Figure 5.17).

![](img/3a2b81c338fc85031426a5c50f88eb20_117_0.png)

**FIGURE 5.17** Examples of prefix AND circuits for an eight-bit counter: (a) the Kogge-Stone circuit [32]; (b) the Ladner-Fischer circuit [33]. These circuits exhibit trade-offs between the number of gates used and their fan-out. These circuits can be used with any associative operation, including one for carry propagation.
