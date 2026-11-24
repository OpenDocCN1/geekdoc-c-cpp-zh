good programming practice because it defeats the concept of data encapsulation (that is, a class hiding its instance variables).

# External Variables

If you write the statement

```
int gMoveNumber = 0;
```

at the beginning of your program—outside any method, class definition, or function—its value can be referenced from anywhere in that module. In such a case, we say that gMoveNumber is defined as a global variable. By convention, a lowercase g is commonly used as the first letter of a global variable, to indicate its scope to the program's reader.

Actually, this same definition of the variable gMoveNumber also makes its value accessible from other files. Specifically, the preceding statement defines the variable gMoveNumber not just as a global variable, but as an external global variable.

An external variable is one whose value can be accessed and changed by any other methods or functions. Inside the module that wants to access the external variable, the variable is declared in the normal fashion and the keyword extern is placed before the declaration. This signals to the system that a globally defined variable from another file is to be accessed. The following is an example of how to declare the variable gMoveNumber as an external variable:

```
extern int gMoveNumber;
```

The module in which the preceding declaration appeared can now access and modify the value of gMoveNumber. Other modules can also access the value of gMoveNumber by using a similar extern declaration in the file.

Consider this important rule to follow when working with external variables: The variable must be defined someplace among your source files. This is done by declaring the variable outside any method or function and is not preceded by the keyword extern, like this:

```
int gMoveNumber;
```

Here, an initial value can be optionally assigned to the variable, as shown previously.

The second way to define an external variable is to declare the variable outside any function, placing the keyword extern in front of the declaration and explicitly assigning an initial value to it, like this:

```
extern int gMoveNumber = 0;
```

However, this is not the preferred way to do this, and the compiler warns you that you've declared the variable extern and assigned it a value at the same time. That's because using the word extern makes it a declaration for the variable, not a definition. Remember, a declaration doesn't cause storage for a variable to be allocated, but a definition does. The previous example violates this rule by forcing a declaration to be treated as a definition (by assigning it an initial value).