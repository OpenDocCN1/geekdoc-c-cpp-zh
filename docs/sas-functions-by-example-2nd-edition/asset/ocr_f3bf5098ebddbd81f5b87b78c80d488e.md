| Metacharacter | Description | Examples |
|---|---|---|
| . (period) | Matches exactly one character | r.n matches "ron", "run", and "ran" |
| \d | Matches a digit 0 to 9 | \d\d\d matches any three-digit number |
| \D | Matches a non-digit | \D\D matches "xx", "ab" and "%%" |
| ^ | Matches the beginning of the string | ^cat matches "cat" and "cats" but not "the cat" |
| $ | Matches the end of a string | cat$ matches "the cat" but not "cat in the hat" |
| [xyz] | Matches any one of the characters in the square brackets | ca[tr] matches "cat" and "car" |
| [a-e] | Matches one of the letters in the range a to e | [a-e]D+ matches "adam", "edam", and "car" |
| [a-eA-E] | Matches the letter a to e or A to E | [a-eA-E]+w matches "Adam", "edam", and "B13" |
| [^abcxyz] | Matches any characters except abcxyz | [^8]\d\d matches "123" and "999" but not "800" |
| x\|y | Matches x or y | c(a\|o)t matches "cat" and "cot" |
| \s | Matches a white space character, including a space or a tab, | \d+\s+\d+ matches one or more digits followed by one or more spaces, followed by one or more digits such as "123•••4" Note: •=space |
| \w | Matches any word character (upper- and lowercase letters, digits, and underscore) | \w\w\w matches any three word characters |
| \( | Matches the character ( | \(\d\d\d\) matches three digits in parentheses such as "(123)" |
| \) | Matches the character ) | |
| \\ | Matches the character \\ | a\\b matches a\\b |
| \. | Matches the character . | Mr\. matches Mr. |