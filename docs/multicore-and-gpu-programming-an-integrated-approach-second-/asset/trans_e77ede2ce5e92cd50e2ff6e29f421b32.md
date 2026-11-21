

```cpp
double SolveImageQuery_NPort_ST(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d); //
// Solves the partitioning problem for a single installment, N-port <-> communications, and returns the execution time. L is passed by <-> reference to allow resident load rebalancing
```

```cpp
double SolveImageQuery_NPort(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d); //
// Solves the partitioning problem for a single installment, 1-port <-> communications, and returns the execution time. L is passed by <-> reference to allow resident load rebalancing
```

```cpp
double SolveImageQuery(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d,
    bool blocktype = true, // Selects block- (default) or stream-type computation
    bool firstcall = false, // Set to true to indicate the first image run
    bool equalload = true); // If true, causes the load to be equally partitioned. // This is reserved for runs following the first one.
```

```cpp
// Simplified version of method SolveImageQuery, for homogeneous <-> platforms
double SolveImageQueryHomogeneous(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d,
    bool firstcall); // If true, causes the load to be equally partitioned. This is // reserved for runs following the first one.
```

### 6.2 DLTlib 文件

表 G.3 包含构成该库的文件列表。这些文件可以位于使用它们的项目目录中，也可以位于系统范围的集中位置（例如，/usr/include 和 /usr/lib），以便所有用户访问。

### 表 G.3 构成 DLTlib 库的文件列表。

| 文件 | 描述 |
| :--- | :--- |
| dltlib.cpp | 包含所有所需方法的源代码。如果库作为另一个源代码文件的一部分编译，这是唯一需要包含的文件。 |
| dltlib.h | 如果 dltlib.cpp 单独编译，则是唯一需要包含的文件。 |
| node_que.cpp | 包含用于节点管理的 Queue 类定义。 |
| random.c | 包含多个伪随机数生成函数。该文件直接包含在 dltlib.cpp 中。 |
| random.h | random.c 的头文件。仅当程序需要直接使用所提供的函数时，才需要包含此文件。 |

## 索引

### A

- 加速处理单元 (APU), 7, 390
- AccountMonitor 类, 130
- 累加操作, 309
- 累积开销, 156
- 获取操作, 648
- 地址转换服务 (ATS), 474
- 可寻址内存, 11, 618
- 高级加密标准 (AES), 355, 551, 577
- 航空航天应用, 5
- 代理线程, 132, 135
- 已分配
  - 缓冲区, 612
  - 内存, 471, 476, 565, 610
  - 内存块, 844
- 分配
  - 设备内存, 562
  - 内存, 543
- AMD GPU, 755
- AMD Radeon 设备, 425
- 应用程序
  - 代码, 469
  - 上下文, 101
  - 领域, 157, 203
  - 逻辑, 54
  - 程序员, 242, 539
  - 需求, 940
  - 场景, 914
  - 顺序, 23, 25, 29
  - 软件, 6, 12
- 应用程序文件 (应用程序), 240, 241, 572, 574, 939
- 应用程序编程接口 (API), 684
- Array 类（参见 Array (AMD)）, 684
- ArrayRange 类, 822, 823
- ArrayRange 类模板, 817
- ArrayRange 对象, 823
- 数组
  - backOffset, 280
  - 通信, 289
  - 设备, 424
  - 内存, 430
  - 信号量, 107, 111
  - 临时, 822
- arraySizes 参数, 425
- 人工智能 (AI), 10
- 关联消息, 300
- 联想内存, 889
- 异步
  - 内存复制, 510
  - 线程, 152, 871
- 原子
  - 布尔值, 119, 124, 160
  - 更改, 214
  - 类, 647
  - 计数器, 227
  - 数据类型, 117, 645
  - 函数, 648
  - 递增, 635
  - 整数, 121, 196, 203, 218
  - 方法, 117, 209
  - 对象, 117, 82, 136, 189, 199, 203, 208, 421
  - 操作, 459, 460, 462, 643-646, 648, 745, 772
  - 指针, 119, 204, 205
  - 步骤, 203
  - 类型, 119, 646, 648
  - 更新, 636
  - 变量, 123, 648
  - 变量操作, 124
