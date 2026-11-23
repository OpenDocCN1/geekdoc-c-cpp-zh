
Running the program, you can see by the output that the method with the best match is taken:

```
Foo<int>()
Foo<>(T obj). obj type: String
```

Be aware that the method invoked is defined during compile time and not runtime. This can be easily demonstrated by adding a generic Bar<>() method that invokes the Foo<>() method, passing the generic parameter value along:

```
public class MethodOverloads
{
    // ...

    public void Bar<T>(T obj)
    {
        Foo(obj);
    }
}
```

The Main() method is now changed to invoke the Bar<>() method passing an int value:

```
static void Main()
{
    var test = new MethodOverloads();
    test.Bar<int>(41);
}
```

From the output on the console you can see that the generic Foo<>() method was selected by the Bar<>() method and not the overload with the int parameter. That's because the compiler selects the method that is invoked by the Bar<>() method during compile time. Because the Bar<>() method defines a generic parameter, and because there's a Foo<>() method that matches this type, the generic Foo<>() method is called. This is not changed during runtime when an int value is passed to the Bar<>() method:

```
Foo<>(T obj). obj type: Int32
```

## SUMMARY

This chapter introduced a very important feature of the CLR; generics. With generic classes you can create type-independent classes, and generic methods allow type-independent methods. Interfaces, structs, and delegates can be created in a generic way as well. Generics make new programming styles possible. You've seen how algorithms, particularly actions and predicates, can be implemented to be used with different classes — and all are type safe. Generic delegates make it possible to decouple algorithms from collections.

You will see more features and uses of generics throughout this book. Chapter 8, “Delegates, Lambdas, and Events,” introduces delegates that are often implemented as generics; Chapter 10, “Collections,” provides information about generic collection classes; and Chapter 11, “Language Integrated Query,” discusses generic extension methods. The next chapter demonstrates the use of generic methods with arrays.

## Arrays and Tuples

## WHAT'S IN THIS CHAPTER?

- Simple arrays
- Multidimensional arrays
- Jagged arrays
- The Array class
- Arrays as parameters
- Enumerations
- Tuples
- Structural comparison

## WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter are found at http://www.wrox.com/remtitle.cgi?isbn=1118154425 on the Download Code tab. The code for this chapter is divided into the following major examples:

- SimpleArrays
- SortingSample
- ArraySegment
- YieldDemo
- StructuralComparison

## MULTIPLE OBJECTS OF THE SAME AND DIFFERENT TYPES

If you need to work with multiple objects of the same type, you can use collections (see Chapter 10, “Collections”) and arrays. C# has a special notation to declare, initialize, and use arrays. Behind the scenes, the Array class comes into play, which offers several methods to sort and filter the elements inside the array. Using an enumerator, you can iterate through all the elements of the array.

To use multiple objects of different types, the type Tuple can be used. See the “Tuples” section later in this chapter for details about this type.

## SIMPLE ARRAYS

If you need to use multiple objects of the same type, you can use an array. An array is a data structure that contains a number of elements of the same type.

### Array Declaration

An array is declared by defining the type of elements inside the array, followed by empty brackets and a variable name. For example, an array containing integer elements is declared like this:

```
int[] myArray;
```

### Array Initialization

After declaring an array, memory must be allocated to hold all the elements of the array. An array is a reference type, so memory on the heap must be allocated. You do this by initializing the variable of the array using the new operator, with the type and the number of elements inside the array. Here, you specify the size of the array:

```
myArray = new int[4];
```

> NOTE Value types and reference types are covered in Chapter 3, “Objects and Types.”

With this declaration and initialization, the variable myArray references four integer values that are allocated on the managed heap (see Figure 6-1).

![](img/9fdff676649c44eb6299d9627f96c2c3_191_0.png)

FIGURE 6-1

> NOTE An array cannot be resized after its size is specified without copying all the elements. If you don’t know how many elements should be in the array in advance, you can use a collection (see Chapter 10).

