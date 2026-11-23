
```
twodim[0, 1] = 2;
twodim[0, 2] = 3;
twodim[0, 1] = 4;
twodim[1, 1] = 5;
twodim[1, 2] = 6;
twodim[2, 0] = 7;
twodim[2, 1] = 8;
twodim[2, 2] = 9;
```

> **NOTE** After declaring an array, you cannot change the rank.

You can also initialize the two-dimensional array by using an array indexer if you know the values for the elements in advance. To initialize the array, one outer curly bracket is used, and every row is initialized by using curly brackets inside the outer curly brackets:

```
int[,] twodim = {
    { 1, 2, 3 },
    { 4, 5, 6 },
    { 7, 8, 9 }
};
```

> **NOTE** When using an array initializer, you must initialize every element of the array. It is not possible to defer the initialization of some values until later.

By using two commas inside the brackets, you can declare a three-dimensional array:

```
int[,,] threedim = {
    { { 1, 2 }, { 3, 4 } },
    { { 5, 6 }, { 7, 8 } },
    { { 9, 10 }, { 11, 12 } }
};
Console.WriteLine(threedim[0, 1, 1]);
```

## JAGGED ARRAYS

A two-dimensional array has a rectangular size (for example, 3 × 3 elements). A jagged array provides more flexibility in sizing the array. With a jagged array every row can have a different size.

Figure 6-4 contrasts a two-dimensional array that has 3 × 3 elements with a jagged array. The jagged array shown contains three rows, with the first row containing two elements, the second row containing six elements, and the third row containing three elements.

| Two-Dimensional Array |
|---|
| 1 | 2 | 3 |
| 4 | 5 | 6 |
| 7 | 8 | 9 |

| Jagged Array |
|---|
| 1 | 2 |
| 3 | 4 | 5 | 6 | 7 | 8 |
| 9 | 10 | 11 |

FIGURE 6-4

A jagged array is declared by placing one pair of opening and closing brackets after another. To initialize the jagged array, only the size that defines the number of rows in the first pair of brackets is set. The second brackets that define the number of elements inside the row are kept empty because every row has a different number of elements. Next, the element number of the rows can be set for every row:

```
int[][] jagged = new int[3][];
jagged[0] = new int[2] { 1, 2 };
jagged[1] = new int[6] { 3, 4, 5, 6, 7, 8 };
jagged[2] = new int[3] { 9, 10, 11 };
```

You can iterate through all the elements of a jagged array with nested `for` loops. In the outer `for` loop every row is iterated, and the inner `for` loop iterates through every element inside a row:

```
for (int row = 0; row < jagged.Length; row++)
{
    for (int element = 0; element < jagged[row].Length; element++)
    Console.WriteLine("row: {0}, element: {1}, value: {2}", row, element,
    jagged[row][element]);
}
```

The output of the iteration displays the rows and every element within the rows:

```
row: 0, element: 0, value: 1
row: 0, element: 1, value: 2
row: 1, element: 0, value: 3
row: 1, element: 1, value: 4
row: 1, element: 2, value: 5
row: 1, element: 3, value: 6
row: 1, element: 4, value: 7
row: 1, element: 5, value: 8
row: 2, element: 0, value: 9
row: 2, element: 1, value: 10
row: 2, element: 2, value: 11
```

## ARRAY CLASS

Declaring an array with brackets is a C# notation using the `Array` class. Using the C# syntax behind the scenes creates a new class that derives from the abstract base class `Array`. This makes it possible to use methods and properties that are defined with the `Array` class with every C# array. For example, you’ve already used the `Length` property or iterated through the array by using the `foreach` statement. By doing this, you are using the `GetEnumerator()` method of the `Array` class.

Other properties implemented by the `Array` class are `LongLength`, for arrays in which the number of items doesn’t fit within an integer, and `Rank`, to get the number of dimensions.

Let’s have a look at other members of the `Array` class by getting into various features.

### Creating Arrays

The `Array` class is abstract, so you cannot create an array by using a constructor. However, instead of using the `C#` syntax to create array instances, it is also possible to create arrays by using the static `CreateInstance()` method. This is extremely useful if you don’t know the type of elements in advance, because the type can be passed to the `CreateInstance()` method as a `Type` object.

