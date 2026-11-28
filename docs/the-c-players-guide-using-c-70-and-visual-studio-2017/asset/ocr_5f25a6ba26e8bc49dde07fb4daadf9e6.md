We first specify the access level of the indexer—public in our case—along with the type that it returns. (Note that we don't have to use public and static, unlike overloading other operators.) We then use the this keyword, and the square brackets ([ and ]), which indicate indexing. Inside of the brackets we list the type and name of the indexing variable that we'll use inside of this indexer.

Then, like a property, we have a get and a set block. Note that we do not need to have both of these if we don't want. We can get away with just one. Inside of the get and set blocks, we can use our index variable, and like properties, we can use the value keyword in the setter to refer to the value that is being assigned.

In this example, I'm making it so that people can refer to the x and y components of the vector using the 0 and 1 index respectively. With this in place, we would now be able to do this:

```
```
Vector v = new Vector(5, 2);
double xComponent = v[0]; // Use indexing to set the x variable.
double yComponent = v[1]; // Use indexing to set the y variable.
```
```

This is much clearer than if we had been forced to do it with methods. (xComponent = v.GetIndex(0);)

# ## Using Other Types as an Index

We're not stuck with just using ints as an index. We can use any type we want. For example, strings:

```
```
public double this[string component]
{
    get
    {
        if (component == "x") { return X; }
        if (component == "y") { return Y; }
        throw new IndexOutOfRangeException();
    }

    set
    {
        if (component == "x") { X = value; }
        if (component == "y") { Y = value; }
        throw new IndexOutOfRangeException();
    }
}
```
```

This code is very similar to what we just saw, except that we're using a string for indexing. If they ask for "x", we return the x-component. If they ask for "y", we return the y-component.

So now we'd be able to do this:

```
```
Vector v = new Vector(5, 2);
double xComponent = v["x"]; // Indexing operator with strings.
double yComponent = v["y"];
```
```

There's still more! We can do indexing with multiple indices. Adding in multiple indices is as simple as listing all of them inside of the square brackets when you define your indexer:

```
```
public double this[string component, int index]
{
    get
    {
        return 0; // Do some work here to return a value from the two indices 'component' and 'index'.
    }

    set
    {
        // Do the logic to assign the value passed in, 'value' contains the value being set.
        components.Find(component).AtIndex(index) = value;
    }
}
```
```