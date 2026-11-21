Here is the best way to ensure that your code always calls Close on a TextReader:

```
using (TextReader reader = new StreamReader(filename))
{
    string line;
    while ((line = reader.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
```

This using statement is precisely equivalent to the following transformation:

```
{
    TextReader reader = new StreamReader(filename);
    try
    {
        string line;
        while ((line = reader.ReadLine()) != null)
        {
            Console.WriteLine(line);
        }
    }
    finally
    {
        if (reader != null)
        {
            ((IDisposable)reader).Dispose();
        }
    }
}
```

The variable you declare in a using statement must be of a type that implements the IDisposable interface.

> Note The using statement introduces its own block for scoping purposes. This arrangement means that the variable you declare in a using statement automatically goes out of scope at the end of the embedded statement and you cannot accidentally attempt to access a disposed resource.

The IDisposable interface lives in the System namespace and contains just one method, named Dispose:

```
namespace System
{
    interface IDisposable
    {
        void Dispose();
    }
}
```