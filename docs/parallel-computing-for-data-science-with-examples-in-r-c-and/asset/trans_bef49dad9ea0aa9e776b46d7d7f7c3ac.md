

```c
me = omp_get_thread_num();
mymaxval = -1;
#pragma omp for
    for (perstart = 0; perstart <= nx-k;
         perstart++) {
        for (perlen = k; perlen <= nx - perstart;
             perlen++) {
            perend = perstart+perlen-1;
            if (perlen == k)
                xbar = mean(x,perstart,perend);
            else {
                // update the old mean
                pll = perlen - 1;
                xbar =
                    (pll * xbar + x[perend]) / perlen;
            }
            if (xbar > mymaxval) {
                mymaxval = xbar;
                mystartmax = perstart;
                myendmax = perend;
            }
        }
    }
#pragma omp critical
    {
        if (mymaxval > *maxval) {
            *maxval = mymaxval;
            *startmax = mystartmax;
            *endmax = myendmax;
        }
    }
}
```

```c
// here's our test code
int main(int argc, char **argv)
{
    int startmax, endmax;
    double maxval;
    double *x;

    int k = atoi(argv[1]);
    int i,nx;
    nx = atoi(argv[2]); // length of x
    x = malloc(nx*sizeof(double));
    for (i = 0; i < nx; i++)
        x[i] = rand() / (double) RAND_MAX;
    double starttime, endtime;
    starttime = omp_get_wtime();
    // parallel
    burst(nx,x,k,&startmax,&endmax,&maxval);
    // back to single thread
    endtime = omp_get_wtime();
    printf(" elapsed time: %f\n",endtime-starttime);
    printf("%d %d %f\n",startmax,endmax,maxval);
    if (nx < 25) {
        for (i = 0; i < nx; i++) printf("%f ",x[i]);
        printf("\n");
    }
}
```

## 5.2.2 编译与运行

确实需要指示编译器正在使用 OpenMP。例如在 Linux 上，我通过命令 `% gcc -g -o burst Burst.c -fopenmp -lgomp` 编译了代码。

这里我指示编译器 gcc 处理我的 C 源文件 Burst.c，生成可执行文件 burst。我指定 `-fopenmp` 来提醒编译器我正在使用 OpenMP pragma，并链接 OpenMP 运行时库 gomp。出于调试目的，我包含了标志 `-g`。

同样要注意的是，代码中有一个对应的包含文件行，用于包含 OpenMP 定义：

```c
#include <omp.h>
```

下面是 k = 10 和 n = 2500 的示例运行：

```
% burst 3 10
elapsed time: 0.000626
2 4 0.831062
0.840188 0.394383 0.783099 0.798440 0.911647 0.197551
0.335223 0.768230 0.277775 0.553970
```

## 5.2.3 分析

现在，来看看 burst()：

```c
void burst(double *x, int nx, int k,
           int *startmax, int *endmax, double *maxval)
{
    int nth; // number of threads
    #pragma omp parallel
    { int perstart, // START OF PARALLEL BLOCK
        perlen, // period length
    ...
    ...
    ...
        *startmax = mystartmax;
        *endmax = myendmax;
    } }
} // END OF PARALLEL BLOCK
```

这才是 OpenMP 的核心所在。注意这个 pragma：

```c
#pragma omp parallel
```

这条指示编译器的指令会启动一组线程。每个线程都将执行随后的代码块，2 关于局部变量有一些规则：

考虑变量 nth。3 它是 burst() 的局部变量，但重要的是它位于线程执行的代码块之外。这意味着，从线程的角度来看，nth 实际上是全局的，该变量由所有线程共享。如果一个线程更改了该变量的值，其他线程在读取 nth 时会看到新值。

相比之下，perstart 在线程代码块内部声明。这意味着每个线程都有自己的 perstart，与其他线程完全独立；该变量不共享。

共享内存编程，按定义，需要共享变量。在线程编程中，所有全局变量都是共享的，但上述作用域规则使程序员能够将一些非全局变量也指定为共享。（OpenMP 还有其他用于此目的的选项，此处不予介绍。）

让我们看看下一个 pragma：

```c
#pragma omp single
{
  nth = omp_get_num_threads();
}
```

**single** pragma 指示一个线程（最先到达该行的线程）将执行下一个代码块，而其他线程等待。在此例中，我们只是设置 **nth**，即线程数量，由于该变量是共享的，只需一个线程来设置它。

