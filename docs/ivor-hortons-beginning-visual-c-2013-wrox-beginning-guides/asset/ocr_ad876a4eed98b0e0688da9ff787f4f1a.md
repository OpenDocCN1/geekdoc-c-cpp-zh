Because you use pstr as the array name, the variable holding the start of the output message needs to be different; it is called patart. You select the string to output by means of an if statement, similar to that in the original version of the example. You either display a star selection, or a suitable message if the user enters an invalid value.

![](bbox=[0.06, 0.19, 0.75, 0.56])

FIGURE 4-6

# The sizeof Operator

The sizeof operator produces an integer value of type size_t that gives the number of bytes occupied by its operand, where size_t is a type defined by the standard library. Many standard library functions return a value of type size_t, and size_t is defined using a typedef statement to be equivalent to one of the fundamental types, usually unsigned int. The reason for using size_t rather than a fundamental type directly is that it allows flexibility in what the actual type is in different C++ implementations. The C++ standard permits the range of values accompanied by a fundamental type to vary, to make the best of a given hardware architecture, and size_t can be defined to be the equivalent of the most suitable fundamental type in the current machine environment.

Look at this statement that refers to dice in the previous example:

```
cout << sizeof dice;
```

The value of the expression sizeof dice is 4 because dice is type int and therefore occupies 4 bytes. Thus, this statement outputs the value 4.