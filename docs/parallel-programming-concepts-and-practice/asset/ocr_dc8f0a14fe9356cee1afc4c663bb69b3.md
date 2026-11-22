```
upcxx::shared_array<upcxx::global_ptr<char>> p(numT);
// Each thread allocates the memory of its subspace
int blockFactor = n/numT;
p[myid] = upcxx::allocate(myid, blockFactor*sizeof(char));
// Thread 0 reads the text and copies the fragments
if(!myid){
    char *text = new char[blockFactor];
    char *text2 = new char[blockFactor];
    upcxx::event e;
    readText(blockFactor, text);
    for(int i=0; i<numT-1; i++){
        upcxx::async_copy<char>(
            {text, p[i], blockFactor, &e});
    }
    // Overlap the copy with reading the next fragment
    // We cannot use text for the next fragment before it is sent
    readText(blockFactor, text2);
    char *aux = text;
    text = aux2;
    text2 = aux;
    // The previous copy must have finished to reuse its buffer
    e.wait();
}
// The last copy does not overlap
upcxx::copy<char>(text, p[numT-1], blockFactor);
delete text;
delete text2;
}
// Threads must wait until Thread 0 has copied all the fragments
upcxx::barrier();
```

Listing 10.9: Initialization of structures for the parallel letter counting with non-blocking data copies.

Once the data distribution has been optimized, we will focus now on the summation of the final result. Instead of forcing Thread 0 to traverse a shared array (with numT – 1 remote accesses), we can use the collective routines provided by UPC++. As already learned in Section 9.5, collectives are routines that implement common patterns of data copies that involve all threads. The main advantages of collectives are increased usability (as we do not need to implement the patterns ourselves) and performance improvements (as the provided implementations are usually efficient, especially if optimized for specific architectures [6,11]). The available UPC++ collectives are:

+   • barrier(): All threads block execution until all threads have reached that point of the code.