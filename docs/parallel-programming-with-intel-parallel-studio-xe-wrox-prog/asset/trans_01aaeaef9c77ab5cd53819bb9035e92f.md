

## 组织数据以辅助自动向量化

有时自动向量化会失败，因为在可向量化循环中对数据的访问不是连续的。

你可以在单条128位SSE指令中直接从内存加载四个连续的32位数据项。如果访问不是连续的，则需要重新排序代码以实现自动向量化。

在处理包含大量无意义数据项的旧版代码时，一些程序员会编写包装函数并使用中间数据结构，以使自动向量化成为可能。

### 非单位步长

考虑以下矩阵乘法示例。嵌套循环导致对数组c的访问不是连续的（即非单位步长）：

```cpp
double a[4][4], b[4][4], c[4][4];
for (int j = 0; j < 4; j++)
    for (int i = 0; i < 4; i++)
        c[i][j] = a[i][j]+b[i][j];
```

该示例按行循环，这意味着向量指令中的数据项不会相邻。编译器报告如下：

```
elem2.cpp(15) : (col. 3) remark: loop was not vectorized: not inner loop.
elem2.cpp(16) : (col. 4) remark: loop was not vectorized: vectorization possible but seems inefficient.
```

但是，可以通过更改数据存储顺序，从而更改循环顺序，使代码可向量化：

```cpp
double a[4][4], b[4][4], c[4][4];
for (int j = 0; j < 4; j++)
    for (int i = 0; i < 4; i++)
        c[j][i] = a[j][i]+b[j][i];
```

编译器现在将报告成功：

```
elem2.cpp(15) : (col. 1) remark: loop was not vectorized: not inner loop.
elem2.cpp(16) : (col. 2) remark: LOOP WAS VECTORIZED.
```

请注意，数组a和b仍然按行访问，因此具有非单位步长。

图4-7展示了二维数组的列在内存中是连续存储的，但其行元素在内存中是带有间隔（或步长）存储的。通过按列而非按行遍历此类数组，向量化成为可能。

### 数组结构 vs 结构数组

目前使用的最简单的数据结构是数组，它包含可通过序数索引访问的连续数据项集合，因此非常适合向量化。作为数组结构（SOA）组织的数据也是向量化的理想候选者，因为它仍然在数组级别进行。但是，作为结构数组（AOS）组织的数据，虽然是封装数据的绝佳格式，却是向量编程的不理想候选者。

![](img/6cf231bd95f5ddb5207149d4a602ff55_136_0.png)

图4-7：访问二维数组时的步长值

### 帮助编译器进行向量化

为确保正确的代码生成，编译器将任何假定的依赖视为已证明的依赖，从而阻止向量化。编译器总是在无法证明不存在依赖的地方假定存在依赖。但是，如果你确定某个循环可以安全地向量化并且可以忽略任何依赖，可以通过以下方式告知编译器。

### 使用#pragma ivdep

告知编译器循环内不存在依赖的一种方法是在循环前紧跟放置#pragma ivdep。该pragma仅适用于紧随其后的单个循环，而不适用于所有后续循环。请注意，编译器只会忽略假定的依赖；它不会忽略任何可以证明的依赖。只有在你知道假定的循环依赖可以安全地忽略时，才使用#pragma ivdep。

如果k的值未知，则以下示例在没有ivdep关键字的情况下不会向量化，因为它可能是负数：

```cpp
#pragma ivdep
for (int i = 0; i < m; i++)
    a[i] = a[i + k] * c;
```

### 使用restrict关键字

重写有关重叠数组假设的另一种方法是在声明指针时对指针使用restrict关键字。在指针声明中使用restrict关键字会告知编译器，它可以假设在指针的生命周期内，只有这个单一指针可以访问它所寻址的数据——也就是说，没有其他指针或数组会使用相同的数据空间。通常，只需限制与任何赋值语句左侧相关联的指针即可，如以下代码示例所示。没有restrict关键字，代码将不会向量化。

