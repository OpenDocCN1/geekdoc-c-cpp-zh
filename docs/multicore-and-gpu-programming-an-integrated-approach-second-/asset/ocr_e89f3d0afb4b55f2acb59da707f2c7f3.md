```
array [ start_offset : : stride ] or
array [ start_offset : ] or
array [ start_offset : : ] or
array [ : length : stride ] or
array [ : length : ] or
array [ : : stride ] or
array [ : length ] or
array [ : stride ]
array [ : ]
array [ : ]
```

The above can be extended to multi-dimensional arrays, with the offset, length, and stride specified for each dimension.

In the alternatives where start_offset and/or stride are missing, they are assumed to be equal to zero and one, respectively. If the length is omitted, it defaults to the expression [length-start/offset] stride

For example, the clause

```
int data[N];
#pragma omp ... map(data[ : N/2 : 2] )
```

would map half of the elements of array data to the device, namely data[0], data[2], data[4], etc. At the moment of this writing the GNU compiler does not yet support the stride component of the syntax, which is an OpenMP 5.0 added feature.

It should be stressed that using array sections does not change the way an array is accessed on the device in regard to the offsets and limits used. The statements and expressions should remain valid if the pragmas were removed and the code were to run sequentially on the host, as per OpenMP's design philosophy.

This characteristic hides the fact that OpenMP can fine-tune the device memory allocation based on the mapping specification, negating the need to have matching size – to the host – arrays on the device. This can be critical for devices which are typically memory-constrained, especially when compared to the host.

The vector addition example of Listing 8.34 is extended below to show how array sections can be used to control device memory occupancy:

# Listing 8.36: Piece-wise device vector addition employing array sections.

```
1 // File : vectorAdd3.cpp
2
3 const int N=100;
4 const int chunk=10;
5
6 for(int off=0; off<N; off+=chunk)
7 #pragma omp target teams distribute parallel for map(to:a[off:chunk] -> [b:off:chunk]) map(from:c[off:chunk])
8 for(int i=0;i<chunk;i++)
9 c[off+i] = a[off+i]+b[off+i];
10 ...
```