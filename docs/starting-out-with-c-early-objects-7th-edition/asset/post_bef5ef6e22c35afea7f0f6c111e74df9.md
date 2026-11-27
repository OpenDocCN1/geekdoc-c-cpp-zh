
We can see that the loop in line 3.1 through 3.5 iterates k times and on line 3.2 makes one comparison each time it iterates. Therefore this algorithm requires k comparisons between array entries.

Now returning to the main sorting algorithm, we observe that there will be n - 1 iterations of the loop that starts at line 1 and ends at line 5, one iteration for each value of k in the range n - 1 to 1. On the first iteration, k equals n - 1, so step 3, as we learned from the analysis of lines 3.0 through 3.5, performs n - 1 comparisons between array entries. On the second iteration, k equals n - 2, so step 3 performs n - 2 comparisons. This continues until, on the final iteration, k equals 1, and step 3 performs 1 comparison. Here is what it looks like:

- k = n - 1: step 3 performs n - 1 comparisons
- k = n - 2: step 3 performs n - 2 comparisons
- .
- .
- .
- k = 1: step 3 performs 1 comparison

Generalizing, we can thus say that for every value of k from n - 1 to 1, on the kth iteration, the step on line 3 will perform k comparisons.

Thus the total number of comparisons performed by this simple sorting algorithm is given by the expression

```
1 + 2 + 3 + ... + (n - 1) = (n - 1)n/2
```

For large n, this expression is very close to n^2 / 2. So we say that:

In the worst case, selection sort requires time proportional to n².

## Average Case Complexity

The worst-case complexity does not, however, give a good indication of how an algorithm will perform in practical situations where inputs that yield worst case performance are rare. Often we want to know how much time an algorithm takes on average, or the typical, or average case. The average-case complexity function can be used when we know the relative frequencies with which different inputs are likely to occur in practice. The average case complexity function uses these frequencies to compute a weighted average of the number of steps performed on each input. Unfortunately, although it yields a good measure of the expected performance of an algorithm, accurate estimates of input frequencies may be difficult to obtain.

## Asymptotic Complexity and the Big O Notation

We can compare two algorithms F and G for solving a problem by comparing their complexity functions. More specifically, if f(n) and g(n) are the complexity functions for the two algorithms, we can compare the algorithms against each other by looking at what happens to the ratio f(n)/g(n) when n gets large. This is easiest to understand if this ratio tends to some limit. Let us consider two specific algorithms F and G. Throughout, we assume that f(n) ≥ 1 and g(n) ≥ 1. For all n ≥ 1.

- f(n) = 3n² + 5n and g(n) = n². In this case

```
f(n)   3n² + 5n
---- = -------- = 3 + 5/n → 3 as n → ∞
g(n)      n²
```

That is, the value of f(n)/g(n) gets closer and closer to 3 as n gets large. What this means is that for very large input sizes F performs three times as many basic operations as G. However, because the two algorithms differ in performance only by a constant factor, we consider them to be equivalent in efficiency.

- f(n) = 3n^2 + 5n and g(n) = 100n. In this case

$$ \lim_{n \to \infty} \frac{f(n)}{g(n)} = \lim_{n \to \infty} \frac{3n^2 + 5n}{100n} = \lim_{n \to \infty} \frac{3n}{100} + \frac{5}{100} = \infty $$

Here, the ratio f(n)/g(n) gets larger and larger as n gets large. This means F does a lot more work than G on large input sizes. This makes G the better algorithm for large inputs.

- f(n) = 3n^2 + 5n and g(n) = n^2. In this case

$$ \lim_{n \to \infty} \frac{f(n)}{g(n)} = \lim_{n \to \infty} \frac{3n^2 + 5n}{n^2} = \lim_{n \to \infty} 3 + \frac{5}{n} = 3 $$

This means that for large inputs the algorithm G is doing a lot more work than F, making F the more efficient algorithm.

In general, we can compare two complexity functions f(n) and g(n) by looking at what happens to f(n)/g(n) as n gets large. Although thinking in terms of a limit of this ratio is helpful in determining which algorithm is more efficient, we can assume that such a limit will always exist. It turns out that a limit does not have to exist for us to gain useful information from this ratio. We can usefully compare the two complexity functions if we can find a positive constant K such that

$$ \lim_{n \to \infty} \frac{f(n)}{g(n)} = K $$

