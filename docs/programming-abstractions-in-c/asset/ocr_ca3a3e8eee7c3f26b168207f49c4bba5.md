those expressions. The basic operation of the interpreter is therefore to execute the following steps repeatedly as part of a loop in the main program:

+   1. Read in an expression and translate it into an appropriate internal form.
+   2. Evaluate the expression to produce an integer result.
+   3. Print the result of the evaluation on the console.

This iterated process is called a read-eval-print loop and is characteristic of most interpreters.

The operation of reading in an expression and translating it into its internal form can also be decomposed into three phases, as follows:

+   1. **Input.** The input phase consists of reading in a line of text from the user, which can be accomplished with a simple call to the `getline` function from `simpio.h`.
+   
+   2. **Lexical analysis.** The lexical analysis phase consists of dividing the input line into individual units called *tokens*, each of which represents a single logical entity, such as an integer constant, an operator, or a variable name. Fortunately, all the facilities required to implement lexical analysis are provided by the `TokenScanner` class introduced in Chapter 6.
+   
+   3. **Parsing.** Once the line has been broken down into its component tokens, the parsing phase consists of determining whether the individual tokens represent a legal expression and, if so, what the structure of that expression is. To do so, the parser must determine how to construct a valid parse tree from the individual tokens in the input.

The main program for the interpreter that incorporates these phases appears in Figure 17-1. A sample run of this program might look like this:

![](bbox=[0.21, 0.61, 0.63, 0.78])