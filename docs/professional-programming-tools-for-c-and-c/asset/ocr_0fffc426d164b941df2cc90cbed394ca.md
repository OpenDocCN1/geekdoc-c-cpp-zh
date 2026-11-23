# Assumed Knowledge

The basics of programming with C and C++ are not covered in this book. You should already be able to write at least a few simple C programs with loops, arrays, `printf()`, and text file output, and know the basics of dynamic memory allocation. You should know that

```
int* my_pointer = malloc( 16 * sizeof( int ) );
```

allocates heap memory large enough to store 16 integers, and stores the address of the first byte of that in my_pointer.

The compiler is the most useful C programming tool of course, but I expect you already know how to compile and link a simple program with your chosen compiler, e.g.

```
gcc main.c
```

Even if you're using a different compiler with different settings and flags, it's a helpful competency to also know the basics of GCC or Clang. GCC and Clang are used everywhere in the industry and almost everywhere to compile free and open source software; which is in turn used by non-free industry software extensively. You will certainly need to compile some of it in your career.

If you're not comfortable with these topics yet then I suggest the following might be a useful start:

+   - Find or borrow an entry-level C programming book.
+   - Take a short course or follow video tutorials (the first results I looked through on YouTube were all pretty good).
+   - Follow some online tutorials such as those at https://www.cprogramming.com/, which will get you up to speed for free.
+   - Ask for advice, code reviews, or mentoring from experienced C programmers.