Instead of using a separate line to declare and initialize an array, you can use a single line:

```
int[] myArray = new int[4];
```

You can also assign values to every array element using an array initializer. Array initializers can be used only while declaring an array variable, not after the array is declared:

```
int[] myArray = new int[4] { 4, 7, 11, 2 };
```

If you initialize the array using curly brackets, the size of the array can also be omitted, because the compiler can count the number of elements itself:

```
int[] myArray = new int[] { 4, 7, 11, 2 };
```

There's even a shorter form using the C# compiler. Using curly brackets you can write the array declaration and initialization. The code generated from the compiler is the same as the previous result:

```
int[] myArray = { 4, 7, 11, 2 };
```

### Accessing Array Elements

After an array is declared and initialized, you can access the array elements using an indexer. Arrays support only indexers that have integer parameters.

With the indexer, you pass the element number to access the array. The indexer always starts with a value of 0 for the first element. Therefore, the highest number you can pass to the indexer is the number of elements minus one, because the index starts at zero. In the following example, the array myArray is declared and initialized with four integer values. The elements can be accessed with indexer values 0, 1, 2, and 3.

```
int[] myArray = new int[] { 4, 7, 11, 2 };
int v1 = myArray[0]; // read first element
int v2 = myArray[1]; // read second element
myArray[3] = 44; // change fourth element
```

> NOTE If you use a wrong indexer value where that is bigger than the length of the array, an exception of type IndexOutOfRangeException is thrown.

If you don't know the number of elements in the array, you can use the Length property, as shown in this for statement:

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

> NOTE The foreach statement makes use of the IEnumerable and IEnumerator interfaces, which are discussed later in this chapter.

### Using Reference Types

In addition to being able to declare arrays of predefined types, you can also declare arrays of custom types. Let's start with the following Person class, the properties FirstName and LastName using auto-implemented properties, and an override of the ToString() method from the Object class (code file SimpleArrays/Person.cs):

```
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public override string ToString()
    {
        return String.Format("{0} {1}", FirstName, LastName);
    }
}
```

Declaring an array of two Person elements is similar to declaring an array of int:

```
Person[] myPersons = new Person[2];
```

However, be aware that if the elements in the array are reference types, memory must be allocated for every array element. If you use an item in the array for which no memory was allocated, a NullReferenceException is thrown.

> NOTE For information about errors and exceptions, see Chapter 16, “Errors and Exceptions.”

You can allocate every element of the array by using an indexer starting from 0:

```
myPersons[0] = new Person { FirstName="Ayrton", LastName="Senna" };
myPersons[1] = new Person { FirstName="Michael", LastName="Schumacher" };
```

Figure 6-2 shows the objects in the managed heap with the Person array. myPersons is a variable that is stored on the stack. This variable references an array of Person elements that is stored on the managed heap. This array has enough space for two references. Every item in the array references a Person object that is also stored in the managed heap.

![](img/9fdff676649c44eb6299d9627f96c2c3_193_0.png)

FIGURE 6-2

Similar to the int type, you can also use an array initializer with custom types:

```
Person[] myPersons =
{
    new Person { FirstName="Ayrton", LastName="Senna" },
    new Person { FirstName="Michael", LastName="Schumacher" }
};
```

## MULTIDIMENSIONAL ARRAYS

Ordinary arrays (also known as one-dimensional arrays) are indexed by a single integer. A multidimensional array is indexed by two or more integers.

Figure 6-3 shows the mathematical notation for a two-dimensional array that has three rows and eight columns. The first row has the values 1, 2, and 3, and the third row has the values 7, 8, and 9.

![](img/9fdff676649c44eb6299d9627f96c2c3_193_1.png)

FIGURE 6-3

To declare this two-dimensional array with C#, you put a comma inside the brackets. The array is initialized by specifying the size of every dimension (also known as rank). Then the array elements can be accessed by using two integers with the indexer:

```
int[,] twodim = new int[3, 3];
twodim[0, 0] = 1;
```
