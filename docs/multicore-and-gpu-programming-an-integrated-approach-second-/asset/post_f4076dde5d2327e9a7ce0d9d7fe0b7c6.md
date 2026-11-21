
d_d = h_d; // host -> device transfer
cout << "Average computed on CPU : " << thrust::reduce (h_d.begin (), h_d.end ()) * 1.0 / N << endl;
cout << "Average computed on GPU : " << thrust::reduce (d_d.begin (), d_d.end ()) * 1.0 / N << endl;
return 0;
}
```

Listing 10.1 reveals many of the strengths and idiosyncrasies of working with Thrust. Lines 5–7 show that one has to individually include all the header files corresponding to the functionality required.

All the classes and functions that make up Thrust belong to the thrust namespace. As a matter of caution, one should avoid introducing a "using namespace thrust;" statement in a program to prevent conflicts with STL, since many of the classes and functions provided by Thrust have matching names to their STL counterparts.

Data in Thrust are stored in two types of vectors, which are functionally equivalent to the STL vector class template:

- host_vector<>: for data residing in host memory and
- device_vector<>: for data residing in device memory.

The novelty about using these vector types is that data transfer from the host to the device, or vice versa, is implemented by overloading the assignment operator, as shown on line 20.

Thrust functions operate on vector ranges which are defined by using iterators, following the STL's legacy. Thrust functions, such as the reduction used on lines 22 and 24, automatically call the appropriate code (host or device) based on the type of vector/iterator passed to them. Additionally, the decision on which code to use is made at compile time, avoiding any execution overheads. This is known as static dispatching. The only restriction is that when multiple iterators are used (as in multiple vectors), they should all reside in the same memory space (all in host or all in device). Otherwise the compiler will produce an error message. This obviously excludes the functions that copy data between the memory spaces.

Another example that showcases the extremely expressive power of Thrust is shown in Listing 10.2.

Listing 10.2: A Thrust program that calculates the point in a range that produces the smallest value of a function. The range limits and the number of samples taken within the range are passed as command-line parameters.

```
// File : mia.cu
#include <iostream>
#include <thrust/device_vector.h>
#include <thrust/sequence.h>
#include <thrust/extrema.h>

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

using namespace std;
//****************************************************
struct functor
{
    __host__ __device__
    float operator()(const float &x) const{
        return x*x;    // just a simple example function
    }
};
//****************************************************

