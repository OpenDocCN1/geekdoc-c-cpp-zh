
```c
void f2(void)
{
    f1(5, 'm', 3.7);
    // RL A
    // ...
}
```

The inputs a, b, and c are the arguments for f1. When f2 calls f1, three arguments are provided and their values are pushed onto the call stack. The table shows the addresses and values: every value has a unique address. The arguments are stored in different addresses of the computer's memory managed by the operating system and the hardware. A programmer has no control over the exact addresses used. The addresses can vary widely on different types of computers. This book uses 100, 101, ... for these addresses. By convention, the addresses start from a smaller number at the bottom and increase upward. The return location (RL) and the arguments together form a frame for the called function f1 (not f2). A frame occupies a contiguous chunk of memory. Table 2.3 shows a frame, with the symbols, addresses, and values.

| Frame | Symbol | Address | Value |
| :--- | :--- | :--- | :--- |
| f1 | c | 103 | 3.7 |
| | b | 102 | 'm' |
| | a | 101 | 5 |
| RL | | 100 | line 8 |

What happens when there is another function call? Consider the following example:

```c
void f1(int t, int u)
{
    // ...
}
void f2(int a, int b)
{
    f1(a - b, a + b);
    // RL B
    // ...
}
void f3(void)
{
    f2(5, -17);
    // RL A
    // ...
}
```

Function f3 calls f2 so f2's frame is pushed to the call stack. Argument a's value is 5 because that is the value given to a when f3 calls f2 at line 13. Similarly, the argument b's value is -17 because that is the value given to b when f3 calls f2 at line 13. Function f2 calls f1 and f1's frame is pushed onto the call stack. Argument t's value is 22 because that is the value of a - b at line 7. Similarly, the argument u's value is -12 because that is the value of a + b at line 7. Table 2.4 shows the two frames.

| Frame | Symbol | Address | Value |
| :--- | :--- | :--- | :--- |
| f1 | u | 105 | -12 |
| | t | 104 | 22 |
| | RL B | 103 | line 8 |
| f2 | b | 102 | -17 |
| | a | 101 | 5 |
| | RL A | 100 | line 14 |

## 2.3.3 Local Variables

If a function has local variables, then the local variables are stored in the call stack. Consider the following program:

```c
void f1(int k, int m, int p)
{
    int t = k + m;
    int u = m * p;
}
void f2(void)
{
    f1(5, 11, -8);
    // RA
}
```

The arguments k, m, and p are stored in the same frame above the return location. The local variables t and u are stored on the call stack above the arguments. Local variables are always stored on the stack, where they reside for the duration of the function call. They exist in contrast to “global variables”: global variables exist throughout the entire program’s execution. Global variables can lead to subtle bugs. In 1973, William Wulf and Mary Shaw wrote an article, “Global Variables Considered Harmful.” It explained why programmers should avoid global variables. The software community generally concurs, and the use of global variables has been strongly discouraged since then. Although C allows global variables, well-written software avoids global variables. The main problem is that global variables may be changed anywhere in a program. As the program becomes larger and more complex, it becomes increasingly harder to track the places where these global variables may change. Losing track of the changes can often lead to surprising behavior in the program. Although global variables are strongly discouraged, global constants are acceptable and commonly used because they cannot change.

## 2.3.4 Value Address

So far, all our functions’ return types have been void, i.e., the functions return no values. Functions can return values. Consider this example:

```c
int f1(int k, int m)
{
    return (k + m);
}
void f2(void)
{
    int u; // value unknown, must not assume it is zero
    u = f1(7, 6);
    // RA
}
```

The local variable u is inside f2 so it is in f2’s frame. The value of u is unknown before calling function f1. C does not initialize variables, so uninitialized variables could store any values (i.e., garbage). It is incorrect to assume that the value is zero. The address of u is stored in the call stack of f1’s frame. This address is called the value address (VA) because it is the address where the return value of function f1 will be stored. When the frame for f1 is constructed, one more row is added for the value address, and its value is the address of u, shown in Table 2.5 (a).

