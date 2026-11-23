```
void addOne(int& i)
{
    i++; // Actually changes the original variable
}
```

The syntax for the call to the addOne() function with an integer reference is no different than if the function just took an integer.

```
int myInt { 7 };
addOne(myInt);
```

> NOTE There is a subtle difference between the two addOne() implementations.
> The version using pass-by-value accepts literals without a problem; for example,
> addOne(3) is legal. However, doing the same with the pass-by-reference version
> of addOne() will result in a compilation error. This can be solved by using
> reference-to-const parameters, discussed in the next section.

Here is another example where pass-by-reference comes in handy; it’s a simple swap function to swap the values of two ints:

```
void swap(int& first, int& second)
{
    int temp { first };
    first = second;
    second = temp;
}
```

You can call it like this:

```
int x { 5 }, y { 6 };
swap(x, y);
```

When swap() is called with the arguments x and y, the first parameter is initialized to refer to x,
and the second parameter is initialized to refer to y. When swap() modifies first and second, x
and y are actually changed.

A common quandary arises when you have a pointer to something that you need to pass to a function
that takes a reference. You can “convert” a pointer to a reference in this case by dereferencing the
pointer. This action gives you the value to which the pointer points, which the compiler then uses to
initialize the reference parameter. For example, you can call swap() like this:

```
int x { 5 }, y { 6 };
int *xp { &x }, *yp { &y };
swap(*xp, *yp);
```

Finally, if you have a function that needs to return an object of a class that is expensive to copy, you’ll
often see the function accepting an output parameter of type reference-to-non-const to such a class
that the function then modifies, instead of directly returning such an object. Developers thought that
this was the recommended way to prevent any performance penalties with creating copies when