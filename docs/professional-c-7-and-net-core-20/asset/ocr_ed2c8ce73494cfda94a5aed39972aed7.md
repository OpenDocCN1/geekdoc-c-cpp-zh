The rest of this section develops a short example called RegularExpressionsPlayground that illustrates some of the features of regular expressions, and how to use the .NET regular expressions engine in C# by performing and displaying the results of some searches. The text you are going to use as your sample document is part of the introduction to the previous edition of this book (code file RegularExpressionsPlayground/Program.cs):

```
const string text =
    @"The .NET Framework 4 and .NET Core 1.0 provides complete coverage * +
    * of the language features, capabilities, and capabilities, giving you * +
    * everything you need for C#. Get expert instruction on the latest * +
    * changes to Visual Studio 2015, Windows Runtime, ADO.NET, ASP.NET, * +
    * Windows Store Apps, Windows Workflow Foundation, and more, with * +
    * clear explanations, non-nonsense pacing, and valuable expert insight. * +
    * This book targets developers who have a basic, working knowledge * +
    * reference providing a professional-level review of C# architecture * +
    * and its application in a number of arenas. You'll gain a solid * +
    * background in managed code and .NET constructs within the context of * +
    * the 2015 release, so you can get acclimated quickly and get back to work.";
```

> > NOTE This code nicely illustrates the utility of verbatim strings that are prefixed by the @ symbol. This prefix is extremely helpful with regular expressions.

This text is referred to as the input string. To get your bearings and get used to the regular expressions of .NET classes, you start with a basic plain-text search that does not feature any escape sequences or regular expression commands. Suppose that you want to find all occurrences of the string ion. This search string is referred to as the pattern. Using regular expressions and the input variable declared previously, you could write the following (code file RegularExpressionsPlayground/Program.cs):

```
public static void Find(text)
{
    const string pattern = "ion";
    MatchCollection matches = Regex.Matches(text, pattern,
        RegexOptions.IgnoreCase | RegexOptions.ExplicitCapture);
    WriteMatches(text, matches);
}
```

This code uses the static method Matches of the Regex class in the System.Text.RegularExpressions namespace. This method takes as parameters some input text, a pattern, and a set of optional flags taken from the RegexOptions enumeration. In this case, you have specified that all searching should be case-insensitive. The other flag, ExplicitCapture, modifies how the match is collected in a way that, for our purposes, makes the search a bit more efficient—you see why this is later in this chapter (although it does have the effect that we don't explore here). Matches returns a reference to a MatchCollection object. A watch is placed on the matches variable in the preceding code, which shows how the collection is represented by the class System.Text.RegularExpressions.Match. Therefore, you return a MatchCollection that contains all the matches, each represented by a Match object. In the preceding code, you simply iterate over the collection and use the Index property of the Match class, which returns the index in the input text where the match was found.

The result of the Find method lists six matches with this output:

| No. of matches: 6 |
| --- |
| Index: 7, String: ion, ofesional C# |
| Index: 172, String: ion, truction on t |
| Index: 300, String: ion, undation, and |
| Index: 334, String: ion, lations, no |
| Index: 481, String: ion, ofessional-le |
| Index: 535, String: ion, lication in a |