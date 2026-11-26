# 11.2.2 Choosing the multiplier

Let us now discuss how to choose a reasonable value for the multiplier a. We can start by discussing how to determine which values of a generate the maximum period T of the generator (for a fixed value of the modulo m).

This is only a first criteria. Some others are also of great importance and not considering them could lead to disastrous results. Let us immediately analyze a counterexample by choosing the values a = b = 1. This might seem a clever choice. Indeed, the recurrence relation becomes

$I_{n+1} = (I_n + 1) \pmod m$

with period T = m, i.e., the longest possible period. However, it is also immediately clear that the random number sequence it produces is rather disastrous. For example, starting from I0 = 29, we have

29, 30 ... m - 1, 0 ... 29 ... ,

which is clearly not a good random sequence. Remember, now and in the following, that formally the value 0 is a multiple of each number. It can be proven that the following theorem is valid, namely

Maximum period theorem (1961-1962). [Knuth (1969)] A linear congruence sequence has a period length m = T (the maximum allowed length) if and only if

+   - (1) b and m do not have any divisors in common 1;
+   - (2) \(\bar{a} \equiv a - 1\) is a multiple of p for every prime p dividing m;
+   - (3) if m is a multiple of 4, \(\bar{a}\) is a multiple of 4.

The value 4 plays a particular role in this theorem. We do not give here a proof of this theorem, but we rather refer the interested reader to [Knuth (1969)].

To verify the theorem, we need to write a code that, given the values of a, b and m, checks whether the hypotheses are satisfied. Here, we only discuss the fundamental points of this code. Namely, it is based on two functions: one computing directly the period and another verifying the hypotheses:

```
period = findPeriod(a, b, m, seed);
proof = maxPeriodTheorem(a, b, m);
```

The function findPeriod returns the period computed in a direct way (as we saw in Section 11.2 and as we did in the Lab Exercise 1).