# 4. **Grouping and Capturing Characters**—(round parentheses) can be used to form a group. Groups can be back-referenced, meaning that if there is a match, the grouped values can be captured and accessed in various ways. For convenience, up to nine groups can be referenced within the regular expression by using the identifiers \\1 thru \\9. There is also a QRegExp member function cap(int nth), which returns the n<sup>th</sup> group (as a QString).

# 5. **Anchoring Characters**—Assertions that specify the boundaries of a matching effort.

* The caret (^), if it is the first character in the regex, indicates that the match starts at the beginning of the string.
* The dollar sign ($), when it is the last character in the regex, means that the effort to match must continue to the end of the string.
* In addition, there are word boundary (\\b) or non-word boundary (\\B) assertions that help to focus the attention of the regex.

| Pattern | Meaning |
|---|---|
| hello | Matches the literal string hello |
| c*at | Quantifier: zero or more occurrences of c, followed by at: at, cat, caat, etc. |
| c?at | Matches one occurrences of c, followed by at: at or cat only. |
| c.t | Matches c followed by any character, followed by t: cat, cot, c3t, c&t, etc. |
| c.*t | Matches c followed by zero or more characters, followed by t: ct, caaattt, caradf58fst, etc. |
| ca+t | + means one or more of the preceding "thing," so this matches cat, caat, caaaat, etc., but not ct. |
| c\\l.*t | Backslashes precede special characters to "escape them," so this matches only the string "c.*t". |
| c\\l.t | Matches only the string "c.t". |
| c[0-9a-c]+z | Matches between the c and the z one or more of the characters in the set [0-9a-c] matches strings like "c123abaz" and "caa211bac22z". |
| the (cat|dog) ate the (fish|mouse) | (Alternation) the cat ate the fish or the dog ate the mouse or the cat ate the mouse or the dog ate the fish, or the cat ate the mouse |
| \\w+ | A sequence of one or more alphanumerics (word characters); same as [a-zA-Z0-9]+ |
| \\W | A character that is not part of a word (punctuation, whitespace, etc.) |
| \\s{5} | Exactly five whitespace characters (tabs, spaces, or newlines) |