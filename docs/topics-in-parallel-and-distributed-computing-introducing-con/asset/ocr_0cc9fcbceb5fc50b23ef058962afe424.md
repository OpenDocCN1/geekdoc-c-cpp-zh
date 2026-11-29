![](bbox=[0.21, 0.11, 0.84, 0.25])

FIGURE 5.7
(a) A multiplexer with data inputs A and B output through a bus C. Control input S selects a data input to connect to the bus. (b) The structure of an n-input bus in which each control bit Si independently decides if data input Ai is connected to the bus.

in Figure 5.15 illustrates a high-delay fan-in. This ties in to circuit delay (in logic), algorithmic time, and network latency in very similar ways.

At this point, the generalization of trees to graphs should, in our view, be only with the purpose of emphasizing the acyclic and sparse nature of trees. Later these ideas can generalize to directed acyclic graphs (DAGs; for reconvergent circuits) and directed graphs (state diagrams).

The ideas of broadcast and multicast are, in principle, analogous to signal fan-out; convergecasting is analogous to fan-in. A modest investment of time here could motivate students to see the wider-than-expected scope of the principles studied in a digital logic course (and, in general, other courses).

If recursive decomposition was explored earlier (e.g., in binary number systems), then fan-in and fan-out trees present a simple way to further reinforce the idea.

The discussion of parallelism is perhaps best done as an off-line exercise. The purpose of this discussion could be to lay the groundwork for subsequent discussion (in sequential circuits and Verilog). Some points that could be emphasized at this stage include that, in general, both delay and efficiency decrease with increased parallelism. While delay is easily appreciated in combinational circuits, efficiency requires reuse of combinational blocks; sequential circuits will provide a way for this reuse (see “Bit serial adder” in Section 5.6.2).

In many digital logic texts, tristate gates are introduced in the context of a bus. The discussion typically explains how the gates can effectively connect or disconnect a signal source from the bus. It is easy to use this to further build on the idea of interconnection networks. Another important PDC point to note here is that of exclusive access to a shared resource. While the mechanism for providing this exclusive access may differ across environments, the underlying ideas and issues have many similarities whether the environment is a shared bus, a shared frequency or wavelength in a multiaccess system, or a memory module in a shared memory system.