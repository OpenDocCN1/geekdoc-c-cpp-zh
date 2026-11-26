
![](img/570d1241c963f2cc16893c13be889b10_499_0.png)

Fig. 16.1 Schematic representation of how the push and pop operations work on a stack of 6 elements. ps is the pointer to the stack. Note how after a pop operation, the extracted element has not physically been removed from the memory. Nevertheless, it is no longer part of the stack (those elements are shown in grey) and can be overwritten with the successive push operations.

## 16.1.1 Queues and stacks

Two other very common linear data structures are the _queue_ and the _stack_. These structures allow one to store data and read (remove) them in a fixed order. The queue is based on a FIFO type of strategy, short for _First-In, First-Out_, i.e., the element which is first inserted in the queue is also the first one to leave it when one of its elements is requested. Think of people waiting in queue for example. Instead, in case of a stack we follow a strategy of the _LIFO_ type, short for _Last-In, First-Out_, i.e., when an element of the structure is requested, the last stored element is returned. For example, think of a stack of plates (to which we can only add or remove plates on top).

The two basic operations we apply to these types of data structures consist in entering and removing an element. In case of a stack these operations have conventional names: _push_ to enter and _pop_ to remove. In Listing 16.1 we give an example of functions performing these two operations (neglecting, for the moment, whether we need to resize the structure or not).

```c
void push(dataStruct *pStack, dataType newItem) {
  pStack->data[pStack->numData++] = newItem;
}

dataType pop(dataStruct *pStack) {
  if (pStack->numData > 0) {
    return pStack->data[--pStack->numData];
  }
  else {
    fprintf(stderr, "ERROR: pop on an empty stack!");
    exit(EXIT_FAILURE);
  }
}
```

Listing 16.1 Functions to insert and extract a stack element.

The variable numData indicates the size of the stack and also the first empty location for a push operation; `numData-1` indicates the element returned by a pop. In Figure 16.1 we schematically show how the two functions we just described work.

### Hands on 16.2 - Calculator with Reverse Polish notation

![](img/570d1241c963f2cc16893c13be889b10_500_0.png)

Write a program simulating a calculator with Reverse Polish notation (box on page 472). The program reads the user's input from the keyboard. The input may consist of any number, the symbols of the 4 basic operations, plus a character terminating the program (for example, q for quit). We suggest to use the library function `strtod` to convert a string into a double type variable. The data given by the user have to be managed with a stack.

![](img/570d1241c963f2cc16893c13be889b10_500_1.png)

Fig. 16.2 Schematic representation of how a queue works. First we show the result of inserting the number 21 and next, the one after the two elements have been deleted. The arrows indicate the memory locations where to insert (white arrow) or extract (black arrow) an element.

Managing a queue is not any harder than managing a stack. Therefore, we leave it as an exercise for the reader to write the appropriate functions to enter and remove an element from this type of data structure. In Figure 16.2 we schematically show the rules to efficiently manage a queue. Two indices are required, indicating in every moment the location containing the element that can be removed (black arrow) and the location where the next element can be stored (white arrow). Using two indices (instead of one, as we did up to now) allows us to remove an element without having to move the whole queue to the beginning of the vector (which would be inefficient). However, updating the two indices is a more delicate operation. When an index reaches the end of the memory vector containing the queue, we need to redirect it to the beginning of the vector. To this purpose, imagine the vector is folded on itself in a circular shape.

Another delicate issue concerns how to deal with a queue whose size reaches that of the vector containing it. Please note that the queue starting and ending points no longer necessarily coincide with those of the vector. So, we cannot simply add other memory locations to the vector. We also need to copy some elements of the queue in the new piece of vector to re-establish the consecutive order of all the elements in the queue. Copying part of the elements takes O(N) operations and is a demanding task. We advise to estimate the memory space required to store the queue beforehand, so as to avoid resizing as much as possible. Moreover, if we do need to resize a queue, it is convenient to follow the rule given in Section 16.1 and double its length.

### Hands on 16.3 - Managing a queue

![](img/570d1241c963f2cc16893c13be889b10_501_0.png)

Write two functions to enter and remove an element from a queue. Pay particular attention to the index management, the size of the queue (compare it to the vector size) and all operations required to correctly resize the vector.

## 16.1.2 Linked lists

In Chapter 13 we already introduced and vastly discussed linked lists. We reconsider them here only for completeness. Given they are not a very efficient data structure, we do not dedicate too much space to their description.

Each element of a linked list contains the stored data item and a pointer to the next element. In a doubly linked list, they also have a second pointer to the preceding element. A linked list is an ordered data set. If the order is not required, we can use a bucket which is as efficient as a linked list and easier to program. Figure 16.3 contains some examples of (singly or doubly) linked lists. The pointers allow one to run through the list from head to tail (and the other way around for the doubly linked lists). The head element does not contain any data. So, it cannot be removed from the list. The pointer to the tail element takes the value NULL to indicate no further elements follow next. Sometimes, the last element points to the head of the list, thus creating a circular structure.

![](img/570d1241c963f2cc16893c13be889b10_501_1.png)

Fig. 16.3 Singly (a) and doubly (b) linked lists. The arrows represent the pointers to the list elements.

Determining the order of the list elements by means of pointers is convenient for two reasons:

- the elements of the lists can be kept in memory with a vector in which they appear in a different order than the one determined by the pointers;
- inserting and removing an element require a number of operations which is independent of the size of the list.

In Figure 16.4 we schematically show how to update pointers of a singly linked list (the operations are analogous for doubly linked ones) when inserting or removing an element. Also in Figure 16.4, on the right, we show one possible way to store the elements of the list in memory. Note that it does not correspond to the order of the list. When a new element is entered, it can be placed at the end of the vector (where there is certainly some free space), even if it occupies a more central location in the list.

![](img/570d1241c963f2cc16893c13be889b10_502_0.png)

Fig. 16.4. On the left, the elementary operations on the linked list: inserting the element 4 (first to second line) and removing the element 2 (second to third line). On the right, a possible way to store the data in the computer memory is given. The unused locations are colored in gray.

At the price of using pointers, the linked lists offer some advantages with respect to the other linear structures we already discussed. For instance, compared to the bucket structure there is an order. Compared to a queue or stack, we can insert or delete elements at any point of the list and not just at its extremes.

Nevertheless, the linked lists suffer some limitations making them inefficient structures. For example, for a linked list of length N we have that:

- to insert an element in the correct position, we need to run neatly through the list until we reach this position, which necessarily takes O(N) operations;
- although the list has an order, searching an element in the list
