> NOTE An array cannot be resized after its size is specified without copying all the elements. If you don’t know how many elements should be in the array in advance, you can use a collection (see Chapter 10).

Instead of using a separate line to declare and initialize an array, you can use a single line:

```
int[] myArray = new int[4];
```

You can also assign values to every array element using an array initializer. You can use array initializers only while declaring an array variable, not after the array is declared:

```
int[] myArray = new int[4] { 4, 7, 11, 2 };
```

If you initialize the array using curly brackets, you can also omit the size of the array because the compiler can count the number of elements:

```
int[] myArray = new int[] { 4, 7, 11, 2 };
```

There’s even a shorter form using the C# compiler. Using curly brackets you can write the array declaration and initialization. The code generated from the compiler is the same as the previous result:

```
int[] myArray = { 4, 7, 11, 2 };
```

# Accessing Array Elements

After an array is declared and initialized, you can access the array elements using an indexer. Arrays support only indexers that have integer parameters.

With the indexer, you pass the element number to access the array. The indexer always starts with a value of 0 for the first element. Therefore, the highest number you can pass to the indexer is the number of elements minus one, because the index starts at zero. In the following example, the array myArray is declared and initialized with four integer values. The elements can be accessed with indexer values 0, 1, 2, and 3.

```
int[] myArray = new int[] { 4, 7, 11, 2 };
int v1 = myArray[0]; // read first element
int v2 = myArray[1]; // read second element
myArray[3] = 44; // change fourth element
```

> NOTE If you use a wrong indexer value that is bigger than the length of the array, an exception of type IndexOutOfRangeException is thrown.

If you don’t know the number of elements in the array, you can use the Length property, as shown in this for statement:

```
for (int i = 0; i < myArray.Length; i++)
{
    Console.WriteLine(myArray[i]);
}
```

Instead of using a for statement to iterate through all the elements of the array, you can also use the foreach statement:

```
foreach (var val in myArray)
{
    Console.WriteLine(val);
}
```