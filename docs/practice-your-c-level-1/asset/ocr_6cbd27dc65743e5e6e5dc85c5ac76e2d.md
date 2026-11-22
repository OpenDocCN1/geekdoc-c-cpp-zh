# Chapter 23. Types, Boxing & Unboxing

The concepts of boxing and unboxing are simple but important topics in C#. Boxing and unboxing take advantage of the unified type system that C# presents and enables the use of features such as mixed lists of value and reference types. To wit, this chapter presents exercises which deal with the definition of types (value types, reference types), the built-in ancestor class object and the concepts of boxing and unboxing.

| | | |
|---|---|---|
| 1. | What is a type? | A type is a specific “template” for whatever data it is appropriate for. For example, the int type is appropriate for integer values, the float type is appropriate for floating point numbers, the string type is appropriate for string values.

These “templates” are necessary for the compiler to determine many things regarding the data at hand, such as how much memory to use to store the data and what data manipulations/handling are valid for the data in question.

There are built-in types and there are also user-defined types which are based on the built-in types. |
| 2. | What is a variable? | A variable is an instance of a type. For example, if we have the following declarations in our code:
int x01;
int x02;
int x03;
int x03;

We have told the compiler that we have three variables that we have named x01, x02 and x03 and they are of type int. |
| 3. | What is a value type? | A value type is one whose variable directly contains its data.

(Contrast the value type with the reference type) |
| 4. | default values
State the default value of variables of the following types:
1. a reference type
2. a numerical type
3. the char type
4. boolean | 1. null
2. 0
3. '\0'
4. False |
| 5. | Give the different categories of value types. | Value types include all numerical types(int, uint, long, ulong, float, decimal, etc.) and their nullable equivalents, char, bool, enum and structures. |
| 6. | Explain what a reference type is. | A reference type variable is one whose value is a reference to the place in memory where the data it refers to is stored; for reference types this data pointed to is always an object.

To restate the above, we would say that a variable that is a reference type variable is not the actual container of the data of the reference type, but contains the address of where the data that it represents is stored in memory.

Stated simply we can say that “a variable that is a reference type contains the address of the data being referred to”.

Here is an analogy to help explain the concept further. Say I have 10 dollars. If I was a value type I would have the 10 dollars in my pocket. If I was a reference type I wouldn’t have the 10 dollars in my pocket, but rather a piece of paper in my pocket that tells you the address of where the 10 dollars is; physically you would then have to go and get the money from the address on the paper in my pocket.

Note though, for issues of basic access, when I use the name of a variable, whether value or reference, the C# runtime does the work of fetching the 10 dollars for me, so that in the case of reference types I don’t have extra |