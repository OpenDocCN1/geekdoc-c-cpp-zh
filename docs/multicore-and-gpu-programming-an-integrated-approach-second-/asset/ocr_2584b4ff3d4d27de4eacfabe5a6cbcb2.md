# 10.4.2 Sorting & searching

Thrust provides efficient GPU implementations of searching and sorting operations in the form of the following algorithms:

+   - thrust::sort
+   - thrust::stable_sort: Guarantees that two equal items will not change relative positioning in the sorted sequence.
+   - thrust::sort_by_key: Sorts two sequences in tandem, one serving as the "values" and one as the "keys".
+   - thrust::stable_sort_by_key: Same as the previous one, but using a stable sort.
+   - thrust::is_sorted_until: Returns an iterator to the first position in the input vector that is out-of-order. If the vector is sorted, the iterator points past the end of the vector.
+   - thrust::lower_bound: Searches an ordered sequence to find the first position where if an item were inserted, it would not violate the ordering of the sequence.
+   - thrust::upper_bound: Searches an ordered sequence to find the last position where if an item were inserted, it would not violate the ordering of the sequence.
+   - thrust::binary_search: Returns true or false based on whether an item can be found in an ordered sequence.
+   - thrust::equal_range: Is a combination of thrust::lower_bound and thrust::upper_bound, in that it returns a pair of iterators delimiting a range of elements matching a supplied one.

Thrust contains GPU implementations of mergesort and radix sort. The choice of algorithm depends on the type of input data and whether stability is required or not. The library decides at compile time whether to use radix sort (for primitive data types, e.g., int, char, float, etc.) or mergesort (for composite data types or stability).

The searching algorithms have both scalar and vector implementations, in the sense that multiple items can be searched for in an input sequence. A demonstration of these algorithms is given in the form of Listing 10.8.

# Listing 10.8: Sample code illustrating how the searching and sorting capabilities of Thrust can be invoked.

```
// File : sort_example.cu
...
#include <thrust/binary_search.h>
#include <thrust/sort.h>

using namespace std;

//**************************************************************************************
template < typename T> void print (char *, thrust::host_vector < T >
& v)
{
    cout << : :
    thrust::copy (v.begin (), v.end (), ostream_iterator < T > (cout, ""));
}
```