
Next, a first example demonstrates how a regular expression can be defined and used to check whether a character sequence matches a specific pattern. We declare and initialize reg1 as a regular expression:

```
regex rg1("<.*>.*</.*>");
```

The type of the object representing the regular expression is std::regex. As with strings, this is a specialization of class std::basic_regex<> for the character type char. For the character type wchar_t, class std::wregex is provided.

reg1 is initialized by the following regular expression:

```
<.*>.*</.*>
```

This regular expression checks for "<someChars>someChars</someChars>" by using the syntax .*, where "." stands for "any character except newline" and "*" stands for "zero or more times". Thus, we try to match the format of a tagged XML or HTML value. The character sequence <tag>value</tag> matches this pattern, so

```
regex_match ("<tag>value</tag>", // data
                 rg1);              // regular expression
```

yields true.

We can even specify that the leading and the trailing tags have to be the same character sequence, which is what the next statements demonstrate:

```
regex rg2("<(.*)>.*</\\1>");
found = regex_match ("<tag>value</tag>", // data
                     rg2);             // regular expression
```

Again, regex_match() yields true.

Here, we use the concept of "grouping." We use "(.*)" to define a so-called capture group, to which we refer later on with the regular expression "\1". Note, however, that we specify the regular expression as an ordinary character sequence, so we have to specify the "character \\ followed by the character 1" as "\\1". Alternatively, we could use a raw string, which was introduced with C++11 (see Section 3.16, page 23):

```
R"((<.*>.*</\\1>)" // equivalent to: "<(.*)>.*</\\1>"
```

Such a raw string allows you to define a character sequence by writing exactly its contents as a raw character sequence. It starts with "R(" and ends with ")"". To be able to have ")" inside the raw string, you can use a delimiter. Thus, the complete syntax of raw strings is R"delim(...)delim", where delim is a character sequence of at most 16 basic characters except the backslash, whitespaces, and parentheses.

What we introduce here as special characters for regular expressions is part of the grammar they have. Note that the C++ standard library supports various grammars. The default grammar is a "modified ECMAScript grammar," which is introduced in detail in Section 14.8, page 738. But the next statements show how a different grammar can be used:

```
regex rg3("<(\\<|\\*)>.*</\\1>"); // regex_constants::grep ;
found = regex_match ("<tag>value</tag>", // data
                     rg3);             // regular expression
```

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

- regex_match() checks whether the whole character sequence matches a regular expression.
- regex_search() checks whether the character sequence partially matches a regular expression.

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

## 14.2 Dealing with Subexpressions

Consider the following example:

```
// regex/regex2.cpp:
#include <string>
#include <regex>
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    string data = "XML tag: <tag-name>the value</tag-name>.";
    cout << "data << "\n\n";

    smatch m; // for returned details of the match
    bool found = regex_search (data,
                               m,
                               regex("(<(.*)>(.*)</(\\1)>)"));

    // print match details:
    cout << "m.empty():  " << boolalpha << m.empty() << endl;
    cout << "m.size():   " << m.size() << endl;
    if (found) {
        cout << "m.str():    " << m.str() << endl;
        cout << "m.length(): " << m.length() << endl;
        cout << "m.position(): " << m.position() << endl;
        cout << "m.prefix().str(): " << m.prefix().str() << endl;
        cout << "m.suffix().str(): " << m.suffix().str() << endl;
        cout << endl;
    }

    // iterating over all matches (using the match index):
    for (int i=0; i<m.size(); ++i) {
        cout << "m[" << i << "] << " << m[i].str() << endl;
        cout << "m.str(" << i << ") << " << m.str(i) << endl;
        cout << "m.position(" << i << ") << " << m.position(i)
             << endl;
    }
    cout << endl;

    // iterating over all matches (using iterators):
    cout << "matches: " << endl;
    for (auto pos = m.begin(); pos != m.end(); ++pos) {
        cout << " " << *pos << " ";
        cout << "(length: " << pos->length() << ")" << endl;
    }
}
```

In this example, we can demonstrate the use of match_results objects, which can be passed to regex_match() and regex_search() to get details of matches. Class std::match_results<> is a template that has to get instantiated by the iterator type of the characters processed. The C++ standard library provides some predefined instantiations:

- smatch: for details of matches in strings
- cmatch: for details of matches in C-strings (const char*)
- wsmatch: for details of matches in wstrings
- wcmatch: for details of matches in wide C-strings (const wchar_t*)

Thus, if we call regex_match() or regex_search() for C++ strings, type smatch has to be used; for ordinary string literals, type cmatch has to be used.

What a match_results object yields is shown in detail by the example, where we search for the regular expression

```
<(.*?)>(.*?)</(\1)>
```

in the string data, initialized by the following character sequence:

> "XML tag: <tag-name>the value</tag-name>."

![](img/8a9501e41ef5a1a81950dd243b7e272b_750_0.png)

### Figure 14.1. Regex Match Interface

After the call, the match_results object m has a state, which is visible in Figure 14.1 and provides the following interface:

- In general, the match_results object contains:
  - A sub_match object m[0] for all the matched characters
  - A prefix(), a sub_match object that represents all characters before the first matched character
  - A suffix(), a sub_match object that represents all characters after the last matched character

- In addition, for any capture group, you have access to a corresponding sub_match object m[n]. Because the regex specified here defines three capture groups, one for the introducing tag, one for the value, and one for the ending tag, these are available in m[1], m[2], and m[3].

- size() yields the number of sub_match objects (including m[0]).

- All sub_match objects are derived from pair<> and have the position of the first character as member first and the position after the last character as member second. In addition, str() yields the characters as a string, length() yields the number of characters, operator << writes the characters to a stream, and an implicit type conversion to a string is defined.
