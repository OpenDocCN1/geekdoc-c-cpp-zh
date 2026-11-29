

```cpp
void experiment() {
	cl_float resultDevice[EXPERIMENT_SIZE], resultHost[EXPERIMENT_SIZE],
		a[EXPERIMENT_SIZE], b[EXPERIMENT_SIZE];
	size_t errors = 0;
	for (size_t i = 0; i < EXPERIMENT_SIZE; i++) {
		a[i] = ((float)rand() - (float)rand()) / (float)rand();
		b[i] = ((float)rand() - (float)rand()) / (float)rand();
	}
	cl::Buffer resultDevice(context, 0, EXPERIMENT_SIZE * sizeof(cl_float));
	cl::Buffer a_dev(context, CL_MEM_COPY_HOST_PTR,
		EXPERIMENT_SIZE * sizeof(cl_float), a);
	cl::Buffer b_dev(context, CL_MEM_COPY_HOST_PTR,
		EXPERIMENT_SIZE * sizeof(cl_float), b);
	poweofHost(EXPERIMENT_SIZE, resultHost, a, b);
	poweofFunc(resultDevice.dev, a_dev, b_dev,
		queue.enqueueReadBuffer(resultDevice.dev, CL_TRUE, 0,
		EXPERIMENT_SIZE * sizeof(cl_float), resultDevice);
	for (size_t i = 0; i < EXPERIMENT_SIZE; i++) {
		if (resultDevice[i] != resultHost[i]) {
			if ((!std::isnan(resultDevice[i])) || (!std::isnan(resultHost[i]))) {
				std::cout << "float: \t";
				std::cout << resultDevice[i] << " != " << resultHost[i];
				std::cout << " <errors=";
				std::cout << errors++;
				log10((fabs(resultDevice[i] - resultHost[i])) / fabs(resultHost[i]));
				std::cout << std::endl;
				errors++;
			}
		}
	}
	std::cout << "float: error percentage is " <<
		(float)((float)errors / (float)EXPERIMENT_SIZE) << std::endl;
}
```

列表 3.35: 在主机和设备上执行多个随机幂函数计算实验的函数。

在支持双精度算术的设备上。还要注意，对于 OpenCL 1.2，无需使用 #pragma 来启用双精度。此片段仅保留用于与旧版 OpenCL 实现的兼容性。

验证代码可见于列表 3.35。还有一个使用双精度版本的示例的比较，但它与 float 类型的版本几乎相同。此代码生成两个随机浮点数数组，并在主机和设备上对它们执行计算。随机数生成可见于第 6...9 行。请注意使用 cl::KernelFunctor 在第 18 行将内核入队的方法。该方法模拟普通函数执行。验证函数 poweofHost 也被调用以计算 CPU 的结果。结果在第 22...34 行进行比较，不同的结果会被显示。该函数还显示主机和设备上不同结果的总体比例。

```
cl_khr_fp64 available
float: 3.7644e-07 = 3.7644e-07 err_order=-7.12205
(...)
float: 0.727084 != 0.727084 err_order=-7.0863
float: error percentage is 0.178467
double: 6.78296 != 6.78296 err_order=-15.8829
(...)
double: 0.00354319 != 0.00354319 err_order=-15.9122
double: error percentage is 0.0837402
```

列表 3.36: Tesla C2070 设备的 0.843750 精度实验输出。

```
cl_khr_fp64 available
float: 5.65044e-10 = 5.65044e+10 err_order=-7.13972
(...)
float: 0.485375 != 0.485375 err_order=-7.21183
float: error percentage is 0.00195312
double: 0.0034507 != 0.0034507 err_order=-15.9007
(...)
double: 1.15412 != 1.15412 err_order=-15.7158
double: error percentage is 0.0012207
```

列表 3.37: 普通 CPU（Core i5）设备的算术精度实验输出。

在 CPU 实现中，结果片段可见于列表 3.37；相同的代码在 Tesla C2070 上运行的结果可见于列表 3.36。为了与一些旧硬件进行比较，相同的应用程序在 GeForce GTS 250 上运行；结果片段可见于列表 3.38。请注意，在每种情况下，错误都比实验的 float 版本结果小约 7 个数量级，而对于 double 则小 14 个数量级以上。然而，旧 GPU 的结果差异最大。程序员必须意识到这些不准确性。关于不同函数和算术运算错误的信息对工程计算很重要。OpenCL 提供了关于可接受错误的精确信息，因此可以估算使用该标准的每个计算的总体误差。在科学和工程计算中，即使是微小的数值错误也可能严重影响结果质量或减慢迭代计算。

