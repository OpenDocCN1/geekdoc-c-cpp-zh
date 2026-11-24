+   - 23.1 Text
+   - 23.2 Strings
+   - 23.3 I/O streams
+   - 23.4 Maps
+   - 23.4.1 Implementation details
+   - 23.5 A problem
+   - 23.6 The idea of regular expressions
+   - 23.7 Searching with regular expressions
+   - 23.8 Regular expression syntax
+   - 23.8.1 Characters and special characters
+   - 23.8.2 Regular classes
+   - 23.8.3 Repetition
+   - 23.8.4 Grouping
+   - 23.8.5 Alternation
+   - 23.8.6 Character sets and ranges
+   - 23.8.7 Regular expression errors
+   - 23.9 Matching with regular expressions
+   - 23.10 References

# 23.1 Text

We manipulate text essentially all the time. Our books are full of text, much of what we see on our computer screens is text, and our source code is text. Our communication channels (of all sorts) overflow with words. Everything that is communicated between two humans could be represented as text, but let's not go overboard. Images and sound are usually best represented as images and sound (i.e., just bags of bits), but just about everything else is fair game for program text analysis and transformation.

We have been using iostreams and strings since Chapter 3, so here, we'll just briefly review those libraries. Maps (§23.4) are particularly useful for text processing, so we present an example of their use for email analysis. After this review, this chapter is concerned with searching for patterns in text using regular expressions (§23.3–10).

# 23.2 Strings

A string contains a sequence of characters and provides a few useful operations, such as adding a character to a string, giving the length of the string, and concatenating strings. Actually, the standard string provides quite a few operations, but most are useful only when you have to do fairly complicated text manipulation at a low level. Here, we just mention a few of the more useful. You can look up their details (and the full set of string operations) in a manual or expert-level textbook should you need them. They are found in <string> (note: not <string.h>):