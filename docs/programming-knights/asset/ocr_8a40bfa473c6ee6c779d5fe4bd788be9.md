# 7.1 Conditional Expressions

# Introduction

So far we have learned to write programs that execute the same sequence of instructions in a given order. This allows us to write programs that take in different input from the user to solve some specified problem. Unfortunately, there are many tasks that can not be completed with the exact same set of directions.

As a simple example, consider calculating the total cost of an item at the grocery store. Some items, such as fresh vegetables, are not taxed, while other items, such as a bag of chips do get taxed. In essence, two different formulas are used to determine the cost of an item depending on what type of item it is.

The C statement that will allow us to execute a different set of commands depending on some choice is known as an if statement. A critical part of an if statement is a conditional expression. These are similar to arithmetic expressions, but always evaluate to 0, which stands for false, or 1, which stands for true. (Note: Often times, conditional expressions are referred to as Boolean expressions. The reason the term “conditional” was chosen over the term “Boolean” for this explanation is that C does NOT have a boolean type, whereas other programming languages do. This difference in C syntax does lead to differences in how programs run between C and other languages. Thus, I felt it was more appropriate to use the term conditional expression than Boolean expression, so that it does not get confused with a boolean type that doesn’t exist.)

# Relational Operators

One of the critical building blocks of conditional expressions is relational operators. (Some textbooks refer to these as both relational and equality operators.) Essentially, these operators allow you to compare two expressions. The six relational operators are as follows: