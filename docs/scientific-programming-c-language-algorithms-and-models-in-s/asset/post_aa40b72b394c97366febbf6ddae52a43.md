
Generators with b = 0 are said to be purely multiplicative generators. They have the advantage of being faster than generic congruential generators because they only have to perform half the number of operations compared to the latter to generate a random number. Their period is smaller than the one of complete LCG, though it can still be sufficiently long.

## 11.2.1 Choosing the modulo

A good choice of the modulo is essential to implement a generator with a long period. First of all, the period T is necessarily smaller than or equal to m. Therefore, a necessary condition for T to be long is that m is large. Second, we need to understand the following point. Imagine we want to generate a random sequence of (Boolean) values Bn, which are either equal to 0 or 1. Is it sufficient to choose m = 2? The answer is definitely no. Indeed, the most complex sequence we could possibly obtain in this way is ..., 0, 1, 0, 1, 0, .... All other allowed sequences are even more monotonous (which ones are large value?). The best way to proceed is the following. We need to choose a large value for m, generate good random numbers Rn, and take Bn = 1 when Rn > 0.5, and Bn = 0 when Rn <= 0.5 (the case in which Rn is precisely equal to 0.5 has a very small probability for good random numbers, and we can include it without paying any particular attention).

It is important to choose the modulo m such that the operation of modulo is fast (or even in such a way that we do not need it at all). For example, the values m = 2^32 for types consisting of 32 bits or m = 2^64 for types of 64 bits satisfy this condition. In this case we avoid a costly division, and the truncation is done automatically through the computer hardware. When the value takes more than 32 (or 64) bits, the most significant bits of the word are cut off. Note that often this is not an optimal choice for the generator quality. Indeed, when log2 m is equal to the number of bits of the word, the least significant bit (i.e., the rightmost digits) often present correlations which are stronger than the one that can be observed for the most significant bit (the one that codes for the leftmost digits) because of how the multiplication works.

To build generators of good quality one further reasonable option is to choose the modulo in the form m = 2^L ± 1, where L is the length (in bit) of the word of the type of choice. It is possible to program this type of generator in a very effective way (see Knuth [1969] for details). Moreover, it can be proven they have high quality properties.

## 11.2.2 Choosing the multiplier

Let us now discuss how to choose a reasonable value for the multiplier a. We can start by discussing how to determine which values of a generate the maximum period T of the generator (for a fixed value of the modulo m).

This is only a first criterion. Some others are also of great importance and not considering them could lead to disastrous results. Let us immediately analyze a counterexample by choosing the values a = b = 1. This might seem a clever choice. Indeed, the recurrence relation becomes

$I_{n+1} = (I_n + 1) \pmod m$

with period T = m, i.e., the longest possible period. However, it is also immediately clear that the random number sequence it produces is rather disastrous. For example, starting from I0 = 29, we have

29, 30 ... m - 1, 0 ... 29 ... ,

which is clearly not a good random sequence. Remember, now and in the following, that formally the value 0 is a multiple of each number. It can be proven that the following theorem is valid, namely

Maximum period theorem (1961-1962). [Knuth (1969)] A linear congruence sequence has a period length m = T (the maximum allowed length) if and only if

- (1) b and m do not have any divisors in common;
- (2) \(\bar{a} \equiv a - 1\) is a multiple of p for every prime p dividing m;
- (3) if m is a multiple of 4, \(\bar{a}\) is a multiple of 4.

The value 4 plays a particular role in this theorem. We do not give here a proof of this theorem, but we rather refer the interested reader to [Knuth (1969)].

To verify the theorem, we need to write a code that, given the values of a, b and m, checks whether the hypotheses are satisfied. Here, we only discuss the fundamental points of this code. Namely, it is based on two functions: one computing directly the period and another verifying the hypotheses:

```
period = findPeriod(a, b, m, seed);
proof = maxPeriodTheorem(a, b, m);
```

The function findPeriod returns the period computed in a direct way (as we saw in Section 11.2 and as we did in the Lab Exercise 1).

The function maxPeriodTheorem analyzes the hypotheses of the theorem and returns an integer value which is copied into proof. This value is 1 if the hypotheses are satisfied and larger than 1 otherwise. The code ends with

```c
if ((period == m) && (proof == 1)) {
    printf("*OK: The system has the maximum period and "
           "the theorem has been verified.\n");
} else if ((period < m) && (proof > 1)) {
    printf("*OK: The system does not have the maximum period and "
           "the theorem has been verified.\n");
} else {
    printf("*Error: internal contradiction.\n");
    exit(EXIT_FAILURE);
}
```

If the code reports that the period is not the maximum one and the hypotheses are satisfied, or that the period is maximum (T = m) and the hypotheses are not satisfied, there is a problem (in our code): in this case an internal inconsistency is reported, and the program is exited with a negative code (which usually signals an error).

To verify the theorem hypotheses, we first of all need to be sure that the increment b is relatively prime to the modulo m. To this end, we compute the prime numbers comprised between 2 and m, for example with the algorithm given in Listing 4.9. The prime numbers we find are stored in the array prime and their number in the variable numPrimes. We are now able to check whether b and m have prime divisors in common with the code given in Listing 11.2.

```c
commonDivisor(prime, numPrimes, b, m){
  for (i = 0; i < numPrimes; i++) {
    if (((b % prime[i]) == 0) && ((m % prime[i]) == 0)) {
      return 1;
    }
  }
  return 0;
}
```

Listing 11.2 Searching common prime divisors.

The function commonDivisor returns 1 if it finds common divisors, i.e. if the theorem first hypothesis is violated. In this case the period T cannot take on the maximum value, m.

Analogously, we can check whether a - 1 is a multiple of all prime divisors of m. If m is a multiple of 4, we can easily check whether b is a multiple of 4, as shown in Listing 11.3.

```c
if ( (m % 4) != 0 ) {
   printf("3) OK: m is not a multiple of 4\n");
   return 0;
} else {
   if ((a-1) % 4 == 0) {
      printf("3) OK: m and a-1 are both multiples of 4\n");
   } else {
      printf("3) OK: m is a multiple of 4, but a-1 is not.\n");
      return(1);
   }
}
```

Listing 11.3 Verifying the maximum period theorem.

## Hands on 11.2 - Linear congruential random number generators

![](img/570d1241c963f2cc16893c13be889b10_337_0.png)

Write a simple generator and verify the maximum period theorem by numerically computing the generator period. Consider rather small values of _m_ (not appropriate for a real generator because otherwise it would take a lot of memory and time to compute the period). Check the various cases considered in the theorem. This is the right moment to use a malloc. Indeed, we want to provide _m_ from a keyboard input, so the compiler cannot know the array size beforehand.

Note that if the period is exactly equal to _m_, each integer number comprised between 0 and _m_ - 1 appears in the sequence. Therefore, the choice of _I_<sub>0</sub> is irrelevant when determining the generator period.

### 11.2.3 Purely multiplicative generators

Let us consider the case of an increment equal to zero, _b_ = 0. Due to the maximum period theorem stated in Section 11.2.2, we necessarily have _T_ < _m_: this is obvious because the recurrence relation of a purely multiplicative generator has the form

```
\( I_{n+1} = (a I_n) \mod m ,\)
```

and the value _I<sub>n</sub>_ = 0 cannot be part of the sequence (as it is transformed in itself). So, in this case the maximum period is _m_ - 1.
