

| | |
|---|---|
| 图 G1 (节点: A:Rlt, B:add, C:ass) | 图 G2 (节点: P:Hgt, Q:add, R:sub, S:ass) |
| 长度为 1 的游走: A -> B, B -> C, A -> C | 长度为 1 的游走: P -> Q, P -> R, Q -> S, R -> S |
| 长度为 2 的游走: A -> B -> C | 长度为 2 的游走: P -> Q -> S, P -> R -> S |
| 两个图之间相似度分数的计算（限于长度不超过 2 的游走）：两个游走之间相似度分数的计算：k_walk(A -> B, P -> Q) = k_step(A, B), (P, Q)) ... | |
| 两个步骤之间相似度分数的计算：k_step((A, B), (P, Q)) = k_step((A, B), (P, Q)) = k_node(A, P) x k_node(B, Q) x k_edge((A, B), (P, Q)) ... | |
| 两个节点之间相似度分数的计算：k_node(A, P) = 0.5 ... | |
| 两个边之间相似度分数的计算：k_edge((A, B), (P, Q)) = 1 ... | |

图 7.10: 图 G1 和 G2 的随机游走核计算。

## 7.5.1 代码库

为衡量我们所提方法的有效性，我们构建了一个包含接受数值输入并产生数值输出的函数的代码库。由于方法级变异测试被用于创建有故障的版本

![](img/4b15c73ed864041fd1601b6ff3807ae0_199_0.png)

图 7.11: MRpred 在预测 MR 方面的有效性。

的这些函数，我们只使用这些库中的过程式静态 Java 方法。

- 1. SAXS^4 是一种用于小角X射线散射实验数据评估和解释的系统建模与分析框架。该框架基于对模型的系统开发与分析，以及对模型和实验数据中不确定性和误差影响的统计分析。

- 2. Colt^5 是由 CERN 开发的科学计算库。它是为满足高能物理研究的计算需求而创建的，强调可扩展性和易用性。该库包含多个数学领域的功能，包括统计推理、线性代数和伪随机生成。

- 3. Apache Commons Mathematics^6 包是开源 Apache Commons 项目的一部分，为 Java API 提供了许多模块化扩展。数学组件专注于 java.lang.Math 未提供的常见数学过程。

- 4. 最后，我们使用了在先前研究 [227] 中使用过的方法集。我们将把这组方法称为“MethodCollection2”。MethodCollection2 由用于数值数组的排序、搜索和比较函数，以及一些简单的集合操作和统计计算组成。

我们在表 7.1 中列出了从上述四个代码库中使用的具体函数。这些函数及其图形表示可通过以下 URL 访问：http://www.cs.colostate.edu/saxs/MRpred/functions.tar.gz。这些函数和代码库被选中以涵盖科学软件中常见的广泛数值计算。因此，代码库中的函数使用数字集合执行各种计算，例如计算统计量（如平均值、标准差和峰度）、计算距离（如曼哈顿距离和切比雪夫距离）以及搜索/排序。表 7.2 显示了代码库中不同库的函数的 LOC 和平均 McCabe 复杂度。这些函数的代码行数在 5 到 54 之间变化，圈复杂度在 1 到 11 之间变化。每个函数的输入参数数量在 1 到 5 之间变化。

## 7.5.2 变换关系

我们使用 MRpred 为上述代码库中的函数预测可能的变换关系。MRpred 对表 7.3 中列出的六个 MR 进行了预测，这些 MR 通常出现在像我们代码库中的数值程序里。

## 7.5.3 设置

我们使用变异分析 [275] 来衡量 MRpred 预测的变换关系在检测故障方面的有效性。变异分析通过向被测试程序插入故障来运行，使得创建的有故障版本与程序的原始版本非常相似 [276]。被测试程序的有故障版本称为变异体。如果测试将变异体识别为有故障，则该变异体被认为被“杀死”。变异分析在代码库中的 100 个函数上进行。我们使用 $\mu$Java$^7$ 变异引擎为代码库中的函数创建变异体。由于我们只关心函数级别的故障，因此仅使用方法级变异算子 [277] 来创建变异体。函数的每个变异版本仅通过插入单个变异来创建。图 7.12 显示了该工具生成的一个变异体示例。

