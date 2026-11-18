# # Arrays

An array is essentially a block of memory locations of the same type, referred to by a common name. Each location is referred to as an element. As an analogy, we think of the word, “duck”, rather than the letters “d”, “u”, “c”, and “k”. We have a word (an array) consisting of a number of letters (elements). Taken as a whole the word does something useful, and sometimes we treat the whole word as a single unit. There are times, though, when we are interested in what the individual letters actually are and we are usually very interested in the order in which the letters appear.

The individual locations within an array are known as array elements (corresponding to the letters in our example), and each element can be referred to by its position within the array. So rather than using, say, 30 String variables to store the names of students in a class, we can use an array variable containing 30 Strings. Also, rather than having to refer to the 23rd String variable, we can access an 23rd element of the array.

The first stage in using an array is obviously to declare one and to get hold of some suitable memory. Generally, an array is declared as follows:

```
<variable type> <identifier>[];
```

And initialised as follows:

```
<identifier>= new <variable type> [<number of elements>];
```

It is probably best to introduce an example here. Suppose that we want to create an array of four integers. This is a process of two stages and is achieved by:

```
int numbers[];
numbers= new int[4];
```

The first line' tells the compiler to allocate a block of memory large enough to store four integer values. This block can then be referred to by the name numbers. The square brackets after the identifier tell the compiler that this identifier refers to an array. The new keyword on the second line allocates memory to objects (you have seen it before creating objects of your own), and the 4 in the square brackets gives the number of elements in the array. The variable types must match between these lines, or else the compiler will complain.

As usual it is possible to combine these two steps. These two lines could of course be written as a single statement:

```
int numbers[]= new int[4];
```

Now we have an array, we need to access the individual elements. Values are assigned to the elements in an array using the element’s position in the array (this position is also known as the index). For example:

```
numbers[1] = 5; // assigns the value 5 to the element with index 1
```

To refer to an element of an array, we use the square brackets seen earlier, with the relevant array index between them. We have in fact seen this syntax before when we have been interested in extracting a command-line argument. It now