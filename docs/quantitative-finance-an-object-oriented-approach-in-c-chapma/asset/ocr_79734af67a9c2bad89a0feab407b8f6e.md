section, we consider some algorithms suitable for the purposes of the subsequent chapters. They do not necessarily represent the most efficient solution in all cases, but they are relatively simple, easy to use and sufficient for present purposes. Each algorithm is implemented as a C++ template class. This avoids excessive (computationally costly) virtual function calls in the inner loops, while retaining the flexibility to apply the algorithm to any function with the appropriate interface. The presentation of the algorithms follows Press, Teukolsky, Vetterling and Flannery (2007), who also provide more sophisticated alternatives.

# 2.5.1 A simple bisection template

In the simplest case of a one-dimensional root search, suppose that we are looking for x such that

```
f(x) = y_0
```

for some continuous, one-dimensional function f. If there are x1, x2 such that f(x1) < y0 and f(x2) > y0, then there exists a solution to (2.66). If f is monotonic, the solution is unique.

A simple strategy to find the solution to (2.66) thus is to start with an interval [a, b] in which the solution might lie. If f(a) and f(b) are either both less than or greater than y0, expand the interval until f(a) and f(b) bracket y0. Then there is a solution within the interval and we evaluate the function at a point in the interval, say the midpoint (a + b)/2. We then move either the lower or the upper interval boundary to the midpoint, such that the values of the function evaluated at the new interval boundaries still bracket the target value y0. Continue to bisect the interval until (2.66) is met to the desired accuracy.

This algorithm is implemented as a template class in Rootsearch.hpp,28 as part of the C++ library accompanying this book. The template parameters are

```
template <class F,class argtype,class rettype>
class Rootsearch
```

where F is a user-defined class representing the function f, i.e F must provide the member operator

```
rettype operator()(argtype x)
```

The Rootsearch constructor is used to set up the root-finding problem. Table 2.1 lists the constructor arguments. Once the problem is set up, calling the member function solve() of Rootsearch returns a solution to (2.66), if it exists. If the maximum number of iterations is exceeded in search for a solution, Rootsearch will throw a std::out_of_range exception.

The file RootsearchExample.cpp gives a usage example for this template. Note that when the function is not monotonic, (2.66) may have multiple solutions. In this case, which solution is found depends on the starting point. This

28 Found in the folder Include on the website for this book.