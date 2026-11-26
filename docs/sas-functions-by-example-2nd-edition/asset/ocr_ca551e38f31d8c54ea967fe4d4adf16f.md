Listing of Data Set MATCH_IT

| String | Position |
|---|---|
| LINE 345 IS HERE | 6 |
| NONE HERE | 0 |
| ABC1234567 | 4 |

The last line of this output is a good illustration of what Jason Secosky (the SAS guru on regular expressions) calls "false positives." You are looking for three digits and not specifying what comes after the three digits. So, even though there are more digits following the string "123", the pattern still matches. If you did not want this string to be selected by the regular expression, you could add a word boundary (\b) at the end of the regular expression (/\d\d\d\b/). A word boundary is either a space or the beginning or end of a line. If you did this, the value of POSITION in the last observation would be 0.

# Function: CALL PRXSUBSTR

**Purpose:** Used with the PRXPARSE function to locate the starting position and length of a pattern within a string. The PRXSUBSTR CALL routine serves much the same purpose as the PRXMATCH function, plus it returns the length of the match as well as the starting position.

**Syntax:** CALL PRXSUBSTR(pattern-id, string, start <,length>)

+   - pattern-id is the return code from the PRXPARSE function.
+   - string is the string to be searched.
+   - start is the name of the variable that is assigned the starting position of the pattern.
+   - length is the name of a variable, if specified, that is assigned the length of the substring. If no substring is found, the value of length is zero.

**Note:** It is especially useful to use the SUBSTRN function (instead of the SUBSTR function) following the call to PRXSUBSTR, since using a zero length as an argument of the SUBSTRN function results in a character missing value instead of an error.