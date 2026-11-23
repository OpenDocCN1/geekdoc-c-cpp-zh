
strategy by checking the middle element of the vector and then deciding which half of the remaining elements to search.

The table you generate in this problem, rather than computing the time as in exercise 3, you should instead calculate the number of comparisons made against elements of the vector. To ensure that the results are not completely random, your program should average the results over several independent trials. A sample run of the program might look like this:

| N | Linear | Binary |
|---|---|---|
| 10 | 4.4 | 2.2 |
| 50 | 31.2 | 5.4 |
| 100 | 33.2 | 6.2 |
| 500 | 270.4 | 8.6 |
| 1000 | 637.4 | 9.2 |
| 5000 | 4101.6 | 12.0 |
| 10000 | 4632.8 | 13.8 |
| 50000 | 324681.4 | 15.6 |
| 100000 | 31598.4 | 16.8 |

- 6. Change the implementation of the Quicksort algorithm so that, instead of picking the first element in the vector as the pivot, the partition function chooses the median of the first, middle, and last elements.

- 7. Although O(N log N) sorting algorithms are clearly more efficient than O(N^2) algorithms for large vectors, the simplicity of quadratic algorithms like selection sort often means that they perform better for small values of N. This fact raises the possibility of developing a strategy that combines the two algorithms, using Quicksort for large vectors but selection sort whenever the vectors become less than some threshold called the crossover point. Approaches that combine two different algorithms to exploit the best features of each are called hybrid strategies.

Reimplement sort using a hybrid of the Quicksort and selection sort strategies. Experiment with different values of the crossover point below which the implementation chooses to use selection sort, and determine what value gives the best performance. The value of the crossover point depends on the specific timing characteristics of your computer and will change from system to system.

- 8. Another interesting hybrid strategy for the sorting problem is to start with a recursive implementation of Quicksort that simply returns when the size of the vector falls below a certain threshold. When this function returns, the vector is not sorted, but all the elements are relatively close to their final positions. At this point, you can use the insertion sort algorithm presented in exercise 2 on the entire vector to fix any remaining problems. Because insertion sort runs in linear time on vectors that are mostly sorted, you may be able to save some time using this approach.

- 9. Suppose you have two functions, f and g, for which f(N) is less than g(N) for all values of N. Use the formal definition of big-O to prove that

15f(N) + 6g(N)

is O(g(N)).

- 10. Use the formal definition of big-O to prove that N^2 is O(2^N).

- 11. Use mathematical induction to prove that the following properties hold for all positive values of N.

  - a) 1 + 3 + 5 + 7 + ... + 2N - 1 = N^2
  - b) 1^2 + 2^2 + 3^2 + 4^2 + ... + N^2 = N × (N + 1) × (2N + 1) / 6
  - c) 1^3 + 2^3 + 3^3 + 4^3 + ... + N^3 = (1 + 2 + 3 + 4 + ... + N)^2
  - d) 2^0 + 2^1 + 2^2 + 2^3 + ... + 2^N = 2^(N+1) - 1

- 12. Exercise 1 shows that it is possible to compute x^N in O(log N) time. This fact in turn makes it possible to write an implementation of the function fib1(n) that also runs in O(log N) time, which is much faster than the traditional iterative version. To do so, you need to rely on the somewhat surprising fact that the Fibonacci function is closely related to a value called the golden ratio, which has been known since the days of Greek mathematics. The golden ratio, which is usually designated by the Greek letter φ, is defined to be the value that satisfies the equation

φ^2 - φ - 1 = 0

Because this is a quadratic equation, it actually has two roots. If you apply the quadratic formula, you will discover that these roots are

φ = (1 + √5) / 2

φ̂ = (1 - √5) / 2

In 1718, the French mathematician Abraham de Moivre discovered that the \( n^{\text{th}} \) Fibonacci number can be represented in closed form as
\(\frac{\varphi^n - \hat{\varphi}^n}{\sqrt{5}}\)

Moreover, because \( \hat{\varphi}^n \) is always very small, the formula can be simplified to
\(\frac{\varphi^n}{\sqrt{5}}\)

rounded to the nearest integer.

Use this formula and the raiseToPower function from exercise 1 to write an implementation of fib(n) that runs in \( O(\log N) \) time. Once you have verified empirically that the formula seems to work for the first several terms in the sequence, use mathematical induction to prove that the formula
\(\frac{\varphi^n - \hat{\varphi}^n}{\sqrt{5}}\)

actually computes the \( n^{\text{th}} \) Fibonacci number.

- 13. If you're ready for a real algorithmic challenge, write the function

