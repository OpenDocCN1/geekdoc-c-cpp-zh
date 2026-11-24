# # 6 Making Decisions

A fundamental feature of any programming language is its capability to make decisions. Decisions were made when executing the looping statements to determine when to terminate a loop. The Objective-C programming language also provides several other decision-making constructs, which are covered in this chapter:

+   - The if statement
+   - The switch statement
+   - The conditional operator

# ## The if Statement

The Objective-C programming language provides a general decision-making capability in the form of a language construct known as the `if` statement. The general format of this statement is shown here:

```
if ( expression )
program statement
```

Imagine that you could translate a statement such as "If it is not raining, then I will go swimming" into the Objective-C language. Using the previous format for the `if` statement, this might be "written" in Objective-C as follows:

```
if ( it is not raining )
I will go swimming
```

The `if` statement is used to stipulate execution of a program statement (or statements, if enclosed in braces) based on specified conditions. I will go swimming if it is not raining. Similarly, in the program statement

```
if ( count > MAXIMUM_SONGS )
[playlist addXceeded];
```

the `maxXceeded` message is sent to `playlist` _only_ if the value of `count` is greater than the value of `MAXIMUM_SONGS`; otherwise, it is ignored.