

### (ii) 选择机制

DAP FORTRAN中受限维度的选择机制使用整数、逻辑和整数向量索引，如§3.4.2所述。向量或间接索引不能作为对所有行或所有列的投影。然而，此技术不能用于非受限维度，因为这将暗示每个PE中有单独索引的内存，而硬件不支持此功能。

来自受限维度的所有选择都会降低秩，选择性更新（参见§4.3.1）除外。因此，从矩阵中选择要么给出单个向量，要么给出单个标量，而从向量中选择始终给出一个标量。没有范围选择机制，且逻辑选择必须产生唯一结果。以下给出了这些选择机制的示例，针对以下声明：

```
REAL M(),V( )
INTEGER I,J,VI( )
LOGICAL ML(),VL( )
M(I,) row I of M,
M(,J) column J of M,
M(I,J) element I,J of M,
V(I) element I of V,
M(VL,) row of M,
M(,VL) column of M,
M(ML) element of M,
V(VL) element of V,
M(VI,) vector containing M(VI(I),I) in element I,
M(,VI) vector containing M(I,VI(I)) in element I.
```

在这些示例中，向量和逻辑矩阵必须且只能有一个元素设置为真，且整数向量VI的所有元素必须在1到N的范围内。DAP FORTRAN通过允许在上述示例中用合适的表达式替代变量，对索引进行了泛化。

路由也可以作为索引操作应用，在任一受限维度中使用+或-符号，示例如下。

- V(+) 将V向左移动一位，
- V(-) 将V向右移动一位，
- M(+, -) 将M向北移动一位，
- M(-, +) 将M向南移动一位，
- M(+, +) 将M向西移动一位，
- M(-, -) 将M向东移动一位，
- M(+) 将M向左移动一位，视为长向量，
- M(-) 将M向右移动一位，视为长向量。

大于一位的移位通过使用函数来表示。

### (iii) 数组赋值

赋值左侧的索引表达式指定要更新的变量选择。这种选择性赋值可用于使赋值符合；例如，向量表达式可以赋值给矩阵中的任何有效向量选择。或者，选择也可以允许更新一系列值，其中表达式和左侧符合。在这种情况下，选择仅指示哪些元素要赋值，哪些元素保持不变。例如，考虑使用逻辑矩阵或逻辑向量索引：

```
M(LM) = <matrix expression>
M(VL,) = <matrix expression>
```

在这两种情况下，之前对右侧索引施加的限制不再适用。逻辑矩阵LM或逻辑向量VL可以有多个元素为真。因此LM选择一组要更新的元素，VL选择一组行向量。在这两种情况下，选定用于更新的元素取自矩阵表达式中的对应元素，未选定的元素保持不变。

### (iv) 函数

因为DAP FORTRAN中的表达式可以是矩阵值或向量值，所以函数子程序定义已扩展为包括矩阵和向量值函数，以及更常见的标量值函数。函数的类型在函数语句中声明。因此

```
REAL MATRIX FUNCTION MATMULT
```

声明一个名为MATMULT的函数，它返回实矩阵值结果。

除了扩展用户定义的函数外，标准或内置的FORTRAN函数已被设为多态。它们返回与参数相同类型的值，矩阵和向量类型并行求值。引入DAP FORTRAN的其他内置函数包括数据操作函数、移位函数、选择函数和归约函数。归约函数在受限维度的一个或两个维度上运行，使用算术、关系或逻辑运算符。以下给出了一些示例。

- ALL .AND. 对行和列
- ANY .OR. 对行和列
- ANDROWS .AND. 对行
- ORCOLS .OR. 对列
- SUM + 对行和列
- MAXP >= 对行和列（仅给出逻辑位置）

### (v) 示例

在一般映射示例中，DAP FORTRAN的代码与给定的一般并行构造（§4.3.2）非常相似。这是因为问题的大小映射到DAP数组或DAP FORTRAN中的受限维度。然而，该代码仅适用于N ≤ 64（32）。数组ALPHABET和WORD还必须用空格填充到长度64或32。

```
CHARACTER VECTOR FUNCTION WORD(ALPHABET, INDEX)
CHARACTER ALPHABET(*)
INTEGER INDEX
WORD = MAT(ALPHABET)(INDEX:)
RETURN
END
```

请注意，此处语法要求表达式用括号括起来才能对其进行索引。

### (vi) 矩阵乘法示例

同样由于受限维度，以下给出的代码乘积小于或等于DAP大小的矩阵。使用的算法变体是外积，具有N²并行性（§5.3.3）。

```
REAL MATRIX FUNCTION MATMULT(A,B,N)
REAL A(*,*), B(*,*)
INTEGER I
MATMULT = 0
DO 10 K = 1,N
10   MATMULT = MATMULT + MATC(A(:K))*MATR(B(K,:))
RETURN
END
```

DAP FORTRAN中也可以构造矩阵乘法一般表达式的变体，用于16 x 16大小的矩阵，16是64^2的立方根：

```
MATMULT(ROW (I3), AND, COL (J3)) = SUM-4-SQUARE(
MATC-4-SQUARE(A,I1,J1)
MATR-4-SQUARE(B,I2,J2)
,I3,J3)
```

其中SUM-4-SQUARE和MATR-4-SQUARE是用户定义的函数（Jesshope和Craigie 1980），它们模拟一个16^3 DAP，使用在64^2 DAP数组上的对称低阶交错（Jesshope 1980c）。

## 4.3.3 FORTRAN 8X——新FORTRAN标准

虽然在上述DAP FORTRAN中，语言中的并行数据对象映射到目标架构，但大约在同一时期提出的其他语言采用了非受限方法，将结构并行性引入FORTRAN。两个这样的示例是BSP FORTRAN编译器，它结合了向量化能力和数组构造的优点（Burroughs 1979c，Austin 1979），以及VECTRAN，一种由IBM开发的基于FORTRAN的实验语言，由Paul和Wilson（1975，1978）的论文描述。

显然，针对特定数组和向量架构分别开发许多语言并非理想情况。出于此原因，ANSI X3J3委员会决定将数组扩展视为要添加到他们当时正在考虑的新FORTRAN标准中的功能。这一决定最初在制定FORTRAN 77标准的ANSI委员会中被考虑，但当时被搁置，并建议将其考虑纳入下一个标准。这些数组功能中的许多都基于DAP FORTRAN、BSP FORTRAN和VECTRAN等语言中发现的构造。这些审议始于近十年前，但在撰写本文时，X3J3委员会刚刚对下一个FORTRAN标准的草案规范进行了投票。这被称为FORTRAN 8X，该名称反映了完全ANSI批准的预期日期，即198X年。序列（66，77，88）看起来越来越不可能，因为标准只有在委员会考虑公众审查的回复后才会批准。事实上，委员会在就供评论的草案规范达成一致方面遇到困难，因为许多代表认为语言正在变得过大。

所提议标准的新功能，这里感兴趣的是那些涉及数组和数组处理的功能（进程或任务并行性不是语言的新增功能之一）。此处描述的功能

