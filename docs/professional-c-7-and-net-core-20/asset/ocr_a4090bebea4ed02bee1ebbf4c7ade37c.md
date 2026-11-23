Compiling and running this code gives output similar to this:

```
Size of CurrencyStruct is 16
Address of amount1 is 0x2D9D0CD7C0
Address of amount2 is 0x2D9D0CD7B0
Address of pDollars is 0x2D9D0CD7A8
Address of pCents is 0x2D9D0CD7A0
Address of pCents is 0x2D9D0CD798
amount1 contains $ 20.50
amount2 has address 0x2D9D0CD7B0 and contains $ 0.0
Amount of pCents is now 0x2D9D0CD799
With
amount1.Dollars has address 0x2D9C921A70
amount1.Cents has address 0x2D92C91A78
amount3 contains $ -100.0
```

Notice in this output the uninitialized value of amount2 that is displayed, and notice that the size of the CurrencyStruct struct is 16—somewhat larger than you would expect given the size of its fields (a long and a byte should total 9 bytes).

# Using Pointers to Optimize Performance

Until now, all the examples have been designed to demonstrate the various things that you can do with pointers. You have played around with memory in a way that is probably interesting only to people who like to know what’s happening under the hood, but that doesn’t really help you write better code. Now you’re going to apply your understanding of pointers and see an example of how judicious use of pointers has a significant performance benefit.

# Creating Stack-Based Arrays

This section explores one of the main areas in which pointers can be useful: creating high-performance, low-overhead arrays on the stack. As discussed in Chapter 2, “Core C#,” C# includes rich support for handling arrays. Chapter 7, “Arrays,” give more details on arrays. Although C# makes it very easy to use both one-dimensional and rectangular or jagged multidimensional arrays, it suffers from the disadvantage that these arrays are actually objects; they are instances of System.Array. This means that the arrays are stored on the heap, with all the overhead that this involves. There may be occasions when you need to create a short-lived, high-performance array and don’t want the overhead of reference objects. You can do this by using pointers, although this is easy only for one-dimensional arrays.

To create a high-performance array, you need to use a keyword: stackalloc. The stackalloc command instructs the .NET runtime to allocate an amount of memory on the stack. When you call stackalloc, you need to supply it with two pieces of information:

+   - The type of data you want to store
+   - The number of these data items you need to store

For example, to allocate enough memory to store 10 decimal data items, you can write the following:

```
decimal* pDecimals = stackalloc decimal[10];
```

This command simply allocates the stack memory; it does not attempt to initialize the memory to any default value. This is fine for the purpose of this example because you are creating a high-performance array, and initializing values unnecessarily would hurt performance.

Similarly, to store 20 double data items, you write this:

```
double* pDoubles = stackalloc double[20];
```

Although this line of code specifies the number of variables to store as a constant, this can equally be a quantity evaluated at runtime. Therefore, you can write the previous example like this:

```
int size;
size = 20; // or some other value calculated at runtime
double* pDoubles = stackalloc double[size];
```