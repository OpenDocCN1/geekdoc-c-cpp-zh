![](bbox=[0.285, 0.125, 0.635, 0.345])

# FIGURE 5.3 An illustration of the distribution taking place in Listing 5.7 for three nodes.

+   - If multiple operations are initiated, their associated data buffers are free for modification only after MPI_Wait returns. In order to allow multiple concurrent communications to take place, each message is designated its own buffer (line 23).
+   - If an MPI_Irecv is immediately followed by a call to MPI_Wait (lines 46 and 47), the two calls can be replaced by a normal MPI_Recv call.

The above program is in no way optimum. MPI provides very powerful _collective_ (i.e., involving more than two nodes) communication operations that could reduce the loops of lines 33-38 to a single line (see Section 5.11), not to mention that for static partitions like the one shown, no communication is really necessary, as each node can calculate its own range, replacing lines 20-48 with:

```
int width = (RANGEMAX - RANGEMIN) / num;
range[0] = RANGEMIN + rank * width;
range[1] = (rank == num-1) ? RANGEMAX : range[0] + width - 1;
```

The same could apply if the range limits were given as command-line parameters (e.g. via the argv array), as these become available to all MPI processes.

Immediate communications can also employ one of the three alternative modes explained in Section 5.7. So we have immediate buffered, synchronous, and ready modes. To distinguish them, a single letter is sandwiched between “I” and “s” in Isend: b for buffered, s for synchronous, and r for ready. All the additional functions share the same signature with the standard MPI_Isend.

```
int [ MPI_Isend | MPI_Issend | MPI_Irsend ] ( void *buf, int count, ->
MPI_Datatype datatype, int dest, int tag, MPI_Comm comm, ->
MPI_Request &req);
```

Their semantics are identical to the alternative calls discussed in Section 5.7.