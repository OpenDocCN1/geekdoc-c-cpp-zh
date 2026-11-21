

print *, text
do i = 1, size (a, dim=1)
   print *, a(i,:)
end do
end subroutine Print_matrix
end program Shift_demo

运行此程序时，输出如下：

```
initial configuration
11 12 13 14
21 22 23 24
31 32 33 34
41 42 43 44
after dimension 1 shift
31 32 33 34
41 42 43 44
0 0 0 0
0 0 0 0
after dimension 2 shift
33 34 0 0
43 44 0 0
0 0 0 0
0 0 0 0
```

**转置** 内置过程将二维矩阵沿其对角线翻转。由于转置必须以列优先和行优先两种模式处理数组元素，因此它可以代表计算机内存和通信系统的极端情况。“双分带宽”一词涉及机器一半与另一半交换数据的能力。双分带宽通常是衡量机器扩展能力的关键指标。

**重塑** 内置函数用于将数组元素从一个维度重新排列到另一个维度。我们之前看到，**重塑** 用于在初始化表达式中将一维数组转换为二维数组。一维数组按行优先排列，以便于阅读，使其看起来像教科书中的矩阵表示。**重塑** 内置函数用于从中正确创建二维矩阵（参见规则 93）。

**点积** 和 **矩阵乘法** 内置函数是变换，因为对于输入矩阵中的每个点，都同时使用了行优先和列优先访问。

## 用户定义的元素函数

用户定义的元素过程也适用于数据并行模型（参见规则 128）。此类过程的编写方式仿佛它们接受标量参数并返回标量结果。然后，编译器可以在任何秩和形状的数组表达式中使用它们。例如，这里是一个返回圆锥体体积的简单元素函数，随后是对它的调用：

```
elemental function Compute_cone_volume (radius, height) &
    result (volume)
    real, intent(in) :: radius, height
    real :: volume
    volume = 1.0/3.0 * PI * radius**2 * height
end function Compute_cone_volume
```

```
real, dimension(NO_OF_CONES) :: volumes, radii, heights
...
volumes = Compute_cone_volume (radii, heights)
```

## 条件操作

merge 内置函数非常适合实现“无分支”条件代码。前两个参数是可供选择的两个表达式。第三个参数是一个逻辑表达式，用于指示使用哪个选项。由于 merge 是元素过程，选择过程是逐元素执行的。输入参数必须具有相同的形状，结果也将与输入具有相同的形状。merge 内置函数中的所有三个参数在选择过程之前都会被求值；以这种方式执行时，生成的无分支代码可以被大多数编译器高度优化。

```
a = merge (b, d, b > PI)
```

where 语句和构造也提供了一种有条件地处理数组数据的方法。先对条件表达式求值。对于为真的元素，对其余数组表达式求值。在语句形式中，执行单个赋值。在构造形式中，可以有多个块，如下面两个示例所示：

```
where (abs (b) > 0.0) d = a / b
```

```
where (0.0 <= b .and. b <= PI)
    a = b
else where (PI < b .and. b <= 2*PI)
    a = -(2*PI - b)
else where
    a = d
end where
```

这些条件操作通常通过处理所有计算（无论是否需要），然后分配所需结果并丢弃其余部分来实现。对于高并行度和相对较小的表达式，这种编程风格可以非常快。

然而，当存在需要花费一些时间来计算的复杂表达式时，计算结果然后丢弃它们似乎很浪费。因此，一种替代方法是将所需的输入数据元素压缩到更短的数组中，使用此数据子集运行表达式，然后将数据恢复到其原始形状。pack 和 unpack 内置函数用于此任务。

```
real :: raw_data(:)
logical :: non_zeros(size(raw_data))
real, allocatable :: short_data(:)
integer :: alloc_stat
...
non_zeros = abs(raw_data) > 0.0
allocate(real :: short_data(count(non_zeros)), &
stat=alloc_stat)
short_data = pack(array=raw_data, mask=non_zeros)
...
raw_data = unpack(vector=short_data, mask=non_zeros, &
field=raw_data)
```

元素方法用于条件操作，当真值与假值的比率较高且条件表达式相当简单时效果最好。当数据变得稀疏，或条件表达式复杂时，压缩技术通常是最佳选择。

## 归约操作

归约操作是一种多对一操作。最常见的是求和，由 sum 和 count 内置函数表示。其他结合操作，由 product、minval、maxval、all 和 any 内置函数表示，也执行归约操作。

```
real, allocatable :: a(:)
real :: total
logical, allocatable :: valid_cases(:)
integer :: n_valid
...
total = sum ( a )
n_valid = count ( valid_cases )
```

与广播一样，归约是一种通信操作。但是，存在用于并行执行归约操作的快速算法。其中一种是并行执行 Np 个部分归约，然后在 log(Np) 步骤中合并部分归约以获得单个结果。

特别是对于浮点求和，并行结果在数值上可能与等效标量 do 循环代码获得的结果略有不同。这是由于中间计算的舍入不同，而这种差异是由计算顺序不同造成的。通常可以忽略这种差异，因为由于浮点算术的性质，在没有了解正在归约的数据及其在数组中的顺序的情况下，很难说哪个结果“更正确”。

## 12.2.2 OpenMP

## 161. 使用 OpenMP API 创建并行执行的代码段。

OpenMP 应用程序编程接口（API）是一组指令和过程，允许程序员将代码段定位为并行执行。当遇到由 OpenMP 编译器指令定义的并行代码段时，在并行区域期间会创建一个并行线程团队。因此，它是 fork/join 模型的一个示例；单个线程在执行的一部分中分叉为一个并行线程团队。每个线程可以在不同的处理元素上执行。完成后，线程重新连接以再次形成单个执行线程。每个线程可以访问共享数据（对所有 OpenMP 线程可见）和私有数据（为每个线程复制）。OpenMP 定位特定代码段的能力与消息传递模型不同，后者通常在编写或重写任何代码之前需要进行大量规划。当使用自由源代码形式时，指令使用哨兵“!$omp”作为前缀。当你编译包含此类指令的代码时，编译器通常会因为前导感叹号而将这些指令读取为注释语句。要激活指令，需要设置或指定编译器标志，编译器将处理指令并生成用于并行执行的程序。要指示代码的并行区域，使用 parallel 指令：

```
! ... serial region of code
!$omp parallel
   ! ... parallel region of code
!$omp end parallel
! ... serial region of code
```

并行区域上的子句指示区域内的变量是共享的（即，所有线程共享每个变量的单个副本）还是私有的（即，变量被复制，以便每个线程都有自己的副本）。作为特殊情况，还可以指示用作归约操作一部分的变量。

可以在并行区域内使用 do“工作共享”指令并行处理循环。然后将循环的迭代划分给并行线程：

