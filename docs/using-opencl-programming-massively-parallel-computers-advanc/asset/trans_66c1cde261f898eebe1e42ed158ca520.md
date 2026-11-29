

`context`、`program` 和 `queue` 是读者应该已经熟悉的变量。

`pop_size` 存储每个种群的个体数量。

`pop_buf_size` 和 `specimen_size` 决定缓冲区初始化和使用时的大小。

缓冲区名称可能不言自明。值得更多关注的变量是 `summary_dev`。汇总适应度是计算为每个个体适应度之和的值。它是提供关于整体种群质量提示的重要信息。如果使用轮盘赌选择，此信息在每个算法迭代中也是必需的。

请注意新类 `cl::KernelFunctor` 的引入。这特定于 C++ OpenCL API。这是一个包装器，允许像普通 C 或 C++ 函数一样排队内核。此类允许以几乎与 CUDA 相同的方式进行 OpenCL 操作。此类对象的用法和初始化将在后面描述。私有方法从 `GeneticAlgorithm` 构造函数调用，负责算法初始化的各个阶段。此类接口的大部分反映了 GA 阶段和过程。

## 遗传算法初始化

`GeneticAlgorithm` 构造函数初始化 OpenCL 对象 `context`、`queue` 和 `program`。它还准备内核，配置遗传算法选项和缓冲区。

OpenCL 对象的初始化基本与第 2 章相同。它创建一个初始化命令队列和一个普通上下文。主要区别在于它使用的编译参数不同于 NULL。初始化期间执行的构建命令可以在清单 3.118 中看到。

请注意第三个参数 `-I./ga`。此参数作为编译选项传递给函数 `cl::Program::build`。`-I` 开关选择将加载源文件的目录。这允许从 OpenCL 程序内部使用 `#include` 预处理器指令。在遗传算法实现中，从主机代码直接加载的唯一文件是 `ga/g_a.cl`。其他程序文件由 OpenCL 编译器加载。

OpenCL 允许以类似于 CUDA 的方式运行内核。允许此行为的对象称为 `cl::KernelFunctor`。函子和内核的初始化可以在清单 3.119 中看到。请注意，`cl::KernelFunctor` 构造函数接受内核、命令队列以及关于 `NDRange` 执行空间的完整信息。这允许像 C 或 C++ 函数一样排队内核。OpenCL C++ API 的此功能之前未介绍，因为它仅存在于 C++ 版本中，而不存在于基础 API 中。它也有一些局限性。例如，使用此方法无法正确分配本地内存缓冲区¹。`cl::KernelFunctor` 的用法将在本节后面介绍。

¹OpenCL 版本 1.1 的 `cl::KernelFunctor` 对象不支持本地内存缓冲区。

```
class GeneticAlgorithm {
protected:
    int random_seed;

    cl::Context context;
    cl::Program program;
    cl::CommandQueue queue;

    cl_int pop_size;
    size_t pop_buf_size;
    size_t specimen_size;

    cl::Buffer population_dev;
    cl::Buffer population_new_dev;
    cl::Buffer current_best_dev;
    cl::Buffer sumFitness_dev;

    cl::KernelFunctor initPopulationFunct;
    cl::KernelFunctor countFitnessFunct;
    cl::Kernel countSummaryFitnessP;
    cl::KernelFunctor newGenerationFunct;
    cl::KernelFunctor specimenToStringConvFunct;

    cl_float sumfitness;

    void initializeOpenCL (int platform, int deviceNum);
    void initializeKernels ();
    void initializeOptions ();
    void initializeBuffers ();
    void summaryFitnessCalculation (cl::Buffer &pop);

public:

    GeneticAlgorithm(int populationSize, int platform, int deviceNum);
    virtual ~GeneticAlgorithm();

    void initializePopulation();
    void iterate ();
    void getResult (char *result, int resultSize, float *fitness, int index = -1);
    float getSummaryFitness ();
    void synchronization ();
    void setRandomSeed (int rs);
};
```

清单 3.117：GeneticAlgorithm 类的声明。

```
program.build(context.getInfo<CL_CONTEXT_DEVICES> (), "-I./ga");
```

清单 3.118：为遗传算法构建 OpenCL 程序。

