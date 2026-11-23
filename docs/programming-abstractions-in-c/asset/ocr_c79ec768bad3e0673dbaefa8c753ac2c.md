In 1718, the French mathematician Abraham de Moivre discovered that the \( n^{\text{th}} \) Fibonacci number can be represented in closed form as
\(\frac{\varphi^n - \hat{\varphi}^n}{\sqrt{5}}\)

Moreover, because \( \hat{\varphi}^n \) is always very small, the formula can be simplified to
\(\frac{\varphi^n}{\sqrt{5}}\)

rounded to the nearest integer.

Use this formula and the raiseToPower function from exercise 1 to write an implementation of fib(n) that runs in \( O(\log N) \) time. Once you have verified empirically that the formula seems to work for the first several terms in the sequence, use mathematical induction to prove that the formula
\(\frac{\varphi^n - \hat{\varphi}^n}{\sqrt{5}}\)

actually computes the \( n^{\text{th}} \) Fibonacci number.

+   13. If you're ready for a real algorithmic challenge, write the function

```
int findMajorityElement(Vector<int> & vec) ;
```

that takes a vector of nonnegative integers and returns the majority element, which is defined to be a value that occurs in an absolute majority (at least 50 percent plus one) of the element positions. If no majority element exists, the function should return –1 to signal that fact. Your function must also meet the following conditions:

+   * It must run in \( O(N) \) time.
+   * It must use \( O(1) \) additional space. In other words, it may use individual temporary variables but may not allocate any additional array or vector storage. Moreover, this condition rules out recursive solutions, because the space required to store the stack frames would grow with the depth of the recursion.
+   * It may not change any of the values in the vector.

The hard part about this problem is coming up with the algorithm, not implementing it. Play with some sample vectors and see if you can come up with the right strategy.

+   14. If you enjoyed the previous problem, here's an even more challenging one that you'd be as an interview question at Microsoft. Suppose that you have a vector of \( N \) elements, in which each element has a value in the inclusive range 1 to