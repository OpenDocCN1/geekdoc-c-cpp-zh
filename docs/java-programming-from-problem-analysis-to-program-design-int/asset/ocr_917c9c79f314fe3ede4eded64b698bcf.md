longer than the program itself. This is because a syntax error in one line can cause syntax errors in subsequent lines. In situations like this, correct the syntax errors in the order they are listed and compile your program, if necessary, after each correction. You will see how quickly the syntax errors list shrinks. The important thing is not to panic.

In the next section, we describe some simple rules that you can follow so that your program is properly structured.

# Programming Style and Form

In previous sections, you learned how to create a Java application program. Here, we describe the proper structure of a program. Using the proper structure makes a Java program easier to understand and modify. It is frustrating trying to follow, and perhaps modify, a program that is syntactically correct but has no structure.

Every Java application program must satisfy certain language rules. It must also satisfy the syntax rules, which, like grammar rules, tell what is correct and what is incorrect, and what is legal and what is illegal in the language. Other rules give precise meaning to the language; that is, they support the language’s semantics. The sections that follow are designed to help you learn more about how to put together the Java programming elements you have learned so far and how to create a functioning program. These sections cover syntax; the use of blanks; the use of semicolons, brackets, and commas; semantics; prompt lines; documentation, including comments and naming identifiers; and form and style.

# Syntax

As noted earlier, the syntax rules of a language tell what is legal and what is illegal. Errors in syntax are detected during compilation. Consider the following Java statements:

```
int x; //Line 1
int y; //Line 2
double z; //Line 3
y = w + x; //Line 4
```

When these statements are compiled, a compilation error will occur at Line 2 because there is no semicolon after the declaration of the variable y. A second compilation error will occur at Line 4 because the identifier w is used but has not been declared. (If w has been declared and x has not been properly initialized, then a syntax error will occur at Line 4.)

As discussed in Chapter 1, when you enter a program into the computer by using an editor. When a program is typed, errors are almost unavoidable. Therefore, when the program is compiled, you most likely will see syntax errors. It is possible that a syntax error at a particular place might lead to syntax errors in several subsequent statements. It is common for the omission of a single character to cause four or five error messages. However, when the first syntax error is removed and the program is recompiled, subsequent syntax errors caused by the first syntax error may disappear. Therefore, you should correct syntax errors