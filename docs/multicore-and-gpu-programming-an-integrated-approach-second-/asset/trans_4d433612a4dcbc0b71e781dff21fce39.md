

```
int numBins = thrust::inner_product(data.begin(), data.end() - 1,
                                    1,
                                    data.begin() + 1,
                                    0,
                                    thrust::plus<int>(),
                                    thrust::not_equal_to<int>());
// output vectors are resized to fit the results
value.resize(numBins);
count.resize(numBins);
// the groups of identical keys, get their values (1) summed up
// producing as a result a count
thrust::reduce_by_key(data.begin(), data.end(),
                      thrust::constant_iterator<int>(1),
                      value.begin(),
                      count.begin());
}
// ***********************************************************
// main
int main(int argc, char **argv)
{
    int N = atoi(argv[1]);
    thrust::host_vector<int> h_x(N);
    thrust::host_vector<int> h_value;
    thrust::host_vector<int> h_count;
    thrust::device_vector<int> d_x;
    thrust::device_vector<int> d_value;
    thrust::device_vector<int> d_count;
    srand(time(0));
    for (int i = 0; i < N; i++)
        h_x[i] = rand() % 10000;
    d_x = h_x;
    histogram_sparse(d_x, d_value, d_count);
    h_value = d_value;
    h_count = d_count;
    printf("Values: ", h_value);
    printf("Counts: ", h_count);
    return 0;
}
```

histogram_sparse() 函数的关键点如下：

- 1. 需要确定“桶”（bins）的数量，即输入数据中遇到的不同值，以便调整输出向量的大小。这是第 18–22 行完成的任务，其中连续的数据项相互比较（通过 thrust::inner_product 的转换步骤，使用仿函数 thrust::not_equal_to）。不相等的对会为归约步骤生成的总和贡献 +1，该步骤由仿函数 thrust::plus 提供。第 20 行的参数 0 只是归约的初始值。

- 2. 找到桶的数量后，将排序后的输入数据（视为键）与第 31 行的匿名 thrust::constant_iterator 隐式生成的“值”向量配对。thrust::constant_iterator 将所有值设置为 1。因此，thrust::reduce_by_key 算法统计每组“键”的基数，从而有效生成所需的直方图。

图 10.2 通过数值示例说明了此过程。

| 语句 | 数据 | 值 | 计数 |
|------|------|----|------|
| 输入 | 0, 7, 5, 3, 2, 3, 7, 7, 2, 0, 8, 6, 8, 5 | <空向量> | <空向量> |
| `thrust::sort(data.begin(), data.end())` | 0, 0, 2, 3, 3, 5, 5, 6, 7, 7, 7, 8, 8 | | |
| `int numBins = thrust::inner_product(...)` | | numBins = 7 | |
| `value.resize(numBins)` | | 0, 0, 0, 0, 0, 0, 0 | |
| `count.resize(numBins)` | | | 0, 0, 0, 0, 0, 0, 0 |
| `thrust::reduce_by_key(...)` | | 0, 2, 3, 5, 6, 7, 8 | 2, 1, 2, 2, 1, 3, 2 |

图 10.2 示例说明了清单 10.10 中的 histogram_sparse() 函数如何计算整数数据的直方图。

就绝对性能而言，清单 10.10 预计会比相应的 CUDA 解决方案运行得更慢，因为后者不需要先对值进行排序。然而，它清楚地说明了使用 Thrust 高效解决问题所需的概念转变：必须从向量/数组操作的角度思考。

## 10.4.4 扫描/前缀和

归约操作是前缀和的一种特殊形式，也称为扫描。尽管名称中包含“求和”，但前缀和可以针对任意运算符定义。前缀和操作的正式定义是：对包含 \(n\) 个元素的有序集合 \([a_0, a_1, \dots, a_{n-1}]\) 应用二元结合运算符 \(\oplus\)（即满足 \((a \oplus b) \oplus c = a \oplus (b \oplus c)\) 的运算符），从而生成以下集合：\([a_0, (a_0 \oplus a_1), \dots, (a_0 \oplus a_1 \oplus \cdots \oplus a_{n-1})]\)。

