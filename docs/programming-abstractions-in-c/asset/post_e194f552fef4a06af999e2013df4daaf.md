
- The stack frame for a method call includes an entry identified by the keyword `this` that identifies the current object.

- C++ uses the `->` operator to select a member of a structure or an object given a pointer to that value.

- There is a special pointer value called `NULL`, which is used to indicate that a pointer does not refer to anything.

- Reference parameters are implemented in C++ by storing a pointer to the calling argument in the stack frame.

- Like most languages, C++ includes a built-in `array` type for storing an ordered, homogenous collection of elements. As in a vector, each element in an array has an integer index that begins with 0.

- Arrays are declared by specifying the size in square brackets after the name of the array. The size specified in the declaration is called the *allocated size* of the array and is typically larger than the *effective size*, which is the actual number of elements in use.

- Arrays in C++ are interpreted internally as a pointer to their first element. An important implication of this design is that passing an array as a parameter does not copy the elements. Instead, the function stores the address of the array in the caller. As a result, if a function changes the values of any elements of an array passed as a parameter, those changes will be visible to the caller.

- C++ defines arithmetic on pointers so that adding an integer to a pointer generates the address of an array element that number of index positions further down in the array. Thus, if the pointer `p` points to `array[0]`, the expression `p + 2` points to `array[2]`.

- The idiomatic pattern `*p++` returns the value to which `p` currently points and then increments `p` so that it points to the next element in an array of that type.

- Most computers use the von Neumann architecture, in which machine-language instructions are stored in the same memory as any other kind of data. As a result, it is possible to define a pointer to a function as the address of its first instruction.

- In C++, the declaration of a variable or parameter of type pointer-to-function must specify the types of the parameters and the function result. The syntactic form of the declaration is illustrated by the following example, which appears in the argument list to the `plot` function:

```
double (*fn) (double)
```

This declaration specifies that the parameter `fn` is a pointer to a function taking one argument of type `double` and returning a `double` as its result.

## Review questions

- 1. Define the following terms: bit, byte, and word.

- 2. What is the etymology of the word bit?

- 3. How many bytes of memory are there in a 2GB machine?

- 4. Convert each of the following decimal numbers to its hexadecimal equivalent:
  - a) 17
  - b) 256
  - c) 1729
  - d) 2766

- 5. Convert each of the following hexadecimal numbers to decimal:
  - a) 17
  - b) 64
  - c) CC
  - d) FAD

- 6. How many bytes does C++ assign to a value of type char? How many bytes are typically required for a value of type double?

- 7. What are the three memory regions in which values can be stored in a C++ program?

- 8. True or false: In C++, values of type char always require one byte of memory.

- 9. True or false: In C++, values of type int always require four bytes of memory.

- 10. If a machine uses two's complement arithmetic to represent negative numbers, what is the internal representation of -7 in a 32-bit integer format?

- 11. What is the purpose of the sizeof operator? How do you use it?

- 12. What is an address?

- 13. What is an lvalue?

- 14. What reasons for using pointers are cited in this chapter?

- 15. What are the types of the variables introduced by the following declaration:

```
int * p1, p2;
```

- 16. What are the two fundamental pointer operations? Which one corresponds to the term dereferencing?

- 17. Explain the difference between pointer assignment and value assignment.

- 18. Assuming that variables of type `int` and all pointers require four bytes of memory, draw a diagram showing a portion of the stack frame that contains the following declarations:

```
int v1 = 10;
int v2 = 25;
int *p1 = &v1;
int *p2 = &v2;
```

In your diagram, trace through the operation of these statements:

```
*p1 = *p2;
p2 = p1;
*p2 = *p1 + *p2;
```

- 19. True or false: For any variable `x`, the expression `*&x` is essentially a synonym for `x`.

- 20. True or false: For any variable `p`, the expression `&*p` is essentially a synonym for `p`.

- 21. How are pointers used in the implementation of call by reference?

- 22. Write array declarations for the following array variables:
  - a) An array `realArray` consisting of 100 floating-point values
  - b) An array `inUse` consisting of 16 Boolean values
  - c) An array `lines` that can hold up to 1000 strings

Remember to declare constants to specify the allocated size for these arrays.

- 23. Write the variable declaration and `for` loop necessary to create and initialize the following integer array:

| squares | 0 | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

- 24. What is the difference between the allocated size and the effective size of an array?

- 25. Assuming that `intArray` is declared as

`int intArray[10];`

and that `j` is an integer variable, describe the steps the computer would take to determine the value of the following expression:

`intArray[j + 3];`

- 26. If `array` is declared to be an array, describe the distinction between the expressions

`array[2]`

and

`array + 2`

- 27. Assume that variables of type `double` take up eight bytes on the computer system you are using. If the base address of the array `doubleArray` is FF00, what is the address value of `doubleArray + 5`?

- 28. True or false: If `p` is a pointer variable, the expression `p++` adds 1 to the internal representation of `p`.

- 29. Describe the effect of the idiomatic C++ expression

`*p++`

- 30. In the expression `*p++`, which operator (`*` or `++`) is applied first. In general, what rule does C use to determine the precedence of unary operators?

- 31. What feature of the von Neumann architecture makes it possible to define pointers to functions?

- 32. Describe the difference in the declarations

`char *fn1(string);`

and

`char (*fn1)(string);`

- 33. How would you declare a variable `fn` as a pointer to a function taking two integers and returning a Boolean value?

- 34. What is the rule governing the return value of a comparison function?

## Exercises

1. As you know from the chapter, integers are represented inside the computer as a sequence of bits, each of which is a single digit in the binary number system and can therefore have only the value 0 or 1. With N bits, you can represent 2^N distinct integers. For example, three bits are sufficient to represent the eight (2^3) integers between 0 and 7, as follows:

- 000 -> 0
- 001 -> 1
- 010 -> 2
- 011 -> 3
- 100 -> 4
- 101 -> 5
- 110 -> 6
- 111 -> 7

The bit patterns for these integers follow a recursive pattern. The binary numbers with N bits consist of the following two sets in order:

- All binary numbers with N - 1 bits preceded by a 0.
- All binary numbers with N - 1 bits preceded by a 1.

Write a recursive function

```
void generateBinaryCode(int nBits);
```

that generates the bit patterns for the binary representation of all integers that can be represented using the specified number of bits. For example, calling generateBinaryCode(3) should produce the following output:

![](img/0b1a45d6f24e03accf8c3b950de16661_529_0.png)

2. Although the binary coding used in exercise 1 is ideal for most applications, it has certain drawbacks. As you count in standard binary notation, there are some points in the sequence at which several bits change at the same time. For example, in the three-bit binary code, the value of every bit changes as you move from 3 (011) to 4 (100).
