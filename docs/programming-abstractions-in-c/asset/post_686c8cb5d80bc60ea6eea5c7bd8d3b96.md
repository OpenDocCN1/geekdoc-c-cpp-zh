
![](img/0b1a45d6f24e03accf8c3b950de16661_512_0.png)

The name list represents an array but can also be used as a pointer value. When it is used as a pointer, list is defined to be the address of the initial element in the array. Thus, if the compiler encounters the variable name list on its own, without any subscript after it, it translates the array name into the pointer value at which the array begins in memory.

One of the most important implications of the way that C++ treats arrays as pointers is that array parameters appear to be shared with the calling argument even though no explicit call by reference is involved. You can, for example, implement an array-based version of the selection sort algorithm as follows:

```
void sort(int array[], int n) {
    for (int lh = 0; lh < n; lh++) {
        int rh = lh;
        for (int i = lh + 1; i < n; i++) {
            if (array[i] < array[rh]) rh = i;
        }
        swap(array[lh], array[rh]);
    }
}
```

This function correctly sorts the array passed by the caller because the function initializes the array parameter by copying the address of the calling argument. The function then selects elements from the array using that address, which means that the elements are the ones in the calling argument.

The sort function would work exactly the same way if you had written its prototype like this:

```
void sort(int *array, int n)
```

In this case, the first argument is declared as a pointer, but the effect is the same as in the original implementation, which declared this parameter as an array. In either case, the value stored in the stack frame under the name array is the address of the initial element of the calling argument. Inside the machine, the declarations are equivalent. No matter which of these forms you use in the declaration, you can apply the same operations to the variable array.

As a general rule, you should declare parameters in the way that reflects their use. If you intend to use a parameter as an array and select elements from it, you should declare that parameter as an array. If you intend to use the parameter as a pointer and dereference it, you should declare it as a pointer.

The crucial difference between arrays and pointers in C++ comes into play when variables are originally declared, not when those values are passed as parameters. The fundamental distinction between the declaration

```
int array[5];
```

and the declaration

```
int *p;
```

is one of memory allocation. The first declaration reserves five consecutive words of memory capable of holding the array elements. The second declaration reserves only a single word, which is large enough to hold a machine address. The implication of this distinction is important for you to keep in mind. If you declare an array, you have storage to work with; if you declare a pointer variable, that variable is not associated with any storage until you initialize it.

The simplest way to initialize a pointer to an array is to copy the base address of an existing array into the pointer variable. As an example, if you were to write the statement

```
p = array;
```

after making the preceding declarations, the pointer variable `p` would point to the same address used for `array`, and you could use the two names interchangeably.

The technique of setting a pointer to the address of an existing array is rather limited. After all, if you already have an array name, you might as well use it. Assigning that name to a pointer does not really do you any good. The real advantage of using a pointer as an array comes from the fact that you can initialize that pointer to new memory that has not previously been allocated, which allows you to create new arrays as the program runs. This technique is described later in Chapter 12.

## Pointer arithmetic

In C++, you can apply the operators + and - to pointers. The results are similar to the familiar arithmetic operations in certain respects but different in others. The process of applying these operators to pointer values is called *pointer arithmetic*.

Pointer arithmetic is defined by a simple rule. If `p` is a pointer to the initial element in an array `array`, and `k` is an integer, the following identity always holds:

```
p + k is defined to be array[k]
```

In other words, if you add an integer `k` to a pointer value, the result is the address of the array element at index `k` for an array beginning at the original pointer address.

To illustrate how this rule applies, suppose that a function contains the following declarations:

```
double list[3];
double *p;
```

Each of these variables is given space in the frame for this function. For the array variable `list`, the compiler allocates space for the three elements in the array, each of which is large enough to hold a `double`. For `p`, the compiler allocates enough space for a pointer, which will be used to hold the address of some value of type `double`. If the stack frame begins at location `FFA0`, the memory allocation looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_514_0.png)

Since no values have been assigned to any of these memory locations, their initial contents are undefined. Suppose that you use the following assignment statements to store values in each of the array elements:

```
list[0] = 1.0;
list[1] = 1.1;
list[2] = 1.2;
```

and initialize the pointer variable `p` to the beginning of the array by executing the assignment statement:

```
p = list;
```

or, equally,

```
p = &list[0];
```

After these assignments, the stack frame holds the following values:

![](img/0b1a45d6f24e03accf8c3b950de16661_515_0.png)

In this diagram, p now points to the initial address in the array list. If you add an integer k to the pointer p, the result is the address corresponding to the array element at index position k. For example, if a program contained the expression

```
p + 2
```

the result of evaluating this expression would be a new pointer value that references list[2]. Thus, in the preceding diagram, in which p points to address FFA0, p + 2 points to the address of the element that appears two elements later in the array, which is at address FFB0.

It's important to note that pointer addition is not equivalent to traditional addition because the calculation must take into account the size of the base type. In this example, for each unit that is added to a pointer value, the internal numeric value must be increased by eight to take account of the fact that a double requires eight bytes.

The C++ compiler interprets subtraction of an integer from a pointer in a similar way. The expression

```
p - k
```

in which p is a pointer and k is an integer, computes the address of an array element located k elements before the address currently indicated by p. Thus, if you had set p to the address of list[1] using

```
p = &list[1];
```

the addresses corresponding to p - 1 and p + 1 would be the addresses of list[0] and list[2], respectively.

The arithmetic operations *, /, and % make no sense for pointers and cannot be used with pointer operands. Moreover, the uses of + and - with pointers are limited. In C, you can add or subtract an integer from a pointer, but you cannot, for example, add two pointers together.

The only other arithmetic operation defined for pointers is subtracting one pointer from another. The expression

```
p1 - p2
```

is defined to return the number of array elements between the current values of p1 and p2. For example, if p1 points at list[2] and p2 points at list[0], the expression

```
p1 - p2
```

has the value 2, since there are two elements between the current pointer values.

## Incrementing and decrementing pointers

Knowing the rules for pointer arithmetic makes it possible to understand one of the most common idiomatic constructions in C++, which is the expression

```
*p++
```

In this expression, the * operator and the ++ operator compete for the operand p. Because unary operators in C++ are evaluated in right-to-left order, the ++ takes precedence over the *, so the compiler interprets this expression as if it had been written like this:

```
*(p++)
```

As you learned in Chapter 1, the postfix ++ operator increments the value of p and then returns the value that p had prior to the increment operation. Since p is a pointer, the increment operation uses pointer arithmetic. Thus, adding 1 to the value of p creates a pointer to the next element in the array. If p originally pointed to arr[0], for example, the increment operation would cause it to point to arr[1]. Thus, the expression

```
*p++
```

has the following meaning in English:

> Dereference the pointer p and return as an lvalue the object to which it currently points. As a side effect, increment the value of p so that, if the original lvalue was an element in an array, the new value of p points to the next element in that array.
