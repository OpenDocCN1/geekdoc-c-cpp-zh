```
else { // recursion step
    return fibonacci(number.subtract(BigInteger.ONE)).add(
    fibonacci(number.subtract(TWO)));
}
}

public static void main(String[] args) {
    // displays the fibonacci values from 0-40
    for (int counter = 0; counter <= 40; counter++) {
    System.out.printf("Fibonacci of %d is: %d%n", counter,
    fibonacci(BigInteger.valueOf(counter)));
    }
}
}
```

```
Fibonacci of 0 is: 0
Fibonacci of 1 is: 1
Fibonacci of 2 is: 1
Fibonacci of 3 is: 2
Fibonacci of 4 is: 3
Fibonacci of 5 is: 5
Fibonacci of 6 is: 8
Fibonacci of 7 is: 13
Fibonacci of 8 is: 21
Fibonacci of 9 is: 34
Fibonacci of 10 is: 55

Fibonacci of 37 is: 24157817
Fibonacci of 38 is: 39088169
Fibonacci of 39 is: 63245986
Fibonacci of 40 is: 102334155
```

**Fig. 18.5** | Recursive fibonacci method. (Part 2 of 2.)

The call to method fibonacci (line 24) from main is *not* a recursive call, but all subsequent calls to fibonacci performed from lines 15–16 are recursive, because at that point the calls are initiated by method fibonacci itself. Each time fibonacci is called, it immediately tests for the **base cases**—number equal to 0 or number equal to 1 (lines 10–11). We use BigInteger constants ZERO and ONE to represent the values 0 and 1, respectively. If the condition in lines 10–11 is true, fibonacci simply returns number, because fibonacci(0) is 0 and fibonacci(1) is 1. Interestingly, if number is greater than 1, the recursion step generates **two** recursive calls (lines 15–16), each for a slightly smaller problem than the original call to fibonacci. Lines 15–16 use BigInteger methods add and subtract to help implement the recursive step. We also use a constant of type BigInteger named TWO that we defined at line 6.

# *Analyzing Calls to Method Fibonacci*

Figure 18.6 shows how method Fibonacci evaluates fibonaccis (3). At the bottom of the figure we’re left with the values 1, 0 and 1—the results of evaluating the **base cases**. The first two return values (from left to right), 1 and 0, are returned as the values for the calls fibonacci(1) and fibonacci(0). The sum 1 plus 0 is returned as the value of fibonac-