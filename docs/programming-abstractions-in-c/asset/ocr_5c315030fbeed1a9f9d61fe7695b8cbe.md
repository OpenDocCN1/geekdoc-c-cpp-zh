```
int hashCode(Rational r) {
    return hashCode(r.toString());
}
```

Computing this function requires more execution time than performing arithmetic operations on the numerator and denominator, but the function is much easier to code.

# Summary

The focus of this chapter has been a variety of strategies for implementing the basic operations provided by the `Map` class, even though this chapter stops short of introducing the library implementation of `Map`, which requires the material in Chapter 16.

Important points in this chapter include:

+   - It is possible to implement the basic map operations by storing key/value pairs in a dynamic array. Keeping the array in sorted order makes it possible for `get` to run in $O(\log N)$ time, even though `put` remains $O(N)$.
+   - Specific applications may make it possible to implement map operations using a lookup table in which both `get` and `put` run in $O(1)$ time.
+   - Maps can be implemented very efficiently using a strategy called `hashing`, in which keys are converted to an integer that determines where the implementation should look for the result.
+   - A common implementation of the hashing algorithm is to allocate a dynamic array of `buckets`, each of which contains a linked list of the keys that hash to that bucket. As long as the ratio of the number of entries to the number of buckets does not exceed about 0.7, the `get` and `put` methods operate in $O(1)$ time on average. Maintaining this performance as the number of entries grows requires periodic `rehashing` to increase the number of buckets.
+   - The detailed design of a hash function is subtle and requires mathematical analysis to achieve optimum performance. Even so, any hash function that delivers nonnegative integer values will produce correct results.

# Review questions

+   1. For the array-based implementation of maps, what algorithmic strategy does the chapter suggest for reducing the cost of the `get` method to $O(\log N)$ time?
+   2. If you implement the strategy suggested in the preceding question, why does the `put` method still require $O(N)$ time?