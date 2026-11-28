This class template will store elements of type `T` in a dynamically generated array. This explains why the pointer `aptr`, which will point to the base of this array, is declared to be of type `T*`, a pointer to `T`. Likewise, the overloaded array subscription operator returns a value of type `T`. Notice, however, that the `size` member function and the member `arraySize` that represents the number of elements stored in the array are both of type `int`. This makes sense because the number of elements in an array is always an integer, regardless of the type of element the array stores.

You can think of the `SimpleVector` template as a generic pattern that can be specialized to create classes of `SimpleVector` that hold `double`, `long`, `string`, or any other type that you can define. The rule is that you form the name of such an actual class by appending a list of the actual types, enclosed in angled brackets, to the name of the class template:

+   - `SimpleVector<double>` is the name of a class that stores arrays of `double`.
+   - `SimpleVector<string>` is the name of a class that stores arrays of `string`.
+   - `SimpleVector<char>` is the name of a class that stores arrays of `char`.

Let us look at some examples of defining objects:

```
SimpleVector<int>  iTable1;
SimpleVector<double> dTable1;
SimpleVector<double> dTable2(10);
```

The first two statements use default constructors to create `iTable1` and `dTable1`, which are respectively arrays of `int` and `double` of size 0. The last statement uses the convert constructor to create an array of 10 elements of type `double`.

Defining a member function of a template class inside the class is straightforward: an example is furnished by the definition of the default constructor in the `SimpleVector` class. To define a member function outside the class, you must prefix the definition of the member function with a template header that specifies the list of type parameters, and then within the definition, use the name of the class template followed by a list of the type parameters in angled brackets whenever you need the *name of the class*.

Let us use the operator `[ ]` function to illustrate the definition of a member function outside the class.

```
template <class T>
T &SimpleVector<T>::operator[](int sub)
{
    if (sub < 0 || sub >= arraySize)
        subError();
    return aptr[sub];
}
```

In this definition, the name of the class is needed just before the scope resolution operator, so we have `SimpleVector<T>` at that place. As another example, consider the definition of the convert constructor:

```
template <class T>
SimpleVector<T>::SimpleVector(int s)
{
    arraySize = s;
    aptr = new T [s];
    for (int count = 0; count < arraySize; count++)
        aptr[count] = T();
}
```