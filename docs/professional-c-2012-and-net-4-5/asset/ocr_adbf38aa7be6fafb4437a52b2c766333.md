# Displaying Results

In this section, you code the RegularExpressionsPlayground example to get a feel for how regular expressions work.

The core of the example is a method called WriteMatches(), which writes out all the matches from a MatchCollection in a more detailed format. For each match, it displays the index of where the match was found in the input string, the string of the match, and a slightly longer string, which consists of the match plus up to 10 surrounding characters from the input text — up to five characters before the match and up to five afterword. (It is fewer than five characters if the match occurred within five characters of the beginning or end of the input text.) In other words, a match on the word matching that occurs near the end of the input text quoted earlier would display and matching of d (five characters before and after the match), but a match on the final word cats would display g of data. (Only one character after the match), because there’s nothing you get to the end of the string. This longer string enables you to see more clearly where the regular expression locates the match.

```
static void WriteMatches(string text, MatchCollection matches)
{
    Console.WriteLine("Original text was: \"\n" + text + "\"\n");
    Console.WriteLine("No. of matches: " + matches.Count);
    foreach (Match nextMatch in matches)
    {
        int index = nextMatch.Index;
        string result = nextMatch.ToString();
        int charBefore = (index < 5) ? index : 5;
        int fromEnd = text.Length - index - result.Length;
        int charAfter = (fromEnd < 5) ? fromEnd : 5;
        charsToDisplay = charBefore + charAfter + result.Length;
        Console.WriteLine("{0}:\n{1}\\{2}{3}{4}", index,
            text.Substring(index - charBefore, charBefore),
            result,
            text.Substring(index + result.Length, charAfter));
    }
}
```

The bulk of the processing in this method is devoted to the logic of figuring out how many characters in the longer substring it can display without overrunning the beginning or end of the input text. Note that you use another property on the Match object, Value, which contains the string identified for the match. Other than that, RegularExpressionsPlayground simply contains a number of methods with names such as Find1, Find2, and so on, which perform some of the searches based on the examples in this section. For example, find2 looks for any string that contains a at the beginning of a word:

```
static void Find2()
{
    string text = @"This comprehensive compendium provides a broad and thorough
Investigation of all aspects of programming with ASP.NET. Entirely revised and
updated for the 3.5 Release of .NET, this book will give you the information
you need to master ASP.NET and build a dynamic, successful, enterprise Web
application.";
    string pattern = @"\b\w*";
    MatchCollection matches = Regex.Matches(text, pattern,
        RegexOptions.IgnoreCase);
    WriteMatches(text, matches);
}
```