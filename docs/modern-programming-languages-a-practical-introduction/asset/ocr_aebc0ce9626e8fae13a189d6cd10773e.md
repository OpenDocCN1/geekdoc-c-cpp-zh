# 14.2 A Memory Model Using Java Arrays

The techniques of memory management are slightly different for every different combination of language, operating system, and memory architecture. This chapter will assume that the operating system grants each running program one or more fixed-size regions of memory to use for its dynamic allocation. Today's general-purpose computers have operating systems and memory architectures that are more flexible and more complicated than this. The end of the chapter will return to some of these complications. For now, this simple model will suffice to illustrate some key ideas of memory management.

To make this more concrete (and to get more practice with Java), let's look at implementations of some memory-management techniques in Java. This requires a piece of Java not addressed in Chapter 13—arrays. Here is an example of an array declaration and initialization in Java:

```
int[] a = null;
```

This declares a to be a reference to an array of int values and initializes it to null. An array is really an object, so all the things you read in Chapter 13 about references and reference-type variables apply to arrays too. The type int[] means an array of int values. In general, to specify an array type in Java, give the element type followed by a pair of square brackets. For example, char[] is the type for arrays of char values and String[] is the type for arrays of strings. (String[] [] is the type for arrays of arrays of strings—in effect, two-dimensional arrays of strings—but this book will not be using arrays of more than one dimension.) The declaration above initializes a to null, so although a can hold a reference to an array of int values, it does not initially hold a reference to anything.

To make a be a reference to an array, allocate an array and assign the reference to a like this:

```
a = new int[100];
```

This creates a new array of 100 int values and stores a reference to that new array in a. To create an array you use the keyword new, much as when creating an object;