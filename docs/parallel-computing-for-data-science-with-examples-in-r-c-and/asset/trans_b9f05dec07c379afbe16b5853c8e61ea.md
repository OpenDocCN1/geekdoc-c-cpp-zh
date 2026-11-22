

希望计算前缀和扫描，即累积和。假设我们有三个线程。我们将数据分成三个部分，

```
2 25 26 8 | 50 3 1 11 | 7 9 29 10
```

然后对每个部分应用扫描：

```
2 27 53 61 | 50 53 54 65 | 7 16 45 55
```

但我们仍然没有整个数组的扫描。例如，那个 50 应该是 61+50 = 111，而 53 应该是 61+53 = 114。换句话说，61 必须加到第二部分 (50,53,54,65) 上，而 61+65 = 126 必须加到第三部分 (7,16,45,55) 上。这就是最后一步，得到

```
2 27 53 61 | 111 114 115 126 | 133 142 171 181
```

## 11.4 并行前缀扫描的实现

上述伪代码易于实现，我们确实将在下面的示例中这样做。但值得注意的是，并行前缀扫描已经在各种库中实现，包括：

- MPI 标准实际上包含内置的并行前缀函数，MPI_Scan()。为 ⊗ 运算符提供了多种选择，例如最大值、最小值、求和和乘积。

- CUDA 或 OpenMP/TBB 的 Thrust 库包含 inclusive_scan() 和 exclusive_scan() 函数。我们将在第 11.6 节中看到一个示例。

- TBB 本身提供 parallel_scan() 函数。

- CUDPP (CUDA 数据并行原语库) 包包含用于排序和其他操作的 CUDA 函数，其中许多基于并行扫描。

其中一些相当复杂，但提供了广泛的通用性。

请注意，前缀扫描通常是 O(n) 操作。因此，第 2.9 节的讨论表明，通信开销可能是一个大问题。库的可用性并不一定意味着它们在您的应用程序或平台上能很好地工作。

## 11.5 使用 OpenMP 的并行 cumsum()

在这里，我们将编写 C++ 代码，使用 OpenMP 进行累积和的并行计算。该代码将通过 Rcpp 从 R 调用。

```
// parallel analog of cumsum(), using OMP

#include <Rcpp.h>
#include <omp.h>

// input vector x, number of desired threads nth
RcppExport SEXP ompcumsum(SEXP x, SEXP nth)
{
    Rcpp::NumericVector xa(x);
    int nx = xa.size();

    // cumulative sums vector
    double csms[nx];

    // set number of threads, and allocate adjustment
    // values vector; INTEGER is a SEXP construct
    int nthreads = INTEGER(nth)[0];
    omp_set_num_threads(nthreads);
    // space to store the block endpoint sums
    double adj[nthreads - 1];

    int chunksize = nx / nthreads;

    // output vector
    Rcpp::NumericVector csout(nx);

#pragma omp parallel
{
    int me = omp_get_thread_num();
    int mystart = me * chunksize;
    int myend = mystart + chunksize - 1;
    if (me == nthreads-1) myend = nx - 1;
    int i;

    // do cumulative sums for my chunk
    double sum = 0;
    for (i = mystart; i <= myend; i++) {
        sum += xa[i];
        csms[i] = sum;
    }
    // find adjustment values
    //
    // first, make sure all the chunk cumsum
    // are ready
    //#pragma omp barrier
    // only one thread need compute and
    // accumulate the right-hand endpoints
    #pragma omp single
    {
        adj[0] = csms[chunksize - 1];
        if (nthreads > 2)
            for (i = 1; i < nthreads - 1; i++) {
                adj[i] = adj[i - 1] + csms[(i + 1)*chunksize - 1];
            }
    }
    // implied barrier at the end of any
    // 'single' pragma

    // do my adjustments
    double myadj;
    if (me == 0) myadj = 0;
    else myadj = adj[me - 1];
    for (i = mystart; i <= myend; i++)
        csout[i] = csms[i] + myadj;
}
// implied barrier at the end of any
// 'parallel' pragma
return csout;
}
```

该代码是我们之前学习的 OpenMP 原则的直接应用。编译和运行如第 5.5.5 节所示。请注意，在 R 调用中必须为 nth 使用 as.integer()，例如：

```
.Call("ompcumsum", x, as.integer(2))
```

### 11.5.1 栈大小限制

在上述代码中，考虑那些看似无害的行，

```
double csms[nx];
...
Rcpp :: NumericVector csout(nx);
```

