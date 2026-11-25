+   - Found the correct suffixes on lines 5 and 6
+   - Found the postal code "hidden" among the xxxx on line 7
+   - Found (unfortunately?) the postal code "hidden" in TX12345-123456

# ## 23.8 Regular expression syntax

We have seen a rather basic example of regular expression matching. Now is the time to consider regular expressions (in the form they are used in the regex library) a bit more systematically and completely.

_Regular expressions_ ("regexps" or "regexes") is basically a little language for expressing patterns of characters. It is a powerful (expressive) and terse language, and as such it can be quite cryptic. After decades of use, there are many subtle features and several dialects. Here, we will just describe a (large and useful) subset of what appears to be the currently most widely used dialect (the PERL one). Should you need more to express what you need to say or to understand the regular expressions of others, go look on the web. Tutorials (of wildly differing quality) and specifications abound.

The library also supports the ECMAScript, POSIX, awk, grep, and egrep notations and a host of search options. This can be extremely useful, especially if you need to match some pattern specified in another language. You can look up those options if you feel the need to go beyond the basic facilities described here. However, remember that "using the most features" is not an aim of good programming. Whenever you can, take pity on the poor maintenance programmer (maybe yourself in a couple of months) who has to read and understand your code; write code that is not unnecessarily clever and avoid obscure features whenever you can.

# ## 23.8.1 Characters and special characters

A regular expression specifies a pattern that can be used to match characters from a string. By default, a character in a pattern matches itself in a string. For example, the regular expression (pattern) "abc" will match the abc in "Is there an abc here?"

The real power of regular expressions comes from "special characters" and character combinations that have special meanings in a pattern:

| Characters with special meaning |
| --- |
| any single character (a "wildcard") |
| [ character class |
| { count |