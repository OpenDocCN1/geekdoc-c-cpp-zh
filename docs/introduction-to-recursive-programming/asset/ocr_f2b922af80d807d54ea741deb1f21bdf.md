a mathematical expression, and outputs its value. The calculator will be able to add, subtract, multiply, and divide numbers. For simplicity these will correspond to integer inputs (although the result can be a rational number). In addition, it will be able to process parentheses and unary minus signs that precede left parentheses.

The construction of the calculator requires two steps. The first one breaks down an initial string s, which represents a mathematical expression, into a sequence of tokens. In the second step this list of tokens is analyzed according to a formal grammar by a recursive descent parser in order to evaluate the initial expression. In practice there are powerful tools and libraries to accomplish these tasks, but we will present low-level algorithms for solving them in order to provide more examples of mutual recursion. Naturally, a full coverage of the mentioned concepts and topic is well beyond the scope of this book.

# 9.6.1 Tokenization of the input string

The goal of this stage consists of splitting the input string that represents a mathematical expression into a list of consecutive tokens, which can be:

+   - Positive or negative integers: an optional ‘-’ symbol followed by a sequence of digits.
+   - Operators: ‘+’, ‘-’, ‘*’, and ‘/’.
+   - Parenthesis symbols: ‘(’ and ‘)’.

For example, if the input string is “-(6 / 3) - (-(4)) + (18-2)”, this first algorithm should produce the following list: [‘-’, ‘(’, ‘-6’, ‘/’, ‘3’, ‘)’, ‘-’, ‘(’, ‘-’, ‘(’, ‘4’, ‘)’, ‘)’, ‘+’, ‘(’, ‘18’, ‘-’, ‘2’, ‘)’].

Firstly, the algorithm ignores space and tab (whitespace) characters. Besides. Furthermore, observe that a minus sign can play different roles. Besides specifying a negative number, it can also be either a unary or binary operator. For instance, the algorithm interprets that –6 is a number, and therefore does not generate two separate tokens for the (unary) minus sign and the 6. The example also shows that that unary minus signs can appear at the beginning of the input list, or in between two left parenthesis symbols. The mutually recursive functions that we will see shortly arise due to the necessity to handle unary minus signs in the