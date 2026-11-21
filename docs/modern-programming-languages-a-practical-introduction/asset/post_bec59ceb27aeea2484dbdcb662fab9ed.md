
![](img/59c71329d91531d37012d04b9ebf1704_258_0.png)

## Chapter 14 Memory Management

### 14.1 Introduction

When a program runs, many different kinds of data must be stored in the computer's memory. The program itself must be stored in memory somewhere. Room must be found for the constant data used by the program: numeric constants, string constants, and so on. The values taken on by the program's variables must be stored in memory. Often, auxiliary data structures like the buffers for files must be allocated in memory. And, of course, memory space must be allocated to satisfy explicit program requests; for example, a malloc in C or a new in Java.

You may have noticed that every sentence in the last paragraph is in the passive voice—room “must be found,” values “must be stored,” memory space “must be allocated.” Who does all this finding, storing, and allocating? Static code and data are allocated in memory by the loader, before the program begins running, as was shown in Chapter 4. But an interesting hidden player is at work here: runtime memory management. Most modern languages require a complex and largely hidden library of runtime support code to perform the chores of dynamic memory allocation.

### 14.2 A Memory Model Using Java Arrays

The techniques of memory management are slightly different for every different combination of language, operating system, and memory architecture. This chapter will assume that the operating system grants each running program one or more fixed-size regions of memory to use for its dynamic allocation. Today's general-purpose computers have operating systems and memory architectures that are more flexible and more complicated than this. The end of the chapter will return to some of these complications. For now, this simple model will suffice to illustrate some key ideas of memory management.

To make this more concrete (and to get more practice with Java), let's look at implementations of some memory-management techniques in Java. This requires a piece of Java not addressed in Chapter 13—arrays. Here is an example of an array declaration and initialization in Java:

```
int[] a = null;
```

This declares a to be a reference to an array of int values and initializes it to null. An array is really an object, so all the things you read in Chapter 13 about references and reference-type variables apply to arrays too. The type int[] means an array of int values. In general, to specify an array type in Java, give the element type followed by a pair of square brackets. For example, char[] is the type for arrays of char values and String[] is the type for arrays of strings. (String[][] is the type for arrays of arrays of strings—in effect, two-dimensional arrays of strings—but this book will not be using arrays of more than one dimension.) The declaration above initializes a to null, so although a can hold a reference to an array of int values, it does not initially hold a reference to anything.

To make a be a reference to an array, allocate an array and assign the reference to a like this:

```
a = new int[100];
```

This creates a new array of 100 int values and stores a reference to that new array in a. To create an array you use the keyword new, much as when creating an object; but instead of constructor parameters, you give the size of the array in square brackets: a could have been declared and had an array allocated for it in one line like this:

```
int[] a = new int[100];
```

This loop stores the value 5 in each of the 100 elements of the array.

```
int i = 0;
while (i < a.length) {
    a[i] = 5;
    i++;
}
```

The elements of the array are referred to using the indexing notation array[index], where array is an expression whose value is an array reference and index is an expression of type int. The indexes of arrays in Java always start at zero, so the expression a[0] refers to the first element of array a. Since a has 100 elements, the indexes of those elements range from 0 to 99. An expression array[index] can be used anywhere a variable is permitted in Java. You can assign to it, use its value in an expression, or pass it as a parameter. (If the array element happens to be an object, you can even call one of its methods.) You can get the number of elements in an array using the expression a.length. Notice that the example above used (i<a.length) instead of (i<a.length). This is because the loop shouldn't run when i is equal to 100; the last legal index is 99.

Arrays are a particular strength of imperative languages. Many important computational problems are best solved using arrays whose contents change as the program runs. For example, programs that simulate the formation of physical systems, from galaxies to planetary climates to molecular structures, often model the systems using large arrays. Such problems are difficult to solve efficiently using a programming language that lacks arrays, like a purely functional language. (ML has arrays—one of the non-functional parts of the language that was skipped.)

Getting back to memory management, it is assumed that the operating system grants each running program one or more fixed-size regions of memory to use for its dynamic allocation. These regions of memory will be treated as int[] arrays. The memory-management techniques that are implemented in the following pages will be Java classes of this form:

```
public class MemoryManager {
private int[] memory;
/**
 * MemoryManager constructor.
 * @param initialMemory the int[] of memory to manage
 */
public MemoryManager(int[] initialMemory) {
memory = initialMemory;
}
... 
}
```

The initial memory array is an argument to the constructor. Imagine that this is one of those fixed-size regions of memory for dynamic allocation granted by the operating system to the running program. The memory manager provides methods that can be called by the running program to allocate and deallocate blocks of addresses within the memory array.

Needless to say, you would probably not actually implement memory management for a real language system in this way. The goal in presenting memory managers as Java objects is to illustrate some of the algorithms and to give you more practice reading and writing Java.

### 14.3 Stacks

Chapter 12 looked at the question of finding memory locations for variables. In particular, it looked at the organization of activation records—blocks of memory that contain variables and other data specific to an activation of a function. You saw that the simplest way to implement activation records is to allocate them statically. This implementation does not require any runtime memory management, since the loader finds space for all statically allocated blocks of data before the program begins running.

You also saw in Chapter 12 that static allocation of activation records is sufficient only if the function cannot have two records active at the same time. In particular, it works only if the function is not recursive. Since most modern languages, including modern dialects of older languages, do allow recursion, we need to consider how to allocate activation records at runtime. For many languages, activation records form a stack at runtime. They are pushed on call and popped on return. How can allocate and deallocation for such a stack of activation records be implemented? This is one of the simplest memory-management problems. The memory manager can take advantage of the stack order—the fact that the first activation record allocated will be the last one deallocated.

The following implementation of a stack manager places the activation records in the memory array, starting at the highest addresses and growing downward.1 This illustration shows an initial, empty memory array of eight words. The stack manager records the address of the top of the stack. Initially top is 8, since the stack is growing downwards from the highest addresses and is initially empty.

![](img/59c71329d91531d37012d04b9ebf1704_262_0.png)

Throughout this chapter, free areas of the memory array will be shown in gray. These are addresses that are not currently allocated to the running program.

Suppose the running program now needs an activation record of three words. It requests the allocation from the stack manager. In this model, the stack manager is a reference into an object that manages the memory array. The running program calls the method m.push(3), telling the stack manager how many words are needed. That method returns the address 5—the first address in a block of three words now allocated to the running program. The memory array now looks like this:
