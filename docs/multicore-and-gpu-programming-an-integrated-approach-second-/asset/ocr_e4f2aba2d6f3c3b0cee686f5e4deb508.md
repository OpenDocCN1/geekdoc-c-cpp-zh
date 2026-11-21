```
for (int i = 0; i < N; i++)
    h_vec[i] = rand( ) % 10000;

for(int i=0;i<min(10, N);i++)
    cout << h_vec[i] << " ";
cout << endl;

d_vec = h_vec;

thrust::device_ptr<int> d_ptr = d_vec.data();
int *d_data = thrust::raw_pointer_cast(d_ptr);

dim3 block(BLOCKSIZE);
dim3 grid( (N + BLOCKSIZE - 1)/BLOCKSIZE ); // equivalent to ceil ->
// (1.0*N/BLOCKSIZE)

foo<<<grid, block>>>(d.data, N);

h_vec = d_vec;

for(int i=0;i<min(10, N);i++)
    cout << h_vec[i] << " ";
cout << endl;

// way #2
thrust::device_ptr<int> d_ptr2 = thrust::device_malloc<int>(N);
thrust::copy( h_vec.begin(), h_vec.end(), d_ptr2);

// Allowed but very inefficient
// for (int i = 0; i < N; i++)
// d_ptr2[i] = rand( ) % 10000;

int *d_data2 = thrust::raw_pointer_cast(d_ptr2);

foo<<<grid, block>>>(d_data2, N);

thrust::copy( d_ptr2, d_ptr2 + N, h_vec.begin());
thrust::device_free(d_ptr2);
...
```

In the first part of Listing 10.4 (lines 19–44), memory is allocated and communicated via thrust vectors. Line 31 extracts a pointer to the data of the device vector used and wraps it inside a device_ptr<int> class instance. This can be subsequently cast to a raw pointer on line 33.

In the second part of Listing 10.4 (lines 48–60), memory is allocated with the Thrust equivalent of the malloc() function, thrust::device_malloc<>(), which in turn necessitates the explicit deallocation with the thrust::device_free() function