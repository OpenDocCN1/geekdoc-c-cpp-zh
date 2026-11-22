| Process ↓ | Row Communicator Color | Row Communicator Key | Column Communicator Color | Column Communicator Key |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 2 | 0 | 2 | 2 | 0 |
| 3 | 1 | 0 | 0 | 1 |
| 4 | 1 | 1 | 1 | 1 |
| 5 | 1 | 2 | 2 | 1 |
| 6 | 2 | 0 | 0 | 2 |
| 7 | 2 | 1 | 1 | 2 |
| 8 | 2 | 2 | 2 | 2 |

Listing 9.23 shows the main SUMMA loop. Thanks to the new communicators, broadcasting in each iteration is performed with only two lines of code (Lines 129–130). After the communication of the proper block, each process updates the values of block Cij with the corresponding product (Lines 133–137).

```
```cpp
// The main loop
for(int i=0; i<gridDim.i; i++){
    // The owners of the block to use copy it to the buffer
    if(myId/gridDim.i == i){
        memcpy(bufA, myA, blockRowsA*blockColsB*sizeof(float));
    }
    if(myId%gridDim.i == i){
        memcpy(bufB, myB, blockRowsB*blockColsB*sizeof(float));
    }
    }
    // Broadcast along the communicators
    rowComm.Bcast(bufA, blockRowsA*blockRowsB, MPI::FLOAT, i);
    colComm.Bcast(bufB, blockRowsB*blockColsB, MPI::FLOAT, i);
    // The multiplication of the submatrices
    for(int i=0; i<blockRowsA; i++){
        for(int j=0; j<blockColsB; j++){
            for(int l=0; l<blockColsB; l++){
                myC[i*blockColsB+j] += bufA[i*blockColsB+l]*
                bufB[l*blockColsB+j];
            }
        }
    }
}
```
```

Finally, the blocks of C must be sent to Process 0 so it can print the output. The remaining part of the program (Listing 9.24) is similar to the end of the matrix multiplication shown in the previous section.