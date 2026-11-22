```
upcxx::copy<char>(&text[blockFactors[i]], p[i], blockFactor);
delete text;
}
// Threads must wait until Thread 0 has copied all the fragments
upcxx::barrier();
```

# Listing 10.7: Initialization of structures for the parallel letter counting.

After checking the parameters, we declare the structures that will help us to represent the distributed text. First, a shared array p of global pointers in Line 37. As the input text will be distributed using one block per thread, we need numT global pointers (one per block). Pointers are cyclically distributed among the parts of the global address space since no specific block factor is specified for the p structure. Each thread uses the pointer that is mapped to the memory with affinity (p[myId]) to dynamically allocate memory in its subspace. This is accomplished in Line 41 by the aLocate() function previously described.

Once all threads have allocated the block in their local memory, Thread 0 will use the global pointers to copy the corresponding fragments of the input. barrier() in Line 44 is necessary to guarantee that all blocks have been already allocated before they are used as copy destinations. Then, the input is read by Thread 0 (we have not included the code of the readText() function for simplicity) and the portions of the text are copied to the corresponding blocks of memory. For each block we have decided not to directly assign the elements one-by-one with a for loop, which could lead to several small messages congesting the network when the memory modules are in different nodes of a cluster. Instead, we use the function copy<T>(T *src, T *dst, size_t count) to copy a complete block count elements of datatype T at once from src to dst (see Line 52). One copy per block is performed. Another call to barrier() (Line 58) guarantees that the input text has been distributed. Each thread then counts the number of letter occurrences in its assigned fragment.

```
// Privatize the pointer
int myNumOcc = 0;
char *myText = (char *) (upcxx::global_ptr<char> p)[myId];
// Check whether it is really local
if((upcxx::global_ptr<char> p)[myId].is_local())
std::cout << "Thread " << myId << " not accessing local memory"
<< std::endl;
// Find the local occurrences
for(int i=0; i<blockFactor; i++)
if(myText[i] == l)
myNumOcc++;
// Put the local occurrences accessible to all threads
upcxx::shared_array<int> occs(numT);
occs[myId] = myNumOcc;
```