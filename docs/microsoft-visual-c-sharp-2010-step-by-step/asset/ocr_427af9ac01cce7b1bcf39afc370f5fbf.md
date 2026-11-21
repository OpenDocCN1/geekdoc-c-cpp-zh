+   - If you want to continue to the next chapter
+   - Keep Visual Studio 2010 running, and turn to Chapter 17.
+   - If you want to exit Visual Studio 2010 now
+   - On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

# # Chapter 16 Quick Reference

| To | Do this |
|---|---|
| Create an indexer for a class or structure | Declare the type of the indexer, followed by the keyword `this` and then the indexer arguments in square brackets. The body of the indexer can contain a `get` and/or `set` accessor. For example:
```
struct RawInt
{
    ...
    public bool this [ int index ]
    {
        get { ... }
        set { ... }
    }
    ...
}
``` |
| Define an indexer in an interface | Define an indexer with the `get` and/or `set` keywords. For example:
```
interface IRawInt
{
    bool this [ int index ] { get; set; }
}
``` |
| Implement an interface indexer in a class or structure | In the class or structure that implements the interface, define the indexer and implement the accessors. For example:
```
struct RawInt : IRawInt
{
    ...
    public bool this [ int index ]
    {
        get { ... }
        set { ... }
    }
    ...
}
``` |
| Implement an indexer defined by an interface by using explicit interface implementation in a class or structure | In the class or structure that implements the interface, specify the interface, but do not specify the indexer accessibility. For example:
```
struct RawInt : IRawInt
{
    ...
    bool IRawInt.this [ int index ]
    {
        get { ... }
        set { ... }
    }
    ...
}
``` |