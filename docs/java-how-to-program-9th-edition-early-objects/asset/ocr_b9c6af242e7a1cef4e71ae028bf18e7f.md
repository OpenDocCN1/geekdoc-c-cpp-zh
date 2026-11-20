```
Enter a sentence and press Enter
This is a sentence with seven tokens
Number of elements: 7
The tokens are:
This
is
a
sentence
with
seven
tokens
```

Fig. 16.18 | StringTokenizer object used to tokenize strings. (Part 2 of 2.)

# 16.7 Regular Expressions, Class Pattern and Class Matcher

A regular expression is a String that describes a search pattern for matching characters in other Strings. Such expressions are useful for validating input and ensuring that data is in a particular format. For example, a ZIP code must consist of five digits, and a last name must contain only letters, spaces, apostrophes and hyphens. One application of regular expressions is to facilitate the construction of a compiler. Often, a large and complex regular expression is used to validate the syntax of a program. If the program code does not match the regular expression, the compiler knows that there’s a syntax error in the code.

Class String provides several methods for performing regular-expression operations, the simplest of which is the matching operation. String method matches receives a String that specifies the regular expression and matches the contents of the String object on which it’s called against the regular expression. The method returns a boolean indicating whether a match succeeded.

A regular expression consists of literal characters and special symbols. Figure 16.19 specifies some predefined character classes that can be used with regular expressions. A character class is an escape sequence that represents a group of characters. A digit is any numeric character. A word character is any letter (uppercase or lowercase), any digit or the underscore character. A white-space character is a space, a tab, a carriage return, a newline or a form feed. Each character class matches a single character in the string we’re attempting to match with the regular expression.

Regular expressions are not limited to these predefined character classes. The expressions employ various operators and other forms of notation to match complex patterns.

| Character | Matches | Character | Matches |
|---|---|---|---|
| \d | any digit | \D | any nondigit |
| \w | any word character | \W | any nonword character |
| \s | any white-space character | \S | any nonwhite-space character |

Fig. 16.19 | Predefined character classes.