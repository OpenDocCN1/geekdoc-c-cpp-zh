# Inheritance and Polymorphism

What's object orientation without a little inheritance and polymorphism? Although it's often overused, inheritance is still an important tool—and that includes multiple inheritance. Multiple inheritance comes into its own especially when you're living in the real world and often find yourself in the situation of trying to combine libraries from different vendors. This section shows how to avoid the Siamese Twin problem when combining inheritance-based libraries from different vendors. It also demonstrates the many legitimate (and some illegitimate) uses of pure virtual functions, how to code alternatives to multiple inheritance, and how to control who gets to make use of your inheritance relationships.

# Item 24: Why Multiple Inheritance? Difficulty: 6

Some languages, including the SQL99 standard, continue to struggle with the question of whether to support single or multiple inheritance. This Item invites you to consider the issues.

+   1. What is multiple inheritance (MI), and what extra possibilities or complications does allowing MI introduce into C++?

+   2. Is MI ever necessary? If yes, show as many situations as you can and argue why MI should be in a language. If no, argue why single inheritance (SI), possibly combined with Java-style interfaces, is equal or superior, and why MI should not be in a language.

# SOLUTION

+   1. What is multiple inheritance (MI), and what extra possibilities or complications does allowing MI introduce into C++?