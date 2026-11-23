An implementation of the partial method can be done within any other part of the partial class, as shown in the following code snippet. With this method in place, the compiler creates code within MethodOne to invoke this APartialMethod declared here:

```
// Sample.cs
partial class SampleClass : OtherSampleClass
{
    public void APartialMethod()
    {
        // implementation of APartialMethod
    }
}
```

A partial method needs to be of type void. Otherwise the compiler cannot remove the invocation in case no implementation exists.

# EXTENSION METHODS

There are many ways to extend a class. Inheritance, which is covered in Chapter 4, is a great way to add functionality to your objects. Extension methods are another option that can also be used to add functionality to classes. This option is also possible when inheritance cannot be used (for example, the class is sealed).

> NOTE Extension methods can be used to extend interfaces. This way you can have common functionality for all the classes that implement this interface. Interfaces are explained in Chapter 4.

Extension methods are static methods that can look like part of a class without actually being in the source code for the class.

Let's say you want the string type to be extended with a method to count the number of words within a string. The method GetWordCount makes use of the String.Split method to split up a string in a string array, and counts the number of elements within the array using the Length property (code file ExtensionMethods/Program.cs):

```
ExtensionMethods/Program.cs:
public static class StringExtension
{
    public static int GetWordCount(this string s) => s.Split().Length;
}
```

The string is extended by using the this keyword with the first parameter. This keyword defines the type that is extended.

Even though the extension method is static, you use standard method syntax. Notice that you call GetWordCount using the fox variable and not using the type name:

```
string fox = "the quick brown fox jumped over the lazy dogs " +
             "9876543210 times";
int wordCount = fox.GetWordCount();
Console.WriteLine($"[wordCount]");
```

Behind the scenes, the compiler changes this to invoke the static method instead:

```
int wordCount = StringExtension.GetWordCount(fox);
```

Using the instance method syntax instead of calling a static method from your code directly results in a much nicer syntax. This syntax also has the advantage that the implementation of this method can be replaced by a different class without the need to change the code—just a new compiler run is needed.