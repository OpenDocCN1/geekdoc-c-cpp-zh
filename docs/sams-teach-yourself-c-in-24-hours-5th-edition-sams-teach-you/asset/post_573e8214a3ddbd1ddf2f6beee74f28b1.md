

For this to work, you must be able to create a pointer to an area on the heap. The following sections describe how to do this.

## Using the new Keyword

You allocate memory on the heap in C++ by using the new keyword. new is followed by the type of the object that you want to allocate so that the compiler knows how much memory is required. Therefore, new unsigned short int allocates 2 bytes in the heap, and new long allocates 4.

The return value from new is a memory address. It must be assigned to a pointer. To create an unsigned short on the heap, you might write the following:

```
unsigned short int *pPointer;
pPointer = new unsigned short int;
```

You can, of course, initialize the pointer at its creation:

```
unsigned short int *pPointer = new unsigned short int;
```

In either case, pPointer now points to an unsigned short int on the heap. You can use this like any other pointer to a variable and assign a value into that area of memory:

```
*pPointer = 72;
```

This means “put 72 at the value in pPointer” or “assign the value 72 to the area on the heap to which pPointer points.”

If new cannot allocate memory on the heap—since memory is a limited resource—it throws an exception. Exceptions are error-handling objects covered in detail in Hour 24, “Dealing with Exceptions and Error Handling.”

> By the Way
>
> Some older compilers return the null pointer. If you have an older compiler, check your pointer for null each time you request new memory. All modern compilers can be counted on to throw an exception.

## Using the delete Keyword

When you have finished with your area of memory, you must call delete on the pointer, which returns the memory to the heap. Remember that the pointer itself—as opposed to the memory it points to—is a local variable. When the function in which it is declared returns, that pointer goes out of scope and is lost. The memory allocated with the new operator is not freed automatically, however. That memory becomes unavailable—a situation called a memory leak. It’s called a memory leak because that memory can’t be recovered until the program ends. It is as though the memory has leaked out of your computer.

To restore the memory to the heap, you use the keyword delete. For example:
delete pPointer;

When you delete the pointer, what you are really doing is freeing up the memory whose address is stored in the pointer. You are saying, “Return to the heap the memory that this pointer points to.” The pointer is still a pointer, and it can be reassigned.

When you call delete on a pointer, the memory it points to is freed. Calling delete on that pointer again will crash your program! When you delete a pointer, set it to NULL. Calling delete on a null pointer is guaranteed to be safe. For example:

```
Animal *pDog = new Animal;
delete pDog; // frees the memory
pDog = NULL; // sets pointer to null
...
delete pDog; // harmless
```

Don’t worry if the preceding code looks a little confusing. We’ll look at allocating objects on the heap in the next hour. This also works with atomic data types like int, as shown here:

```
int *pNumber = new int;
delete pNumber; // frees the memory
pNumber = 0; // sets pointer to null
// ...
// delete pNumber; // harmless
```

The Heap program in Listing 10.4 demonstrates allocating a variable on the heap, using that variable, and deleting it.

