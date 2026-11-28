

```
fbufget(C, fh, bfmt, r, c):

C:       colvector   made by bufio()
fh:      1 x 1
bfmt:    1 x 1
r:       1 x 1
c:       1 x 1
result:  r x c
```

```
bufbfmtlen(bfmt):

bfmt: 1 x 1
result: 1 x 1
```

```
bufbfmtisnum(bfmt):

bfmt: 1 x 1
result: 1 x 1
```

### 诊断

bufio() 不会失败。
bufbyteorder(C) 不会失败。bufbyteorder(C, byteorder) 如果 byteorder 不是 1 或 2，则会中止并报错。
bufmissingvalue(C) 不会失败。bufmissingvalue(C, version) 如果 version < 100 或 version > staversion()，则会中止并报错。
bufput(C, B, offset, bfmt, X) 如果 B 太短无法接收结果，offset 超出范围，bfmt 无效，或者 bfmt 是字符串格式而 X 是数值（或反之），则会中止并报错。将空矩阵放入会导致 0 字节被插入缓冲区，这不是错误。
bufget(C, B, offset, bfmt, ...) 如果 B 太短，offset 超出范围，或 bfmt 无效，则会中止并报错。读取零行或零列会导致返回空结果，这不是错误。
fbufput(C, fh, bfmt, X) 如果 fh 无效，bfmt 无效，或者 bfmt 是字符串格式而 X 是数值（或反之），则会中止并报错。将空矩阵放入会导致写入 0 字节，这不是错误。可能发生 I/O 错误；使用 fstatust() 检测它们。
fbufget(C, fh, bfmt, ...) 如果 fh 无效或 bfmt 无效，则会中止并报错。读取零行或零列会导致返回空结果，这不是错误。可能发生文件结束和 I/O 错误；使用 fstatust() 检测它们。
bufbfmtlen(bfmt) 和 bufbfmtisnum(bfmt) 如果 bfmt 无效，则会中止并报错。

### 另请参见

- [M-5] fopen() — 文件 I/O
- [M-4] io — I/O 函数

## [M-5] byteorder() — 计算机使用的字节序

### 语法

```
real scalar byteorder()
```

### 描述

byteorder() 如果计算机是 HILO（先记录最高有效字节），则返回 1；如果是 LOHI（先记录最低有效字节），则返回 2。

### 注释

假设值 00 和 01 记录在内存位置 58 和 59，并且你知道那里记录的是一个 2 字节整数。这个 2 字节数应如何解释：作为 0001（表示 1）还是 0100（表示十进制的 256）？对于不同的计算机，答案各不相同。对于 HILO 计算机，该数应解释为 0001。对于 LOHI 计算机，该数解释为 0100。

无论如何，这都无关紧要，因为计算机与自身保持一致。然而，当我们写入可能在使用不同字节序的计算机上读取的二进制文件，或从使用不同字节序的计算机读取文件时，就会出现问题。

Stata 和 Mata 会自动为你处理这些问题，因此你可能希望停止阅读。但是，byteorder() 是解决方案所基于的工具。如果你打算基于自己的二进制文件格式编写代码，或编写代码来处理他人的二进制文件，那么你可能需要使用它。

字节序问题有两种流行的解决方案：(1) 使用已知字节序写入文件，或 (2) 使用方便的任意字节序写入文件，并在文件中记录所使用的字节序。StataCorp 倾向于使用第二种，但其他关心此问题的人已使用过这两种方案。

在方案 (1) 中，通常约定文件将以 HILO 顺序写入。如果你使用的是 HILO 计算机，则以普通方式写入和读取文件，完全忽略该问题。但是，如果你使用的是 LOHI 计算机，则必须在将字节放入文件之前反转字节。如果你编写的代码旨在在两种计算机上执行，则必须为两种情况编写代码，并且在读取和写入文件时都必须考虑该问题。

在方案 (2) 中，文件根据所使用的计算机写入 LOHI 或 HILO。但是，在文件开头会记录字节序。读取文件时，你将文件中记录的顺序与计算机的顺序进行比较，如果它们不同，则反转字节。

Mata 缓冲 I/O 实用程序会自动为你反转字节。另请参见 [M-5] bufio()。

### 符合性

byteorder():
结果：1 x 1

### 诊断

无。

### 另请参见