$\mu$Java 通过使用 19 个独立的变异算子修改所考虑方法的源代码来生成方法级变异体。$\mu$Java 支持的主要方法级变异类别在表 7.4 中描述。在进行实验之前，移除了导致编译错误、运行时异常或无限循环的变异体。

对于实验中使用的每个变异体，我们使用 MRpred 获取一组预测的变换关系。这些预测的变换关系用于对变异体进行自动化单元测试。对于每个

7 https://ce.gmu.edu/offutt/mujava/

## 表 7.1: 实验中使用的函数

| 开源项目 | 实验中使用的函数 |
| :--- | :--- |
| SAXS | scatterSample, findGyrationRadius, calculateDistance, discreteScatter |
| Colt Project | min, max, covariance, durbinWatson, lag1, meanDeviation, product, weightedMean, autoCorrelation, binarySearchFromTo, quantile, sumOffLogarithms, kurtosis, pooledMean, sampleKurtosis, sampleSkew, sampleVariance, pooledVariance, sampleWeightedVariance, skew, standardize, weightedRMS, harmonicMean, sumOfPowerOfDeviations, power, square, winsorizedMean, polevl |
| Apache Commons Mathematics Library | errorRate, scale, euclideanDistance, distance1, distanceInf, ebeAdd, ebeDivide, ebeMultiply, ebeSubtract, safeNorm, entropy, g, calculateAbsoluteDifferences, calculateDifferences, computeDividedDifference, computeCanberraDistance, evaluateHoners, evaluateInterval, evaluateNewton, mean, meanDifference, variance, varianceDifference, equals, checkNonNegative, checkPositive, chiSquare, evaluateWeightedProduct, partition, geometricMean, weightedMean, median, dotProduct |
| 先前研究 [227] 中的函数 | cosineDistance, manhattanDistance, chebyshevDistance, tanimotoDistance, hammingDistance, sum, dec, errorRate, reverse, add_values, bubble_sort, shell_sort, sequential_search, selection_sort, array_calc1, set_min_val, get_array_value, find_diff, array_copy, find_magnitude, dec_array, find_max2, insertion_sort, mean_absolute_error, check_equal_tolerance, check_equal, count_k, clip, elementwise_max, elementwise_min, count_non_zeros, cnt_zeroes, elementwise_equal, elementwise_not_equal, select |

对于函数 $f$，我们随机生成了 10 个初始测试用例。然后，我们使用 MRpred 为 $f$ 预测的变换关系，为每个初始测试用例创建了后续测试用例。最后，我们检查了当初始测试用例和后续测试用例对在变异体上执行时，相应的变换关系是否满足。如果至少有一对测试用例未能满足相应的变换关系，则 $f$ 的变异体被杀死。

| 库 | LOC | McCabe 复杂度（平均） |
|---|---|---|
| SAXS | 350 | 4.25 |
| Colt | 953 | 2.46 |
| Apache Math | 885 | 3.78 |
| MethodCollection2 | 516 | 2.93 |

| 关系 | 对输入所做的更改 | 输出中预期的变化 |
|---|---|---|
| 置换式 | 随机置换元素 | 保持不变 |
| 加法式 | 添加一个正常数 | 增加或保持不变 |
| 乘法式 | 乘以一个正常数 | 增加或保持不变 |
| 取反式 | 取每个元素的倒数 | 减少或保持不变 |
| 包含式 | 添加一个新元素 | 增加或保持不变 |
| 排他式 | 移除一个元素 | 减少或保持不变 |

## 7.6 结果

在本节中，我们展示了案例研究的结果。我们首先讨论了使用本章讨论的自动化单元测试方法的整体故障检测有效性。然后，我们讨论了不同 MR 的故障检测有效性以及该方法在检测不同类别故障方面的有效性。

### 7.6.1 整体故障检测有效性

首先，我们展示了代码库中四个代码库的整体故障查找有效性。我们展示了使用 MRpred 的所有预测变换关系对代码库中的函数进行单元测试所获得的汇总结果。故障查找有效性通过使用预测 MR 识别的有故障版本的百分比来衡量。图 7.13 显示了四个库中的整体故障查找有效性。

