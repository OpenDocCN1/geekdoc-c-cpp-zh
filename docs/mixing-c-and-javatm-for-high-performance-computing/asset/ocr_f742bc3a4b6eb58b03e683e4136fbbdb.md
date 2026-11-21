![](bbox=[0.24, 0.08, 0.81, 0.41])

# Figure 6-3. Synchronous Activation Rate Over 10 GbE

For small messages, Akka's asynchronous activation rate was one-fourth and one-seventh slower than MPI, depending on the MPI curve. However, it was 30 and 40 percent faster for large data sizes. The reason for this may be due to structural differences in the tests. In Akka an actor can only respond to an incoming message if it is not busy sending a message. Thus, it was necessary to implement Akka message sending in a distinct thread so that the actor could asynchronously handle incoming messages. The MPI implementation maintained a fixed number of outstanding sends but serviced both send and receive in the same thread.

Figure 6-5 plots synchronous throughput and Figure 6-6 plots asynchronous throughput. Since throughput is just the activation rate multiplied by the data size the relative performances shown are the same as for the activation rate curves.