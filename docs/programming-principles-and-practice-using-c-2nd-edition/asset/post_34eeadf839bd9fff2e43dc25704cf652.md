
Furthermore, to put that string literal into a regex, we must escape the backslashes:

```cpp
regex s {"\"[[:alnum:]]+\""};
```

Using a raw string literal is simpler:

```cpp
regex s2 (R"("[[:alnum:]]+")");
```

Prefer raw string literals for patterns containing backslashes or double quotes. That turns out to be most patterns in many applications.

Using regular expressions leads to a lot of notational conventions. Anyway, here is a list of the standard character classes:

| Character classes | |
| --- | --- |
| alnum | any alphanumeric character |
| alpha | any alphabetic character |
| blank | any whitespace character that is not a line separator |
| cntrl | any control character |
| d | any decimal digit |
| digit | any decimal digit |
| graph | any graphical character |
| lower | any lowercase character |
| print | any printable character |
| punct | any punctuation character |
| s | any whitespace character |
| space | any whitespace character |
| upper | any uppercase character |
| w | any word character (alphanumeric characters plus the underscore) |
| xdigit | any hexadecimal digit character |

An implementation of regex may provide more character classes, but if you decide to use a named class not listed here, be sure to check if it is portable enough for your intended use.

## 23.8.7 Regular expression errors

What happens if we specify an illegal regular expression? Consider:

```cpp
regex pat1 {"([^h])"}; // missing alternative
regex pat2 {"(c-a|)"}; // not a range
```

When we assign a pattern to a regex, the pattern is checked, and if the regular expression matcher can't use it for matching because it's illegal or too complicated, a bad_expression exception is thrown.

Here is a little program that's useful for getting a feel for regular expression matching:

```cpp
#include <regex>
#include <iostream>
#include <string>
#include <cstring>
#include <sstream>
using namespace std;

// accept a pattern and a set of lines from input
// check the pattern and search for lines with that pattern

int main()
{
    regex pattern;

    string pat;
    cout << "enter pattern: ";
    getline(cin, pat); // read pattern

    try {
        pattern = pat; // this checks pat
        cout << "pattern: " << pat << '\n';
    }
    catch (bad_expression) {
        cout << pat << " is not a valid regular expression\n";
        exit(1);
    }

    cout << "now enter lines:\n";
    int lineno = 0;

    for (string line; getline(cin,line); ) {
        ++lineno;
        smatch matches;
        if (regex_search(line, matches, pattern)) {
            cout << "line " << lineno << ": " << line << "\n";
            for (int i = 0; i < matches.size(); ++i)
                cout << "\tmatches[" << i << "]: "
                     << matches[i] << "\n";
        } else
            cout << "didn't match\n";
    }
}
```

## TRY THIS

Get the program to run and use it to try out some patterns, such as `abc`, `x.*x`, `(.*)\([^\[\]*]*)`, and `\w+ +\w+ (\r?\))`.

## 23.9 Matching with regular expressions

There are two basic uses of regular expressions:

- Searching for a string that matches a regular expression in an (arbitrarily long) stream of data – regex_search() looks for its pattern as a substring in the stream.
- Matching a regular expression against a string (of known size) – regex_match() looks for a complete match of its pattern and the string.

The search for ZIP codes in §23.6 was an example of searching. Here, we will examine an example of matching. Consider extracting data from a table like this:

| KLASSE | ANTAL DRENGE | ANTAL PIGER | ELEVER IALT |
|---|---|---|---|
| 0A | 12 | 11 | 23 |
| 1A | 7 | 8 | 15 |
| 1B | 4 | 11 | 15 |
| 2A | 10 | 13 | 23 |
| 3A | 10 | 12 | 22 |
| 4A | 7 | 7 | 14 |
| 4B | 10 | 5 | 15 |
| 5A | 19 | 8 | 27 |
| 6A | 10 | 9 | 19 |
| 6B | 9 | 10 | 19 |
| 7A | 7 | 19 | 26 |
| 7G | 3 | 5 | 8 |
| 7I | 7 | 3 | 10 |
| 8A | 10 | 16 | 26 |
| 9A | 12 | 15 | 27 |
| 0MO | 3 | 2 | 5 |
| 0P1 | 1 | 1 | 2 |
| 0P2 | 0 | 5 | 5 |
| 10B | 4 | 4 | 8 |
| 10CE | 0 | 1 | 1 |
| 1MO | 8 | 5 | 13 |
| 2CE | 8 | 5 | 13 |
| 3DCE | 3 | 3 | 6 |
| 4MO | 4 | 1 | 5 |
| 6CE | 3 | 4 | 7 |
| 8CE | 4 | 4 | 8 |
| 9CE | 4 | 9 | 13 |
| REST | 5 | 6 | 11 |
| Alle klasser | 184 | 202 | 386 |