```
int findMajorityElement(Vector<int> & vec) ;
```

that takes a vector of nonnegative integers and returns the majority element, which is defined to be a value that occurs in an absolute majority (at least 50 percent plus one) of the element positions. If no majority element exists, the function should return –1 to signal that fact. Your function must also meet the following conditions:

- It must run in \( O(N) \) time.
- It must use \( O(1) \) additional space. In other words, it may use individual temporary variables but may not allocate any additional array or vector storage. Moreover, this condition rules out recursive solutions, because the space required to store the stack frames would grow with the depth of the recursion.
- It may not change any of the values in the vector.

The hard part about this problem is coming up with the algorithm, not implementing it. Play with some sample vectors and see if you can come up with the right strategy.

- 14. If you enjoyed the previous problem, here's an even more challenging one that you'd be as an interview question at Microsoft. Suppose that you have a vector of \( N \) elements, in which each element has a value in the inclusive range 1 to N-1. Given that there are N elements in the vector and only N-1 possible values to store in each slot, there must be at least one value that is duplicated in the vector. There may, of course, be many duplicated values, but you know that there must be at least one by virtue of what mathematicians call the *pigeonhole principle*: if you have more items to put into a set of pigeonholes than the number of pigeonholes, there must be some pigeonhole that ends up with more than one item.

Your task in this problem is to write a function

```
int findDuplicate(Vector<int> vec) ;
```

that takes a vector whose values are constrained to be in the 1 to N-1 range and returns one of the duplicated values. The hard part of this problem is to design an algorithm so that your implementation adheres to the same set of conditions as the solution to the preceding exercise:

- It must run in O(N) time.
- It must use O(1) additional space. In other words, it may use individual temporary variables but may not allocate any additional array or vector storage. Moreover, this condition rules out recursive solutions, because the space required to store the stack frames would grow with the depth of the recursion.
- It may not change any of the values in the vector.

It's easy, for example, to write a quadratic-time solution to this problem, which looks like this:

```
int findDuplicate(Vector<int> & vec) {
    for (int i = 0; i < vec.size(); i++) {
        for (int j = 0; j < i; j++) {
            if (vec[i] == vec[j]) return vec[i];
        }
    }
    error("Vector has no duplicates");
    return -1;
}
```

The hard part is optimizing it so that runs in linear time.

## Chapter 11
### Pointers and Arrays

> > Orlando ran her eyes through it and then, using the first finger of her right hand as pointer, read out the following facts as being most germane to the matter.
> > — Virginia Woolf, Orlando, 1928

For the most part, the programs in this book have relied on abstract data types to represent compound objects. From a practical point of view, this strategy is clearly correct. When you write programs in an object-oriented language like C++, you should take as much advantage as you can of the abstract types provided by the libraries and stay as far away as possible from the complexity of the low-level details. At the same time, it is useful to know a bit more about how C++ represents data. Having that knowledge gives you a better sense of how those abstract types work and helps you understand why C++ behaves as it does.

At this point in the text, there is another compelling reason to learn how memory works in C++. In Chapter 5, you learned about the wonderful collection classes in C++ that make programming so much easier. In the chapters that follow, the primary goal is to understand how those structures can be implemented efficiently. Evaluating the efficiency of different possible algorithms requires you to know what costs are involved in the various options. Without a detailed understanding of the low-level structures that C++ uses to implement those algorithms—most notably pointers and arrays—those costs are impossible to evaluate.

### 11.1 The structure of memory

Before you can understand C++'s memory model in any detail, you need to know how information is stored inside a computer. Every modern computer contains some amount of high-speed internal memory that is its principal repository for information. In a typical machine, that memory is built out of special integrated-circuit chips called RAM, which stands for random-access memory. Random-access memory allows the program to use the contents of any memory cell at any time. The technical details of how the RAM chip operates are not important to most programmers. What is important is how the memory is organized.

### Bits, bytes, and words

Inside the computer, all data values—no matter how complex—are stored as combinations of the fundamental unit of information, which is called a bit. Each bit can be in one of two possible states. If you think of the circuitry inside the machine as if it were a tiny light switch, you might label those states as off and on. If you think of each bit as a Boolean value, you might instead use the labels false and true. However, because the word bit comes originally from a contraction of binary digit, it is more common to label those states as 0 and 1, which are the two digits used in the binary number system on which computer arithmetic is based.

Since a single bit holds so little information, individual bits are not the most convenient mechanism for storing data. To make it easier to store such traditional types of information as numbers or characters, individual bits are collected together into larger units that are then treated as integral units of storage. The smallest such