If this can be done, it means that the algorithm F is no worse than K times G for large problems. In this case, we say that f(n) is in O(g(n)), pronounced “f is in Big O of g”. The condition that defines f(n) is in O(g(n)) is often written like this

$f(n) \le Kg(n)$ whenever $n \ge 1$.

Showing that $f(n)$ is in $O(g(n))$ is usually straightforward. You look at the ratio $f(n)/g(n)$ and try to find a positive constant $K$ that makes $f(n)/g(n) \le K$ for all $n \ge 1$. For example, to show that $3n^2 + 5n$ is in $O(n^2)$, look at the ratio

$\frac{3n^2 + 5n}{n^2} = 3 + \frac{5}{n}$

and notice that $5/n$ will be at most 5 for all $n \ge 1$. So $3 + 5/n \le 8$. Therefore for $K = 8, f(n) / g(n) \le K$.

To show that $f(n)$ is not in $O(g(n))$, you have to show that there is no way to find a positive $K$ that will satisfy $f(n) / g(n) \le K$ for all $n \ge 1$. For example, the function $3n^2 + 5n$ is not in $O(n)$ because there is no constant $K$ that satisfies

$\frac{3n^2 + 5n}{n} = 3n + 5 \le K$ for all $n \ge 1$.

Although defined for functions, the "Big O" notation and terminology are also used to characterize algorithms and computational problems. Thus, we say that an algorithm $F$ is in $O(g(n))$ for some function $g(n)$ if the worst case complexity function $f(n)$ of $F$ is in Big O of $g(n)$. Accordingly, sequential search of an array is in $O(n)$ whereas binary search is in $O(\log n)$.

Similarly, a computational problem is said to be in $O(g(n))$ if there exists an algorithm for the problem whose worst case complexity function is in $O(g(n))$. Thus, the problem of sorting an array is in $O(n^2)$, whereas the problem of searching a sorted array is in O(log n).

If g(n) is a function, O(g(n)) can be regarded as a family of functions that grow no faster than g(n). These families are called complexity classes, and a few of them are important enough to merit specific names. We list them here in order of their rate of growth:

- 1. O(1): A function f(n) is in this class if there is a constant K ≥ 0 such that f(n) ≤ K for all n ≥ 1. An algorithm whose worst case complexity function is in this class is said to run in constant time.
- 2. O(log n): Algorithms in this class run in logarithmic time. Because log n grows much slower than n, a huge increase in the size of the problem results in only a small increase in the running time of the algorithm. This complexity class is characteristic of search algorithms that cut in half of the search space with each basic operation. The binary search algorithm is in this class.
- 3. O(n): Algorithms in this class run in linear time. Any increase in the size of the problem results in a proportionate increase of the required time or memory of the algorithm. This complexity is characteristic of algorithms like sequential search that make a single pass, or a constant number of passes, over their input data.
- 4. O(n log n): This class is called "n log n" time. An increase in the size of the problem results in a slight increase in the running time of the algorithm. The average case complexity of Quicksort, a sorting algorithm you will learn about in Chapter 14, is in this class.
- 5. O(n^2): This class is called quadratic time. This performance is characteristic of algorithms that make multiple passes over the input data using two nested loops. An increase in the size of the problem causes a much greater increase in the running time of the algorithm. The worst case complexity functions of bubble sort, selection sort, and Quicksort all lie in this class.

## Checkpoint

- 9.10 What is a basic operation?
- 9.11 What is the worst case complexity function of an algorithm?
- 9.12 One algorithm needs 10n basic operations to process an input of size n, and another algorithm needs 25n basic operations to process the same input. Which of the two algorithms is more efficient? Or are they equally efficient?
- 9.13 What does it mean to say that f(n) is in O(g(n))?
- 9.14 Show that 100n^2 + 50n + 75 is in O(2n^3) by finding a positive K that satisfies the equation (100n^2 + 50n + 75) / 2n^3 <= K.
- 9.15 Assuming g(n) >= 1 for all n >= 1, show that every function in O(g(n) + 100) is also in O(g(n)).

## 9.7 Case Studies

The following case studies, which contain applications of material introduced in Chapter 9, can be found on the student CD.

## Demetri Leadership Center—Parts 1 & 2

Chapter 9 included programs illustrating how to search and sort arrays, including arrays of
