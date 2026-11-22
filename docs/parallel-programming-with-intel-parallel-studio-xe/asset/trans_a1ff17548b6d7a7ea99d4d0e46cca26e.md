

c[4][3] = a[4][3] + b[6][5];
c[4][4] = a[4][4] + b[6][6];

## 赋值运算符

赋值运算符 (=) 将右侧的每个元素并行应用到左侧的每个元素。例如：

```c
a[:][:] = b[:][2][:] + c;
e[:] = d;
```

第一个示例的等效代码如下（假设数组声明为 a[3][3] 和 b[3][3][3]）：

```c
a[0][0] = b[0][2][0] + c;
a[0][1] = b[0][2][1] + c;
a[0][2] = b[0][2][2] + c;
a[1][0] = b[1][2][0] + c;
a[1][1] = b[1][2][1] + c;
a[1][2] = b[1][2][2] + c;
a[2][0] = b[2][2][0] + c;
a[2][1] = b[2][2][1] + c;
a[2][2] = b[2][2][2] + c;
```

在第二个示例中，d 的值被赋给数组 e[] 的每个元素。

## 归约器

归约器使用九个归约函数之一（或使用您自己定义的用户函数）来累积数组中的所有值。提供的九个归约函数如下：

- __sec_reduce_add — 对值求和
- __sec_reduce_mul — 对值求积
- __sec_reduce_all_zero — 测试所有元素是否为零
- __sec_reduce_all_nonzero — 测试所有元素是否都非零
- __sec_reduce_any_nonzero — 测试是否有任何元素非零
- __sec_reduce_max — 确定最大值
- __sec_reduce_min — 确定最小值
- __sec_reduce_max_ind — 确定具有最大值的元素的索引
- __sec_reduce_min_ind — 确定具有最小值的元素的索引

以下是使用 __sec_reduce_add 归约器的示例：

```c
// add all elements using a reducer
int sum = __sec_reduce_add(c[:]);
```

```c
// add all elements using a loop
int sum = 0; for(int i = 0;i < sizeof(c);i++) { sum += c[i]; }
```

在第一行代码中，使用归约器 `__sec_reduce_add` 将 `c[]` 的每个元素相加。在第二行中，使用循环执行相同的操作。

## 元素函数

元素函数是用户定义的函数，可用于对数组的每个元素进行操作。编写函数的三个步骤如下：

- 1. 使用标量运算编写函数。对可包含的代码类型存在限制。具体而言，您 _不得_ 包含循环、`switch` 语句、`goto`、`setjmp`、`longjmp`、函数调用（除其他元素函数或数学库内置函数外）、对 `struct` 的操作（选择除外）、`cilk_spawn`、数组表示法或 C++ 异常。
- 2. 使用 `__declspec(vector)` 装饰函数名。作为一个有趣的旁注，您可以通过使用 `processor(cpuid)` 子句使函数特定。
- 3. 使用向量参数调用函数。

在以下代码片段中，`mult2` 函数应用于数组 `A` 的每个元素。在优化级别 `/O1` 及以上，编译器为该示例生成向量化代码。

```c
int __declspec(vector) mult2(int i) { return i * 2; }

int main()
{
    int A[100];
    A[i] = 1;
    for (int i = 0 ; i < 100; i++)
        mult2(A[i]);
}
```

## 在示例应用程序中使用数组表示法

使用数组表示法最明显的地方是在第 4.c 章中的矩阵乘法。清单 4-3 首先显示原始代码，然后显示新版本。

### 清单 4-3：在矩阵乘法中使用数组表示法

```c
/* ORIGINAL VERSION */
void MatrixMul(double a[N][N], double b[N][N], double c[N][N])
{
    int i, j, k;
    for (i=0; i<N; i++ )
        for (j=0; j<N; j++ )
            for (k=0; k<N; k++ )
                c[i][j] += a[i][k] * b[k][j];
        }
    }
}
```

### 清单 4-3（续）

### 使用数组表示法的版本

```c
void MatrixMul(double a[N][N], double b[N][N], double c[N][N])
{
    int i,j;
    for (i=0; i<N; i++) {
        for (j=0; j<N; j++) {
            c[i][j] += a[i][j] * b[i][j];
        }
    }
}
```

代码片段 Chapter4+v4.3.c

使用 /S 选项构建应用程序，您可以检查汇编代码并确认代码已被向量化。以下代码片段中的高亮行使用打包乘双精度和打包加双精度指令（由指令名称中的 p 和 d 指示）。请记住，打包指令正在执行 SIMD 操作。

```
movsd   xmm1, QWORD PTR [r14+r13*8]    ;14.31
movd    xmm0, QWORD PTR [r8]           ;14.10
movhpd  xmm0, QWORD PTR [r8+8]         ;14.10
unpcklpd xmm1, xmm0                    ;14.31
mulpd   xmm1, xmm0                     ;14.31
movapd  xmm2, QWORD PTR [rdi+r9*8]     ;14.10
movhpd  xmm2, QWORD PTR [r8+di+r9*8]   ;14.10
addpd   xmm2, xmm1                     ;14.10
```

