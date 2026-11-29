
individual devices. This requires the construction of a *multicast tree* through which the source can send content to a subset of nodes. A node in the interior of this tree may or may not be a destination for the multicast (see Figure 5.4 for an example).

At this point it may be useful to generalize trees into graphs—that is, explain to students that a graph is a set of nodes connected by a set of edges. The Internet, for example, may be represented as a graph [10]. In this context, a multicast tree is a subgraph of the Internet graph that includes all the nodes of interest (source and destinations), and which is typically optimized with respect to some cost (such as latency, quality of service, or traffic). Figure 5.4 shows a (multicast) subtree of a larger graph.

In a multicast, the flow of information is from a source to several destinations (as in fan-out). *Convergecast* is the collection of information from several sources into one sink (as in the fan-in tree). Convergecasting is a fundamental operation of distributed systems, and is commonly used in sensor networks in which the information from several sensors must be aggregated into a node. Again the idea is similar to a multicast, in that a tree is employed, this time to move information from the leaves to the root. The tree in Figure 5.4 can be used to collect information from the destination nodes into the source node.

*Parallelism.* Consider a game (such as Monopoly) that can be played with three players, in which each player wins a three-player match. A tournament pits 15 players in groups of three in a knockout tournament. For our discussion, let us assume that each match lasts 1 day. One way to conduct the tournament is with seven matches as shown in Figure 5.5; the last six players have the highest rankings and get to play one less than the rest of the field. Clearly, the trees in Figures 5.3 and 5.5 are topologically equivalent. The tree in Figure 5.5 shows the dependencies among the

![](img/3a2b81c338fc85031426a5c50f88eb20_101_0.png)

FIGURE 5.4
An example of a multicast tree. Node 1 is the source node, nodes 2-8 are destination nodes, and nodes 9-11 are intermediate nodes (which are part of the multicast tree, but are not destination nodes). Observe that a nonleaf node, such as node 8, can be a destination node.

matches in the tournament (in the same way that Figure 5.3 shows the connections among gates). The gate delay and the match duration are also analogous quantities. We now indicate how the dependencies in the tree can be used to illustrate *speedup* and *efficiency*, two important concepts in parallel processing.

A *feasible schedule* for the tournament is an arrangement of matches in time (possibly in parallel) such that the dependencies shown in the tree in Figure 5.5 are respected. For example, matches 1 and 2 can be held simultaneously, whereas matches 1 and 6 cannot, as the result of match 1 is needed before match 6 can be held. We now examine different schedules for the tournament.

An obvious schedule for the seven matches is to hold them one at a time. While this schedule would need only one venue (there are no simultaneous matches), the tournament would last 1 week. One could recognize that all matches at the same level of the tree in Figure 5.5 can be held in parallel, and this leads to a second schedule with a 3-day tourney (1 day per level of the tree). Specifically, matches 1-5 are held on day 1, match 6 is held on day 2, and match 7 is held on day 3. This schedule requires five venues, however, as the first day has five concurrent matches. Observe in Figure 5.5 that matches 4, 5, and 6 are independent of each other, and can therefore be held in parallel. This results in a third schedule, shown in Figure 5.6, that corresponds to a 3-day tournament requiring only three venues; matches 1-3 are held on day 1, matches 4-6 are held on day 2, and match 7 is held on day 3. Note also that a first round match (one of matches 1-3) for players x0-x8, their third round match (match 6), and the finals (match 7) all have to be held one after the other

![](img/3a2b81c338fc85031426a5c50f88eb20_102_0.png)

FIGURE 5.5
A seven-game tournament among 15 players. Each circle represents a match. Players are denoted by x0-x14, and y represents the champion.

(sequentially); therefore, the tournament cannot be conducted in less than 3 days. Moreover, since there are seven matches over 3 days, we will need a minimum of ⌈7/3⌉ = 3 venues. So the third schedule is optimal.

