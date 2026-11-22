
## 6.8. THE INTEL XEON PHI CHIP

a large head start in this market, so it is unclear how well the Intel chip will do in the coming years.

The Xeon Phi features 60 cores, each 4-way hyperthreaded, thus with a theoretical level parallelism level of 240. This number is on the low end of NVIDIA chips. But on the other hand, the Intel chip is much easier to program, as it has much more of a classic multicore design. One can run OpenMP, MPI and so on. As with GPUs, though, the bandwidth and latency for data transfers between the CPU and the accelerator chip can be a major issue.

It must again be kept in mind that while the NVIDIA chips can attain exceptionally good performance on certain applications, they perform poorly on others. A number of analysts have done timing tests, and there are indeed applications for which the Intel chip seems to do better than, for instance, the NVIDIA Tesla series, in spite of having fewer cores.

## Chapter 7

## Thrust and Rth

As discussed in Section 6.2, GPU programming is difficult to do at true efficiency, so it was recommended to make use of GPU code libraries whenever possible. One such library is Thrust, to be presented in this chapter.

In turn, Thrust programming itself requires good facility with C++, especially some of the more esoteric features. An alternative is the **Rth** package, which gives R programmers access to certain algorithms written in Thrust, *without those programmers needing to know Thrust/C/C++/CUDA*; this package too will be presented here.

Even more valuable is the fact that Thrust, and thus **Rth**, can be used not only on GPU-equipped machines, but also on multicore systems! In fact, Thrust can be directed to produce OpenMP or Thread Building Blocks (TBB code, Section 5.11) code.

## 7.1 Hedging One's Bets

It is very unclear how the price-performance tradeoff for shared-memory systems will evolve in the coming years—multicore, GPU, accelerators like the Intel Xeon Phi, or whatever else may be in store for us. On the other hand, as discussed in Section 4.2, the shared memory paradigm is attractive, especially for certain types of applications, and it would be desirable to write code that works on various types of shared memory hardware.

Several software systems have been developed to “hedge one’s bets” in this sense. OpenCL, for instance, is an extension of C/C++ that is designed for such heterogeneous computing. Two such “bet hedging” systems, Thrust and Rth, will be presented here.

## 7.2 Thrust Overview

Thrust was developed by NVIDIA, maker of the graphics cards that run CUDA. It consists of a collection of C++ templates, modeled after the C++ Standard Template Library (STL). One big advantage of the template approach is that no special compiler is needed; Thrust is simply a set of “#include” files.

In one sense, Thrust may be regarded as a higher-level way to develop GPU code, avoiding the tedium of details that arise when programming GPUs. But more important, as noted above, Thrust does enable heterogeneous computing, in the sense that it can produce different versions of machine code to run on different platforms.

When one compiles code using Thrust, one can choose the backend, be it GPU code or multicore. In the latter case one can currently choose OpenMP or TBB for multicore machines.

In other words, Thrust allows one to write a single piece of code that can run either on a GPU or on a classic multicore machine. The code of course will not be optimized, but in many cases one will attain reasonable speed for this diversity of hardware types.

## 7.3 Rth

As will be seen below, even though Thrust is designed to ease the task of GPU programming, coding in Thrust is somewhat difficult. C++ template code can become quite intricate and abstract if you are not used to something like the STL (or quite if you do have STL experience).

