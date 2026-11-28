place examined or is not in the array). In fact, the algorithm may perform _m_ comparisons where _m_ is any value from 1 to _n_. In cases where an algorithm may perform different amounts of work for different inputs of the same size, it is common to measure the efficiency of the algorithm by the work done on an input of size _n_ that requires the _most_ work. This is called measuring the algorithm by its worst-case complexity function.

# Worst-Case Complexity of Algorithms

The _worst-case complexity function f(n)_ of an algorithm is the number of steps it performs on an input of size _n_ that requires the most work. It gives an indication of the longest time the algorithm will ever take to solve an instance of size _n_ and is a good measure of efficiency to use when we are looking for a performance guarantee.

Let's determine the worst-case complexity of binary search, which was introduced earlier in this chapter. This algorithm is used to locate an item X in an array sorted in ascending order. The worst case occurs when X is not found in the array. In this case, as we will see, the algorithm performs _L_ + 1 steps, where _L_ is the number of loop iterations.

Here is the binary search algorithm to search an array of _n_ elements.

```
Algorithm 3:
1: _first_ = 0
2: _last_ = _n_ - 1 // _n_ - 1 is the subscript of the last element.
3: _found_ = _false_
4: _position_ = -1
5: _While found_ is not true and _first_ <= _last_
6: _middle_ = (_first_ + _last_) / 2
7: _If a[middle]_ = _X_
8: _found_ = _true_
9: _position_ = _middle_
10: _Else if a[middle]_ > _X_
11: _last_ = _middle_ - 1
12: _Else_
13: _first_ = _middle_ + 1
14: _End If_
15: _End While_
16: // _When the loop terminates, position holds the subscript_
17: // _where the value matching X was found, or holds_ -1 _if_
18: // _the value was not found._
```

The algorithm consists of some initialization of variables followed by a loop. The initialization requires constant time and can therefore be considered to be one basic operation. Likewise, each iteration of the loop is a basic step because increasing the number of entries in the array does not increase the amount of time required by a single iteration of the loop. This shows that the number of steps required by binary search is _L_ + 1. Now _L_ is approximately equal to the integer part of log<sub>2</sub>_n_, the logarithm of _n_ to the base 2. To see this, notice that the size of the array to be searched is initially _n_, and each iteration reduces the size of the remaining portion of the array by approximately one half. Because each loop iteration performs at most two comparisons, binary search performs a total of 2 log<sub>2</sub>_n_ comparisons. We can summarize our findings as follows:

_In the worst case, binary search requires time proportional to log_<sub>2</sub>_n._