| Frame | Symbol | Address | Value | Frame | Symbol | Address | Value |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | m | 104 | 6 | | | | |
| f1 | k | 103 | 7 | | | | |
| | VA | 102 | 100 | | | | |
| | RL | 101 | RL A (line 9) | | | | |
| f2 | u | 100 | garbage | f2 | u | 100 | 13 |
| \multicolumn{4}{c}{(a)} | \multicolumn{4}{c}{(b)} |

When function f1 executes, it adds the values of k and m and gets 13. The value 13 replaces the value at address 100 (original garbage). After f1 finishes and its frame has been popped, the call stack will appear as Table 2.5 (b).

These are the rules of the call stack:

- When a function is called, the line number after this call is pushed onto the call stack. This line number is the “return location” (RL). This is the place where the program will continue after the called function finishes (i.e., returns).
- If the same function is called from multiple lines, then each call has a corresponding return location (the line after each function call).
- When a function finishes, the program continues from the line number stored at the top of the call stack. The top of the call stack is then popped.
- If a function has arguments, the arguments are stored above the return location.
- A function’s local variables are stored above the arguments.
- If a function returns a value, the value is written to a local variable in the caller’s frame. This variable’s address (called the “value address”, VA) is stored in the call stack.
- The arguments, local variables, value address, and the return location together form the frame of the called function.

Note that the caller (f2) is not obliged to store the return value of the callee (f1), and line 8 in the example above can be written as:

```c
f1(7, 2);
```

In this case, function f1 is called but the returned value is discarded. Since there is no need to store the return value, the value address is not pushed onto the call stack. The word return stops the function and the program continues from the return location; return can be used for two different purposes:

- If void is in front of the function’s name, the function does not return any value.
- If the function is not void, the word return assigns a value to the variable given by the value address in the call stack.

## 2.3.5 Arrays

The following example creates an array of five elements. Each element contains one integer, and the value is uninitialized. Thus, the values are marked as “garbage”.

```c
int arr[5];
```

If an array has five elements, the valid indexes are 0, 1, 2, 3, and 4. The first index is 0, not 1; the last index is 4, not 5. In general, if an array has n elements, the valid indexes are 0, 1, 2, ..., n - 1. Please remember that n is not a valid index. The addresses of an array's elements are always contiguous. Suppose 0 <= k < n (i.e., k is a valid index for an array with n elements). The following equation is always true:

| Symbol | Address | Value |
| :--- | :--- | :--- |
| arr[4] | 104 | garbage |
| arr[3] | 103 | garbage |
| arr[2] | 102 | garbage |
| arr[1] | 101 | garbage |
| arr[0] | 100 | garbage |

address of arr[k] = address of arr[0] + k x size of each element.
(2.1)

Each element of an array has the same size. Different data types have different sizes; for example, double uses 8 bytes and char uses 1 byte. The size of int is usually 4 bytes but can be 2 bytes in some machines. If an array's elements are not initialized, then the values are garbage (not necessarily zero). The following example initializes all the elements to zero:

```c
int arr[5] = {0}; // all elements are initialized to 0
```

The following line

```c
int arr[] = {-31, 52, 65, 49, -18}; // no need to give size between []
```

creates an array without giving the size. In this case, the compiler automatically calculates the size as 5. Please be aware that the size of arr is 5 times the size of one int. If the size of int is 4 (on most machines), then the size of arr is 20.

## 2.3.6 Retrieving Addresses

It is possible to get a variable's address by adding & in front of the variable. This address can be printed with the printf function by using the "%p" format specifier. The following example prints the addresses of a and c.

```c
// CH02:address.c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char ** argv)
{
    int a = 5;
    int c = 17;
    printf("a's address is %p, c's address is %p\n", &a, &c);
    return EXIT_SUCCESS;
}
```