- atomic 类模板, 117
- 原子操作, 124
- 自动循环并行化, 684
- 可用性消息, 368

### B

- 屏障线程, 106, 107, 111
- barrierChair 信号量, 111
- 屏障
  - 集体, 636
  - 指令, 741, 742, 745
  - 函数, 618, 645
  - 放置, 644
  - 语句, 644
- 屏障语句, 345
- 基本
  - 代码, 396
  - 可执行代码, 585
  - 可执行文件, 402
  - 文件, 402, 806
  - 库文件, 336
  - 操作, 82
  - 信号量, 82, 83, 88, 90, 718, 719, 728
- 生物识别应用, 9
- 块
  - 排列, 413, 546, 580
  - 密码, 552
  - 密码指数, 473, 551
  - 代码, 335, 724, 740, 760, 771
  - 计数, 446, 777
  - 计数, 508, 517
  - 调试, 433
  - 索引, 508
  - 局部内存, 310
  - 最大值, 463, 444, 515
  - 内存, 463
  - 偏移量, 508
  - 并行, 693, 697, 698, 701, 725
  - 父级, 524
  - 表示, 822
  - 顺序, 698
  - 大小, 339, 435, 436, 438, 440, 441, 443, 444, 446, 458-460, 464
  - 终止, 698
  - 线程, 166, 432, 514, 580, 649
  - 每个线程, 434-436, 438, 564, 572, 575
- BlockDim.x 结构, 670, 675
- BlockIdx.y, 306
- 阻塞
  - 程序, 167
  - 线程, 83, 128, 129, 138
- BlockIdx, 396, 501
- BlockIdx.x
  - 调用, 479, 794
  - 命令, 590
  - 函数, 811
  - 操作, 246, 475
  - 发送操作, 245
  - 发送, 252
  - 大小, 136
  - STREAMSIZE, 460
- BLOCKSIZE 元素, 324
- BlocksPerSM, 438
- 模糊操作, 626
- 缓冲区
  - 纤程库, 166
  - 库, 336, 337
  - 性能, 415, 468, 844
- Boost.MPI 包装库, 233, 336
- 边界像素, 34
- 广播操作, 257
- BrookGPU
- 桶排序, 281, 285
- 桶排序, 22, 278, 280, 321, 387, 825
  - 算法, 277
  - 实现, 312, 315
  - 并行, 280, 385, 833
- 缓冲区
  - 已分配, 612
  - 内容, 616
  - 副本开销, 366
  - 元素, 142
  - 空闲, 142
  - 初始化, 141
  - 级别, 643
  - 位置, 92
  - 操作, 138
  - 内存, 174
  - MPI, 245, 252, 382
  - 对象, 609, 621, 640, 642
  - 溢出, 246
  - 术语, 390
- 缓冲
  - 通信, 246
  - 发送, 246, 248
- BufferOverhead, 468
- 缓冲区, 重叠, 98
- 蝶形通信
  - 模式, 272, 273, 282
  - 架构, 386
- 字节缓冲区, 299, 355

### C

- 缓存行, 778
- 缓存内存, 11, 360, 415, 426, 778, 780
- GPU, 418
- 在 CPU 中, 418
- 缓存常量内存, 557
- 缓存
  - 全局内存, 463
  - 局部内存, 463
- 可调用对象, 158, 166
- 调用者
  - 内存, 307
  - 线程, 154
- 回调
  - 进程, 302
  - 线程, 129, 129, 184, 505, 670, 808
- CenterOfMass 实例, 347
- 子
  - 内核, 590
  - 线程, 70, 77, 156, 686, 696
- ciph, 355
- 循环队列, 142, 149, 160
- CLang 编译器, 755
- 类
  - CustomThreadPool, 157, 158, 161
  - 实例, 168, 361, 373, 843
  - 不变式, 98, 105
  - MandelResult, 370
  - MandelWorkItem, 374, 384
  - MandelWorkItem 实例, 370
  - Monitor, 135, 141, 144
  - Mutex, 48
  - Dialogue, 165
