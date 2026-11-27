where:

<regex replacement string> is a character string whose value is suitable for use as the $replacement argument of the [XQuery F&O] function fn:replace. Default is the zero-length string.

<regex transliteration occurrence> is either the keyword ALL, or an exact numeric value with scale 0, indicating which occurrence of a match is desired (default is ALL).

Here are some examples with no replacement string:

```
TRANSLATE_REGEX ('1' IN 'Bill did sit.' ) = 'Bill did st.'
TRANSLATE_REGEX ('1' IN 'Bill did sit.' OCCURRENCE ALL) = 'Bill did st.'
TRANSLATE_REGEX ('1' IN 'Bill did sit.' FROM 5) = 'Bill dd st.'
TRANSLATE_REGEX ('1' IN 'Bill did sit.' Occurrence 5) = 'Bill dd st.'
```

Here are a few examples with replacement strings:

```
TRANSLATE_REGEX ('1' IN 'Bill did sit.' WITH 'a') = 'Ball dad sat.'
TRANSLATE_REGEX ('1' IN 'Bill did sit.' WITH 'a' OCCURRENCE ALL) = 'Ball dad sat.'
TRANSLATE_REGEX ('1' IN 'Bill did sit.' WITH 'a' OCCURRENCE 2) = 'Bill dad sit.'
TRANSLATE_REGEX ('1' IN 'Bill did sit.' WITH 'a' FROM 5) = 'Bill dad sat.'
```

# OVERLAY

OVERLAY replaces a given substring of a string (specified by a given numeric starting position and a given length) with a replacement string. When the length specified for the substring is zero, nothing is removed from the original string, but the replacement string is inserted into the original string, starting at the specified starting position.

# UPPER

The UPPER value function converts a character string to all-uppercase characters, as in the examples shown in the following table.

| This Statement | Returns |
|---|---|
| UPPER ('e. e. cummings') | 'E. E. CUMMINGS' |
| UPPER ('Isaac Newton, Ph.D.') | 'ISAAC NEWTON, PH.D.' |

The UPPER function doesn't affect a string that's already in all-uppercase characters.