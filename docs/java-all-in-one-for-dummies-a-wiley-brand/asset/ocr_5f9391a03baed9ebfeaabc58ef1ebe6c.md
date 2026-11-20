# # Using escapes

In regular expressions, certain characters have special meaning. What if you want to search for one of those special characters? In that case, you *escape* the character by preceding it with a backslash. Here’s an example:

```
```
Enter regex: \(\d{3})\d{3}-\d{4}
Enter string: (559) 555-1234
Match.
Enter string: 559 555-1234
Does not match.
```
```

Here \ ( represents a left parenthesis, and \ ) represents a right parenthesis. Without the backslashes, the regular expression treats the parenthesis as a grouping element.

Here are a few additional points to ponder about escapes:

+   - Strictly speaking, you need to use the backslash escape only for characters that have special meanings in regular expressions. I recommend, however, that you escape any punctuation character or symbol, just to be sure.
+   - You can’t escape alphabetic characters (letters) because a backslash followed by certain alphabetic characters represents a character, a class, or some other regex element.
+   - To escape a backslash, code two slashes in a row. The regex \d\\\d\\\d, for example, accepts strings made up of two digits followed by a backslash and two more digits, such as 23\\88 and 95\\55.

# # Using parentheses to group characters

You can use parentheses to create groups of characters to apply other regex elements to, as in this example:

```
```
Enter regex: (bla)+
Enter string: bla
Match.
Enter string: blabla
Match.
Enter string: blablabla
Match.
Enter string: bla bla bla
Does not match.
```
```

Here the parentheses treat bla as a group, so the + quantifier applies to the entire sequence. Thus, this pattern looks for one or more occurrences of the sequence bla.