```
void GeneticAlgorithm::initializeKernels() {
    initPopulationFunct = cl::KernelFunctor(cl::Kernel(program,
        "initPopulation"), queue, cl::NullRange, cl::NDRange(
        pop_size), cl::NullRange);
    countFitnessFunct = cl::KernelFunctor(cl::Kernel(program,
        "countFitness"), queue, cl::NullRange, cl::NDRange(pop_size),
        cl::NullRange);
    countSummaryFitnessP = cl::KernelFunctor(cl::Kernel(program,
        "countSummaryFitnessP"), queue, cl::NullRange,
        cl::NDRange(
        "newGeneration"), queue, cl::NullRange, cl::NDRange(
        pop_size / 2), cl::NullRange);
    specimenToStringConvFunct = cl::KernelFunctor(cl::Kernel(program,
        "specimenToStringConv"), queue, cl::NullRange, cl::NDRange(
        1), cl::NullRange);
}
```

清单 3.119：内核函子和内核对象的初始化。

```
kernel void getBufSizes(global int *sizes, int specimens) {
    sizes[0] = getPopulationBufSize(specimens);
}
```

清单 3.120：返回缓冲区大小的内核。它可以轻松扩展以返回其他特定于问题的特性。OpenCL 程序代码。

```
int getPopulationBufSize(int specimensN) {
    return sizeof(specimen) * specimensN;
}
```

清单 3.121：返回种群内存大小的 OpenCL 程序函数。OpenCL 程序代码。

该函数将此结构的大小返回给主机程序。这个简单的技巧提高了应用程序的灵活性。返回内存要求的内核和辅助函数分别在清单 3.121 和 3.120 中，遗传算法的初始化以及从内核获取数据结构大小可以在清单 3.122 中看到。请注意使用 `cl::KernelFunctor` `getBufSizesFunc`。它像普通 C 函数一样使用。这是一个非常有用的功能。

OpenCL 缓冲区以通常方式初始化，使用从 GA 的 OpenCL 实现中获得的数据。负责分配这些缓冲区的函数清单可以在清单 3.123 中看到。

GA 初始化的第二阶段是生成初始种群。这是在单独的方法中完成的，因为可以多次运行同一个遗传算法，从不同的初始种群开始。初始种群使用 `initPopulation` 内核创建，在主机代码中表示为

```
// genetic algorithm initialization and configuration
void GeneticAlgorithm::initializeOptions() {
    cl::KernelFunctor getBufSizesFunc;
    getBufSizesFunc = cl::KernelFunctor(cl::Kernel(program,
    "getBufSizes"), queue, cl::NullRange, cl::NDRange(1), cl::NullRange);
    cl_int buf_sizes[2];
    cl::Buffer buf_sizes_dev(context, CL_MEM_READ_WRITE, sizeof(cl_int));
    getBufSizesFunc(buf_sizes_dev, pop_size);
    queue.enqueueReadBuffer(buf_sizes_dev, CL_TRUE, 0, sizeof(cl_int), buf_sizes);
    pop_buf_size = buf_sizes[0];
    specimen_size = pop_buf_size / pop_size;
}
```

清单 3.122：遗传算法选项的初始化。主机代码。

```
void GeneticAlgorithm::initializeBuffers() {
    population_dev = cl::Buffer(context, CL_MEM_READ_WRITE, pop_buf_size);
    population_new_dev = cl::Buffer(context, CL_MEM_READ_WRITE, pop_buf_size);
    current_best_dev = cl::Buffer(context, CL_MEM_READ_WRITE, specimen_size);
    sumfitness_dev = cl::Buffer(context, CL_MEM_READ_WRITE, sizeof(cl_float));
}
```

清单 3.123：遗传算法使用的 OpenCL 缓冲区的初始化

```
void GeneticAlgorithm::initializePopulation() {
    initPopulationFunct(population_dev, pop_size, random_seed);
    random_seed = pop_size;
    countFitnessFunct(population_dev, pop_size);
    sumfitness = -1;
}
```

清单 3.124：创建初始种群的方法。

`countFitnessFunct` `cl::KernelFunctor`。执行此内核的函数可以在清单 3.124 中看到。

## 新一代函数

执行新一代函数的方法 `GeneticAlgorithm::iterate` 可以在清单 3.125 中看到。此函数首先排队之前描述过的 `newGeneration` 内核。此操作可以在所讨论清单的第 3 行中看到。`cl::KernelFunctor` 重载了“(”和“)”，因此内核可以像普通函数一样排队。函数式内核排队可以在此清单的第 3 行和第 5 行中看到。另请注意第 4 行中 `random_seed` 的更新方式。它在内核排队操作后，按全局工作空间中的工作项总数增加。

