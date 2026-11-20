Here's another example that sets role to decimal 15:

```
int role = 0b00001111;
```

Binary literals can be used in expressions as well, such as this statement:

```
int role = 0b00001111 - 0b00001101;
```

The result of the expression is decimal 2 (the binary literal 0b00000010).

A digit separator is a character placed in large numbers to make them more readable. One of the most common usages is in money, where the number 10000000 is tougher to comprehend at a glance than $10,000,000.

In that figure of currency, a comma (,) is the digit separator. One appears every three digits for purpose of readability. The separator has no effect on the actual value.

The new digit separator in C++ is the single quote character (').

Here's a statement that uses it:

```
long long ouch = 19'241'666'248'628;
```

The variable ouch is the U.S. national debt in whole dollars at the moment this was written (around $19.24 trillion and counting). The separator character (') is ignored by the C++ compiler. If you displayed this variable, the output would be the following:

```
19241666248628;
```

At the time of this writing a vigorous campaign is underway to select a new president. One of the candidates may even be president by the time you read this. If that's the case, based on the ironclad promises all of them have made on the campaign trail, the above number should be much lower.

To check whether that happened, pause this hour for a moment and visit the National Debt Clock website at www.brillig.com/debt_clock to compare our 14-digit figure to the current one. We'll wait for you to get back.

[Dramatic pause]

Welcome back. Yes, that is a staggeringly large increase in a short amount of time.

# The constexpr Keyword

A constant expression function is a function whose value can be determined by the compiler, enabling that constant value to be substituted in place of the function.