In C#, a string is immutable. That is, a string's value is not actually modified when you assign a new value to it. For example, when you write name = "Amy"; followed by name = "Donald";, the first literal string of characters "Amy" still exists in computer memory, but the name variable no longer refers to the string's memory address. The situation is different than with numbers; when you assign a new value to a numeric variable, the value at the named memory address actually changes.

![](bbox=[0.3, 0.06, 0.75, 0.27])

# Figure 2-14 Output of CompareTwoNames program

You can use the Length property of a string to determine its length. For example, suppose you declare a string as follows:

```
string word = "water";
```

The value of word.Length is 5.

The Substring() method can be used to extract a portion of a string from a starting point for a specific length. For example, Figure 2-15 shows a string that contains the word “water”. The first character in a string is at position 0, and the last character is at position Length - 1. Therefore, after you declare word = "water", each of the statements in the figure is true.

```
string word = "water";

Position: 0 1 2 3 4
w a t e r

Start position          Length to extract

word.Substring(0, 1) is "w"
word.Substring(0, 2) is "wa"
word.Substring(1, 2) is "at"
word.Substring(2, word.Length - 1) is "ter"
word.Substring(0, word.Length - 1) is "water"
```

# Figure 2-15 Using the Substring() method

Another useful string method is the StartsWith() method. In the example that defines word as “water”; the expression word.StartsWith("wa") is true.