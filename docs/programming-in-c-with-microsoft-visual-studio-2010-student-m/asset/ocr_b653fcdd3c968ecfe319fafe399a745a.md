# Adding Constraints to Generic Types

| Constraint | Description |
|---|---|
| where T : struct | The type argument must be a value type |
| where T : class | The type argument must be a reference type |
| where T : new() | The type argument must have a public default constructor |
| where T : <base class name> | The type argument must be, or derive from, the specified base class |
| where T : <interface name> | The type argument must be, or implement, the specified interface |
| where T : U | The type argument that is supplied for T must be, or derive from, the argument that is supplied for U |

# Key Points

When you define a generic type, you may need to restrict the types that can be used for the type parameters to ensure that they match certain criteria or conform to specific requirements. For example, if you define the PrintableCollection class that was shown in the previous topic, you can specify that this class can only be used with types that know how to format and print themselves by implementing an interface called IPrintable that defines a method called Print.

In C#, you can use constraints to restrict the types that you can use with your generic classes and other types. To add a constraint, you use the where keyword after the class definition. The following code example shows how to specify that the type parameter for PrintableCollection type must implement the IPrintable interface.

```
class PrintableCollection<TItem> where TItem : IPrintable
{
    TItem [] data;
    ...
    public void PrintItems()
    {

```