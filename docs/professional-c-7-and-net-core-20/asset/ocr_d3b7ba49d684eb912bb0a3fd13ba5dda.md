already used the Length property or iterated through the array by using the foreach statement. By doing this, you are using the GetEnumerator method of the Array class.

Other properties implemented by the Array class are LongLength, for arrays in which the number of items doesn't fit within an integer, and Rank, to get the number of dimensions.

Let's have a look at other members of the Array class by getting into various features.

# Creating Arrays

The Array class is abstract, so you cannot create an array by using a constructor. However, instead of using the C# syntax to create array instances, it is also possible to create arrays by using the static CreateInstance method. This is extremely useful if you don't know the type of elements in advance, because the type can be passed to the CreateInstance method as a Type object.

The following example shows how to create an array of type int with a size of 5. The first argument of the CreateInstance method requires the type of the elements, and the second argument defines the size. You can set values with the SetValue method, and read values with the GetValue method (code file SimpleArrays/Program.cs):

```
Array intArray1 = Array.CreateInstance(typeof(int), 5);
for (int i = 0; i < 5; i++)
{
    intArray1.SetValue(33, i);
}
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(intArray1.GetValue(i));
}
```

You can also cast the created array to an array declared as int[] :

```
int[] intArray2 = (int[]) intArray1;
```

The CreateInstance method has many overloads to create multidimensional arrays and to create arrays that are not 0 based. The following example creates a two-dimensional array with 2 x 3 elements. The first dimension is 1 based; the second dimension is 10 based:

```
int[] lengths = { 2, 3 };
int[] lowerBounds = { 1, 10 };
Array racers = Array.CreateInstance(typeof(Person), lengths, lowerBounds);
```

Setting the elements of the array, the SetValue method accepts indices for every dimension:

```
racers.SetValue(new Person("Alain", "Prost", 1, 10);
racers.SetValue(new Person("Emerson", "Fittipaldi", 1, 11);
racers.SetValue(new Person("Myrtle", "Senna", 1, 12);
racers.SetValue(new Person("Michael", "Schumacher", 2, 10);
racers.SetValue(new Person("Fernando", "Alonso", 2, 11);
racers.SetValue(new Person("Jenson", "Button", 2, 12);
```

Although the array is not 0 based, you can assign it to a variable with the normal C# notation. You just have to take care not to cross the boundaries:

```
Person[] racers2 = (Person[]) racers;
Person first = racers2[1, 10];
Person last = racers[2, 12];
```

# Copying Arrays

Because arrays are reference types, assigning an array variable to another one just gives you two variables referencing the same array. For copying arrays, the array implements the interface ICloneable. The Clone method that is defined with this interface creates a shallow copy of the array.