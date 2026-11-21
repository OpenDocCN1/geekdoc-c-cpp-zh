separated points from which to triangulate the principles of programming languages. There are good, free implementations of these three languages on a variety of platforms, so you can enjoy tinkering with them. Interleaved with the tutorial chapters are philosophical chapters that discuss important concepts of programming languages more abstractly. Although these chapters are abstract, they are not particularly mathematical. Programming languages have, to be sure, an interesting and elegant mathematics, but there is plenty to appreciate about programming languages without going in that direction, where not all readers can follow or care to follow.

Before you read further, be warned: this book assumes that you already know at least one programming language well—at the level normally achieved by a college student after two semesters of study. It does not matter which language you know. But if you have not programmed before, this is not the right place to start learning how.

The rest of this chapter explains what makes programming languages such an interesting subject: the amazing variety, the odd controversies, the intriguing evolution, and the many connections to other branches of computing.

# 1.2 The Amazing Variety

One of the things that makes programming languages so fascinating is their diversity. Here is a quick glance at four very different kinds of languages, including the three core languages of this book.

# Imperative Languages

Here is an example in C, an imperative language. This is a function that computes the factorial of a non-negative integer.

```
int fact(int n) {
    int sofar = 1;
    while (n > 0) sofar *= n--;
    return sofar;
}
```

This example shows two of the hallmarks of an imperative language: assignment and iteration. The C statement sofar *= n--; is an assignment to the variable sofar. The variable has a current value that is changed each time an assignment is made. The statement also affects n, reducing its current value by one. The while loop repeats the statement over and over. Eventually, n’s current value should be-