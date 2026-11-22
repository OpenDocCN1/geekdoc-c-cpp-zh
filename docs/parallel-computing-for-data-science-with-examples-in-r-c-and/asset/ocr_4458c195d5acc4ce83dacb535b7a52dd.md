Here **dx** contains a copy of the \(x_i\) on the device (GPU or OpenMP/TBB), and **csums** will contain our cumulative sums \(c_i\).

Since the numerator of (11.19) is

```
\(x_{i-w+1} + ... + x_i = c_i - c_{i-w}\) (11.20)
```

We then need only compute these differences \(c_i - c_{i-w}\)and divide by \(w\).

To do all this, we use Thrust's **transform()** function:

```
thrust :: transform(csums . begin () + wa, csums . end (), csums . begin (), xb . begin (), minus_and_divide (double (wa)));
```

As the name implies, **transform()** takes one or more inputs, applies a user-specified transformation, and writes to an output vector. You can see that the first two arguments are first the \(c_i\), shifted left by \(w\), and then the \(c_i\) themselves. The functor computes the values in (11.20) and divides by \(w\):

```
struct minus_and_divide : public thrust :: binary_function<double , double , double > { double w; minus_and_divide (double w) : w(w) {} __host__ __device__ double operator ()(const double& a, const double& b) { return (a - b) / w; } };
```

# 11.6.3 Performance

I ran the code on the 16-core multicore machine again. Since this machine has hyperthread degree 2 (Section 1.4.5.2), it may continue to give speedups through 32 threads. For each number of threads, the experiment consisted of first running the function **runmean()** ("running mean," i.e., moving average) from the R package **caTools** in order to establish a baseline run time:

```
> n <- 1500000000
```