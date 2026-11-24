```
template<class Iter, class T> // warning: contains pseudo code
bool binary_search (Iter first, Iter last, const T& value)
{
    if (test enabled) {
        if (Iter is a random access iterator) {
        // check if first<last) is a sequence:
        if (last<first) throw Bad_sequence();
        }
    }

    // check if the sequence is ordered:
    if (first!=last) {
        Iter prev = first;
        for (Iter p = ++first; p!=last; ++p, ++ prev)
        if ("p<"prev) throw Not_ordered();
    }
}

// now do binary_search
}
```

Since the meaning of test enabled depends on how testing of code is arranged (for a specific system in a specific organization), we have left it as pseudo code: when testing your own code, you could simply have a test_enabled variable. We also left the Iter is a random access iterator test as pseudo code because we haven’t explained “iterator traits.” Should you really need such a test, look up iterator_traits in a more advanced C++ textbook.

# 26.4 Design for testing

When we start writing a program, we know that we would like it to eventually be complete and correct. We also know that to achieve that, we must test it. Consequently, we try to design for correctness and testing from day one. In fact, many good programmers have as their slogan “Test early and often” and don’t write any code before they have some idea about how they would go about testing it. Thinking about testing early helps to avoid errors in the first place (as well as helping to find them later). We subscribe to that philosophy. Some programmers even write unit tests before they implement a unit.

The example in §26.3.2.1 and the examples in §26.3.3 illustrate these key notions:

+   - Use well-defined interfaces so that you can write tests for the use of these interfaces.
+   - Have a way of representing operations as text so that they can be stored, analyzed, and replayed. This also applies to output operations.