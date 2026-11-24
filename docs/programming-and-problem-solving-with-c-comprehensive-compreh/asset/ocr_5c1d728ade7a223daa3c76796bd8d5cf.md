INCREMENT COUNTERS: In the Rich Uncle program, you used a combination of If and Switch statements to determine to which category a character belonged. In the revised program, you will use a Switch statement with case labels of an enumerated type. The categories are uppercase, lowercase, digits, end-of-word, end-of-sentence, and ignore.

```
enum Features {UPPER, LOWER, DIGIT, EOW, EOS, IGNORE};
```

This module is where the endOfWord switch must be set. It should be set to false when it is declared, set to true when an end-of-word symbol is found, and reset to false when an alphanumeric character is found. For this process to work properly, endOfWord must be marked as a static variable. Recall that a static variable is a local variable that maintains its value from invocation to invocation.

# IncrementCounters (In/out: counters, character)
Level 1

```
Set (static) endOfWord to false
SWITCH (Decode(character))
UPPER: Increment counters uppercase
       Set endOfWord to false
LOWER: Increment lowercase
       Set endOfWord to false
DIGIT: Increment digit
       Set endOfWord to false
       IF NOT endOfWord
EOW:   Increment word
       Set endOfWord to true;
EOS:   Increment sentence
IGNORE: Increment ignore
```

DECODE: This module takes a character and returns the enumerated type for the category into which it falls. We can use part of the algorithm from the original version, adding the code for the end of a word and the end of a sentence.