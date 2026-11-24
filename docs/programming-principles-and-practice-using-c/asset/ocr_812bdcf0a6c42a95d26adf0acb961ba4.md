the language specification will allow you to proceed. Many of the errors that the compiler finds are simply "silly errors" caused by mistyping or incomplete edits of the source code. Others result from flaws in our understanding of the way parts of our program interact. To a beginner, the compiler often seems petty, but as you learn to use the language facilities — and especially the type system — to directly express your ideas, you'll come to appreciate the compiler's ability to detect problems that otherwise would have caused you hours of tedious searching for bugs.

As an example, we will look at some calls of this simple function:

```
int area(int length, int width); // calculate area of a rectangle
```

# 5.3.1 Syntax errors

What if we were to call area() like this:

+   int s1 = area(7); // error: ) missing
+   int s1 = area(7); // error: ; missing
+   int s3 = area(7); // error: Int is not a type
+   int s4 = area(7); // error: non-terminated character ( ' missing

Each of those lines has a syntax error; that is, they are not well formed according to the C++ grammar, so the compiler will reject them. Unfortunately, syntax errors are not always easy to report in a way that you, the programmer, find easy to understand. That's because the compiler may have to read a bit further than the error to be sure that there really is an error. The effect of this is that even though syntax errors tend to be completely trivial (you'll often find it hard to believe you have made such a mistake once you find it), the reporting is often cryptic and occasionally refers to a line further on in the program. So, for syntax errors, if you don't see anything wrong with the line the compiler points to, also look at previous lines in the program.

Note that the compiler has no idea what you are trying to do, so it cannot report errors in terms of your intent, only in terms of what you did. For example, given the error in the declaration of s3 above, a compiler is unlikely to say

> "You misspelled int; don't capitalize the 'i'."

Rather, it'll say something like

+   "syntax error: missing ';' before identifier 's3'"
+   "'s3' missing storage-class or type identifiers"
+   "'int' missing storage-class or type identifiers"

Such messages tend to be cryptic, until you get used to them, and to use a vocabulary that can be hard to penetrate. Different compilers can give very different-