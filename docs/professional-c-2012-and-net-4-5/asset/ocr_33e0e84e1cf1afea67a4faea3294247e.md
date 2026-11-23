| TAG | DESCRIPTION |
| --- | --- |
| <para> | Gives structure to text |
| <param> | Marks up a method parameter. (Syntax is verified by the compiler.) |
| <paramref> | Indicates that a word is a method parameter. (Syntax is verified by the compiler.) |
| <permission> | Documents access to a member. (Syntax is verified by the compiler.) |
| <remarks> | Adds a description for a member |
| <returns> | Documents the return value for a method |
| <see> | Provides cross-reference to another parameter. (Syntax is verified by the compiler.) |
| <seealso> | Provides a “see also” section in a description. (Syntax is verified by the compiler.) |
| <summary> | Provides a short summary of a type or member |
| <typeparam> | Used in the comment of a generic type to describe a type parameter |
| <typeparamref> | The name of the type parameter |
| <value> | Describes a property |

To see how this works, add some XML comments to the MathLibrary.cs file from the previous “More on Compiling C# Files” section. You will add a <summary> element for the class and for its Add() method, and a <returns> element and two <param> elements for the Add() method:

```
// MathLib.cs
namespace Wrox
{
    /// <summary>
    /// Wrox.Math class.
    /// </summary>
    /// <summary>
    /// Provides a method to add two integers.
    /// </summary>
    public class MathLib
    {
        /// <summary>
        /// /// The Add method allows us to add two integers.
        /// </summary>
        /// <returns>Result of the addition (int)</returns>
        /// <param name="x">First number to add</param>
        /// <param name="y">Second number to add</param>
        public int Add(int x, int y)
        {
            return x + y;
        }
    }
}
```

The C# compiler can extract the XML elements from the special comments and use them to generate an XML file. To get the compiler to generate the XML documentation for an assembly, you specify the /doc option when compiling, together with the name of the file you want to be created:

```
csc /t:library /doc:MathLibrary.xml MathLibrary.cs
```

The compiler will throw an error if the XML comments do not result in a well-formed XML document.

The preceding will generate an XML file named Math.xml, which looks like this:

```
<?xml version="1.0" ?>
<doc>
    <assembly>
        <name>MathLibrary</name>
    </assembly>
    <members>
        <member name="T:Wrox.MathLibrary">
            <summary>
```