
## Table 985.1: Occurrence of postfix operators having particular operand types (as a percentage of all occurrences of each operator, with [ denoting array subscripting). Based on the translated form of this book's benchmark programs.

| Operator | Type | % | Operator | Type | % |
|---|---|---|---|---|---|
| v++ | int | 54.0 | [ | unsigned char | 5.1 |
| v-- | int | 52.5 | [ | other-types | 4.7 |
| [ | * | 38.0 | [ | int | 4.1 |
| v++ | long | 25.7 | v++ | unsigned long | 3.1 |
| * | * | 15.9 | v-- | unsigned short | 2.7 |
| [ | struct | 14.5 | v-- | unsigned char | 2.6 |
| v++ | unsigned int | 13.3 | [ | const char | 2.4 |
| [ | float | 12.0 | [ | unsigned long | 1.2 |
| v-- | unsigned int | 11.5 | v++ | long | 1.1 |
| [ | union | 10.2 | [ | unsigned int | 1.1 |
| v-- | * | 7.1 | v++ | unsigned short | 1.0 |
| [ | char | 6.8 | v++ | unsigned char | 1.0 |
| v-- | unsigned long | 6.1 | v-- | short | 1.0 |

## Table 985.2: Common token pairs involving ->, ., ->*, +, or -- (as a percentage of all occurrences of each token). Based on the visible form of the .c files.

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
|---|---|---|---|---|---|
| identifier -> | 9.8 | 97.5 | v++ ) | 41.4 | 1.4 |
| identifier v++ | 0.9 | 96.9 | v++ ; | 39.9 | 1.4 |
| identifier v-- | 0.1 | 96.1 | v++ ] | 4.6 | 1.3 |
| identifier . | 3.6 | 89.8 | v++ == | 7.6 | 0.7 |
| 1 | 20.3 | 15.4 | v-- ; | 58.4 | 0.3 |
| -> identifier | 100.0 | 10.1 | v-- ) | 29.1 | 0.1 |
| . identifier | 100.0 | 4.2 | | | |

- 77) Thus, an undeclared identifier is a violation of the syntax.

### Commentary

This fact was not explicitly pointed out in the C90 Standard, which led some people to believe that the behavior was undefined. The response to DR #163 specified the order in which requirements, given in the standard, needed to be read (to deduce the intended behavior).

### C++

The C++ Standard does not explicitly point out this consequence.

### Other Languages

Some languages regard a reference to an undeclared identifier as a violation of the language semantics that is required to be diagnosed by an implementation.

### Common Implementations

Most implementations treat undeclared identifiers as primary expressions. It is during the subsequent semantic processing where the diagnostic associated with this violation is generated. The diagnostic often points out that the identifier has not been declared rather than saying anything about syntax.

## 6.5.2.1 Array subscripting

### Constraints

One of the expressions shall have type “pointer to object type”, the other expression shall have integer type, and the result has type “type”.

### Commentary

Surprisingly there is no requirement that the pointer type be restricted to occurring as the left operand (because such a requirement invariably exists in other computer languages).

### Other Languages

Most languages require that the left operand have an array type. The implicit conversion of arrays to pointers is unique to C (and C++). A few languages (e.g., Awk, Perl, and Snobol 4) support the use of strings as indexes into arrays (they are called tables in Snobol 4).

### Coding Guidelines

Although the C Standard permits the operands to occur in any order, the pointer type nearly always appears (in source) as the left operand. Developers have not gotten into the habit of using any other operand ordering. Introductory books on C teach this operand order and many don't even mention that another order is permitted. There is nothing to be gained by specifying a particular operand order in a coding guideline; the alternative is very rarely seen.

### Example

The following all conform to this requirement:

```c
extern int arr[10];
extern int glob;

void f(void)
{
    glob+=arr;
    arr[glob]=9;
    arr[glob-1]=10;
    (arr+2)[3]=4["abcdefg"];
    "abc"[2]='z'; /* Ok, undefined behavior. */
}
```

### Semantics

6.5.2.1 A postfix expression followed by an expression in square brackets [] is a subscripted designation of an element of an array object.

### Commentary

Many developers do not think of square brackets, [], as being an operator. A single token would be sufficient to indicate an array subscript. However, existing practice in other languages and the advantages of the bracketing effect of using two tokens (it removes the need to use parentheses when the subscript expression is more complex than a unary-expression) were more important considerations.

Subscripted arrays are not as commonly seen in C source code as they are in programs written in other languages. Using pointers where arrays would be used in other languages, seems like a more natural fit in C. Among the reasons for this might be the support for pointer arithmetic available in C but not many other languages, and the automatic conversion of arrays to pointers to their first element.

### Other Languages

Many languages allow all of the subscripts in a multidimensional array access to appear within a single pair of square brackets (or parentheses for some languages), with each subscript being separated by a comma (rather like the arguments in a function call). In some languages subscripting an array is implied by the appearance of an expression to the right of an object having an array type.

### Common Implementations

Most processor instruction sets support one or more forms of addressing that is designed to handle the accessing of storage via array subscripting. In practice the pointer-to object type is often a value that is

## 6.5.2.1 Array subscripting

known at translation time (e.g., a file scope array object whose address is decided at link time). In this case the subscript value can be loaded into a register and a register with displacement addressing mode used (an almost universally available addressing mode).

Values contained within arrays are often accessed sequentially, one at a time. A common C practice is to assign the base address of the array to a pointer, access each element through that pointer, incrementing the pointer to move onto the next element.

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

data dependency Depending on the processor instruction set and the surrounding source code context, use of a pointer may result in more or less efficient machine code than an array access. However, looking at the code in a wider perspective, the use of pointers rather than arrays makes some optimizations significantly more difficult to implement. The problem is one of possible data dependencies— an optimizer needs to know what they are; and the analysis is significantly more difficult to perform when pointers rather than arrays are involved.

Scientific and engineering programs often spend a large amount of time within loops reading and writing array elements. Such programs tend to loop through elements of different arrays, performing some calculation involving each of them. When a processor can execute more than one instruction at the same time, finding the most efficient ordering is technically very difficult. The problem is knowing when the value read from an array element is going to be affected by the writing of a value to the same array. Knowing that there is no dependency between two accesses allows an optimizer to order them as it sees fit. (If there is a dependency, the operations must occur in the order as written.) The sequence of statements within a loop may also

loop unrolling 174 been unrolled, exposing dependencies between accesses in what were different iterations. The patterns of array reference usage have been studied in an attempt to generate faster machine code. The three types of array reference patterns are:

### Flow-dependent

```c
for (index = 1; index < 10; index++)
{
    A[index-1] = B[index];
    C[index] = A[index];
}
```
