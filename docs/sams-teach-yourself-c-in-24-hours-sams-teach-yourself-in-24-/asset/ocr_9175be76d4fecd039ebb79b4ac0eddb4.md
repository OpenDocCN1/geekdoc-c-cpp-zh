memory can't be recovered until the program ends. It is as though the memory has leaked out of your computer.

To restore the memory to the heap, you use the keyword delete. For example:

```
delete pPointer;
```

When you delete the pointer, what you are really doing is freeing up the memory whose address is stored in the pointer. You are saying, “Return to the heap the memory that this pointer points to.” The pointer is still a pointer, and it can be reassigned.

When you call delete on a pointer, the memory it points to is freed. Calling delete on that pointer again will crash your program! When you delete a pointer, set it to NULL. Calling delete on a null pointer is guaranteed to be safe. For example:

```
Animal *pDog = new Animal;
delete pDog;    // frees the memory
pDog = NULL;    // sets pointer to null
// ...
delete pDog;    // harmless
```

Don't worry if the preceding code looks a little confusing. We'll look at allocating objects on the heap in the next hour. This also works with atomic data types like int, as shown here:

```
int *pNumber = new int;
delete pNumber; // frees the memory
pNumber = 0;    // sets pointer to null
// ...
delete pNumber; // harmless
```

The Heap program in Listing 10.4 demonstrates allocating a variable on the heap, using that variable, and deleting it.

# LISTING 10.4 The Full Text of Heap.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:    int localVariable = 5;
6:    int *pLocal = &localVariable;
7:    int *pHeap = new int;
8:    if (pHeap == NULL)
9:    {
10:       std::cout << "Error! No memory for pHeap!!";
11:       return 1;
12:    }
13:    *pHeap = 7;
14:    std::cout << " *pLocal: " << *pLocal << '\n';
15:    std::cout << " *pHeap: " << *pHeap << '\n';
16:    delete pHeap;
17: }
```