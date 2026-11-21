```
public int Y
{
    get { return this.y; }
    set { this.y = rangeCheckedY(value); }
}

private static int rangeCheckedX(int x) { ... }
private static int rangeCheckedY(int y) { ... }
}
```

In this example, a private field directly implements each property, but this is only one way to implement a property. All that is required is that a get accessor returns a value of the specified type. Such a value can easily be calculated dynamically rather than being simply retrieved from stored data, in which case there would be no need for a physical field.

**Note** Although the examples in this chapter show how to define properties for a structure, they are equally applicable to classes; the syntax is the same.

# # Using Properties

When you use a property in an expression, you can use it in a read context (when you are reading its value) and in a write context (when you are modifying its value). The following example shows how to read values from the X and Y properties of a `ScreenPosition` structure:

```
ScreenPosition origin = new ScreenPosition(0, 0);
int xpos = origin.X; // calls origin.X.get
int ypos = origin.Y; // calls origin.Y.get
```

Notice that you access properties and fields by using the same syntax. When you use a property in a read context, the compiler automatically translates your field-like code into a call to the `get` accessor of that property. Similarly, if you use a property in a write context, the compiler automatically translates your field-like code into a call to the `set` accessor of that property:

```
origin.X = 40; // calls origin.X.set, with value set to 40
origin.Y = 100; // calls origin.Y.set, with value set to 100
```

The values being assigned are passed in to the `set` accessors by using the `value` variable, as described in the preceding section. The runtime does this automatically.

It's also possible to use a property in a read/write context. In this case, both the `get` accessor and the `set` accessor are used. For example, the compiler automatically translates statements such as the following into calls to the `get` and `set` accessors:

```
origin.X += 10;
```