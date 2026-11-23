
## Displaying Results

In this section, you code the RegularExpressionsPlayground example to get a feel for how regular expressions work.

The core of the example is a method called WriteMatches, which writes out all the matches from a MatchCollection in a more detailed format. For each match, it displays the index of where the match was found in the input string, the string of the match, and a slightly longer string, which consists of the match plus up to 10 surrounding characters from the input text—up to five characters before the match and up to five afterward. (It is fewer than five characters if the match occurred within five characters of the beginning or end of the input text.) In other words, a match on word applications that occurs near the end of the input text quoted earlier when starting with the RegularExpressionsPlayground example would display was application. (five characters before and after the match), but a match on the final word somewhere on the last line would display just application (five characters before the match), because that is where you get to the end of string. This longer string enables you to see more clearly where the regular expression locates the match (code file RegularExpressionsPlayground/Program.cs):

```
public static void WriteMatches(string text, MatchCollection matches)
{
    Console.WriteLine($"Original text was: {@"\n{text}\n"}");
    Console.WriteLine($"{matches.Count} of matches:");
    foreach (Match match in matches)
    {
        int index = match.Index;
        string result = match.ToString();
        int charsBefore = (index < 5 ? index : 5);
        int charsToDisplay = result.Length + charsBefore + 5;
        int charAfter = (text.Length - index - result.Length < 5 ? text.Length - index - result.Length : 5);
        Console.WriteLine($"Index: {index}, \tString: {result}, \t{text.Substring(index - charsBefore, charsToDisplay)}");
    }
}
```

The bulk of the processing in this method is devoted to the logic of figuring out how many characters in the longer substring it can display without overrunning the beginning or end of the input text. Note that you use another property on the Match object, Value, which contains the string identified for the match. Other than that, RegularExpressionsPlayground simply contains a number of methods with names such as Find1, Find2, and so on, which perform some of the searches based on the examples in this section. For example, Find2 looks for any string that contains a at the beginning of a word and ure at the end:

```
public static void Find2(string text)
{
    string pattern = @"\ba\w*ure\b";
    MatchCollection matches = Regex.Matches(text, pattern,
        RegexOptions.IgnoreCase);
    WriteMatches(text, matches);
}
```

Along with this is a simple Main method that you can edit to select one of the Find<n> methods:

```
public static void Main()
{
    Find1();
    Console.ReadLine();
}
```

The code also needs to make use of the RegularExpressions namespace:

```
using System;
using System.Text.RegularExpressions;
```

Running the example with the Find2 method shown previously gives this result:

```
No. of matches: 1
Index: 506, String: architecture, f C# architecture and
```

## Matches, Groups, and Captures

One nice feature of regular expressions is that you can group characters. It works the same way as compound statements in C#. In C#, you can group any number of statements by putting them in braces, and the result is treated as one compound statement. In regular expression patterns, you can group any characters (including meta-characters and escape sequences), and the result is treated as a single character. The only difference is that you use parentheses instead of braces. The resulting sequence is known as a group.

For example, the pattern (an)+ locates any occurrences of the sequence an. The + quantifier applies only to the previous character, but because you have grouped the characters together, it now applies to repeats of an treated as a unit. This means that if you apply (an)+ to the input text, bananas came to Europe late in the annals of history, the anan from bananas is identified; however, if you write an., the program selects the ann from annals, as well as two separate sequences of an from bananas. The expression (an)+ identifies occurrences of an, anan, ananan, and so on, whereas the expression an+ identifies occurrences of an, ann, annn, and so on.

> NOTE You might be wondering why with the preceding example (an)+ selects anan from the word “banana” but doesn’t identify either of the two occurrences of an from the same word. The rule is that matches must not overlap. If a couple of possibilities would overlap, then by default the longest possible sequence is matched.