扫描操作的输出是一个向量，而归约操作则不同，后者只对向量中的单个元素感兴趣并因此进行计算。

扫描是许多并行算法的构建块。一些应用包括：

- 基数排序，
- 多项式求值，
- 递归求值。

Thrust 提供了一小套用于计算前缀和的算法。这些包括：

- thrust::inclusive_scan：与输入元素关联的结果包含该元素的贡献。默认的二元运算是求和。
- thrust::exclusive_scan：与输入元素关联的结果不包含该元素的贡献。因此输出序列为 [I, (a0 ⊕ a1), ..., (a0 ⊕ a1 ⊕ ... ⊕ a_{n-2})]，其中 I 是 ⊕ 的单位元（例如，求和时为 0）。
- thrust::transform_inclusive_scan：在对输入向量应用一元函数后进行的包含性扫描。
- thrust::transform_exclusive_scan：先进行变换，再进行不包含性扫描。

以下简短程序说明了这些算法产生的结果：

```
// File : scan_example.cu

#include <thrust/scan.h>

//**********************************************************************

int main ()
{
    int data[] = { 10, 1, 34, 7, 8, 10, 17 };
    int numItems = sizeof(data)/sizeof(int);
    thrust::host_vector < int >h_data (data, data + numItems);
    thrust::host_vector < int >h_r;

    thrust::device_vector < int >d_data(h_data);
    thrust::device_vector < int >d_r(numItems);

    thrust::inclusive_scan(d_data.begin(), d_data.end(), d_r.begin());
    h_r = d_r;
    printf("Inclusive scan : ", h_r);
    // Output is:
    // Inclusive scan : 10 11 45 52 60 70 87

    thrust::exclusive_scan(d_data.begin(), d_data.end(), d_r.begin());
    h_r = d_r;
    printf("Exclusive scan : ", h_r);
    // Output is:
    // Exclusive scan : 0 10 11 45 52 60 70

    thrust::inclusive_scan(d_data.begin(), d_data.end(), d_r.begin(), thrust::multiplies<int>());
    h_r = d_r;
    printf("Inclusive scan product : ", h_r);
    // Output is:
    // Inclusive scan product : 10 10 340 2380 19040 190400 3236800
    return 0;
}
```

扫描算法的一个更有意义的示例体现在求解 DNA 序列比对问题上，如第 10.8.2 节所述。

## 10.4.5 数据管理与重排

Thrust 提供了多种操作向量元素的方式，允许选择性复制、替换、删除或分区。提供的算法如下：

- thrust::copy：将一个向量复制到另一个向量。
- thrust::remove：删除所有与提供的值匹配的元素。
- thrust::replace：将所有与提供的值匹配的元素替换为新值。
- thrust::remove_copy：在复制到另一个向量的过程中进行删除。
- thrust::replace_copy：在复制到另一个向量的过程中进行替换。
- thrust::unique：从每组相同的连续元素中，除第一个元素外全部删除。
- thrust::unique_copy：在复制到另一个向量的过程中，仅复制每组相同连续元素的第一个元素。
- thrust::unique_by_key：对两个向量应用与 thrust::unique 相同的操作，一个作为键，一个作为值。键向量是标识组的那个向量。
- thrust::unique_by_key_copy：与前一个相同，区别在于数据被复制到另外两个向量。
- thrust::partition：根据谓词仿函数的值重新排序序列的元素。返回 true 的所有元素都放在返回 false 的元素之前。各组内部的元素相对顺序不保留。这相当于快速排序中使用的 partition 函数。
- thrust::partition_copy：与前一个相同，但重新排序后的序列存储在另一个向量中。

上述算法还扩展了带有谓词版本，它们执行过滤操作（替换、删除等）的条件不是匹配特定值，而是谓词仿函数返回 true。这些算法包括 thrust::copy_if、thrust::remove_if、thrust::replace_if、thrust::replace_copy_if、thrust::remove_if 和 thrust::remove_copy_if。

修改向量长度或输出大小不同的新向量的算法将返回一个指向新向量末尾的迭代器。该点之后的任何数据都应被忽略。

