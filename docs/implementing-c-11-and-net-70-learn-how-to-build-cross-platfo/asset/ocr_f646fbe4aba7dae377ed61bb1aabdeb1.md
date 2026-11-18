We will start by applying multi-line string interpolation. We will use a multi-step LINQ expression as the code we will insert into the string. And to showcase the benefits of this feature, we will apply it twice. On the first occasion, we will use the old-style single-line string interpolation. And then, we will apply the new-style multi-line string interpolation.

We will create a **StringOperations** folder inside our project folder and add an **InterpolatedStrings.cs** file to it. The content of the file will be as follows:

```
namespace NewFeatures.StringOperations;

public class InterpolatedStrings
{
    private List<(string, int)> names = new List<(string, int)>
    {
        ("John", 25),
        ("Mike", 34),
        ("Laurence", 42)
    };

    public string OldStyleInterpolation => $"The age of Laurence is: {names.Where(n => n.Item1 == "Laurence").Select(n => n.Item2).FirstOrDefault()}.";

    public string NewStyleInterpolation => $"The age of Laurence is: {
        names
        .Where(n => n.Item1 == "Laurence")
        .Select(n => n.Item2)
        .FirstOrDefault()
    }.";
}
```

So, we have two string properties: OldStyleInterpolation and NewStyleInterpolation. Both of these are read-only properties that return identical values. The only difference between them is how the code is formatted.

By looking at this code, you can immediately see what makes multi-line string interpolation so useful. When we have a look at the OldStyleInterpolation property, a long LINQ expression has been placed on a single line, which makes it difficult to read. In fact, the expression is so long that it does not fit the width of the page.