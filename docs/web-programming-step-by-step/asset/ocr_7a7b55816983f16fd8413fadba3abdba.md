| Expression | Result |
|---|---|
| 42 == "42" | TRUE |
| 42 == 42.0 | TRUE |
| 42 === "42" | FALSE |

# Table 5.17 Equality test expressions

| Operator | Description |
|---|---|
| == | equality test (ignoring types) |
| != | inequality test (ignoring types) |
| === | equality test (considering types) |
| !== | inequality test (considering types) |
| > | greater than |
| < | less than |
| >= | greater than or equal to |
| <= | less than or equal to |
| && | logical AND |
| || | logical OR |
| ! | logical NOT |

# Table 5.18 Logical operators

One major difference between PHP and other languages is that PHP can treat any value as a boolean. There are only two boolean literal values in PHP, TRUE and FALSE, but any other primitive value (i.e. a value of type int, float, string, array, etc.) can be used anyplace you'd expect to put a boolean value, such as in the test of an if statement or for loop. Values that are 0-like or empty are considered to be FALSE; these are known as falsey values. All other values evaluate to TRUE and are known as truthy values.

The following values are considered falsey. All other primitive values are considered truthy.

+   - 0 and 0.0
+   - "", "0", and NULL
+   - arrays with no elements
+   - variables whose values have not yet been set (undefined variables)

Table 5.19 gives several examples of truthy and falsey values. (Some arrays are shown, which we'll discuss shortly.) You can explicitly cast a value into its boolean equivalent by writing (boolean).