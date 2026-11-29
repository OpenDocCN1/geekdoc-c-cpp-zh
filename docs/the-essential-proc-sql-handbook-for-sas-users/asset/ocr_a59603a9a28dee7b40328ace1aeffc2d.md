| ISBN | title | prod Code |
| --- | --- | --- |
| 1-7890-1209-0 | The Art of Computer Programming | 500120 |
| 1-7890-1378-x | New User's Guide to Computers | 500127 |
| 1-7890-5634-9 | Start a Business Using a Computer | 500238 |
| 1-7890-2829-9 | Computer: Beginners Guide | 500500 |
| 1-7890-3473-6 | Introduction to Computer_Science | 500890 |

**Tip:** Indexes may be used when the LIKE and NOT LIKE operators are included in a WHERE clause, improving performance. Information on indexes and their usage is included in Chapter 6, “Creating and Managing Tables and Views.”

The next example shows the same SELECT statement but with a single % wildcard symbol before the word “Computer.” Notice that the resulting report includes only the one title in the stock table that has the word “Computer” as the last word. Furthermore, the title ending in “Computers” is also excluded because it has a single letter after the word “Computer”.

```
```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT   isbn, title, prodcode
FROM     bluesky.stock
WHERE    title like '%Computer';
```
```

| ISBN | title | prod Code |
| --- | --- | --- |
| 1-7890-5634-9 | Start a Business Using a Computer | 500238 |

**Tip:** There is a difference between %Computer’ and ‘%computer.’ The quoted string is case-sensitive, and a match is made only if the exact case and characters, including blanks, are matched.

In order to limit the unknown characters to just one letter, the underscore ( _ ) wildcard symbol is used instead. The next example shows the use of the underscore wildcard symbol to find all delivery codes that are exactly 3 characters in length and start with “EX”.