- [M-5] buflist() — 缓冲（二进制）I/O
- [M-5] staversion() — 正在使用的 Stata 版本
- [M-4] programming — 编程函数

## [M-5] C() — 创建复数

### 语法

```
complex matrix C(numeric matrix A)
complex matrix C(real matrix R, real matrix I)
```

### 描述

C(A) 将 A 转换为复数并返回。如果 A 已经是复数，C(A) 返回 A。如果 A 是实数，C(A) 返回 A+0i——将其强制转换为复数。因此，编写 C(A) 即可确保矩阵被视为复数。

C(R, I) 返回复数矩阵 R+iI，并且比替代方案 R + I:*1i 更快。

### 注释

Mata 的许多函数都是重载的，这意味着它们在给定实数参数时返回实数，在给定复数参数时返回复数。给定实数参数时，如果结果无法表示为实数，则返回缺失值。因此 sqrt(-1) 计算结果为缺失值，而 sqrt(-1+0i) 为 1i。

C() 是将可能是实数的参数快速转换为复数的方法。你可以编写
result = sqrt(C(x))

如果 x 已经是复数，C() 不做任何操作；如果 x 是实数，C(x) 返回其复数等价形式。

C() 的两参数版本使用较少。C(R, I) 字面上等价于 R :+ I:*1i，这意味着 R 和 I 只需 c-符合即可。

例如，C(1, (1,2,3)) 计算结果为 (1+1i, 1+2i, 1+3i)。

### 符合性

C(A):
A: r x c
结果：r x c
C(R, I):
R: r1 x c1
I: r2 x c2，R 和 I 需 c-符合
结果：max(r1,r2) x max(c1,c2)

### 诊断

C(Z)，如果 Z 是复数，则字面上返回 Z 而非 Z 的副本。这使得对复数参数应用 C() 的执行立即完成。

在 C(R, f) 中，只要 R[i, j] 或 f[i, j] 缺失，结果的 i,j 元素就会缺失。例如，C((1,3,.), (.,2,4)) 结果为 (., 3+2i, .)。如果 R[i,j] 和 f[i,j] 都缺失，则将使用 R[i,j] 的值；例如，C(.a, .b) 结果为 .a。

### 另请参见

- [M-5] Re() — 提取实部或虚部
- [M-4] scalar — 标量数学函数
- [M-4] utility — 矩阵实用函数

## [M-5] c() — 访问 c() 值

### 语法

`scalar c(string scalar name)`

返回的是实数或字符串标量，具体取决于 name 的值。

### 描述

c(name) 返回 Stata 的 c 类值；另请参见 [P] creturn。

不要将 c() 与 C() 混淆，C() 将实数参数转换为复数；另请参见 [M-5] C()。

### 注释

另请参见 [P] creturn，或者在 Stata 中键入

`. creturn list`

以查看 c() 中存储的内容。特别有用的 c() 值包括

- `string c("current_date")`
- `string c("current_time")`
- `string c("os")`
- `string c("dirsep")`

### 符合性

c(name):
name: 1 x 1
结果：1 x 1

### 诊断

c(name) 根据请求的特定 c() 值返回字符串或实数。如果 name 是无效名称或包含未定义 c() 值的名称，则返回 ""。

### 另请参见

[M-4] programming — 编程函数

## [M-5] callersversion() — 获取调用者版本号

### 语法

real scalar callersversion()

### 描述

callersversion() 返回调用者设置的版本（另请参见 [M-2] version），或者如果调用者未设置版本，则返回编译调用者所用的 Stata 版本。

### 注释

callersversion() 是 [M-2] version 得以工作的方式。假设你已编写函数 real matrix useful(real matrix A, real scalar k)

并假设如果 A 为空，useful() 会中止并报错。你在 Stata 11 时代编写了 useful()。对于 Stata 12，你希望修改 useful()，使其在 A 为空时返回 J(0,0,.)，但你希望为旧的 Stata 11 调用者和程序保持当前行为。你可以这样做：

```
real matrix useful(real matrix A, real scalar k)
{
    ...
    if (callersversion()>=12) {
        if (rows(A)==0 | cols(A)==0) return(J(0,0,.))
    }
    ...
}
```

### 符合性

callersversion():
结果：1 x 1

### 诊断

无。

### 另请参见

[M-2] version — 版本控制
[M-4] programming — 编程函数

