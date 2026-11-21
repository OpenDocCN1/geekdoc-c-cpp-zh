```
h_r = results;
print("Upper bounds : ", h_r);
// Output is:
// Upper bounds : 0 0 1 2 4 5 5 5 5
thrust::binary_search (d_salary.begin (), d_salary.end (), itemsToLook.begin(), itemsToLook.end(), results.begin());
h_r = results;
print("Binary search results : ", h_r);
// Output is:
// Binary search results : 0 0 1 0 1 0 1 0 0 0
return 0;
}
```

The above code is more or less self-explanatory. There are just two fine details one has to observe. Firstly, the result of searching through a vector is expressed in the form of an iterator, as seen on lines 48, 53, and 75. Secondly, thrust::equal_range returns an instance of the thrust::pair class template. The two individual items that make up the pair can be accessed via the first and second data members (see lines 60 and 65).

A more meaningful example that uses the sorting and searching capabilities of Thrust to calculate the histogram of an input sequence is given below. Considering that CUDA requires jumping through a number of hoops to achieve good performance in the calculation of a histogram (see Section 6.6.2), the following program is a much sorter and easier-to-maintain implementation. However, it is suboptimal, as the CUDA version does not have to sort as a preprocessing step.

# Listing 10.9: Histogram calculation using thrust::sort and thrust::upper_bound.

```
// File : histogram.cu

#include <thrust/transform.h>
#include <thrust/sort.h>
#include <thrust/binary_search.h>
#include <thrust/iterator/counting_iterator.h>
...
template < typename T > void print (char *s, thrust::host_vector < T > &v)
{
    cout << s << " ";
    thrust::copy (v.begin (), v.end (), ostream_iterator < T > (cout, " "));
    cout << endl;
}
//********************************************************************
template < typename T > void histogram (thrust::device_vector < T > &data, thrust::device_vector < int > &hist)
{
    // start by sorting the data
```