```
int numBins = thrust::inner_product (data.begin (), data.end () - 1,
1,
data.begin () + 1,
0,
thrust::plus <int> (),
thrust::not_equal_to <T > ());
// output vectors are resized to fit the results
value.resize (numBins);
count.resize (numBins);
// the groups of identical keys, get their values (1) summed up
// producing as a result a count
thrust::reduce_by_key (data.begin (), data.end (),
thrust::constant_iterator <int >(1),
value.begin (),
count.begin ());
}
// ***********************************************************
// main
int main (int argc, char **argv)
{
int N = atoi (argv[1]);
thrust::host_vector <int > h_x (N);
thrust::host_vector <int > h_value;
thrust::host_vector <int > h_count;
thrust::device_vector <int > d_x;
thrust::device_vector <int > d_value;
thrust::device_vector <int > d_count;
srand (time (0));
for (int i = 0; i < N; i++)
h_x[i] = rand () % 10000;
d_x = h_x;
histogram_sparse (d_x, d_value, d_count);
h_value = d_value;
h_count = d_count;
printf ("Values % ", h_value);
printf ("Counts % ", h_count);
return 0;
}
```

The key points of the histogram_sparse() function are:

+   1. The number of “bins,” i.e., distinct values which are encountered in the input data,
+   needs to be determined in order to resize the output vectors. This is the task ac-
+   complished by lines 18–22, where successive data items are compared (the transfor-
+   mation step of thrust::inner_product, via functor thrust::not_equal_to)