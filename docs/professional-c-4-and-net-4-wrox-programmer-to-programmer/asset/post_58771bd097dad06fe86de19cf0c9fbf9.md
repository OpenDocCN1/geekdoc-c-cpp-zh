
## The FormattableVector Example

Now that you know how format strings are constructed, in this section you extend the Vector example from Chapter 7 so that you can format vectors in a variety of ways. You can download the code for this example from www.wrox.com; the filename is FormattableVector.cs. With your new knowledge of the principles involved now in hand, you will discover that the actual coding is quite simple. All you need to do is implement IFormattable and supply an implementation of the ToString() overload defined by that interface.

The format specifiers you are going to support are:

- N — Should be interpreted as a request to supply a quantity known as the Norm of the Vector. This is just the sum of squares of its components, which for mathematics buffs happens to be equal to the square of the length of the Vector, and is usually displayed between double vertical bars, like this: ||34.5||.

- VE — Should be interpreted as a request to display each component in scientific format, just as the specifier E applied to a double indicates (2.38E+01, 4.5E+02, 1.0E+00).

- IJK — Should be interpreted as a request to display the vector in the form 231 + 450j + 1k.

- Anything else should simply return the default representation of the Vector (23, 450, 1.0).

To keep things simple, you are not going to implement any option to display the vector in combined IJK and scientific format. However, you will make sure to test the specifier in a case-insensitive way, so that you allow ijk instead of IJK. Note that it is entirely up to you which strings you use to indicate the format specifiers.

To achieve this, you first modify the declaration of Vector so it implements IFormattable:

```
struct Vector: IFormattable
{
    public double x, y, z;

    // Beginning part of Vector
}
```

Now you add your implementation of the two-parameter ToString() overload:

```
public string ToString(string format, IFormatProvider formatProvider)
{
    if (format == null)
    {
        return ToString();
    }

    string formatUpper = format.ToUpper();

    switch (formatUpper)
    {
        case "":
        case "V":
        case "VE":
            return String.Format("{0:E}, {1:E}, {2:E}", x, y, z);

        case "N":
            return "|| " + Norm().ToString() + " ||";

        case "IJK":
            StringBuilder sb = new StringBuilder(x.ToString() + " i", 30);
            sb.AppendFormat(" + {0}j ", y);
            sb.AppendFormat(" + {0}k ", z);
            return sb.ToString();

        default:
            return ToString();
    }
}
```

That is all you have to do! Notice how you take the precaution of checking whether format is null before you call any methods against this parameter — you want this method to be as robust as reasonably possible. The format specifiers for all the primitive types are case-insensitive, so that is the behavior that other developers are going to expect from your class, too. For the format specifier VE, you need each component to be formatted in scientific notation, so you just use String.Format() again to achieve this. The fields x, y, and z are all doubles. For the case of the IJK format specifier, there are quite a few substrings to be added to the string, so you use a StringBuilder object to improve performance.

For completeness, you also reproduce the no-parameter ToString() overload developed earlier:

```
public override string ToString()
{
    return "(" + x + ", " + y + ", " + z + ")";
}
```

Finally, you need to add a Norm() method that computes the square (norm) of the vector because you didn't actually supply this method when you developed the Vector struct:

```
public double Norm()
{
    return x*x + y*y + z*z;
}
```

Now you can try your formatable vector with some suitable test code:

```
static void Main()
{
    Vector v1 = new Vector(1, 32, 5);
    Vector v2 = new Vector(845.4, 54.3, -7.8);
    Console.WriteLine("FormattableVector");
    Console.WriteLine("In IJK format,");
    Console.WriteLine("v1 is {0:IJK}", v1);
    Console.WriteLine("v2 is {0:IJK}", v2);
    Console.WriteLine("In default format,");
    Console.WriteLine("v1 is {0}", v1);
    Console.WriteLine("v2 is {0}", v2);
    Console.WriteLine("In VE format");
    Console.WriteLine("v1 is {0:VE}", v1);
    Console.WriteLine("v2 is {0:VE}", v2);
    Console.WriteLine("Norms are:");
    Console.WriteLine("v1 is {0,20:N}", v1);
    Console.WriteLine("v2 is {0,20:N}", v2);
}
```

