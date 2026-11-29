
to integers, and finally retaining only the low-order 32 bits for integers that exceed 32 bits. The operators are then applied as if they were operating within a machine with 32-bit registers, which implies, for example, that the result of a left shift operator << will be truncated to 32 bits if necessary. After the operator processing is completed, the 32-bit result is converted back to a Number value. For purposes of this final conversion, the 32-bit result is treated as an unsigned 32-bit integer by the unsigned right shift (>>>) operator and as a 32-bit twos-complement integer by the other operators.

As an example of using bit operators in JavaScript, consider the program

```
// ComplementOne.js
window.alert('3');
```

This program will output -2, because '1' evaluates to a string of 31 1 bits followed by a 0 bit, which represents -2 when treated as a signed twos-complement 32-bit integer for purposes of conversion to Number. On the other hand,

```
// ComplementOne.js (part 2)
window.alert('1') >>> 0;
```

outputs 4294967294 (2^32 - 2), which is the value of the same 32-bit string treated as an unsigned integer for purposes of conversion to Number.

## 4.8 Literals

The most basic elements of any programming language are its literals, that is, the strings of characters that directly represent values in the language. We've already noted that null is a JavaScript literal representing the (one) value of the Null data type, and that true and false are the literals representing the two Boolean values. This section provides some syntactic details about JavaScript number and string literals.

The JavaScript number literals are much like those in Java. For example, numbers can be written as integers (whole numbers) or decimals, and in either of these forms scientific notation can be used to indicate a power of 10. For example, -12.4e12 represents the value -12.4 x 10^12. Java hexadecimal notation, e.g., 0xffa0, is also a valid form of number literal. Every JavaScript number literal represents a value belonging to the JavaScript Number data type. Since JavaScript has only one type of number, a Java literal that represents a number of a specified type (such as 27.3f, which represents a floating point value) is not a valid number literal in JavaScript. All Number values are represented using a 64-bit floating point format that provides approximately 16 decimal digits of precision for both integer and decimal values and can represent numbers with magnitudes as large as approximately 10^308 and as small as approximately 10^-323. Literals beyond these limits will be represented as accurately as possible. For example, if a literal represents a value that is too large for the Number data type to represent accurately, then the literal will evaluate to the special Number value Infinity.

A string literal is a quoted string of characters all on a single line, and, as in HTML, the quoting characters may be either a pair of single quotes or a pair of double quotes. Note that this differs from Java, where a character contained in single quotes belongs to the char data type. It is much more efficient to store single characters using char than it is to use the Java String class. JavaScript, on the other hand, has only one data type for strings—named String—just as it has only one data type for numbers. This is another example of how JavaScript's design favors simplicity over efficiency.

Like Java, escape codes can be embedded in string literals to represent various characters. For example, \n represents the line feed (newline) character, and \" (\") can be used to represent a double (single) quote within a string literal that is enclosed in double (single) quotes. Of course, because the backslash character is special, it must be escaped within string literals; the escape code \\ can be used for this purpose. Finally, any 16-bit Unicode character value may be represented by immediately following the \u escape code with four hexadecimal digits. For instance, \u005c represents the backslash character.

## 4.9 Functions

The structure of the high-low program of Figure 4.4 is not typical of many JavaScript programs designed to be run within browsers. Instead, such programs often are structured as a set of functions. A function in JavaScript is much like a method in Java: it consists of a function name, an argument list, and code that is executed when the function is called. However, unlike Java methods, a function does not need to be associated with an object.

To illustrate, consider Figure 4.8, which is the initial portion of a revision of the high-low program from Figure 4.4 (the remainder of the revised HighLowWithFunction.js program is identical to the corresponding portion of the original HighLow.js). The code beginning with the keyword function and ending with the next closing brace is a function declaration. Every JavaScript function declaration follows the same syntax: the keyword function followed by an identifier followed by a parenthesized list of zero or more comma-separated identifiers followed by a curly-braced bracketed sequence of statements. The first identifier is the function name, the list of identifiers is the function's formal parameter list, and the statements represent the *function body*. In this example, the function name is oneTo, there is a single formal parameter named high, and the function body consists of a single return-value statement.

```
// HighLowWithFunction.js

var thinkingOf; // Number the computer has chosen (1 through 1000)
var guess; // User's latest guess

// This function returns a random number between 1 and
// the argument value 'high'.
function oneTo(high) {
return Math.ceil(Math.random()*high);
}

// Initialize the computer's number
thinkingOf = oneTo(1000);

...
```

FIGURE 4.8 Initial portion of JavaScript high-low game program that defines and uses a function named oneTo() for computing a random number between 1 and a specified value.

Unlike Java and C++, JavaScript does not require (or even allow) the data types of formal parameters or the data type of the return value of a function to be declared. (This shouldn't surprise us, since the data types of variables are also not declared in JavaScript.)

The code

```
oneTo(1000)
```

is a type of JavaScript expression known as a *function call*. Syntactically, the typical function call consists of an identifier followed by a parenthesized list of zero or more comma-separated arguments. In the example, the argument is 1000.

When a scripting engine evaluates a function call, the effect is similar to that of a method call in Java. First, the engine evaluates each of the arguments, producing a value for each. In our example, 1000 is a Number literal and therefore evaluates to a Number value. If the function call had instead been written as oneTo(999+1), the result of the function call would be the same, since the argument value would still be 1000. Next, after evaluating the arguments, the resulting values are associated with the appropriate formal parameters. In our example, the value 1000 will be associated with the formal parameter high. Next, the body of the function is executed. Finally, the value of the function call expression is determined as follows. If a return-value statement is executed, then the value of the expression in the return-value statement becomes the value of the function call expression. On the other hand, if a return-void statement is executed or if the final statement in the body has been executed and is not a return statement, then the Undefined value becomes the value of the function call expression. In our example, a return-value statement will be executed, and the value of the expression in this statement is of type Number. So a Number value will be assigned to thinkingOf.

As in Java, within a JavaScript function body can assign values to the function's formal parameters, and such assignments will not change the values of any variables in the function call's argument list, even if the variable and the parameter use the same identifier. For example, the following JavaScript program will produce two alert boxes, the first with the message hi and the second with the message bye:

```
// ArgChange.js
var message = "bye";
function change(message) {
    message = "hi";
    window.alert(message);
    return;
}
change(message);
window.alert(message);
```
