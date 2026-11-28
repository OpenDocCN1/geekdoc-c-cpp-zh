
The way to generate a number is to call operator() for the distribution, with the engine passed as argument. Thus, to generate and yield the "next" random number in this distribution we simply call:

```
d(dre)
```

Note that the initial state of an engine is well defined and not random. Thus, the following statements will output the same value twice:

```
std::uniform_int_distribution<int> d;
std::default_random_engine dre1;
std::cout << d(dre1) << " ";
std::default_random_engine dre2;
std::cout << d(dre2) << " ";
```

If you need a nonpredictable random value, you have to set the state of the generator randomly by processing behavior that you can't influence with your code, such as the number of milliseconds between two mouse clicks. That is, you have to pass a so-called seed to the constructor of the engine. For example:

```
unsigned int seed = ... // process some value really random
std::default_random_engine(seed); // and use it for the initial engine state
```

Alternatively, you can use a seed to modify the state of an existing generator by using a member function.

In the same way, you can generate floating-point numbers. Note, however, that in this case the minimum and maximum passed indeed specify a half-open range. The default range is [0.0,1.0). The possible types are float, double, or long double, with double as the default type. Thus, the following statement defines distribution dr that generates values from 10.0 until the highest number just below 20.0:

```
std::uniform_real_distribution<double> dr(10,20);
```

By contrast, the following statement lets d generate double values from 0.0 until 0.9999..., or whatever the largest double below 1.0 is:

```
std::uniform_real_distribution<> d;
```

Finally, the program demonstrates how to use a random-number generator to shuffle elements of a container or range. Since C++11, the algorithm shuffle() (see Section 11.8.4, page 589) is provided, which uses a uniform random-number generator, such as std::default_random_engine, to shuffle the elements:

```
std::default_random_engine dre;
...
std::shuffle(v.begin(), v.end(), // range
              dre); // source of randomness
```

The output of the program might look as follows: 2

2 The term "might" is used because the exact definition of default_random_engine is implementation-defined. The values here match a definition of default_random_engine as minstd_rand0.

```
10 11 18 15 15 12 10 17 17 20 14 15 19 10 10 15 17 10 14 10
16.8677 19.3044 15.2693 16.5392 17.0119 17.622 10.4746 13.2823
1 6 3 4 2 8 9 5 7
```

## Be Careful with Temporary Engines

Note that you can but should not pass an engine just temporarily created. The reason is that each time you initialize an engine, its initial state is the same. Thus, if you program something like the following, the “shuffle” would happen twice in the same way:

```
std::shuffle(v.begin(), v.end(), // range
             std::default_random_engine()); // random-number generator
...
std::shuffle(v.begin(), v.end(), // range
             std::default_random_engine()); // random-number generator
```

That is, if the first element is shuffled to the end the first time, the first element will be shuffled to the end again the next time. Thus, with each call, shuffling modifies the positions of each element in the same way. For example:

```
1 2 3 4 5 6 7 8 9 // initial state
8 7 5 6 2 4 9 3 1 // after first shuffling
3 9 2 4 7 6 1 5 8 // after second shuffling with engine with equal state
```

Here, in this example, you can see why such shuffling is a problem, besides that the effect of shuffling is predictable after the first call. No matter how often you call shuffle(), the 4 would never get a position other than the fourth or sixth because, according to the current state, shuffle() simply swaps these two positions.

You should use the following code instead so that the shuffling will happen based on different states:

```
std::default_random_engine dre;
...
std::shuffle(v.begin(), v.end(), // range
             dre); // random-number generator
...
std::shuffle(v.begin(), v.end(), // range
             dre); // random-number generator
```

Now, each shuffling moves elements in a different way, which, for example, might look as follows:

```
1 2 3 4 5 6 7 8 9 // initial state
8 7 5 6 2 4 9 3 1 // after first shuffling
3 6 2 7 1 5 8 9 4 // after second shuffling with engine with different state
```

Thanks to Walter E. Brown for pointing this out.

## Don't Use Engines without Distributions

Now the naive programmer might ask: Why can't we just take an engine and use the value it produces as random numbers (if the range doesn't fit, I can simply use the modulo operator %)?

An important answer to this question is given in Section 7.4.4 of *Accelerated C++* by Andrew Koenig and Barbara E. Moo (see [KoenigMoo:Accelerated]). They explain why using `rand()`, the standard random-value generator of C, causes problems that engines in general have. The essence is as follows (words and phrases in italics are quoted literally):

The technique to compute random numbers by using `rand() % n` in practice fails for two reasons:

- 1. Many pseudo-random-number generator implementations give remainders that aren't very random, when the quotients passed as n are small integers. For example, it is not uncommon for successive results of rand() to be alternately even and odd. In that case, if n is 2, successive results of rand() % n will alternate between 0 and 1.
- 2. On the other hand, if the value of n is large, and the generated maximum value is not evenly divisible by n, some remainders will appear more often than others. For example, if the maximum is 32767 and n is 2000, 17 generated values (500, 2500, ..., 30500, 32500) would map to 500, while only 16 generated values (1500, 3500, ..., 31500) would map to 1500. And this gets worse the larger n is.

Good linear generators take this into account when mapping values generated by engines to their range of generated numbers. Thus, to get random numbers of good quality, you should always use both an engine and a distribution.

## 17.1.2 Engines

The C++ standard library provides 16 random-number engines, which you can use to process random numbers by combining them with a distribution or for shuffling (see Figure 17.1).

As noted earlier, a random-number engine is a stateful source of randomness. Its state defines which sequence of random values, which are not random numbers (see Section 17.1.1, page 912), is generated. With each function call, using operator(), you yield a new random unsigned value, while the internal state is changed to be able to yield a new random value afterward.

Note that normally the state transitions and values generated are exactly specified. Thus, with the same state, a specific engine will create the same random values on any platform. The only exception is the default_random_engine, which represents an implementation-specific engine. It still creates predictable values, but the algorithms used can vary from platform to platform.

You might argue that each value an engine generates should always be random, but nothing is truly random on a computer. If you really need a nonpredictable value, you have to set the state of the generator randomly by processing some behavior that you can't influence with your code, for example, by processing the number of milliseconds between two mouse clicks.

![](img/8a9501e41ef5a1a81950dd243b7e272b_941_0.png)

Figure 17.1. Predefined Random-Number Engines

On the other hand, the predictability of the random values has the advantage that you can run the same “random” scenarios based on random numbers, which helps, for example, for the purpose of testing.

The following program demonstrates this:

```
// num/random2.cpp
#include <random>
#include <iostream>
#include <sstream>

void printNumbers (std::default_random_engine& dre)
{
    for (int i=0; i<6; ++i) {
        std::cout << dre() << " ";
    }
    std::cout << std::endl;
}

int main()
{
    // create engine and generate numbers
    std::default_random_engine dre;
    printNumbers(dre);
}
```
