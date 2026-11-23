or more unit tests should exist for every low-level task that your code can perform. For example, imagine that you are writing a math library that can perform addition and multiplication. Your suite of unit tests might contain the following tests:

+   > Test a simple addition
+   > Test addition of large numbers
+   > Test addition of negative numbers
+   > Test addition of zero to a number
+   > Test the commutative property of addition
+   > Test a simple multiplication
+   > Test multiplication of large numbers
+   > Test multiplication of negative numbers
+   > Test multiplication with zero
+   > Test the commutative property of multiplication

Well-written unit tests protect you in many ways:

+   1. They prove that a piece of functionality actually works. Until you have some code that actually makes use of your class, its behavior is a major unknown.
+   2. They provide a first alert when a recently introduced change breaks something. This specific usage, called a regression test, is covered later in this chapter.
+   3. When used as part of the development process, they force the developer to fix problems from the start. If you are prevented from checking in your code with failed unit tests, then you're forced to address problems right away.
+   4. Unit tests let you try out code before other code is in place. When you first started programming, you could write an entire program and then run it for the first time. Professional programs are too big for that approach, so you need to be able to test components in isolation.
+   5. Last, but certainly not least, they provide an example of usage. Almost as a side effect, unit tests make great reference code for other programmers. If a co-worker wants to know how to perform matrix multiplication by using your math library, you can point her to the appropriate test.

# Approaches to Unit Testing

It's hard to go wrong with unit tests, unless you don't write them or you write them poorly. In general, the more tests you have, the more coverage you have. The more coverage you have, the less likely it is for bugs to fall through the cracks and for you to have to tell your boss, or worse, your customer, “Oh, we never tested that.”

There are several methodologies for writing unit tests most effectively. The Extreme Programming methodology, explained in Chapter 24, instructs its followers to write unit tests before writing code.