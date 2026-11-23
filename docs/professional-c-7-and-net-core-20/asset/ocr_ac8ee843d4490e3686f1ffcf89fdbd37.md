Let's define a string to run this expression on (code file RegularExpressionsPlayground/Program.cs):

```
string line = "Hey, I've just found this amazing URI at " +
    "http://what was it - oh yes https://www.wrox.com or * " +
    "*http://www.wrox.com:80*";
```

The code to match with this expression uses the Matches method similar to what was used before. The difference is that you iterate all group objects within the Match.Groups property and write the resulting index and value of every group to the console:

```
string pattern = @"\b(http?)://((\w+)([:\.]|([\d]{2,4}))?)\b*";
var r = new Regex(pattern);
MatchCollection mc = r.Matches(line);
foreach (Match m in mc)
{
    Console.WriteLine($@"Match: {m}*");
    foreach (Group g in m.Groups)
    {
        if (g.Success)
        {
            Console.WriteLine($@"group index: {g.Index}, value: {g.Value}*");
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
string pattern = @"\b(?<protocol>http?)://(?<address>([\w]+)([:\.]|([\d]{2,4}))?)\b*";
```

To get the groups from a regular expression, the Regex class defines the method GetGroupNames. In the code snippet, all the group names are used with every match to write group name and values using the Groups property and indexer:

```
Regex r = new Regex(pattern, RegexOptions.ExplicitCapture);
MatchCollection mc = r.Matches(line);
foreach (Match m in mc)
```