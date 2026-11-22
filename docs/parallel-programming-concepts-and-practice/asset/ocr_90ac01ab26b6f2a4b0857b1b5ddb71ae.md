![](bbox=[0.26, 0.12, 0.75, 0.54])

const MPI_Datatype array_of_types[]). This is the more general datatype. It allows for replication of an old type in noncontiguous blocks. However, block sizes and strides can vary.

We will use the three kinds of derived datatypes in a parallel implementation of the scaled matrix product $\alpha \cdot A \cdot B = C$ where A, B and C are matrices of dimensions m x k, k x n and m x n, respectively. Further, $\alpha$ is a float to scale the matrix product.

Each process is responsible for a 2D tile of columns of C. We distribute the rows of A and the columns of B so that each process has the necessary rows and columns to calculate its block of C. Fig. 9.12 illustrates an example of this distribution for nine processes. For the sake of simplicity, both m and n must be multiples of the number of processes.

In this case the shape of the matrices, as well as the value of the scalar $\alpha$, are read from a configuration file by Process 0 and afterwards broadcast to all processes. As can be seen in Listing 9.16, we start designing a struct params in order to store the parameters. After the MPI initialization, we create a MPI struct datatype (paramsType) to send these parameters with only one message. Note that we also save in the variable dimGrid the dimension of the process grid and we check that we can create a square grid (Line 24).

The creation of the datatype consists of two steps. First, we declare it with the proper create_struct() routine. The first argument specifies that our struct has two blocks. Therefore the other arguments must be arrays of two entries, one per block. Filling the length of the blocks (3, 1) and