
Exercise 12 Write a function pow of type real * int -> real that raises a real number to an integer power. Your function need not behave well if the integer power is negative.

Exercise 13 Write a function max of type int list -> int that returns the largest element of a list of integers. Your function need not behave well if the list is empty. Hint: Write a helper function maxhelper that takes as a second parameter the largest element seen so far. Then you can complete the exercise by defining fun max x = maxhelper (tl x, hd x) ;

Exercise 14 Write a function isPrime of type int -> bool that returns true if and only if its integer parameter is a prime number. Your function need not behave well if the parameter is negative.

Exercise 15 Write a function select of this type: 'a list * ('a -> bool) -> 'a list that takes a list and a function f as parameters. Your function should apply f to each element of the list and should return a new list containing only those elements of the original list for which f returned true. (The elements of the new list may be given in any order.) For example, evaluating select ( [1,2,3,4,5,6,7,8,9,10] , isPrime) should result in a list like [7,5,3,2]. This is an example of a higher-order function, since it takes another function as a parameter. We will see much more about higher-order functions in Chapter 9.

## Further Reading

This is a great book to help you learn more about ML:

Ullman, Jeffrey D. Elements of ML Programming. Upper Saddle River, NJ: Prentice Hall, 1998.

It covers the basics seen in this chapter, the more advanced things that will be seen in later chapters, and the even more advanced things there will not be time to discuss.

## Chapter 6
### Types

### 6.1 Introduction

You have used types in every program you have ever written. That claim can be made pretty confidently without even knowing which languages you have used, because in one way or another, types are important in almost every programming language.1 You already know at least one type system pretty well: the type system of the programming language you use most often. You are probably very familiar with its basic type rules and with the kinds of errors caused by breaking those rules. In short, you already have a lot of concrete knowledge about types.

This chapter explores types in a more abstract way.

1. There are exceptions, but not many. If a language has operations that are meaningless on some values (like real addition for real values) and meaningless on others (like integer addition for real values), then types are a part of the picture. That description covers virtually all modern, high-level languages; it even covers most machine languages for modern processors, which have separate instructions for arithmetic on different types of operands. Only a language in which all operations are meaningful on all values could be considered free of types; BCPL, an ancestor of Java, comes to mind.

The two main sections of this chapter deal with two basic questions: what are types and what are they used for? To explore what types are, section 6.2 presents a menagerie of types, a guided tour of some of the many different types from different programming languages, organized around an interesting connection between programming-language types and mathematical sets. To explore what types are used for, section 6.3 gives an overview of some of the many ways types are used in modern programming languages.

### 6.2 A Menagerie of Types

There are many different programming languages (and a new one born every minute!), and there are many different types used in each language. Types are as various as the beasts of the earth, and it is dry work trying to study them all.

This section presents only a few interesting samples, using examples from only a few different languages. The organizing principle here is the interesting connection between programming-language types and mathematical sets. Almost every way of constructing sets in mathematics occurs in some programming language as a way of constructing types.

### A Type Is a Set

These are the five most important words in this chapter: “A type is a set.” When you declare that a variable has a certain type, you are saying that the values the variable can have are elements of a certain set. For example, consider this definition in the Java language:

```
int n;
```

Even if you do not know Java, you might well guess that the variable n cannot have values like the string “Hello there” or the real number 3.14. The definition says that n can only have values from a certain set—the int set, which is a bit like the mathematical set of integers (but not exactly, as is shown below).

A type is a set of values. All the elements of that set share a common representation: they are encoded in the computer’s memory in the same way. For instance, all the elements of an int set might be represented using a 32-bit binary encoding, and all the elements of a char set might be represented using the 8-bit ASCII encoding.

All the elements of a type have something else in common too: the collection of operations the language supports for them. For example, in ML (as in many languages) it is legal to subtract any two int values, but it is not legal to subtract two string values. Subtraction is supported for all pairs of values of the int type.

As we examine some common types in the next section, we will look not only at the set of values for each type, but also at the representation and the set of supported operations.

### Primitive Types and Constructed Types

Every type system starts with primitive types like ML's int and real. In addition, modern languages give a programmer a way to define constructed types in terms of primitive ones.

> Any type that a program can use but cannot define for itself is a primitive type in the language. Any type that a program can define for itself (using the primitive types) is a constructed type.

For example, here is an ML definition of a new ML type called intpair:

```
type intpair = int * int;
```

This defines a constructed type, the set of pairs of int values. Once the ML language system has processed this definition, it will recognize intpair as a legal type name. The type int, on the other hand, is a primitive type of ML. It is not possible for an ML program to make its own definition for the type int that works like the original.

Usually, the predefined types in a language are the primitive types, but not always. In ML, for example, there is the predefined type bool. ML programs use bool without having to give a definition for it. But it is not considered to be a primitive type of ML, because an ML program can define for itself a type exactly like the predefined bool (Chapter 11 shows how). The above definition of constructed type provides a loophole for this. A type that a program can define for itself is a constructed type, even if programs are allowed to assume that the definition is already given.

The definition of each programming language describes the primitive types for that language. In some cases the definition says exactly what the set for each primitive type must be. In other cases, the definition leaves some wiggle room, so that different implementations can choose different sets.

For an example of the first kind of language, consider Java. A browser displaying a Web page that contains a Java program ought to produce the same results as another browser no matter which browser it is and what kind of computer it is running on. The designers of Java wanted to define the language so that Java programs would run exactly the same on different platforms. To help make this possible, the Java language definition says exactly what the set for each primitive type must be. For example, int must always be the set of all integers that can be represented using a 32-bit, signed word; that is, the set of integers between -2^31 and 2^31-1, inclusive.2

ML and C are languages that allow different implementations to define the primitive types differently. One reason for doing this is to allow different compilers to generate efficient machine-language code for different processors. A C compiler for a 64-bit processor might choose a large int set to match the large word size, while a C compiler for a 32-bit processor might choose a smaller int set to match the smaller word size. Of course, this difference is visible to the program; it is all too easy to write a C program that works only on machines with a particular word size. To help programmers write portable programs, an API usually offers some way for the program to find out the exact definition of the primitive types. In C environments a standard header file called limits.h defines constants such as INT_MIN and INT_MAX. In ML programs can check the values of Int.minInt and Int.maxInt. (The int type in ML may even be implemented with support for integers of unbounded range, limited only by available memory. In this case Int.maxInt has the value NONE, since there is no predefined maximum int.)

Since a language usually has relatively few primitive types, a large and expressive type system must be built with constructed types. All the types discussed below are constructed types. Most modern languages have a collection of type constructors that is expressive enough to construct infinitely many types.

### Enumerations

The simplest way to construct a set in mathematics is to explicitly list all its elements. For example, if we want the set of the numbers 1 through 5, we can just write [1,2,3,4,5]. Or if we want the set of primary colors, we can just write {red, green, blue}. Similarly, many programming languages allow a programmer to define new types called enumerations by listing all the elements of the type. Here are some examples (using C, Ada, Pascal, and ML, in that order):

```
enum coin {penny, nickel, dime, quarter};
type GENDER is (MALE, FEMALE);
type primaryColors = (red, green, blue);
datatype day = M | Tu | W | Th | F | Sa | Su;
```

2. Java programs ought to appear the same on different platforms, but this idea is notoriously difficult to achieve or even to approach. It isn't just a question of making a strict language definition. The deeper difficulty lies in making the many application programming interfaces work the same across platforms.
