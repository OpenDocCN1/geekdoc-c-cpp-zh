Here, the optional second argument to the regex constructor regex_constants::grep specifies a grammar like the UNIX grep command, where, for example, you have to mask the grouping characters by additional backslashes (which have to be masked by backslashes in ordinary string literals). Section 14.9, page 739, discusses the differences of the various grammars supported.

All the previous examples used a separate object to specify the regular expression. This is not necessary; however, note that just passing a string or string literal as a regular expression is not enough. Although an implicit type conversion is declared, the resulting statement won't compile, because it is ambiguous. For example:

```
regex_match ("<*tagvalue</tag>",
             "<(.*)>.*<\\1>")
             // ERROR: ambiguous
regex_match ("string", regex("<*tagvalue</tag>"),
             "<(.*)>.*<\\1>")
             // ERROR: ambiguous
regex_match ("<*tagvalue</tag>",
             regex("<(.*)>.*<\\1>"))
             // OK
```

Finally, we come to the difference of regex_match() and regex_search():

+   • regex_match() checks whether the whole character sequence matches a regular expression.
+   • regex_search() checks whether the character sequence partially matches a regular expression.

There is no other difference. Thus,

```
regex_search (data, regex(pattern))
```

is always equivalent to

```
regex_match (data, regex("(.|\n)*?pattern*(.|\n)*"))
```

where "(.|\n)*" stands for any number of any character ("." stands for any character except the newline character and "|" stands for "or").

Now, you might say that these statements miss important information, at least for the function regex_search(): where a regular expression matches a given character sequence. For this and many more features, we have to introduce new versions of regex_match() and regex_search(), where a new parameter returns all necessary information about a match.

# 14.2 Dealing with Subexpressions

Consider the following example:

```
// regex/regex2.cpp:
#include <string>
#include <regex>
#include <iostream>
#include <iomanip>
using namespace std;
```