回顾第 4.1.2 节的讨论，关于局部变量通常如何存储在内存中：每个线程被分配称为栈的内存空间，线程的局部变量存储在其中。在上面的示例中，csms 和 csout 就是这样的变量。

这意味着操作系统通常会限制栈的大小。由于我们的累积和代码通常将在非常大的向量上运行（否则串行版本 R 的 cumsum() 就足够快了），我们存在耗尽栈空间的风险，导致执行错误。

典型的操作系统允许您以各种方式更改默认栈大小。这将在下一节中完成。然而，这引发了一个问题：我们是否想遵循 R 不产生副作用的基本哲学。在我们的设置中，如果我们愿意违反这条非正式规则，我们可以编写上述代码，使 csout 成为 opmcumsum() 的参数之一，而不是其返回值。只要我们的实际 csout 是顶级变量，即在 > 命令行级别设置，它就不会在栈上，因此不会导致栈问题。

### 11.5.2 让我们试一下

我从 C shell 运行了这段代码，首先设置了超过 40 亿字节的大栈空间，以容纳对长度为 5 亿的数组进行累积和计算：

```
% limit stacksize 4000m
```

在 bash shell 中，我会使用 ulimit，例如

```
% ulimit -s 4000000
```

或者，在任何系统上，我都可以将栈大小设置为 gcc 的参数之一。

我在本书前言中描述的 16 核机器上尝试了 2 到 16 个核心，每次相隔 2 个。为了减少采样变化，我在每个核心数值下执行了

![](img/190ef0eade46da319b6cb80785075a77_266_0.png)

图 11.1: OMP 累积和运行时间

三次运行。结果如图 11.1 所示。

对于这个特定的样本大小，增加更多核心大约在 8 个核心时提高速度，之后没有改善。

相比之下，R 的 cumsum() 在三次运行中的中位时间为 10.553。因此，即使是 2 个核心也产生了超过 2 倍的加速比，反映了我们纯粹在 C++ 级别工作的事实。

## 11.6 示例：移动平均

移动平均定义如下。给定输入 $x_1, ..., x_n$ 和窗口宽度 $w$，输出为 $a_w, ..., a_n$，其中

```
a_i = \frac{x_{i-w+1} + ... + x_i}{w} (11.19)
```

目标是在时间 i（i = w, ..., n）时回答“最近的趋势是什么？”这个问题。

### 11.6.1 Rth 代码

Rth 包含函数 rthma() 以并行方式计算移动平均，使用从 Thrust 示例包改编的算法。以下是 C++ 代码，即文件 rthma.cpp 的内容：

```
// Rth interface to Thrust moving-average example ,
// // simple_moving_average.cu in
// github.com/thrust/thrust/blob/master/examples/
// C++ code adapted from example in Thrust docs

#include <thrust/device_vector.h>
#include <thrust/scan.h>
#include <thrust/transform.h>
#include <thrust/functional.h>
#include <thrust/sequence.h>
#include <Rcpp.h>
#include "backend.h" // from Rth

// update function , to calculate current moving
// average value from the previous one
struct minus_and_divide :
public thrust :: binary_function<double , double ,
double >
{
double w;
minus_and_divide(double w) : w(w) {}
__host__ __device__
double operator ()(const double& a,
const double& b) const
{
return (a - b) / w;
}};

// computes moving averages from x of window width w
RcppExport SEXP rthma(SEXP x, SEXP w, SEXP nthreads)
{
Rcpp :: NumericVector xa(x);
int wa = INTEGER(w)[0];

#if RTH_OMP
omp_set_num_threads(INTEGER(nthreads));
#elif RTH_TBB
	bb::task_scheduler_init init(INTEGER(nthreads));
#endif

// set up device vector and copy xa to it
thrust::device_vector<double> dx(xa.begin(),
	xa.end());

int xas = xa.size();
if (xas < wa)
	return 0;

// allocate device storage for cumulative sums,
// and compute them
thrust::device_vector<double>
	csums(xa.size() + 1);
thrust::exclusive_scan(dx.begin(), dx.end(),
	csums.begin());
// need one more sum at (actually past) the end
csums[xas] = xa[xas - 1] + csums[xas - 1];

// compute moving averages from cumulative sums
Rcpp::NumericVector xb(xas - wa + 1);
thrust::transform(csums.begin() + wa, csums.end(),
	csums.begin(), xb.begin(),
	minus_and_divide<double>(wa));

return xb;
}
```

### 11.6.2 算法

同样以 $x_i$ 作为输入，它首先使用 Thrust 函数 `exclusive_scan()` 计算累积和 $c_i$：

```
thrust :: exclusive_scan(dx.begin(), dx.end(),
	csums.begin());
```

