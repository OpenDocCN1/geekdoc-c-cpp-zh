# "USD"

ptg10564057

# "DKK"

# "EUR"

The last (invisible) character is a terminating zero. The three-letter currency identifier is defined by the ISO-4217 standard. When International is false, a “local” currency symbol, such as $, £, and ¥, can be used.

A pattern returned by pos_format() or neg_format() is four parts defining the sequence in which the numeric value, the currency symbol, the sign symbol, and whitespace occur. Most common formats are trivially represented using this simple notion of a pattern. For example:

```
+$ 123.45
```

```
// { sign, symbol, space, value } where positive_sign() returns "+"
```

```
$+123.45 // { symbol, sign, value, none } where positive_sign() returns "+"
```

```
$123.45 // { symbol, sign, value, none } where positive_sign() returns ""
```

```
$123.45- // { symbol, value, sign, none }
```

```
-123.45 DKK
```

```
// { sign, value, space, symbol }
```

```
($123.45) // { sign, symbol, value, none } where negative_sign() returns "("
```

```
(123.45DKK) // { sign, value, symbol, none } where negative_sign() returns ")"
```

# Section 39.4.3.1