```cpp
void f(int n, float *x, float *y, float *restrict z, float *d1, float *d2)
{
    for (int i = 0; i < n; i++)
    {
        z[i] = x[i] + y[i]-(d1[i]*d2[i]);
    }
}
```

restrict关键字是C99标准的一部分，因此你需要在编译器中启用C99（使用/Qstd=c99）或使用/Qrestrict选项来强制编译器识别restrict关键字。

### 使用#pragma vector always

如果编译器认为向量化没有优势，则不会向量化，并发出以下消息：

```
C:\Multiplicity.CPP(11): (col. 5) remark: loop was not vectorized: vectorization possible but seems inefficient.
```

如果你想强制编译器向量化循环，请在程序中紧随其后的循环之前立即放置#pragma vector always，如以下代码所示：

```cpp
void vec_always(int *a, int *b, int m)
{
    #pragma vector always
    for(int i = 0; i <= m; i++)
        a[32*i] = b[99*i];
}
```

同样，它仅适用于紧随其后的循环；其用法指示编译器向量化紧随其后的循环，前提是这样做是安全的。你可以使用#pragma vector always来覆盖在决定是否向量化时的任何效率启发式，并向量化非单位步长或未对齐的内存访问。只有在安全的情况下，循环才会被向量化。即使在嵌套循环之前放置了#pragma vector always，外层循环也不会被向量化。

### 使用#pragma simd

你可以使用#pragma simd告诉编译器向量化紧随其后的单个循环。此选项比其他向量化pragma更危险，因为它强制编译器向量化循环，即使这样做不安全。这补充了但不取代完全自动的方法。你可以将#pragma simd与一系列子句一起使用，包括：

- vectorlength (n1[,n2]...)，其中n是向量长度，必须是值为2、4、8或16的整数。如果指定了多个整数，编译器将从中选择。
- private (var1[,var2]...)，其中var必须是标量变量。循环的每次迭代中都使用每个变量的私有副本。每个副本在进入循环前都会采用变量可能具有的任何初始值。循环最后一次迭代中使用的变量副本的值会被复制回原始变量。多个子句将作为并集合并。
- linear (var:step1[ ,var2:step2 ] ...)，其中var是标量变量，step是编译时正整数常量表达式。对于标量循环的每次迭代，var1按step1递增，var2按step2递增，以此类推。多个子句将作为并集合并。
- reduction (oper:var1[ ,var2 ] ...)，其中oper是归约运算符，如+、-或*，var是标量变量。编译器以类似于OpenMP归约子句的方式，将oper指示的向量归约应用于列出的变量。
- [no]assert，指示编译器在向量化失败时断言（或不断言）。默认值为noassert。请注意，使用assert会将向量化失败从警告变为错误。

有关OpenMP的更多信息，请参见第8章。

以下是使用#pragma simd的示例：

```cpp
#pragma simd private(b)
for (i=0; i<MAXIMUS; i++ )
{
    if (a[i] > 0 )
    {
    b = a[i];
    a[i] = 1.0/a[i];
    }
    if (a[i] > 1 )a[i] += b;
}
```

编译器将报告成功，并显示以下消息：

```
C:Multicore/cpp (42): (col. 4) remark: SIMD LOOP WAS VECTORIZED.
```

在编译器命令行上放置负选项/Qsimd-将禁用代码中的任何#pragma simd语句。

### 使用#pragma vector [unaligned]

如果使用对齐数据（对于IA-32处理器从32位边界开始，对于64位处理器从64位边界开始），编译器也可以编写更高效的代码。如果编译器无法确定数据对象是否对齐，它将始终假设其未对齐。针对未对齐数据的编码比针对对齐数据的编码效率低。你可以始终通过使用以下两个pragma来覆盖编译器的保守倾向：

- #pragma vector aligned— 在向量化时，指示编译器对所有数组引用使用对齐数据移动指令。
- #pragma vector unaligned— 在向量化时，指示编译器对所有数组引用使用未对齐数据移动指令。

