![](bbox=[0.78, 0.12, 0.93, 0.26])

# 31

# Pattern Matching

# **In a Nutsell**

+   • A pattern is a syntactic element that allows for conditional execution of code.

+   • A pattern has four parts:
+       - An input value.

+   - A rule or condition that determines whether the pattern is a "match" or not.

+   - A section of code that is executed when the pattern is a match.

+   - An output value or result that is produced from the pattern.

+   • C# supports three patterns:
+       - The constant pattern, which matches when the input equals a specific constant.

+   - The type pattern, which matches when the input is of a specific type.

+   - The var pattern, which always matches.

+   • C# allows you to use patterns in two places: switch statements and with the `is` keyword.

C# 7 introduced a concept called *pattern matching*, it is a concept that has been floating around in other languages (primarily functional programming languages like F#) for a while, and C# has it now as well.

This chapter outlines what patterns are at a conceptual level, identifies the patterns that are available in C#, and illustrates where patterns can be used in C#: switch statements and with the `is` keyword.

# Contrasted with Regular Expressions

Before diving into patterns, I want to disambiguate the C# language feature of patterns and pattern matching with another useful tool called *regular expressions*, which are also sometimes referred to as patterns or pattern matching. A C# pattern is not the same thing as a regular expression. The two are conceptually related, and C# is capable of doing regular expression searches, but the two are different.

While regular expressions are not on topic for this book (it's a whole other mini-language) a brief overview is probably in order. It's a useful (if not complicated) tool for performing text searches. They are defined by a special syntax or language where you specify a pattern to look for (like a valid email address, a phone number, a credit card, etc.) which can then be applied to strings to detect those patterns in it. They're a powerful tool, and if you end up doing a lot of text searching, it will be worth your time to learn it.