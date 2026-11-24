```
string line;
getline(source,line); // get a line from source
```

```
// do character replacement as needed:
for (int i = 0; i<line.size(); ++i)
    if (is_whitespace(line[i]))
        line[i] = ' '; // to space
    else if (!sensitive)
        line[i] = tolower(line[i]); // to lower case
buffer.str(line); // put string into stream
```

We read a line into buffer. Then we look at each character of that line to see if we need to change it. The `is_whitespace()` function is a member of `Punct_stream`, which we'll define later. The `tolower()` function is a standard library function doing the obvious, such as turning `A` into `a` (see §11.6).

Once we have a properly processed line, we need to get it into our `istringstream`. That's what `buffer.str(line)` does; it can be read as "Set the stringstream buffer's string to line."

Note that we "forgot" to test the state of `source` after reading from it using `getline()`. We don't need to because we will eventually reach the `!source.good()` test at the top of the loop.

As ever, we return a reference to the stream itself, `*this`, as the result of `>>`; see §17.10.

Testing for whitespace is easy: we just compare a character to each character of the string that holds our whitespace set:

```
bool Punct_stream::is_whitespace(char c)
{
    for (int i = 0; i<white.size(); ++i) if (c==white[i]) return true;
    return false;
}
```

Remember that we left the `istringstream` to deal with the usual whitespace characters (e.g., newline and space) in the usual way, so we don't need to do anything special about those.

This leaves one mysterious function:

```
Punct_stream::operator bool()
{
    return !(source.fail() || source.bad()) && source.good();
}
```