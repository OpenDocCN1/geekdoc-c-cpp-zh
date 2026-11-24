Curly brackets, i.e. { }, are known as braces.

# ### 3.3.3 Based Upon their Role

Based upon their role, statements are classified as follows:

+   1. Declaration statement and definition statement
+   2. Null statement and expression statement
+   3. Labeled statements
+   4. Flow control statements
+      a. Branching statements
+         i. Selection statements
+        ii. Jump statements
+      b. Iteration statements

# ### 3.3.3.1 Declaration Statement and Definition Statement

The role of a declaration statement is to introduce the name of an identifier along with its data type to the compiler before its use. All identifier names (except label names) need to be declared before they are used. During declaration, no memory is allocated to an identifier. The memory space for an identifier can be reserved by using a definition statement. The definition statement declares an identifier and also reserves the memory space for it depending upon its data type. For example, int a; is a definition statement, which reserves 2 bytes (or 4 bytes) for a in the memory. To declare a, write extern int a;

Forward Reference: extern, storage class specifiers (Chapter 7).

# ### 3.3.3.2 Null Statement and Expression Statements

A null statement just consists of a semicolon. For example:

```
` : // is a null statement`
```

A null statement is the simplest form of program statement and performs no operation. It is just used as a place-holder, i.e. it is used when the syntax of a language construct requires a statement to be present, but the logic of a program does not require it. A null statement is equivalent to an empty compound statement, i.e. {}. A compound statement need not be terminated with a semicolon. However, if it is terminated with a semicolon, it is interpreted as a compound statement followed by a null statement. Figure 3.2 illustrates the interpretation of a compound statement, which is terminated with a semicolon.

Computations in C language are performed with the help of expression statements. An expression terminated with a semicolon forms an expression statement. For example:

```
`a=2+3; // is an expression statement`
```

Expression statements like printf("Hello Readers"); in which the function call operator (i.e. ()) is involved are called function call statements or function invocations.