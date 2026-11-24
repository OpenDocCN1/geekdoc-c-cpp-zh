```
Decode(In: character)
Out: function value—Features
```

```
IF isupper(character)
    Return UPPER
ELSE IF islower(character)
    Return LOWER
ELSE IF isdigit(character)
    Return DIGIT
ELSE
    SWITCH (character)
    '.':
    '?':
    '!': return EOS
    ',':
    ';':
    ':':
    '"':
    '\n': return EOW;
    Return IGNORE;
```

Notice that a Switch statement can be used in the last else-clause because characters can be used as case labels. If neither of the first two are matched, control flows into the third case, which has a return beside it that causes execution to jump to the end of the Switch statement. The same is true of the fourth through seventh case labels, which flow through into the last case label, which has a return beside it.

As you look at this algorithm, you realize that the end-of-sentence markers are also end-of-word markers! Yet, you also want to keep the counts separate. You decide to take care of this problem in module CalculateAndPrint by adding the number of sentences to the number of words.

```
CalculateAndPrint (In/out: table, In: counters)

Level 1
```