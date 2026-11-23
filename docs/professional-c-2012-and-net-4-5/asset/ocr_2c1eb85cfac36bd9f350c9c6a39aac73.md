somehow tell the application that between the a and the ion there can be any number of characters as long as none of them are whitespace. In fact, the correct pattern looks like this:

```
const string pattern = "^\\ba(ion\\b)*$";
```

Eventually you will get used to seeing weird sequences of characters like this when working with regular expressions. It actually works quite logically. The escape sequence \\ indicates any character that is not a whitespace character. The * is called a quantifier. It means that the preceding character can be repeated any number of times, including zero times. The sequence \\b means any number of characters as long as they are not whitespace characters. The preceding pattern, therefore, may match any single word that begins with a and ends with ion.

The following table lists some of the main special characters or escape sequences that you can use. It is not comprehensive, but a fuller list is available in the MSDN documentation.

| SYMBOL | DESCRIPTION | EXAMPLE | MATCHES |
|---|---|---|---|
| ^ | Beginning of input text | ^B | B, but only if first character in text |
| $ | End of input text | X$ | X, but only if last character in text |
| . | Any single character except the newline character (\\n) | i.ation | isation, ization |
| * | Preceding character may be repeated zero or more times | ra*t | rt, rat, raat, raaat, and so on |
| + | Preceding character may be repeated one or more times | ra+t | rat, raat, raaat and so on, but not rt |
| ? | Preceding character may be repeated zero or one time | ra?t | rt and rat only |
| \\s | Any whitespace character | \\sa | [space]a, \\ta, \\na (\\t and \\n have the same meanings as in C#) |
| \\S | Any character that isn't whitespace | \\SF | af, rf, cf, but not \\tf |
| \\b | Word boundary | ion\\b | Any word ending in ion |
| \\B | Any position that isn't a word boundary | \\BX\\B | Any X in the middle of a word |

If you want to search for one of the meta-characters, you can do so by escaping the corresponding character with a backslash. For example, . (a single period) means any single character other than the newline character, whereas \\. means a dot.

You can request a match that contains alternative characters by enclosing them in square brackets. For example, [1c] matches one character that can be either 1 or c. If you want to search for any occurrence of the words map or man, you would use the sequence ma[n|p]. Within the square brackets, you can also indicate a range, for example, [a–z], to indicate any single lowercase letter, [A–E] to indicate any uppercase letter between A and E (including the letters A and E themselves), or [0–9] to represent a single digit. If you wanted to search for an integer (that is, a sequence that contains only the characters 0 through 9), you could write [0–9]+.

> NOTE The use of the + character specifies there must be at least one such digit, but there may be more than one — so this would match 9, 83, 854, and so on.