Thus once again it is desirable to have R libraries available that interface to a lower-level language, the “R+X” concept mentioned in Section 1.1.2. Drew Schmidt and I have developed Rth (https://github.com/rth-org/Rth), an R package that builds on Thrust. Rth implements a number of R-callable basic operations in Thrust.

The goal is to give the R programmer the advantages of Thrust, without having to program in Thrust (let alone C++, CUDA or OpenMP) him or herself.

For instance, **Rth** provides a parallel sort, which is really just an R wrapper for the Thrust sort. (See Section 10.5.) Again, this is a versatile sort, in that it can take advantage of both GPUs and multicore machines.

## 7.4 Skipping the C++

C++ is increasingly becoming an important element of the R programmer's toolkit. However, readers who wish to put aside C++ for now can skip the Thrust programming material, and go directly to **Rth**, Section 7.6.

## 7.5 Example: Finding Quantiles

Although the initial learning curve is a bit steep, Thrust programming is straightforward. Below is Thrust code to extract every k^th element of an array. It thus finds the i · k/n quantiles of the data, i = 1, 2, .... Note that though the “device” is the GPU if that is the backend, in the multicore case it is simply shared memory.

### 7.5.1 The Code

There are of course many ways to write code for a given application, and that certainly is the case here. The approach shown below is here mainly to illustrate how Thrust works, rather than being claimed an optimal implementation.

```
// Quantiles.cpp, Thrust example
// calculate every k-th element in given numbers,
// going from smallest to largest; k obtained from
// command line and fed into the ismultk() functor
// these are the ik/n * 100 percentiles , i = 1, 2, ...
#include <stdio.h>
#include <thrust/device_vector.h>
#include <thrust/sort.h>
#include <thrust/sequence.h>
#include <thrust/copy.h>

// functor
struct ismultk {
  const int increment; // k in above comments
  // get k from call
  ismultk(const int _increment): increment(_increment) {}
  __device__ bool operator()(const int i)
  {
    return i != 0 && (i % increment) == 0;
  }
};

int main(int argc, char **argv)
{
  int x[15] =
    {6,12,5,13,3,5,4,5,8,88,1,11,9,22,168};
  int n=15;
  // create int vector dx on the device, init. to
  // x[0], x[1], ..., x[n-1]
  thrust::device_vector<int> dx(x,x+n);
  // sort dx in-place
  thrust::sort(dx.begin(), dx.end());
  // create a vector seq of length n
  thrust::device_vector<int> seq(n);
  // fill seq with 0,1,2,...n-1
  thrust::sequence(seq.begin(), seq.end(), 0);
  // set up space to store our quantiles
  thrust::device_vector<int> out(n);
  // obtain k from command line
  int incr = atoi(argv[1]);
  // for each i in seq, call ismultk() on this i,
  // and if get a true result, put dx[i] into out;
  // return pointer to (one element past) the end
  // of this output array
  thrust::device_vector<int>::iterator newend =
    thrust::copy_if(dx.begin(), dx.end(), seq.begin(),
                    out.begin(), ismultk(incr));
  // print results
  thrust::copy(out.begin(), newend,
               std::ostream_iterator<int>(std::cout, " "));
  std::cout << "\n";
}
```

### 7.5.2 Compilation and Timings

As mentioned, a big advantage of Thrust is that one doesn't need a special compiler, as it consists only of “include” files. So, to compile a Thrust application for a multicore backend, say for OpenMP, one can use gcc or any other OpenMP-enabled compiler. Of course, for a GPU backend, one uses nvcc.

The Thrust library is included with CUDA. But the multicore machine used in many of the examples in this book does not have an NVIDIA GPU, so I downloaded Thrust from http://thrust.github.com/, and unzipped the package in a subdirectory I chose to name Thrust in my home directory. The unzip operation produced the further subdirectory Thrust/thrust, in which the .h files reside.

To compile the above source, Quantiles.cpp, for an OpenMP backend, I typed

```
g++ -o quants Quantiles.cpp -fopenmp \
-DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_OMP \
-lgomp -I/home/matloff/Thrust -g
```

For TBB, I used

```
g++ -o quants Quantiles.cpp -g \
-DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_TBB \
-ltbb -I/home/matloff/Thrust \
-I/home/matloff/Pub/TBB/include \
-L/home/matloff/Pub/TBB/lib/tbb
```

I later tried it on a GPU on a different machine, typing

```
nvcc -x cu -o quants Quantiles.cpp -g
```

(No need to state where Thrust is, as it is built in to CUDA.)

### 7.5.3 Code Analysis

In Thrust, one works with vectors rather than arrays, in the sense that vectors are objects, very much like in R. They thus have built-in methods, leading to expressions such as dx.begin(), a function call that returns the location of the start of dx. Similarly, dx.size() tells us the length of dx, dx.end() points to the location one element past the end of dx and so on.
