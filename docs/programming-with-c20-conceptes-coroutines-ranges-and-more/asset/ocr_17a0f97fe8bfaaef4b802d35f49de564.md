We are looking here at a so-called customization point. Another example for a customization point is std::swap, where we can provide efficient implementations for our types. Thanks to ranges, we get consistent constraint checking. And yes, this constraint checking is often done by Concepts.

# 3.1.4 Composability

There is one more motivation for ranges, composability. Consider the code in Listing 3.9. Can you quickly tell what this code does?

```
1 std::vector<int> numbers{2, 3, 4, 5, 6};  A
2
3 std::vector<int> oddNumbers{};             B
4 std::copy_if(begin(numbers),               C
5              end(numbers),
6              std::back_inserter(oddNumbers),
7              is_odd);
8
9 std::vector<int> results{};                D
10 std::transform(begin(oddNumbers),         E
11             end(oddNumbers),
12             std::back_inserter(results),
13             [](int n) { return n * 2; });
14
15 F
16 for(int n : results) { std::cout << n << ' '; }
```

We are using the STL in this piece of code. So the code should be great and probably is, but sadly this code is also hard to read. The vector numbers in A, which contains a collection of odd and even numbers, is the start. Next, in B, we declare another vector, oddNumbers. This vector is then filled in C with all the numbers from numbers that are odd. That requires an algorithm (copy_if) from the STL, knowledge about std::back_inserter, and, of course, the already addressed verbosity, by passing begin and end to that algorithm. That is quite some knowledge someone needs to know to just a filter of odd numbers.

The code continues in D with another vector, results. This vector is then used by the next algorithm, transform. We see the begin / end repetition once again, as