int main(int argc, char *argv[])
{
    float st, end;
    st = atof(argv[1]);
    end = atof(argv[2]);
    int dataPoints = atoi(argv[3]);
    float step = (end-st)/dataPoints;

    thrust::device_vector<float> d_x(dataPoints);
    thrust::device_vector<float> d_y(dataPoints);
    thrust::sequence(d_x.begin(), d_x.end(), st, step); // fill up array with sequence

    functor f;
    thrust::transform(d_x.begin(), d_x.end(), d_y.begin(), f); // calculate function for all values in d_x

    int idx = thrust::min_element(d_y.begin(), d_y.end()) - d_y.begin();
    cout << "Function minimum over ["<< st <<", "<< end << "] occurs at " << d_x[idx] << endl;

    return 0;
}
```

A key component of Listing 10.2 is the use of a **functor**. A functor or "function object" is the C++ equivalent of a C function pointer. The added benefit that a functor offers over a simple function pointer is that it can have a state, i.e., it can be initialized to perform in a customized fashion that is independent of the parameters on which it operates. Because a functor is just a normal C++ object, it can carry an assortment of data members that allow this customization.

In simple terms, a functor is just an instance of a class or structure that overloads the "()" operator. Such a structure is provided on lines 12–18 of Listing 10.2. Because the operator() method should be callable from both device and host code (based on the type of iterator provided to Thrust functions), it has to be decorated by both __host__ and __device__ specifiers. In our example the function computed is y = x^2, but we could have used any unary function in Listing 10.2.

The thrust::sequence function on line 30 initializes a device vector (d_x) to the values st, st + step, st + 2 * step, etc. The resulting vector is then "transformed" on line 33 by applying the f functor (defined on line 32) on all the vector elements (range d_x.begin() to d_x.end()-1 inclusive) and storing the results in the d_y device vector. The thrust::transform function (called an algorithm in Thrust jargon) supports either unary or binary functors only.

It should be noted that the preparation of the input array d_x is not done by the host, but by the device. In fact, the only data exchange between the host and the device takes place on lines 35 and 36. On line 35 an iterator to the minimum element of device vector d_y is found by the call to function thrust::min_element. By subtracting the beginning of d_x, the offset to the d_x value that produced the minimum is found and output by direct access to the corresponding device vector element (line 36).

Thrust provides direct access to device data, but this is a capability that should be used sparingly, since it always results in a call to cudaMemcpy().

## 10.3 Working with Thrust datatypes

The Thrust vector classes provide the same functionality as the STL vector class template. This means that one can use the [] operator for accessing individual vector elements:

```
int N=100;
thrust::device_vector<int> d_x(N); // allocate a 100-element vector on the device
d_x[0] = 1;
d_x[1] = 2;
```

Vectors can be resized:

```
d_x.resize(1000);
```

Vectors can be queried:

```
cout << "New device vector size : " << d_x.size() << endl;
```

Vectors can be copied in a variety of ways:

```
#include <thrust/copy.h>
...
thrust::host_vector<float> h_x(N);
thrust::copy(d_x.begin()+10, d_x.begin()+20, h_x.begin()); // copies 10 elements to the beginning of h_x, starting from the 11th element of d_x. If N<10, only the first N of the 10 elements are copied to h_x.
```

```
thrust::host_vector<float> h_y(N);
h_y = d_x; // h_y will be resized to match the size of d_x
```

Vectors can be inserted in other vectors (the difference with thrust::copy is that the target vector can get "enlarged"):

```
thrust::host_vector<int> h_data(10, 0); // all set to 0
thrust::host_vector<int> h_add(10);
h_data.insert(h_data.begin(), h_add.begin(), h_add.end()); // h_data is now 20 elements long
```

Vectors can have part of their content eliminated:

```
// erase all elements from the 13th till the end
h_data.erase(h_data.begin()+12, h_data.end());
```

And they can be initialized by the thrust::sequence and thrust::fill functions:

```
#include <thrust/fill.h>
#include <thrust/sequence.h>

thrust::fill(d_x.begin(), d_x.begin()+10, 100); // fills the first 10 elements of d_x with 100. d_x[10] is excluded.

thrust::sequence(d_x.begin() + 10, d_x.begin() + 20); // fills the next 10 elements of d_x with the sequence 0, 1, 2, ... d_x[20] is excluded.

thrust::sequence(d_x.begin(), d_x.end(), 100, 10); // fills the vector with the sequence 100, 110, 120, ...
```

Thrust provides full interoperability with CUDA, which means that device data can be allocated, manipulated, and passed to kernels/Thrust functions seamlessly. This way, a programmer can always use the best tool for the job at hand.

The only modifications required stem from the need to use an "augmented" data representation: Thrust, a "raw" pointer to an array just does not suffice for Thrust, because it prohibits static dispatching. Data must be encapsulated in a vector class template or referenced by a special type of pointer such as the thrust::device_ptr class template. This unobviously sets the stage for explicit type casting.

In order to use memory allocated by cudaMalloc in Thrust, the corresponding pointer must be "wrapped" using the procedure exemplified in Listing 10.3.

Listing 10.3: Casting a raw pointer to a thrust::device_ptr datatype so that memory allocated by cudaMalloc can be used in Thrust algorithms.

```
// File : datatype.cu
#include <thrust/device_ptr.h>
#include <thrust/reduce.h>
#include <thrust/functional.h>
```
