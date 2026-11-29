Number of digits after "." , e.g., 2

```
pattern pos_format() const;
```

symbol, space, sign, none, or value

```
pattern neg_format() const;
```

symbol, space, sign, none, or value

```
static const bool intl = International;
```

Use three-letter international abbreviations

The facilities offered by money_punct are intended primarily for use by implementers of money_put and money_g et facets (§39.4.3.2, §39.4.3.3).

A \_byname version (§39.4, §39.4.1) of money_punct is provided:

```
template<class C, bool Intl = false>
```

```
class money_punct_byname : public money_punct<C, Intl> {
```

```
// ...
```

```
};
```

The decimal_point(), thousands_sep(), and grouping() members behave as in numpunct.

The curr_symbol(), positive_sign(), and negative_sign() members return the string to be used to represent the currency symbol (for example, $, ¥, INR, DKK), the plus sign, and the minus sign, respectively. If the International template argument is true, the intl member will also be true, and

"international" representations of the currency symbols will be used. Such an "international" representation is a four-character C-style string. For example: