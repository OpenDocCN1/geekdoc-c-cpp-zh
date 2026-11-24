# Losing laziness

It is sometimes tempting to assume that, no matter how a program is written, somehow the Miranda system will always work out the most lazy (that is, least computationally expensive) solution. This is not the case! Unfortunately, it is quite easy to write a selector in such a way (perhaps using pattern matching) that it forces evaluation; hence it does unnecessary computation and so takes an unreasonably long time to execute.

For example, consider the following program which illustrates the use of a generator and several selectors in order to produce the thirteenth prime number:

```
primes12 = selectors generator
  where
    generator = [2..1000]
    selectors = ((!12) . (foldr sieve []))
    sieve x [] = [x]
    sieve x any
      = x : (filter ((0 ==).(mod x)) any)
```

In the above example, the dotdot expression is the generator; it generates a list of numbers between 2 and 1,000. The primes12 function applies the selectors to the result of this generator. The first selector is foldr sieve [], which distributes the function sieve across the list, and so performs a standard "sieve of Eratosthenes" to produce a list of prime numbers (assuming that the thirteenth prime is less than 2000). The final selector is (!12), which is a prefix sectional form of the list indexing operator (recall that (!0) selects the first item in a list). The function works as follows:

```
Miranda primes12
41
```

Initially, it appears that if generator is replaced by an infinite dotdot list then selectors can be generalized so that it can pick an arbitrary nth prime number:

```
nth_prime n = selectors generator
  where
    generator = [2..]
    selectors = ((!n) . (foldr sieve []))
    sieve x [] = [x]
    sieve x any
      = x : (filter ((0 ==).(mod x)) any)
```

Lazy evaluation should ensure that the generator will only do as much work as is required by the last (the leftmost) selector (which is (!n)). Now, nth_prime 12 should produce the same result as the previous version because generator will only generate the numbers from 2 to 41. However, this is evidently not the case as the following test reveals: