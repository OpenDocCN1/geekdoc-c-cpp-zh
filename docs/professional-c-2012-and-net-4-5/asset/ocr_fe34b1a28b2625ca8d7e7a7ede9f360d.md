```
public string LastName { get; set; }
public override string ToString()
{
    return String.Format("{0} {1}", FirstName, LastName);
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

![](bbox=[0.48, 0.45, 0.9, 0.56])

FIGURE 6-2

Similar to the int type, you can also use an array initializer with custom types:

```
Person[] myPersons =
{
    new Person { FirstName="Ayrton", LastName="Senna" },
    new Person { FirstName="Michael", LastName="Schumacher" }
};
```

# MULTIDIMENSIONAL ARRAYS

Ordinary arrays (also known as one-dimensional arrays) are indexed by a single integer. A multidimensional array is indexed by two or more integers.

Figure 6-3 shows the mathematical notation for a two-dimensional array that has three rows and eight columns. The first row has the values 1, 2, and 3, and the third row has the values 7, 8, and 9.

![](bbox=[0.76, 0.76, 0.88, 0.82])

FIGURE 6-3

To declare this two-dimensional array with C#, you put a comma inside the brackets. The array is initialized by specifying the size of every dimension (also known as rank). Then the array elements can be accessed by using two integers with the indexer:

```
int[,] twodim = new int[3, 3];
twodim[0, 0] = 1;
```