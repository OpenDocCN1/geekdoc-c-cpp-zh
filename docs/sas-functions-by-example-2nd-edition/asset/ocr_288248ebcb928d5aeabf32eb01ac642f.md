# Function: PROPCASE

Purpose: To capitalize the first letter of each word in a string.

Syntax: PROPCASE(character-value <,delimiters>)

character-value is any SAS character value.

Delimiters An optional list of word delimiters. The default delimiters are blanks, forward slash, hyphen, open parenthesis, period, and tab.

If a length has not been previously assigned, the length of the resulting variable will be the length of the argument.

# Examples

For these examples, CHAR = "ABCxyz".

| Function | Returns |
| :--- | :--- |
| PROPCASE (CHAR) | "ABCxyz" |
| PROPCASE ("a1&m?") | "A1&m?" |
| PROPCASE ("mr. george w. bush") | "Mr. George W. Bush" |
| PROPCASE ("l'oeuf") | "L'oeuf ("the egg" in French)" |
| PROPCASE ("l'oeuf"," ") | "L'Oeuf" |

Note: It seems useful to use both blanks and single quotes as delimiters since you would like names such as D'Allesandro to have an uppercase letter following the single quote.

# Program 1.5: Capitalizing the first letter of each word in a string

```
***Primary function: PROPCASE;

data proper;
   input Name $propcase(Name);
datalines;
ronald coydy
THomas eDISON
albert einstein
;
```