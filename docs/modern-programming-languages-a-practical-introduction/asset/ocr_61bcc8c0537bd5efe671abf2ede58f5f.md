type must be. For example, int must always be the set of all integers that can be represented using a 32-bit, signed word; that is, the set of integers between -2^31 and 2^31-1, inclusive.2

ML and C are languages that allow different implementations to define the primitive types differently. One reason for doing this is to allow different compilers to generate efficient machine-language code for different processors. A C compiler for a 64-bit processor might choose a large int set to match the large word size, while a C compiler for a 32-bit processor might choose a smaller int set to match the smaller word size. Of course, this difference is visible to the program; it is all too easy to write a C program that works only on machines with a particular word size. To help programmers write portable programs, an API usually offers some way for the program to find out the exact definition of the primitive types. In C environments a standard header file called limits.h defines constants such as INT_MIN and INT_MAX. In ML programs can check the values of Int.minInt and Int.maxInt. (The int type in ML may even be implemented with support for integers of unbounded range, limited only by available memory. In this case Int.maxInt has the value NONE, since there is no predefined maximum int.)

Since a language usually has relatively few primitive types, a large and expressive type system must be built with constructed types. All the types discussed below are constructed types. Most modern languages have a collection of type constructors that is expressive enough to construct infinitely many types.

# Enumerations

The simplest way to construct a set in mathematics is to explicitly list all its elements. For example, if we want the set of the numbers 1 through 5, we can just write [1,2,3,4,5]. Or if we want the set of primary colors, we can just write {red, green, blue}. Similarly, many programming languages allow a programmer to define new types called enumerations by listing all the elements of the type. Here are some examples (using C, Ada, Pascal, and ML, in that order):

```
enum coin {penny, nickel, dime, quarter};
type GENDER is (MALE, FEMALE);
type primaryColors = (red, green, blue);
datatype day = M | Tu | W | Th | F | Sa | Su;
```

2. Java programs ought to appear the same on different platforms, but this idea is notoriously difficult to achieve or even to approach. It isn't just a question of making a strict language definition. The deeper difficulty lies in making the many application programming interfaces work the same across platforms.