## LISTING 10.4 The Full Text of Heap.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int localVariable = 5;
6:     int *pLocal = &localVariable;
7:     int *pHeap = new int;
8:     if (pHeap == NULL)
9:     {
10:         std::cout << "Error! No memory for pHeap!!";
11:         return 1;
12:     }
13:     *pHeap = 7;
14:     std::cout << "localVariable: " << localVariable << "\n";
15:     std::cout << "*pLocal: " << *pLocal << "\n";
16:     std::cout << "*pHeap: " << *pHeap << "\n";
17:     delete pHeap;
```

## LISTING 10.4 Continued

```
18: pHeap = new int;
19: if (pHeap == NULL)
20: {
21: std::cout << "Error! No memory for pHeap!";
22: return 1;
23: }
24: *pHeap = 9;
25: std::cout << "*pHeap: " << *pHeap << "\n";
26: delete pHeap;
27: return 0;
28: }
```

The program has the following output:

```
localVariable: 5
*pLocal: 5
*pHeap: 7
*pHeap: 9
```

Line 5 declares and initializes a local variable. Line 6 declares and initializes a pointer with the address of the local variable. Line 7 declares another pointer but initializes it with the result obtained from calling new int. This allocates space on the heap for an int. Line 13 assigns the value 7 to the newly allocated memory. Line 14 displays the value of the local variable, and line 15 prints the value pointed to by pLocal. As expected, these are the same. Line 16 prints the value pointed to by pHeap. It shows that the value assigned in line 13 is, in fact, accessible.

In line 17, the memory allocated in line 7 is returned to the heap by a call to delete. This frees the memory and disassociates the pointer from that memory location. pHeap is now free to point to other memory. It is reassigned in lines 18–24, and line 25 displays the result. Line 26 again restores that memory to the heap.

> Although line 26 is redundant (the end of the program would have returned that memory), it is a good idea to free this memory explicitly. If the program changes or is extended, it will be beneficial that this step was already taken care of.

## Avoiding Memory Leaks

Another way you might inadvertently create a memory leak is by reassigning your pointer before deleting the memory to which it points. Consider this code fragment:

```
1: unsigned short int *pPointer = new unsigned short int;
2: *pPointer = 72;
3: pPointer = new unsigned short int;
4: *pPointer = 84;
```

Line 1 in this fragment creates pPointer and assigns it the address of an area on the heap. Line 2 stores the value 72 in that area of memory. Line 3 reassigns pPointer to another area of memory. Line 4 places the value 84 in that area. The original area—in which the value 72 is now held—is unavailable because the pointer to that area of memory has been reassigned. There is no way to access that original area of memory, nor is there any way to free it before the program ends.

The code should have been written like this:

```
1: unsigned short int *pPointer = new unsigned short int;
2: *pPointer = 72;
3: delete pPointer;
4: pPointer = new unsigned short int;
5: *pPointer = 84;
```

Now the memory originally pointed to by pPointer is deleted—and thus freed—in line 3 of the preceding fragment.

> For every time in your program that you call new, there should be a call to delete. It is important to keep track of which pointer owns an area of memory and to ensure that the memory is returned to the heap when you are done with it.

## Summary

This hour was the first of two devoted to pointers, a subject that trips up more beginning C++ programmers than any other aspect of the language.

Variable values are stored in computer memory, which is organized into sequential memory locations. Each location is a memory address. Pointers are special variables to one of those addresses.

Pointers make it possible to manipulate computer memory directly in a program. When you know the memory address of data, you don't have to use a variable to access that data. You can work with a pointer to that address instead.

There are tasks where it makes more sense to use pointers than variables. Pointers are one of the most powerful parts of the C++ language.

If they're still a point of confusion, you will find they make more sense the further you progress through the book.

## Q&A

- Q. Why are pointers so important?
- A. As you saw during this hour, pointers are important because they are used to hold the address of objects on the heap and pass arguments by reference. In addition, in Hour 14, “Calling Advanced Functions,” you’ll see how pointers are used in class polymorphism.

- Q. Why should I bother to declare anything on the heap?
- A. Objects on the heap persist after the return of a function. In addition, the capability to store objects on the heap enables you to decide at runtime how many objects you need, instead of having to declare this in advance. This is explored in greater depth in Hour 11, “Developing Advanced Pointers.”

- Q. If George Washington had accepted the offer to become the king of the United States, who would be the country’s king today?
- A. Assuming that the United States followed the same rules of succession as England, the current king would be Paul Emery Washington, 85, a retired building-supply company manager in San Antonio, Texas.

George Washington had no blood descendants, so when he died in 1799 the throne would pass to one of his brothers’ children. Some other Washingtons in the line also died childless or had no living male descendants, so the issue becomes complicated.

When the genealogical web site Ancestry.Com researched the American king succession in 2008, they found 8,000 of George Washington’s relatives could factor into the decision. There were four likely succession paths, and Paul Washington was at the end of two of them.

> “I doubt if I’d be a very good king,” Paul told NBC’s Today Show. “We’ve done so well as a country without a king, so I think George made the best decision.”

Though he rejects his monarchial birthright, Paul has started calling his son Bill “Prince William.”