This table (of the number of students in Bjarne Stroustrup's old primary school in 2007) was extracted from a context (a web page) where it looks nice and is fairly typical of the kind of data we need to analyze:

- It has numeric data fields.
- It has character fields with strings meaningful only to people who understand the context of the table. (Here, that point is emphasized by the use of Danish.)
- The character strings include spaces.
- The "fields" of this data are separated by a "separation indicator," which in this case is a tab character.

We chose this table to be “fairly typical” and “not too difficult,” but note one subtlety we must face: we can’t actually see the difference between spaces and tab characters; we have to leave that problem to our code.

We will illustrate the use of regular expressions to

- Verify that this table is properly laid out (i.e., every row has the right number of fields)
- Verify that the numbers add up (the last line claims to be the sum of the columns above)

If we can do that, we can do just about anything! For example, we could make a new table where the rows with the same initial digit (indicating the year: first grades start with 1) are merged or see if the number of students is increasing or decreasing over the years in question (see exercises 10–11).

To analyze the table, we need two patterns: one for the header line and one for the rest of the lines:

```cpp
regex header (R"([\w ]+( [\w ]+)$)");
regex row (R"([\w ]+( ( \d+)( \d+)( \d+)$)");
```

Please remember that we praised the regular expression syntax for terseness and utility; we didn’t praise it for ease of comprehension by novices. In fact, regular expressions have a well-earned reputation for being a “write-only language.” Just let us start with the header. Since it does not contain any numeric data, we could just have thrown away that first line, but – to get some practice – let us parse it. It consists of four “word fields” (“alphanumeric fields”) separated by tabs. These fields can contain spaces, so we cannot simply use plain \w to specify its characters. Instead, we use [\w ], that is, a word character (letter, digit, or underscore) or a space. One or more of those is written [\w ]+. We want the first of those at the start of a line, so we get ^[\w ]+. The “hat” (^) means “start of line.” Each of the rest of the fields can be expressed as a tab followed by some words: ( [\w ]+). Now we take an arbitrary number of those followed by an end of line: ( [\w ]+)*$. The dollar sign ($) means “end of line.”

Note how we can’t see that the tab characters are really tabs, but in this case they expand in the typesetting to reveal themselves.

Now for the more interesting part of the exercise: the pattern for the lines from which we want to extract the numeric data. The first field is as before: ^[\w ]+. It is followed by exactly three numeric fields, each preceded by a tab. ( \d+), so that we get

```
^[\w ]+( \d+)( \d+)( \d+)$
```

which, after putting it into a raw string literal, is

```
R"([\w ]+( \d+)( \d+)( \d+)$)"
```

Now all we have to do is to use those patterns. First we will just validate the table layout:

```cpp
int main()
{
    ifstream in("table.txt"); // input file
    if (!in) error("no input file\n");

    string line; // input buffer
    int lineno = 0;

    regex header (R"([\w ]+( [\w ]+)$)"); // header line
    regex row (R"([\w ]+( ( \d+)( \d+)( \d+)$)"); // data line

    if (getline(in,line)) { // check header line
        smatch matches;
        if (regex_match(line, matches, header))
            error("no header");
    }
    while (getline(in,line)) { // check data line
        ++lineno;
        smatch matches;
        if (regex_match(line, matches, row))
            error("bad line", to_string(lineno));
    }
}
```

For brevity, we left out the #includes. We are checking all the characters on each line, so we use regex_match() rather than regex_search(). The difference between those two is exactly that regex_match() must match every character of its input to succeed, whereas regex_search() looks at the input trying to find a substring that matches. Mistakenly typing regex_match() when you meant regex_search() (or vice versa) can be a most frustrating bug to find. However, both of those functions use their "matches" argument identically.

We can now proceed to verify the data in that table. We keep a sum of the number of pupils in the boys ("drenge") and girls ("piger") columns. For each row, we check that last field ("ELEVER IALT") really is the sum of the first two
