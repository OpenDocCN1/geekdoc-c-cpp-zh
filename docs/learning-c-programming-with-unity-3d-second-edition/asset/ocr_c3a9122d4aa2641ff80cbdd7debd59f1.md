# 6.17 More on Arrays

In the previous chapter we generated an array by using the FindAllObjectsOfType() function. This returned an array filled with everything in the scene, cameras and lights included. To iterate through the array we used the foreach() function and searched every game object for a human component. Using that array we were also able to find the closest human to the zombie.

Arrays have a few different descriptions. Your standard array is called a single-dimensional array. The Array of game objects from the previous example is a single dimensional array. Other array types include multidimensional and jagged. Arrays can store any data type; this includes other arrays.

# 6.17.1 Length and Count

Declaring an array is simple and uses a different operator than a class or function to contain its data. The square brackets [ and ] are used to tell the compiler that your identifier is going to be used for an array. The following statement declares an array of integers:

```
int i;
/* a single int value */
int[] ints;
/* array of ints without any values */
Debug.Log(i + ints[0]);
/* Cannot use i or ints without values */
```

We can dynamically declare an array of ints using the following notation. Use curly braces { } to contain the contents of the array assigned to primes.

```
int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
/*
/*
/* brackets tell lexer to
/* create array for given type
/*
*/
```

Arrays have several functions associated with them, which we can use with different loops. To get the number of items in an array, we use the Length property of the array.

# 6.17.1.1 A Basic Example

In the MoreOnArrays scene start with the MoreOnArrays.cs script attached to the MoreOnArrays game object in the scene.

```
int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int primeLength = primes.Length;
```

In this example, we assign primeLength to the Length of the primes array. We'll see why this is more useful than creating an array of a set length ahead of time in a moment. To use this in a for loop, we use the following syntax shown in the following code fragment added to the Start() function:

```
for (int i = 0; i < primeslength; i++)
{
    Debug.Log(primes[i]);
}
```