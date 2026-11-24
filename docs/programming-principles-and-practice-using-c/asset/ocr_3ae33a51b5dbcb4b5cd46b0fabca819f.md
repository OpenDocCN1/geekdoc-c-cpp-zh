```
if (regex_search(line, matches, pattern)) {
    cout << "line " << lineno << ": " << line << "\n";
    for (int i = 0; i<matches.size(); ++i)
        cout << "\tmatches[" << i << "]: "
             << matches[i] << "\n";
} else
    cout << "didn't match\n";
}
```

# TRY THIS

Get the program to run and use it to try out some patterns, such as abc, x.*x, (.+), (\d|[A])*, and \w+ w+ (\r\n).

# 23.9 Matching with regular expressions

There are two basic uses of regular expressions:

+   Searching for a string that matches a regular expression in an (arbitrarily long) stream of data – regex_search() looks for its pattern as a substring in the stream

+   Matching a regular expression against a string (of known size) – regex_match() looks for a complete match of its pattern and the string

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