As this example illustrates, a tree may be used to model the hierarchical relationship between a set of elements (including computational tasks). The relative positions of these elements within the tree could be used to determine which tasks can run in parallel and which are (sequentially) dependent on each other. In a computational setting, the number of venues may correspond to the number of processors, and the number of days needed for the tournament corresponds to the time needed for the computation. Compared with the sequential 7-day solution, the parallel 3-day solution finishes 7/3 faster. In the setting of parallel computing, this quantity is called the *speedup* of the computation.

Continuing with the Monopoly example, we suppose that each venue rents for one unit per day and that the venues must be reserved for the entire tournament. Then the sequential 7-day solution costs 7 units. The 3-day, five-venue schedule has a cost of 3 × 5 = 15 units and the 3-day, three-venue schedule has a cost of 9 units. The 7-day tournament has 7/3 the cost of our 3-day, three-venue tournament. This quantity is sometimes called the *efficiency* of the parallel solution.

We note that one of the first areas in which parallelism was explored was circuit complexity [11]. The simplicity of circuits as a model was a key reason, as was the relation of the circuit model to physical circuits. Limiting parameters such as fan-in, types of gates, and uniformity of construction allowed investigation of different

![](img/3a2b81c338fc85031426a5c50f88eb20_103_0.png)

FIGURE 5.6 The schedule tree in Figure 5.5 redrawn to balance the number of nodes per level.

computational complexity questions. The primary measures were circuit size and depth. Further, circuit complexity strongly relates to the complexity of parallel computation (e.g., circuit depth and size roughly correspond to the time and work needed for a parallel computation).

Recursive decomposition. The fan-in and fan-out problems may also be viewed recursively. For example, consider the fan-in problem in Figure 5.6. Suppose F(N) represents the fan-in solution for N inputs using gates with a fan-in of 3. The tree in Figure 5.6 corresponds to recursively decomposing F(15) (i.e., fanning in 15 inputs) into three subproblems, two F(3)’s and one F(9) and combining the outputs of the three subproblems into the solution to F(15). This can also be first explained in terms of a balanced ternary tree for N = 3^K, where K is an integer, then it makes sense to use 15 = 3^1 + 3^1 + 3^2. The fan-out tree in Figure 5.2 similarly reduces the problem of sending a signal to 15 places to that of two instances of sending the signal to seven places, and sending the signal to one place. The broadcasting to seven places can similarly be recursively viewed in terms of that of two instances of sending the signal to three places and one instance of sending the signal to one place.

These examples further reinforce the idea of trees and recursive decomposition, illustrating the use of the same model (trees in this case) in two different scenarios.

### 5.2.2 TRISTATE GATES AND BUSES

Tristate gates provide the opportunity of introducing a bus (to which several modules could connect through exclusively enabled tristate gates). For a start, something along the lines of Figure 5.7a is a good way to illustrate the operation of a tristate gate; this figure may also be useful in explaining the functionality of a multiplexer. The figure shows two data inputs A and B connected to a bus C. In general, the control input S could be independently generated for each of the two tristate gates (e.g., to disconnect both of them from the bus). One could also easily generalize this to connect several data inputs to the bus (see Figure 5.7b).

In Section 5.1, we introduced the idea of an interconnection network to connect communicating elements. The bus is an important interconnection network in modern computing systems; the PCI bus [12], Ethernet [13], FireWire (IEEE 1394) [14], and USB [15] are commonly used standards. The term “bus” is used today to mean a network with the functionality illustrated in Figure 5.7. The term “multidrop bus” is often used to mean a bus constructed by connecting elements to a wire as in Figure 5.7. Buses also model other communication systems with shared resources (such as wireless systems in which a single frequency may be shared by multiple users).

Instruction notes for Section 5.2: The discussion of fan-in and fan-out circuits directly pertains to digital logic, so much of this could be an in-class activity. The instructor could further reinforce the idea of trees and PDC, possibly introduced earlier. One could also illustrate an unbalanced higher-depth tree (as a bad choice for fan-in or fan-out) and explain why it entails a higher gate delay; the prefix circuit
