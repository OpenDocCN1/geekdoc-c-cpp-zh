If this argument is omitted, the default delimiters for ASCII environments (used on PC's and UNIX machines) are as follows:

```
blank . < ( + & ! $ * ) ; ^ / - , % |
```

For EBCDIC environments (used mainly on main-frame computers), the default delimiters are as follows:

```
blank . < ( + | & ! $ * ) ; - / , % |
```

modifiers are one or more character values that either define classes of modifiers (such as all punctuation) or modify the way in which the function operates (see the following list). If you supply your own list of delimiters, any delimiters defined by modifiers are added to your list. If you want to supply modifiers, you must also specify a list of delimiters.

The following modifiers, placed in single or double quotation marks, can be used with COUNTW:

+   - a include alphabetic characters (uppercase or lowercase).
+   - c include control characters.
+   - d include digits.
+   - h include horizontal tab.
+   - i ignore case.
+   - k treat all characters NOT in your list of delimiters or defined by modifiers as delimiters.
+   - l include lowercase characters.
+   - m affects the way that multiple delimiters are treated. Without this modifier, multiple delimiters are treated as a single delimiter and delimiters at the beginning or end of a string are ignored. Using the 'm' modifier causes multiple delimiters to separate words of zero length. In addition, delimiters at the beginning or end of a string also delimit words of zero length.
+   - o process the list of modifiers only once (even if their values change). This may make this function run faster.
+   - p include all punctuation.
+   - q ignore delimiters inside of quotes.
+   - s include space characters (blanks, tabs, horizontal and vertical line feeds).