```
while (getline(std::cin,s)) { //for each line read from cin
... }

while (getline(std::cin,s,':')) { //for each token separated by ':'
... }
}
```

Note that if you read token by token, the newline character is not a special character. In this case, the tokens might contain a newline character.

Note also that since C++11, getline() is overloaded for both lvalue and rvalue stream references, which allows using temporary string streams:

```
void process (const std::string& filecontents)
{
    // process first line of passed string:
    std::string firstline;
    std::getline(std::istringstream(filecontents), // OK since C++11
                 firstline);
    ...
}
```

See Section 15.10, page 802, for details about string streams.

# ## 13.2.11 Searching and Finding

The C++ standard library provides many abilities to search and find characters or substrings in a string:9

+   - By using **member functions**, you can search
+     - A single character, a character sequence (substring), or one of a certain set of characters
+     - Forward and backward
+     - Starting from any position at the beginning or inside the string
+   - By using the **regex library** (see Chapter 14), you can search for more complicated patterns of character sequences. See Section 13.2.14, page 687, for an example.
+   - By using **STL algorithms**, you can also search for single characters or specific character sequences (see Section 11.2.2, page 507). Note that these algorithms allow you to use your own comparison criterion (see Section 13.2.14, page 684, for an example).

9 Don't be confused because I write about searching "and" finding. They are almost synonymous. The functions use "find" in their names. However, unfortunately, they don't guarantee to find anything. In fact, they "search" for something or "try to find" something. So I use the term search for the behavior of these functions and find with respect to their names.