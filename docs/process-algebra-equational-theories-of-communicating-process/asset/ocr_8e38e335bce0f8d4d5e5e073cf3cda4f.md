$$Buf\ 1 = 1 + \sum_{d \in D} i?d.o!d.Buf\ 1.$$

To describe a buffer with capacity two, a specification with two equations is needed (one parameterized with a data element, meaning that the actual number of equations in the recursive specification equals the cardinality of $D$ plus one):

$$Buf\ 2 = 1 + \sum_{d \in D} i?d.B_d \text{ and, for all } d \in D,$$
$$B_d = o!d.Buf\ 2 + \sum_{e \in D} i?e.o!d.B_e.$$

![](bbox=[0.18, 0.3, 0.55, 0.36])

Fig. 7.3. A sequence of two one-place buffers.

Consider now a communication network consisting of two buffers of capacity one, $Buf\ 1_{||l}$ with input port $i$ and output port $l$ (short for $link$), and $Buf\ 1_{l||o}$ with input port $l$ and output port $o$; see Figure 7.3. The two components are specified as above:

$$Buf\ 1_{||l} = 1 + \sum_{d \in D} i?d.l!d.Buf\ 1_{||l} \text{ and}$$
$$Buf\ 1_{l||o} = 1 + \sum_{d \in D} l?d.o!d.Buf\ 1_{l||o}.$$

It is interesting to consider the parallel composition of the two processes $Buf\ 1_{||l}$ and $Buf\ 1_{l||o}$. Assume communication is specified by the standard communication function $\gamma_S$ of Definition 7.3.1. To enforce communication in the parallel composition, encapsulation of halves of internal communication actions is required. Thus, put $H = \{l?d, l!d \mid d \in D\}$ and consider the process $\partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o})$. This process can be interpreted as a two-place buffer, with an internal communication port $l$. Values from $D$ are passed along this port, using the synchronous communication mechanism of the theory. A guarded recursive specification can be derived for this process. Let $X = \partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o})$ and, for each $d \in D$, let $X_d = \partial_H (Buf\ 1_{||l} \ ||\ o!d.Buf\ 1_{l||o})$.

$$\text{BCP}_{\text{rec}}(A, \gamma_S) \vdash$$
$$X = \partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o}) + \partial_H (Buf\ 1_{l||o} \ ||\ Buf\ 1_{||l})$$
$$= \partial_H \left( \sum_{d \in D} i?d.(l!d.Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o}) \right) + 0 + 1$$