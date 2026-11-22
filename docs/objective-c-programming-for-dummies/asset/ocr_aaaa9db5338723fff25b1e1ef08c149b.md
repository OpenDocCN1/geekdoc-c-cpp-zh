# Syntax

Syntax refers to the ways that symbols may be combined to create well-formed statements in a given language. Think of all the grammar you had to master in school, and you have a good idea of what syntax is. Syntax errors are what the compiler gives you when it can't understand the code you have written.

# Semantics

But even though your code may be syntactically (grammatically) correct, it still may be meaningless. For example, Noam Chomsky's

> Colorless green ideas sleep furiously

is syntactically correct but has no meaning (at least to most of us). Semantics is about meaning, and it describes the behavior of a computer when executing a program in the language. It describes what you get as the result of an operation:

```
a = b + c;
```

For example, a = b + c means that the value of b is added to the value of c, without modifying either of their values, and the result is assigned to a. The previous value for a is gone and replaced with the new value. (I bet you never thought high school algebra would come in this handy.)

Semantics also describes the results of a series of operations or statements as well. For example, a function named computeZimbabweanValue (I explain what functions are in Chapter 5) computes the number of Zimbabwean dollars you can get for one U.S. dollar at the current exchange rate.

You have semantic errors when the program doesn't do what you expect it to do.

# Understanding How Variables Work

The memory in a computer is organized in bytes. A byte is the minimum amount of memory that you can address. A byte can store a relatively small amount of data — one single character or a small integer (generally an integer between 0 and 255). But the computer actually groups bytes together to create and manipulate more complex data, such as integers and floating-point numbers.