a has value 9.0, i.e., the decimal representation of the constant 9, which is here used without the decimal separator . Consider

```
double a;
a = 5 / 9;
```

the integer constant 5 is promoted to the rational number 5.0 as the second operand of / is the rational constant 9.. Thus, the ratio is correctly computed as 0.555556 and assigned to a. Instead

```
double a;
a = 5 / 9;
```

results in the value 0 for a as the ratio between the two integer constants 5 and 9 is the integer part of 0.555 556. Similarly,

```
int k;
k = 5 / 9;
```

assigns the value 0 to k. The integer constant 5 is promoted to the rational number 5.0, the ratio equals 0.555 556 but is assigned to an integer variable, truncating the value to 0.

What happens if we write (tf - offset) * 5 / 9 without the decimal separator in 5 and 9 in Listing 3.1? In this case the result is less obvious than it seems. The multiplication and division operators have the same priority. However, as the compiler evaluates the expression form left to right, i.e., in (tf - offset) * 5 the constant 5 is promoted to double, everything is divided by the constant 9, which is also first promoted to a double, the result is correct.

Summarizing, in this case the expressions

+   - `(tf - offset) * 5. / 9.`
+   - `(tf - offset) * 5. / 9`
+   - `(tf - offset) * 5 / 9.`
+   - `(tf - offset) * 5 / 9`

all give the same result. This does not exempt us from paying particular attention to the use of the decimal separator . in rational constants. By now it should be clear that rewriting the previous conversion as

```
5 / 9 * (tf - offset)
```

gives 0 as a result. Likewise, let us examine the code

```
int k = 3;
double a, b;
a = k * 4 / 5;
b = k / 4 * k;
```