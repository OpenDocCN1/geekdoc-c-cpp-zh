```
d_d = h_d; // host -> device transfer
cout << "Average computed on CPU : " << thrust::reduce (h_d.begin ->
(), h_d.end ()) * 1.0 / N << endl;
cout << "Average computed on GPU : " << thrust::reduce (d_d.begin ->
(), d_d.end () * 1.0 / N << endl);
return 0;
}
```

Listing 10.1 reveals many of the strengths and idiosyncrasies of working with Thrust. Lines 5–7 show that one has to individually include all the header files corresponding to the functionality required.

All the classes and functions that make up Thrust belong to the thrust namespace. As a matter of caution, one should avoid introducing a “using namespace thrust;” statement in a program to prevent conflicts with STL, since many of the classes and functions provided by Thrust have matching names to their STL counterparts.

Data in Thrust are stored in two types of vectors, which are functionally equivalent to the STL vector class template:

+   - host_vector<>: for data residing in host memory and
+   - device_vector<>: for data residing in device memory.

The novelty about using these vector types is that data transfer from the host to the device, or vice versa, is implemented by overloading the assignment operator, as shown on line 20.

Thrust functions operate on vector ranges which are defined by using iterators, following the STL’s legacy. Thrust functions, such as the reduction used on lines 22 and 24, automatically call the appropriate code (host or device) based on the type of vector/iterator passed to them. Additionally, the decision on which code to use is made at compile time, avoiding any execution overheads. This is known as static dispatching. The only restriction is that when multiple iterators are used (as in multiple vectors), they should all reside in the same memory space (all in host or all in device). Otherwise the compiler will produce an error message. This obviously excludes the functions that copy data between the memory spaces.

Another example that showcases the extremely expressive power of Thrust is shown in Listing 10.2.

Listing 10.2: A Thrust program that calculates the point in a range that produces the smallest value of a function. The range limits and the number of samples taken within the range are passed as command-line parameters.

```
// File : mia.cu
#include <iostream>
#include <thrust/device_vector.h>
#include <thrust/sequence.h>
```