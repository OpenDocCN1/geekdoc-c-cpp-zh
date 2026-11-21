

![](img/3bb2d26f75394d1c5a3c31f11b290faf_346_0.png)

图 5.22 三个进程关联的文件类型和视图示例，如清单 5.28 所示，用于实现文件数据的循环块分布。

```cpp
vector<int> data;
int temp[BLOCKSIZE];

MPI_Offset filesize;
MPI_File_get_size(f, &filesize); // get size in bytes
filesize /= sizeof(int); // convert size in number of items
int pos = rank * BLOCKSIZE; // initial file position per process
while (pos < filesize)
{
    MPI_File_read(f, temp, 1, filetype, &status);
    int cnt;
    MPI_Get_count(&status, filetype, &cnt);
    pos += BLOCKSIZE * n;
    for (int i = 0; i < cnt * BLOCKSIZE; i++)
        data.push_back(temp[i]);
}
MPI_File_close(&f);
sleep(rank);
for (int i = 0; i < 30; i++)
    cout << rank << " read " << data.size() << " numbers." << endl;
cout << data[0] << " ";
cout << "... Last one is : " << data[data.size() - 1];
cout << endl;
MPI_Finalize();
```

pos 变量在第 36 行定义，在第 43 行更新，用于跟踪文件指针，以便第 37–46 行的循环在所有数据读取完毕时终止。数据先临时读入 temp 数组，然后再追加到 data 向量的末尾。status 变量让我们能够知道读取的项目准确数量（第 41 行），该数量通常应等于 1。

在包含 0 到 9999 序列的 10,000 个整数的文件上运行清单 5.28 的程序，将产生以下输出：

```
$ mpirun -np 3 ./viewExample data
0 read 3340 numbers.
0 1 2 3 4 5 6 7 8 9 30 31 32 33 34 35 36 37 38 39 60 61 62 63 64 65 66 67 68 69 .... Last one is: 9999
1 read 3330 numbers.
10 11 12 13 14 15 16 17 18 19 40 41 42 43 44 45 46 47 48 49 70 71 72 73 74 75 76 77 78 79 .... Last one is: 9979
2 read 3330 numbers.
20 21 22 23 24 25 26 27 28 29 50 51 52 53 54 55 56 57 58 59 80 81 82 83 84 85 86 87 88 89 .... Last one is: 9989
```

## 5.19 将 MPI 进程与线程结合

MPI 主要关注通信，尽管它也提供了动态进程创建的手段。然而，在多核系统上，生成多个线程通常比生成单个 MPI 进程（及其额外的内存和管理开销）更可取。在 MPI 程序中使用线程时，唯一可能的缺点是，只有一个线程可以访问 MPI 进行通信。这与函数线程安全无关，而是因为 MPI 标识/排名进程，因此无法寻址单个线程。

本节讨论从每个 MPI 进程部署多个线程所需的设置。生成机制本身并无特殊之处。可以使用多种库，包括 pthreads、Qt 线程或 C++11 线程。挑战在于正确编译和链接可执行文件，这一过程因 mpiCC/mpicc/mpic++ 实际上是编译器前端（向开发者隐藏了大部分编译内部工作细节）而变得有些复杂。

归根结底，mpiCC/mpicc/mpic++ 只是使用适当的开关调用 C/C++ 编译器，以便在编译期间查找头文件，并查找和链接 MPI 库。集成 MPI 和线程的一种简单方法是创建 makefile 或修改项目（.pro）文件，使所有编译器和链接器调用都通过 mpiCC/mpicc/mpic++/mpicxx 程序处理。这样一来，开发者无需担心 MPI 特定的包含文件和库文件位置及/或开关。11

清单 5.29 给出了一个简单程序，演示了 C++11 线程和 MPI 进程的用法，其中每个进程生成的线程数量等于可用内核的数量。进程可以通过 POSIX 函数 `sysconf` 查询可用内核的数量，该函数根据传递给它的参数返回运行时系统配置信息。在我们的例子中，参数是 `_SC_NPROCESSORS_ONLN`。

### 清单 5.29：生成 C++11 线程的 MPI 程序示例。

```cpp
// File : mpiAndThreads.cpp
...
MPI_Init(&argc, &argv);
int rank, N;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &N);
int numThreads = sysconf(_SC_NPROCESSORS_ONLN);
unique_ptr<thread>[] thr(new thread[numThreads]);
for (int i = 0; i < numThreads; i++) {
    thr[i] = make_unique<thread>([](){
    cout << "Thread " << i << " is running on process " <<
    rank << "\n";
    });
}
for (int i = 0; i < numThreads; i++)
    thr[i]->join();
MPI_Finalize();
```

可以通过提供类似下面所示的项目文件，使用 mpirun 编译并随后执行此程序：