The result of running this sample is:

```
FormattableVector
In IJK format,
v1 is    1  i + 32 j + 5 k
v2 is    845.4 i + 54.3 j + -7.8 k
In default format,
v1 is    ( 1, 32, 5 )
v2 is    ( 845.4, 54.3, -7.8 )
In VE format
v1 is [ 1.00000E+000, 3.20000E+001, 5.00000E+000 ]
v2 is [ 8.45400E+002, 5.43000E+001, -7.80000E+000 ]
Norms are:
v1 is    || 10.50 ||
v2 is    || 717110.49 ||
```

This shows that your custom specifiers are being picked up correctly.

## REGULAR EXPRESSIONS

Regular expressions are part of those small technology areas that are incredibly useful in a wide range of programs, yet rarely used among developers. You can think of regular expressions as a mini-programming language with one specific purpose: to locate substrings within a large string expression. It is not a new technology; it originated in the UNIX environment and is commonly used with the Perl programming language. Microsoft ported it onto Windows, where up until now it has been used mostly with scripting languages. Today, regular expressions are supported by a number of .NET classes in the namespace System.Text.RegularExpressions. You can also find a use of regular expressions in various parts of the .NET Framework. For instance, you will find that they are used within the ASP.NET Validation server controls.

If you are not familiar with the regular expressions language, this section introduces both regular expressions and their related .NET classes. If you are already familiar with regular expressions, you will probably want to just skim through this section to pick out the references to the .NET base classes. You might like to know that the .NET regular expression engine is designed to be mostly compatible with Perl 5 regular expressions, although it has a few extra features.

### Introduction to Regular Expressions

The regular expressions language is designed specifically for string processing. It contains two features:

- A set of escape codes for identifying specific types of characters. You will be familiar with the use of the * character to represent any substring in DOS expressions. (For example, the DOS command Dir Re* lists the files with names beginning with Re.) Regular expressions use many sequences like this to represent items such as any one character, a word break, one optional character, and so on.

- A system for grouping parts of substrings and intermediate results during a search operation.

With regular expressions, you can perform quite sophisticated and high-level operations on strings. For example, you can:

- Identify (and perhaps either flag or remove) all repeated words in a string (for example, “The computer books books” to “The computer books”)

- Convert all words to title case (for example, “this is a Title” to “This Is A Title”)

- Convert all words longer than three characters to title case (for example, “this is a Title” to “This is a Title”)

- Ensure that sentences are properly capitalized

- Separate the various elements of a URI (for example, given http://www.wrox.com, extract the protocol, computer name, file name, and so on)

Of course, all these tasks can be performed in C# using the various methods on System.String and System.Text.StringBuilder. However, in some cases, this would require writing a fair amount of C# code. If you use regular expressions, this code can normally be compressed to just a couple of lines. Essentially, you instantiate a System.Text.RegularExpressions.Regex object (or, even simpler, invoke a static Regex() method), pass it the string to be processed, and pass in a regular expression (a string containing the instructions in the regular expressions language), and you’re done.

A regular expression string looks at first sight rather like a regular string, but is interspersed with escape sequences and other characters that have a special meaning. For example, the sequence \b indicates the beginning or end of a word (a word boundary), so if you wanted to indicate you were looking for the characters \t at the beginning of a word, you would search for the regular expression \b\t (that is, the sequence word boundary-\b). If you wanted to search for all occurrences of \t at the end of a word, you would write \t\b (the sequence \t-word boundary). However, regular expressions are much more sophisticated than that (and include, for example, facilities to store portions of text that are found in a search operation). This section merely scratches the surface of the power of regular expressions.

> For more on regular expressions, please review the book Beginning Regular Expressions, Wiley Publishing, 2005 (ISBN 978-0-7645-7489-4).
