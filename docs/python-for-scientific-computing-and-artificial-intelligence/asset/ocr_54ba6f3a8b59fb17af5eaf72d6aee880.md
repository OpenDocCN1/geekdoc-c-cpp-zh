We will be constructing examples using the following programming constructs:

| def | for | while | if, elif, else |
|---|---|---|---|
| def name(parameters): statement(s) | for item in object: statement(s) | while expression: statement(s) | if expression: body of if |
| | | | elif expression: body of elif |
| | | | else: body of else |

Note that the indentation levels in Python are vital to the successful running of the programs. When you hit the RETURN key after the colon, Python will automatically indent for you.

# 1.2.1 Tutorial Three: Defining Functions (30 Minutes)

The reader can think of this as adding buttons to the powerful Python calculator discussed in the previous sections. Typically, one defines the function, runs the module and then calls the new function in the IDLE Shell or in another program.

# Example 1.2.1. Defining the sqr function.

To define a function in Python, one uses the def command. Figure 1.4 shows the first function that has been saved as sqr.py on the computer. Note that the comments are colored in red text, and the green text between the pair of triple quotes can be used to give more information. Just like the hash symbol, Python ignores text between the pairs of triple quotes. The reader types def sqr(x), followed by a colon. On hitting the RETURN key, Python automatically indents to the next line, where the reader types return x * x. Note that the indentation levels in Python are vitally important and more examples will follow.

Figure 1.5 shows the output after running the module in the Editor Window and typing >>> sqr(-9) in the IDLE Shell Window.

# Example 1.2.2. Defining the logistic map function.

![](bbox=[0.3, 0.75, 0.7, 0.89])

Figure 1.4 The function sqr that returns the square of a number. To call the function, one needs to Run the module (or type F5).