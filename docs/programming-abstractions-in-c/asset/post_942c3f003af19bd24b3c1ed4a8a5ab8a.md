
enough of a sense of how variables are assigned to memory to cover the topic of pointers, which are introduced in the following section. In Chapter 12, you'll have a chance to get back to memory diagrams and learn more about strategies for memory allocation.

## 11.2 Pointers

One of the principles behind the design of C++ is that programmers should have as much access as possible to the facilities provided by the underlying hardware. For this reason, C++ makes the fact that memory locations have addresses visible to the programmer. A data item whose value is an address in memory is called a pointer. In many high-level programming languages, pointers are used sparingly because those languages provide other mechanisms that eliminate much of the need for pointers. The Java programming language, for example, hides pointers from the programmer altogether. In C++, pointers are pervasive, and it is impossible to understand most professional C++ programs without knowing how pointers work.

In C++, pointers serve several purposes, of which the following are the most important:

- Pointers allow you to refer to a large data structure in a compact way. Data structures in a program can become arbitrarily large. No matter how large they grow, however, the data structures still reside somewhere in the computer's memory and therefore have an address. Pointers allow you to use the address as a shorthand for the complete value. Because a memory address typically fits in four bytes of memory, this strategy offers considerable space savings when the data structures themselves are large.

- Pointers make it possible to reserve new memory during program execution. Up to now, the only memory you could use in your programs was the memory assigned to variables that you have declared explicitly. In many applications, it is convenient to acquire new memory as the program runs and to refer to that memory using pointers. This strategy is discussed in the section on “Dynamic allocation” in Chapter 12.

- Pointers can be used to record relationships among data items. In advanced programming applications, pointers are used extensively to model connections between individual data values. For example, programmers often indicate that one data item follows another in a conceptual sequence by including a pointer to the second item in the internal representation of the first. Data structures that use pointers to create connections between individual components are called linked structures. Linked structures play a critical role in implementing many of the abstract data types you will encounter later in this book.

### Using addresses as data values

In C++, any expression that refers to an internal memory location capable of storing data is called an **_lvalue_** (pronounced "ell-value"). The _l_ at the beginning of _lvalue_ comes from the observation that lvalues can appear on the left side of an assignment statement in C++. For example, simple variables are lvalues because you can write a statement like

```
x = 1.0;
```

Many values in C++, however, are not lvalues. For example, constants are not lvalues because a constant cannot be changed. Similarly, although the result of an arithmetic expression is a value, it is not an lvalue, because you cannot assign a new value to the result of an arithmetic expression.

The following properties apply to lvalues in C++:

- Every lvalue is stored somewhere in memory and therefore has an address.
- Once it has been declared, the address of an lvalue never changes, even though the contents of those memory locations may change.
- The address of an lvalue is a pointer value, which can be stored in memory and manipulated as data.

### Declaring pointer variables

As with all other variables in C++, you must declare pointer variables before you use them. To declare a variable as a pointer, all you need to do is add an asterisk (*) before the variable name in the declaration. For example, the line

```
int *p;
```

declares p to be of the conceptual type pointer-to-int. Similarly, the line

```
char *cptr;
```

declares cptr to be of type pointer-to-char. These two types—pointer-to-int and pointer-to-char—are distinct in C++, even though each of them is represented internally as an address. To use the value at that address, the compiler needs to know how to interpret it and therefore requires that its type be specified explicitly. The value at the address specified by a pointer is called its **target**. The type of that target value is called the **base type** for the pointer. Thus, the type pointer-to-int has **int** as its base type.

It is important to note that the asterisk symbol used to indicate that a variable is a pointer belongs syntactically with the variable name and not with the base type. If you use the same declaration to declare two pointers of the same type, you need to mark each of the variables with an asterisk, as in

```
int *p1, *p2;
```

The declaration

```
int *p1, p2;
```

declares p1 as a pointer to an integer, but declares p2 as an integer variable.

### The fundamental pointer operations

C++ defines two operators that allow you to move back and forth between a pointer and its target value:

- & Address-of
- * Value-pointed-to

The & operator takes an lvalue as its operand and returns the memory address in which that lvalue is stored. The * operator takes a value of any pointer type and returns the lvalue to which it points. This operation is called dereferencing the pointer. The * operation produces an lvalue, which means that you can assign a value to a dereferenced pointer.

The easiest way to illustrate these operators is by example. Consider the declarations

```
int x, y;
int *p1, *p2;
```

These declarations allocate memory for four words, two of type int and two of type pointer-to-int. For concreteness, let's suppose that these values are stored on the stack at the machine addresses indicated by the following diagram:

| Address | Variable |
| :--- | :--- |
| FF00 | x |
| FF04 | y |
| FF08 | p1 |
| FF0C | p2 |

Given these declarations, you can assign values to x and y just as you always have. For example, executing the assignment statements

```
x = 42;
y = 163;
```

results in the following memory state:

| Address | Value | Label |
|---|---|---|
| FF00 | 42 | x |
| FF04 | 163 | y |
| FF08 | | p1 |
| FF0C | | p2 |

To initialize the pointer variables p1 and p2, you need to assign values that represent the addresses of some integer objects. In C++, the operator that produces addresses is the & operator. You can use assignment and the & operator to make p1 point to y and p2 point to x like this:

```
p1 = &y;
p2 = &x;
```

These assignments leave memory in the following state:

| Address | Value | Label |
|---|---|---|
| FF00 | 42 | x |
| FF04 | 163 | y |
| FF08 | FF04 | p1 |
| FF0C | FF00 | p2 |

The variable p1 contains the value FF04, which is the address of the variable y. Similarly, p2 contains the value FF00, which is the address of the variable x.

Using explicit addresses to represent pointers emphasizes the fact that addresses are stored internally as numbers. It does not, however, give you an intuitive sense of what pointers mean. To accomplish that goal, it is better to use arrows to indicate the target of each pointer. If you eliminate the address values entirely and use arrows to represent the pointers, the diagram looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_500_0.png)

Using arrows in the diagram makes it clear that the variables p1 and p2 point to the cells indicated by the arrows. Arrows make it easier to understand how pointers work and therefore appear in most of the memory diagrams in this text. At the same time, it is important to remember that pointers are simply numeric addresses and that there are no arrows inside the machine.

To move from a pointer to the value it points to, you use the * operator. For example, the expression

```
*p1
```

indicates the value in the memory location to which p1 points. Moreover, since p1 is declared as a pointer to an integer, the compiler knows that the expression *p1 must refer to an integer. Thus, given the configuration of memory illustrated in the diagram, *p1 turns out to be another name for the variable y.

Like the simple variable y, the expression *p1 is an lvalue, and you can assign new values to it. Executing the assignment statement

```
*p1 = 17;
```

changes the value in the variable y because that is the target of the pointer p1. After you make this assignment, the memory configuration is

![](img/0b1a45d6f24e03accf8c3b950de16661_501_0.png)

You can see that the value of p1 itself is unaffected by this assignment. It continues to point to the variable y.

It is also possible to assign new values to the pointer variables themselves. For instance, the statement

```
p1 = p2;
```

tells the computer to take the value contained in the variable p2 and copy it into the variable p1. The value contained in p2 is the pointer value FF00. If you copy this value into p1, both p1 and p2 contain the same pointer, as illustrated by the following diagram:

![](img/0b1a45d6f24e03accf8c3b950de16661_501_1.png)

As long as you remember the fact that a pointer has an underlying representation as an integer, the idea of copying a pointer is not at all mysterious. The value of the
