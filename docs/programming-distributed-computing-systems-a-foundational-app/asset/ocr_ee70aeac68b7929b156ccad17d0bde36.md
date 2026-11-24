![](bbox=[0.135, 0.105, 0.595, 0.445])

Figure 3.3 Movement of process R from Q to P. Dashed lines represent the possibility of channel a still connecting P and Q, and channel b still connecting Q and R, and after communication P.

That is, P becomes unblocked and can continue execution with any free occurrences of x replaced by b. Similarly, Q continues execution.

Notice that channel names are used uniformly as subjects and as objects of communication. In the previous example, the communication (of object) channel b over (subject) channel a from process Q to process P can be interpreted as the “movement” of any processes that the channel b points to from process Q to process P. We can represent this pictorially as in figure 3.3. In this example, channel b connects processes Q and R. After communication, channel b connects processes P and R. This can be interpreted as process R having moved from Q to P. For example, P may denote a web client, Q a web server, and R an applet that has moved from server to client.

Any remaining free instances of a in P and Q would represent channel a still connecting these two processes (denoted by a dotted line in the diagram). The same is true for any remaining free instances of b in Q, which would represent a potential channel of communication not only between Q and R, but also between Q and P (which also shares channel b).