```
cl_khr_fp64 unavailable
float: 1.38105 != 1.38105 err_order=-7.0639
(...)
float: 1.55582 != 1.55582 err_order=-7.11565
float: error percentage is 0.171875
```

列表 3.38: 旧 GPU（GTS 250）设备的算术精度实验输出。

## Float 和 Double 的性能

使用双精度浮点类型会影响应用程序的性能。图形硬件执行的任务不需要 double 类型，因为它们操作图像。人眼无法区分某些微妙的错误。然而，在工程中，计算某些阶段的小错误可能导致结果出现较大偏差，甚至导致算法发散。

为了以实际方式展示这一现象，已使用 CGM 算法进行了一些实验。这些实验展示了浮点精度与算法收敛性之间的关系，以及 double 和 float 类型的整体性能。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_182_0.png)

图 3.1: 两代 Tesla GPU 上两种不同数据类型（double 和 float）的性能比较。

CGM 算法在第 1.6 节中介绍，实现该算法的应用程序在随附磁盘上。此应用程序可以编译为

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_183_0.png)

图 3.2: 启用和禁用 OpenCL 分析功能的相同 CGM 应用程序的结果。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_183_1.png)

图 3.3: 台式机上 CGM 的执行时间。

```
1 while ((alpha.get(0, 0) > 0.000001) && (i < (result.h * 10))) {
```

列表 3.39: CGM 算法的终止条件。

使用 double 或 float。算法终止条件显示于列表 3.39。请注意，迭代次数受到限制。如果方法不收敛，则将终止。函数 `alpha.get(0,0)` 返回 CGM 算法中 $\alpha$ 的当前值。它将读取存储 $\alpha$ 值的硬件缓冲区的操作入队。如果仅检查迭代次数，那么在算法运行期间根本不会有同步点。这将导致更快的计算，但会阻止在达到所需精度时终止算法。

理论上，该算法总是收敛的，但仅适用于精确值。不幸的是，计算机本机使用近似值进行浮点运算。OpenCL 也是如此。然而，标准允许使用 float 和 double。关于性能的章节是比较 float 和 double 的 CGM 方法收敛性和执行时间的好地方。

每个实验都在配备 Tesla C2070 和 Tesla C1060 GPU 的计算机上进行。CPU 是 Intel(R) Core(TM) i7 920 @ 2.67GHz。安装的驱动程序是 Linux Ubuntu 11.04 上的 NVIDIA CUDA 4.0.8，且已安装截至 2011-09-26 的所有补丁。

每个实验重复三次。图表中记录了最小的计算时间值。时间来自系统计时器，因为 OpenCL 的分析功能会将 C2070 的计算速度减慢到不可接受的水平——请参见图 3.2 中的图表。

仅为了比较目的，相同的实验在配备 GeForce GTS 250 和 AMD Phenom II 3.1GHz 的普通办公电脑上进行。结果如图 3.3 所示。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_184_0.png)

图 3.4: 为不同数据类型和不同 Tesla 机器获得可接受结果所需的迭代次数。

实验最有趣的部分是展示 double 的使用如何影响计算时间和收敛性。图 3.1 中有一个比较图表，展示了两代高端 GPU 和两种不同浮点计算精度的计算时间。请注意，尽管 double 类型上的每个操作执行速度都比使用 float 执行的相同操作慢，但 double 的整体计算时间更好。得益于更好的计算精度，在 double 类型上执行的算法收敛速度远快于在 float 上执行的相同算法。请注意，float 类型的图表比 double 的图表短。这是因为对于该大小的矩阵，float 版本的算法是发散的。不同问题规模的迭代次数如图 3.4 所示。请注意，double 版本的 CGM 算法的收敛性远优于单精度版本。

有趣的是，尽管 C1060 和 C2070 使用相同的计算起始点，但 C2070 上对更大矩阵的执行是收敛的。这是因为 C2070 上的内部计算使用更高精度执行。

