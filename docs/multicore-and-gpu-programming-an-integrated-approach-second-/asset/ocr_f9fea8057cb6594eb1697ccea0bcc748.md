All processes of that communicator must call the function, and the function returns only when it has been called by all of them.

# 5.12 Persistent communications

A regular pattern that is encountered in many applications, including master–worker designs, is having repeated communications involving messages of different content but of the same size. MPI 4.0 optimizes the exchange of such messages by introducing the mechanism of persistent communications. The core idea is that MPI will reserve in such cases the necessary resources for the communications to take place, while the processes will just initiate the transfers and wait for their completion.

The deployment of persistent communications involves four distinct steps:

+   1. Creation: During this step a process informs MPI about the setup that will govern the persistent exchanges. This informs the send/receive buffer and its length, datatype, destination/source process, and message tag. Alternative modes are also supported in the form of buffered, synchronous, and ready send operations. A limitation of persistent communication is that these parameters have to remain fixed, e.g., changing the message length is not allowed. The setup involves calling an appropriate “init” function. Samples of these functions that also call collective operations are shown below:

+   - MPI_Send_init
+   - MPI_Bsend_init
+   - MPI_Ssend_init
+   - MPI_Rsend_init
+   - MPI_Recv_init
+   - MPI_Bcast_init
+   - MPI_Gather_init
+   - MPI_Gatherv_init
+   - MPI_Scatter_init
+   - MPI_Scatterv_init
+   - MPI_Allgatherv_init
+   - MPI_Allgatherv_init
+   - MPI_Alltoallv_init
+   - MPI_Reduce_init
+   - MPI_Reduce_init

These mirror the signatures of their corresponding normal send/receive counterparts, with the exception of having an additional pointer to an MPI_Request instance as a final parameter. This serves as a handle to be used for identifying the operation in all the subsequent calls. For example:

```
int MPI_Send_init(void *buf, // Address of data buffer (IN)
int count, // Number of data items (IN)
MPI_Datatype dtype, // buf elements datatype (IN)
int dest, // Destination proc. rank (IN)
```