An extension method enables you to extend an existing type (a class or a structure) with additional static methods. These static methods become immediately available to your code in any statements that reference data of the type being extended.

You define an extension method in a static class and specify the type that the method applies to as the first parameter to the method, along with the this keyword. Here's an example showing how you can implement the Negate extension method for the int type:

```
static class Util
{
    public static int Negate(this int i)
    {
        return -i;
    }
}
```

The syntax looks a little odd, but it is the this keyword prefixing the parameter to Negate that identifies it as an extension method, and the fact that the parameter that this prefixes is an int means that you are extending the int type.

To use the extension method, bring the Util class into scope. (If necessary, add a using statement specifying the namespace to which the Util class belongs.) Then you can simply use "." notation to reference the method, like this:

```
int x = 591;
Console.WriteLine("x.Negate() {0}", x.Negate());
```

Notice that you do not need to reference the Util class anywhere in the statement that calls the Negate method. The C# compiler automatically detects all extension methods for a given type from all the static classes that are in scope. You can also invoke the Utils.Negate method passing an int as the parameter, using the regular syntax you have seen before, although this use obviates the purpose of defining the method as an extension method:

```
int x = 591;
Console.WriteLine("x.Negate() {0}", Util.Negate(x));
```

In the following exercise, you will add an extension method to the int type. This extension method enables you to convert the value an int variable contains from base 10 to a representation of that value in a different number base.

# Create an extension method

+   1. In Visual Studio 2010, open the ExtensionMethod project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 12\ExtensionMethod folder in your Documents folder.