```
cout << "name: " << *p << endl;
}
}
```

The program has the following output:

```
match: <first>Nico</first>
match: Nico
match: <last>Josuttis</last>
match: Josuttis
```

```
name: nico
name: jim
name: helmut
name: paul
name: tim
name: john paul
name: rita
```

Here, a regex token iterator for strings (prefix s) is initialized by the character sequence data, the regular expression reg, and a list of two indexes (0 and 2):

```
sregex_token_iterator pos(data.begin(), data.end(), // sequence
                            reg, // token separator
                            {0,2}); // 0: full match, 2: second substring
```

The list of indexes we are interested in defines that we are interested in all matches and the second substring of each match.

The usual application of such a regex token iterator demonstrates the next iteration. Here, we have a list of names:

```
string names = "nico, jim, helmut, paul, tim, john paul, rita";
```

Now a regular expression defines what separates these names. Here, it is a comma or a semicolon or a period with optional whitespaces (spaces, tabs, and newlines) around:

```
regex sep("[ \t\n]*[,.;][ \t\n]*"); // separated by ; , or . and spaces
```

Alternatively, you could use the following regular expression (see Section 14.8, page 738):

```
regex sep("[[:space:]]*[,.;][[:space:]]*"); // separated by ; , or . and spaces
```

Because we are interested only in the values between these token separators, the program processes each name in this list (with spaces removed).

Note that the interface of regex_token_iterator allows you to specify the tokens of interest in various ways:

+   - You can pass a single integral value.
+   - You can pass an initializer list of integral values (see Section 3.1.3, page 15).
+   - You can pass a vector of integral values.
+   - You can pass an array of integral values.