
## New stream features

The main improvement to the Stream class in the core System library of .NET is that it had two methods added to it: ReadExactly and ReadAtLeast. These methods allow for greater flexibility while reading data from the stream into the byte array buffer.

ReadExactly method will read the exact number of bytes that the buffer contains. If there is insufficient data to fill the buffer, an exception will be thrown.

ReadAtLeast method will read at least as many bytes as specified in a specific parameter. It does not have to fill the entire buffer. It will throw an exception if there are fewer bytes to read than are specified in the parameter.

To demonstrate both of these methods in action, we will add NewStreamFeatures.cs file to our CoreLibraryImprovements project and populate it with the following content:

```
namespace CoreLibraryImprovements;

public static class NewStreamFeatures
{
    public static void DemoReadExactly()
    {
        using var fileStream = File.Open("output.json", FileMode.Open);

        var buffer = new byte[10];
        fileStream.ReadExactly(buffer);

        Console.WriteLine($"""
Bytes read with ReadExactly:
{BitConverter.ToString(buffer)}
""");
    }

    public static void DemoReadAtLeast()
    {
        using var fileStream = File.Open("output.json", FileMode.Open);

        var buffer = new byte[10];
        fileStream.ReadAtLeast(buffer, 10);

        Console.WriteLine($"""
Bytes read with ReadAtLeast:
{BitConverter.ToString(buffer)}
""");
    }
}
```

So, we have two methods in here: DemoReadExactly and DemoReadAtLeast. Both methods read data from the file that was created when we were testing some new JSON-related features. DemoReadExactly method demonstrates how to use ReadExactly method on the Stream class, which is accessible to any class that inherits from Stream, such as FileStream from our example. DemoReadAtLeast method demonstrates how to use ReadAtLeast. Here, we are setting both the buffer length and the minimum number of bytes to 10, which will make the behavior of this method identical to that of ReadExactly.

Now, we will add the following code to the Program.cs file to test these newly added methods:

```
Console.WriteLine("Demonstrating Stream improvements.");
NewStreamFeatures.DemoReadExactly();
NewStreamFeatures.DemoReadAtLeast();
```

And if we now run our program, we should expect to see an output similar to that shown in figure 3.3:

![](img/265a42bff2d6586a2228a1507e329219_88_0.png)

Figure 3.3: The data read by ReadExactly and ReadAtLeast methods

This concludes the overview of the new streaming features from .NET 7. Now, we will look at the improvements to the RegEx engine.

## RegEx improvements

RegEx is a technology that allows programmers to verify if some arbitrary text matches a specific pattern. It is very powerful because you can construct any pattern with a relatively low number of symbols. But because of its ability to work with virtually limitless patterns, rules, and combinations thereof, it is relatively computationally expensive to use RegEx.

.NET 7, however, has introduced a feature that substantially improves the performance of the RegEx engine. If you want your code path to only work with a specific RegEx expression, you can pre-compile it. So, the pattern comparison will be very quick to execute during the runtime. And this is what we will have a look at now.

We will add NewRegexFeatures.cs file to our CoreLibraryImprovements project. The content of this file will be as follows:

```
using System.Text.RegularExpressions;

namespace CoreLibraryImprovements;

public partial class NewRegexFeatures
{
    [RegexGenerator(@"^[a-z]+$", RegexOptions.IgnoreCase)]
    public static partial Regex LettersRegex();

    public static void DemoPrecompiledRegex(string input)
    {
        Console.WriteLine(
            $"'{input}' matches ^[a-z]+$ Regex: { LettersRegex().IsMatch(input)}");
        Console.WriteLine(
            $"The number of matches: {LettersRegex().Count(input)}");

        var matchEnumerator = LettersRegex().EnumerateMatches(input);

        while (matchEnumerator.MoveNext())
        Console.WriteLine($"Match of {matchEnumerator.Current.Length } found at index {matchEnumerator.Current.Index}.");
    }
}
```

Here, we first define a method that returns a RegEx object. The RegexGenerator attribute above indicates that this object comes with a pre-compiled pattern. To make this work, it needs to have static and partial access modifiers. In our case, the pattern determines whether a specific text consists entirely of letters. No other characters are allowed.

Then, we have the DemoPrecompiledRegex method that uses the pre-compiled RegEx pattern. It takes an input text and compares it against the pattern. Then, it creates outputs in the console as a result of this comparison.

This method also showcases another RegEx improvement that is new to .NET 7—the EnumerateMatches method. This method allows you to go through all parts of the input text that match the pattern.

Another useful feature about this new pre-compiled RegEx that is worth mentioning is that the Roslyn analyzer will automatically highlight the places in the code where the existing RegEx logic can be replaced with this. This will allow you to refactor and optimize your old code with just a few clicks if you are using Roslyn-compatible IDE like Visual Studio.

Now, we will test this method. We will do so by adding the following lines of code into the Program.cs file of the project:

```
Console.WriteLine("Demonstrating RegEx improvements.");
var lettersOnlyText = "letters";
var mixedText = "fweF340";
NewRegexFeatures.DemoPrecompiledRegex(lettersOnlyText);
NewRegexFeatures.DemoPrecompiledRegex(mixedText);
```

Here, we are running the comparison against two strings. One of them contains only letters, as expected by our RegEx pattern, while the other contains numbers too. Figure 3.4 demonstrates the kind of results you are expected to see if you execute this code:

![](img/265a42bff2d6586a2228a1507e329219_90_0.png)

Figure 3.4: Demonstration of pre-compiled RegEx

This concludes our demonstration of RegEx improvements. Now, we will have a look at the new cryptography-related features.

## Cryptography improvements

.NET always had many ways to work with SSL/TLS encryption certificates. Previously, working with the certificate name attributes was not always easy. The primary way of doing so was to pass a string where different attributes were encoded. But it was not the most convenient thing to work with if any of the names had some special characters in them. Plus, because you were dealing with raw strings, it was easy to make a typo somewhere.

.NET 7 fixed this problem by adding the X500DistinguishedNameBuilder class. This class comes with methods that allow you to add the naming attributes that are commonly used in encryption certificates. This way, each name will be short enough to minimize the chance of accidental misspelling. And, as it is treated as a separate unit, using special characters inside of it will not affect the integrity of the entire attribute structure.

To demonstrate the X500DistinguishedNameBuilder class, we will add the CryptographyEnhancements.cs file to our project and will populate it with the following content:

```
using System.Security.Cryptography.X509Certificates;

namespace CoreLibraryImprovements;

public static class CryptographyEnhancements
{
    public static void DemoCertificateNameBuilder()
    {
        var builder = new X500DistinguishedNameBuilder();
        builder.AddCommonName("CertificateSubject");
        builder.AddOrganizationalUnitName("TestUnit");
        builder.AddOrganizationName("Scientific Programmer Ltd.");

        Console.WriteLine($"The certificate name is: {
            builder.Build().Decode(X500DistinguishedNameFlags.None)}");
    }
}
```

Here, we are adding some arbitrary names to the builder; building the name structure, and then decoding it to see what it consists of. We will now add the following code to the Program.cs class, which will allow us to run this method:

```
Console.WriteLine("Demonstrating cryptography improvements.");
CryptographyEnhancements.DemoCertificateNameBuilder();
```