如前所述，其他线程将等待执行该 **single** 块的线程。换句话说，块之后有一个隐式屏障。事实上，OpenMP 在所有 **parallel**、**for** 和 **sections** pragma 块之后插入不可见的屏障。在某些情况下，程序员知道这样的屏障是不必要的，可以使用 **nowait** 子句指示 OpenMP 在块之后不插入屏障：

```c
#pragma omp for nowait
```

当然，程序员可能需要在代码的各个位置插入自己的屏障。OpenMP **barrier** pragma 可用于此目的。

和往常一样，我们需要每个线程知道自己的 ID 编号：

```c
me = omp_get_thread_num();
```

再次注意，**me** 是在 **parallel** pragma 块**内部**声明的，因此每个线程都会有一个不同的、独立的该变量副本——这当然正是我们需要的。

与我们之前的大多数示例不同，这里的代码并没有将数据分成块。相反，工作负载以不同的方式分配给线程。具体做法如下。看看嵌套循环，

```c
for (perstart = 0; perstart <= nx-k; perstart++) {
  for (perlen = k; perlen <= nx - perstart; perlen++) {
```

外层循环遍历突发周期的所有可能起始点，而内层循环遍历周期的所有可能长度。在线程之间分配工作的一种自然方式是并行化外层循环。**for** pragma 正好做到了这一点：

```c
#pragma omp for
for (perstart = 0; perstart <= nx-k; perstart++) {
```

这个 pragma 表示，随后的 **for** 循环的迭代将在线程之间分配。每个线程将处理一组独立的迭代，从而并行完成循环的工作。（显然，一个要求是迭代必须相互独立。）一个线程将处理一些 **perstart** 的值，第二个线程将处理其他一些值，依此类推。

请注意，我们事先不知道哪些线程将处理哪些循环迭代。我们将在下面详细说明这一点，但关键是 OpenMP 代码会进行一些分区，从而并行化计算。当然，如果 **for** pragma 不在 **parallel** 块内部，则是没有意义的，因为没有线程可以分配迭代。

我们在这里设置的方式下，内层循环，

```c
for (perlen = k; perlen <= nx - perstart; perlen++) {
```

的工作不会在线程之间分区。对于任何给定的 **perstart** 值，所有 **perlen** 值都将由同一个线程处理。

因此，每个线程将跟踪自己的记录值，即迄今找到的最大突发的位置和值。最后，每个线程都需要更新总体记录值，代码如下：

```c
if (mymaxval > *maxval) {
	*maxval = mymaxval;
	*startmax = mystartmax;
	*endmax = myendmax;
}
```

这是一个临界区，代码必须原子执行。如果我们直接使用线程接口库进行编程，需要声明一个锁变量并在函数 **burst()** 开头初始化锁，然后在临界区前后立即加锁和解锁。相比之下，使用 OpenMP 程序员的生活要轻松得多：只需插入一个 OpenMP **critical** pragma：

```c
#pragma omp critical
{
    if (mymaxval > *maxval) {
        *maxval = mymaxval;
        *startmax = mystartmax;
        *endmax = myendmax;
    }
}
```

## 5.2.4 关于线程调度的注意事项

在第 5.2.3 节中，关于代码

```c
#pragma omp parallel
```

曾经说过：“这条指示编译器的指令会启动一组线程。”这听起来无害，但它究竟意味着什么？它只是说线程将被创建。它们现在将出现在操作系统的进程表中，处于就绪状态（第 2.6 节）——换句话说，它们不一定真的正在运行。

线程开始运行的顺序是随机的、不可预测的。牢记这一点非常重要，因为如果忽略这一点，可能会发生微妙且难以修复的错误。

## 5.2.5 设置线程数量

可以在执行前或执行期间设置线程数量。对于前者，可以设置 OMP_NUM_THREADS 环境变量，例如：

```bash
export OMP_NUM_THREADS=8
```

以在类 Unix 系统的 bash shell 中指定 8 个线程。要以编程方式实现此目的，请使用 omp_set_num_threads()。

从技术上讲，这些只是指定了使用的线程数量的上限。OpenMP 运行时系统可能会选择用较小的数字覆盖指定的值。可以通过以下方式禁用此行为：

```c
omp_set_dynamic(0)
```

