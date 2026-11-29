# 6.5.2.1 Array subscripting

known at translation time (e.g., a file scope array object whose address is decided at link time). In this case the subscript value can be loaded into a register and a register with displacement addressing mode used (an almost universally available addressing mode).

Values contained within arrays are often accessed sequentially, one at a time. A common C practice is to assign the base address of the array to a pointer, access each element through that pointer, incrementing the pointer to move onto the next element.

```
```c
#define NUM_ELEMS (20)

extern int a[NUM_ELEMS];

void f(void)
{
    int *p = a;

    while (p != a+NUM_ELEMS)
    {
        /* Do something involving:
         * Do something involving:
         *
         * p will need to be incremented before the loop goes around again.
         */

        ;

    }

    for (int a_index=0; a_index < NUM_ELEMS; a_index++)
    {
        /* Do something involving:
         *
         * a[a_index]
         */

    }
}
```
```

data dependency Depending on the processor instruction set and the surrounding source code context, use of a pointer may result in more or less efficient machine code than an array access. However, looking at the code in a wider perspective, the use of pointers rather than arrays makes some optimizations significantly more difficult to implement. The problem is one of possible data dependencies— an optimizer needs to know what they are; and the analysis is significantly more difficult to perform when pointers rather than arrays are involved.

Scientific and engineering programs often spend a large amount of time within loops reading and writing array elements. Such programs tend to loop through elements of different arrays, performing some calculation involving each of them. When a processor can execute more than one instruction at the same time, finding the most efficient ordering is technically very difficult. The problem is knowing when the value read from an array element is going to be affected by the writing of a value to the same array. Knowing that there is no dependency between two accesses allows an optimizer to order them as it sees fit. (If there is a dependency, the operations must occur in the order as written.) The sequence of statements within a loop may also

loop unrolling 174 been unrolled, exposing dependencies between accesses in what were different iterations. The patterns of array reference usage have been studied in an attempt to generate faster machine code. The three types of array reference patterns are:

# Flow-dependent

```
```c
for (index = 1; index < 10; index++)
{
    A[index-1] = B[index];
    C[index] = A[index];
}
```
```