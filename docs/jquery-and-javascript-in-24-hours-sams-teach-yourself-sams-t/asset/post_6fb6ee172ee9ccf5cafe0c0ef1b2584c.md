
Now that you are comfortable with the syntax of pointers, you can put them to better use. Pointers are employed most often for three tasks:

- Managing data on the heap
- Accessing class member data and functions
- Passing variables by reference to functions

The rest of this hour focuses on managing data on the heap and accessing class member data and functions. In Hour 12, “Creating References,” you learn about passing variables by reference.

## The Stack and the Heap

Programmers generally deal with five areas of memory:

- Global name space
- The heap
- Registers
- Code space
- The stack

Local variables are on the stack, along with function parameters. Code is in code space, of course, and global variables are in global name space. The registers are used for internal housekeeping functions, such as keeping track of the top of the stack and the instruction pointer. Just about all remaining memory is given over to the heap, which is sometimes referred to as the free store.

The limitation of local variables is that they don’t persist. When the function returns, the local variables are thrown away. Global variables solve that problem at the cost of being accessible without restriction throughout the program, which leads to the creation of bug-prone code that is more difficult to understand and maintain. Putting data in the heap solves both of these problems.

You can think of the heap as a massive section of memory in which thousands of sequentially numbered cubbyholes lie waiting for your data. You can’t label these cubbyholes, though, as you can with the stack. You must ask for the address of the cubbyhole that you reserve and then stash that address away in a pointer.

One way to think about this is with an analogy: While camping, to avoid getting lost you set the location of your tent in a GPS device and give it the descriptive name “Camp.” The device saves the latitude and longitude of that location, but you don’t memorize them yourself.

When you use the device later, you don’t know the exact latitude and longitude, only that the name Camp will lead you to that place.

The name Camp is your data on the heap. You don't know where it is, but you know how to get to it. You access it by using its address. You don't have to know that number; you just have to put it into a pointer. The pointer gives you access to your data without bothering you with the details.

The stack is cleaned automatically when a function returns. All the local variables go out of scope, and they are removed from the stack. The heap is not cleaned until your program ends, and it is your responsibility to free any memory that you've reserved when you are done with it. Leaving items hanging around in the heap when you no longer need them is known as a memory leak, a topic covered later in this hour.

The advantage to the heap is that the memory you reserve remains available until you explicitly free it. If you reserve memory on the heap while in a function, the memory is still available when the function returns.

The advantage of accessing memory in this way, rather than using global variables, is that only functions with access to the pointer have access to the data. This provides a tightly controlled interface to that data, and it eliminates the problem of one function changing that data in unexpected and unanticipated ways.

For this to work, you must be able to create a pointer to an area on the heap. The following sections describe how to do this.

### Using the new Keyword

You allocate memory on the heap in C++ by using the new keyword followed by the type of the object that you want to allocate so that the compiler knows how much memory is required. Therefore, new unsigned short int allocates two bytes in the heap, and new long allocates four.

The return value from new is a memory address. It must be assigned to a pointer. To create an unsigned short int on the heap, you might write the following:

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

If new cannot create memory on the heap—because memory is a limited resource—it throws an exception. Exceptions are error-handling objects covered in detail in Hour 24, “Dealing with Exceptions and Error Handling.”

**NOTE** Some older compilers return a pointer that equals NULL. If you have an older compiler, check your pointer for NULL each time you request new memory. All modern compilers can be counted on to throw an exception.

### Using the delete Keyword

When you have finished with your area of memory, you must call delete on the pointer, which returns the memory to the heap. Remember that the pointer itself—as opposed to the memory it points to—is a local variable. When the function in which it was declared returns, that pointer goes out of scope and is lost. The memory allocated with the new operator is not freed automatically, however. That memory becomes unavailable. This situation is called a memory leak because that memory can’t be recovered until the program ends. It is as though the memory has leaked out of your computer.

To restore the memory to the heap, you use the keyword delete. For example:

```
delete pPointer;
```

When you delete the pointer, what you are really doing is freeing up the memory whose address is stored in the pointer. You are saying, “Return to the heap the memory that this pointer points to.” The pointer is still a pointer, and it can be reassigned.

When you call delete on a pointer, the memory it points to is freed. Calling delete on that pointer again will crash your program! When you delete a pointer, set it to nullptr. Calling delete on a null pointer is guaranteed to be safe. For example:

```
Animal *pDog = new Animal;
delete pDog; // frees the memory
pDog = nullptr; // sets pointer to null
// ...
delete pDog; // harmless
```

Don’t worry if the preceding code looks confusing. We’ll look at allocating objects on the heap in the next hour. This also works with data types like int, as shown here:

```
int *pNumber = new int;
delete pNumber; // frees the memory
pNumber = nullptr; // sets pointer to null
// ...
delete pNumber; // harmless
```

The Heap program in Listing 10.4 demonstrates allocating a variable on the heap, using that variable, and deleting it.

### Listing 10.4 The Full Text of Heap.cpp

```cpp
#include <iostream>

int main()
{
    int localVariable = 5;
    int *pLocal = &localVariable;
    int *pHeap = new int;
    if (pHeap == nullptr)
    {
        std::cout << "Error! No memory for pHeap!!";
        return 1;
    }

    *pHeap = 7;
    std::cout << "localVariable: " << localVariable << "\n";
    std::cout << "*pLocal: " << *pLocal << "\n";
    std::cout << "*pHeap: " << *pHeap << "\n";
    delete pHeap;
    pHeap = new int;
    if (pHeap == nullptr)
    {
        std::cout << "Error! No memory for pHeap!!";
        return 1;
    }

    *pHeap = 9;
    std::cout << "*pHeap: " << *pHeap << "\n";
    delete pHeap;
    return 0;
}
```

The program has the following output:

```
localVariable: 5
*pLocal: 5
*pHeap: 7
*pHeap: 9
```

Line 5 declares and initializes a local variable. Line 6 declares and initializes a pointer with the address of the local variable. Line 7 declares another pointer but initializes it with the result obtained from calling new int. This allocates space on the heap for an int. Line 13 assigns the value 7 to the newly allocated memory. Line 14 displays the value of the local variable, and line 15 prints the value pointed to by pLocal. As expected, these are the same. Line 16 prints the value pointed to by pHeap. It shows that the value assigned in line 13 is, in fact, accessible.