The following example shows how to create an array of type `int` with a size of 5. The first argument of the `CreateInstance()` method requires the type of the elements, and the second argument defines the size. You can set values with the `SetValue()` method, and read values with the `GetValue()` method (code file `SimpleArrays/Program.cs`):

```
Array intArray1 = Array.CreateInstance(typeof(int), 5);
for (int i = 0; i < 5; i++)
{
    intArray1.SetValue(i, i);
}
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(intArray1.GetValue(i));
}
```

You can also cast the created array to an array declared as `int[]`:

```
int[] intArray2 = (int[])intArray1;
```

The `CreateInstance()` method has many overloads to create multidimensional arrays and to create arrays that are not 0-based. The following example creates a two-dimensional array with 2 × 3 elements. The first dimension is 1-based; the second dimension is 10-based:

```
int[] lengths = { 2, 3 };
int[] lowerBounds = { 1, 10 };
Array racers = Array.CreateInstance(typeof(Person), lengths, lowerBounds);
```

Setting the elements of the array, the `SetValue()` method accepts indices for every dimension:

```
racers.SetValue(new Person
{
    FirstName = "Alain",
    LastName = "Prost",
}, index1: 1, index2: 10);
racers.SetValue(new Person
{
    FirstName = "Emerson",
    LastName = "Fittipaldi",
}, 1, 11);
racers.SetValue(new Person
{
    FirstName = "Ayrton",
    LastName = "Senna",
}, 1, 12);
racers.SetValue(new Person
{
    FirstName = "Michael",
    LastName = "Schumacher",
}, 2, 10);
racers.SetValue(new Person
{
    FirstName = "Fernando",
    LastName = "Alonso",
}, 2, 11);
racers.SetValue(new Person
{
    FirstName = "Jenson",
    LastName = "Button",
}, 2, 12);
```

Although the array is not 0-based, you can assign it to a variable with the normal C# notation. You just have to take care not to cross the boundaries:

```
Person[,] racers2 = (Person[,])racers;
Person first = racers2[1, 10];
Person last = racers2[2, 12];
```

### Copying Arrays

Because arrays are reference types, assigning an array variable to another one just gives you two variables referencing the same array. For copying arrays, the array implements the interface ICloneable. The Clone() method that is defined with this interface creates a shallow copy of the array.

![](img/9fdff676649c44eb6299d9627f96c2c3_197_0.png)

If the elements of the array are value types, as in the following code segment, all values are copied (see Figure 6-5):

```
int[] intArray1 = { 1, 2 };
int[] intArray2 = (int[])intArray1.Clone();
```

If the array contains reference types, only the references are copied, not the elements. Figure 6-6 shows the variables beatles and beatlesClone, where beatlesClone is created by calling the Clone() method from beatles. The Person objects that are referenced are the same for beatles and beatlesClone. If you change a property of an element of beatlesClone, you change the same object of beatles (code file SimpleArray/Program.cs):

![](img/9fdff676649c44eb6299d9627f96c2c3_197_1.png)

```
Person[] beatles = {
    new Person { FirstName="John", LastName="Lennon" },
    new Person { FirstName="Paul", LastName="McCartney" }
};

Person[] beatlesClone = (Person[])beatles.Clone();
```

Instead of using the Clone() method, you can use the Array.Copy() method, which also creates a shallow copy. However, there's one important difference with Clone() and Copy(): Clone() creates a new array; with Copy() you have to pass an existing array with the same rank and enough elements.

> NOTE If you need a deep copy of an array containing reference types, you have to iterate the array and create new objects.

### Sorting

The Array class uses the Quicksort algorithm to sort the elements in the array. The Sort() method requires the interface IComparable to be implemented by the elements in the array. Simple types such as System.String and System.Int32 implement IComparable, so you can sort elements containing these types.

With the sample program, the array name contains elements of type string, and this array can be sorted (code file SortingSample/Program.cs):

```
string[] names = {
    "Christina Aguilera",
    "Shakira",
    "Beyonce",
    "Lady Gaga"
};
```

```
Array.Sort(names);
```
