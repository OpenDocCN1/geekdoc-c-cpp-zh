# INTRODUCING LVALUE AND RVALUE

Every expression results in either an lvalue or an rvalue (sometimes written l-value and r-value and pronounced like that). An lvalue refers to an address in memory in which something can be stored on an ongoing basis. An rvalue, on the other hand, is the result of an expression that is stored transiently. An lvalue is so called because any expression that results in an lvalue can appear on the left of the equals sign in an assignment statement. If the result of an expression is not an lvalue, it is an rvalue.

Consider the following statements:

```
int a { }, b { 1 }, c { 2 };
a = b + c;
b = +++a;
c = a++;
```

The first statement declares a, b, and c to be of type int and initializes them to 0, 1, and 2, respectively. In the second statement, the expression b+c is evaluated and the result is stored in a. The result of evaluating b+c is stored temporarily and the value is copied to a. Once execution of the statement is complete, the memory holding the result of b+c is discarded. Thus, the result of evaluating b+c is an rvalue.

In the third statement, the expression +++a is an lvalue because its result is a after its value is incremented. The expression a++ in the fourth statement is an rvalue because it stores the value of a temporarily as the result of the expression and then increments a.

An expression that consists of a single named variable is always an lvalue.

> NOTE This is by no means all there is to know about lvalues and rvalues. Most of the time, you don’t need to worry very much about whether an expression is an lvalue or an rvalue but sometimes you do. Lvalues and rvalues will pop up at various times throughout the book so keep the idea in mind.

# UNDERSTANDING STORAGE DURATION AND SCOPE

All variables have a finite lifetime. They come into existence at the point at which you declare them and then, at some point, they disappear — at the latest, when your program terminates. How long a particular variable lasts is determined by a property called its storage duration. There are three different kinds of storage duration that a variable can have:

+   Automatic storage duration
+   Static storage duration
+   Dynamic storage duration

Which of these a variable will have depends on how you create it. I will defer discussion of variables with dynamic storage duration until Chapter 4, but you will be exploring the characteristics of the other two in this chapter.