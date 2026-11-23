(continued)

| METHOD | DESCRIPTION |
| :--- | :--- |
| setUTCSeconds(seconds) | Sets the UTC date's seconds. Setting the seconds to a number greater than 59 also increments the minutes. |
| getMilliseconds() | Returns the date's milliseconds. |
| getUTCMilliseconds() | Returns the UTC date's milliseconds. |
| setMilliseconds(milliseconds) | Sets the date's milliseconds. |
| setUTCMilliseconds(milliseconds) | Sets the UTC date's milliseconds. |
| getTimezoneOffset() | Returns the number of minutes that the local time zone is offset from UTC. For example, Eastern Standard Time returns 300. This value changes when an area goes into Daylight Saving Time. |

# # THE REGEXP TYPE

ECMAScript supports regular expressions through the RegExp type. Regular expressions are easy to create using syntax similar to Perl, as shown here:

```
var expression = /pattern/flags;
```

The pattern part of the expression can be any simple or complicated regular expression, including character classes, quantifiers, grouping, lookaheads, and backreferences. Each expression can have zero or more flags indicating how the expression should behave. Three supported flags represent matching modes, as follows:

+   * g — Indicates global mode, meaning the pattern will be applied to all of the string instead of stopping after the first match is found.
+   * i — Indicates case-insensitive mode, meaning the case of the pattern and the string are ignored when determining matches.
+   * m — Indicates multiline mode, meaning the pattern will continue looking for matches after reaching the end of one line of text.

A regular expression is created using a combination of a pattern and these flags to produce different results, as in this example:

```
/*
* Match all instances of "at" in a string.
*/
var pattern1 = /at/g;
/*
```