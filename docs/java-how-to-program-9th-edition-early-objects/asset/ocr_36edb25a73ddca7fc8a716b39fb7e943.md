```
// calculate the factorials of 0 through 10
for ( int counter = 0; counter <= 10; counter++ )
   System.out.printf( "%d! = %d\n", counter, factorial( counter ) );
} // end main
} // end class FactorialCalculator
```

```
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
6! = 720
7! = 5040
8! = 40320
9! = 362880
10! = 3628800
```

# Fig. 18.9 | Iterative factorial solution. (Part 2 of 2).

Recursion has many negatives. It repeatedly invokes the mechanism, and consequently the overhead, of method calls. This repetition can be expensive in terms of both processor time and memory space. Each recursive call causes another copy of the method (actually, only the method’s variables, stored in the activation record) to be created—this set of copies can consume considerable memory space. Since iteration occurs within a method, repeated method calls and extra memory assignment are avoided.

> **Software Engineering Observation 18.1**
> Any problem that can be solved recursively can also be solved iteratively (nonrecursively). A recursive approach is normally preferred over an iterative approach when the recursive approach more naturally mirrors the problem and results in a program that is easier to understand and debug. A recursive approach can often be implemented with fewer lines of code. Another reason to choose a recursive approach is that an iterative one might not be apparent.

> **Performance Tip 18.2**
> Avoid using recursion in situations requiring high performance. Recursive calls take time and consume additional memory.

> **Common Programming Error 18.2**
> Accidentally having a nonrecursive method call itself either directly or indirectly through another method can cause infinite recursion.

# 18.7 Towers of Hanoi

Earlier in this chapter we studied methods that can be easily implemented both recursively and iteratively. Now, we present a problem whose recursive solution demonstrates the elegance of recursion, and whose iterative solution may not be as apparent.

The Towers of Hanoi is one of the classic problems every budding computer scientist must grapple with. Legend has it that in a temple in the Far East, priests are attempting to