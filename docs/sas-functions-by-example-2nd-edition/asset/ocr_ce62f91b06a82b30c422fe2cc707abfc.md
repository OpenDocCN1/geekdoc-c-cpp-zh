char-value is any SAS character value.

n is the nth "word" in the string. If n is greater than the number of words, the SCAN function returns a missing value. If n is negative, the character value is scanned from right to left. A value of zero is invalid.

delimiters is an optional argument. If it is omitted, the default delimiters for ASCII environments (used on PCs and UNIX machines) are as follows:

```
blank . < ( + & ! $ * ) ; ^ - / , % |
```

For EBCDIC environments (used mainly on main-frame computers), the default delimiters are as follows:

```
blank . < ( + | & ! $ * ) ; ¬ - / , % | ¢
```

If you specify any delimiters, only those delimiters will be active. Delimiters before the first word have no effect. Two or more contiguous delimiters are treated as one.

modifiers (added in SAS 9.2) is an optional list of predefined characters that either add character classes (such as all digits) to the list of delimiters or reverse the way that delimiters are interpreted (see specifically, the k modifier). If you want to specify modifiers, you must also supply a list of delimiters. With the exception of the k and i modifiers, the character classes specified by the modifiers are interpreted as delimiters in addition to the ones you supplied in the list of delimiters.

You can also use the m modifier to change the way that successive delimiters and delimiters at the beginning or end of the string are interpreted. Without the m modifier, multiple successive delimiters are treated as a single delimiter, and delimiters at the beginning or end of the string are ignored. Using the m modifier treats successive delimiters as separating strings of zero length. For more details on the m and other modifiers, see Product Documentation in the Knowledge Base, available at http://support.sas.com/documentation.

Note that modifiers were added in SAS 9.2.