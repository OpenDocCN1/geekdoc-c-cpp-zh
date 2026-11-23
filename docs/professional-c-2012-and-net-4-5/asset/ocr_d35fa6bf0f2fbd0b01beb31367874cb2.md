> NOTE The Array class also offers Sort methods that require a delegate as an argument. With this argument you can pass a method to do the comparison of two objects, rather than rely on the IComparable or IComparer interfaces. Chapter 8, “Delegates, Lambdas, and Events,” discusses how to use delegates.

# ARRAYS AS PARAMETERS

Arrays can be passed as parameters to methods, and returned from methods. Returning an array, you just have to declare the array as the return type, as shown with the following method GetPersons():

```
static Person[] GetPersons()
{
    return new Person[ ]
    {
        new Person { FirstName="Damon", LastName="Hill" },
        new Person { FirstName="Niki", LastName="Lauda" },
        new Person { FirstName="Ayrton", LastName="Senna" },
        new Person { FirstName="Graham", LastName="Hill" }
    };
}
```

Passing arrays to a method, the array is declared with the parameter, as shown with the method DisplayPersons():

```
static void DisplayPersons(Person[] persons)
{
    //...
}
```

# Array Covariance

With arrays, covariance is supported. This means that an array can be declared as a base type and elements of derived types can be assigned to the elements.

For example, you can declare a parameter of type object[] as shown and pass a Person[] to it:

```
static void DisplayArray(object[] data)
{
    //...
}
```

> NOTE Array covariance is only possible with reference types, not with value types. In addition, array covariance is an issue that can only be resolved with runtime exceptions. If you assign a Person array to an object array, the object array can then be used with anything that derives from the object. The compiler accepts, for example, passing a string to array elements. However, because a Person array is referenced by the object array, a runtime exception, ArrayTypeMismatchException, occurs.

# ArraySegment<T>

The struct ArraySegment<T> represents a segment of an array. If you are working with a large array, and different methods work on parts of the array, you could copy the array part to the different methods. Instead of creating multiple arrays, it is more efficient to use one array and pass the complete array to