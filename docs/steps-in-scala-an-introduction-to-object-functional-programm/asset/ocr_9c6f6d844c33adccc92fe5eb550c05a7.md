```
do {
  var entrant = rnd.nextInt(50)+1
  if ( B.contains(entrant) ) {
    position += 1
    print(position); print(" ");
    println(entrant)
    B -= entrant
  }
} while ( ! B.isEmpty)
```

The expression B -= entrant removes the element on the right from the set on the left.

Exercise 2.25 Can you explain why we have used rnd.nextInt(50)+1 instead of rnd.nextInt(50)?

Exercise 2.26 In the previous example, people are identified with numbers. Modify the code so that B becomes a set of strings that are input interactively from the computer keyboard.

An integer number p is called prime if its only divisors are the numbers 1 and p. For example, numbers 5 and 7 are prime numbers while 4 and 9 are not (4 is divisible by 2 and 9 is divisible by 3). The sieve of Eratosthenes is an efficient algorithm that can be used to generate the prime numbers that are less than or equal to a positive integer N. The algorithm has as input a set of numbers that includes all integers greater than 1 and less than or equal to N. Then we gradually remove all numbers that are multiples of other numbers. For example, if the set contains p, then we should remove p^2,p^2+2p,... provided that all these numbers are less than or equal to N. The following program implements this idea and is based on a Pascal program presented in [4]:

```
var N = 100
var sieve = Set(2)
var n = 3
while ( n <= N ) {
  sieve = sieve + n
  n += 2
}
var p = 3
while ( p*p <= N ) {
  var step = p + p
  var s = p * p
```