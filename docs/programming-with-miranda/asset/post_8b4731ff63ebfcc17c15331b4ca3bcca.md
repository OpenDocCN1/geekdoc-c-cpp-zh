
## Design

Firstly, the sign of the input integer is determined and dealt with. Secondly, a function to process positive integers is developed. This breaks its input into two parts: an integer less than 10 (which can be represented as a single character), together with an integer greater than 10 which requires exactly the same processing.

## Implementation

### Step 1: Converting any integer to a string

Assuming that a positive number can be represented as a string, then a negative number can also be represented by taking its absolute value (using abs) and preceding the string representation by a - character. This description converts directly to the Miranda code for a top-level function int_to_string which will translate an integer value to a string value:

```
string == [char]

int_to_string :: num -> string
int_to_string n = "-" ++ pos_to_string (abs n), if n < 0
                 = pos_to_string n, otherwise
```

### Step 2: Converting a positive integer to a string

The next stage of the design is to define pos_to_string to convert a positive integer to a string. Since only integers less than 10 have a single character ASCII representation, the integer to be converted must either be less than 10 (the terminating condition of the function) or requires further processing.

The integer must be split into two parts: the least significant digit (which can be obtained using mod), and the integer without its least significant digit (which can be obtained using div). At each step, the least significant digit must be converted to a single character string using the function int_to_char. The rest of the integer forms the parameter to another application of pos_to_string. At each successive application, the parameter will reduce and eventually converge to a number less than 10.

Because individual digits are discovered in the reverse order to that which they must appear, it is necessary to concatenate them on the right of any recursive application of pos_to_string.

This description leads directly to the following Miranda code:

```
pos_to_string :: num -> string

pos_to_string n
= int_to_char n, if n < 10
= pos_to_string (n div 10)
++ (int_to_char (n mod 10)), otherwise
```

### Step 3: Converting an integer less than 10 to a string

The code for this function is based on the same rationale as for the function toupper shown in Section 2.1.1 and should be self-explanatory:

```
int_to_char :: num -> string

int_to_char n = show (decode (n + code '0'))
```

Note that int_to_char is presented as a separate function because it is concerned with type conversion, whilst pos_to_string has an iterative purpose.

### Putting it all together

In Miranda it does not matter in which sequence the definitions are written. However, it is good style to present the functions in the order of their top-down design.

### One function per function

It must be stressed that each function in the above program has a single purpose. This recommended method allows easier testing and easier modification of individual parts of the program.

## 2.11 Summary

This chapter has discussed the definition and use of functions. Functions translate a value from a source type to a value in a target type, with tuples being used to represent composite domains. An alternative style that does not need tuples is discussed in Chapter 4.

There are many choices available to the designer of functions, including the following:

- 1. The types of the function parameters—this includes the choice of which types may be used, whether they are monomorphic or polymorphic and whether the function is defined for all input values.

Functions may either be monomorphic, which means that their definition absolutely specifies the required types of the input data, or they may be polymorphic, whereby the actual types of the input data may be different for different applications of the function. Polymorphic function definitions are an important extension to the strong type system introduced in Chapter 1. Functions that are only defined for some values of their input parameter are known as partial functions; if they are applied to an argument for which they have no definition, the programmer may signify that the program should terminate immediately with an error message.

- 2. The use of recursion as a general-purpose control structure. The mechanism of recursion has been shown to provide the iterative control structures of imperative programming languages (such as “for loops” and “while loops” ). Recursive function definition is of fundamental importance to programming in Miranda and in this chapter the two most common forms of recursion (stack and accumulative) have been introduced. The nature of recursive definitions is further explored in Chapters 3 and 4.

- 3. The use of the pattern matching style of definition. The technique of pattern matching may be used when defining functions; this has many advantages, including the introduction of a selection mechanism and providing a way to ensure that a programmer gives consideration to all of the possible inputs to a function.

## Lists

As has been shown in previous chapters, data items of types such as `num` and `bool` can only hold one data value at a time. In order to collect more than one value, `tuples` and `strings` can be used; these are known as aggregate data types. However, since they are not recursive by nature, it is not easy to manipulate data items of these types in a recursive manner. The `list` data type is introduced in this chapter as a powerful aggregate data type which is recursively defined and is used to hold many values of a single type. Built-in functions are introduced to construct and deconstruct data items of this new type.

Functions which manipulate lists are naturally recursive. This chapter provides guidelines for the design of such functions using the techniques of case analysis and structural induction; case analysis ensures that the programmer considers all possible inputs to a function, whereas structural induction is a powerful tool for developing recursive algorithms.

Recursive function definition is of such fundamental importance to the manipulation of the list data structure that the general technique is analysed further and five common modes of recursion over lists are discussed. The chapter ends with a detailed example of program design utilizing the above techniques; the program `grep`, a textual search utility, which will be used as an extended example throughout the rest of the book.

### 3.1 The list aggregate type

### Aggregate types

It is often useful to have a single name to refer to items of data that are related in some way. Any data type that allows more than one item of data to be referenced by a single name is called an _aggregate type_ or a _data structure_, since the items are represented in a structured and orderly manner.

It is clear that objects of the simple types bool, char or num have one value and are not aggregate types. One example of an aggregate type is the tuple, which allows a fixed number of data items to be represented by a single name. This chapter introduces the list aggregate type, which is of particular interest to functional language programmers, because it is recursively defined and may be easily manipulated by recursive functions.

### Lists

The important concept of the list data structure is analogous to a collection of nested boxes. There is a central (“empty”) box which may be surrounded by a slightly larger box, which in turn may be surrounded by another box, and so on. The central box contains nothing and cannot be opened, whereas all other boxes contain a data item and another nested-box structure (see Figure 3.1).

![](img/d831436b9f95930c835de712844f45fb_71_0.png)

Figure 3.1 Box containing empty box and the data item “4”.

To inspect the first item in this data structure, it is necessary to open the outermost box—inside will be the first data item and a smaller box (the rest of the data structure). In order to inspect the second item in the list, it is necessary to do two things—first open the outermost box, then open the box that is found inside. At that point, the second data item in the list is available, together with a smaller box representing the remainder of the data structure (see Figure 3.2).

In order to use such a data structure, the following operations must be provided by the language:

- 1. A way to construct a new structure (that is, the ability to put things inside a new box).
- 2. A way to deconstruct an existing structure (that is, the ability to “open a box”).
- 3. A way to recognize the empty box so that there will be no attempt to deconstruct it (which would be an error because it contains nothing).

The following discussion of Miranda lists will first present the notation used and then explain how these three operations may be performed.