- 模板, 74, 83, 88, 95, 110, 182, 189, 199, 336, 808, 823, 838, 840, 841, 848
- templateQueryMonitor, 371
- 线程, 70, 74, 156, 177
- ThreadBlockTile, 75, 76
- WorkItem, 34
- clCreateKernel 函数, 657
- clCreateBuffer, 619
- clCreateKernel, 调用, 602
- clEnqueueFillBuffer 函数, 611, 647
- clEnqueueMapBuffer, 616
- clEnqueueMapBuffer 函数, 616
- clEnqueueMapImage 函数, 630
- clEnqueueNDRangeKernel 调用, 598
- clEnqueueNDRangeKernel 调用, 598
- clEnqueueReadBuffer, 616
- clEnqueueReadBuffer 函数, 611
- clEnqueueReadBuffer 函数, 622
- clEnqueueReadImage 函数, 622
- clEnqueueSVMMap, 642
- clEnqueueSVMMap 函数, 642
- clEnqueueUnmapMemObject, 617
- clEnqueueUnmapMemObject 函数, 616, 630
- clEnqueueWriteBuffer, 611
- clEnqueueWriteBuffer, 621
- clGetDeviceIDs, 586, 588
- clGetDeviceInfo 调用, 589
- clGetDeviceInfo 函数, 618, 644, 656, 666
- clGetPlatformID 函数, 602
- CLI 配置文件, 532
- clReleaseMemObject, 12
- clReleaseMemObject, 631
- clSetKernelArg, 657
- clSetKernelArg 调用, 615
- clSetKernelArg 函数, 612
- clSetKernelArgSWPointer, 657
- 一致性
  - 组功能, 509
  - 组归约, 509
  - 内存访问, 464, 467
  - 线程, 517
- 消耗内存访问, 419
- 代码
  - 分析, 330
  - 应用, 469
  - 基础, 226
  - 块, 333, 724, 740, 760, 771
  - 块列表, 736
  - 时钟, 764
  - 消费者, 674
  - 消费者, 722
  - CPU, 418, 926
  - CUDA, 391, 565
  - 设备, 402, 404, 407, 543, 586, 590, 602, 622, 705, 961
  - 入口, 705
  - 生成, 404
  - GPU, 530, 543, 575, 926
  - 插桩, 330
  - 内核, 417, 504, 527, 528
  - 库, 514
  - OpenCL, 586, 588, 677, 963
  - OpenMP 797, 799
  - 并行, 46
  - PTX, 402, 404, 405
  - 需求, 404
  - 节, 217, 466
  - 段, 259, 466
  - 大小, 299
  - 结构, 126
- 折叠循环, 712
- 集体
  - 屏障, 636
  - 通信操作, 286, 317, 353
  - 通信操作, 231
  - MPI 操作, 258
  - 操作, 257, 259, 282-284, 287, 310, 315, 318, 337, 345, 644, 649
- columnsPerProcess 项目, 296
- 通信
  - 阻塞, 590
  - 设备, 433
  - 队列, 593, 622, 630
  - 序列, 245, 958
- 通信对象, 289, 342
- 通信工作项, 562
- 通信
  - 数组, 289
  - 调用, 239
  - 完成, 360
  - 配置, 901
  - 成本, 50, 61, 255, 289
  - 成本, 50, 61, 255, 289, 361, 892, 896-898, 903, 907, 913, 967, 970, 971
  - 延迟, 330
  - 需求, 897
  - 基础设施, 257, 386
  - 链接, 254, 255, 386, 888, 899, 904
  - 内存, 386
  - 网络, 257
  - 操作, 34, 35, 61, 234, 251
  - 操作序列, 306
  - 开销, 32, 42, 61, 281, 361, 591, 565, 578, 887, 906
  - 范式
  - 模式, 53, 306, 330, 386
  - 原语, 243, 249, 336
  - 进度, 340
  - 路由, 300
  - 方案, 272
  - 设置, 801, 809, 973
  - 启动延迟, 42
  - 启动延迟, 42

