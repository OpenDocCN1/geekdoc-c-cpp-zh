

![](img/3bb2d26f75394d1c5a3c31f11b290faf_894_0.png)

上一行: 0 1 4 2 2 2 2 2 2 3 3 3 3
变换: 0 4 42 45 52 52 52 52 55 55 55 55 55
扫描: 0 1 2 → 3 → 3 → 3 → 3 → 3 → 3 → 4 → 4 → 4

**图 10.4** 用于图 10.3 中的 _H_ 矩阵的带阴影的第五行的计算，采用两步过程，涉及变换和扫描。箭头显示数据依赖关系，粗体文本突出显示第二步影响的单元格。

## 清单 10.16: Smith–Waterman DNA 序列比对算法的 Thrust 实现

```cpp
// File : dna.cu
...
#include <thrust/transform.h>
#include <thrust/scan.h>
#include <thrust/fill.h>
#include <thrust/iterator/counting_iterator.h>
#include <thrust/functional.h>
#include <thrust/functional.h>
#include <thrust/functional.h>
using namespace std;

struct Phase1_func
{
    thrust::device_ptr<char> s;
    char t; // T single character used here
    thrust::device_ptr<int> prev;
    Phase1_func(thrust::device_ptr<char> s, char t, thrust::device_ptr<int> prev) : s(s), t(t), prev(prev) {}

    // just finds the maximum that can be obtained from
    // the two cells from the previous iteration
    __host__ __device__ int operator()(int j) const
    {
        int max = prev[j];

        int tmp = prev[j - 1];

        if (s[j] == T)
            tmp++;

        if (max < tmp)
            max = tmp;
    }
}

31      return max;
32  }
33
34  //:
35  //**********************************************************************
36  int
37  main( )
38  {
39      char *S = "GAATTCAGTA";    // sample data
40      char *t = "GGATCGA";
41      int N = strlen(S);
42      int M = strlen(t);
43
44      // allocate and initialize the equivalent of 2 N+1-length vectors
45      // [0] is used to hold at the end of each iteration, the last
46      // computed row of the matrix
47      thrust::device_vector<int> H[2];
48      H[0].resize(N + 1);
49      H[1].resize(N + 1);
50      thrust::fill(H[0].begin(), H[0].end(), 0);
51
52      // transfer the big DNA strand to the device
53      thrust::device_vector<char> d_S(N);
54      thrust::copy(S, S + N, d_S.begin());
55
56      thrust::counting_iterator<int> c0(1);
57      thrust::counting_iterator<int> c1(N + 1);
58
59      // calculate the rows, one-by-one
60      for (int j = 0; j < M; j++)
61      {
62          char oneChar = t[j];
63          // first phase using the previous row in the matrix
64          thrust::transform(c0, c1, H[1].begin() + 1, Phase1_func(
65              d_S.data(), oneChar, H[0].data()));
66
67          // second phase using the current row in the matrix
68          thrust::inclusive_scan(H[1].begin() + 1, H[1].end(), H[0].begin() + 1, thrust::maximum<int>());
69      }
70
71      cout << "Best matching score is " << H[0][N] << endl;
72      return 0;
73  }
```

上述程序使用三个设备向量来便于计算最优得分：两个向量表示连续的 H 矩阵行，另一个用于保存其中一个 DNA 序列（d_S）。H[0] 向量用于保存上一次计算的结果（或使用的第一行，在第 50 行初始化为零），而 H[1] 向量用于保存第 64 行变换步骤的中间结果。

公式 (10.8) 的 Thrust 实现取决于用于该任务的函子（定义在第 11–34 行）满足以下条件：

- 函子生成 H[1] 向量的每个元素时，必须知晓该元素在向量/矩阵行中的位置 i，以便能够定位前一个向量 H[0][i] 和 H[0][i-1] 中的两个对应元素。
- 函子还应知晓为矩阵列“标记”的 DNA 序列以及“标记”行的第二个 DNA 序列的元素（参见图 10.4 中的插图）。

