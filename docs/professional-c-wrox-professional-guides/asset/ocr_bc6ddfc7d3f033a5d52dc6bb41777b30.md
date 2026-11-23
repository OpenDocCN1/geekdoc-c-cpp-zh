Ranges from `maps` and `multimaps` cannot be used as destinations of modifying algorithms. These algorithms overwrite entire elements, which in a `map` consist of key/value pairs. However, `maps` and `multimaps` mark the key `const`, so it cannot be assigned to. Similarly, many implementations of `set` and `multiset` provide only `const` iteration over the elements, so you cannot generally use ranges from these containers as destinations of modifying algorithms either. Your alternative is to use an insert iterator, described in Chapter 17.

The section “Modifying Algorithms” in Chapter 11 lists all available modifying algorithms with a description. This section provides code examples for a number of those algorithms.

# C++11 iota

C++11 adds an `iota()` algorithm, defined in the `<numeric>` header file, which generates a sequence of values in the specified range starting with the specified value and applying `operator++` to generate each successive value. The following example shows how to use this new algorithm on a `vector` of integers, but note that it works on any element type that implements `operator++`:

```
vector<int> vec(10);
iota(vec.begin(), vec.end(), 5);
for (auto i : vec) cout << i << " ";
```

Code snippet from ModifyingAlgorithms\iota.cpp

The output is as follows:

5 6 7 8 9 10 11 12 13 14

# transform

The `transform()` algorithm is similar to `for_each()`, in that it applies a callback to each element in a range. The difference is that `transform()` expects the callback to generate a new element for each call, which it stores in the destination range specified. The source and destination ranges can be the same if you want `transform()` to replace each element in a range with the result from the call to the callback. For example, you could add 100 to each element in a `vector` like this:

```
// The PopulationContainer() function is identical to the one shown earlier
// for comparison algorithms, so it is omitted here.
vector<int> myVector;
populateContainer(myVector);
cout << "Vector contents are: " << endl;
for (auto i : myVector) cout << i << " ";
cout << endl;
transform(myVector.begin(), myVector.end(), myVector.begin(),
          [](int i) { return i + 100; });
```