Groups are even more powerful than that. By default, when you form part of the pattern into a group, you are also asking the regular expression engine to remember any matches against just that group, as well as any matches against the entire pattern. In other words, you are treating group as a pattern to be matched and returned in its own right. This can be extremely useful if you want to break up strings into component parts.

For example, URIs have the format protocol://<address>:<port>, where the port is optional. An example of this is http://www.wrox.com:80. Suppose you want to extract the protocol, the address, and the port from a URI in which there may or may not be whitespace (but no punctuation) immediately following the URI. You could do so using this expression:

```
\b(https?)://([\w.]+)([\a-z]+)([\d]{2,5})?\b
```

Here is how this expression works: First, the leading and trailing \b sequences ensure that you consider only portions of text that are entire words. Within that, the first group, (https?) identifies either the http or https protocol. ? after the s character specifies that this character might come 0 or 1 times, thus http and https are allowed. The parentheses cause the protocol to be stored as a group.

The second group is a simple one with ://. This just specifies the characters :// in that order.

The third group ([\w]+) is more interesting. This group contains a parenthetical expression of either the . character (dot) or any alphanumeric character specified by \w. These characters can be repeated any time, and thus matches www.wrox.com.

The fourth group ([:\a-z]+) is a longer expression that contains an inner group. The first parenthetical expression within this group allows either whitespace characters specified by \a or the colon. The inner group specifies a digit with \d. The expression (2,5) specifies that the preceding character (the digit) is allowed at least two times and not more than five times. The complete expression with the digits allowed 0 or 1 time specified by ? that follows the inner group. Having this group optional is very important because the port number is not always specified in a URI; in fact, it is usually absent.

Let's define a string to run this expression on (code file RegularExpressionsPlayground/Program.cs):

```
string line = "Hey, I've just found this amazing URI at " +
    "http://what was it - oh yes https://www.wrox.com or * " +
    "*http://www.wrox.com:80*";
```

The code to match with this expression uses the Matches method similar to what was used before. The difference is that you iterate all group objects within the Match.Groups property and write the resulting index and value of every group to the console:

```
string pattern = @"\b(https?)://((\w+)([:\.]|([\d]{2,4}))?)\b";
var r = new Regex(pattern);
MatchCollection mc = r.Matches(line);
foreach (Match m in mc)
{
    Console.WriteLine($@"Match: {m}");
    foreach (Group g in m.Groups)
    {
        if (g.Success)
        {
            Console.WriteLine($@"group index: {g.Index}, value: {g.Value}");
        }
    }
    Console.WriteLine();
}
```

Running the program, these groups and values are found:

```
Match https://www.wrox.com
group index 70, value: https://www.wrox.com
group index 70, value: https
group index 76, value: //
group index 78, value: www.wrox.com
group index 90, value:
Match http://www.wrox.com:80
group index 94, value: http://www.wrox.com:80
group index 94, value: http
group index 98, value: //
group index 101, value: www.wrox.com
group index 113, value: :80
group index 114, value: 80
```

With this, the URI of the text is matched, and the different parts of the URI are nicely grouped. However, grouping offers more features. Some groups, such as the separation between the protocol and the address, can be ignored, and groups can also be named.

Change the regular expression to name every group and to ignore some. Specifying ?<name> at the beginning of a group names a group. For example, the regular expression groups for protocol, address, and port are named accordingly. You ignore groups using ?: ; at the group's beginning. Don't be confused by ?: // within the group. You are searching for /; and the group is ignored by placing ? in front of this:

```
string pattern = @"\b(?<protocol>https?)://(?<address>([\w]+)([:\.]|([\d]{2,4}))?)\b";
```

To get the groups from a regular expression, the Regex class defines the method GetGroupNames. In the code snippet, all the group names are used with every match to write group name and values using the Groups property and indexer:

```
Regex r = new Regex(pattern, RegexOptions.ExplicitCapture);
MatchCollection mc = r.Matches(line);
foreach (Match m in mc)
```
