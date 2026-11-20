Notice that the humans tend to cluster into smaller groups and pairs. In any case, I encourage you to play with the code to find other emergent behaviors.

# 6.16.6 What We've Learned

Goto labels don't have to be cumbersome to be useful. As a simple divider to a long Update() function, they can work fairly easily and still remain clear so long as the mechanism that switches between labels is clear and contained in one place such as a switch statement.

You can already make an argument to leave all of the logic within the switch statement and avoid the labels altogether, but this can easily make the switch statement larger and bulkier than necessary as well. In the end, the only difference is readability. If by using labels you make your code easier to follow, then using labels is fine. If your switch statement begins to overflow with different cases, then you might want to try another system outside of the switch, and labels might be a nice option.

On your own it's a good idea to see what this code would look like by adding different states. Perhaps when a zombie gets close enough to a human, that human could turn into a zombie. When a pair of humans gets close to a zombie, then the zombie might turn into a human. Simple mechanics like this can quickly add a very unpredictable level of behavior and emerge into a game mechanic simply through experimentation with the code itself.

# 6.17 More on Arrays

Arrays have a few different descriptions. Your standard array is called a single-dimensional array, which we have dealt with earlier. Other array types include multidimensional and jagged. Arrays can store any type of data; this includes other arrays.

# 6.17.1 Length and Count

Declaring an array is simple and uses a different operator than a class or function to contain its data. The square brackets [and] are used to tell the compiler that your identifier is going to be used for an array. The following statement declares an array of integers:

```
int[] ints;
```

We can dynamically declare an array of ints using the following notation. Use curly braces {} to contain the contents of the array assigned to primes.

```
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
```

Arrays have several functions associated with them, which we can use with different loops. To get the number of items in an array, we use the Length property of the array.

# 6.17.1.1 A Basic Example

We'll go with the MoreArrays project and start with the Example.cs component attached to the Main Camera in the scene provided.

```
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int items = primes.Length;
```

In this example, we assign an int items to the Length of the array. This is a common practice when using an array. We'll see why this is more useful than creating an array of a set length ahead of time in