## 手动 CPU 调度：编写您自己的 CPU 特定代码

偶尔，开发人员希望编写可以手动调度的自己的 CPU 特定代码。Intel 编译器提供两个函数来实现此目的：

- __declspec(cpu_dispatch(cpuid,cpuid...))
- __declspec(cpu_specific(cpuid))

清单 4-4 给出了一个示例。首先，您应该声明一个空函数（第 3 和 4 行），该函数必须列出 __declspec 语句中要使用的所有不同 CPUID。表 4-11 显示了有效的 CPUID。

### 表 4-11：手动调度的 CPUID 参数

| 参数 | 架构 |
| :--- | :--- |
| core_2nd_gen_avx | Intel AVX |
| core_aes_pclmulqdq | AES |
| core_i7_sse4_2 | SSE4.2 |
| atom | Intel Atom processors |
| core_2_duo_sse4_1 | SSE4.1 |
| core_2_duo_sse3 | SSE3 |
| pentium_4_sse3 | SSE3 |
| pentium_4 | Pentium 4 |
| pentium_m | Pentium M |
| pentium_iii | Pentium III |
| generic | 其他 IA-32 或 Intel 64（Intel 和非 Intel） |

空函数列表中声明的每个 CPUID 都需要有其自己的 CPU 特定函数，如第 7 行和第 10 行所示。如果函数具有返回类型而不是 void 函数，代码也可以工作。请注意，除了 generic 之外，所有 CPUID 都是 Intel 特定的。

```
1: #include <stdio.h>
2: // need to create specific function versions
3: __declspec(cpu_dispatch(generic, future_cpu_16))
4: void dispatch_func() {};
5:
6: __declspec(cpu_specific(generic))
7: void dispatch_func() { printf("Generic \n"); }
8:
9: __declspec(cpu_specific(future_cpu_16))
10: void dispatch_func() { printf("AVX\n"); }
11:
12: int main()
13: {
14:dispatch_func();
15: return 0;
16: }
```

## 源代码

清单 4-5 包含本章中使用的示例应用程序的源代码。代码的编写方式使得本章中使用的不同编译器优化“产生影响”。如前所述，该代码不是编写良好优化代码的示例；事实上，部分代码相当做作和人为。

```c
// Example Chapter 4 example program
#include <stdio.h>
#include <stdlib.h>
#include "chapter4.h"

void MatrixMul(double a[N][N], double b[N][N], double c[N][N])
{
    int i,j,k;
    for (i=0; i<N; i++) {
        for (j=0; j<N; j++) {
            for (k=0; k<N; k++) {
                c[i][j] += a[i][k] * b[k][j];
            }
        }
    }
}

// ***************************************************************

int main( int argc, char * argv[] )
{
    int i,j,k,l,m;
    long int sum;
    double ret, total;
    int denominator = 2;
    double starttime, elapsedtime;
    double *a,*b,*c;

// ---------------------------------------------------------------
    m = 2;

    if(argc == 2)
        denominator = atoi(argv[1]);

    // allocate memory for the matrices
    a = (double *)malloc(sizeof (double) * N * N);
    if(!a) { printf("malloc a failed!\n"); exit(999); }

    b = (double *)malloc(sizeof (double) * N * N);
    if(!b) { printf("malloc b failed!\n"); exit(999); }

    c = (double *)malloc(sizeof (double) * N * N);
    if(!c) { printf("malloc c failed!\n"); exit(999); }

    // repeat experiment six times
    for (l=0; l<6; l++) {
        // get starting time
        starttime = wtime();

        // initialize matrix a
sum = Work(total,a);
// initialize matrix b;
for (i = 0; i < N; i++) {
    for (j=0; j<N; j++) {
        for (k=0;k<DENOM_LOOP;k++) {
            sum += m/denominator;
        }
        b[N*i + j] = sum;
    }
}
// do the matrix multiply
MatrixMul( (double (*)[N])a, (double (*)[N])b, (double (*)[N])c);
// get ending and use it to determine elapsed time
elapsedtime = wtime() - starttime;
// report elapsed time
printf("Time Elapsed %03f Secs Total=%lf Check Sum = %ld\n",
    elapsedtime, total, sum );
// return a value from matrix c
// just here to make sure matrix calc doesn't get optimized away.
return (int)c[100];
}
//**********************************************************
```

### work.c

```c
#include "chapter4.h"
#include <math.h>
long int Work(double *total,double a[])
{
    long int i,j,sum;
    double sumx, sumy;
    sum = 0;
    *total = 0.0;
    for (i=0;i<N;i++) {
        for (j=0;j<N;j++) {
            sum += 1;
            // Calculate first Arithmetic series
            sumx= Series1(j);
            // Calculate second Arithmetic series
            sumy= Series2(j);
            // initialize the array
            if (sumx > 0.0 )*total = *total + 1.0 / sqrt( sumx );
            if ( sumy > 0.0 )*total = *total + 1.0 / sqrt( sumy );
            a[N*i+j] = *total;
```

