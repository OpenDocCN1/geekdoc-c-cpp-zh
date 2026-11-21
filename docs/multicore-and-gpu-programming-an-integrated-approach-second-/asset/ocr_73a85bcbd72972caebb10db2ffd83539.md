+   - \( t_{comp} \): the processing cost per single update for a single cell,
+   - \( t_{comm} \): the communication cost per data item sent between two compute nodes,
+   - \( t_{start} \): the communication startup latency.

Then, if 1D decomposition is used, we end up with \( P = \lceil \frac{N}{k_{1D}} \rceil \) groups that are supposed to be mapped to individual nodes. For the sake of simplicity we will assume that \( k_{1D} \) divides \( N \) evenly. For each time step, each node will have to spend for execution and communication:
\( comp_{1D} = k_{1D} \cdot N \cdot t_{comp} = \frac{N^2}{P} \cdot t_{comp} \). (2.7)

\( comm_{1D} = 2 \cdot (t_{start} + t_{comm} N) \). (2.8)

The communication time is calculated based on the need to send and receive a total of four batches of \( N \) values. The full-duplex links allow for simultaneous send and receive operations to take place, hence the constant 2 in Eq. (2.8). Boundary nodes are an exception that can be ignored, since the other nodes dominate the overall execution time. The exception becomes the rule if we only have two nodes! Then, the coefficient in Eq. (2.8) is reduced from 2 to 1.

If 2D decomposition were used, each cell would be responsible for a \( k_{2D}^2 \) sized group of cells. The cells should be evenly divided between the compute nodes, hence \( k_{2D} \) should be chosen so that \( k_{2D}^2 = \frac{N^2}{P} \). Each node would have to spend for execution and communication per time step:

\( comp_{2D} = k_{2D}^2 t_{comp} = \frac{N^2}{P} t_{comp} \). (2.9)

\( comm_{2D} = 4 (t_{start} + t_{comm} \cdot k_{2D}) = 4 \left( t_{start} + t_{comm} \cdot \frac{N}{\sqrt{P}} \right) \). (2.10)

As in the 1D case, boundary nodes are an exception that can be ignored, unless we have only four nodes (\( N=4 \)). In that case, each node performs two concurrent receive and send operations (for a total of four), reducing the coefficient in Eq. (2.10) to 2.

So, if we have more than four nodes to utilize, 1D decomposition would be superior to the 2D case because of the communication overhead if
\( comm_{1D} + comp_{1D} < comm_{2D} + comp_{2D} \Rightarrow \)
\( 2 \cdot (t_{start} + t_{comm} N) + \frac{N^2}{P} \cdot t_{comp} < 4 \left( t_{start} + t_{comm} \cdot \frac{N}{\sqrt{P}} \right) + \frac{N^2}{P} t_{comp} \Rightarrow \)
\( t_{comm} N < t_{start} + 2t_{comm} \frac{N}{\sqrt{P}} \Rightarrow \)
\( t_{start} > t_{comm} N \left( 1 - \frac{2}{\sqrt{P}} \right) \). (2.11)