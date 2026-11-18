The “and” operator combines two Boolean values to give the result true if and only if the two values are both true. Boolean expressions are often written out in truth tables – here is the truth table for the “and” operator.

| First | Second | First and Second |
|---|---|---|
| false | false | false |
| false | true | false |
| true | false | false |
| true | true | true |

The “or” operator combines two Boolean values to give the result true if and only if either (or indeed both) of the two values is true:

| First | Second | First or Second |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | true |

The “not” operator takes just one Boolean value and inverts it. It gives the result true if the original value is false and vice versa:

| Original | not Original |
|---|---|
| false | true |
| true | false |

These three operators have the following symbols in Java:

| and | && |
| or | || |
| not | ! |

The symbol used in the “or” is the “pipe” symbol, which you may not have met before. This is normally found on the UK keyboard to the left of the z key or else just above the TAB. It may well be on your keyboard as two vertical lines with a gap between them.

The symbol for “not” is the exclamation mark. For reasons that are not especially clear in computing circles it is normally pronounced “bang”.

The two operators that take two values (“and” and “or”) are used in much the same way as the similar mathematical operators for the numeric data types.

The “not” operator is simply added before the identifier of the variable:

```
boolean conditionOne = true;
boolean conditionTwo = false;
```