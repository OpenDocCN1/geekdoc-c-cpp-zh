Thrust provides a small collection of algorithms for computing prefix-sums. These include:

+   thrust::inclusive_scan: The result associated with an input element, includes the contribution of that element. The default binary operation is summation.

+   thrust::exclusive_scan: The result associated with an input element, excludes the contribution of that element. So the output sequence is [I, (a0 ⊕ a1), ..., (a0 ⊕ a1 ⊕ ... ⊕ a_{n-2})], where I is the identity value for ⊕ (e.g., 0 for summation).

+   thrust::transform_inclusive_scan: An inclusive scan following the application of a unary function on the input vector.

+   thrust::transform_exclusive_scan: A transform followed by an exclusive scan.

The following short program illustrates the results produced by these algorithms:

```
// File : scan_example.cu

#include <thrust/scan.h>

//**********************************************************************

int main ()
{
    int data[] = { 10, 1, 34, 7, 8, 10, 17 };
    int numItems = sizeof(data)/sizeof(int);
    thrust::host_vector < int >h_data (data, data + numItems);
    thrust::host_vector < int >h_r;

    thrust::device_vector < int >d_data(h_data);
    thrust::device_vector < int >d_r(numItems);

    thrust::inclusive_scan(d_data.begin (), d_data.end (), d_r.begin())
    );
    h_r = d_r;
    print("Inclusive scan : ", h_r);
    // Output is:
    // Inclusive scan : 10 11 45 52 60 70 87

    thrust::exclusive_scan(d_data.begin (), d_data.end (), d_r.begin())
    );
    h_r = d_r;
    print("Exclusive scan : ", h_r);
    // Output is:
    // Exclusive scan : 0 10 11 45 52 60 70

    thrust::inclusive_scan(d_data.begin (), d_data.end (), d_r.begin())
    thrust::multiplies<int>());
    h_r = d_r;
    print("Inclusive scan product : ", h_r);
    // Output is:
```