```
# File : mpiAndThreads.pro
SOURCES += mpiAndThreads.cpp
QMAKE_CXXFLAGS += -std=c++17
LIBS += -pthread
TARGET = mpiAndThreads
TEMPLATE = app
QMAKE_CC = mpicc
QMAKE_CXX = mpic++
QMAKE_LINK = mpic++
```

最后三行是成功让 qmake 使用 MPI 编译器前端进行编译和链接的关键。这些行实际上强制 qmake 生成一个 Makefile，该 Makefile 使用 mpic++ 编译 C++ 程序（通过设置 QMAKE_CXX），使用 mpicc 编译 C 程序（通过设置 QMAKE_CC），并使用 mpic++ 将目标文件和库文件链接到目标可执行文件（通过设置 QMAKE_LINK）。

然后编译和运行程序就很简单了（有关 qmake 用法的更多详情，请参见附录 A）：

```
$ qmake mpiAndThreads.pro
$ make
$ mpirun -np 2 ./mpiAndThreads
```

如果只有 MPI 进程的主线程会执行 MPI 调用，那么上述讨论就是全部内容了。但是，MPI 可以配置为允许 MPI 进程中的多个线程执行 MPI 调用。启用线程支持发生在 MPI 库的编译阶段。OpenMPI 自版本 3 起默认已启用线程支持，因此如果你使用的是最近的版本，无需再做其他操作。

MPI 标准定义了四个级别的线程支持：

- MPI_THREAD_SINGLE: 每个进程只允许一个线程。
- MPI_THREAD_FUNNELED: 允许多个线程，但只有一个线程应该进行 MPI 调用（所有 MPI 调用都“汇集”到主线程）。
- MPI_THREAD_SERIALIZED: 允许多个线程进行 MPI 调用，但任何给定时间只能有一个线程这样做。
- MPI_THREAD_MULTIPLE: 允许多个线程，所有线程都可以进行并发 MPI 调用。

MPI 实现提供的线程级别支持可以通过 MPI_Query_thread 函数或 MPI_Init_thread 函数进行查询，后者应在多线程设置中用于初始化 MPI，以替代典型的 MPI_Init。MPI_Init_thread 的语法如下：

```
int MPI_Init_thread(int *argc,    // Pointer to the number of
                   char ***argv,   // program arguments (IN)
                   int required,   // Pointer to the argument
                                   // pointer vector (IN)
                   int *provided)  // Required thread-level support.
                                   // One of the above listed constants should be specified.(IN)
                                   // Level of provided threading support (OUT).
```

MPI_Init_thread 应由 MPI 进程的主线程调用一次，作为 MPI_Init 的替代。由 MPI 进程生成的线程仍然共享一个标识符（进程排名），通过该标识符它们可以与其他节点通信。

关于 MPI 和线程用法的详细示例在第 5.25.2 节中提供。

## 5.20 时序与性能测量

在时序方面，MPI 提供了两个函数：MPI_Wtime（墙钟时间）和 MPI_Wticks。前者读取系统时钟，后者返回时钟的分辨率（每个时钟刻的秒数）。它们的语法如下：

```
double MPI_Wtime( void );
double MPI_Wtick( void );
```

MPI_Wtime 返回过去某个未指定时间以来的时间。因此，单个返回值没有意义，但通过减去该函数的两次读数，我们可以测量一个时间跨度。

```
double timeStart, timeEnd;
timeStart = MPI_Wtime();
. . . // do something
timeEnd = MPI_Wtime();
cout << "Total time spent : " << timeEnd - timeStart << endl;
```

回顾起来，没有实际理由优先使用这些函数，而非 C/C++ 或外部库原生提供的其他函数，只要不使用 CPU 特定的机制（例如 RDTSC x86 命令）。归根结底，这一切都取决于这些库读取的系统时钟及其分辨率。

## 5.21 调试、分析和跟踪 MPI 程序

调试 MPI 程序面临与调试多线程应用程序相同的挑战。使用控制台输出仍然是开发者检测和修复 bug 的主要手段。一个有用的技巧是，通过让进程休眠与其排名成比例的时间，使不同进程的输出在控制台上以错开的间隔生成，从而区分它们：

```
MPI_Comm_rank ( MPI_COMM_WORLD, &rank);
do_some_work ();
sleep(rank); // puts the process to sleep for "rank" seconds
outputDebugInfo();
```

一种方便的方法是定义以下预处理器宏，以检查 MPI 函数返回的每个错误代码：

```
#define MEC(call) {int res; \
res = call; \
if(res != MPI_SUCCESS) { \
fprintf(stderr, "Call "#call" return error code "%d", res); \
MPI_Abort(MPI_COMM_WORLD, res); } }
```

并使用 MEC（MPI 错误检查）宏来封装所有 MPI 函数调用。fprintf 语句中的 #call 表达式会扩展为包含宏参数的字符串，而不会尝试执行该命令。例如：

```
MEC(MPI_Send(&data, k, dest, tag, MPI_COMM_WORLD));
```

