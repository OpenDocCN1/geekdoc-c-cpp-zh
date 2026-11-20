
## Memory Cache and TLB Hierarchy Information.

## TLB Information.

There may be multiple descriptors for each level of TLB if multiple page sizes are supported.

- L1 Data TLB:
- Page Size: 4 KB
- Number of Entries: 64
- Associativity: 4

[other TLB information deleted]

## Cache Information.

- L1 Data Cache:
- Total size: 32 KB
- Line size: 64 B
- Number of Lines: 512
- Associativity: 8

- L1 Instruction Cache:
- Total size: 32 KB
- Line size: 64 B
- Number of Lines: 512
- Associativity: 8

- L2 Unified Cache:
- Total size: 256 KB
- Line size: 64 B
- Number of Lines: 4096
- Associativity: 8

[information for L3 Unified Cache deleted]

mem_info.c PASSED

## Available native events and hardware information.

| Item | Value |
|---|---|
| PAPI Version | 5.3.2.0 |
| Vendor string and code | GenuineIntel (1) |
| Model string and code | Intel(R) Core(TM) i7-3820QM CPU @ 2.70GHz (58) |
| CPU Revision | 9.000000 |
| CPUID Info | Family: 6 Model: 58 Stepping: 9 |
| CPU Max Megahertz | 3700 |
| CPU Min Megahertz | 1200 |
| Hdw Threads per core | 2 |
| Cores per Socket | 4 |
| Sockets | 1 |
| NUMA Nodes | 1 |
| CPUs per Node | 8 |
| Total CPUs | 8 |
| Running in a VM | no |
| Number Hardware Counters | 11 |
| Max Multiplex Counters | 64 |

### Native Events in Component: perf_event

[lines deleted]

| perf::L1-DCACHE-LOADS |
|---|
| L1 cache load accesses |

[lines deleted]

### Native Events in Component: coretemp

[lines deleted]

| coretemp::hwmon0:temp1_input |
|---|
| degrees C, acpitz module, label ? |

[lines deleted]
Total events reported: 322 PASSED
native_avail.c

## Section 8.2.1

## References

- 1. B. Sprunt. The basics of performance-monitoring hardware. IEEE Micro, 22(4):64–71, July 2002.
- 2. P. Mucci, Performance Monitoring with PAPI, Dr. Dobb's Journal, June 2005. Available online at http://www.drdobbs.com/tools/performance-monitoring-with-papi/184406109.

## Section 8.3

## Gprof

- open-source tool for code-execution profiling
- can be used to collect statistics from program run, including:
  - amount of time spent in each function
  - how many times each function called
  - callers and callees of each function (i.e., call graph information)
- based on compiler instrumentation of code and sampling
- works with GCC and Clang compilers
- instrumentation added to code gathers function call information used to generate call graphs and function call counts
- timing of code execution accomplished by statistical sampling at run time
- program counter probed at regular intervals by interrupting program
- typical sampling period 100 or 1000 samples/second

## Comments on Gprof

- since sampling is statistical process, timing measurements not exact (i.e., only statistical approximation)

- if *too few samples taken* (e.g., in case of short-running program), timing measurements very inaccurate

- overhead caused by instrumentation can be quite high (about 30% to 260%)

- *overhead distorts timing measurements* (e.g., instrumentation added to code changes code timing) so timing of code with and without profiling can potentially be quite different

- may not correctly handle multi-threaded applications

- cannot profile shared libraries

- cannot measure time spent in kernel mode (e.g., system calls); only user-space code profiled

- has difficulties with call graphs containing non-trivial cycles (e.g., mutual recursion)

- command line interface has following form:
  `gprof [options] [executable_file] [profile_file...]`
- `executable_file` defaults to `a.out`
- `profile_file` defaults to `gmon.out`
- some common options include:

| Option | Description |
|---|---|
| -b | omit explanations of meaning of all fields in output |
| -I dirs | add directories dirs to search path for source files |
| -p | show flat profile |
| -q | show call graph |
| -h | print help information and exit |
| -s | summarize information in profile data files and write to gmon.sum |

## Using Gprof

- compile and link program with `-pg` option; for example:
  ```
  g++ -c -pg -g -O example_1.cpp
  g++ -c -pg -g -O example_2.cpp
  g++ -pg -g -O -o example example_1.o example_2.o
  ```

- run program which will produce profiling data file `gmon.out`; for example:
  `example`

- run `gprof` to analyze profiling data; for example:
  `gprof example`

- several `gmon` files can be combined with `gprof -s` to accumulate data over several runs of program

- `gprof2dot` can be used to convert call graph to graphical form

- output can be generated in following forms:
  - flat profile
  - call graph

- flat profile reports:
  - how much of total execution time spent in each function
  - how many times each function called
  - output sorted by percentage

- call graph reports:
  - for each function, which functions called it, which other functions it called, and how many times
  - estimate of how much time spent in subroutines of each function

- flat profile useful to identify most expensive functions

- call graph useful to identify places where function calls could be eliminated

## Example: Source Code

```cpp
#include <algorithm>

constexpr int M = 1024;
constexpr int N = 1024;
constexpr int P = 1024;

// c += a * b
void naive_matmul(const double a[][N], const double b[][P],
    double c[][P]) {
  for (int i = 0; i < M; ++i) {
    for (int j = 0; j < N; ++j) {
      for (int k = 0; k < P; ++k)
        {c[i][j] += a[i][k] * b[k][j];}
    }
  }
}

// c += a * b
void improved_matmul(const double a[][N], const double b[][P],
    double c[][P]) {
  for (int i = 0; i < M; ++i) {
    for (int k = 0; k < P; ++k) {
      for (int j = 0; j < N; ++j)
        {c[i][j] += a[i][k] * b[k][j];}
    }
  }
}

int main(int argc, char** argv) {
    static double a[M][N];
    static double b[N][P];
    static double c0[M][P];
    static double c1[M][P];
    std::fill_n(&a[0][0], M * N, 1.0);
    std::fill_n(&b[0][0], N * P, 1.0);
    std::fill_n(&c0[0][0], M * P, 0.0);
    naive_matmul(a, b, c0);
    std::fill_n(&a[0][0], M * N, 1.0);
    std::fill_n(&b[0][0], N * P, 1.0);
    std::fill_n(&c1[0][0], M * P, 0.0);
    improved_matmul(a, b, c1);
}
```

- each row in table corresponds to function

- columns in table have following meanings:

- % time: percentage of total running time of program used by this function

- cumulative seconds: running sum of number of seconds accounted for by this function and those listed above it

- self seconds: number of seconds accounted for by this function alone (i.e., excluding descendants)

- calls: number of times this function was invoked if function is profiled, blank otherwise

- self ms/call: average number of milliseconds spent in this function per call (excluding descendants) if function is profiled, blank otherwise

- total ms/call: average number of milliseconds spent in this function and its descendants per call if function is profiled, blank otherwise

- name: name of function

- entries in table sorted first by self seconds and then by function name