所有必要数据（包括前一个向量 H[0]）都传递给函子的构造函数（第 64 行）。位置信息通过对表示索引范围 [0, N] 的整数序列应用变换来传递。范围限制由在第 56 和 57 行定义的两个 counting_iterator 对象 c0 和 c1 表示。

最后，公式 (10.8) 表达的计算的第二步由第 67 行的 inclusive_scan 算法执行。使用 H[1] 向量作为输入和 H[0] 向量作为输出，使我们能够逐行执行计算，同时尽量减少设备内存需求。

但是，如果需要实际的最优比对，则必须将整个矩阵 H 保存在内存中。最优比对（或至少其中一个，因为通常可能存在多个）可以通过在应用公式 (10.5) 时回溯所采取的步骤来计算，从矩阵的 H[M][N] 元素开始，一直到顶行或左列。图 10.5 显示了如何为图 10.3 的示例提取最优比对。

在本节中，我们不涉及获取比对的问题。但是，清单 10.17 显示了如何通过 thrust::transform_inclusive_scan 算法融合行计算的两个阶段来获取整个矩阵（参见下面的第 63–66 行）：

## 清单 10.17: 采用合并变换-扫描算法形式的核融合的 Smith–Waterman DNA 序列比对算法的 Thrust 实现

```cpp
1 // File : dna_fusion.cu
2
3 #include <thrust/transform_scan.h>
4 #include <thrust/sequence.h>
5 #include <thrust/fill.h>
6 #include <thrust/iterator/counting_iterator.h>
7 #include <thrust/functional.h>
8
9 using namespace std;
10
11 ////////////////////////////////////////////////////////////////////////////
12
13 template < typename D >
14 struct Pass1_funct
15 {
16     thrust::device_ptr<char> s;
17     char T; // T single character used here
18     thrust::device_ptr<D> prev;
19
20     Pass1_funct(thrust::device_ptr<char> s, char t, thrust::device_ptr<D> p0) : s(s), T(t), prev(p0) {
21     // just finds the maximum that can be obtained from
22     // the two cells from the previous iteration
23     __host__ __device__ D operator()(const D &j) const
24     {
25     D max = prev[j];
26     // optimized check that avoids path divergence
27     D tmp = prev[j - 1] + (s[j - 1] == T);
28     if (max < tmp) max = tmp;
29     return max;
30     }
31     };
32     ******************************************************************
33     int main()
34     {
35     char *s = "GAATTCAGTTA"; // sample data
36     char *t = "GGATCGA";
37     int N = strlen(s);
38     int M = strlen(t);
39     // allocate and initialize the equivalent of a (M+1)x(N+1) matrix
44     thrust::device_vector<int> H[M + 1];
45     thrust::device_vector<int> aux;
46     for (int i = 0; i < M + 1; i++)
47     H[i].resize(N + 1);
49     thrust::fill(H[0].begin(), H[0].end(), 0);
50     for (int j = 1; j < N + 1; j++)
51     H[0][j] = 0;
53     // transfer to the device the big DNA strand
54     thrust::device_vector<char> d_s(N);
55     thrust::copy(s, s + N, d_s.begin());
57     thrust::counting_iterator<int> c(1);
58     // fill-in the DP table, row-by-row
59     for (int j = 1; j < M + 1; j++)
60     {
61     char oneOff = t[j - 1];
62     thrust::transform_inclusive_scan(c, c + N,
63     H[j].begin() + 1,
64     Pass1_funct<int>(d_s.data(), oneOff, H[j - 1].data()),
65     thrust::maximum<int>());
66     }
67     cout << "Best matching score is " << H[M][N] << endl;
68     return 0;
69     }
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_898_0.png)

**图 10.5** 图 10.3 示例中使用的两个 DNA 序列的最优比对计算。计算基于蓝色阴影（印刷版中为深灰色）单元格，从左上角向右下角矩阵推进。每个矩阵下方显示了截至该点计算出的比对。

在遵循上述段落中阐述的执行变换步骤的一元函子（结构 Pass1_funct，定义在第 12–33 行）构建的相同准则的同时，清单 10.17 的主要区别在于对 Pass1_funct 使用模板语法。Thrust 库为使用 thrust::transform_inclusive_scan 算法而强制要求此语法，尽管

