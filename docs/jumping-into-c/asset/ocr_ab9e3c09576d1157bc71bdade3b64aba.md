The kind of comments that you've seen me put into the examples I've used in this book—like this:

```
// declare variable i and initialize to 3
int i = 3;
```

Those aren't really the kind of comments you should be writing! A comment like this is intended to answer the questions of readers who are just beginning to learn to program; but in the real world, the people who are reading your program will already know C++.

What's worse, over time the comments fall out of date, so if someone reads the comment, it might not only waste their time, but they might completely misunderstand what is happening.

It's much better to write comments that address questions like, “whoa, that seems like a weird approach. Why’d they do it this way?” Or, “what are the acceptable values for this function to take, and what do they mean?” Here’s an example of the kind of documentation you should strive to write for each function you create:

```
/*
 * compute the value of Fibonacci for the given positive integer, n. If the
 * value of n is less than 1, the function
 * returns 1
 */
int fibonacci (int n);
```

Notice that this function description describes exactly what the function does, what arguments are valid, and what happens if an invalid input is provided. This kind of documentation means that the user of the function doesn’t need to go look at how it is implemented—a very good thing!

Good commenting is not necessarily verbose commenting—you shouldn’t comment every single line of code. I always include documentation on my functions that are intended to be used outside of a single file, and I add explanatory comments whenever the code is particularly tricky or unusual looking.

There is one bad habit that takes the idea of minimal commenting too far—when you leave the comments until the very end of the development cycle. Once the code is written, it’s too late to go back and meaningfully comment it; all you’re doing is adding the same information that you could have figured out by reading the code. Comments are most useful when you put them in while you’re writing the code.

# Quiz yourself

+   1. What is the advantage of using a function instead of directly accessing data?
+   A. The function can be optimized by the compiler to provide faster access
+   B. The function can hide the implementation of the function from callers, making it easier to change the caller of the function
+   C. Using functions is the only way to share the same data structure across multiple source code files
+   D. There is no advantage