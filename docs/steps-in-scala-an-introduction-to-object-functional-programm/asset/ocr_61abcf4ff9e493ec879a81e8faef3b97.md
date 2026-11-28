# Table 2.7 Special characters that can appear in regular expressions

| Character | Meaning |
|---|---|
| x | The character x |
| \\ | The backslash character |
| \0n | The character with octal value 0n (0 ≤ n ≤ 7) |
| \0nn | The character with octal value 0nn (0 ≤ n ≤ 7) |
| \0mnn | The character with octal value 0mn (0 ≤ m ≤ 7, 0 ≤ n ≤ 7) |
| \xhh | The character with hexadecimal value 0xhh |
| \uhhhh | The character with hexadecimal value 0xhhhh |
| \n | The tab character (`\u000A`) |
| \r | The newline (line feed) character (`\u000D`) |
| \r | The carriage-return character (`\u000D`) |
| \f | The form-feed character (`\u000C`) |
| \a | The alert (bell) character (`\u0007`) |
| \e | The escape character (`\u001B`) |
| \cx | The control character corresponding to x |

recipe describes what has to be done:

+   (i) turn the string representation of a regular expression into a Pattern object;
+   (ii) create a Matcher object from the object created in the previous step that applies to a particular string;
+   (iii) apply the various methods of the Matcher object to the particular string.

These steps can be expressed in Scala as follows:

```
import java.util.regex.{Pattern, Matcher}
. . .
val p = Pattern.compile("regularExpression")
val m = p.matcher(String)
var foundMatch = m.find()
```

The most simple regular expression is a sequence of characters (for example, the string bar) that will match any substring that contains the characters of the pattern in this order. Thus, the pattern bar will match the “bar” in string Babar. If for any reason we cannot directly type a particular character or need to use a character that has a reserved meaning, then one should consult Table 2.7. This table explains how to enter almost any character.

# Character classes

Assume we want to check whether a string contains either the string bar or the string par. In other words, we want to check whether a string contains a substring that starts with either “b” or “p” and ends with “ar.” Thus, it