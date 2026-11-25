multiple copies of the text from that file. For large files, it may be a good idea to replace the multimap with an unordered_multimap, but unless you measure, you'll never know.

See §21.6 for an introduction to the standard library associative containers (map, multimap, set, unordered_map, and unordered_multimap).

# 23.5 A problem

I/O streams and string help us read and write sequences of characters, help us store them, and help with basic manipulation. However, it is very common to do operations on text where we need to consider the context of a string or involve many similar strings. Consider a trivial example. Take an email message (a sequence of words) and see if it contains a U.S. state abbreviation and ZIP code (two letters followed by five digits):

```
for (string s; cin>>s; ) {
    if (s.size()==7)
    && isalpha(s[0]) && isalpha(s[1])
    && isdigit(s[2]) && isdigit(s[3]) && isdigit(s[4])
    && isdigit(s[5]) && isdigit(s[6]))
    cout << "found " << s << "\n";
.
```

Here, isalpha(x) is true if x is a letter and isdigit(x) is true if x is a digit (see §11.6). There are several problems with this simple (too simple) solution:

+   It's verbose (four lines, eight function calls).

+   We miss (intentionally?) every postal code not separated from its context by whitespace (such as "TX77845", "TX77845–1234, and ATX77845).

+   We miss (intentionally?) every postal code with a space between the letters and the digits (such as TX 77845).

+   We accept (intentionally?) every postal code with the letters in lower case (such as tx77845).

+   If we decide to look for a postal code in a different format (such as CB3 0FD), we have to completely rewrite the code.

There had to be a better way! Before revealing that way, let's just consider the problems we would encounter if we decided to stay with the "good old simple way" of writing more code to handle more cases.