both __host__ and __device__ specifiers. In our example the function computed is y = x^2, but we could have used any unary function in Listing 10.2.

The thrust::sequence function on line 30 initializes a device vector (d_x) to the values st, st + step, st + 2 * step, etc. The resulting vector is then “transformed” on line 33 by applying the f functor (defined on line 32) on all the vector elements (range d_x.begin() to d_x.end()-1 inclusive) and storing the results in the d_y device vector. The thrust::transform function (called an algorithm in Thrust jargon) supports either unary or binary functors only.

It should be noted that the preparation of the input array d_x is not done by the host, but by the device. In fact, the only data exchange between the host and the device takes place on lines 35 and 36. On line 35 an iterator to the minimum element of device vector d_y is found by the call to function thrust::min_element. By subtracting the beginning of d_x, the offset to the d_x value that produced the minimum is found and output by direct access to the corresponding device vector element (line 36).

Thrust provides direct access to device data, but this is a capability that should be used sparingly, since it always results in a call to cudaMemcpy().

# 10.3 Working with Thrust datatypes

The Thrust vector classes provide the same functionality as the STL vector class template. This means that one can use the [] operator for accessing individual vector elements:

```
int N=100;
thrust::device_vector<int> d_x(N); // allocate a 100-element vector <- on the device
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
thrust::copy(d_x.begin()+10, d_x.begin()+20, h_x.begin()); // copies <- 10 elements to the beginning of h_x, starting from the 11th <- element of d_x. If N<10, only the first N of the 10 elements are <- copied to h_x.
```