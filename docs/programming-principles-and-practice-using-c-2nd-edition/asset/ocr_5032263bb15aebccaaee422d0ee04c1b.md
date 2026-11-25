+   - If the value of x is less than the element's value, any element with value x must be to the left, so we look at the left half (doing a binary search on that half).
+   - If we have reached the last element (going left or right) without finding x, then there is no element with that value.

For longer sequences, a binary search is much faster than find() (which is a linear search). The standard library algorithms for binary search are binary_search() and equal_range(). What do we mean by “longer”? It depends, but ten elements are usually sufficient to give binary search() an advantage over find(). For a sequence of 1000 elements, binary search() will be something like 200 times faster than find() because its cost is O(log2 N); see §21.6.4.

The binary_search algorithm comes in two variants:

```
template<typename Ran, typename T>
bool binary_search(Ran first, Ran last, const T& val);
```

```
template<typename Ran, typename T, typename Cmp>
bool binary_search(Ran first, Ran last, const T& val, Cmp cmp);
```

These algorithms require and assume that their input sequence is sorted. If it isn't, “interesting things,” such as infinite loops, might happen. A binary_search() simply tells us whether a value is present:

```
void f(vector<string>& vs) // vs is sorted
{
    if (binary_search(vs.begin(),vs.end(),"starfruit")) {
        // we have a starfruit
    }
    // ...
}
```

So, binary_search() is ideal when all we care about is whether a value is in a sequence or not. If we care about the element we found, we can use lower_bound(), upper_bound(), or equal_range() (§B.5.4, §23.1). In the cases where we care which element is found, the reason is usually that it is an object containing more information than just the key, that there can be many elements with the same key, or that we want to know which element met a search criterion.