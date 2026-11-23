
## Multiple inheritance

Although inheritance is used in various places in the standard libraries, it is not used as widely in C++ as it tends to be in other object-oriented languages, most notably Java. Thus, while it is essential to understand inheritance in the context of existing library packages such as those that implement streams, this book does not cover the implementation of such hierarchies until Chapter 17. You can get along fine using inheritance when it is offered to you without having to code it on your own.

Part of the reason for deferring the implementation of class hierarchies until close to the end of the book is that inheritance in C++ is more powerful—and consequently more complex—than its counterpart in other languages. One of the features that sets C++ apart from other object-oriented languages in common use today is that classes can inherit behavior from more than one superclass. This property is called *multiple inheritance*. Although using multiple inheritance in your own classes is beyond the scope of this book, it is useful to see how it is used in the design of existing library packages.

The stream hierarchy uses multiple inheritance to define new classes that are both input and output streams. Figure 4-8 shows how these classes fit into the UML diagram for the stream hierarchy as a whole. Because there are arrows leading from *iostream* to both *istream* and *ostream*, the *iostream* class inherits the methods from both of its superclasses, which it then passes on to its subclasses.

As an example of how you might use these bidirectional streams, suppose that you have been assigned the task of writing a *roundToSignificantDigits* function that takes a floating-point value x and rounds it to some specified number of significant digits. For example, if you call

```
roundToSignificantDigits(3.14159265, 5)
```

the function should return the value of π rounded to 5 significant digits, which is 3.1416. Although it is possible to write this function in other ways, the simplest strategy is to use the facilities already provided by streams. All you need to do is write the value of x to an output stream after setting the precision to the desired number of digits and then read that same value back to convert it to its numeric form. The following implementation does just that using a *stringstream*—which is both an *istream* and an *ostream*—to store the intermediate string:

```
double roundToSignificantDigits(double x, int nDigits) {
    stringstream ss;
    ss << setprecision(nDigits) << x;
    ss >> x;
    return x;
}
```

### FIGURE 4-8 Multiple inheritance in the stream hierarchy

![](img/0b1a45d6f24e03accf8c3b950de16661_196_0.png)

## 4.5 Exploring the Stanford libraries

Chapter 3 introduced several new functions that were useful enough to package up as the strlib.h library. In this chapter, you have seen several useful tools for working with streams that have also made their way into two interfaces in the Stanford library: the simpio.h interface you have already seen and a filelib.h interface for the methods that are more closely related to files.

Although it would be possible to list the contents of each of those interfaces in tables of the sort you have already seen for the standard libraries, most modern interfaces are not described on paper. With the expansion of the web, programmers tend to use online reference materials more often than printed ones. Figure 4-9, for example, shows the online documentation for the simpio.h library, which exports the getInteger, getReal, and getline functions.

### FIGURE 4-9 Online documentation for the simpio.h interface

### The Stanford C++ Libraries

### simpio.h

This interface exports a set of functions that simplify input/output operations in C++ and provide some error-checking on console input.

### Functions

| getInteger(prompt) | Reads a complete line from cin and tries to scan it as an integer. |
| getReal(prompt) | Reads a complete line from cin and tries to scan it as a floating-point number. |
| getLine(prompt) | Reads a line of text from cin and returns that line as a string. |

### Function detail

```
int getInteger(string prompt = "");
```

Reads a complete line from cin and scans it as an integer. If the scan succeeds, the integer value is returned. If the argument is not a legal integer or if extraneous characters (other than whitespace) appear in the string, the user is given a chance to reenter the value. If supplied, the optional prompt string is printed before reading the value.

### Usage:

```
int n = getInteger(prompt);
```

```
double getReal(string prompt = "");
```

Reads a complete line from cin and scans it as a floating-point number. If the scan succeeds, the floating-point value is returned. If the input is not a legal number or if extraneous characters (other than whitespace) appear in the string, the user is given a chance to reenter the value. If supplied, the optional prompt string is printed before reading the value.

### Usage:

```
double x = getReal(prompt);
```

```
string getLine(string prompt = "");
```

Reads a line of text from cin and returns that line as a string. The newline character that terminates the input is not stored as part of the return value. If supplied, the optional prompt string is printed before reading the value.

### Usage:

```
string line = getLine(prompt);
```

Although the tabular description fits well on the printed page and the web-based documentation is ideal for online browsing, you do have another option for learning what resources are available in an interface; you can read the .h file. If an interface is designed and documented effectively, reading the .h file may well be the best option. In any event, reading .h files is a programming skill that you will need to cultivate if you want to become proficient in C++.

To give yourself some practice in reading interfaces, you should look at the filelib.h interface, which appears in Appendix A. That interface includes the promptUserForFile function developed in this chapter, along with a number of other functions that will likely come in handy when you work with files.

## Summary

In this chapter, you have learned how to use the libraries in the stream hierarchy to support input/output operations involving the console, strings, and data files. Important points in this chapter include:

- The <iostream> library exports three standard streams: cin, cout, and cerr.

- The <iomanip> library makes it possible to control the output format. This library exports a set of manipulators, the most important of which appear in Table 4-1. The <iomanip> library includes manipulators for input as well, but these are less important in practice.

- The <fstream> library in C++ supports reading and writing data files. The most important methods that apply to file streams are listed in Table 4-3.

- The C++ stream libraries allow you to choose any of several different strategies when reading a file. You can read the file character by character using the get methods, line by line using the getline method, or as formatted data using the >> extraction operator.

- The <sstream> library makes it possible to use the >> and << operators to read and write string data.

- The classes in the stream library form a hierarchy in which subclasses inherit the behavior of their superclasses. When you design functions to work with streams, it is important to choose the most general level of the hierarchy for which the necessary operations are defined.

- At various points in the first three chapters, the text defines new functions that are likely to prove useful in many different contexts. To make sure that these functions are freely accessible without having to copy the code, those functions are exported through several interfaces that collectively constitute the Stanford C++ libraries.

## Review questions

- 1. What are the three standard file streams defined by the <iostream> library?

- 2. What are the formal names for the << and >> operators?

- 3. What value do the << and >> operators return? Why is this value important?

- 4. What is a manipulator?

- 5. What is the difference between a transient and a persistent property?

- 6. In your own words, describe how the fixed and scientific manipulators change the format for floating-point output. What happens if you don't specify either of these options?

Suppose that the constant PI has been defined as

```
const double PI = 3.14159265358979323846;
```

What output manipulators would you use to produce each line of the following sample run:

![](img/0b1a45d6f24e03accf8c3b950de16661_199_0.png)

- 8. What is the purpose of the types ifstream and ofstream?

- 9. The argument to open must be a C-style string. How does this requirement affect the code you write to open a file?

- 10. How can you determine if an open operation on a stream was successful?

- 11. When you are using the get method to read a file character by character, how do you detect the end of a file?

- 12. Why is the return type of get declared as int instead of char?

- 13. What is the purpose of the unget method?
