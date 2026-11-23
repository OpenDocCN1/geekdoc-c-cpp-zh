```
public void Foo() => Console.WriteLine("Foo");

private bool disposedValue = false;

protected virtual void Dispose(bool disposing)
{
    if (!disposedValue)
    {
        if (disposing)
        {
            Console.WriteLine("*release resource*");
        }

        disposedValue = true;
    }
}

public void Dispose() => Dispose(true);
}
```

Now think about how a typical using statement block for accessing this Resource object would look:

```
using (var r = new Resource())
{
    r.Foo();
}
```

With the Use method, accessing and disposing of the resource can be done in a single statement (code file UsingStatic/Program.cs):

```
new Resource().Use(r => r.Foo());
```

# USING STATIC

Many practical extensions can be implemented with extension methods, such as you've seen with the Use extension method or the many extension methods for LINQ that are covered in Chapter 12. You'll also see many extension methods offered by .NET in many in the following chapters of the book.

Not all practical extensions have a type that can be extended. For some scenarios simple static methods can be advantageous. For easier invocation of these methods, the using static declaration can be used to get rid of the class name.

For example, instead of writing

```
Console.WriteLine("Hello World!");
```

you can write

```
WriteLine("Hello World!");
```

if System.Console is opened:

```
using static System.Console;
```

After using this declaration, you can use all static members of the class Console—such as WriteLine, Write, ReadLine, Read, Beep, and others—without writing the Console class. You just need to make sure to not get into conflicts when opening static members of other classes, or using methods of a base class when static methods were meant.

Let's get into a practical example. High-order functions take functions as parameters, return a function, or do both. When working with functions, it can be useful to combine two functions to one.