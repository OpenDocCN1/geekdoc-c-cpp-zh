# Stata：统计、图形、数据管理：Release 12





由 Internet Archive 于 2022 年数字化，资金由 Kahle/Austin Foundation 提供

## [M-4] 函数索引与指南

## [M-4] intro — 函数索引与指南

### 目录

| [M-4] 条目 | 描述 |
| :--- | :--- |
| **数学** | |
| matrix | 矩阵函数 |
| solvers | 矩阵求解器和逆矩阵 |
| scalar | 标量函数 |
| statistical | 统计函数 |
| mathematical | 其他重要函数 |
| **实用与操作** | |
| standard | 标准矩阵 |
| utility | 矩阵实用函数 |
| manipulation | 矩阵操作函数 |
| **Stata 接口** | |
| stata | Stata 接口函数 |
| **字符串、I/O 与编程** | |
| string | 字符串操作函数 |
| io | I/O 函数 |
| programming | 编程函数 |

### 描述

本节中的条目按用途对函数提供索引。

### 注释

下一节，即 [M-5] 节，将按字母顺序介绍所有 Mata 函数。

### 另请参见

- [M-6] intro — Mata 手册简介

### 目录

| [M-5] 手册条目 | 函数 | 用途 |
|---|---|---|
| **控制台输出** | | |
| printf() | printf()<br>sprintf() | 显示<br>将内容显示到字符串 |
| errprintf() | errprintf() | 显示错误消息 |
| display() | display() | 显示解释 SMCL 的文本 |
| displayas() | displayas() | 设置是否显示输出 |
| displayflush() | displayflush() | 刷新终端输出缓冲区 |
| liststruct() | liststruct() | 列出结构体的内容 |
| more() | more()<br>setmore()<br>setmoreonexit() | 创建 ---more--- 条件<br>查询或设置 more 为开或关<br>在退出时设置 more 为开或关 |
| **文件目录** | | |
| direxists() | direxists() | 目录是否存在 |
| dir() | dir() | 文件列表 |
| chdir() | pwd()<br>chdir()<br>mkdir()<br>rmdir() | 获取当前工作目录<br>更改当前工作目录<br>创建新目录<br>删除目录 |
| **文件管理** | | |
| findfile() | findfile() | 查找文件 |
| fileexists() | fileexists() | 文件是否存在 |
| cat() | cat() | 将文件读入字符串矩阵 |
| unlink() | unlink() | 删除文件 |
| adosubdir() | adosubdir() | 获取文件的 ado 子目录 |

### 文件 I/O

- **fopen()**
  - fopen() 打开文件
  - fclose() 关闭文件
  - fget() 读取 ASCII 文件的一行
  - fgetnl() 同上，但包含换行符
  - fread() 按二进制文件读取 k 个字节
  - fput() 将一行写入 ASCII 文件
  - fwrite() 将 k 个字节写入二进制文件
  - fgetmatrix() 读取矩阵
  - fputmatrix() 写入矩阵
  - fstatus() 上一次 I/O 命令的状态
  - ftell() 报告文件中的位置
  - fseek() 定位到文件中的位置
  - ftruncate() 在当前位置截断文件

- **ferrortext()**
  - ferrortext() 文件错误代码的错误文本
  - freturncode() 文件错误代码的返回代码

- **bufio()**
  - bufio() 初始化缓冲区
  - bufbyteorder() 重置（指定）字节顺序
  - bufmissingvalue() 重置（指定）缺失值编码
  - bufput() 复制到缓冲区
  - bufget() 从缓冲区复制
  - bufput() 复制到并写入缓冲区
  - bufget() 读取并从缓冲区复制
  - bufgetlen() 实用程序
  - bufmtisnum() 实用程序

### 文件名与路径操作

- **pathjoin()**
  - pathjoin() 连接路径
  - pathsplit() 分割路径
  - pathbasename() 路径基本名
  - pathsuffix() 文件后缀
  - pathrmssuffix() 删除文件后缀
  - pathisurl() 路径是否为 URL
  - pathisabs() 路径是否为绝对路径
  - pathscisuffix() 文件是否为 ASCII
  - pathstatasuffix() 文件是否为 Stata 文件
  - pathlist() 处理路径列表
  - pathsubsysdir() 替换系统目录
  - pathsearchlist() 用于查找文件的路径列表

### 描述

上述函数涉及

1. 在终端显示输出。
2. 读取和写入文件中的数据。

### 注释

要显示标量、向量或矩阵的内容，只需编写标量、向量或矩阵的标识即可：

```
: x

      1          2          3          4
1  .1369840784  .643220668  .5578016951  .6047949435
```

即使在程序中，也可以采用这种方法：

```
function example()
{
    ...
    "i am about to calculate the result"
    ...
    "the result is"
    b
}
```

另一方面，display() 和 printf()（参见 [M-5] display() 和 [M-5] printf()）将允许您更好地控制输出的外观。

话虽如此：您会发现许多 I/O 函数有两种形式：带下划线和不带下划线的名称，例如 _fopen() 和 fopen()。一如既往，以下划线开头的函数通常对其工作保持沉默，并返回指示成功或失败的标志。省略下划线的函数在出错时会中止并发出相应的错误消息。

### 参考文献

Gould, W. W. 2009. Mata Matters: File processing. Stata Journal 9: 599-620.

### 另请参见

[M-4] intro — 函数索引与指南





## [M-4] manipulation — Matrix manipulation

### 目录

| [M-5] 手册条目 | 函数 | 用途 |
| :--- | :--- | :--- |
| **转置** | | |
| transposeonly() | transposeonly() | 不共轭的转置 |
| _transpose() | _transpose() | 原地转置 |
| **对角线** | | |
| diag() | diag() | 从向量创建对角矩阵 |
| _diag() | _diag() | 替换矩阵对角线 |
| diagonal() | diagonal() | 将矩阵对角线提取为向量 |
| **三角 & 对称** | | |
| lowertriangle() | lowertriangle() | 提取下三角 |
| | uppertriangle() | 提取上三角 |
| sublowertriangle() | sublowertriangle() | 广义的 lowertriangle() |
| makesymmetric() | makesymmetric() | 使矩阵对称 (Hermitian) |
| **排序** | | |
| sort() | sort() | 对矩阵行排序 |
| | jumble() | 随机化矩阵行的顺序 |
| | order() | 有序行的排列向量 |
| | unorder() | 随机行的排列向量 |
| | _collate() | 按排列向量对矩阵排序 |
| uniqrows() | uniqrows() | 排序后的唯一行 |
| **编辑** | | |
| _fillingmissing() | _fillingmissing() | 更改矩阵以包含缺失值 |
| editmissing() | editmissing() | 替换矩阵中的缺失值 |
| editvalue() | editvalue() | 替换矩阵中的值 |
| editzero() | editzero() | 编辑矩阵以修正舍入误差 (zeros) |
| | editzerotol() | 同上，绝对容差 |
| edittoint() | edittoint() | 编辑矩阵以修正舍入误差 (integers) |
| | edittointtol() | 同上，绝对容差 |
| **排列向量** | | |
| inorder() | inorder() | 排列向量的逆 |
| | reorder() | 排列向量的逆序 |
| **矩阵与向量的相互转换** | | |
| vec() | vec() | 将矩阵转换为列向量 |
| | vech() | 将对称矩阵转换为列向量 |
| | invech() | 将列向量转换为对称矩阵 |
| rowshape() | rowshape() | 将矩阵重塑为 r 行 |
| | colshape() | 将矩阵重塑为 c 列 |
| **关联数组** | | |
| asarray() | asarray() | 在数组中存储或检索元素 |
| | asarray_*() | 实用程序 |

### 描述

上述函数用于操作矩阵，例如提取对角线和排序。

### 备注

操作与实用程序之间有一条细微的界限；另请参见

- [M-4] 实用程序 矩阵实用程序函数

### 另请参见

- [M-4] 简介 — 函数索引与指南

## [M-4] mathematical — Important mathematical functions

### 目录

| 手册条目 | 函数 | 用途 |
|---|---|---|
| | 基础 (另请参见 [M-4] 标量) | |
| sum() | rowsum() | 每行之和 |
| | colsum() | 每列之和 |
| | sum() | 总和 |
| | quadrowsum() | 每行四重精度求和 |
| | quadcolsum() | 每列四重精度求和 |
| | quadsum() | 四重精度总和 |
| runningsum() | running() | 向量的累积和 |
| | quadrunningsum() | 四重精度 runningsum() |
| minmax() | rowmin() | 按行最小值 |
| | colmin() | 按列最小值 |
| | min() | 总体最小值 |
| | rowmax() | 按行最大值 |
| | colmax() | 按列最大值 |
| | max() | 总体最大值 |
| | rowminmax() | 按行最小值和最大值 |
| | colminmax() | 按列最小值和最大值 |
| | minmax() | 总体最小值和最大值 |
| | rowmaxabs() | rowmax(abs()) |
| | colmaxabs() | colmax(abs()) |
| deriv() | deriv() | 数值导数 |
| | deriv_init() | 开始求导 |
| | deriv_init_*() | 设置详细信息 |
| | deriv() | 计算导数 |
| | deriv_result_*() | 访问结果 |
| | deriv_query() | 报告设置 |
| optimize() | optimize() | 函数最大化和最小化 |
| | optimize_init() | 开始优化 |
| | optimize_init_*() | 设置详细信息 |
| | optimize() | 执行优化 |
| | optimize_result_*() | 访问结果 |
| | optimize_query() | 报告设置 |
| | moptimize() | 函数优化 |
| | moptimize_ado_cleanup() | ado 后执行清理 |
| | moptimize_evaluate() | 在初始值处评估函数 |
| | moptimize_init() | 开始设置优化问题 |
| | moptimize_init_*() | 设置详细信息 |
| | moptimize_result_*() | 访问 moptimize() 结果 |
| | moptimize_query() | 报告设置 |
| | moptimize_util_*() | 用于编写求值器和处理结果的实用函数 |
| | fft() | 快速傅里叶变换 |
| | invfft() | 逆快速傅里叶变换 |
| | convolve() | 卷积 |
| | deconvolve() | convolve() 的逆 |
| | Corr() | 相关性 |
| | ftperiodogram() | 功率谱 |
| | ftpad() | 填充至 2 的幂次长度 |
| | ftwrap() | 转换为频率环绕顺序 |
| | ftunwrap() | 从频率环绕顺序转换 |
| | ftreime() | 改变信号的时间尺度 |
| | ftreqs() | 变换的频率 |
| | spline3() | 拟合三次样条 |
| | spline3eval() | 评估三次样条 |
| | polyeval() | 评估多项式 |
| | polysolve() | 求解多项式 |
| | polytrim() | 修剪多项式 |
| | polyderiv() | 多项式导数 |
| | polyinteg() | 多项式积分 |
| | polyadd() | 多项式相加 |
| | polymult() | 多项式相乘 |
| | polydiv() | 多项式相除 |
| | polyroots() | 查找多项式的根 |
| | halton() | 生成 Halton 或 Hammersley 集 |
| | ghalton() | 生成广义 Halton 序列 |
| | inbase() | 转换为指定进制 |
| | frombase() | 从指定进制转换 |

### 描述

上述函数是重要的数学函数，大多数人不会将其称为矩阵函数或标量函数，但它们使用矩阵和标量。

### 备注

其他数学函数，请参见

- [M-4] **矩阵** 矩阵数学函数
- [M-4] **标量** 标量数学函数
- [M-4] **统计** 统计函数

### 另请参见

- [M-4] 简介 — 函数索引与指南

### 目录

| 手册条目 | 语法 | 用途 |
|---|---|---|
| **特性** | | |
| trace() | trace() | 矩阵的迹 |
| det() | det() | 行列式 |
| dettriangular() | | 三角矩阵的行列式 |
| norm() | norm() | 矩阵和向量范数 |
| cond() | cond() | 矩阵条件数 |
| rank() | rank() | 矩阵秩 |
| **Cholesky 分解、求解器与逆变换** | | |
| cholesky() | cholesky() | Cholesky 平方根分解 A = GG' |
| cholsolve() | cholsolve() | 求解 AX = B 中的 X |
| cholinv() | cholinv() | 正定对称矩阵的逆 |
| invsym() | invsym() | 实对称矩阵求逆 |
| **LU 分解、求解器与逆变换** | | |
| lud() | lud() | LU 分解 A = PLU |
| lusolve() | lusolve() | 求解 AX = B 中的 X |
| luinv() | luinv() | 方阵的逆 |

### QR 分解、求解器与逆变换

- qrd() — QR 分解 A = QR
- qrp() — QR 分解 A = QRP'
- qrdr() — QR 分解 A = f(J,H)R1
- hqrd() — QR 分解 A = f(H,tau)R1P'
- hqrdp() — 返回 QX 或 Q'X, Q = f(H,tau)
- hqrdmuttq() — 返回 Q'X, Q1 = f(H,tau)
- hqrdmultgt() — 返回 Q = f(H,tau)
- hqrdq() — 返回 Q1 = f(H,tau)
- hqrdq1() — 返回 R
- hqrdr() — 返回 R1

- qrsolve() — 求解 AX = B 中的 X
- qrinv() — 矩阵的广义逆

### Hessenberg 分解 & 广义 Hessenberg 分解

- hessenbergd() — Hessenberg 分解 T = Q'XQ

- ghessenbergd() — 广义 Hessenberg 分解 T = Q'XQ

### Schur 分解 & 广义 Schur 分解

- schurd() — Schur 分解 T = U'AV; R = U'BA
- schurdgroupby() — 带结果分组的 Schur 分解

- gschurd() — 广义 Schur 分解 T = U'AV; R = U'BA
- gschurdgroupby() — 带结果分组的广义 Schur 分解

### 奇异值分解、求解器与逆变换

- svd() — 奇异值分解 A = UDV'
- svds() — 奇异值 s

- fullsvd() — 奇异值分解 A = USV'
- fulldiag() — 将 s 转换为 S

- svsolve() — 求解 AX = B 中的 X

- pinv() — Moore-Penrose 伪逆





### 三角求解器

| 手册条目 | 函数 | 用途 |
|---|---|---|
| solverlower() | solverlower() | 求解 AX = B 中的 X，A 为下三角矩阵 |
| solveupper() | solveupper() | 求解 AX = B 中的 X，A 为上三角矩阵 |

### 特征系统、幂与超越函数

| 手册条目 | 函数 | 用途 |
|---|---|---|
| eigensystem() | eigensystem() | 特征向量和特征值 |
| eigenvalues() | eigenvalues() | 特征值 |
| lefteigensystem() | lefteigensystem() | 左特征向量和特征值 |
| symeigensystem() | symeigensystem() | 对称矩阵的特征向量/特征值 |
| symeigenvalues() | symeigenvalues() | 对称矩阵的特征值 |
| eigensystemselect() | eigensystemselect*() | 选定的特征向量/特征值 |
| geigensystem() | geigensystem() | 广义特征向量/特征值 |
| matpowersym() | matpowersym() | 对称矩阵的幂 |
| matexpsym() | matexpsym() | 对称矩阵的指数运算 |
| matologym() | matologym() | 对称矩阵的对数 |

### 平衡化

| 手册条目 | 函数 | 用途 |
|---|---|---|
| _equilrc() | _equilrc() | 行/列平衡 |
| _equilr() | _equilr() | 行平衡 |
| _equilc() | _equilc() | 列平衡 |
| _perhapssequilrc() | _perhapssequilrc() | 必要时的行/列平衡 |
| _perhapssequilr() | _perhapssequilr() | 必要时的行平衡 |
| _perhapssequilc() | _perhapssequilc() | 必要时的列平衡 |
| rowscalefactors() | rowscalefactors() | 平衡化的行缩放因子 |
| colscalefactors() | colscalefactors() | 平衡化的列缩放因子 |

### LAPACK

| 手册条目 | 函数 | 用途 |
|---|---|---|
| lapack() | lapack() | LAPACK 线性代数函数 |
| LA.*() | LA.*() | |
| _flopin() | _flopin() | 将矩阵顺序从行优先转换为列优先 |
| _flopout() | _flopout() | 将矩阵顺序从列优先转换为行优先 |

#### 描述

上述函数是大多数人所称的数学矩阵函数。

#### 注释

对于其他数学函数，参见

- [M-4] scalar 标量数学函数
- [M-4] mathematical 重要数学函数

#### 另请参见

- [M-4] intro — 函数索引与指南

#### 目录

| [M-5] 手册条目 | 函数 | 用途 |

#### 参数与调用者偏好处理

| 手册条目 | 函数 | 用途 |
|---|---|---|
| args() | args() | 参数个数 |
| isfleeting() | isfleeting() | 参数是否为临时 |
| callersversion() | callersversion() | 获取调用者版本号 |
| favspeed() | favspeed() | 是否偏好速度而非空间 |

#### 高级解析

| 手册条目 | 函数 | 用途 |
|---|---|---|
| tokenget() | tokeninit() | 初始化解析环境 |
| | tokeninitstata() | 以 Stata 方式初始化环境 |
| | tokenset() | 设置/重置待解析字符串 |
| | tokengetall() | 解析整个字符串 |
| | tokenget() | 解析字符串的下一个元素 |
| | tokenpeek() | 预览下一个 tokenget() 结果 |
| | tokenrest() | 返回尚未解析的部分 |
| | tokenoffset() | 查询/重置字符串中的偏移量 |
| | tokenuchars() | 查询/重置空白字符 |
| | tokenpchars() | 查询/重置解析字符 |
| | tokenqchars() | 查询/重置引号字符 |
| | tokenallowownum() | 查询/重置数字解析 |
| | tokenallowowhex() | 查询/重置十六进制数解析 |

#### 访问外部变量

| 手册条目 | 函数 | 用途 |
|---|---|---|
| findexternal() | findexternal() | 查找全局变量 |
| | creexternal() | 创建全局变量 |
| | rmexternal() | 移除全局变量 |
| | nameexternal() | 外部变量名 |
| direxternal() | direxternal() | 获取现有全局变量列表 |
| valofexternal() | valofexternal() | 获取全局变量值 |

#### 中断键

- `setbreakintr()` 打开/关闭中断键中断
- `querybreakintr()` 中断键中断是否打开/关闭
- `breakkey()` 是否按下了中断键
- `breakkeyreset()` 重置中断键

#### 关联数组

- `asarray()` 在数组中存储或检索元素
- `asarray=*()` 实用程序例程
- `hash1()` Jenkins' 一次一个哈希

#### 杂项

- `assert()` 如果不为真则中止执行
- `asserteq()` 如果不相等则中止执行
- `c()` 访问 c() 值
- `sizeof()` 对象占用的字节数
- `swap()` 交换变量内容

#### 系统信息

- `byteorder()` 计算机使用的字节序
- `stataversion()` 正在使用的 Stata 版本
- `statasetversion()` 已设置的 Stata 版本

#### 退出

- `exit()` 终止执行
- `error()` 发出标准 Stata 错误消息
- `_error()` 发出带跟踪日志的错误消息

#### 另请参见

- [M-4] intro — 函数索引与指南

#### 目录

| [M-5] 手册条目 | 函数 | 用途 |
|---|---|---|
| 复数 | | |
| Re() | Re() | 实部 |
| | Im() | 虚部 |
| C() | C() | 构造复数 |
| 符号相关 | | |
| abs() | abs() | 绝对值（若为复数则为模长） |
| sign() | sign() | 符号函数 |
| | quadrant() | 值的象限 |
| dsign() | dsign() | 类 FORTRAN 的 DSIGN 函数 |
| conj() | conj() | 复共轭 |
| 超越函数与平方根 | | |
| exp() | exp() | 指数运算 |
| | ln(), log() | 自然对数 |
| | log10() | 以 10 为底的对数 |
| sqrt() | sqrt() | 平方根 |
| sin() | sin() | 正弦 |
| | cos() | 余弦 |
| | tan() | 正切 |
| | asin() | 反正弦 |
| | acos() | 反余弦 |
| | atan() | 反正切 |
| | arg() | 复数的反正切 |
| | atan2() | 两参数反正切 |
| | sinh() | 双曲正弦 |
| | cosh() | 双曲余弦 |
| | tanh() | 双曲正切 |
| | asinh() | 反双曲正弦 |
| | acosh() | 反双曲余弦 |
| | atanh() | 反双曲正切 |
| | pi() | 圆周率 π 的值 |

### 阶乘与伽马函数

| 手册条目 | 函数 | 用途 |
|---|---|---|
| factorial() | factorial() | 阶乘 |
| lnfactorial() | lnfactorial() | 阶乘的自然对数 |
| gamma() | gamma() | 伽马函数 |
| lngamma() | lngamma() | 伽马函数的自然对数 |
| digamma() | digamma() | lngamma() 的导数 |
| trigamma() | trigamma() | lngamma() 的二阶导数 |

### 取模与整数舍入

| 手册条目 | 函数 | 用途 |
|---|---|---|
| mod() | mod() | 取模 |
| trunc() | trunc() | 截断至整数 |
| floor() | floor() | 向下取整至整数 |
| ceil() | ceil() | 向上取整至整数 |
| round() | round() | 四舍五入至最接近的整数或倍数 |

### 日期

| 手册条目 | 函数 | 用途 |
|---|---|---|
| date() | clock() | 字符串的 %tc |
| mdyhms() | mdyhms() | 月、日、年、时、分、秒的 %tc |
| dhms() | dhms() | %td、时、分、秒的 %tc |
| hms() | hms() | 时、分、秒的 %tc |
| hh() | hh() | %tc 的小时 |
| mm() | mm() | %tc 的分钟 |
| ss() | ss() | %tc 的秒 |
| dofc() | dofc() | %tc 的 %td |
| Cofc() | Cofc() | %tc 的 %tc |
| Clock() | Clock() | 字符串的 %tc |
| Cmdyhms() | Cmdyhms() | 月、日、年、时、分、秒的 %tc |
| Cdms() | Cdms() | %td、时、分、秒的 %tc |
| Chms() | Chms() | 时、分、秒的 %tc |
| Chc() | Chc() | %tc 的小时 |
| mMC() | mMC() | %tc 的分钟 |
| sSc() | sSc() | %tc 的秒 |
| dofC() | dofC() | %tc 的 %td |
| date() | date() | 字符串的 %td |
| mdy() | mdy() | 月、日、年的 %td |
| yw() | yw() | 年和周的 %tw |
| ym() | ym() | 年和月的 %tm |
| yq() | yq() | 年和季度的 %tq |
| yh() | yh() | 年和半年的 %th |
| cofD() | cofD() | %td 的 %tc |
| Cofd() | Cofd() | %td 的 %tc |
| date(), 续 | dofb() | %tb 的 %tc |
| | bofd() | %td 的 %tb |
| | month() | %td 的月份 |
| | day() | %td 的日 |
| | year() | %td 的年 |
| | dow() | %td 的星期 |
| | week() | %td 的周 |
| | quarter() | %td 的季度 |
| | halfyear() | %td 的半年 |
| | doy() | %td 的年日 |
| | yearly() | 字符串的 %ty |
| | yofd() | %td 的 %ty |
| | dofy() | %ty 的 %td |
| | halfyearly() | 字符串的 %th |
| | hofd() | %td 的 %th |
| | dofh() | %th 的 %td |
| | quarterly() | 字符串的 %tq |
| | qofd() | %td 的 %tq |
| | dofq() | %tq 的 %td |
| | monthly() | 字符串的 %tm |
| | mofd() | %td 的 %tm |
| | dofm() | %tm 的 %td |
| | weekly() | 字符串的 %tw |
| | wofd() | %td 的 %tw |
| | dofw() | %tw 的 %td |
| | hours() | 毫秒的小时 |
| | minutes() | 毫秒的分钟 |
| | seconds() | 毫秒的秒 |
| | msofhours() | 小时的毫秒 |
| | msofminutes() | 分钟的毫秒 |
| | msofseconds() | 秒的毫秒 |

#### 描述

除少数例外，上述函数大多数人会认为是标量函数，但实际上它们都会以逐元素的方式与矩阵一起工作。

#### 注释

对于其他数学函数，参见

- [M-4] matrix 矩阵函数
- [M-4] mathematical 重要数学函数
- [M-4] statistical 统计函数

#### 另请参见

- [M-4] intro — 函数索引与指南





## Contents

| [M-5] 手册条目 | 函数 | 用途 |
|---|---|---|
| Solvers | | |
| cholsolve() | cholsolve() | 正定；对称或厄米特 |
| lusolve() | lusolve() | 满秩；方阵；实或复 |
| qrsolve() | qrsolve() | 一般；m x n, m >= n，实或复；最小二乘广义解 |
| svsolve() | svsolve() | 广义；m x n，实或复；最小范数，最小二乘解 |
| Inverters | | |
| invsym() | invsym() | 广义；实对称 |
| cholinv() | cholinv() | 正定；对称或厄米特 |
| luinv() | luinv() | 满秩；方阵；实或复 |
| qrinv() | qrinv() | 广义；m x n, m >= n；实或复 |
| pinv() | pinv() | 广义；m x n，实或复 Moore-Penrose 伪逆 |

### Description

上述函数用于求解 AX = B 中的 X 以及求解 A^-1。

### Remarks

矩阵求解器可用于实现矩阵逆运算器，因此两者几乎总是成对出现。

求解器用于求解 AX = B 中的 X。获得 A^-1 的一种方法是求解 AX = I。如果 f(A, B) 求解 AX=B，则 f(A, I(rows(A))) 求解逆矩阵。某些矩阵逆运算器确实是以这种方式实现的，尽管通常会编写自定义代码，因为在已知 B = I 时可以节省内存。

逆运算器与求解器的配对如下

| inverter | solver |
| :--- | :--- |
| invsym() | (none) |
| cholinv() | cholsolve() |
| luinv() | lusolve() |
| qrinv() | qrsolve() |
| pinv() | svsolve() |

### Also see

- [M-4] intro — 函数索引与指南

### Contents

| [M-5] 手册条目 | 函数 | 用途 |
| :--- | :--- | :--- |
| Unit & constant matrices | | |
| I() | I() | 单位矩阵 |
| e() | e() | 单位向量 |
| J() | J() | 常数矩阵 |
| designmatrix() | designmatrix() | 设计矩阵 |
| Block-diagonal matrices | | |
| blockdiag() | blockdiag() | 分块对角矩阵 |
| Ranges | | |
| range() | range() | 指定范围上的向量 |
| | rangen() | 指定范围上的 n 维向量 |
| unitcircle() | unitcircle() | 复平面上的单位圆 |
| Random | | |
| runiform() | runiform() | 服从均匀分布的随机数 |
| | rseed() | 获取或设置随机变量生成器种子 |
| Named matrices | | |
| Hilbert() | Hilbert() | 希尔伯特矩阵 |
| | invHilbert() | 逆希尔伯特矩阵 |
| Toeplitz() | Toeplitz() | 托普利茨矩阵 |
| Vandermonde() | Vandermonde() | 范德蒙矩阵 |

## vec() & vech() 变换

| Dmatrix() | Dmatrix() | 复制矩阵 |
| Kmatrix() | Kmatrix() | 交换矩阵 |
| Lmatrix() | Lmatrix() | 消元矩阵 |

### Description

上述函数用于创建标准矩阵，例如单位矩阵等。

### Remarks

有关其他数学函数，请参见

- [M-4] matrix Matrix mathematical functions
- [M-4] scalar Scalar mathematical functions
- [M-4] mathematical Important mathematical functions

### Also see

- [M-4] intro — 函数索引与指南

### Contents

| [M-5] 手册条目 | 函数 | 用途 |
|---|---|---|
| Access to data | | |
| st_nvar() | st_nvar()<br>st_nobs() | 变量数量<br>观测值数量 |
| st_data() | st_data()<br>st_sdata() | 将 Stata 中的数值数据加载到矩阵中<br>将 Stata 中的字符串数据加载到矩阵中 |
| st_store() | st_store()<br>st_sstore() | 将数值数据存储到 Stata 数据集中<br>将字符串数据存储到 Stata 数据集中 |
| st_view() | st_view()<br>st_sview() | 创建 Stata 数据集中数值数据的视图<br>创建 Stata 数据集中字符串数据的视图 |
| st_subview() | st_subview() | 从视图创建视图 |
| st_viewvars() | st_viewvars()<br>st_viewobs() | 识别与视图对应的变量和观测值 |
| Variable names & indices | | |
| st_varindex() | st_varindex() | 从变量名获取变量索引 |
| st_varname() | st_varname() | 从变量索引获取变量名 |

## Variable characteristics

| st_varrename() | st_varrename() | 重命名 Stata 变量 |
| st_varptype() | st_varptype() | Stata 变量的存储类型 |
| | st_isnumeric() | 变量是否为数值型 |
| | st_isstrvar() | 变量是否为字符串型 |
| st_varformat() | st_varformat() | 获取/设置 Stata 变量的格式 |
| | st_varlabel() | 获取/设置变量标签 |
| | st_varvaluelabel() | 获取/设置值标签 |
| st_vlexists() | st_vlexists() | 值标签是否存在 |
| | st_vdrop() | 删除值 |
| | st_vmap() | 映射值 |
| | st_vlsearch() | 映射文本 |
| | st_vlload() | 加载值标签 |
| | st_vlmodify() | 创建或修改值标签 |

## Temporary variables & time-series operators

| st_tempname() | st_tempname() | 临时变量名 |
| | st_tempfilename() | 临时文件名 |
| st_rservar() | st_rservar() | 创建时间序列算子变量名 |
| | _st_rservar() | 同上 |

## Adding & removing variables & observations

| st_addobs() | st_addobs() | 向 Stata 数据集添加观测值 |
| st_addvar() | st_addvar() | 向 Stata 数据集添加变量 |
| st_dropvar() | st_dropvar() | 删除变量 |
| | st_dropsbin() | 删除指定观测值 |
| | st_dropobsif() | 删除选定观测值 |
| | st_keepvar() | 保留变量 |
| | st_keepobs() | 保留指定观测值 |
| | st_keepobsif() | 保留选定观测值 |
| st_update() | st_update() | 查询/设置数据已更改标志 |

## Executing Stata commands

| stata() | stata() | 执行 Stata 命令 |
| st_macroexpand() | st_macroexpand() | 展开 Stata 宏 |

## Accessing e(), r(), s(), macros, matrices, etc.

| st_global() | st_global() | 获取/设置 Stata 全局宏 |
| | st_global_hat() | 获取隐藏/历史状态 |
| st_local() | st_local() | 获取/设置局部 Stata 宏 |
| st_numscalar() | st_numscalar() | 获取/设置 Stata 数值标量 |
| | st_numscalar_hat() | 获取隐藏/历史状态 |
| | st_strscalar() | 获取/设置 Stata 字符串标量 |
| st_matrix() | st_matrix() | 获取/设置 Stata 矩阵 |
| | st_matrix_hat() | 获取隐藏/历史状态 |
| | st_matrixrowstripe() | 获取/设置行标签 |
| | st_matrixcolstripe() | 获取/设置列标签 |
| | st_replacematrix() | 替换现有 Stata 矩阵 |
| st_dir() | st_dir() | 获取 Stata 对象列表 |
| st_rclear() | st_rclear() | 清除 r() |
| | st_eclear() | 清除 e() |
| | st_sclear() | 清除 s() |

## Parsing & verification

| st_isname() | st_isname() | 是否为有效的 Stata 名称 |
| | st_islnname() | 是否为有效的局部宏名称 |
| st_isfmt() | st_isfmt() | 是否为有效的 %fmt |
| | st_isnumfmt() | 是否为有效的数值 %fmt |
| | st_isstrfmt() | 是否为有效的字符串 %fmt |
| abbrev() | abbrev() | 缩写字符串 |
| strtoname() | strtoname() | 将字符串转换为 Stata 名称 |

### Description

上述函数与 Stata 进行交互。

### Remarks

以下手册条目涉及从 Stata 获取数据或向 Stata 写入数据：

- [M-5] st_data()      加载当前 Stata 数据集的副本
- [M-5] st_view()      创建当前 Stata 数据集的视图矩阵
- [M-5] st_store()     修改当前 Stata 数据集中存储的值
- [M-5] st_nvar()      变量和观测值的数量

在某些情况下，您可能需要将变量名转换为变量索引，反之亦然：

- [M-5] st_varname() 从变量索引获取变量名
- [M-5] st_varindex() 从变量名获取变量索引
- [M-5] st_tsrevar() 创建时间序列算子变量名变量

其他函数大多涉及获取和设置 Stata 的标量、矩阵及返回结果：

- [M-5] st_local() 从 Stata 获取字符串并将字符串写入 Stata
- [M-5] st_global() 从全局宏获取字符串并将字符串写入全局宏
- [M-5] st_numscalar() 从 Stata 标量获取值并将值写入 Stata 标量
- [M-5] st_matrix() 获取并写入 Stata 矩阵

stata() 函数在以下文档中有说明：

- [M-5] stata() 执行 Stata 命令

允许您让 Stata 执行您在字符串中构建的命令。

### Reference

Gould, W. W. 2008. Mata Matters: Macros. Stata Journal 8: 401–412.

### Also see

- [M-4] intro — 函数索引与指南





### 目录

| [M-5] Manual entry | Function | Purpose |
|---|---|---|
| **伪随机变量** | | |
| runiform() | runiform() | 均匀伪随机变量 |
| | rseed() | 获取或设置随机变量生成器种子 |
| | rbeta() | β伪随机变量 |
| | rbinomial() | 二项伪随机变量 |
| | rchi2() | 卡方伪随机变量 |
| | rdiscrete() | 离散伪随机变量 |
| | rgamma() | 伽马伪随机变量 |
| | rhypergeometric() | 超几何伪随机变量 |
| | rnbinomial() | 负二项伪随机变量 |
| | rnormal() | 正态（高斯）伪随机变量 |
| | rpoisson() | 泊松伪随机变量 |
| | rt() | Student's t伪随机变量 |
| **均值、方差与相关性** | | |
| mean() | mean() | 均值 |
| | variance() | 方差 |
| | quadvariance() | 四重精度方差 |
| | meanvariance() | 均值和方差 |
| | quadmeanvariance() | 四重精度均值和方差 |
| | correlation() | 相关性 |
| | quadcorrelation() | 四重精度相关性 |
| cross() | cross() | X'X, XZ, X'diag(w)Z 等 |
| corr() | corr() | 从方差矩阵生成相关性 |
| crossdev() | crossdev() | (X - x)'(X - x), (X - x)'(Z - z) 等 |
| quadcross() | quadcross() | 四重精度 cross() |
| | quadcrossdev() | 四重精度 crossdev() |

## 阶乘与组合

| Group | Function | Description |
|---|---|---|
| factorial() | factorial() | 阶乘 |
| | lnfactorial() | 阶乘的自然对数 |
| | gamma() | 伽马函数 |
| | lngamma() | 伽马函数的自然对数 |
| | digamma() | lngamma() 的导数 |
| | trigamma() | lngamma() 的二阶导数 |
| comb() | comb() | 组合函数 n 选 k |
| cvpermute() | cvpermutesetup() | 排列设置 |
| | cvpermute() | 逐个返回排列 |

## 概率密度与分布

| Group | Function | Description |
|---|---|---|
| normal() | normalden() | 正态密度 |
| | normal() | 累积正态分布 |
| | invnormal() | 逆累积正态 |
| | lnnormalden() | 正态密度的对数 |
| | lnnormal() | 累积正态分布的对数 |
| binormal() | | 累积二元正态分布 |
| betaden() | | β密度 |
| ibeta() | | 累积β分布 |
| ibetatail() | | 逆累积β分布 |
| invibeta() | | 逆累积β |
| invibetatail() | | 逆逆累积β |
| binomialp() | | 二项概率 |
| binomial() | | 二项累积 |
| binomialtail() | | 逆累积二项 |
| invbinomial() | | 逆二项（下尾） |
| invbinomialtail() | | 逆二项（上尾） |
| chi2() | | 累积卡方分布 |
| chi2tail() | | 逆累积卡方分布 |
| invchi2() | | 逆累积卡方 |
| invchi2tail() | | 逆逆累积卡方 |
| dunnettprob() | | 累积多重范围分布；用于 Dunnett 多重比较 |
| invdunnettprob() | | 逆累积多重范围分布；用于 Dunnett 多重比较 |

| | Function | Description |
|---|---|---|
| | Fden() | F密度 |
| | F() | 累积F分布 |
| | Ftail() | 逆累积F分布 |
| | invF() | 逆累积F |
| | invFtail() | 逆逆累积F |
| | gammaden() | 伽马密度 |
| | gammap() | 累积伽马分布；又称不完全伽马函数 |
| | gammaptail() | 逆累积伽马分布 |
| | invgamma() | 逆累积伽马 |
| | invgammap() | 逆逆累积伽马 |
| | invgammaptail() | 逆逆累积伽马 |
| | dgammapda() | ∂P(a, x)/∂a，其中 P(a, x) = gammap(a, x) |
| | dgammapdx() | ∂P(a, x)/∂x，其中 P(a, x) = gammap(a, x) |
| | dgammapdada() | ∂²P(a, x)/∂a²，其中 P(a, x) = gammap(a, x) |
| | dgammapdadx() | ∂²P(a, x)/∂a∂x，其中 P(a, x) = gammap(a, x) |
| | dgammapdxdx() | ∂²P(a, x)/∂x²，其中 P(a, x) = gammap(a, x) |
| | hypergeometricp() | 超几何概率 |
| | hypergeometric() | 超几何累积 |
| | nbetaden() | 非中心β密度 |
| | nibeta() | 累积非中心β分布 |
| | invnibeta() | 逆逆累积非中心β |
| | nbinomialp() | 负二项概率 |
| | nbinomial() | 负二项累积 |
| | nbinomialtail() | 逆累积负二项 |
| | invnbinomial() | 逆负二项（下尾） |
| | invnbinomialtail() | 逆负二项（上尾） |
| | nchi2() | 非中心累积卡方分布 |
| | invnchi2() | 逆非中心累积卡方 |
| | npnchi2() | nchi2() 的非中心性参数 |
| | nFden() | 非中心F密度 |
| | nFtail() | 逆累积非中心F分布 |
| | invnFtail() | 逆逆累积非中心F |
| | poissonp() | 泊松概率 |
| | poisson() | 泊松累积 |
| | poissontail() | 逆累积泊松 |
| | invpoisson() | 逆泊松（下尾） |
| | invpoissontail() | 逆泊松（上尾） |

| | Function | Description |
|---|---|---|
| | tden() | Student t 密度 |
| | ttail() | 逆累积t分布 |
| | invt() | 逆逆累积t |
| | tukeyprob() | 累积多重范围分布；用于 Tukey 多重比较 |
| | invtukeyprob() | 逆累积多重范围分布；用于 Tukey 多重比较 |

## 极大化与极小化

- optimize() 函数极大化与极小化
- optimize_evaluate() 在初始值处计算函数
- optimize_init() 开始优化
- optimize_init_*() 设置详细信息
- optimize_result_*() 访问结果
- optimize_query() 报告设置

- moptimize() 函数优化
- moptimize_evaluate() 在初始值处计算函数
- moptimize_init() 开始设置优化问题
- moptimize_init_*() 设置详细信息
- moptimize_result_*() 访问 moptimize() 结果
- moptimize_ado_cleanup() 执行 ado 后的清理
- moptimize_query() 报告设置
- moptimize_util_*() 用于编写求值器和处理结果的实用函数

## 对数几率、几率比及相关

- logit() 几率比的对数
- invlogit() 几率比的逆对数
- cloglog() 互补 log-log
- invcloglog() 逆互补 log-log

## 多元正态

- ghk() GHK 多元正态（MVN）模拟器
- ghk_init() GHK MVN 初始化
- ghk_init_*() 设置详细信息
- ghk() 执行模拟
- ghk_query_npts() 返回模拟点数

- ghkfast() GHK MVN 模拟器
- ghkfast_init() GHK MVN 初始化
- ghkfast_init_*() 设置详细信息
- ghkfast() 执行模拟
- ghkfast_i() 第 i 个观测值的结果
- ghk_query_*() 显示设置

### 描述

上述函数为统计函数、概率函数，或专为处理数据矩阵而设计。

### 注释

关于数据矩阵，请参见

- [M-4] stata Stata 接口函数

尤其是

- [M-5] st_data() 加载当前 Stata 数据集的副本
- [M-5] st_view() 制作当前 Stata 数据集的视图矩阵

对于其他数学函数，请参见

- [M-4] matrix 矩阵数学函数
- [M-4] scalar 标量数学函数
- [M-4] mathematical 重要数学函数

### 另请参见

- [M-4] intro — 函数索引与指南

### 目录

| [M-5] Manual entry | Function | Purpose |
|---|---|---|
| **解析** | | |
| tokens() | tokens() | 从字符串中获取标记（单词） |
| invtokens() | invtokens() | 将字符串向量连接为字符串标量 |
| strmatch() | strmatch() | 模式匹配 |
| tokenget() | ... | 高级解析 |
| **长度与位置** | | |
| strlen() | strlen() | 字符串长度 |
| fmtwidth() | fmtwidth() | %fmt 的宽度 |
| strpos() | strpos() | 在字符串中查找子串 |
| indexnot() | indexnot() | 查找不在列表中的字符 |
| **编辑** | | |
| substr() | substr() | 提取子串 |
| strupper() | strupper() | 转换为大写 |
| | strlower() | 转换为小写 |
| | strproper() | 转换为标题式大小写 |
| strtrim() | strtrim() | 将多个连续的内部空格替换为一个空格 |
| | strltrim() | 删除前导空格 |
| | strrtrim() | 删除尾随空格 |
| | strtrim() | 删除前导和尾随空格 |
| subinstr() | subinstr() | 替换文本 |
| | subinword() | 替换单词 |
| _substr() | _substr() | 替换字符串中的内容 |





## Editing, continued

| 函数 | 语法 | 描述 |
|---|---|---|
| strdup() | * | 复制字符串 |
| strreverse() | strreverse() | 反转字符串 |
| soundex() | soundex() | 转换为 soundex 代码 |
| | soundex_nara() | 转换为 U.S. Census soundex 代码 |

## Stata

| 函数 | 语法 | 描述 |
|---|---|---|
| abbrev() | abbrev() | 缩写字符串 |
| strtoname() | strtoname() | 将字符串转换为 Stata 名称 |

## ASCII translation

| 函数 | 语法 | 描述 |
|---|---|---|
| strtoreal() | strtoreal() | 将实数转换为字符串 |
| strtoreal() | strtoreal() | 将字符串转换为实数 |
| ascii() | ascii() | 获取字符串的 ASCII 代码 |
| | char() | 从 ASCII 代码创建字符串 |

### Description

上述函数用于操作字符串。Mata 中的字符串是 ASCII 字符串，通常是可打印字符，但 Mata 不强制执行此类限制。特别是，字符串可能包含二进制 0。

### Remarks

除上述函数外，两个运算符在处理字符串时尤其有用。

第一个是 +。加法是连接字符串的方式：

```
: "abc" + "def"
abcdef
: command = "list"
: args = "mpg weight"
: result = command + " " + args
: result
list mpg weight
```

第二个是 *。乘法是复制字符串的方式：

```
: 5*"a"
aaaaa
: "b"*3
bbb
: indent = 20
: title = indent*" " + "My Title"
: title
My Title
```

### Also see

- [M-4] intro — 函数索引与指南

### Contents

| [M-5] 手册条目 | 函数 | 用途 |
| :--- | :--- | :--- |
| 复数 | | |
| Re() | Re() | 实部 |
| | Im() | 虚部 |
| C() | C() | 创建复数 |
| 形状与类型 | | |
| rows() | rows() | 行数 |
| | cols() | 列数 |
| | length() | 向量的元素个数 |
| eltype() | eltype() | 对象的元素类型 |
| | orgtype() | 对象的组织类型 |
| isreal() | isreal() | 对象是实矩阵 |
| | iscomplex() | 对象是复数矩阵 |
| | isstring() | 对象是字符串矩阵 |
| | ispointer() | 对象是指针矩阵 |
| isrealvalues() | isrealvalues() | 矩阵是否仅包含实值 |
| isview() | isview() | 矩阵是否为视图 |
| 属性 | | |
| issymmetric() | issymmetric() | 矩阵是否为对称（厄米）矩阵 |
| | issymmetriconly() | 矩阵是否为机械对称 |
| isdiagonal() | isdiagonal() | 矩阵是否为对角矩阵 |
| diagcnt() | diagcnt() | 对角线上 0 的个数 |
| 选择 | | |
| select() | select() | 选择行或列 |
| | st_select() | 选择视图的行或列 |

## Missing values

### missing()

- `missing()` 缺失值个数
- `rowmissing()` 按行统计的缺失值个数
- `colmissing()` 按列统计的缺失值个数
- `nonmissing()` 非缺失值个数
- `rownonmissing()` 按行统计的非缺失值个数
- `colnonmissing()` 按列统计的非缺失值个数
- `hasmissing()` 矩阵是否有缺失值

### missingof()

- `missingof()` 适当的缺失值

## Range, sums, & cross products

### minmax()

- `rowmin()` 按行的最小值
- `colmin()` 按列的最小值
- `min()` 整体最小值
- `rowmax()` 按行的最大值
- `colmax()` 按列的最大值
- `max()` 整体最大值
- `rowminmax()` 按行的最小值和最大值
- `colminmax()` 按列的最小值和最大值
- `minmax()` 整体最小值和最大值
- `rowmaxabs()` rowmax(abs())
- `colmaxabs()` colmax(abs())

### minindex()

- `minindex()` 最小值的索引
- `maxindex()` 最大值的索引

### sum()

- `rowsum()` 每行的和
- `colsum()` 每列的和
- `sum()` 整体和
- `quadrowsum()` 每行的四精度和
- `quadcolsum()` 每列的四精度和
- `quadsum()` 整体四精度和

### runningsum()

- `runningsum()` 向量的累积和
- `quadrunningsum()` 四精度累积和

### cross()

- `cross()` X'X, X'Z 等

### crossdev()

- `crossdev()` (X - x)'(X - x), (X - x)'(Z - z) 等

### quadcross()

- `quadcross()` 四精度 cross()
- `quadcrossdev()` 四精度 crossdev()

| 函数 | 语法 | 描述 |
| reldif() | reldif() | 相对差异 |
| | mreldif() | 矩阵间最大相对差异 |
| | mreldifym() | 与对称性的最大相对差异 |
| | mreldifre() | 与实数的最大相对差异 |
| all() | all() | sum(!=)==0 |
| | any() | sum(L)==0 |
| | allof() | all(P;==s) |
| | anyof() | any(P;==s) |
| panelsetup() | panelsetup() | 初始化面板数据处理 |
| | panelsstats() | 面板汇总统计 |
| | panelsubmatrix() | 获取面板 i 的矩阵 |
| | panelsubview() | 获取面板 i 的视图矩阵 |
| _negate() | _negate() | 矩阵快速取反 |

| 函数 | 语法 | 描述 |
| mindouble() | mindouble() | 最小非缺失值 |
| | maxdouble() | 最大非缺失值 |
| | smallestdouble() | 最小 e > 0 |
| epsilon() | epsilon() | 单位舍入误差 |
| floatround() | floatround() | 四舍五入至单精度 |
| solve_tol() | solve_tol() | 求解器和逆矩阵使用的容差 |

### Description

矩阵实用函数会告诉你关于矩阵的一些信息，例如行数或是否为对角矩阵。

### Remarks

实用与操作之间界限微妙；另请参见

[M-4] manipulation  矩阵操作函数

### Also see

[M-4] intro — 函数索引与指南

## [M-5] Mata functions

## [M-5] intro — Mata functions

### Contents

另请参见 [M-4] intro

### Description

以下条目按字母顺序排列，记录了所有 Mata 函数。

### Remarks

另请参见 [M-4] intro，了解本节介绍的函数的按逻辑分组的索引。

### Also see

- [M-4] intro — 函数索引与指南
- [M-0] intro — Mata 手册简介

## [M-5] abbrev() — 缩写字符串

### Syntax

```
string matrix abbrev(string matrix s, real matrix n)
```

### Description

abbrev(s, n) 返回 s 的 n 字符缩写，使得缩写能在 Stata 中唯一标识一个变量（如果 Stata 中存在变量）。否则，abbrev(s, n) 返回 s 的 n 字符缩写。

- 1. n 是缩写长度，假设包含范围 5, 6, ..., 32 中的整数值。
- 2. 如果 s 包含句点 .，且 n < 8，则 n 默认值为 8。否则，如果 n < 5，则 n 默认值为 5。
- 3. 如果 n 为缺失值，则返回整个字符串（直到第一个二进制 0 为止）。

如果 s 中包含二进制 0，则缩写从字符串开头开始，直到但不包括二进制 0。

当参数不是标量时，abbrev() 按元素逐个返回结果。

### Conformability

| | |
|---|---|
| **s** | r1 × c1 |
| **n** | r2 × c2; s 和 n 行兼容 |
| **result** | max(r1,r2) × max(c1,c2) |

### Diagnostics

如果 s 为 ""，abbrev() 返回 "". 如果 s 不是字符串，abbrev() 因错误而中止。

### Also see

[M-4] string — 字符串操作函数

## [M-5] abs() — 绝对值（长度）

### Syntax

real matrix abs(numeric matrix Z)

### Description

对于实数 Z，abs(Z) 返回 Z 的逐元素绝对值。

对于复数 Z，abs(Z) 返回每个元素的逐元素长度。如果 Z = a + bi，则返回 sqrt(a^2 + b^2)，尽管计算并非以这种方式进行。实际使用的方法可防止溢出。

### Conformability

| | |
|---|---|
| **Z** | r x c |
| **result** | r x c |

### Diagnostics

abs(.) 返回 .（缺失值）。

### Also see

[M-4] scalar — 标量数学函数

## [M-5] adosubdir() — 确定文件的 ado 子目录

### Syntax

```
string scalar adosubdir(string scalar filename)
```

### Description

adosubdir(filename) 返回 Stata 将搜索 filename 的子目录。通常，子目录将只是 filename 的第一个字母。但是，某些文件可能会导致不同的子目录，具体取决于其扩展名。

### Remarks

adosubdir("xyz.ado") 返回 "x"，因为 Stata ado 文件位于以其首字母命名的子目录中。

adosubdir("xyz.style") 返回 "style"，因为 Stata 样式文件位于名为 style 的子目录中。

### Conformability

| | |
|---|---|
| **filename** | 1 x 1 |
| **result** | 1 x 1 |

### Diagnostics

如果文件类型对 Stata 未知，adosubdir() 返回文件名的第一个字母；因此将未知文件类型视为 ado 文件。

如果文件名对于操作系统来说太长，adosubdir() 因错误而中止；其他情况不会导致因错误而中止。

### Also see

[M-5] io — I/O 函数





## [M-5] all() — 元素比较

### 语法

```
real scalar all(real matrix L)
real scalar any(real matrix L)
real scalar allof(transmorphic matrix P, transmorphic scalar s)
real scalar anyof(transmorphic matrix P, transmorphic scalar s)
```

### 描述

all(L) 等价于 sum(!L)==0，但速度显著更快。
any(L) 等价于 sum(L)!=0，但速度稍快。
allof(P, s) 如果 P 的每个元素都等于 s 则返回 1，否则返回 0。allof(P, s) 比等价的 all(P:==s) 更快且占用内存更少。
anyof(P, s) 如果 P 的任何元素等于 s 则返回 1，否则返回 0。anyof(P, s) 比等价的 any(P:==s) 更快且占用内存更少。

### 注释

这些函数速度快，因此鼓励使用它们而非替代构造。
all() 和 any() 通常与逻辑表达式一起用于检测特殊情况，例如

```
if (any(x :< 0)) {
...
}
```

或

```
if (all(x :>= 0)) {
...
}
```

allof() 和 anyof() 用于查找特殊值：

```
if (allof(x, 0)) {
...
}
```

或

```
if (anyof(x, 0)) {
...
}
```

不要使用 allof() 和 anyof() 来检查缺失值——例如，anyof(x, .)——因为要真正检查，你不仅需要检查 .，还需要检查 .a、.b、...、.z。相反，请使用 missing(); 参见 [M-5] missing()。

### 符合性

| | |
|---|---|
| all(L), any(L): | |
| L: | r x c |
| 结果: | 1 x 1 |
| allof(P, s), anyof(P, s): | |
| P: | r x c |
| s: | 1 x 1 |
| 结果: | 1 x 1 |

### 诊断

all(L) 和 any(L) 将 L 中的缺失值视为 true。

如果 L 是 r x 0、0 x c 或 0 x 0，all(L) 和 any(L) 返回 0 (false)。

如果 P 是 r x 0、0 x c 或 0 x 0，allof(P, s) 和 anyof(P, s) 返回 0 (false)。

### 另请参见

- [M-5] utility — 矩阵实用函数

## [M-5] args() — 参数个数

### 语法

实标量 args()

### 描述

args() 返回实际传递给函数的参数个数；参见 [M-2] optargs。

### 符合性

- args():
- 结果: 1 x 1

### 诊断

无。

### 另请参见

[M-4] programming — 编程函数

### 语法

| 语法 | 描述 |
| :--- | :--- |
| `A = asarray_create([ keytype [, keydim [, minsize [, minratio [, maxratio]]]]])` | 声明 A |
| `asarray(A, key, a)` | A[key] = a |
| `a = asarray(A, key)` | a = A[key] 或 a = notfound |
| `asarray_remove(A, key)` | 如果存在，删除 A[key] |
| `bool = asarray_contains(A, key)` | A[key] 是否存在？ |
| `N = asarray_elements(A)` | A 中的元素个数 |
| `keys = asarray_keys(A)` | A 中的所有键 |
| `loc = asarray_first(A)` | 第一个元素的位置或 NULL |
| `loc = asarray_next(A, loc)` | 下一个元素的位置或 NULL |
| `key = asarray_key(A, loc)` | loc 处的键 |
| `a = asarray_contents(A, loc)` | loc 处的内容 a |
| `asarray_notfound(A, notfound)` | 设置 notfound 值 |
| `notfound = asarray_notfound(A)` | 查询 notfound 值 |

### 其中

- A: 关联数组 A[key]。由 asarray_create() 创建并传递给其他函数。如果 A 已声明，则其声明为 transmorphic 类型。
- keytype: 键的元素类型："string"、"real"、"complex" 或 "pointer"。可选；默认值为 "string"。
- keydim: 键的维度；1 <= keydim <= 50。可选；默认值为 1。

minsize: 用于加速在 A 中查找键的哈希表的初始大小；实标量；5 <= minsize <= 1,431,655,764。可选；默认值为 100。

minratio: 哈希表自动缩容时的填充比例；实标量；0 <= minratio <= 1。可选；默认值为 0.5。

maxratio: 哈希表自动扩容时的填充比例；实标量；1 < maxratio <= .（表示无穷大）。可选；默认值为 1.5。

key: 元素在 A 中存储所用的键；默认情况下为字符串标量；类型和维度通过 asarray_create() 声明。

a: A 的元素；transmorphic 类型；可以是任何大小的任何内容；不同的 A[key] 元素可以包含不同类型的内容。

bool: 布尔逻辑值；实标量；等于 1 或 0，分别表示 true 或 false。

N: 存储在 A 中的元素个数；实标量；0 <= N <= 2,147,483,647。

keys: 存在于 A 中的所有键的列表。每行是一个键。因此，如果键是字符串标量，keys 是字符串列向量；如果键是字符串向量，keys 是字符串矩阵；如果键是实标量，keys 是实列向量，以此类推。请注意 rows(keys) = N。

loc: A 中的一个位置；transmorphic 类型。第一个位置由 asarray_first() 返回，后续位置由 asarray_next() 返回。当不再有元素时，loc==NULL。

notfound: 当键不存在于 A 中时，asarray(A, key) 返回的值。默认情况下，notfound = J(0,0,.)。

### 描述

asarray() 提供一维和多维关联数组，也称为容器、映射、字典、索引和哈希表。在关联数组中，索引不再是密集整数，可以是任何内容，甚至是字符串。因此，你可能有 A["Frank Smith"] 等于某个值，而 A["Mary Jones"] 等于另一个值。在 Mata 中，你可以写 asarray(A, "Frank Smith", "something") 和 asarray(A, "Mary Jones", "somethingelse") 来定义元素，并写 asarray(A, "Frank Smith") 和 asarray(A, "Mary Jones") 来获取它们的值。

A = asarray_create() 声明（创建）一个关联数组。该函数允许参数，但它们是可选的。如果不带参数，asarray_create() 声明一个具有字符串标量键的关联数组，对应于上面的 A["Frank Smith"] 和 A["Mary Jones"] 示例。

A = asarray_create(keytype, keydim) 声明一个具有 keytype 类型键的关联数组，每个键的维度为 1 x keydim。asarray_create("string", 1) 等价于不带参数的 asarray_create()。asarray_create("string", 2) 将键声明为字符串，与之前相同，但现在它们是 1 x 2 而不是 1 x 1，因此数组元素的形式为 A["Frank Smith", "Mary Jones"]。A["Mary Jones", "Frank Smith"] 将是一个不同的元素。asarray_create("real", 2) 将键声明为实型 1 x 2，这在某种程度上对应于我们通常对矩阵的概念，即 A[i,j]。区别在于，要存储例如 A[100,980]，不需要存储数组元素，并且除了存储 A[100,980] 之外，我们还可以存储 A[3.14159,2.71828]。

asarray_create() 还有三个可选参数：minsize、minratio 和 maxratio。我们建议不要指定它们。它们在下面注释中的“设置效率参数”部分讨论。

asarray(A, k, a) 设置或重置元素 A[k] = a。请注意，如果将键声明为 1 × 2，则必须使用括号向量表示法来指定键字面量，例如 asarray(A, {100,980}, 2.15)。或者，如果 k = (100,980)，则可以在 asarray(A, k, 2.15) 中省略括号。

asarray(A, key) 返回元素 A[key]，如果元素不存在则返回 notfound。默认情况下，notfound 是 J(0,0,.)。但你可以使用 asarray_notfound() 更改它。如果你将 notfound 重新定义为 0 并将键定义为实型 1 × 2，你就可以开始高效地记录稀疏矩阵了。

asarray_remove(A, key) 删除 A[key]，如果 A[key] 已经未定义，则不执行任何操作。

asarray_contains(A, key) 如果 A[key] 已定义则返回 1，否则返回 0。

asarray_elements(A) 返回存储在 A 中的元素个数。

asarray_keys(A) 返回一个包含所有键的向量或矩阵，每行一个键。键不按字母或数字顺序排列。如果你希望它们按此顺序排列，对于标量键，请编写 sort(asarray_keys(A), 1)；一般来说，请编写 sort(asarray_keys(A), idx)；参见 [M-5] sort()。

asarray_first(A) 和 asarray_next(A, loc) 提供了一种一次获取一个键名的方法。代码：

```
for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
    ...
}
```

asarray_key(A, loc) 和 asarray_contents(A, loc) 返回 loc 处的键和内容，因此循环变为

```
for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
    ... asarray_key(A, loc) ...
    ... asarray_contents(A, loc) ...
}
```

asarray_notfound(A, notfound) 定义当元素不存在时 asarray(A, key) 返回的内容。默认情况下，notfound 是 J(0,0,.)，即一个 0 × 0 实矩阵。你可以随时重置 notfound。asarray_notfound(A) 返回 notfound 的当前值。

### 注释

在使用 asarray() 编写程序之前，你应该先尝试交互式使用。注释按以下标题呈现：

- 示例 1：标量键和标量内容
- 示例 2：标量键和矩阵内容
- 示例 3：向量键和标量内容；稀疏矩阵
- 设置效率参数





### 示例 1：标量键和标量内容

```
: A = asarray_create()
: asarray(A, "bill", 1.25)
: asarray(A, "mary", 2.75)
: asarray(A, "dan", 1.50)
: asarray(A, "bill")
1.25
: asarray(A, "mary")
2.75
: asarray(A, "mary", 3.25)
: asarray(A, "mary")
3.25
: sum = 0
> for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
>     sum = sum + asarray_contents(A, loc)
> }
sum
6
: sum/asarray_elements(A)
2
```

### 示例 2：标量键和矩阵内容

```
: A = asarray_create()
: asarray(A, "Count", (1,2)\3,4)
: asarray(A, "Hilbert", Hilbert(3))
: asarray(A, "Count")
      1   2
    1   1   2
    2   3   4
: asarray(A, "Hilbert")
[symmetric]
          1       2       3
    1     1      .3333333333
    2     .5     .3333333333
    3   .3333333333      .25      .2
```

### 示例 3：向量键和标量内容；稀疏矩阵

```
: A = asarray_create("real", 2)
: asarray_notfound(A, 0)
: asarray(A, ( 1, 1), 1)
: asarray(A, (1000, 999), 5)
: asarray(A, (1000, 1000), 1)
: asarray(A, (1000, 1001), 5)
: asarray(A, (1,1))
1
: asarray(A, (2,2))
0
: // one way to get the trace:
: trace = 0
: for (i=1; i<=1000; i++) trace = trace + asarray(A, (i,i))
: trace
2
: // another way to get the trace
: trace = 0
: for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
>     index = asarray_key(A, loc)
>     if (index[1]==index[2]) {
>         trace = trace + asarray_contents(A, loc)
>     }
> }
: trace
2
```

### 设置效率参数

asarray_create() 的语法是

```
A = asarray_create(keytype, keydim, minsize, minratio, maxratio)
```

所有参数均为可选。前两个指定键的特性，其用法已有说明。最后三个是效率参数。在大多数情况下，我们建议您不要指定它们。默认值已被选定，以在合理的内存消耗下产生合理的执行时间。

asarray() 通过哈希表工作。假设我们希望记录 n 个条目。其思路是分配一个包含 N 行的哈希表，N 可以小于、等于或大于 n。当需要查找与键对应的元素时，会计算键的一个函数，称为哈希函数，它返回一个从 1 到 N 的整数 h。首先查看第 h 行。如果第 h 行已被占用且键不同，则发生冲突。在这种情况下，我们必须为第 h 行分配一个重复列表，并将重复的键和内容放入该列表。冲突是不好的，因为当发生冲突时，asarray() 必须分配一个重复列表，这既需要时间也需要内存，尽管不需要多少。在检索结果时，如果第 h 行有一个重复列表，asarray() 必须搜索该列表，它是按顺序进行的，这会花费额外的时间：当冲突很少发生时，两个哈希表工作效果最好。

显然，如果 N < n，冲突必然会发生。但是请注意，尽管性能会受到影响，该方法并不会失效。一个包含 N 行的哈希表可以容纳任意数量的条目，即使 N < n。

性能取决于实现的细节。我们已经研究了 asarray() 的行为，并发现当 n/N = 0.75 时，冲突很少发生。当 n/N = 1.5 时，性能会受到影响，但没有你想象的那么严重。在 n/N ≈ 2 左右，性能会显著下降。

当添加或删除元素时，asarray() 会检查 n/N 并考虑使用更大或更小的 N 重建表：当 n/N 较大时，它会重建表以保持效率。当 n/N 较小时，它会重建表以节省内存。重建表是一项计算密集型操作，因此不应过于频繁地执行。

在做出这些决策时，asarray() 使用三个参数：

maxratio：当 n/N >= maxratio 时，表会扩容到 N = 1.5n。

minratio：当 n/N <= minratio/1.5 时，表会缩容到 N = 1.5n。（有关例外，请参见 minsize。）

minsize：如果新的 N < 1.5*minsize，且表当前大小不是该值，则表会缩容到 N = 1.5*minsize。

三个参数的默认值分别为 1.5、0.5 和 100。您可以重置它们，但不太可能改进 minratio 和 maxratio 的默认值。

当您知道表中将包含的元素数量且该数量大于 100 时，可以改进 minsize。例如，如果您知道表中将至少包含 1,000 个元素，则将 minsize 设置为 1,000（这意味着 N = 1,500），可以防止两次重新缩放，即从 150 到 451，以及从 451 到 1,354。这可以节省一点时间。

您还可以关闭调整大小功能。将 minratio 设置为 0 会关闭缩容。将 maxratio 设置为 .（缺失）会关闭扩容。如果您为问题设置了足够大的 minsize，可能希望同时关闭缩容和扩容。

我们绝不会建议单独关闭扩容，我们也很少建议单独关闭缩容。但是，在已知数组只会存在很短时间的程序中，关闭缩容可能是高效的。在数组可能存在相当长时间的程序中，关闭缩容是危险的，因为数组只能增长（并且很可能会增长）。

### 一致性

asarray_create(keytype, keydim, minsize, minratio, maxratio):

| 参数 | 大小 |
|---|---|
| keytype | 1 x 1 (可选) |
| keydim | 1 x 1 (可选) |
| minsize | 1 x 1 (可选) |
| minratio | 1 x 1 (可选) |
| maxratio | 1 x 1 (可选) |
| 返回值 | transmorphic |

asarray(A, key, a):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| a | r_c x c_key |
| 返回值 | void |

asarray(A, key):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| 返回值 | r_c x c_key |

asarray_remove(A, key):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| 返回值 | void |

asarray_contains(A, key), asarray_elements(A, key):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| 返回值 | 1 x 1 |

asarray_keys(A, key):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| key | 1 x keydim |
| 返回值 | n x keydim |

asarray_first(A):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| 返回值 | transmorphic |

asarray_first(A, loc):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| loc | transmorphic |
| 返回值 | transmorphic |

asarray_key(A, loc):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| loc | transmorphic |
| 返回值 | 1 x keydim |

asarray_contents(A, loc):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| loc | transmorphic |
| 返回值 | N_Key x N_Key |

asarray_notfound(A, notfound):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| notfound | r x c |
| 返回值 | void |

asarray_notfound(A):

| 参数 | 大小 |
|---|---|
| A | transmorphic |
| 返回值 | r x c |

### 诊断

无。

### 另请参见

- [M-5] hash() — Jenkins' 一次一个哈希函数
- [M-4] manipulation — 矩阵操作
- [M-4] programming — 编程函数

## [M-5] ascii() — 操作 ASCII 代码

### 语法

```
real rowvector ascii(string scalar s)
string scalar char(real rowvector c)
```

### 描述

ascii(s) 返回一个行向量，包含与 s 对应的 ASCII 代码。例如，ascii("abc") 返回 (97, 98, 99)。

char(c) 返回一个由指定 ASCII 代码组成的字符串。例如，char((97, 98, 99)) 返回 "abc"。

### 一致性

ascii(s):

| 参数 | 大小 |
|---|---|
| s | 1 x 1 |
| 返回值 | 1 x strlen(s) |

char(c):

| 参数 | 大小 |
|---|---|
| c | 1 x n, n >= 0 |
| 返回值 | 1 x 1 |

### 诊断

如果 strlen(s)==0，ascii(s) 返回 J(1,0,.)。

在 char(c) 中，如果 c 的任何元素不在 0 到 255 的范围内，则返回的字符串在该点终止。例如，char((97,98,99,1000,97,98,99))="abc"。

char(J(1,0,.)) 返回 ""。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] assert() — 如果为 false 则中止执行

### 语法

```
void assert(real scalar r)
void assert_eq(transmorphic matrix A, transmorphic matrix B)
```

### 描述

如果 r == 0，assert(r) 会生成错误消息 "assertion is false" 并中止执行。

assert_eq(A, B) 在逻辑上等同于 assert(A==B)。但是，如果断言为 false，则会呈现有关不匹配数量的信息。

### 注释

在复杂的代码中，您知道某个计算必须产生大于 0 的结果，但您担心代码中可能存在错误：

```
...
assert(n>0)
...
```

在另一处，您已生成矩阵 A 并知道 A 的每个元素都应为正或零：

```
...
assert(A:>=0)
...
```

一旦您确信函数工作正常，就应删除这些验证。但是，在代码的第三部分中，如果行数 r 超过列数 c，情况就不同了。但是，在所有需要使用它的情况下，r 都会小于 c，因此您不太有兴趣编程替代方案：

```
...
assert(rows(PROBLEM) < cols(PROBLEM))
...
```

保留该断言。

### 一致性

assert(r):

| 参数 | 大小 |
|---|---|
| r | 1 x 1 |
| 返回值 | void |





assert_eq(A, B):
    A: r1 x c1
    B: r2 x c2
    result: void

### 诊断

assert(r) 如果 r == 0 则中止并报错。
assert_eq(A, B) 如果 A != B 则中止并报错。

### 另请参见

[M-4] 编程 — 编程函数

## [M-5] blockdiag() — 块对角矩阵

### 语法

numeric matrix blockdiag(numeric matrix Z1, numeric matrix Z2)

### 描述

blockdiag(Z1, Z2) 返回一个块对角矩阵，Z1 在左上角，Z2 在右下角，即，

[Z1 0; 0 Z2]

Z1 和 Z2 可以是实数或复数，且不需要是相同类型。

### 注释

要创建 Z1、Z2、Z3 的块对角矩阵，请编写

```
: blockdiag(Z1, blockdiag(Z2,Z3))
```

### 符合性

blockdiag(Z1, Z2):
Z1: r1 x c1
Z2: r2 x c2
result: r1 + r2 x c1 + c2

### 诊断

无。Z1 和 Z2 中任一或两者都可以为空。

### 另请参见

[M-4] 标准 — 创建标准矩阵的函数

## [M-5] bufio() — 缓冲（二进制）I/O

### 语法

```
colvector C = bufio()

real scalar bufbyteorder(C)
void bufbyteorder(C, real scalar byteorder)
real scalar bufmissingvalue(C)
void bufmissingvalue(C, real scalar version)

void bufput(C, B, offset, bfmt, X)

scalar bufget(C, B, offset, bfmt)
rowvector bufget(C, B, offset, bfmt, c)
matrix bufget(C, B, offset, bfmt, r, c)

void fbufput(C, fh, bfmt, X)

scalar fbufget(C, fh, bfmt)
rowvector fbufget(C, fh, bfmt, c)
matrix fbufget(C, fh, bfmt, r, c)

real scalar bufbfmtlen(string scalar bfmt)
real scalar bufbfmtisnum(string scalar bfmt)
```

- 其中

- C: 由 bufio() 返回的列向量

- B: 字符串标量（缓冲区）
  offset: 实数标量（缓冲区位置，从 0 开始）

- fh: 由 fopen() 返回的文件句柄

- bfmt: 字符串标量（二进制格式：见下文）

- r: 字符串标量
  c: 字符串标量

- X: 要写入的值：见注释

| bfmt | 含义 |
|---|---|
| %{8|4}z | 8 字节双精度或 4 字节双精度 |
| %{4|2}1|b|s|u | 4 字节、2 字节或 1 字节整数；Stata，有符号或无符号 |
| %#s | 文本字符串 |
| %#S | 二进制字符串 |

### 描述

这些函数操作包含二进制数据的缓冲区（字符串标量），并可选择执行 I/O。

bufio() 返回一个控制向量 C，你将其传递给其他缓冲区函数。C 指定缓冲区的字节顺序，并指定如何编码缺失值。尽管名为 bufio()，但 bufio() 不打开任何文件且不执行 I/O。bufio() 仅返回一个默认值向量，供其余缓冲区函数使用。

bufbyteorder() 和 bufmissingvalue() 允许更改 C 中的默认值。

bufput() 和 bufget() 将元素复制到缓冲区中和从缓冲区中复制出来。不执行 I/O。然后可以使用 fwrite() 写入缓冲区，并使用 fread() 读取缓冲区；参见 [M-5] fopen()。

fbufput() 和 fbufget() 执行相同操作，并通过 fwrite() 或 fread() 执行相应的 I/O。

bufbfmtlen(bfmt) 和 bufbfmtisnum(bfmt) 是用于处理 bfmt 的实用程序例程；它们很少使用。bufbfmtlen(bfmt) 返回指定 bfmt 的隐含长度（字节），bufbfmtisnum(bfmt) 如果 bfmt 是数值则返回 1，如果是字符串则返回 0。

### 注释

如果你只是想读写矩阵等，请参见 fgetmatrix() 和 fputmatrix() 以及 [M-5] fopen() 中的其他函数。

此处记录的函数在以下情况下感兴趣：

- 1. 你想要创建自己的二进制数据格式，因为你正在用 FORTRAN 或 C 等低级语言编写例程，并需要在新例程与 Stata 之间传输数据，或

- 2. 你希望编写一个程序来读写另一个软件包的二进制格式。

这些是高级且繁琐的编程项目。

注释按以下标题呈现：

- 基础
- 参数 C
- 参数 B 和 offset
- 参数 fh
- 参数 mode
- 数值数据的空格
- 字符串数据的空格
- 参数 X
- 参数 r 和 c
- 高级问题

### 基础

假设你希望将矩阵写入磁盘，以便可以在 FORTRAN 之间来回移动。你采用一种文件格式，其中行数和列数首先作为 4 字节整数写入，然后矩阵的值作为 8 字节双精度数按行写入：

| 行数 | 列数 | X(1,1) | X(1,2) | ... |
|---|---|---|---|---|
| 4 字节 | 4 字节 | 8 字节 | 8 字节 | |

以这种格式写入矩阵的一个解决方案是

```
fh = fopen("filename", "w")
C = bufio()
fbufput(C, fh, "%4b", rows(X))
fbufput(C, fh, "%4b", cols(X))
fbufput(C, fh, "%8z", X)
fclose(fh)
```

读回矩阵的代码是

```
fh = fopen("filename", "r")
C = bufio()
rows = fbufget(C, fh, "%4b")
cols = fbufget(C, fh, "%4b")
X = fbufget(C, fh, "%8z", rows, cols)
fclose(fh)
```

另一种解决方案，效率稍高一些，是

```
fh = fopen("filename", "w")
C = bufio()
buf = 8*char(0)
bufput(C, buf, 0, "%4b", rows(X))
bufput(C, buf, 4, "%4b", cols(X))
fwrite(C, buf)
fbufput(C, fh, "%8z", X)
fclose(fh)
```

和

```
fh = fopen("filename", "r+")
C = bufio()
buf = fread(fh, 8)
rows = bufget(C, buf, 0, "%4b")
cols = bufget(C, buf, 4, "%4b")
X = fbufget(C, fh, "%8z", rows, cols)
fclose(fh)
```

使上述方法更高效的原因是，我们没有写入 4 字节（行数），然后再写入 4 字节（列数），而是创建了一个 8 字节缓冲区，将两个 4 字节字段放入其中，然后一次性写入所有 8 字节。读回数据时，我们执行了相反的操作：读取所有 8 字节，然后拆分出各个字段。这里的好处微乎其微，但一般来说，写入更长的缓冲区会带来更快的 I/O。

在上述所有示例中，我们使用一个函数调用写入和读取了整个矩阵，

```
fbufput(C, fh, "%8z", X)
```

和

```
X = fbufget(C, fh, "%8z", rows, cols)
```

也许你更希望我们编写

```
for (i=1; i<=rows(X); i++) {
    for (j=1; j<=cols(X); j++) {
        fbufput(C, fh, "%8z", X[i,j])
    }
}
```

也许你更希望我们编写类似的代码来读回矩阵。如果我们这样做，结果将是相同的。

如果你熟悉 FORTRAN，你会知道它按列主序记录矩阵，而不是 Mata 使用的行主序。如果我们更改文件格式设计以先写入列，那么 FORTRAN 侧的编码会稍微容易一些：

| 行数 | 列数 | X[1,1] | X[2,1] | ... |
|---|---|---|---|---|
| 4 字节 | 4 字节 | 8 字节 | 8 字节 | |

我们可以这样做的一种方法是自己编写循环：

```
fh = fopen("filename", "w")
C = bufio()
fbufput(C, fh, "%4b", rows(X))
fbufput(C, fh, "%4b", cols(X))
for (j=1; j<=cols(X); j++) {
    for (i=1; i<=rows(X); i++) {
        fbufput(C, fh, "%8z", X[i,j])
    }
}
```

和

```
fh = fopen("filename", "r")
C = bufio()
rows = bufget(C, fh, "%4b")
cols = bufget(C, fh, "%4b")
X = J(rows, cols, .)
for (j=1; j<=cols(X); j++) {
    for (i=1; i<=rows(X); i++) {
        X[i,j] = bufget(C, fh, "%8z")
    }
}
```

我们可以这样做，但有更高效且更简单的方法。例如，我们可以在写入前转置矩阵，在读取后转置矩阵，如果我们就地进行该转置，我们的代码将不使用额外内存：

```
fh = fopen("filename", "w")
C = bufio()
fbufput(C, fh, "%4b", rows(X))
fbufput(C, fh, "%4b", cols(X))
_transpose(X)
fbufput(C, fh, "%8z", X)
_transpose(X)
fclose(fh)
```

读回矩阵的代码是

```
fh = fopen("filename", "r")
C = bufio()
rows = bufget(C, fh, "%4b")
cols = bufget(C, fh, "%4b")
X = bufget(C, fh, "%8z", cols, rows)
_transpose(X)
fclose(fh)
```

### 参数 C

在

- bufput(C, B, offset, bfmt, X),
- bufput(C, B, offset, bfmt, ...),
- fbufput(C, fh, bfmt, X), and
- fbufput(C, fh, bfmt, ...)

中，参数 C 指定控制向量。你通过编写

```
C = bufio()
```

来获取 C。

bufio() 返回 C，它只不过是一个填充了默认值的向量。其他缓冲区例程知道如何解释该向量。该向量包含两个信息：



- 要使用的字节序
- 要使用的缺失值编码方案

一些计算机硬件从左到右写入数字（例如，Sun），而其他计算机硬件从右到左写入数字（例如，Intel）；参见 [M-5] byteorder()。如果您打算写入二进制文件，并且希望您的文件在所有计算机上都可读，则必须编写代码来处理此问题。

许多程序员忽略此问题，因为他们编写的程序仅用于一台计算机或与他们使用的计算机类似的计算机。如果是这种情况，您也可以忽略此问题。bufio() 填充的默认字节序是您正在使用的计算机的字节序。

但是，如果您打算在不同计算机之间读写文件，则需要关注字节序，具体做法在下文“高级问题”中有描述。

您可能需要考虑的另一个问题是缺失值。如果您编写的二进制格式旨在在 Stata 之外使用，那么最好是您写入的值根本不包含缺失值。并非所有软件包都有缺失值，而拥有缺失值的软件包对其编码方式也不一致。在这种情况下，如果您要写入的数据包含缺失值，请将值更改为其他值，例如 -1、99、999 或 -9999。

但是，如果您在 Stata 中编写二进制文件以便在 Stata 中重新读取，则可以允许 Stata 的缺失值 .、.a、.b、...、.z。无需特殊操作。C 中的缺失值方案指定了这些缺失值的编码方式，目前只有一种方式，因此实际上根本没有问题。C 包含额外信息，以防 Stata 将来更改其编码缺失值的方式，这样您就有方法读写旧格式文件。此过程的工作原理在“高级问题”中有描述。

### 参数 B 和 offset

### 函数

```
bufput(C, B, offset, bfmt, X) and
bufget(C, B, offset, bfmt, ...)
```

它们不执行 I/O；它们将值复制到缓冲区中或从缓冲区复制出值。B 指定缓冲区，offset 指定其中的位置。

B 是字符串标量。

offset 是整数标量，指定 B 中的位置。偏移量 0 指定 B 的第一个字节。

对于 bufput()，B 必须已经存在且足够长以接收结果，通常会编写类似以下内容的代码：

```
B = (4 + 4 * rows(X)*cols(X)) * char(0)
bufput(C, B, 0, "%4b", rows(X))
bufput(C, B, 4, "%4b", cols(X))
bufput(C, B, 8, "%8z", X)
```

### 参数 fh

在

```
fbufput(C, fh, bfmt, X) and
fbufget(C, fh, bfmt, ...)
```

中，参数 fh 扮演 bufput() 和 bufget() 中参数 B 和 offset 的角色。数据不是复制到缓冲区或从缓冲区复制，而是写入或读取文件 fh。fh 由 fopen() 获得；参见 [M-5] fopen()。

### 参数 bfmt

在

```
bufput(C, B, offset, bfmt, X),
bufget(C, B, offset, bfmt, ...),
fbufput(C, fh, bfmt, X), and
fbufget(C, fh, bfmt, ...)
```

中，参数 bfmt 指定元素的写入或读取方式。

### 数值数据的 bfmt

数值 bfmt 如下：

| bfmt | 解释 |
|---|---|
| %8z | 8 字节浮点数 |
| %4z | 4 字节浮点数 |
| %4bu | 4 字节无符号整数 |
| %4bs | 4 字节有符号整数 |
| %4b | 4 字节 Stata 整数 |
| %2bu | 2 字节无符号整数 |
| %2bs | 2 字节有符号整数 |
| %2b | 2 字节 Stata 整数 |
| %1bu | 1 字节无符号整数 |
| %1bs | 1 字节有符号整数 |
| %1b | 1 字节 Stata 整数 |

Stata 整数与有符号整数相同，只是最大的 27 个值被解释为 .、.a、.b、...、.z。

### 字符串数据的 bfmt

字符串 bfmt 如下：

| bfmt | 解释 |
|---|---|
| %#s | 文本字符串 |
| %#S | 二进制字符串 |

其中 # 表示字符串字段的长度。示例包括 %2s 和 %639876S。

写入时，无论使用 %#s 还是 %#S，都会采取相同的操作：

- 1. 如果要写入的字符串短于 #，则该字段将用 char(0) 填充。
- 2. 如果要写入的字符串长于 #，则只写入字符串的前 # 个字节。

读取时，%#s 和 %#S 之间的区别很重要：

- 1. 使用 %#s 读取时，如果 char(0) 出现在前 # 个字节内，则返回的结果将在该点截断。
- 2. 使用 %#S 读取，在所有情况下都会返回完整的 # 个字节。

### 参数 X

在

```
bufput(C, B, offset, bfmt, X) and
fbufput(C, fh, bfmt, X)
```

中，参数 X 指定要写入的值。X 可以是实数或字符串，可以是标量、向量或矩阵。如果 X 是向量，则元素依次写入。如果 X 是矩阵，则第一行的元素依次写入，接着是第二行的元素，以此类推。

在

```
X = bufput(C, B, offset, bfmt, ...) and
X = fbufput(C, fh, bfmt, ...)
```

中，将返回 X。

### 参数 r 和 c

在以下情况中，参数 r 和 c 是可选的：

```
X = bufput(C, B, offset, bfmt),
X = bufput(C, B, offset, bfmt, c),
X = bufput(C, B, offset, bfmt, r, c),
X = fbufput(C, fh, bfmt),
X = bufget(C, fh, bfmt, c), and
X = fbufget(C, fh, bfmt, r, c).
```

如果未指定 r，则结果等同于 r = 1。
如果未指定 c，则结果等同于 c = 1。

因此，
X = bufget(C, B, offset, bfmt) 和
X = fbufget(C, fh, bfmt)
读取一个元素并返回它，而
X = bufget(C, B, offset, bfmt, c) 和
X = fbufget(C, fh, bfmt, c)

读取 c 个元素并将其作为列向量返回，而
X = bufget(C, B, offset, bfmt, r, c) 和
X = fbufget(C, fh, bfmt, r, c)
读取 r × c 个元素并将其作为 r × c 矩阵返回。

### 高级问题

设计良好的二进制文件格式在文件开头包含一个签名行：

```
fh = fopen(filename, "w")
fwrite(fh, "MyFormat For Mats v. 1.0")
/* ------1------2------ */
```

以及

```
fh = fopen(filename, "r")
if (fread(fh, 24) != "MyFormat For Mats v. 1.0") {
    errprintf("%s not My-Format file\n", filename)
    exit(610)
}
```

如果您关心字节序和缺失值映射，则应在文件中写入字节序和缺失值映射，以自然字节序写入，并做好以任一字节序读回的准备。

写入代码如下

```
fh = fopen(filename, "w")
fwrite(fh, "MyFormat For Mats v. 1.0")
C = bufio()
fbufput(C, fh, "%1bu", bufbyteorder(C))
fbufput(C, fh, "%2bu", bufmissingvalue(C))
```

读取文件的相应代码如下

```
fh = fopen(filename, "r")
if (fread(fh, 24) != "MyFormat For Mats v. 1.0") {
    errprintf("%s not My-Format file\n", filename)
    exit(610)
}

C = bufio()
bufbyteorder(C, fbufget(C, "%1bu"))
bufmissingvalue(C, fbufget(C, "%2bu"))
```

在记录字节序之前，我们在文件中写入的全部是字符串和字节。这样，以后读取文件时，可以在读取任何 2 字节、4 字节或 8 字节字段之前设置字节序。

bufbyteorder(C)——带有一个参数的 bufbyteorder()——返回 C 中记录的字节序编码。它返回 1（表示 HILO）或 2（表示 LOHI）。

bufbyteorder(C, value)——带有两个参数的 bufbyteorder()——重置 C 中记录的字节序。重置后，所有缓冲区函数都会在必要时自动反转字节。

bufmissingvalue() 的工作方式相同。带有一个参数时，它返回 C 中记录的编码方案的代码（该代码是 Stata 版本号乘以 100）。带有两个参数时，它重置该代码。重置代码后，所有使用的缓冲区例程都会自动采取适当的操作。

### 维度兼容性

- bufio():
  - 结果：列向量

- bufbyteorder(C):
  - C：由 bufio() 生成的列向量
  - 结果：1 × 1，包含 1（HILO）或 2（LOHI）

- bufbyteorder(C, byteorder):
  - C：由 bufio() 生成的列向量
  - byteorder：1 × 1，包含 1（HILO）或 2（LOHI）
  - 结果：void

- bufmissingvalue(C):
  - C：由 bufio() 生成的列向量
  - 结果：1 × 1

- bufmissingvalue(C, version):
  - C：由 bufio() 生成的列向量
  - version：1 × 1
  - 结果：void

### bufput(C, B, offset, bfmt, X):

- C：由 bufio() 生成的列向量
- B：1 × 1
- offset：1 × 1
- bfmt：1 × 1
- X：r × c
- 结果：void

### bufget(C, B, offset, bfmt):

- C：由 bufio() 生成的列向量
- B：1 × 1
- offset：1 × 1
- bfmt：1 × 1
- 结果：1 × 1

### bufget(C, B, offset, bfmt, r):

- C：由 bufio() 生成的列向量
- B：1 × 1
- offset：1 × 1
- bfmt：1 × 1
- r：1 × 1
- 结果：1 × c

### bufget(C, B, offset, bfmt, r, c):

- C：由 bufio() 生成的列向量
- B：1 × 1
- offset：1 × 1
- bfmt：1 × 1
- r：1 × 1
- c：1 × 1
- 结果：r × c

### fbufput(C, fh, bfmt, X):

- C：由 bufio() 生成的列向量
- fh：1 × 1
- bfmt：1 × 1
- X：r × c
- 结果：void

### fbufget(C, fh, bfmt):

- C：由 bufio() 生成的列向量
- fh：1 × 1
- bfmt：1 × 1
- 结果：1 × 1

### fbufget(C, fh, bfmt, r):

- C：由 bufio() 生成的列向量
- fh：1 × 1
- bfmt：1 × 1
- r：1 × 1
- 结果：1 × c

### fbufget(C, fh, bfmt, r, c):

- C：由 bufio() 生成的列向量
- fh：1 × 1
- bfmt：1 × 1
- r：1 × 1
- c：1 × 1
- 结果：r × c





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





## [M-5] cat() -- 将文件加载到字符串矩阵中

### 语法

```
string colvector cat(string scalar filename [, real scalar line1 [, real scalar line2]])
```

### 描述

cat(filename) 返回包含 ASCII 文件 filename 中各行内容的列向量。

cat(filename, line1) 返回包含 ASCII 文件 filename 中从行号 line1 开始的各行内容的列向量。

cat(filename, line1, line2) 返回包含 ASCII 文件 filename 中从行号 line1 开始并以行号 line2 结束的各行内容的列向量。

### 注释

cat(filename) 会移除各行末尾的换行符。

### 符合性

cat(filename, line1, line2):

| 参数 | 维度 |
|---|---|
| filename | 1 x 1 |
| line1 | 1 x 1（可选） |
| line2 | 1 x 1（可选） |
| 结果 | r x 1, r >= 0 |

### 诊断

如果 filename 不存在，cat(filename) 会因错误而中止。

如果 filename 包含 0 字节，cat() 返回 0 x 1 结果。

### 另请参见

- [M-4] io -- I/O 函数

## [M-5] chdir() — 操作目录

### 语法

```
string scalar pwd()
void chdir(string scalar dirpath)
real scalar _chdir(string scalar dirpath)
void mkdir(string scalar dirpath)
void mkdir(string scalar dirpath, real scalar public)
real scalar _mkdir(string scalar dirpath)
real scalar _mkdir(string scalar dirpath, real scalar public)
void rmdir(string scalar dirpath)
real scalar _rmdir(string scalar dirpath)
```

### 描述

pwd() 返回当前工作目录的完整名称（路径）。

chdir(dirpath) 将当前工作目录更改为 dirpath。如果目录不存在或操作系统无法切换到该目录，chdir() 会因错误而中止。

_chdir(dirpath) 执行相同操作，但在 chdir() 会中止时返回 170（返回码）。如果成功，_chdir() 返回 0。

mkdir(dirpath) 和 mkdir(dirpath, public) 创建目录 dirpath。如果目录已存在或无法创建，mkdir() 会因错误而中止。如果指定了 public != 0，则该目录将被赋予所有人都可读取的权限；否则，将赋予通常的权限。

_mkdir(dirpath) 和 _mkdir(dirpath, public) 执行相同操作，但在 mkdir() 会中止时返回 693（返回码）。如果成功，_mkdir() 返回 0。

rmdir(dirpath) 删除目录 dirpath。如果目录不存在、非空或操作系统拒绝删除它，rmdir() 会因错误而中止。

_rmdir(dirpath) 执行相同操作，但在 rmdir() 会中止时返回 693（返回码）。如果成功，_rmdir() 返回 0。

### 符合性

| 函数 | 参数 | 类型 |
|---|---|---|
| pwd() | 结果 | 1 x 1 |
| chdir(dirpath) | dirpath | 1 x 1 |
| chdir(dirpath) | 结果 | void |
| _chdir(dirpath) | dirpath | 1 x 1 |
| _chdir(dirpath) | 结果 | 1 x 1 |
| mkdir(dirpath, public) | dirpath | 1 x 1 |
| mkdir(dirpath, public) | public | 1 x 1（可选） |
| mkdir(dirpath, public) | 结果 | void |
| _mkdir(dirpath, public) | dirpath | 1 x 1 |
| _mkdir(dirpath, public) | public | 1 x 1（可选） |
| _mkdir(dirpath, public) | 结果 | 1 x 1 |
| rmdir(dirpath) | dirpath | 1 x 1 |
| rmdir(dirpath) | 结果 | void |
| _rmdir(dirpath) | dirpath | 1 x 1 |
| _rmdir(dirpath) | 结果 | 1 x 1 |

### 诊断

pwd() 永远不会因错误而中止，但如果操作系统不知道或没有当前目录的名称（例如，另一个进程删除了你正在工作的目录），它可以返回 ""。

如果目录不存在或操作系统无法切换到该目录，chdir(dirpath) 会因错误而中止。

_chdir(dirpath) 永远不会因错误而中止；成功时返回 0，失败时返回 170。

如果目录已存在或操作系统无法切换到它，mkdir(dirpath) 和 mkdir(dirpath, public) 会因错误而中止。

_mkdir(dirpath) 和 _mkdir(dirpath, public) 永远不会因错误而中止；成功时返回 0，失败时返回 693。

如果目录不存在、非空或操作系统无法删除它，rmdir(dirpath) 会因错误而中止。

_rmdir(dirpath) 永远不会因错误而中止；成功时返回 0，失败时返回 693。

### 另请参见

- [M-5] io — I/O 函数

## [M-5] cholesky() — Cholesky 平方根分解

### 语法

```
numeric matrix  cholesky(numeric matrix A)
void            _cholesky(numeric matrix A)
```

### 描述

cholesky(A) 返回对称（厄米特）正定矩阵 A 的 Cholesky 分解 G。如果 A 不是正定的，cholesky() 返回包含缺失值的下三角矩阵。_cholesky(A) 执行相同操作，但会用 Cholesky 结果覆盖 A。

### 注释

对称正定矩阵 A 的 Cholesky 分解 G 为

A = GG'

其中 G 为下三角矩阵。当 A 为复数时，A 必须是厄米特矩阵，而 G' 自然是 G 的共轭转置。分解通过 [M-1] LAPACK 执行。

### 符合性

| 函数 | A | 结果 |
|---|---|---|
| cholesky(A) | n × n | n × n |
| _cholesky(A) | n × n（输入/输出） | n × n |

### 诊断

如果 A 包含缺失值或 A 不是正定的，cholesky() 返回包含缺失值的下三角矩阵。如果 A 包含缺失值或 A 不是正定的，_cholesky(A) 会用包含缺失值的下三角矩阵覆盖 A。

两个函数都使用 A 下三角中的元素，而不检查 A 是否对称，或在复数情况下是否厄米特。

> 安德烈-路易·乔列斯基（1875–1918）出生于法国波尔多附近。他曾在巴黎综合理工学院学习，随后加入法国陆军。乔列斯基曾在突尼斯和阿尔及利亚服役，随后在陆军地理服务大地测量科工作，在那里他发明了这项如今闻名的方法。在 1914–1918 年战争中，他曾在孚日省和罗马尼亚服役，但在返回西线后致命受伤。乔列斯基的方法由其一位同僚军官死后整理发表，但直到 20 世纪 40 年代才引起关注。

### 参考文献

Chabert, J.-L., É. Barbin, J. Borowczyk, M. Guillemot, and A. Michel-Pajus. 1999. _算法史：从卵石到微芯片_. Trans. C. Weeks. Berlin: Springer.

### 另请参见

- [M-5] lud() — LU 分解
- [M-4] matrix — 矩阵函数

## [M-5] cholinv() — 对称、正定矩阵求逆

### 语法

```
numeric matrix  cholinv(numeric matrix A)
numeric matrix  cholinv(numeric matrix A, real scalar tol)
void            _cholinv(numeric matrix A)
void            _cholinv(numeric matrix A, real scalar tol)
```

### 描述

cholinv(A) 和 cholinv(A, tol) 返回实数或复数、对称（厄米特）、正定方阵 A 的逆矩阵。

_cholinv(A) 和 _cholinv(A, tol) 执行相同操作，但不返回逆矩阵，而是用逆矩阵覆盖原始矩阵 A。

在所有情况下，可选参数 tol 指定确定奇异性的容差；请参见下面的注释。

### 注释

这些例程计算对称正定方阵 A 的逆矩阵。有关一般方阵的逆，请参见 [M-5] luinv()。

A 必须是方阵且正定。有关非方阵或秩亏矩阵的广义逆，请参见 [M-5] qrinv() 和 [M-5] pinv()。有关实对称矩阵的广义逆，请参见 [M-5] invsym()。

cholinv(A) 在逻辑上等价于 cholsolve(A, I(rows(A))); 有关详细信息和可选 tol 参数的用法，请参见 [M-5] cholsolve()。

### 符合性

| 函数 | A | tol | 结果 |
|---|---|---|---|
| cholinv(A, tol) | n × n | 1 × 1（可选） | n × n |
| _cholinv(A, tol) | n × n（输入/输出） | 1 × 1（可选） | n × n（输出） |

### 诊断

这些函数返回的逆矩阵如果 A 为实数则为实数，如果 A 为复数则为复数。如果将这些函数用于非正定矩阵或过于接近奇异性的矩阵，则返回的将是包含缺失值的矩阵。奇异性的确定是相对于 tol 进行的。有关详细信息，请参见 [M-5] cholsolve() 注释下的容差。

如果 A 不是正定的或 A 包含缺失值，cholinv(A) 和 _cholinv(A) 返回包含所有缺失值的结果。

如果 A 是视图，_cholinv(A) 会因错误而中止。

有关可选 tol 参数的信息，请参见 [M-5] cholsolve() 和 [M-1] tolerance。

两个函数都使用 A 下三角中的元素，而不检查 A 是否对称，或在复数情况下是否厄米特。

### 另请参见

- [M-5] invsym() — 对称实矩阵求逆
- [M-5] luinv() — 方阵求逆
- [M-5] qrinv() — 通过 QR 分解求矩阵广义逆
- [M-5] pinv() — Moore–Penrose 伪逆
- [M-5] cholsolve() — 使用 Cholesky 分解求解 AX=B 中的 X
- [M-5] solve_tol() — 求解器和求逆器使用的容差
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 并获取 A 逆的函数





## [M-5] cholsolve() — 使用 Cholesky 分解求解 AX=B 中的 X

### 语法

numeric matrix cholsolve(numeric matrix A, numeric matrix B)
numeric matrix cholsolve(numeric matrix A, numeric matrix B, real scalar tol)
void _cholsolve(numeric matrix A, numeric matrix B)
void _cholsolve(numeric matrix A, numeric matrix B, real scalar tol)

### 描述

cholsolve(A, B) 对称（Hermitian）、正定的 A 求解 AX = B 并返回 X。如果 A 不是正定的或 A 是奇异的，cholsolve() 返回缺失值矩阵。

cholsolve(A, B, tol) 执行相同操作；它允许你指定判定 A 为奇异的容差；请参见下方“备注”中的容差。

_cholsolve(A, B) 和 _cholsolve(A, B, tol) 执行相同操作，区别在于它们不返回解 X，而是用解覆盖 B，并在计算过程中销毁 A 的内容。

### 备注

上述函数通过 Cholesky 分解求解 AX = B，且结果准确。当 A 不是对称正定时，[M-5] lusolve()、[M-5] qrsolve() 和 [M-5] svsolve() 是基于 LU 分解、QR 分解和奇异值分解（SVD）的替代方案。这些替代方案在处理奇异 A 的方式上有所不同。基于 LU 的例程返回缺失值，而基于 QR 和 SVD 的例程返回广义（最小二乘）解。

备注按以下标题呈现：
推导
与求逆的关系
容差

### 推导

我们希望求解 X

AX = B (1)

当 A 是对称正定时。对 A 进行 Cholesky 分解，使得 A = GG'。那么 (1) 可写为

GG'X = B (2)

定义 Z = G'X (3)

那么 (2) 可改写为

GZ = B (4)

因为 G 是下三角矩阵，求解 (4) 得 Z 很容易。一旦 Z 已知，因为 G' 是上三角矩阵，求解 (3) 得 X 也很容易。

### 与求逆的关系

请参见 [M-5] lusolve() 中“与求逆的关系”部分，以了解求解线性系统与矩阵求逆之间关系的讨论。

### 容差

使用的默认容差为

\eta = \frac{(1e-13) * trace(abs(G))}{n}

其中 G 是 A 的下三角 Cholesky 因子；n x n。如果 cholsolve()（参见 [M-5] cholsolve()）发现 A 不是正定的，或如果 A 被发现是正定的，但 G 的任何对角元素小于或等于 \eta，则 A 被声明为奇异。从数学上讲，正定性意味着矩阵不是奇异的。在所使用的数值方法中，进行两次检查：cholsolve() 进行一次检查，然后应用 \eta 规则，以确保所返回结果的数值稳定性。

如果你指定 tol > 0，则你指定的值用于乘以 \eta。或者你可以指定 tol <= 0，然后你指定值的负数将代替 \eta 使用；请参见 [M-1] 容差。

请参见 [M-5] lusolve() 以获取关于求解近奇异系统问题的详细讨论。需要牢记的主要一点是，如果 A 病态，则 A 或 B 的微小变化可能导致 X 的解出现剧烈差异。

### 维度一致性

cholsolve(A, B, tol):

| | A | B | tol |
|---|---|---|---|
| 输入 | n × n | n × k | 1 × 1（可选） |
| 结果 | n × k | | |

_cholsolve(A, B, tol):

| | A | B | tol |
|---|---|---|---|
| 输入 | n × n | n × k | 1 × 1（可选） |
| 输出 | 0 × 0 | n × k | |

### 诊断

如果 A 不是正定的或 A 包含缺失值，cholsolve(A, B, ...) 和 _cholsolve(A, B, ...) 返回全缺失值的结果。

如果 A 或 B 是视图，_cholsolve(A, B, ...) 还会中止并报错。

所有函数都使用 A 下三角的元素，而不检查 A 是否对称，或在复数情况下是否为 Hermitian 矩阵。

### 另请参见

- [M-5] cholesky() — Cholesky 平方根分解
- [M-5] cholinv() — 对称正定矩阵求逆
- [M-5] solveupper() — 求解 AX=B 中的 X，A 为三角矩阵
- [M-5] lusolve() — 使用 LU 分解求解 AX=B 中的 X
- [M-5] qrsolve() — 使用 QR 分解求解 AX=B 中的 X
- [M-5] svsolve() — 使用奇异值分解求解 AX=B 中的 X
- [M-5] solve_tol() — 求解器和求逆器使用的容差
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 用于求解 AX=B 及获取 A 逆矩阵的函数

## [M-5] comb() — 组合函数

### 语法

real matrix comb(real matrix n, real matrix k)

### 描述

comb(n, k) 返回逐元素的组合函数 n 选 k，即从 n 个项中选取 k 个项的方式数，不考虑顺序。

### 维度一致性

comb(n, k):

| 参数 | 维度 |
|---|---|
| n | r1 × c1 |
| k | r2 × c2，n 和 k 行一致 |
| 结果 | max(r1,r2) × max(c1,c2) |

### 诊断

当任一参数为缺失值，或结果将大于 10^300 时，comb(n, k) 返回缺失值。

### 另请参见

- [M-4] statistical — 统计函数

## [M-5] cond() — 条件数

### 语法

```
real scalar  cond(numeric matrix A)
real scalar  cond(numeric matrix A, real scalar p)
```

### 描述

cond(A) 返回 cond(A, 2)。
cond(A, p) 返回指定范数 p 下 A 的条件数值，其中 p 可以是 0、1、2 或 .（缺失值）。

### 备注

矩阵 A 的条件数为
cond = norm(A, p) × norm(A^-1, p)
当 A 是奇异矩阵时，这些函数返回缺失值。
接近 1 的值表明矩阵条件良好，而较大的值表明矩阵条件差。

### 维度一致性

| 函数 | A | p | 结果 |
|---|---|---|---|
| cond(A) | r × c | | 1 × 1 |
| cond(A, p) | r × c | 1 × 1 | 1 × 1 |

### 诊断

如果 p 不是 0、1、2 或 .（缺失值），cond(A, p) 中止并报错。
当 A 是奇异矩阵或 A 包含缺失值时，cond(A) 和 cond(A, p) 返回缺失值。
当 A 为空时，cond(A) 和 cond(A, p) 返回 1。
如果 SVD 算法无法收敛，cond(A) 和 cond(A, 2) 返回缺失值，这种情况极不可能发生；请参见 [M-5] svd()。

### 另请参见

- [M-5] norm( ) — 矩阵和向量范数
- [M-4] matrix — 矩阵函数

## [M-5] conj() — 复共轭

### 语法

```
numeric matrix  conj(numeric matrix Z)
void            _conj(numeric matrix A)
```

### 描述

conj(Z) 返回 Z 的逐元素复共轭，即 conj(a+bi) = a - bi。conj() 可用于实矩阵或复矩阵。如果 Z 是实数，则 Z 原样返回。

_conj(A) 用 conj(A) 替换 A。编写 _conj(A) 等同于编写 A = conj(A)，区别在于使用的内存更少。

### 备注

给定 m × n 矩阵 Z，conj(Z) 返回一个 m × n 矩阵；它不返回转置。要获取共轭转置矩阵（也称为伴随矩阵、附加矩阵、Hermitian 伴随或 Hermitian 转置），请编写

Z'

请参见 [M-2] op_transpose。

等于其共轭转置的矩阵称为 Hermitian 矩阵或自伴矩阵，尽管在本手册中，我们经常使用“对称”这一术语。

### 维度一致性

| 函数 | 输入 | 输出 |
|---|---|---|
| conj(Z) | Z: r × c | r × c |
| _conj(A) | A: r × c | A: r × c |

### 诊断

如果 Z 是实数，conj(Z) 返回实矩阵；如果 Z 是复数，则返回复矩阵。

如果 Z 是实数，conj(Z) 返回 Z 本身而非副本。这使得 conj() 在应用于实矩阵时立即执行。

如果 A 是实数，conj(A) 不执行任何操作（因此，如果 A 是视图，也不会中止）。

### 另请参见

- [M-5] _transpose() — 原地转置
- [M-4] scalar — 标量数学函数

## [M-5] corr() — 从方差矩阵生成相关系数矩阵

### 语法

```
real matrix  corr(real matrix V)
void         _corr(real matrix V)
```

### 描述

corr(V) 返回与方差矩阵 V 对应的相关系数矩阵。
_corr(V) 将 V 的内容从方差矩阵更改为相关系数矩阵。

### 备注

请参见 [M-5] mean() 中的 variance() 函数，以从数据获取方差矩阵。

### 维度一致性

| 函数 | 输入 | 输出 |
|---|---|---|
| corr(V) | V: k × k | k × k |
| _corr(V) | V: k × k | V: k × k |

### 诊断

如果 V 不是方阵，corr() 和 _corr() 中止并报错。V 也应该是对称的，但不会进行检查。

### 另请参见

- [M-5] mean() — 均值、方差和相关系数
- [M-4] statistical — 统计函数





## [M-5] cross() — 交叉乘积

### 语法

```
real matrix cross(X, Z)
real matrix cross(X, w, Z)
real matrix cross(X, xc, Z, zc)
real matrix cross(X, xc, w, Z, zc)
```

```
where
X: real matrix X
xc: real scalar xc
w: real vector w
Z: real matrix Z
zc: real scalar zc
```

### 描述

cross() 执行如下形式的计算
X'X
X'Z
X'diag(w)X
X'diag(w)Z

cross() 旨在执行统计公式中经常出现的计算。从某种意义上说，cross() 并非无法使用标准矩阵表示法轻松写出的内容。例如，cross(X, Z) 计算 X'Z。然而，cross() 相对于标准矩阵表示法具有以下差异和优势：

- 1. cross() 会忽略 X 和 Z 中包含缺失值的行，这相当于删除带有缺失值的观测值。
- 2. cross() 占用内存更少，尤其是在与视图（views）一起使用时效率特别高。
- 3. cross() 会留意特殊情况，并在特殊情况下更高效地进行计算。例如，如果你编写 cross(X, Z)，cross() 会发现两个矩阵相同，并针对对称矩阵结果进行计算。

cross(X, Z) 返回 X'Z。通常 rows(X)==rows(Z)，但 X 也可以是标量，此时将其视为指定了 J(rows(Z), 1, 1)。因此 cross(1, Z) 等同于 colsum(Z)。

cross(X, w, Z) 返回 X'diag(w)Z。通常，rows(w)==rows(Z) 或 cols(w)==rows(Z)，但 w 也可以是标量，此时将其视为指定了 J(rows(Z), 1, w)。因此 cross(X, 1, Z) 与 cross(X, Z) 相同。Z 也可以是标量，就像两参数情况一样。

cross(X, w, Z, zc) 与 cross(X, Z) 类似，返回 X'Z。然而，在四参数情况下，如果 zc!=0，X 的右侧会增补一列 1，Z 也会类似地增补。cross(X, 0, Z, 0) 等同于 cross(X, Z)。Z 可以指定为标量。

cross(X, xc, w, Z, zc) 与 cross(X, w, Z) 类似，返回 X'diag(w)Z。与四参数 cross() 一样，如果 zc!=0，X 的右侧会增补一列 1，Z 也会类似地增补。Z 和 w 均可指定为标量。cross(X, 0, 1, Z, 0) 等同于 cross(X, Z)。

### 备注

在以下示例中，我们将使用 b = (X'X)^-1X'y 计算线性回归系数，这意味着使用 sum(x/n 和方差使用 n/(n-1) × (sum x^2/n - mean^2)。有关以更数值稳定的方式进行相同计算的示例，请参见 [M-5] crossdev()。

示例使用汽车数据。由于我们使用计算方程的绝对形式，最好所有变量的值都接近 1（在这种情况下，计算方程的绝对形式完全足够）。因此我们建议

- sysuse auto
- replace weight = weight/1000

部分示例使用权重 w。为此，你可以尝试

- gen w = int(4*runiform())+1

### 示例 1：线性回归，传统方法

```
: y = .
: X = .
: st_view(y, ., "mpg")
: st_view(X, ., "weight foreign")
:
: X = X, J(rows(X),1,1)
: b = invsym(X'*X)*X'y
```

注释：不处理缺失值，如果 X 很大，则占用大量内存。

### 示例 2：使用 cross() 进行线性回归

```
: y = .
: X = .
: st_view(y, ., "mpg")
: st_view(X, ., "weight foreign")
:
: XX = cross(X,1 , X,1)
: Xy = cross(X,1 , y,0)
: b = invsym(XX)*Xy
```

注释：缺失值问题仍然存在：mpg 可能并非在 weight 和 foreign 缺失的所有地方都缺失。

### 示例 3：使用 cross() 和单个视图进行线性回归

```
: // We will form
: //
: // (y'X)'(yX) = (y'y, y'X \\ X'y, X'X)
: //
: M = .
: st_view(M, ., "mpg weight foreign", 0)
: CP = cross(M[., 1], M)
: XX = CP[1,2 \\ . , 1]
: Xy = CP[1,2 \\ . , 1]
: b = invsym(X'X)X'y
```

注释：使用单个视图可处理所有缺失值问题（我们将 st_view() 的第四个参数指定为 0）；请参见 [M-5] st_view()。

### 示例 4：使用 cross() 和子视图进行线性回归

```
: M = X = y = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(y, M, ., 1)
: st_subview(X, M, ., (2\\...))
: st_subview(X, 1, ., 1)
: XX = cross(X, X, 1)
: Xy = cross(X, 1, y, 0)
: b = invsym(XX)X'y
```

注释：使用子视图也可处理所有缺失值问题：请参见 [M-5] st_subview()。子视图方法比前一种解决方案效率稍低，但可能更易于理解。效率问题仅涉及子视图 y 和 X 所需的额外内存，这并不大。

此外，此子视图解决方案可用于处理示例 1 中所示的传统方式计算线性回归系数时的缺失值问题：

```
: M = X = y = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(y, M, ., 1)
: st_subview(X, M, ., (2\\...))
: st_subview(X, 1, ., 1)
: X = X, J(rows(X), 1, 1)
: b = invsym(X'X)X'y
```

### 示例 5：加权线性回归，传统方法

```
: M = u = y = X = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(u, M, ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3\\...))
: st_subview(X, 1, ., 1)
: X = X, J(rows(X), 1, 1)
: b = invsym(X'diag(u)*X)*X'diag(u)*y
```

注释：现在内存需求非常惊人，因为 diag(w) 是一个 N × N 矩阵！也就是说，当 N 很大时，内存需求非常惊人。Mata 的强大之处在于，你可以编写类似 invsym(X'diag(w)*X)*X'diag(w)*y 的内容并获得解。我们并非贬低传统方法；我们只是想强调其内存需求，并指出存在替代方案。

### 示例 6：使用 cross() 进行加权线性回归

```
: M = w = y = X = .
: st_view(M, ., "w mpg weight foreign", 0)
: st_subview(M, ., ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3..))
:
: XX = cross(X, X, w, X, 1)
: Xy = cross(X, 1, w, y, 0)
: b = invsym(XX)*Xy
```

注释：此处的内存需求不大于示例 4，本示例与示例 4 非常相似。我们也可以模仿示例 3 的逻辑：

```
: M = w = y = X = .
: st_view(M, ., "w mpg weight foreign", 0)
: st_subview(M, ., ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3..))
:
: CP = cross(X, 1, w, M, 1)
: X = CP[1..3, ., ., 1]
: Xy = CP[3..1, ., ., 21]
: b = invsym(XX)*Xy
```

请注意，这些解决方案与其未加权的对应方案非常相似。唯一的重要区别是 w 作为 cross() 的中间参数出现。由于将中间参数指定为标量 1 也是允许的，并且会生成未加权估计，因此上述代码可以根据 w 的定义进行修改，以生成未加权或加权估计。

### 示例 7：单个变量的均值

```
: X = .
: st_view(X, ., "mpg", 0)
: CP = cross(1, 0, X, 1)
: mean = CP[1]/CP[2]
```

注释：一个更简单且同样好的解决方案是

```
: X = .
: st_view(X, ., "mpg", 0)
: mean = mean(X, 1)
```

mean()（请参见 [M-5] mean()）是通过 cross() 实现的。实际上，mean() 是使用 cross() 的四倍精度版本实现的：请参见 [M-5] quadcross()。我们可以使用 quadcross() 实现我们的解决方案：

```
: x = .
: st_view(x, ., "mpg", 0)
:
: CP = quadcross(1.0, x, 1)
: mean = CP[1]/CP[2]
```

quadcross() 返回双精度结果，与 cross() 相同。区别在于 quadcross() 在内部计算求和时使用四倍精度。

### 示例 8：多个变量的均值

```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: CP = cross(1,0 , X,1)
: n = cols(CP)
: means = CP[|1\1|] :/ CP[n]
```

注释：上述逻辑对单个变量也适用。使用 mean()，解决方案将是

```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: means = mean(X, 1)
```

### 示例 9：多个变量的加权均值

```
: M = w = X = .
: st_view(M, ., "w mpg weight displ", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2..))
:
: CP = cross(1,0, w, X,1)
: n = cols(CP)
: means = CP[|1\1|] :/ CP[n]
```

注释：请注意，此解决方案与未加权解决方案非常相似：w 现在作为 cross() 的中间参数出现。行 CP = cross(1,0, w, X,1) 也可以编写为 CP = cross(w,0, X,1)；这不会有任何区别。

该问题的 mean() 解决方案是

```
: M = w = X = .
: st_view(M, ., "w mpg weight displ", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2..))
:
: means = mean(X, w)
```





### 示例 10：方差矩阵，传统方法 1

```
. X = .
. st_view(X, ., "mpg weight displ", 0)
. 
. n = rows(X)
. means = mean(X, 1)
. cov = (X'X/n - means'means)*(n/(n-1))
```

注释：以上并非 100% 传统，因为我们使用了 mean() 来获取均值，但这确实使解决方案更易于理解。该解决方案需要计算 X'X，要求复制数据矩阵。此外，我们使用了数值稳定性较差的计算公式。

### 示例 11：方差矩阵，传统方法 2

```
. X = .
. st_view(X, ., "mpg weight displ", 0)
. 
. n = rows(X)
. means = mean(X, 1)
. cov = (X:-means)'(X:-means) :/ (n-1)
```

注释：我们使用了更好的计算公式，在此过程中大幅增加了内存使用量。

### 示例 12：使用 cross() 的方差矩阵

```
. X = .
. st_view(X, ., "mpg weight displ", 0)
. 
. n = rows(X)
. means = mean(X, 1)
. XX = cross(X, X)
. cov = ((XX:/n)-means'means)*(n/(n-1))
```

注释：以上解决方案节省内存，但使用了数值稳定性较差的计算公式。相关函数 crossdev() 将计算偏差交叉乘积：

```
. X = .
. st_view(X, ., "mpg weight displ", 0)
. 
. n = rows(X)
. means = mean(X, 1)
. xx = crossdev(X,means,X,means)
. cov = xx:/(n-1)
```

另请参见 [M-5] crossdev()。然而，最简单的解决方案是

```
. X = .
. st_view(X, ., "mpg weight displ", 0)
. 
. cov = variance(X, 1)
```

另请参见 [M-5] mean() 以获取 variance() 函数的描述。variance() 是通过 crossdev() 实现的。

### 示例 13：加权方差矩阵，传统方法

```
: M = w = X = .
: st_view(M, ., "'w mpg weight displ'", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2\4))
:
: n = colsum(w)
: means = mean(X, w)
: cov = (X':diag(w):X/n - means'means)*(n/(n-1))
```

注释：以上我们使用了数值稳定性较差的公式。使用更好的偏差公式，我们将有：

```
: M = w = X = .
: st_view(M, ., "'w mpg weight displ'", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2\4))
:
: n = colsum(w)
: means = mean(X, w)
: cov = (X:-means)'diag(w)*(X:-means) :/ (n-1)
```

内存要求包括制作去除均值后的数据副本以及制作一个 N × N 对角矩阵。

### 示例 14：使用 cross() 的加权方差矩阵

```
: M = w = X = .
: st_view(M, ., "'w mpg weight displ'", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2\4))
:
: n = colsum(w)
: means = mean(X, w)
: cov = (cross(X,w):/n - means'means)*(n/(n-1))
```

注释：如示例 12 所示，以上解决方案节省内存但使用了数值稳定性较差的计算公式。更好的做法是使用 crossdev()：

```
: M = w = X = .
: st_view(M, ., "'w mpg weight displ'", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2\4))
:
: n = colsum(w)
: means = mean(X, w)
: cov = crossdev(X,means, w, X,means) :/ (n-1)
```

最简单的做法是使用 variance()：

```
: M = w = X = .
: st_view(M, ., "'w mpg weight displ'", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2\4))
:
: cov = variance(X, w)
```

另请参见 [M-5] crossdev() 和 [M-5] mean()。

### 关于 cross() 和缺失值的注释

cross() 在进行计算时会自动省略包含缺失值的行。然而，依赖此特性被视为不良风格，因为许多其他 Mata 函数不提供该特性，并且很容易出错。

处理缺失值的正确方法是在构建视图和子视图时排除它们，如我们上面所做的。在构建视图时，我们始终向 st_view() 指定第四个参数 0。在正式编程场景中，您可能会指定在调用 Mata 函数的 ado 文件中之前构建的 touse 变量名称。

### 维度兼容性

| 参数 | 描述 |
|---|---|
| X | n × v1 或 1 × 1，1 × 1 视同 n × 1 |
| xc | 1 × 1（可选） |
| w | n × 1 或 1 × n 或 1 × 1（可选） |
| Z | n × v2 |
| zc | 1 × 1（可选） |
| result | (v1+(xc!=0)) × (v2+(zc!=0)) |

### 诊断

cross(X, xc, w, Z, zc) 会省略 X 和 Z 中包含缺失值的行。

### 另请参见

- [M-5] crossdev() — 偏差交叉乘积
- [M-5] quadcross() — 四精度交叉乘积
- [M-5] mean() — 均值、方差和相关系数
- [M-4] statistical — 统计函数
- [M-4] utility — 矩阵实用函数

## [M-5] crossdev() — 偏差交叉乘积

### 语法

```
real matrix  crossdev(X, x, Z, z)
real matrix  crossdev(X, x, w, Z, z)
real matrix  crossdev(X, xc, x, Z, zc, z)
real matrix  crossdev(X, xc, x, w, Z, zc, z)
```

- X: 实矩阵 X
- xc: 实标量 xc
- x: 实行向量 x
- w: 实向量 w
- Z: 实矩阵 Z
- zc: 实标量 zc
- z: 实行向量 z

### 描述

crossdev() 执行形式为

```
(X:-x)'(X:-x)
(X:-x)'(Z:-z)
(X:-x)'diag(w)(X:-x)
(X:-x)'diag(w)(Z:-z)
```

的计算。

crossdev() 是 [M-5] cross() 的变体。crossdev() 在各方面都与 cross() 相同，只是多了两个参数：x 和 z。x 和 z 记录了 X 和 Z 将被偏差的量。x 和 z 通常包含 X 和 Z 的（适当加权的）列均值。

### 备注

x 通常包含与 X 相同数量的行，但如果 xc != 0，x 可能在右侧包含一个额外元素，记录常数 1 应该从中偏差的量。

z 也是如此：它通常包含与 Z 相同数量的行，但如果 zc != 0，z 可能在右侧包含一个额外元素。

### 示例 1：使用单个视图的线性回归

```
: M = .
: st_view(M, ., "mpg weight foreign", 0)
:
: means = mean(M, 1)
: CP = crossdev(M, means, M, means)
: xx = CP[2\3, 2\3]
: xy = CP[2\3, 1]
: b = invsym(xx)*xy
:
: b = b \ means[1] - means[2\3]'*b
```

将此解决方案与 [M-5] cross() 中的示例 3 进行比较。

### 示例 2：使用子视图的线性回归

```
: M = X = y = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(y, M, ., 1)
:
: st_subview(X, M, ., (2\3))
:
: xmean = mean(X, 1)
: ymean = mean(y, 1)
: xx = crossdev(X,xmean, X,xmean)
: xy = crossdev(X,xmean, y,ymean)
: b = crossdev(X,X) * ymean
: b = invsym(xx)*xy
: b = b \ ymean-xmean*b
```

将此解决方案与 [M-5] cross() 中的示例 4 进行比较。

### 示例 3：加权线性回归

```
: M = X = y = u = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(y, M, ., 1)
: st_subview(X, M, ., 2)
: st_subview(u, M, ., (3))
:
: xmean = mean(X, u)
: ymean = mean(y, u)
: xx = crossdev(X,xmean, u, X,xmean)
: xy = crossdev(X,xmean, u, y,ymean)
: b = crossdev(X,X,u) * ymean
: b = invsym(xx)*xy
: b = b \ ymean-xmean*b
```

将此解决方案与 [M-5] cross() 中的示例 6 进行比较。

### 示例 4：方差矩阵

```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: n = rows(X)
: means = mean(X, 1)
: xx = crossdev(X,means, X,means)
: cov = xx/:(n-1)
```

这正是 variance() 所做的；另请参见 [M-5] mean()。将此解决方案与 [M-5] cross() 中的示例 12 进行比较。

### 示例 5：加权方差矩阵

```
: M = w = X = .
: st_view(M, ., "'w mpg weight displ'", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2\4))
:
: n = colsum(w)
: means = mean(X, w)
: cov = crossdev(X,means, w, X,means) :/ (n-1)
```

这正是 variance() 处理加权数据时所做的；另请参见 [M-5] mean()。将此解决方案与 [M-5] cross() 中的示例 14 进行比较。

### 维度兼容性

| 参数 | 描述 |
|---|---|
| X | n × v1 或 1 × 1，1 × 1 视同 n × 1 |
| xc | 1 × 1（可选） |
| x | 1 × v1 或 1 × v1 + (xc != 0) |
| w | n × 1 或 1 × n 或 1 × 1（可选） |
| Z | n × v2 |
| zc | 1 × 1（可选） |
| z | 1 × v2 或 1 × v2 + (zc != 0) |
| result | (v1 + (xc != 0)) × (v2 + (zc != 0)) |

### 诊断

crossdev(X, xc, x, w, Z, zc, z) 会省略 X 和 Z 中包含缺失值的行。

### 另请参见

- [M-5] cross() — 交叉乘积
- [M-5] quadcross() — 四精度交叉乘积
- [M-4] utility — 矩阵实用函数
- [M-4] statistical — 统计函数





## [M-5] cvpermute() — 获取所有排列

### 语法

```
info = cvpermutesetup(real colvector V [, real scalar unique])
```

```
real colvector cvpermute(info)
```

其中 info 应声明为转置。

### 描述

cvpermute() 逐次返回列向量 V 的所有排列值。如果 V = (1\2\3)，则有六个排列，分别为 (1\2\3)、(1\3\2)、(2\1\3)、(2\3\1)、(3\1\2) 和 (3\2\1)。如果 V = (1\2\1)，则有三个排列，分别为 (1\1\2)、(1\2\1) 和 (2\1\1)。

通过调用 cvpermutesetup() 指定向量 V。

```
info = cvpermutesetup(V)
```

info 保存 cvpermute() 所需的信息，传递给 cvpermute() 的是 info 而非 V。要获取排列，需反复调用 cvpermute()，直到其返回 J(0,1,.)。

```
info = cvpermutesetup(V)
while ((cvpermute(info)) != J(0,1,.)) {
    ...
}
```

列向量 p 将包含 V 的一个排列。

cvpermutesetup() 可指定一个或两个参数：

```
info = cvpermutesetup(V)
info = cvpermutesetup(V, unique)
```

通常不指定 unique。如果指定 unique，其应为 0 或 1。不指定 unique 等同于指定 unique = 0。指定 unique = 1 表示 V 的元素是唯一的，或至少应被视为唯一。

当 V 的参数是唯一的时——例如，V = (1\2\3)——指定 unique = 1 会使 cvpermute() 运行得更快。返回的排列相同，尽管通常顺序不同。

当 V 的参数不唯一时——例如，V = (1\2\1)——指定 unique = 1 会使 cvpermute() 将它们视为唯一。使用 unique = 0 时，(1\2\1) 有三个排列。使用 unique = 1 时，有六个排列，与 (1\2\3) 的情况相同。

### 注释

### 示例 1

您有以下数据：

| v1 | v2 |
|---|---|
| 22 | 29 |
| 17 | 33 |
| 21 | 26 |
| 20 | 32 |
| 16 | 35 |

您希望对 v1 和 v2 之间的相关性进行精确排列检验。

也就是说，您希望 (1) 计算 v1 和 v2 之间的相关性——将该值记为 r——然后 (2) 计算 v1 的所有排列与 v2 之间的相关性，并统计结果比 r 更极端的次数。

对于第一步，

```
: X = (22, 29 \
> 17, 33 \
> 21, 26 \
> 20, 32 \
> 16, 35)
:
: correlation(X)
[symmetric]
                 1        2
  +---------------------+
1 |  1                |
2 |  -.8468554653   1  |
  +---------------------+
```

相关性为 –.846855。对于第二步，

```
: V1 = X[1]
: V2 = X[,2]
: num = den = 0
: info = cvpermutesetup(V1)
: while ((V1=cvpermute(info))' != J(0,1,.)) {
>   rho = correlation((V1,V2))[2,1]
>   if (rho<=-.8468 | rho>=.8468) num++
>   den++
> }
: (num, den, num/den)
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 13 | 120 | .108333333 |

在 120 个排列中，有 13 个（10.8%）超出了 .846855 或 –.846855。

### 示例 2

您现在希望使用 Spearman 秩相关系数做同样的事情。Mata 没有计算该系数的函数，但 Stata 有一个可执行此操作的命令——参见 [R] spearman——因此我们将使用 Stata 命令作为子程序。

这次，我们将假设数据已加载到 Stata 数据集中：

```
. list

      var1   var2
 1.     22     29
 2.     17     33
 3.     21     26
 4.     20     32
 5.     16     35
```

对于第一步，

```
. spearman var1 var2

Number of obs =       5
Spearman's rho =   -0.9000
Test of Ho: var1 and var2 are independent
    Prob > |t| =       0.0374
```

对于第二步，

```
. mata
------------------------------------------------- mata (type end to exit) -----
: V1 = st_data(., "var1")
: info = cvpermutesetup(V1)
: num = den = 0
: while ((V1=cvpermute(info)) != J(0,1,.)) {
>     st_store(., "var1", V1)
>     rho = spearman("var1", "var2")
>     if (rho >= .9 | rho <= -.9) num++
>     den++
> }
: (num, den, num/den)
             1        2         3
   1     2      120  .0166666667
```

只有两个排列产生的秩相关系数大小至少为 .9。

在上述代码中，我们从 r(rho) 获取了秩相关系数，我们从 [R] spearman 了解到 spearman 将其存储在此处。

另请注意，我们如何通过 st_store() 替换 var1 的内容。我们的代码会更改数据集，因此可以改进。

### 符合性

```
cvpermutesetup(V, unique):
    V:      n x 1
    unique: 1 x 1         (optional)
          1 x L
```

```
cvpermute(info):
    info:   1 x L
    result: n x 1 or 0 x 1
```

其中

L = \begin{cases} 3 & \text{如果 } n = 0 \\ 4 & \text{如果 } n = 1 \\ (n+3)(n+2)/2 - 6 & \text{否则} \end{cases}

L 的值并不重要，只是 cvpermutesetup() 返回的 info 向量随后传递给 cvpermute() 会占用内存。例如，内存 (8 * L)

| n | L | 总内存 (8 * L) |
|---|---|---|
| 5 | 22 | 176 字节 |
| 10 | 72 | 576 |
| 50 | 1,372 | 10,560 |
| 100 | 5,247 | 41,976 |
| 1,000 | 502,497 | 4,019,976 |

### 诊断

当没有更多排列时，cvpermute() 返回 J(0, 1, .)。

### 另请参见

[M-4] statistical — 统计函数

## [M-5] date() — 日期和时间操作

### 语法

```
tc = clock(strdatetime, pattern [, year])
tc = mdyms(month, day, year, hour, minute, second)
tc = hms(h, hour, minute, second)
tc = hms(hour, minute, second)
hour = hh(tc)
minute = mm(tc)
second = ss(tc)
td = dofc(tc)

rC = Cofc(tc)
rC = Clock(strdatetime, pattern [, year])
rC = Cmdyms(month, day, year, hour, minute, second)
rC = Cdhms(id, hour, minute, second)
rC = Chms(hour, minute, second)
hour = hhC(rC)
minute = mmC(rC)
second = ssC(rC)
td = dofC(rC)
rC = cofC(tc)

td = date(strdate, dpattern [, year])
td = mdy(month, day, year)
rv = yw(year, week)
m = ym(year, month)
tq = yq(year, quarter)
th = yh(year, half)
tc = cofd(id)
rC = Cofd(td)
```

```
td = dofb(tb, "calendar*")
tb = bofd("calendar", td)

month = month(td)
day = day(td)
year = year(td)
dow = dow(td)
week = week(td)
quarter = quarter(td)
half = halfyear(td)
doy = doy(td)

ty = yearly(strdate, ypattern [, year])
ty = yofd(td)
td = dofy(ty)

th = halfyearly(strhdate, hpattern [, year])
th = hofd(td)
td = dofh(th)

tq = quarterly(strqdate, qpattern [, year])
tq = qofd(td)
td = dofq(tq)

tm = monthly(strmdate, mpattern [, year])
tm = mofd(td)
td = dofm(tm)

tw = weekly(strwdate, wpattern [, year])
tw = wofd(td)
td = dofw(tw)
```

```
hours = hours(ms)
minutes = minutes(ms)
seconds = seconds(ms)
ms = msofhours(hours)
ms = msofminutes(minutes)
ms = msofseconds(seconds)
```

其中

- **tc:** 来自 01jan1960 00:00:00.000 的毫秒数，未调整闰秒
- **tC:** 来自 01jan1960 00:00:00.000 的毫秒数，已调整闰秒
- **strdatetime:** 字符串格式的日期、时间或日期/时间，例如 "15jan1992"、"1/15/1992"、"1*15*1992"、"9:15"、"13:42"、"1*42 p.m."、"January 15, 1992"、"15jan1992 9:15"、"1/15/1992 13:42"、"15-1-1992 1:42 p.m."、"January 15, 1992 1:42:15.002 pm"
- **pattern:** strdatetime 中月、日、年、时、分、秒的顺序，加上可选的默认世纪，例如 "MDYhms"（表示日、月、年、时、分、秒）、"DMYhm"、"MDYm"、"hmDMY"、"hmDY"、"hms"、"hm"、"MDY"、"MD19Y"、"MDY20Yhm"
- **td:** 来自 01jan1960 的天数
- **tb:** 业务日期（天数）
- **calendar:** 包含日历名称或 %tb 格式的字符串标量
- **strdate:** 字符串格式的日期，例如 "15jan1992"、"1/15/1992"、"1*15-1992"、"January 15, 1992"
- **dpattern:** strdate 中月、日、年的顺序，加上可选的默认世纪，例如 "DMY"（表示日、月、年）、"MDY"、"MD19Y"
- **hour:** 小时，0–23
- **minute:** 分钟，0–59
- **second:** 秒，0.000–59.999（闰秒情况下最大为 60.999）
- **month:** 月份号，1–12
- **day:** 日期号，1–31
- **year:** 年份，例如 1942、1995、2008
- **week:** 年内周数，1–52
- **quarter:** 年内季度，1–4
- **half:** 年内半期，1–2
- **dow:** 星期几，0–6，0 = 星期日
- **doy:** 年内天数，1–366





- ry: 日历年
- strdate: 字符串格式的日历年，例如 "1980", "80"
- ypattern: strdate 的模式，例如 "Y", "19Y"
- th: 从 1960h1 开始的半数
- strhdate: 字符串格式的 hdate，例如 "1982-1", "1982h2", "2 1982"
- hpattern: strhdate 的模式，例如 "YH", "19YH", "HY"
- tq: 从 1960q1 开始的季度数
- strqdate: 字符串格式的 qdate，例如 "1982-3", "1982q2", "3 1982"
- qpattern: strqdate 的模式，例如 "YQ", "19YQ", "QY"
- tm: 从 1960m1 开始的月数
- strmdate: 字符串格式的 mdate，例如 "1982-3", "1982m2", "3/1982"
- mpattern: strmdate 的模式，例如 "YM", "19YM", "MR"
- tw: 从 1960w1 开始的周数
- strwdate: 字符串格式的 wdate，例如 "1982-3", "1982w2", "1982-15"
- wpattern: strwdate 的模式，例如 "YW", "19YW", "WY"
- hours: 小时时间间隔（正或负，实数）
- minutes: 分钟时间间隔（正或负，实数）
- seconds: 秒时间间隔（正或负，实数）
- ms: 毫秒时间间隔（正或负，整数）

函数按元素逐个返回结果。函数通常与标量一起使用。

除 str* 和 *pattern 变量外，所有变量均为实数矩阵，后两者为字符串矩阵。

### 描述

### 一致性

```
clock(strdatetime, pattern, year), Clock(strdatetime, pattern, year):
    strdatetime: r1 × c1
    pattern: r2 × c2 (c-conformable with strdatetime)
    year: r3 × c3 (optional, c-conformable)
    result: max(r1,r2,r3) × max(c1,c2,c3)
```

```
mdyhms(month, day, year, hour, minute, second),
Cmdyhms(month, day, year, hour, minute, second):
month: r1 x c1
day: r2 x c2
year: r3 x c3
hour: r4 x c4
minute: r5 x c5
second: r6 x c6 (all variables c-conformable)
result: max(r1,r2,r3,r4,r5,r6) x max(c1,c2,c3,c4,c5,c6)
```

```
hms(hour, minute, second), Chms(hour, minute, second):
hour: r1 x c1
minute: r2 x c2
second: r3 x c3
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
dhms(td, hour, minute, second), Chdms(td, hour, minute, second):
td: r1 x c1
hour: r2 x c2
minute: r3 x c3
second: r4 x c4 (all variables c-conformable)
result: max(r1,r2,r3,r4) x max(c1,c2,c3,c4)
```

```
hh(x), mm(x), ss(x), hhC(x), mmC(x), ssC(x):
x: r x c
result: r x c
```

```
date(strdate, dpattern, year):
strdate: r1 x c1
dpattern: r2 x c2 (c-conformable with strdate)
year: r3 x c3 (optional, c-conformable)
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
mdy(month, day, year):
month: r1 x c1
day: r2 x c2
year: r3 x c3 (all variables c-conformable)
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
yw(year, detail), ym(year, detail), yq(year, detail), yh(year, detail):
year: r1 x c1
detail: r2 x c2 (c-conformable with year)
result: max(r1,r2) x max(c1,c2)
```

```
month(id), day(id), dow(id), week(id), quarter(id), halfyear(id), doy(id):
id: r x c
result: r x c
```

```
yearly(str, pat, year), halfyearly(str, pat, year), quarterly(str, pat, year),
monthly(str, pat, year), weekly(str, pat, year):
str: r1 x c1
pat: r2 x c2 (c-conformable with str)
year: r3 x c3 (optional, c-conformable)
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
Cofc(x), cofC(x), dofc(x), dofC(x), cofd(x), Cofd(x), yofd(x), dofy(x), hofd(x), dofh(x), qofd(x), dofq(x), mofd(x), dofm(x), wofd(x), dofw(x):
x: r x c
result: r x c
```

```
dofb(ib, "calendar")
ib: r x c
calendar: 1 x 1
result: r x c

dofb("calendar", id)
calendar: 1 x 1
id: r x c
result: r x c
```

```
hours(x), minutes(x), seconds(x), msofhours(x), msofminutes(x), msofseconds(x):
x: r x c
result: r x c
```

### 诊断

无。

### 另请参见

- [M-5] scalar — 标量数学函数

## [M-5] deriv() — 数值导数

### 语法

```
D = deriv_init()

(various)  deriv_init_evaluator(D [, ffunction() ])
(various)  deriv_init_evaluatortype(D [, evaluatortype])
(various)  deriv_init_params(D [, real rowvector parameters])
(various)  deriv_init_argument(D, real scalar k [, X])
(various)  deriv_init_narguments(D [, real scalar K])
(various)  deriv_init_weights(D [, real colvector weights])
(various)  deriv_init_h(D [, real rowvector h])
(various)  deriv_init_scale(D [, real matrix scale])
(various)  deriv_init_bounds(D [, real rowvector minmax])
(various)  deriv_init_search(D [, search])
(various)  deriv_init_verbose(D [, "on"|"off"])

(various)  deriv(D, {0|1|2})
real scalar  _deriv_D{0|1|2})

real scalar  deriv_result_value(D)
real vector  deriv_result_values(D)
void         _deriv_result_values(D, v)
real rowvector  deriv_result_gradient(D)
void         _deriv_result_gradient(D, g)
real matrix  deriv_result_scores(D)
void         _deriv_result_scores(D, S)
real matrix  deriv_result_Jacobian(D)
void         _deriv_result_Jacobian(D, J)
real matrix  deriv_result_Hessian(D)
void         _deriv_result_Hessian(D, H)
real rowvector deriv_result_h(D)
real matrix deriv_result_scale(D)
real matrix deriv_result_delta(D)
real scalar deriv_result_errorcode(D)
string scalar deriv_result_errortext(D)
real scalar deriv_result_returncode(D)
void deriv_query(D)
```

其中，如果声明了 D，则应声明为

transmorphic D

其中，在 deriv_init_evaluatortype() 中可选指定的 evaluatortype 为

| evaluatortype | 说明 |
| --- | --- |
| "d" | function() 返回标量值 |
| "v" | function() 返回列向量值 |
| "t" | function() 返回行向量值 |

如果未设置，默认值为 "d"。

其中，在 deriv_init_search() 中可选指定的 search 为

| search | 说明 |
| --- | --- |
| "interpolate" | 使用线性和二次插值搜索最优 delta |
| "bracket" | 使用带限二次公式搜索最优 delta |
| "off" | 不搜索最优 delta |

如果未设置，默认值为 "interpolate"。

### 描述

这些函数计算实参数值 p 处的实函数 f(p) 的导数。

deriv_init() 开始定义问题并返回 D，即包含默认值的问题描述句柄集。

然后，deriv_init.*(D, ...) 函数允许您修改这些默认值。使用这些函数来描述您的特定问题：设置函数 f() 的标识、设置参数值等。

然后 deriv(D, todo) 根据 todo 的值计算导数。

deriv(D, 0) 返回函数值而不计算导数。

deriv(D, 1) 返回一阶导数，对于标量值函数（类型 d 和 v）也称为梯度向量，对于向量值函数（类型 t）也称为雅可比矩阵。

deriv(D, 2) 返回二阶导数矩阵，也称为海森矩阵：同时也会计算梯度向量。此语法不允许用于类型 t 求值器。

然后可以使用 deriv_result*() 函数访问与解相关的其他值。

通常到此为止。在其他情况下，您可以在其他参数值处计算导数：

```
deriv_init_params(D, p_all)
deriv(D, todo)
```

旁注：deriv_init*=(D, ...) 函数有两种操作模式。每个都有一个可选参数，您指定它以设置值，省略它以查询值。例如，deriv_init_params() 的完整语法是

```
void deriv_init_params(D, real rowvector parameters)
real rowvector deriv_init_params(D)
```

第一种语法设置参数值且不返回任何内容。第二种语法返回先前设置的（或如果未设置则为默认）参数值。

所有 deriv_init*(D, ...) 函数的工作方式相同。

### 备注

备注按以下标题呈现：

- 第一个示例
- 符号和公式
- 类型 d 求值器
- 类型 d 求值器示例
- 类型 v 求值器
- 用户定义的参数
- 类型 v 求值器示例
- 类型 t 求值器
- 类型 t 求值器示例
- 类型 t 求值器的函数

```
deriv_init()
deriv_init_evaluator() and deriv_init_evaluatortype()
deriv_init_argument() and deriv_init_narguments()
deriv_init_query()
deriv_init_params()
deriv_init_bounds()
Advanced init functions
deriv_init_bounds(), deriv_init_scale(), ... and deriv_init_search()
deriv_init_verbose()
deriv()
deriv_result_values()
deriv_result_gradient()
deriv_result_scores()
deriv_result_Jacobian()
deriv_result_converged()
deriv_result_scale(), ... and deriv_result_delta()
deriv_result_errorcode(), ...errortext(), and ...returncode()
deriv_query()
```





### 第一个示例

导数函数可以交互式使用。

下面我们使用这些函数在 x = 0 处计算 f'(x)，其中函数为

```
f(x) = exp(-x^2 + x - 3)
: void myeval(x, y)
> {
>     y = exp(-x^2 + x - 3)
> }
: D = deriv_init()
: deriv_init_evaluator(D, &myeval())
: deriv_init_params(D, 0)
: dydx = deriv(D, 1)
: dydx
.0497870683
: exp(-3)
.0497870684
```

鉴于上述函数，其导数为 f'(x) = (-2*x+1)*exp(-x^2+x-3)，因此 f'(0) = exp(-3)。

### 记法与公式

我们以上述数学家思考的方式编写，即对 y = f(x) 求导。而统计学家则倾向于对 s = f(β) 求导。为了避免偏袒，我们将写成 x = f(p)，并使用以下记法来表述一般问题：

对 v = f(p) 关于 p 求导，其中
v: 标量
p: 1 x np

梯度向量为 g = f'(p) = df/dp，其中
g: 1 x np

而黑森矩阵为 H = f''(p) = d^2f/dpdp'，其中
H: np x np

deriv() 也可用于向量值函数。以下是向量值函数的记法：

对 v = f(p) 关于 p 求导，其中
v: 1 x m；向量
p: 1 x np

雅各比矩阵为 J = f'(p) = df/dp，其中
J: nv x np

并且
J[i,j] = dv[i]/dp[j]

当与向量值函数一起使用时，deriv() 不会计算二阶导数。

deriv() 使用以下公式计算 f() 在 p 处的数值导数：

f'(p) = (f(p + d) - f(p - d)) / 2d

其中 d 称为用于计算数值导数的增量。为了搜索最优增量，我们将 d 分解为两部分。

d = h × scale

默认情况下，h 是一个取决于参数值的固定值。

h = (abs(p)+1e-3)*1e-3

deriv() 搜索一个 scale 值，以得到最优数值导数，即 d 尽可能小，但受限于 f(x + d) - f(x - d) 的计算精度至少为双精度数精度的一半。这是通过搜索 scale 使得 f(x + d) 和 f(x - d) 落在 v0 和 v1 之间来实现的，其中

```
v0 = (abs(f(x))+1e-8)*1e-8
v1 = (abs(f(x))+1e-7)*1e-7
```

使用 deriv_init_h() 更改默认 h 值。使用 deriv_init_scale() 更改默认初始 scale 值。使用 deriv_init_bounds() 更改用于确定最优 scale 的默认边界 (1e-8, 1e-7)。

### 类型 d 求值器

在使用导数函数之前，必须编写一个求值器函数来计算 f()。我们上面展示的示例就是所谓的类型 d 求值器。我们继续沿用该类型。

我们编写的求值器函数如下

```
void myeval(x, y)
{
    y = exp(-x^2 + x - 3)
}
```

所有类型 d 求值器的开头方式相同。

```
void evaluator(x, y)
```

虽然参数命名由你决定。我们按照数学家的思维方式命名了参数，当然也可以按照统计学家的思维方式命名：

```
void evaluator(b, s)
```

为了避免偏袒，我们将写成

```
void evaluator(p, v)
```

也就是说，我们将从计算 v = f(p) 关于 p 元素的导数的角度来思考。

以下是类型 d 求值器的完整定义：

```
void evaluator(real rowvector p, v)
where v is the value to be returned:

v:  real scalar

evaluator() is to fill in v given the values in p.
evaluator() may return v = ., if f() cannot be evaluated at p.
```

### 类型 d 求值器示例

我们希望在 p1 = 1 和 p2 = 2 处计算以下函数的梯度：

v = exp(-p₁² - p₂² - p₁p₂ + p₁ - p₂ - 3)

我们对该问题的数值解如下

```
: void eval_d(p, v)
> {
>     v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
> }
: D = deriv_init()
: deriv_init_evaluator(D, &eval_d())
: deriv_init_params(D, (1,2))
: grad = deriv(D, 1)
: grad
         1             2
+---------------------------------------------+
1 |  -.0000501051   -.0001002102  |
+---------------------------------------------+

(: -2*1 - 2 + 1)*exp(-1^2 - 2^2 - 1*2 + 1 - 2 - 3)
:-0.000051051
(: -2*2 - 1 - 1)*exp(-1^2 - 2^2 - 1*2 + 1 - 2 - 3)
:-0.0001002102
```

对于此问题，梯度函数的元素由以下公式给出，我们可以看到 deriv() 计算出的值与解析结果一致（精度为显示的有效数字位数）。

dv/dp₁ = (-2p₁ - p₂ + 1) exp(-p₁² - p₂² - p₁p₂ + p₁ - p₂ - 3)

dv/dp₂ = (-2p₂ - p₁ - 1) exp(-p₁² - p₂² - p₁p₂ + p₁ - p₂ - 3)

### 类型 v 求值器

在某些统计应用中，你会发现类型 v 求值器比类型 d 求值器更方便编码。

在统计应用中，人们倾向于将数据视为排列在矩阵 X 中的一组值，其行即为观测值。函数 h(p, X[, i, ...]) 可以分别对每一行计算，而这些结果值的总和构成了我们希望求导的函数 f(p)。

类型 v 求值器适用于此类情况。

在类型 d 求值器中，你返回标量 v = f(p)。

在类型 v 求值器中，你返回一个列向量 v，使得 colsum(v) = f(p)。

类型 v 求值器的代码大纲与类型 d 求值器相同。唯一的区别是，在 d 情况中 v 是实标量，而在 v 情况中 v 现在是实列向量。

### 用户定义的参数

类型 v 求值器出现在统计应用中，在这样的应用中，存在数据；也就是说，仅知道 p 不足以计算 v、g 和 H。实际上，在编码类型 d 求值器时也可能出现同样的问题。

你可以向求值器传递额外参数。无论类型如何，所有求值器的第一行都是

```
void evaluator(p, v)
```

如果你编写

```
deriv_init_argument(D, 1, X)
```

第一行变为

```
void evaluator(p, X, v)
```

如果你编写

```
deriv_init_argument(D, 1, X)
```

```
deriv_init_argument(D, 2, Y)
```

第一行变为

```
void evaluator(p, X, Y, v)
```

以此类推，最多可传递九个额外参数。也就是说，你可以指定要传递给函数的额外参数。

### 类型 v 求值器示例

你有以下数据：

| i | x |
|---|---|
| 1 | .35 |
| 2 | .29 |
| 3 | .3 |
| 4 | .53 |
| 5 | .65 |
| 6 | .56 |
| 7 | .37 |
| 8 | .16 |
| 9 | .26 |
| 10 | .19 |

你认为这些数据是由固定参数 alpha 和 beta 的贝塔分布过程生成的，你希望在 alpha 和 beta 的某些值（下文中的 a 和 b）处计算与对数似然相关的梯度向量和黑森矩阵。贝塔分布的密度公式为

density(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} x^{a-1} (1-x)^{b-1}

在我们针对此问题的类型 v 解中，我们在 a = 0.5 和 b = 2 处计算梯度和黑森矩阵。

```
: void lnbeta(todo, p, x, lnf)
> {
>     a = p[1]
>     b = p[2]
>     lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :*
>         (a-1)*log(x) :+ (b-1)*log(1:-x)
> }
> 
> : D = deriv_init()
> : deriv_init_evaluator(D, &lnbeta(todo, v()))
> : deriv_init_evaluatortype(D, "v")
> : deriv_init_params(D, (0.5, 2))
> : deriv_init_argument(D, 1, x)      <- important
> : deriv(D, 2)
[symmetric]
        1          2
    +-----------------------------+
  1 |  -116.4988089  |
  2 |   8.724410052  -1.715062542  |
    +-----------------------------+

: deriv_result_gradient(D)
1
+-----------------------------+
1 |  15.12587465  -1.701917722  |
+-----------------------------+
```

请注意以下几点：

- 1. 我们没有将返回值称为 v，而是称其为 lnf。你可以随意命名参数。
- 2. 我们通过编写 deriv_init_argument(D, 1, x) 安排传递一个额外参数。该额外参数是向量 x，我们之前已为你列出。在我们的函数中，我们将该参数接收为 x，但也可以使用不同的名称，就像我们使用 lnf 而不是 v 一样。
- 3. 我们将求值器类型设置为 "v"。

### 类型 t 求值器

当你需要从向量值函数计算雅各比矩阵时，使用类型 t 求值器。

类型 t 求值器与类型 v 求值器不同之处在于，得到的值向量不应求和。一个示例是函数 f() 从 p 的定义域到 v 的定义域执行非线性变换的情况。

### 类型 t 求值器示例

让我们计算以下变换的雅各比矩阵：

v₁ = p₁ + p₂

v₂ = p₁ - p₂

以下是我们的数值解，在 p = (0, 0) 处评估雅各比矩阵：

```
: void eval_t1(p, v, )
> {
>     y = J(1,2,.)
>     v[1] = p[1] + p[2]
>     v[2] = p[1] - p[2]
> }
>
> : D = deriv_init()
> : deriv_init_evaluator(D, &eval_t1())
> : deriv_init_evaluatortype(D, "*")
> : deriv_init_params(D, (0,0))
> : deriv(D, 1)
[symmetric]
     1   2
   +---------
 1 |  1
 2 |  1  -1
```

现在让我们计算一个不那么平凡的变换的雅各比矩阵：

v₁ = p₁²

v₂ = p₁ p₂





Here is our numerical solution, evaluating the Jacobian at p = (1,2):

```
void eval_t2(p, v)
{
v = (1,2,.)
v[1] = p[1]^2
v[2] = p[1] * p[2]
}
D = deriv_init()
deriv_init_evaluator(D, &eval_t2())
deriv_init_evaluatortype(D, "t*")
deriv_init_params(D, (1,2))
deriv(D, 1)
```

| | 1 | 2 |
|---|---|---|
| 1 | 1.999999998 | 0 |
| 2 | 2 | 1 |

### Functions

### deriv_init()

```
transmorphic deriv_init()
```

deriv_init() 用于开始一个求导问题。将返回的结果存储在你选择的变量名中；本文档中我们使用了 D。你将 D 作为其他 deriv*() 函数的第一个参数传递。

deriv_init() 将所有 deriv_init*() 值设置为默认值。你可以使用 deriv_init*() 的查询形式来确定单个默认值，或者使用 deriv_query() 查看所有默认值。

deriv_init*() 的查询形式可以在调用 deriv() 之前或之后使用。

### deriv_init_evaluator() 和 deriv_init_evaluatortype()

```
void deriv_init_evaluator(D, pointer(function) scalar fptr)
void deriv_init_evaluatortype(D, evaluatortype)
pointer(function) scalar deriv_init_evaluator(D)
string scalar deriv_init_evaluatortype(D)
```

deriv_init_evaluator(D, fptr) 指定用于求值 f(p) 的函数。必须使用此函数。如果你的函数名为 myfcn()，则代码为 deriv_init_evaluator(D, &myfcn())。

deriv_init_evaluatortype(D, evaluatortype) 指定使用 deriv_init_evaluator() 设置的函数的功能。evaluatortype 的可选值为 "d"、"v" 和 "t*"。如果你不调用此函数，默认值为 "d"。

deriv_init_evaluator(D) 返回指向已设置函数的指针。

deriv_init_evaluatortype(D) 返回当前设置的求值器类型。

### deriv_init_argument() 和 deriv_init_narguments()

void deriv_init_argument(D, real scalar k, X)
void deriv_init_narguments(D, real scalar K)
pointer scalar deriv_init_argument(D, real scalar k)
real scalar deriv_init_narguments(D)

deriv_init_argument(D, k, X) 将求值器函数的第 k 个额外参数设置为 X。X 可以是任何东西，包括视图矩阵甚至函数指针。不会复制 X；存储的是 X 的指针，因此在设置 X 和 X 被使用之间对 X 所做的任何更改都将反映在传递给求值器函数的内容中。

deriv_init_narguments(D, K) 设置要传递给求值器函数的额外参数的数量。此函数无用，仅为了完整性而包含。当你使用 deriv_init_argument() 时，额外参数的数量会自动设置。

deriv_init_argument(D, k) 返回先前设置的对象的指针。
deriv_init_narguments(D) 返回传递给求值器函数的额外参数的数量。

### deriv_init_weights()

```
void deriv_init_weights(D, real colvector weights)
pointer scalar deriv_init_weights(D)
```

deriv_init_weights(D, weights) 设置与类型 v 求值器一起用于生成函数值的权重。默认情况下，使用类型 v 求值器的 deriv() 使用 colsum(v) 来计算函数值。使用权重时，deriv() 使用 cross(weights, v)。weights 必须与求值器返回的列向量行兼容。

deriv_init_weights(D) 返回先前设置的权重向量的指针。

### deriv_init_params()

```
void deriv_init_params(D, real rowvector params)
real rowvector deriv_init_params(D)
```

deriv_init_params(D, params) 设置将计算导数的参数值。必须使用此函数。

deriv_init_params(D) 返回计算导数时的参数值。

### 高级初始化函数

其余的 deriv_init_*() 函数提供对数值求导器的更精细控制。

### deriv_init_h(), deriv_init_scale(), deriv_init_bounds(), deriv_init_search()

```
void    deriv_init_h(D, real rowvector h)
void    deriv_init_scale(D, real rowvector s)
void    deriv_init_bounds(D, real rowvector minmax)
void    deriv_init_search(D, search)
real rowvector deriv_init_h(D)
real rowvector deriv_init_scale(D)
real rowvector deriv_init_bounds(D)
string scalar deriv_init_search(D)
```

deriv_init_h(D, h) 设置用于计算数值导数的 h 值。

deriv_init_scale(D, s) 设置用于计算数值导数的起始缩放值。

deriv_init_bounds(D, minmax) 设置用于搜索最优缩放值的最小值和最大值。默认值为 minmax = (1e-8, 1e-7)。

deriv_init_search(D, "interpolate") 导致 deriv() 使用线性和二次插值来搜索计算数值导数的最优 delta。这是默认搜索方法。

deriv_init_search(D, "bracket") 导致 deriv() 使用带括号的二次公式来搜索计算数值导数的最优 delta。

deriv_init_search(D, "off") 阻止 deriv() 搜索最优 delta。

deriv_init_h(D) 返回用户指定的 h 值。

deriv_init_scale(D) 返回用户指定的起始缩放值。

deriv_init_bounds(D) 返回用户指定的搜索边界。

deriv_init_search(D) 返回当前设置的搜索方法。

### deriv_init_verbose()

```
void    deriv_init_verbose(D, verbose)
string scalar deriv_init_verbose(D)
```

deriv_init_verbose(D, verbose) 设置在 deriv() 或 _deriv() 执行过程中出现的错误消息是否显示。将 verbose 设置为 "on" 表示显示它们；"off" 表示不显示。默认值为 "on"。将 verbose 设置为 "off" 仅对 _deriv() 的用户有意义。

deriv_init_verbose(D) 返回 verbose 的当前值。

### deriv()

```
(various) deriv(D, todo)
```

deriv(D, todo) 调用求导过程。如果出错，deriv() 会中止并报错。

- deriv(D, 0) 返回函数值而不计算导数。
- deriv(D, 1) 返回梯度向量；不计算 Hessian 矩阵。
- deriv(D, 2) 返回 Hessian 矩阵；也会计算梯度向量。

在调用 deriv() 之前，你必须已定义求值器函数 evaluator()，并且必须已设置 deriv() 计算导数的参数值：

```
D = deriv_init()
deriv_init_evaluator(D, &evaluator())
deriv_init_params(D, ...)
```

以上假设你的求值器函数是类型 d。如果你的求值器函数类型是 v（即，它返回一列值而不是标量值），你还需要编写

```
deriv_init_evaluatortype(D, "v")
```

并且你可能还编写了其他 deriv_init_*() 函数。

deriv() 完成后，你可以使用 deriv_result_*() 函数。你也可以继续使用 deriv_init_*() 函数来访问初始设置，并且如果需要，可以使用它们更改设置并重新计算导数（即再次调用 deriv()）。

### ._deriv()

```
real scalar _deriv(D, todo)
```

._deriv(D) 执行与 deriv(D) 相同的操作，不同之处在于，而不是返回请求的导数，它返回一个实标量；并且，而不是在出现数值问题时中止，它返回非零值。如果一切正常，deriv() 返回 0。返回的值称为错误代码。

deriv() 返回请求的结果。之所以可以这样工作，是因为数值导数计算必须已经成功。否则，deriv() 就会中止执行。

._deriv() 返回一个错误代码。如果它是 0，则数值导数计算成功，你可以使用 deriv_result_gradient() 获取梯度向量。如果事情没有进展顺利，你可以使用错误代码来诊断出了什么问题并采取适当措施。

因此，._deriv(D) 是 deriv(D) 的替代方案。两个函数做同样的事情。区别在于在出现数值困难时会发生什么。

deriv() 和 ._deriv() 可以绕过大多数数值困难。例如，你编写的求值器函数可以返回 v 等于 missing，如果它无法在 p + d 处计算 f()。如果在计算导数时发生这种情况，deriv() 和 ._deriv() 将搜索更好的 d 来求导数，deriv()。但是，不能容忍这种情况发生在 p（你使用 deriv_init_params() 设置的参数值）处，因为在你想要计算导数的点上函数值必须存在。





deriv() 用于计算数值导数：deriv() 会发出错误消息并中止，这意味着执行被停止。这样做也有好处。调用程序无需为这种情况包含复杂的代码，认为停止就足够了，因为人类需要处理问题。

_deriv() 则不会停止执行。与中止不同，_deriv() 会向调用者返回一个非零值，指示出了什么问题。唯一的例外是，即使求值器函数在 p 处返回 v == missing，_deriv() 也会向调用者返回零值，允许程序员处理这种特殊情况，而无需关闭 deriv_init_verbose()。

实现高级系统的程序员会希望使用 _deriv() 而不是 deriv()。其他所有人都应该使用 deriv()。

使用 _deriv() 的程序员也会对以下函数感兴趣：deriv_init_verbose()、deriv_result_errorcode()、deriv_result_errortext() 和 deriv_result_returncode()。

_deriv() 返回的错误代码列于下文，标题为 deriv_result_errorcode()、deriv_result_errortext() 和 deriv_result_returncode()。

### deriv_result_value()

```
real scalar deriv_result_value(D)
```

deriv_result_value(D) 返回在 p 处求值的 f() 的值。

### deriv_result_values() 和 _deriv_result_values()

```
real matrix deriv_result_values(D)
void _deriv_result_values(D, v)
```

deriv_result_values(D) 返回求值器返回的向量值。对于类型 v 的求值器，这是求和等于在 p 处求值的 f() 值的列向量。对于类型 t 的求值器，这是求值器返回的行向量。

_deriv_result_values(D, v) 使用 swap()（参见 [M-5] swap()）将 v 与 D 中存储的向量值互换。这会销毁 D 中存储的向量值。

这些函数只应与类型 v 的求值器一起调用。

### deriv_result_gradient() 和 _deriv_result_gradient()

```
real rowvector deriv_result_gradient(D)
void _deriv_result_gradient(D, g)
```

deriv_result_gradient(D) 返回在 p 处求值的梯度向量。

_deriv_result_gradient(D, g) 使用 swap()（参见 [M-5] swap()）将 g 与 D 中存储的梯度向量互换。这会销毁 D 中存储的梯度向量。

### deriv_result_scores() 和 _deriv_result_scores()

```
real matrix deriv_result_scores(D)
void _deriv_result_scores(D, S)
```

deriv_result_scores(D) 返回在 p 处求值的得分矩阵。得分矩阵可以按列求和以生成梯度向量。

_deriv_result_scores(D, S) 使用 swap()（参见 [M-5] swap()）将 S 与 D 中存储的得分矩阵互换。这会销毁 D 中存储的得分矩阵。

这些函数只应与类型 v 的求值器一起调用。

### deriv_result_Jacobian() 和 _deriv_result_Jacobian()

```
real matrix deriv_result_Jacobian(D)
void _deriv_result_Jacobian(D, J)
```

deriv_result_Jacobian(D) 返回在 p 处求值的雅可比矩阵。

_deriv_result_Jacobian(D, J) 使用 swap()（参见 [M-5] swap()）将 J 与 D 中存储的雅可比矩阵互换。这会销毁 D 中存储的雅可比矩阵。

这些函数只应与类型 t 的求值器一起调用。

### deriv_result_Hessian() 和 _deriv_result_Hessian()

```
real matrix deriv_result_Hessian(D)
void _deriv_result_Hessian(D, H)
```

deriv_result_Hessian(D) 返回在 p 处求值的黑森矩阵。

_deriv_result_Hessian(D, H) 使用 swap()（参见 [M-5] swap()）将 H 与 D 中存储的黑森矩阵互换。这会销毁 D 中存储的黑森矩阵。

这些函数不应与类型 t 的求值器一起调用。

### deriv_result_h()、deriv_result_scale() 和 deriv_result_delta()

```
real rowvector deriv_result_h(D)
real rowvector deriv_result_scale(D)
real rowvector deriv_result_delta(D)
```

deriv_result_h(D) 返回用于计算数值导数的 h 值向量。

deriv_result_scale(D) 返回用于计算数值导数的 scale 值向量。

deriv_result_delta(D) 返回用于计算数值导数的 delta 值向量。

### deriv_result_errorcode()、deriv_result_errortext() 和 deriv_result_returncode()

```
real scalar deriv_result_errorcode(D)
string scalar deriv_result_errortext(D)
real scalar deriv_result_returncode(D)
```

这些函数用于 `_deriv()` 之后。

deriv_result_errorcode(D) 返回与 `_deriv()` 相同的错误代码。如果没有错误，该值将为零。错误代码列于下方的表格中。

deriv_result_errortext(D) 返回包含与错误代码对应的错误消息的字符串。如果错误代码为零，字符串将为 ""。

deriv_result_returncode(D) 返回与错误代码对应的 Stata 返回代码。映射关系列于下方的表格中。

在高级代码中，这些函数可能会这样使用：

```
(void) _deriv(D, todo)
...
if (ec = deriv_result_errorcode(D)) {
    errcode(ec)
    error("...")
    error("...")
    error("...")
    exit(deriv_result_returncode(D))
}
/*NOTREACHED*/
}
```

错误代码及其对应的 Stata 返回代码如下：

| 错误代码 | 返回代码 | 错误文本 |
|---|---|---|
| 1 | 198 | 无效的 todo 参数 |
| 2 | 111 | 需要求值器函数 |
| 3 | 459 | 需要参数值 |
| 4 | 459 | 参数值不可行 |
| 5 | 459 | 无法计算数值导数——遇到包含缺失值的不连续区域 |
| 6 | 459 | 无法计算数值导数——遇到平坦或不连续区域 |
| 16 | 111 | 未找到 function() |
| 17 | 459 | 类型 t 求值器不允许进行黑森矩阵计算 |

注意：错误 4 仅在对参数值求值 f() 时可能发生。此错误仅在 deriv() 中出现。

### deriv_query()

```
void deriv_query(D)
```

deriv_query(D) 显示当前 deriv_init.*() 值和部分 deriv_result.*() 值的报告。deriv_query(D) 可在 deriv() 之前或之后使用，在交互式使用 deriv() 或调试调用 deriv() 或 _deriv() 的程序时很有用。

### 维度兼容性

除以下情况外，所有函数的输入均为 1 × 1，输出为 1 × 1 或 void：

```
deriv_init_params(D, params):
    D:          transmorphic
    params:     1 x np
    result:     void

deriv_init_params(D):
    D:          transmorphic
    result:     1 x np

deriv_init_argument(D, k, X):
    D:          transmorphic
    k:          1 x 1
    X:          anything
    result:     void

deriv_init_weights(D, params):
    D:          transmorphic
    params:     N x 1
    result:     void

deriv_init_h(D, h):
    D:          transmorphic
    h:          1 x np
    result:     void

deriv_init_h(D):
    D:          transmorphic
    result:     1 x np

deriv_init_scale(D, scale):
    D:          transmorphic
    scale:      1 x np (type d and v evaluator)
                mv x np (type t evaluator)
    result:     void

deriv_init_bounds(D, minmax):
    D:          transmorphic
    minmax:     1 x 2
    result:     void

deriv_init_bounds(D):
    D:          transmorphic
    result:     1 x 2

deriv(D, 0):
    D:          transmorphic
    result:     1 x 1
                1 x nv (type t evaluator)

deriv(D, 1):
    D:          transmorphic
    result:     1 x np
                nv x np (type t evaluator)

deriv(D, 2):
    D:          transmorphic
    result:     np x np

deriv_result_values(D):
    D:          transmorphic
    result:     N x 1
                1 x nv (type t evaluator)
                1 x 1 (type v evaluator)

_deriv_result_values(D, v):
    D:          transmorphic
    v:          N x 1
                1 x nv (type t evaluator)
                N x 1 (type v evaluator)
    result:     void

deriv_result_gradient(D):
    D:          transmorphic
    result:     1 x np

_deriv_result_gradient(D, g):
    D:          transmorphic
    g:          1 x np
    result:     void

deriv_result_scores(D):
    D:          transmorphic
    result:     N x np

_deriv_result_scores(D, S):
    D:          transmorphic
    S:          N x np
    result:     void

deriv_result_Jacobian(D):
    D:          transmorphic
    result:     nv x np

_deriv_result_Jacobian(D, J):
    D:          transmorphic
    J:          nv x np
    result:     void

deriv_result_Hessian(D):
    D:          transmorphic
    result:     np x np

_deriv_result_Hessian(D, H):
    D:          transmorphic
    H:          np x np
    result:     void

deriv_result_h(D):
    D:          transmorphic
    result:     1 x np

deriv_result_scale(D):
    D:          transmorphic
    result:     1 x np (type d and v evaluator)
                mv x np (type t evaluator)

deriv_result_delta(D):
    D:          transmorphic
    result:     1 x np (type d and v evaluator)
                mv x np (type t evaluator)
```

### 诊断

使用不当会导致所有函数中止并报错。

如果 deriv() 遇到数值困难，它会中止并报错。_deriv() 则不会；相反，它会返回一个非零错误代码。

### 方法和公式

有关 deriv() 用于计算数值导数的方法和公式的概述，请参见 Gould, Pitblado, 和 Poi (2010) 的第 1.3.4 节和第 1.3.5 节。

卡尔·古斯塔夫·雅各比（Carl Gustav Jacob Jacobi，1804–1851）出生于普鲁士波茨坦（现德国）。他在中学时就是神童，阅读过欧拉的《无穷小分析引论》（Introductio in analysin infinitorum）等高级数学著作。即使在柏林大学，雅各比也是利用拉格朗日及其他著名数学家的著作自学。他的职业生涯包括在柏林和柯尼斯堡的大学职位。雅各比在分析学（尤其是椭圆函数和微分方程）、代数、几何、力学和天文学方面做出了重大发现。在扩展由柯西先前定义和提出的行列式理论时，雅各比发明了雅可比矩阵的函数行列式。于是，雅可比诞生了。它在他的回忆录《论函数行列式》（“De determinantibus functionalibus”）中有所描述，该回忆录出版于 1841 年。雅各比也是一位鼓舞人心的教师，率先使用研讨会。在他生命的最后几年，雅各比饱受疾病折磨；他在柏林感染流感随后又患天花后去世。





### 参考文献

Gould, W. W., J. S. Pitblado, and B. P. Poi. 2010. Maximum Likelihood Estimation with Stata. 第4版. College Station, TX: Stata Press.

James, J. 2002. Remarkable Mathematicians: From Euler to von Neumann. Cambridge: Cambridge University Press.

### 另请参见

- [M-5] mathematical --- 重要的数学函数

## [M-5] designmatrix() — 设计矩阵

### 语法

```
real matrix designmatrix(real colvector v)
```

### 描述

designmatrix(v) 返回一个 rows(v) × colmax(v) 矩阵，在指定列中为 1，其他地方为 0。

### 注释

designmatrix((1\2\3)) 等于 I(3)，即 3 × 3 单位矩阵。

### 符合性

```
designmatrix(v):
      v:   r × 1
result: r × colmax(v) (0 × 0 if r = 0)
```

### 诊断

如果 v 的任何元素小于 1，designmatrix(v) 将因错误而中止。

### 另请参见

- [M-4] standard — 用于创建标准矩阵的函数

## [M-5] det() — 矩阵行列式

### 语法

```
numeric scalar det(numeric matrix A)
numeric scalar dettriangular(numeric matrix A)
```

### 描述

det(A) 返回 A 的行列式。

dettriangular(A) 返回 A 的行列式，即使 A 不是三角矩阵，也将其视为三角矩阵。

### 注释

行列式的计算是通过求得 A 的 LU 分解，然后计算 U 的行列式：

```
det(A) = det(PLU)
= det(P) × det(L) × det(U)
= ±1 × 1 × det(U)
= ± det(U)
```

由于 U 是（上）三角矩阵，det(U) 仅为其对角线元素的乘积。参见 [M-5] lud()。

### 符合性

det(A), dettriangular(A):
A: n × n
result: 1 × 1

### 诊断

如果 A 是 0 × 0，det(A) 和 dettriangular(A) 返回 1。

如果 A 不是方阵，det(A) 将因错误而中止，如果 A 包含缺失值，则返回缺失值。

如果 A 不是方阵，dettriangular(A) 将因错误而中止，如果 A 对角线上的任何元素缺失，则返回缺失值。

如果行列式超过 8.99e+307，det(A) 和 dettriangular(A) 都将返回缺失值。

### 另请参见

- [M-5] lud() — LU 分解
- [M-4] matrix — 矩阵函数

## [M-5] _diag() — 替换矩阵的对角线

### 语法

```
void _diag(numeric matrix Z, numeric vector v)
```

### 描述

._diag(Z, v) 用 v 替换矩阵 Z 的对角线。Z 不必是方阵。

- 如果 v 是向量，则该向量替换主对角线。
- 如果 v 是 1 × 1，则主对角线的每个元素都替换为 v。
- 如果 v 是空向量（1 × 0 或 0 × 1），则 Z 保持不变。

### 符合性

._diag(Z, v):
输入:
Z: n x m, n <= m
v: 1 x 1, 1 x n, or n x 1
或
Z: n x m, n > m
v: 1 x 1, 1 x m, or m x 1
输出:
Z: n x m

### 诊断

如果 Z 或 v 是视图，._diag(Z, v) 将因错误而中止。

### 另请参见

- [M-5] diag() — 创建对角矩阵
- [M-4] manipulation — 矩阵操作

## [M-5] diag() — 创建对角矩阵

### 语法

numeric matrix diag(numeric matrix Z)

numeric matrix diag(numeric vector z)

### 描述

diag() 创建对角矩阵。

diag(Z)，其中 Z 为矩阵，提取 Z 的主对角线以创建新矩阵。Z 必须是方阵。

diag(z)，其中 z 为向量，创建一个新矩阵，将 z 的元素放在其对角线上。

### 注释

不要将 diag() 与其功能逆函数 diagonal() 混淆；参见 [M-5] diagonal()。diag() 从向量（或矩阵）创建矩阵；diagonal() 将矩阵的对角线提取为向量。

应避免使用 diag()，因为它浪费内存。冒号运算符允许您直接使用向量：

| 所需计算 | 等价 |
| :--- | :--- |
| diag(v) * X. | v :* X |
| v 是列向量 | |
| v 是行向量 | v' :* X |
| v 是矩阵 | diagonal(v) :* X |
| X * diag(v) | X :* v' |
| v 是列向量 | X :* v |
| v 是行向量 | X :* diagonal(v)' |

在上表中，假设 v 为实数。如果 v 可能是复数，则出现的转置运算符必须更改为 transposesonly() 调用，因为我们不需要共轭。例如，v' :* X 将变为 transposesonly(v) :* X。

### 符合性

diag(Z):
Z: m × n
result: min(m,n) × min(m,n)
diag(z):
z: 1 × n or n × 1
result: n × n

### 诊断

无。

### 另请参见

- [M-5] _diag() — 替换矩阵的对角线
- [M-5] diagonal() — 将对角线提取为列向量
- [M-5] isdiagonal() — 矩阵是否为对角矩阵
- [M-4] manipulation — 矩阵操作

## [M-5] diag0cnt() — 计算对角线上的零

### 语法

```
real scalar diag0cnt(real matrix X)
```

### 描述

diag0cnt(X) 返回 X 中等于 0 的主对角线元素的数量。

### 注释

diag0cnt() 通常在 invsym() 之后使用（参见 [M-5] invsym()），以计算因共线性而被删除的列数。

### 符合性

diag0cnt(X):
X: r x c
result: 1 x 1

### 诊断

如果 X 为空，diag0cnt(X) 返回 0。

### 另请参见

- [M-5] invsym() — 对称实矩阵求逆
- [M-4] utility — 矩阵实用函数

## [M-5] diagonal() — 将对角线提取为列向量

### 语法

numeric colvector diagonal(numeric matrix A)

### 描述

diagonal(A) 提取 A 的对角线，并将其作为列向量返回。

### 注释

diagonal() 可用于非方阵。

不要将 diagonal() 与其功能逆函数 diag() 混淆；参见 [M-5] diag()。diagonal() 将矩阵的对角线提取为向量；diag() 从向量创建对角矩阵。

### 符合性

diagonal(A):
A: r × c
result: min(r,c) × 1

### 诊断

无。

### 另请参见

- [M-5] diag() — 创建对角矩阵
- [M-5] isdiagonal() — 矩阵是否为对角矩阵
- [M-5] blockdiag() — 分块对角矩阵
- [M-4] manipulation — 矩阵操作

## [M-5] dir() — 文件列表

### 语法

```
string colvector dir(dirname, filetype, pattern)

string colvector dir(dirname, filetype, pattern, prefix)
```

- dirname: 包含目录名的字符串标量
- filetype: 包含 "files"、"dirs" 或 "other" 的字符串标量
- pattern: 包含匹配模式的字符串标量
- prefix: 包含 0 或 1 的实数标量

### 描述

dir(dirname, filetype, pattern) 返回一个列向量，包含 dir 中与 pattern 匹配的文件名。

dir(dirname, filetype, pattern, prefix) 执行相同操作，但允许您指定是想要简单的文件列表（prefix = 0）还是带有 dirname 前缀的文件名列表（prefix ≠ 0）。dir(dirname, filetype, pattern) 等同于 dir(dirname, filetype, pattern, 0)。

pattern 由 [M-5] strmatch() 解释。

### 注释

- dir(".", "dirs", "**")
  返回当前目录中所有目录的列表。

- dir(".", "files", "**")
  返回当前目录中所有常规文件的列表。

- dir(".", "files", "*.sthlp")
  返回当前目录中找到的所有 *.sthlp 文件的列表。

### 符合性

dir(dirname, filetype, pattern, prefix):
- dirname: 1 × 1
- filetype: 1 × 1
- pattern: 1 × 1
- prefix: 1 × 1（可选）
- result: k × 1，k 为与 pattern 匹配的文件数

### 诊断

如果满足以下条件，dir(dirname, filetype, pattern, prefix) 返回 J(0,1,"")：

- 未找到与 pattern 匹配的文件。
- 目录 dirname 不存在，或
- filetype 指定错误（不等于 "files"、"dirs" 或 "others"）。

dirname 可以带或不带末尾的目录分隔符指定。

dirname == "" 的解释与 dirname == "." 相同，将搜索当前目录。

### 另请参见

- [M-5] io — I/O 函数

## [M-5] direxists() — 目录是否存在

### 语法

real scalar direxists(string scalar dirname)

### 描述

如果 dirname 包含指向目录的有效路径，direxists(dirname) 返回 1，否则返回 0。

### 符合性

direxists(dirname):
dirname: 1 × 1
result: 1 × 1

### 诊断

无。

### 另请参见

- [M-4] io — I/O 函数

## [M-5] direxternal() — 获取现有外部全局变量列表

### 语法

string colvector direxternal(string scalar pattern)

### 描述

direxternal(pattern) 返回一个列向量，包含与 pattern 匹配的现有外部全局变量的名称。如果没有这样的全局变量，direxternal() 返回 J(0,1, "")。

pattern 由 [M-5] strmatch() 解释。

### 注释

全局变量的定义请参见 [M-5] findexternal()。

可以通过 direxternal("*") 获取所有全局变量的列表。

### 符合性

direxternal(pattern):
pattern: 1 x 1
result: n x 1

### 诊断

当没有与 pattern 匹配的全局变量时，direxternal(pattern) 返回 J(0,1,"")。

### 另请参见

- [M-5] findexternal() — 查找、创建和删除外部全局变量
- [M-4] programming — 编程函数





## [M-5] display() — 显示解释 SMCL 的文本

### Syntax
```
void display(string colvector s)
void display(string colvector s, real scalar asis)
```

### Description
display(s) 显示 s 中包含的字符串或字符串。

display(s, asis) 作用相同，但允许你控制 SMCL 代码的处理方式。display(s, 0) 等效于 display(s)；任何 SMCL 代码都会被遵循。

当 asis ≠ 0 时，display(s, asis) 将按原样显示 s 的内容。例如，当 asis ≠ 0 时，“{it}”只是字符 {、i、t 和 } 的字符串，这些字符会被显示；{it} 不会被赋予进入斜体模式的 SMCL 解释。

### Remarks
当 s 为标量时，编写 display(s) 与编写 s 的区别在于：

- 1. display(s) 不会缩进 s；单独写 s 会使 s 缩进两个空格。
- 2. display(s) 会遵循 s 中包含的任何 SMCL 代码；单独写 s 等效于 display(s, 1)。例如：s = "this is an {it:example}" : display(s) this is an example : s this is an {it:example}
- 3. 当 s 为向量时，display(s) 仅显示各行，而单独写 s 会添加带行号和列号的行：

```
: s = ("this is line 1" \\ "this is line 2")
: display(s)
this is line 1
this is line 2
:
| 1 |
|-----+-----|
1 | this is line 1 |
2 | this is line 2 |
|-----+-----|
```

`display()` 的另一种替代方案是 `printf()`：参见 [M-5] `printf()`。当 `s` 为标量时，`display()` 和 `printf()` 作用相同：

```
: display("this is an {it:example}")
this is an example
: printf("%s", "this is an {it:example}")
this is an example
```

不过，`printf()` 不允许 `s` 为非标量；它具有其他功能。

### Conformability
| | |
|---|---|
| display(s, asis): | |
| s: | k × 1 |
| asis: | 1 × 1（可选） |
| result: | 无 |

### Diagnostics
无。

### Also see
- [M-5] displayas() — 设置显示级别
- [M-5] displayflush() — 刷新终端输出缓冲区
- [M-5] printf() — 格式化输出
- [M-4] io — I/O 函数

## [M-5] displayas() — 设置显示级别

### Syntax
```
void displayas(string scalar level)
```

其中 level 可以是

| level | 最小缩写 |
|---|---|
| "result" | "res" |
| "text" | "txt" |
| "error" | "err" |
| "input" | "inp" |

### Description
displayas(level) 设置后续输出是否以及如何显示。

### Remarks
如果从未调用此函数，则输出级别为 result。假设 Mata 的调用方式使得除错误消息外的所有输出都被抑制（例如，在 mata 命令前或在调用你的 Mata 函数的 ado-file 前编写了 quietly）。如果输出被抑制，则 Mata 输出被抑制，包括你的程序创建的任何输出。假设你在程序中到达一个希望输出错误消息的点。你编写了

```
printf("err:you made a mistake\n")
```

尽管你编写了 SMCL 指令 (err:)，错误消息仍然会被抑制。SMCL 决定如何呈现内容，而不决定是否呈现。你需要编写的是

```
displayas("err")
printf("err:you made a mistake\n")
```

实际上，你可以编写

```
displayas("err")
printf("you made a mistake\n")
```

因为除了设置输出级别（告诉 Stata 后续所有输出均为指定级别）外，它还将当前 SMCL 呈现设置为适合该类输出的内容。因此，如果你编写了

```
displayas("err")
printf("res:you made a mistake\n")
```

文本 "you made a mistake" 将以结果的样式显示，尽管有任何 quietly 试图抑制输出。编写上述代码被视为不良风格。

### Conformability
| | |
|---|---|
| displayas(level): | |
| level: | 1 × 1 |
| result: | 无 |

### Diagnostics
如果 level 包含不适当的字符串，displayas(level) 会中止并报错。

### Also see
- [M-5] printf() — 格式化输出
- [M-5] display() — 显示解释 SMCL 的文本
- [M-4] io — I/O 函数

## [M-5] displayflush() — 刷新终端输出缓冲区

### Syntax
```
void displayflush()
```

### Description
为获得更好的性能，Stata 会缓冲终端输出，因此在程序中，执行 display() 或 printf() 命令时输出可能不会立即显示。输出可能被保留在缓冲区中并稍后显示。

displayflush() 强制 Stata 在终端显示所有待处理的输出。displayflush() 很少使用。

### Remarks
有关 displayflush() 用法的示例，请参见 [M-5] printf()。

使用 displayflush() 会减慢执行速度。仅在需要立即在终端显示输出时才使用 displayflush()，例如在提供指示程序正在执行的操作的消息时。

### Diagnostics
无。

### Also see
- [M-5] printf() — 格式化输出
- [M-5] display() — 显示解释 SMCL 的文本
- [M-4] io — I/O 函数

## [M-5] Dmatrix() — 复制矩阵

### Syntax
```
real matrix Dmatrix(real scalar n)
```

### Description
Dmatrix(n) 返回 n^2 × n(n+1)/2 的复制矩阵 D，满足 D*vech(X) = vec(X)，其中 X 是任意 n × n 对称矩阵。

### Remarks
复制矩阵常用于计算对称矩阵函数的导数。Lütkepohl (1996) 第 9.5 节列出了复制矩阵的许多有用属性。

### Conformability
| | |
|---|---|
| Dmatrix(n): | |
| n: | 1 × 1 |
| result: | n^2 × n(n+1)/2 |

### Diagnostics
如果 n 小于 0 或缺失，Dmatrix(n) 会中止并报错。n 被解释为 trunc(n)。

### Reference
Lütkepohl, H. 1996. Handbook of Matrices. New York: Wiley.

### Also see
- [M-5] Kmatrix() — 交换矩阵
- [M-5] Lmatrix() — 消元矩阵
- [M-5] vec() — 堆叠矩阵列
- [M-4] standard — 创建标准矩阵的函数

## [M-5] dsign() — 类 FORTRAN 的 DSIGN() 函数

### Syntax
```
real scalar dsign(real scalar a, real scalar b)
```

### Description
dsign(a, b) 返回带有 b 符号的 a，定义为：如果 b >= 0 则为 |a|，否则为 -|a|。

在翻译 FORTRAN 程序时，此函数很有用。

内联构造

```
(b >= 0 ? abs(a) : -abs(a))
```

更清晰。此外，要仔细区分 dsign() 返回的内容（与上述构造等效）和 signum(b)*abs(a)，后者几乎等效，但在 b 为 0 时返回 0 而不是 abs(a)。（提示：dsign() 不是我们喜欢的函数之一。）

### Conformability
| | |
|---|---|
| dsign(a, b): | |
| a: | 1 × 1 |
| b: | 1 × 1 |
| result: | 1 × 1 |

### Diagnostics
- dsign(., b) 对所有 b 返回 .。
- dsign(a, .) 对所有 a 返回 abs(a)。

### Also see
- [M-5] sign() — 符号和复数二次函数
- [M-4] scalar — 标量数学函数

## [M-5] e() — 单位向量

### Syntax
real rowvector e(real scalar i, real scalar n)

### Description
e(i, n) 返回一个 1 × n 单位向量，即所有元素等于零，除了第 i 个元素设置为一的向量。

### Conformability
| | |
|---|---|
| e(i, n): | |
| i: | 1 × 1 |
| n: | 1 × 1 |
| result: | 1 × n |

### Diagnostics
如果 n < 1 或 i < 1 或 i > n，e(i, n) 会中止并报错。参数 i 和 n 被解释为 trunc(i) 和 trunc(n)。

### Also see
[M-4] standard — 创建标准矩阵的函数

## [M-5] editmissing() — 编辑缺失值的矩阵

### Syntax
numeric matrix  editmissing(numeric matrix A, numeric scalar v)
void       _editmissing(numeric matrix a, numeric scalar v)

### Description
editmissing(A, v) 返回将 A 中任何缺失值更改为 v 后的 A。
_editmissing(A, v) 将 A 中所有缺失值替换为 v。

### Remarks
editmissing() 和 _editmissing() 速度非常快。
如果要将非缺失值更改为其他值（包括缺失值），请参见 [M-5] editvalue()。

### Conformability
| | |
|---|---|
| editmissing(A, v): | |
| A: | r × c |
| v: | 1 × 1 |
| result: | r × c |
| _editmissing(A, v): | |
| 输入： | |
| A: | r × c |
| v: | 1 × 1 |
| 输出： | |
| A: | r × c |

### Diagnostics
editmissing(A, v) 和 _editmissing(A, v) 将所有缺失元素更改为 v，包括不仅 . 而且 .a、.b、...、.z。

### Also see
[M-5] editvalue() — 编辑（更改）矩阵中的值
[M-4] manipulation — 矩阵操作





## [M-5] editint() — 编辑矩阵以修正舍入误差（整数）

### 语法

```
numeric matrix  editint(numeric matrix Z, real scalar amt)
void            _editint(numeric matrix Z, real scalar amt)

numeric matrix  editinttol(numeric matrix Z, real scalar tol)
void            _editinttol(numeric matrix Z, real scalar tol)
```

### 描述

这些编辑函数将矩阵元素设置为接近整数的整数。
editint(Z, amt) 和 _editint(Z, amt) 设置

$Z_{ij} = round(Z_{ij})$ if $|Z_{ij} - round(Z_{ij})| \le |tol|$

对于 Z 为实数，设置

Re(Z_{ij}) = round(Re(Z_{ij})) if |Re(Z_{ij}) - round(Re(Z_{ij}))| \le |tol|
Im(Z_{ij}) = round(Im(Z_{ij})) if |Im(Z_{ij}) - round(Im(Z_{ij}))| \le |tol|

对于 Z 为复数，在两种情况下

tol = abs(amt)*epsilon(sum(abs(Z))/(rows(Z)*cols(Z)))

editint() 保持 Z 不变并返回编辑后的矩阵。_editint() 原地编辑 Z。
editinttol(Z, tol) 和 _editinttol(Z, tol) 做同样的事情，只是 tol 直接指定。

### 备注

这些函数与在 [M-5] edittozero() 中记录的 edittozero() 函数类似，区别在于它们不仅将接近零的值重置为零，而是将接近整数的值重置为整数。

参见 [M-5] edittozero()。虽然推荐使用那里记录的函数，但通常不推荐使用这里记录的函数。尽管零在实际问题中经常出现，因此有理由怀疑小数若非舍入误差就会是零，但整数出现得较少。

如果你有理由相信整数值可能出现，那么请务必使用这些函数。

### 维度一致性

editint(Z, amt):
    输入：
        Z:      r x c
        amt:    1 x 1
    结果：     r x c

_editint(Z, amt):
    输入：
        Z:      r x c
        amt:    1 x 1
    输出：
        Z:      r x c

editinttol(Z, tol):
    输入：
        Z:      r x c
        tol:    1 x 1
    结果：     r x c

_editinttol(Z, tol):
    输入：
        Z:      r x c
        tol:    1 x 1
    输出：
        Z:      r x c

### 诊断

无。

### 另见

- [M-5] edittozero() — 编辑矩阵以修正舍入误差（零）
- [M-4] manipulation — 矩阵操作

## [M-5] edittozero() — 编辑矩阵以修正舍入误差（零）

### 语法

```
numeric matrix  edittozero(numeric matrix Z, real scalar amt)
void            _edittozero(numeric matrix Z, real scalar amt)

numeric matrix  edittozerotol(numeric matrix Z, real scalar tol)
void            _edittozerotol(numeric matrix Z, real scalar tol)
```

### 描述

这些编辑函数将接近零的矩阵元素设置为零。`edittozero(Z, amt)` 和 `_edittozero(Z, amt)` 设置

\( Z_{ij} = 0 \quad \text{if} \quad |Z_{ij}| \le |tol| \)

对于 Z 为实数，设置

\(\text{Re}(Z_{ij}) = 0 \quad \text{if} \quad |\text{Re}(Z_{ij})| \le |tol|\)
\(\text{Im}(Z_{ij}) = 0 \quad \text{if} \quad |\text{Im}(Z_{ij})| \le |tol|\)

对于 Z 为复数，在两种情况下

\( tol = \text{abs}(amt) * \text{epsilon}(\text{sum}(\text{abs}(Z)) / (\text{rows}(Z) * \text{cols}(Z)) )\)

`edittozero()` 保持 Z 不变并返回编辑后的矩阵。`_edittozero()` 原地编辑 Z。`edittozerotol(Z, tol)` 和 `_edittozerotol(Z, tol)` 做同样的事情，只是 `tol` 直接指定。

### 备注

- 备注按以下标题呈现：
- 背景
- 复杂值的处理
- 建议

### 背景

数值舍入误差导致（其中包括）一些本应为零的数变得很小但不为零，因此有时希望将这些小数重置为零。

问题在于识别这些小数。1e-14 是小数吗？10,000 是小数吗？答案是，给定某个矩阵，1e-14 可能不算小，因为矩阵中大多数值都在 1e-14 左右，而小值是 1e-28；给定另一个矩阵，10,000 确实可能是小数，因为大多数元素都在 1e+18 左右。

edittozero() 会尝试确定什么是小数。edittozero() 将这一判断留给你。在 edittozero(Z, tol) 中，你指定 tol，并将满足 |Zij| <= tol 的元素设置为零。

然而，使用 edittozero(Z, amt) 时，你指定 amt，然后根据 Z 中元素的大小和 amt 为你计算 tol，使用公式

tol = amt * epsilon(average value of |Zij|)

epsilon() 指机器精度，epsilon(x) 是以 x 为单位返回机器精度的函数：

epsilon(x) = |x| * epsilon(1)

其中 epsilon(1) 在大多数计算机上约为 2.22e-16；参见 [M-5] epsilon()。

### 复杂值的处理

公式

tol = amt * epsilon(average value of |Zij|)

用于实数和复数值。对于复数，|Zij| 指复数元素的模（长度）。

然而，与在 Z 为实数时应用的重置规则

Zij = 0 if |Zij| <= |tol|

不同，重置规则为

Re(Zij) = 0 if |Re(Zij)| <= |tol|
Im(Zij) = 0 if |Im(Zij)| <= |tol|

第一条规则即使应用于复数也可能看起来更有吸引力，但使用第二条规则的优势在于将接近纯实数或纯虚数的数映射为纯实数或纯虚数结果。

### 建议

- 1. edittozero(Z ,1) 执行最小编辑。小于平均值 2.22e-16 倍的值将被设置为零。
- 2. 编写 edittozero(Z, 1000) 通常是合理的，它将小于平均值 2.22e-13 倍的值设置为零。
- 3. 对于给定的计算，复杂矩阵（具有非零虚部的矩阵）产生的舍入误差量大于实数矩阵（即使存储为复数，虚部也为零的矩阵）产生的量。这是因为，除了所有常见的舍入误差来源外，复数值的乘法涉及加法运算符，这会引入额外的舍入误差。因此，无论实数矩阵的 amt 或 tol 的适当值是多少，对于复数矩阵来说都更大。

### 维度一致性

edittozero(Z, amt):
    Z:  r x c
    amt:  1 x 1
    结果:  r x c

_edittozero(Z, amt):
    输入:
        Z:  r x c
        amt:  1 x 1
    输出:
        Z:  r x c

edittozerotol(Z, tol):
    Z:  r x c
    tol:  1 x 1
    结果:  r x c

_edittozerotol(Z, tol):
    输入:
        Z:  r x c
        tol:  1 x 1
    输出:
        Z:  r x c

### 诊断

edittozero(Z, amt) 和 _edittozero(Z, amt) 保持标量不变，因为它们基于 |Zij| 的平均值来计算可能的舍入误差。

### 另见

- [M-5] editint() — 编辑矩阵以修正舍入误差（整数）
- [M-4] manipulation — 矩阵操作

## [M-5] editvalue() — 编辑（更改）矩阵中的值

### 语法

matrix `editvalue(matrix A, scalar from, scalar to)`

void `_editvalue(matrix A, scalar from, scalar to)`

其中 `A`、`from` 和 `to` 可以是实数、复数或字符串。

### 描述

`editvalue(A, from, to)` 返回 `A`，其中所有等于 `from` 的元素都更改为 `to`。

`_editvalue(A, from, to)` 做同样的事情，但会修改 `A` 本身。

### 备注

`editvalue()` 和 `_editvalue()` 速度很快。

如果你希望将缺失值更改为非缺失值，最好使用 [M-5] `editmissing()`。`editvalue(A, ., 1)` 会将所有 `.` 缺失值更改为 `1`，但保持 `a`、`.b`、...、`.z` 不变。`editmissing(A, 1)` 会将所有缺失值更改为 `1`。

### 维度一致性

`editvalue(A, from, to)`:

| | r x c |
|---|---|
| from: | 1 x 1 |
| to: | 1 x 1 |
| 结果: | r x c |

`_editvalue(A, from, to)`:

输入:

| | r x c |
|---|---|
| A: | r x c |
| from: | 1 x 1 |
| to: | 1 x 1 |

输出:

| | r x c |
|---|---|
| A: | r x c |

### 诊断

`editvalue(A, from, to)` 返回与 `A` 类型相同的矩阵。

如果 `from` 和 `to` 与 `A` 不兼容，`editvalue(A, from, to)` 和 `_editvalue(A, from, to)` 会因错误而中止。也就是说，如果 `A` 是实数，`from` 和 `to` 必须是实数。如果 `A` 是复数，`to` 和 `from` 必须各自为实数或复数。如果 `A` 是字符串，`to` 和 `from` 必须是字符串。

如果 `A` 是视图，`_editvalue(A, from, to)` 会因错误而中止。





## 另请参见

- [M-5] editmissing() — 编辑缺失值的矩阵
- [M-4] manipulation — 矩阵操作

## [M-5] eigensystem() — 特征向量和特征值

### 语法

```
void eigensystem(A, X, L [, rcond [, nobalance]])
void lefteigensystem(A, X, L [, rcond [, nobalance]])
complex rowvector eigenvalues(A [, rcond [, nobalance]])
void symeigensystem(A, X, L)
real rowvector symeigenvalues(A)
void _eigensystem(A, X, L [, rcond [, nobalance]])
void _lefteigensystem(A, X, L [, rcond [, nobalance]])
complex rowvector _eigenvalues(A [, rcond [, nobalance]])
void _symeigensystem(A, X, L)
real rowvector _symeigenvalues(A)
```

其中输入为

- A: 数值矩阵
- rcond: 实标量（是否需要 rcond）
- nobalance: 实标量（是否禁止平衡）

输出为

- X: 特征向量的数值矩阵
- L: 特征值的数值向量
- rcond: 互条件数的实向量

X 的列将包含特征向量，除非使用 _lefteigensystem()，在这种情况下 X 的行包含特征向量。

实现上述例程所使用的以下例程：

```
real scalar _eigen_la(real scalar todo, numeric matrix A, X, L, real scalar rcond, real scalar nobalance)
real scalar _symeigen_la(real scalar todo, numeric matrix A, X, L)
```

### 描述

这些例程计算方阵 A 的特征向量和特征值。

eigensystem(A, X, L, rcond, nobalance) 计算一般实或复方阵 A 的特征向量和特征值。特征向量返回在 X 中，特征值返回在 L 中。其余参数为可选：

- 如果未指定 rcond，则互条件数不会返回在 rcond 中。

  如果指定了 rcond 且包含 0 或缺失值以外的值——建议 rcond=1——rcond 将被放入一个包含特征值条件数倒数的向量中。新 rcond 的每个元素衡量相应特征值计算的准确性；较大的数（接近 1 的数）更好，较小的数（接近 0 的数）表示不准确；请参见下文的特征值条件。

- 如果未指定 nobalance，则执行平衡以获得更准确的结果。

  如果指定了 nobalance 且不为零或缺失值，则不使用平衡。结果计算更快，但可能稍微不那么准确；请参见下文的平衡。

lefteigensystem(A, X, L, rcond, nobalance) 与 eigensystem() 对应。区别在于 lefteigensystem() 求解左特征向量 XA = diag(L)*X，而不是求解右特征向量 AX = X*diag(L)。

eigenvalues(A, rcond, nobalance) 返回方阵 A 的特征值；不计算特征向量。参数 rcond 和 nobalance 为可选。

symeigensystem(A, X, L) 和 symeigenvalues(A) 与 eigensystem() 和 eigenvalues() 对应，区别在于假设 A 为对称（Hermitian）。返回的特征值为实数。（不允许参数 rcond 和 nobalance；rcond 因为对称矩阵本身条件良好；nobalance 因为它是不必要的。）

带下划线的例程与同名不带下划线的例程对应，区别在于 A 在计算过程中会被损坏，因此带下划线的例程使用更少的内存。

._eigen_la() 和 _symeigen_la() 是用于实现上述函数的 [M-1] LAPACK 例程的接口。不建议直接使用它们。

### 注释

注释按以下标题呈现：

- 特征值和特征向量
- 左特征向量
- 对称特征系统
- 归一化和顺序
- 特征值条件
- 平衡
- eigensystem() 和 eigenvalues()
- lefteigensystem()
- symeigensystem() 和 symeigenvalues()

### 特征值和特征向量

若标量 \(\lambda\) 满足存在非零列向量 \(x: n \times 1\)（称为特征向量），使得

```
Ax = \lambda x
(1)
```

则称 \(\lambda\) 为方阵 \(A: n \times n\) 的一个特征值。

(1) 也可写为

```
(A - \lambda I)x = 0
```

其中 \(I\) 为 \(n \times n\) 单位矩阵。这个 \(n\) 个齐次线性方程组的非平凡解存在当且仅当

```
det(A - \lambda I) = 0
(2)
```

这个关于 \(\lambda\) 的 \(n\) 次多项式称为 \(A\) 的特征多项式或特征方程，特征值 \(\lambda\) 是其根，也称为特征根。

实际上，存在 \(n\) 个满足 (1) 的解 \((\lambda_i, v_i)\)——尽管有些可能重复——我们可以将完整的解集紧凑地写为

```
AX = X * diag(L)
(3)
```

其中

```
X = (x_1, x_2, ...)   (X: n x n)
L = (\lambda_1, \lambda_2, ...)   (L: 1 x n)
```

```
: A = (1, 2 \ 9, 4)
: X = .
: L = .
: = eigensystem(A, X, L)
: X
      1             2
1  ~-.316227766   ~-.554700196
   ~-.948683298    .832050294
: L
      1   2
1   7  -2
```

第一个特征值是 7，对应的特征向量是 (-.316 \ -949)。第二个特征值是 -2，对应的特征向量是 (-.555 \ .832)。

一般来说，即使 \(A\) 是实矩阵，特征值和特征向量也可以是复数。

### 左特征向量

我们上面定义的内容严格来说称为右特征系统问题：

```
Ax = \lambda x
(1)
```

在上述中，x 是列向量。左特征系统问题是寻找满足

$xA = \lambda x$ (1')

的行向量 x。

特征值 \(\lambda\) 在 (1) 和 (1') 中相同，但 x 可以不同。

满足 (1') 的 \(n\) 个解 \((\lambda_i, x_i)\) 可以紧凑地写为

$XA = \text{diag}(L) * X$ (3')

其中

X = [x_1; x_2; ...; x_n] (n x n)  L = [\lambda_1; \lambda_2; ...; \lambda_n] (n x 1)

例如，

```
: A = (1, 2 \\ 9, 4)
: X = .
: L = .
: lefteigensystem(A, X, L)
: X
                 1             2
       +---------------------------+
     1 |  -.832050294   -.554700196  |
     2 |  -.948683298    .316227766  |
       +---------------------------+
: L
                 1
       +---------+
     1 |        7  |
     2 |       -2  |
       +---------+
```

第一个特征值是 7，对应的特征向量是 (-.832, -.555)。第二个特征值是 -2，对应的特征向量是 (-.949, .316)。

特征值与前一个示例相同；特征向量不同。

### 对称特征系统

下面我们使用对称矩阵一词来涵盖 Hermitian 矩阵，即使我们不强调这一事实。

对称矩阵的特征系统在概念上与一般特征系统无不同，但对称性引入了一些简化：

- 与对称矩阵相关的特征值是实数，而与一般矩阵相关的特征值可以是实数或复数。
- 与对称矩阵相关的特征向量——可以是实数或复数——是正交的。
- 对称矩阵的左特征向量和右特征向量互为转置。
- 对称矩阵的特征向量和特征值更容易、更准确地计算。

对于第 3 项，让我们从右特征系统问题开始：

```
AX = X * diag(L)
```

对两边取转置得到

```
X'A = diag(L) * X'
```

因为如果 A 是对称（Hermitian），则 A = A'。

symeigensystem(A, X, L) 计算右特征向量。要获得左特征向量，只需转置 X 即可。

### 归一化和顺序

如果 x 是

```
Ax = λx
```

的解，那么 cx（其中 c: 1 x 1，c ≠ 0）也是解。

上述例程返回的特征向量被缩放为长度（范数）为 1。

特征值被组合并返回在一个向量（L）中，特征向量返回在一个矩阵（X）中。特征值按绝对值从大到小排序（或者，如果特征值是复数，则按长度排序）。特征向量按与特征值对应的顺序排列。

### 特征值条件

可选参数 rcond 可以指定为 0 或缺失值以外的值——建议 rcond = 1——然后 rcond 将被填入一个包含特征值条件数倒数的向量中。rcond 的每个元素衡量相应特征值计算的准确性：较大的数（接近 1 的数）更好，较小的数（接近 0 的数）表示不准确。

互条件数计算为 abs(y*x)，其中 y: 1 x n 是左特征向量，x: n x 1 是相应的右特征向量。由于 y 和 x 的范数均为 1，abs(y*x) = abs(cos(theta))，其中 theta 是向量之间的夹角。因此 0 <= abs(y*x) <= 1。对于对称矩阵，y*x 将等于 1。可以证明 abs(y*x) 是单个特征值条件数的倒数，因此特征值对扰动的敏感性是矩阵在此尺度上偏离对称程度的函数。

要求计算 rcond 会大大增加计算量。





## 平衡

默认情况下，对一般矩阵执行平衡。可选参数 `nobalance` 允许您禁止平衡。

平衡与行-列平衡相关；参见 [M-5] `equilrc()`。但是，这里会找到一个对角矩阵 \( D \)，使得 \( DAD^{-1} \) 更加平衡；提取 \( DAD^{-1} \) 的特征向量和特征值，然后通过 \( D \) 调整特征向量和特征值，使其反映原始 \( A \) 矩阵的特征向量和特征值。

当 \( A \) 是对称矩阵时，这些操作没有收益，因此对称例程没有 `nobalance` 参数。

## eigensystem() 和 eigenvalues()

- 1. 对于一般矩阵 \( A \)，使用 \( L = \text{eigenvalues}(A) \) 和 \(\text{eigensystem}(A, X, L)\)。
- 2. 当您不需要特征向量时，使用 \( L = \text{eigenvalues}(A) \)；这将节省时间和内存。
- 3. 由 \( L = \text{eigenvalues}(A) \) 和 \(\text{eigensystem}(A, X, L)\) 返回的特征值的存储类型为 complex，即使特征值是实数（即，即使 \(\text{Im}(L)==0\)）。如果已知特征值是实数，您可以通过随后编写代码来节省计算机内存

```
L = Re(L)
```

如果您希望测试特征值是否为实数，请检查 `mreldifre(L)`；参见 [M-5] `reldif()`。
- 4. 由 \(\text{eigensystem}(A, X, L)\) 返回的特征向量的存储类型为 complex，即使特征向量是实数（即，即使 \(\text{Im}(X)==0\)）。如果已知特征向量是实数，您可以通过随后编写代码来节省计算机内存

```
X = Re(X)
```

如果您希望测试特征向量是否为实数，请检查 `mreldifre(X)`；参见 [M-5] `reldif()`。
- 5. 如果您正在交互式使用 \(\text{eigensystem}(A, X, L)\)（在程序外部），则 \( X \) 和 \( L \) 必须预定义。键入

```
: eigensystem(A, X*, L*, .)
```

## lfteigensystem()

刚才关于 \(\text{eigensystem}()\) 的说法同样适用于 \(\text{lfteigensystem}()\)。

如果您只需要特征值，请使用 \( L = \text{eigenvalues}(A) \)。左系统和右系统的特征值相同。

## symeigensystem() 和 symeigenvalues()

- 1. 对于对称或厄尔米特矩阵 A，使用 L = symeigenvalues(A) 和 symeigensystem(A, X, L)。
- 2. 当您不需要特征向量时，使用 L = symeigenvalues(A)；这将节省时间和内存。
- 3. 由 L = symeigenvalues(A) 和 symeigensystem(A, X, L) 返回的特征值的存储类型为 real。对称和厄尔米特矩阵的特征值始终是实数。
- 4. 当 A 的存储类型为 real 时，由 symeigensystem(A, X, L) 返回的特征向量的存储类型为 real；当 A 的存储类型为 complex 时，为 complex。
- 5. 如果您正在交互式使用 symeigensystem(A, X, L)（在程序外部），则 X 和 L 必须预定义。键入：symeigensystem(A, X=., L=.)

## 符合性

eigensystem(A, X, L, rcond, nobalance):

| 输入 | | |
|---|---|---|
| A | n x n | |
| rcond | 1 x 1 | (可选，指定为 1 以获取 rcond) |
| nobalance | 1 x 1 | (可选，指定为 1 以防止平衡) |
| 输出 | | |
| X | n x n | (列包含特征向量) |
| L | 1 x n | |
| rcond | 1 x n | (可选) |
| 结果 | void | |

left eigensystem(A, X, L, rcond, nobalance):

| 输入 | | |
|---|---|---|
| A | n x n | |
| rcond | 1 x 1 | (可选，指定为 1 以获取 rcond) |
| nobalance | 1 x 1 | (可选，指定为 1 以防止平衡) |
| 输出 | | |
| X | n x n | (行包含特征向量) |
| L | 1 x n | |
| rcond | n x 1 | (可选) |
| 结果 | void | |

eigenvalues(A, rcond, nobalance):

| 输入 | | |
|---|---|---|
| A | n x n | |
| rcond | 1 x 1 | (可选，指定为 1 以获取 rcond) |
| nobalance | 1 x 1 | (可选，指定为 1 以防止平衡) |
| 输出 | | |
| rcond | 1 x n | (可选) |
| 结果 | 1 x n | (包含特征值) |

### symeigensystem(A, X, L):

输入:
A: n x n

输出:
X: n x n (列包含特征向量)
L: 1 x n
结果: void

### symeigenvalues(A):

输入:
A: n x n

输出:
结果: 1 x n (包含特征值)

### _eigensystem(A, X, L, rcond, nobalance):

输入:
A: n x n
rcond: 1 x 1 (可选，指定为 1 以获取 rcond)
nobalance: 1 x 1 (可选，指定为 1 以防止平衡)

输出:
A: 0 x 0
X: n x n (列包含特征向量)
L: 1 x n
rcond: 1 x n (可选)
结果: void

### _left eigensystem(A, X, L, rcond, nobalance):

输入:
A: n x n
rcond: 1 x 1 (可选，指定为 1 以获取 rcond)
nobalance: 1 x 1 (可选，指定为 1 以防止平衡)

输出:
A: 0 x 0
X: n x n (行包含特征向量)
L: n x 1
rcond: 1 x 1 (可选)
结果: void

### _eigenvalues(A, rcond, nobalance):

输入:
A: n x n
rcond: 1 x 1 (可选，指定为 1 以获取 rcond)
nobalance: 1 x 1 (可选，指定为 1 以防止平衡)

输出:
A: 0 x 0
rcond: 1 x n (可选)
结果: 1 x n (包含特征值)

### _symeigensystem(A, X, L):

输入:
A: n x n

输出:
A: 0 x 0
X: n x n (列包含特征向量)
L: 1 x n
结果: void

### _symeigenvalues(A):

输入:
A: n x n

输出:
A: 0 x 0
结果: 1 x n (包含特征值)

### _eigen_la(todo, A, X, L, rcond, nobalance):

输入:
todo: 1 x 1
A: n x n
rcond: 1 x 1
nobalance: 1 x 1

输出:
A: 0 x 0
X: n x n
L: 1 x n or n x 1
rcond: 1 x n or n x 1 (可选)
结果: 1 x 1 (返回代码)

### _symeigen_la(todo, A, X, L):

输入:
todo: 1 x 1
A: n x n

输出:
A: 0 x 0
X: n x n
L: 1 x n
结果: 1 x 1 (返回代码)

## 诊断

如果 A 包含缺失值，所有函数都将返回缺失值结果。
symeigensystem()、symeigenvalues()、_symeigensystem() 和 _symeigenvalues() 使用 A 的下三角而不检查对称性。当 A 为复数时，仅使用对角线的实部。

## 参考文献

Gould, W. W. 2011a. 直观理解矩阵，第 1 部分。Stata 博客：未分类。
http://blog.stata.com/2011/03/03/understanding-matrices-intuitively-part-1/

— 2011b. 直观理解矩阵，第 2 部分：特征值和特征向量。Stata 博客：未分类。http://blog.stata.com/2011/03/09/understanding-matrices-intuitively-part-2/

## 另请参见

- [M-5] matiexpsym() — 对称矩阵的指数和对数
- [M-5] matpowersym() — 对称矩阵的幂
- [M-4] matrix — 矩阵函数

## [M-5] eigensystemselect() — 计算选定的特征向量和特征值

### 语法

```
void eigensystemselectr(A, range, X, L)
void lefteigensystemselectr(A, range, X, L)
void eigensystemselecti(A, index, X, L)
void lefteigensystemselecti(A, index, X, L)
void eigensystemselectf(A, f, X, L)
void lefteigensystemselectf(A, f, X, L)
symeigensystemselectr(A, range, X, L)
symeigensystemselecti(A, index, X, L)
```

- A: 数值矩阵
- range: 实向量（要选择的特征值范围）
- index: 实向量（要选择的特征值索引）
- f: 指针标量（指向用于选择特征值的函数）

- X: 特征向量的数值矩阵
- L: 特征值的数值向量

以下例程用于实现上述例程：

```
void _eigenselectr_la(numeric matrix A, XL, XR, L,
string scalar side, real vector index)
void _eigenselectr_la(numeric matrix A, XL, XR, L,
string scalar side, real vector range)
void _eigenselectf_la(numeric matrix A, XL, XR, L,
string scalar side, pointer scalar f)
real scalar _eigenselect_la(numeric matrix A, XL, XR, L, select,
string scalar side, real scalar nf0lopin)
real scalar _symeigenselect_la(numeric matrix A, X, L, ifail,
real scalar type, lower, upper, abstol)
```

### 描述

eigensystemselectr(A, range, X, L) 计算方形数值矩阵 A 的选定右特征向量及其对应的特征值。仅计算对应于选定特征值的特征向量。选择位于某个范围内的特征值。选定的特征向量返回在 X 中，其对应的特征值返回在 L 中。





range 是长度为 2 的向量。将选择绝对值位于半开区间 (range[1], range[2]] 中的所有特征值。

lefteigensystemselectr(A, range, X, L) 与 eigensystemselectr() 相镜像，区别在于它计算所选的左特征向量，而不是所选的右特征向量。

eigensystemselect(A, index, X, L) 计算方形数值矩阵 A 的所选右特征向量及其对应的特征值。仅计算与所选特征值对应的特征向量。特征值通过索引进行选择。所选特征向量在 X 中返回，所选特征值在 L 中返回。

index 是长度为 2 的向量。特征值按其绝对值降序排序。将选择秩从 index[1] 到 index[2]（包含两端）的特征向量。

lefteigensystemselecti(A, index, X, L) 与 eigensystemselecti() 相镜像，区别在于它计算所选的左特征向量，而不是所选的右特征向量。

eigensystemselectf(A, f, X, L) 计算方形数值矩阵 A 的所选右特征向量及其对应的特征值。仅计算与所选特征值对应的特征向量。特征值通过下文描述的用户编写函数进行选择。所选特征向量在 X 中返回，所选特征值在 L 中返回。

lefteigensystemselectf(A, f, X, L) 与 eigensystemselectf() 相镜像，区别在于它计算所选的左特征向量，而不是所选的右特征向量。

symeigensystemselecttr(A, range, X, L) 计算对称（Hermitian）矩阵 A 的所选特征向量及其对应的特征值。仅计算与所选特征值对应的特征向量。将选择位于某个范围内的特征值。所选特征向量在 X 中返回，其对应的特征值在 L 中返回。

symeigensystemselecti(A, index, X, L) 计算对称（Hermitian）矩阵 A 的所选特征向量及其对应的特征值。仅计算与所选特征值对应的特征向量。特征值通过索引进行选择。所选特征向量在 X 中返回，所选特征值在 L 中返回。

_eigensystemselect_la()、_eigensystemselecti_la()、_eigensystemselectf_la()、_eigensystemselect_la() 和 _symeigensystemselect_la() 是用于实现上述函数的 [M-1] LAPACK 例程的接口。不建议直接使用它们。

## Remarks

- 简介
- 范围选择
- 索引选择
- 函数选择
- 其他函数

## Introduction

这些例程计算可用特征向量的子集。此计算速度可能比计算所有特征向量快得多。（有关计算所有特征向量的例程以及特征值问题的介绍，请参见 [M-5] eigensystem()。）

有三种方法可用于选择要计算的特征向量：所有方法均基于相应的特征值。首先，我们可以仅选择那些绝对值落在半开区间内的特征值。其次，在按绝对值降序排序特征值后，我们可以仅选择那些具有特定索引的特征值对应的特征向量。第三，我们可以仅选择那些特征值必须满足函数中编码的标准的特征向量。

下面我们分别说明每种方法。为便于比较，我们首先计算矩阵的所有特征向量：

```
: A
   1   2   3   4
1  .31   .69   .13   .56
2  .31   .5    .72   .42
3  .68   .37   .71   .8
4  .09   .16   .83   .9
```

我们使用 eigensystem() 执行计算：

```
: eigensystem(A, X=, lr=.)
```

特征值的绝对值为：

```
: abs(L)
   1   2   3   4
1  2.10742167 .4658398402 .4005757984 .4005757984
```

对应的特征向量为：

```
: X
   1   2   3   4
1  .385302609 -.394495842 -.292386384 .672770333
2  .477773165 -.597299386 -.292386384 -.1719683351
3  .604617181 -.192938403 -.102481414 + .519705239i
4  .50765469 .670839771 -.09043663 -.381122723i
```

## Range selection

在应用中，绝对值大于 1 的特征值通常对应于发散解，而绝对值小于 1 的特征值通常对应于稳定解。我们通常只想使用来自稳定解的特征向量，可以通过使用 eigensystemselect() 来实现。我们首先指定

```
: range = (-1, .999999999)
```

该范围从 -1 开始以包含 0，并在 .999999999 处结束以排除 1。（range 中的半开区间左开右闭。）

在 eigensystemselectr() 中使用此范围，将请求每个特征向量，前提是其对应特征值的绝对值落在区间 ( -1, .999999999 ] 中。对于本示例，我们有

```
: eigensystemselectr(A, range, X=, L=. )
: X

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | - .41904357 | ... | .8750943561 |
| 2 | - .680466893 | ... | - .4318789751 |
| 3 | - .215927364 | ... | - .0220839581 |
| 4 | - .750771648 | ... | - .215927364 |
```

```
: L

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .46583984 | ... | - .3931776921 |
```

```
: abs(L)

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .4658398402 | ... | .4005757984 |
```

上述输出说明，eigensystemselectr() 未包含绝对值大于 1 的特征值的结果，符合预期。

## Index selection

在许多统计应用中，特征值衡量特征向量因子的重要性。在这些应用中，我们只想计算几个最大的特征向量。这里我们使用 eigensystemselectr() 来计算对应于两个最大特征值的特征向量：

```
: index = (1, 2)
: eigensystemselectr(A, index, X=, L=. )
: L

| | 1 | 2 |
|---|---|---|
| 1 | 2.10742167 | .46583984 |
```

```
: X

| | 1 | 2 |
|---|---|---|
| 1 | .385302069 | - .442004357 |
| 2 | .477731615 | - .688468693 |
| 3 | .604817181 | - .215927364 |
| 4 | .507624539 | - .750771648 |
```

## Criterion selection

在某些应用中，我们只想计算那些对应特征值满足更复杂标准的特征向量。我们可以使用 `eigensystemselectf()` 来解决这些问题。

我们必须将实现我们标准的函数的指针传递给 `eigensystemselectf()`。该函数必须接受一个复数标量参数，以便接收特征值，并且必须返回实数值 0 以表示拒绝，返回非零实数值以表示选择。

在下面的示例中，我们考虑特征值是否为实数这一常见标准。我们只想计算对应于实特征值的特征向量。在决定任何小于 1e-15 的值均视为零后，我们定义函数如下

```
: real scalar onlyreal(complex scalar ev)
> {
>     return (abs(Im(ev))<1e-15 )
> }
```

我们通过键入以下命令仅计算对应于实特征值的特征向量：

```
: eigensystemselectf(A, &onlyreal(), X=, L=.)
```

满足此标准的特征值及其对应的特征向量为

| | 1 | 2 |
|---|---|---|
| 1 | 2.10742167 | .46583984 |

| | 1 | 2 |
|---|---|---|
| 1 | .385302069 | -.442004357 |
| 2 | .477773165 | -.668498693 |
| 3 | .604617181 | -.215927364 |
| 4 | .50765459 | .750771548 |

## Other functions

lefteigensystemselectr() 和 symeigensystemselectr() 使用与 eigensystemselectr() 类似的范围。

lefteigensystemselecti() 和 symeigensystemselecti() 使用与 eigensystemselecti() 类似的索引。

lefteigensystemselectf() 使用与 eigensystemselectf() 类似的函数指针。

## Conformability

```
eigensystemselectr(A, range, X, L):
input:
    A: n x n
    range: 1 x 2 or 2 x 1
output:
    X: n x m
    L: 1 x m
```

```
lefteigensystemselectr(A, range, X, L):
input:
    A: n x n
    range: 1 x 2 or 2 x 1
output:
    X: m x n
    L: 1 x m
```

```
eigensystemselecti(A, index, X, L):
input:
    A: n x n
    index: 1 x 2 or 2 x 1
output:
    X: n x m
    L: 1 x m
```

```
lefteigensystemselecti(A, index, X, L):
input:
    A: n x n
    index: 1 x 2 or 2 x 1
output:
    X: m x n
    L: 1 x m
```

```
eigensystemselectf(A, f, X, L):
input:
    A: n x n
    f: 1 x 1
output:
    X: n x m
    L: 1 x m
```





eigensystemselectf(A, f, X, L):

输入：
    A: n x n
    f: 1 x 1

输出：
    X: m x n
    L: 1 x m

symeigensystemselectr(A, range, X, L):

输入：
    A: n x n
    range: 1 x 2 或 2 x 1

输出：
    X: n x m
    L: 1 x m

symeigensystemselecti(A, index, X, L):

输入：
    A: n x n
    index: 1 x 2 或 2 x 1

输出：
    X: n x m
    L: 1 x m

### 诊断

如果 A 包含缺失值，所有函数都返回缺失值结果。

symeigensystemselectr() 和 symeigensystemselecti() 使用 A 的下三角而不检查对称性。当 A 为复数时，仅使用对角线的实部。

如果第 i 个特征向量未收敛，symeigensystemselectr() 和 symeigensystemselecti() 会将缺失值向量插入返回特征向量矩阵的第 i 列。

### 另请参见

- [M-1] LAPACK — LAPACK 线性代数例程
- [M-5] eigensystem() — 特征向量和特征值
- [M-5] matexpsym() — 对称矩阵的幂运算和对数
- [M-5] matpowersym() — 对称矩阵的幂
- [M-4] matrix — 矩阵函数

## [M-5] eltype() — 对象的元素类型和组织类型

### 语法

```
string scalar eltype(X)
string scalar orgtype(X)
```

### 描述

eltype() 返回参数的当前 eltype。
orgtype() 返回参数的当前 orgtype。
有关 eltype 和 orgtype 的定义，请参见 [M-6] 术语表。

### 注释

如果 X 是矩阵（语法 1），则返回

| eltype(X) | orgtype(X) |
|---|---|
| real | scalar |
| complex | rowvector |
| string | colvector |
| pointer | matrix |
| struct | |
| class | |

返回值反映 X 的当前内容。也就是说，X 可能被声明为 transmorphic 矩阵，但在任何时刻它都包含某些内容，如果该内容为 5，则返回 "real" 和 "scalar"。

对于 orgtype()，如果对象当前为 1 x 1，则返回 "scalar"；如果为 1 x k（k ≠ 1），则返回 "rowvector"；如果为 k x 1（k ≠ 1），则返回 "colvector"；否则返回 "matrix"（即 r x c，r ≠ 1，c ≠ 1）。

X 可以是函数（语法 2）。返回

| eltype(*(&func)()) | orgtype(*(&func)()) |
|---|---|
| transmorphic | matrix |
| numeric | vector |
| real | rowvector |
| complex | colvector |
| string | scalar |
| pointer | void |
| struct | |
| structdef | |
| class | |
| classdef | |

这些类型从函数的声明中获得。

旁注：struct 和 structdef 与结构体有关；请参见 [M-2] struct。structdef 表示该函数不仅返回结构体，还是定义结构体的例程。class 和 classdef 与 Mata 类有关；请参见 [M-2] class。classdef 表示该函数不仅返回类，还是定义类的例程。

### 符合性

```
eltype(X), orgtype(X):
X: r x c
result: 1 x 1
```

### 诊断

无。

### 另请参见

- [M-5] isreal() — 矩阵的存储类型
- [M-5] isview() — 矩阵是否为视图
- [M-4] utility — 矩阵实用函数

## [M-5] epsilon() — 单位舍入误差（机器精度）

### 语法

```
real scalar epsilon(real scalar x)
```

### 描述

epsilon(x) 返回大小为 abs(x) 的量中的单位舍入误差。

在当前实现 Stata 和 Mata 的所有计算机上——这些计算机遵循 IEEE 标准——epsilon(1) 为 1.0e-16，即约 2.22045e-16。这是实数与 1 可以不同的最小量。

epsilon(x) 为 abs(x)*epsilon(1)。这是实数与 x 可以不同的最小量的近似值。在 2 的整数幂处，该近似值是精确的。

### 符合性

```
epsilon(x):
x: 1 x 1
result: 1 x 1
```

### 诊断

如果 x 缺失，epsilon(x) 返回 .。

### 另请参见

- [M-5] mindouble() — 最小和最大非缺失值
- [M-5] editzero() — 编辑矩阵以消除舍入误差（零）
- [M-4] utility — 矩阵实用函数

## [M-5] _equilrc() — 行和列平衡

### 语法

```
void _equilrc(numeric matrix A, r, c)
void _equilr(numeric matrix A, r)
void _equilc(numeric matrix A, c)
real scalar _perhapsequilrc(numeric matrix A, r, c)
real scalar _perhapsequilr(numeric matrix A, r)
real scalar _perhapsequilc(numeric matrix A, c)
real colvector rowscalefactors(numeric matrix A)
real rowvector colscalefactors(numeric matrix A)
```

r 和 c 的类型无关紧要，因为它们会被覆盖。

### 描述

_equilrc(A, r, c) 对矩阵 A 执行行和列平衡（缩放），将平衡后的矩阵返回在 A 中，行缩放因子返回在 r 中，列缩放因子返回在 c 中。

_equilr(A, r) 对矩阵 A 执行行平衡，将行平衡后的矩阵返回在 A 中，行缩放因子返回在 r 中。

_equilc(A, c) 对矩阵 A 执行列平衡，将列平衡后的矩阵返回在 A 中，列缩放因子返回在 c 中。

_perhapsequilrc(A, r, c) 对矩阵 A 执行行和/或列平衡——视需要而定，且该决定由 _perhapsequilc() 作出——将平衡后的矩阵返回在 A 中。行缩放因子在 r 中，列缩放因子在 c 中，并返回 0（未执行平衡）、1（执行了行平衡）、2（执行了列平衡）或 3（执行了行和列平衡）。

_perhapsequilr(A, r) 对矩阵 A 执行行平衡——视需要而定，且该决定由 _perhapsequilr() 作出——将平衡后的矩阵返回在 A 中。行缩放因子在 r 中，并返回 0（未执行平衡）或 1（执行了行平衡）。

_perhapsequilc(A, c) 对矩阵 A 执行列平衡——视需要而定，且该决定由 _perhapsequilc() 作出——将平衡后的矩阵返回在 A 中。列缩放因子在 c 中，并返回 0（未执行平衡）或 1（执行了列平衡）。

rowscalefactors(A) 返回 A 的行缩放因子。

colscalefactors(A) 返回 A 的列缩放因子。

### 注释

注释按以下标题呈现：

- 简介
- 是否需要平衡？
- -equil() 函数族
- _perhapsequil() 函数族
- rowscalefactors() 和 colscalefactors()

#### 简介

平衡（也称为缩放）将具有行和列缩放不良的矩阵，例如

| | 1 | 2 |
|---|---|---|
| 1 | 1.00000e+10 | 5.00000e+10 |
| 2 | 2.00000e-10 | 8.00000e-10 |

转换为相关矩阵，例如

| | 1 | 2 |
|---|---|---|
| 1 | .2 | 1 |
| 2 | .25 | 1 |

这将提高例如线性方程组求解的精度。上面的改进矩阵已进行行平衡。我们所做的就是找出原始矩阵每行的最大值，然后将该行除以其最大值。如果我们取结果并对列重复该过程——将每列除以该列的最大值——我们将得到

| | 1 | 2 |
|---|---|---|
| 1 | .8 | 1 |
| 2 | .1 | 1 |

这是原始矩阵的行和列平衡形式。

从矩阵记法来看，平衡可以看作是与对角矩阵相乘。A 的行平衡形式为 RA，其中 R 的对角线上包含行最大值的倒数。A 的列平衡形式为 AC，其中 C 的对角线上包含列最大值的倒数。A 的行和列平衡形式为 RAC，其中 R 的对角线上包含 A 的行最大值的倒数，C 的对角线上包含 RA 的列最大值的倒数。

假设我们希望求解

```
Ax = b
```

的解 x。

我们可以通过求解平衡系统

```
(RAC)y = Rb
```

中的 y 来计算解，然后设置

```
x = Cy
```

因此，执行平衡的例程需要以某种方式向您返回 R 和 C。这里的例程通过返回 r 和 c（即最大值的倒数，以向量形式）来实现这一点。您可以通过编码从它们获得 R 和 C

```
R = diag(r)
C = diag(c)
```

但这通常不是必需的，而且浪费内存。在代码中，您需要乘以 R 和 C，可以使用 * 运算符与 r 和 c 来完成：

```
RA <-> r:*A
AC <-> A:*c
RAC <-> r:*A:*c
```

#### 是否需要平衡？

平衡不是万能药。平衡可以减少某些矩阵的条件数，从而提高线性方程组求解的精度，但平衡不保证减少条件数，并且存在反例，其中平衡实际上会降低解的精度。话虽如此，您要费很大周折才能找到这样的例子。

平衡并非计算成本特别高，但也不便宜，尤其是考虑到使用平衡矩阵的额外计算成本。在统计场景中，平衡可能帮助不大，因为矩阵已经近乎平衡。数据分析师知道变量应大致在同一尺度上，并且假设观测值是从底层分布中抽取的。平衡的计算成本可能最好花在其他地方。例如，考虑从 X'X 和 X'y 获得回归估计。平衡 X'X 和 X'y，甚至平衡原始 X 矩阵带来的收益，远不及在形成 X'X 和 X'y 之前去除均值所带来的收益。

在上一节的示例中，我们向您展示了一个无疑从平衡中受益的矩阵。即便如此，行平衡之后，列平衡也是不必要的。通常情况下，仅行平衡或仅列平衡就足够了，在这些情况下，虽然额外的平衡不会造成数值危害，但会浪费计算机周期。而且，正如我们已经论证的，有些矩阵根本不需要平衡。

因此，希望使用平衡并获得最佳速度的程序员会检查矩阵，并在此基础上执行（1）不平衡，（2）行平衡，（3）列平衡，或（4）两者皆执行。然后他们在后续代码中编写四个分支来高效处理每种情况。

在确定是否需要平衡方面，可以从 min(r)/max(r) 和 min(c)/max(c) 获得行和列条件的度量，其中 r 和 c 是缩放因子（行和列最大值的倒数）。如果这些度量接近 1（LAPACK 使用 > .1），则可以跳过平衡。

还有矩阵整体尺度的问题。理论上，整体尺度不应重要，但许多软件包使用绝对而非相对容差设置容差，因此整体尺度确实重要。在 Mata 的大多数其他函数中，使用相对尺度，但已做出规定，允许您以相对或绝对方式指定容差。无论如何，LAPACK 使用以下规则：如果矩阵太小（其最大值小于 epsilon(100)，约为 2.22045e-14）或太大（大于 1/epsilon(100)，约为 4.504e+13），则需要平衡。





## 总结。

- 1. 在统计应用中，我们认为平衡消耗了过多的计算机时间，并为其提供的额外精度增加了过多的代码复杂性。这是一个判断问题，如果平衡在计算上是免费的，我们可能会建议使用平衡。

- 2. 如果你打算使用平衡，在所有情况下（包括不需要平衡的情况）简单地对矩阵进行平衡在数值上没有任何问题。这样做的优点是，你可以获得平衡带来的精度，同时仍然保持代码相当简单。

- 3. 如果你希望最小化执行时间，那么你希望尽可能少地进行平衡，并编写代码以高效处理每种情况：(1) 不进行平衡，(2) 行平衡，(3) 列平衡，以及 (4) 行和列平衡。LAPACK 使用的默认值，并已纳入 Mata 的 `_perhapsequil*()` 例程中的是

  - a. 如果 min(r)/max(r) < .1，或 min(abs(A)) < epsilon(100)，或 min(abs(A)) > 1/epsilon(100)，则执行行平衡。

  - b. 执行行平衡后，如果 min(c)/max(c) < .1，则执行列平衡，其中 c 是在 r*A（即行平衡后的 A）上计算的，如果执行了行平衡的话。

## _equil*() 函数族

_equil*() 函数族按以下方式执行平衡：

_equilrc(A, r, c) 执行行平衡，随后执行列平衡；它在 r 和 c 中返回行和列缩放因子，并将 A 修改为完全平衡的矩阵 r*A*c。

_equilr(A, r) 仅执行行平衡；它在 r 中返回行缩放因子，并将 A 修改为行平衡矩阵 r*A。

_equilc(A, c) 仅执行列平衡；它在 c 中返回行缩放因子，并将 A 修改为行平衡矩阵 A*c。

以下是使用完全平衡形式求解 Ax = b 的代码，此过程会损坏 A：

```
_equilrc(A, r, c)
x = c:*lusolve(A, r:*b)
```

## _perhapsequil*() 函数族

_perhapsequil*() 函数族与 _equil*() 类似，只不过这些函数应用上述规则来判断是否需要平衡。

以下是求解 Ax = b 的代码，此过程可能会损坏 A：

```
result = _perhapsequilr(A, r, c)
if (result==0) x = lusolve(A, b)
else if (result==1) x = lusolve(A, r:*b)
else if (result==2) x = c:*lusolve(A, b)
else if (result==3) x = c:*lusolve(A, r:*b)
```

事实上，当不执行平衡时，_perhapsequil*() 函数族返回一个全为 1 的向量，因此你可以编写

```
(void) _perhapsequilrc(A, r, c)
x = c:*lusolve(A, r:*b)
```

但这效率较低。

## rowscalefactors() 和 colscalefactors()

rowscalefactors(A) 和 colscalefactors(A) 返回用于执行行和列平衡的缩放因子（行和列最大值的倒数）。上述其他函数使用这些函数，并为那些希望编写自己的平衡例程的人提供这些函数。

## 符合性

| 函数 | 输入 | 输出 |
|---|---|---|
| _equilrc(A, r, c) | A: m × n | A: m × n (已修改), r: m × 1, c: 1 × n |
| _equilr(A, r) | A: m × n | A: m × n (已修改), r: m × 1 |
| _equilc(A, c) | A: m × n | A: m × n (已修改), c: 1 × n |
| _perhapsequilrc(A, r, c) | A: m × n | A: m × n (已修改), r: m × 1 (若 result = 0 则未修改), c: 1 × n, result: 1 × 1 |
| _perhapsequilr(A, r) | A: m × n | A: m × n (已修改), r: m × 1 (若 result = 0 则未修改), result: 1 × 1 |
| _perhapsequilc(A, c) | A: m × n | A: m × n (若 result = 0 则未修改), c: 1 × n, result: 1 × 1 |
| rowscalefactors(A) | A: m × n | result: m × 1 |
| colscalefactors(A) | A: m × n | result: 1 × n |

## 诊断

所有函数使用和返回的缩放因子均由 rowscalefactors() 和 colscalefactors(A) 计算。这些函数定义为 1:/rowmaxabs(A) 和 1:/colmaxabs(A)，并将缺失值更改为 1。因此，包含缺失值或全为零的行或列被定义为缩放因子为 1。

平衡函数不会平衡包含缺失值或全为零的行或列。

如果 A 是视图，_equil*() 函数会将 A 转换为数组。Stata 数据集不会更改。

如果 A 是视图且返回值非零，_perhapsequil*() 函数会将 A 转换为数组。Stata 数据集不会更改。

## 另请参见

[M-4] matrix — 矩阵函数

## 标题

## [M-5] error( ) — 发出错误消息

### 语法

```
real scalar    error(real scalar rc)
void           _error(real scalar errnum)
void           _error(string scalar errtxt)
void           _error(real scalar errnum, string scalar errtxt)
```

### 描述

error(rc) 显示与返回代码 rc 关联的标准 Stata 错误消息并返回 rc；有关返回代码列表，请参见 [P] error。error() 不会中止执行；标准用法是 exit(error(rc))。

_error() 中止执行并生成回溯日志。

_error(errnum) 生成带有标准 Mata 错误消息 errnum 的回溯日志；有关标准 Mata 错误代码列表，请参见 [M-2] errors。

_error(errtxt) 生成带有错误编号 3498 和自定义文本 errtxt 的回溯日志。

_error(errnum, errtxt) 生成带有错误编号 errnum 和自定义文本 errtxt 的回溯日志。

如果指定了 errtxt，则应包含纯文本；SMCL 代码不会被解释。

### 注释

注释按以下标题呈现：
_error() 的使用
error() 的使用

### _error() 的使用

_error() 中止执行并生成回溯日志：

```
: myfunction(A,B)
   mysub():
      3200  conformability error
   myfunction():
      -  function returned error
<istmt>:     -  function returned error
r(3200);
```

上述输出是因为函数 mysub() 包含以下行而生成的

```
_error(3200)
```

并且 3200 是与标准消息“conformability error”关联的错误编号；请参见 [M-2] errors。可能的代码如下

```
if (rows(A)==rows(B) | cols(A)==cols(B)) {
    _error(3200)
}
```

另一种错误可能会生成

```
: myfunction(A,B)
  mysub():  3498  zeros on diagonal not allowed
          -  function returned error
  myfunction(): <istmt>:  -  function returned error
r(3498);
```

并且这可能由以下代码生成

```
if (diagCnt(A)==0) {
    _error("zeros on diagonal not allowed")
}
```

如果我们想要生成相同的文本，但将错误编号更改为 3300，我们可以编写

```
if (diagCnt(A)==0) {
    _error(3300, "zeros on diagonal not allowed")
}
```

编写 _error() 并非总是必要。在我们的符合性错误示例中，假设更多的代码如下

```
...
if (rows(A)==rows(B) | cols(A)==cols(B)) {
    _error(3200)
}
C = A + B
...
```

如果我们将代码简化为

```
...
C = A + B
...
```

符合性错误仍然会被检测到，因为 + 要求 p-符合性：

```
: myfunction(A,B)
          +:  3200  conformability error
  mysub():  -  conformability error
  myfunction():  -  function returned error
          <istmt>:  -  function returned error
r(3200);
```

然而，有时你必须自己检测错误。例如，

```
...
if (rows(A)!=rows(B) | cols(A)!=cols(B) | rows(A)!=2*cols(A)) {
    _error(3200)
}
C = A + B
...
```

我们假设有充分理由要求 A 的行数是列数的两倍。然而，+ 不会要求这一点，也许我们将进行的其他计算也不会要求这一点。或者，也许随后会被检测到，但以一种会给调用者带来令人困惑的错误消息的方式。

### error() 的使用

error(r) 不会导致程序终止。标准用法是

```
exit(error(r))
```

例如

```
exit(error(503))
```

无论如何，error() 不会生成回溯日志：

```
: myfunction(A,B)
conformability error
r(503);
```

error() 旨在用作 ado 文件子例程的函数：

```
program example
    version 12
    ...
    mata: nfunction("mat1", "mat2")
    ...
end

version 12
mata:
void nfunction(string scalar matname1, string scalar matname2)
{
    ...
    A = st_matrix(matname1)
    B = st_matrix(matname2)
    if (rows(A)!=rows(B) | cols(A)!=cols(B) | rows(A)!=2*cols(A)) {
        exit(error(503))
    }
    C = A + B
    ...
}
end
```

这样，当 example 命令使用不当时，用户将看到

```
. example
...
conformability error
r(503);
```



与省略测试和 exit(error(503)) 时会产生的跟踪日志不同：

```
. example ...
+ 3200 conformability error
myfunction(): - function returned error
<istmt>: - function returned error
r(3200);
```

### Conformability

- error(rc):
- rc: 1 x 1
- result: 1 x 1
- _error(errnum):
- errnum: 1 x 1
- result: void
- _error(errtxt):
- errtxt: 1 x 1
- result: void
- _error(errnum, errtxt):
- errnum: 1 x 1
- errtxt: 1 x 1
- result: void

### Diagnostics

error(rc) 不会中止执行；如果你希望如此，请使用 exit(error(rc))；参见 [M-5] exit()。

error(rc) 返回的代码可能与 rc 不同，如果 rc 不是标准代码或有更好的代码与其关联。

当 rc = 0 时，error(rc) 不产生任何输出并返回 0。

_error(errnum)、_error(errtxt) 和 _error(errnum, errtxt) 总是会以错误中止。如果你指定的 errno 小于 1 或大于 2,147,483,647，或者指定的 errtxt 超过 100 个字符，_error 会因为调用错误而以错误中止。如果你指定的 errno 不是标准代码，错误消息的文本将显示 "Stata returned error"。

### Also see

- [M-5] 错误 — 错误代码
- [M-5] exit() — 终止执行
- [M-4] 编程 — 编程函数

## [M-5] errprintf() — 格式化输出并显示为错误消息

### Syntax

```
void errprintf(string scalar fmt, f1, f2, ..., fN)
```

### Description

errprintf() 是用于显示错误消息的便捷工具。

errprintf(...) 与 printf(...) 等效，只不过它在执行 printf() 之前会执行 displayas("error")；参见 [M-5] printf() 和 [M-5] displayas()。

### Remarks

你已经编写了一个程序。在代码的某个位置，你有一个变量 fn，它应包含现有文件的名称：

```
if (fileexists(fn)) {
    // you wish to display the error message
    // file _____ not found
    exit(601)
}
```

一种解决方案是

```
if (fileexists(fn)) {
    displayas("error")
    printf("file %s not found\n", fn)
    exit(601)
}
```

等效的是

```
if (fileexists(fn)) {
    errprintf("file %s not found\n", fn)
    exit(601)
}
```

重要的是，在使用 printf() 之前要么执行 displayas("error")，要么使用 errprintf()，以确保你的错误消息会被显示（不会被 quietly 抑制）并且以红色显示；参见 [M-5] displayas()。

### Conformability

| 参数 | 大小 |
|---|---|
| fmt | 1 x 1 |
| r1 | 1 x 1 |
| r2 | 1 x 1 |
| ... | ... |
| rN | 1 x 1 |
| result | void |

### Diagnostics

如果 %fmt 指定错误，或者数值型 %fmt 对应字符串结果，或字符串 %fmt 对应数值结果，或者 fmt 中的 %fmt 数量与指定的结果数量不符（太少或太多），errprintf() 将以错误中止。

### Also see

- [M-5] printf() — 格式化输出
- [M-5] displayas() — 设置显示级别
- [M-4] io — I/O 函数

## [M-5] exit() — 终止执行

### Syntax

```
exit(real scalar rc)
exit()
```

### Description

exit(rc) 终止执行并将总体返回代码设置为 rc。
未指定参数的 exit() 等效于 exit(0)。

### Remarks

不要混淆 exit() 和 return。return 停止当前函数的执行并返回给调用者，随后执行继续。exit() 终止执行。例如，考虑

```
function first()
{
    "begin execution"
    second()
    "this message will never be seen"
}

function second()
{
    "hello from second()"
    exit(0)
}
```

运行此代码的结果将是

```
: first
begin execution
hello from second()
```

如果我们在 second() 中将 exit(0) 改为 exit(198)，结果将是

```
: first
begin execution
hello from second()
r(198);
```

不会显示错误消息。如果你想显示错误消息并退出，应该编写 exit(error(198))；参见 [M-5] error()。

### Conformability

| 参数 | 大小 |
|---|---|
| rc | 1 x 1（可选） |

### Diagnostics

exit(rc) 和 exit() 不会返回。

### Also see

- [M-5] error() — 发出错误消息
- [M-4] 编程 — 编程函数

## [M-5] exp() — 幂运算和对数

### Syntax

```
numeric matrix exp(numeric matrix Z)
numeric matrix ln(numeric matrix Z)
numeric matrix log(numeric matrix Z)
numeric matrix log10(numeric matrix Z)
```

### Description

exp(Z) 返回 Z 的逐元素幂运算。如果 Z 为实数，exp() 返回实数；如果 Z 为复数，exp() 返回复数。
ln(Z) 和 log(Z) 返回 Z 的逐元素自然对数。这两个函数是同义词。如果 Z 为实数，ln() 和 log() 返回实数；如果 Z 为复数，返回复数。
ln(x)，其中 x 为实数，返回 x 的自然对数；如果 x ≤ 0，则返回缺失值 (.)。
ln(z)，其中 z 为复数，返回 z 的复数自然对数。ln(ln()) 被选定为在区间 [-π, π] 内。
log10(Z) 返回 Z 的逐元素以 10 为底的对数。如果 Z 为实数，log10() 返回实数；如果 Z 为复数，返回复数。log10(Z) 在数学和运算上定义为 ln(Z)/ln(10)。

### Conformability

| | |
|---|---|
| Z: | r x c |
| result: | r x c |

### Diagnostics

当 Re(Z) > 709 时，exp(Z) 返回缺失值。
当 Z 为实数且 Z ≤ 0 时，ln(Z)、log(Z) 和 log10(Z) 返回缺失值。此外，当结果将为复数时，这些函数对实数参数返回缺失值 (.)。例如，ln(-1) = .，而 ln(-1+0i) = 3.14159265i。

### Also see

- [M-4] 标量 — 标量数学函数

## [M-5] factorial() — 阶乘和伽马函数

### Syntax

- real matrix  factorial(real matrix R)
- real matrix  lnfactorial(real matrix R)
- numeric matrix  lngamma(numeric matrix Z)
- numeric matrix  gamma(numeric matrix Z)
- real matrix  digamma(real matrix R)
- real matrix  trigamma(real matrix R)

### Description

factorial(R) 返回 R 的逐元素阶乘。
lnfactorial(R) 返回 ln(factorial(R)) 的逐元素结果，计算方式不同。可以对 R 的非常大的值进行求值。
lngamma(Z)，当 Z 为实数时，返回 ln(abs(gamma(Z))) 的逐元素实数结果，但计算方式不同。当 Z 为复数时，lngamma(Z) 返回 ln(gamma(Z)) 的逐元素结果，计算方式不同。因此，lngamma(-2.5) = -0.56244，而 lngamma(-2.5+0i) = -0.56244 + 3.1416i。在这两种情况下，都可以对 Z 的非常大的值进行求值。
gamma(Z) 对复数参数返回 exp(lngamma(Z))，对实数参数返回 Re(exp(lngamma(C(Z))))。因此，gamma() 可以正确计算例如 gamma(-2.5)，即使对于实数参数也是如此。
digamma(R) 对 R > 0 返回 lngamma() 的导数，有时称为 psi 函数。digamma() 需要实数参数。
trigamma(R) 对 R > 0 返回 lngamma() 的二阶导数。trigamma() 需要实数参数。

### Conformability

所有函数都返回与输入相同维度的矩阵，包含逐元素计算的结果。

### Diagnostics

factorial() 对非整数参数、负参数和大于 167 的参数返回缺失值。
lnfactorial() 对非整数参数、负参数和大于 1e+305 的参数返回缺失值。
lngamma() 对 0、负整数参数、小于等于 -2,147,483,648 的负参数以及大于 1e+305 的参数返回缺失值。
gamma() 对大于 171 的实数参数和负整数参数返回缺失值。
digamma() 对 0、负整数参数和小于 -10,000,000 的参数返回缺失值。
trigamma() 对 0、负整数参数和小于 -10,000,000 的参数返回缺失值。

### Also see

- [M-4] 标量 — 标量数学函数
- [M-4] 统计 — 统计函数

## [M-5] favorspeed() — 是否优先考虑速度还是空间

### Syntax

```
real scalar  favorspeed()
```

### Description

如果用户已通过 mata 设置 matafavor speed，favorspeed() 返回 1；如果用户已设置 matafavor space 或根本未设置 matafavor，则返回 0；参见 [M-3] mata set。

### Remarks

在编程中，有时可以在编写运行更快但占用更多内存的代码，或以执行速度为代价节省内存的代码之间进行选择。favorspeed() 告诉你用户的偏好：

```
if (favorspeed()) {
    /* code structured for speed over memory */
}
else {
    /* code structured for memory over speed */
}
```

### Conformability

favorspeed():
    结果：  1 × 1

### Diagnostics

无。

### Also see

- [M-3] mata set — 设置和显示 Mata 系统参数
- [M-4] 编程 — 编程函数





## 标题

## [M-5] ferrortext() — 文件错误代码的文本和返回代码

## 语法

```
string scalar ferrortext(real scalar ec)
real scalar freturncode(real scalar ec)
```

## 描述

ferrortext(ec) 返回由例如 _fopen()、_fwrite()、_fstatus() 或任何其他返回错误代码的文件处理函数返回的文件错误代码关联的文本。参见 [M-5] fopen()。

freturncode(ec) 返回与文件错误代码关联的 Stata 返回代码。

## 注释

大多数文件处理函数在出错时会中止并报错。例如，您尝试读取不存在的文件，或尝试写入只读文件，而您用于执行此操作的文件函数（通常在 [M-5] fopen() 中有记载）会中止并报错。中止并报错不仅意味着您调用的文件函数在出错时停止，还意味着调用该函数的函数也会中止。用户会看到一份记录出错情况的跟踪日志。

有时您希望自行编写代码来处理此类错误。例如，您正在为 Stata 中使用的命令编写子程序，如果文件不存在，您希望子程序显示一条信息性错误消息并退出，不生成跟踪日志，但返回非零返回代码。或者在另一种应用中，如果文件不存在，那根本不是错误；您的代码将创建该文件。

大多数文件处理函数都有相应的下划线函数，当出错时，该函数不中止，而是返回错误代码。fopen() 打开文件或中止并报错；_fopen() 打开文件或返回错误代码。错误代码足以让您的程序采取适当措施。当调用程序将处理可能出现的任何错误时，会使用下划线函数。

让我们举一个简单避免跟踪日志的示例。如果您编写

```
fh = fopen(filename, "r")
```

且文件不存在，执行将中止，您会看到跟踪日志。如果您编写

```
if ((fh = fopen(filename, "r"))<0) {
    erprintf("%s\n", ferrortext(fh))
    exit(freturncode(fh))
}
```

即使文件不存在，执行仍会停止，但这次是因为您编写了 exit()。您仍会看到一条错误消息，但这次您看到该消息是因为您编写了 erprintf()。不会生成跟踪日志，因为您没有插入生成跟踪日志的代码。如果您想要跟踪日志，本可以编写 _exit()。

文件错误代码及其关联消息如下

| 负代码 | 含义 |
|---|---|
| 0 | 一切正常 |
| -1 | 文件结束 (_此代码通常不是错误_) |
| -601 | 文件未找到 |
| -602 | 文件已存在 |
| -603 | 无法打开文件 |
| -608 | 文件为只读 |
| -610 | 非 Stata 格式文件 |
| -612 | 意外的文件结束 |
| -630 | 此版本的 Stata 不支持 Web 文件 |
| -631 | 未找到主机 |
| -632 | 此上下文中不允许 Web 文件 |
| -633 | 不得写入 Web 文件 |
| -639 | 文件传输错误—校验和不匹配 |
| -660 | 未找到代理主机 |
| -662 | 代理服务器拒绝发送请求 |
| -663 | 与代理的远程连接失败 |
| -665 | 无法将套接字设置为非阻塞 |
| -667 | winsock.dll 版本错误 |
| -668 | 无法找到有效的 winsock.dll 或 astasy0.lib |
| -669 | 无效的 URL |
| -670 | 无效的网络端口号 |
| -671 | 未知的网络协议 |
| -672 | 服务器拒绝发送文件 |
| -673 | 服务器需要授权 |
| -674 | 来自服务器的意外响应 |
| -675 | 服务器报告错误 |
| -676 | 服务器拒绝发送请求 |
| -677 | 远程连接失败—有关故障排除，请参见 r(677) |
| -678 | 无法打开本地网络套接字 |
| -679 | 意外的 Web 错误 |
| -680 | 无法找到有效的 odbc32.dll |
| -681 | 打开的文件过多 |
| -682 | 无法连接到 ODBC 数据源名称 |
| -683 | 无法获取 ODBC 表中的变量 |
| -684 | 无法找到有效的 dlixab32.dll |
| -691 | I/O 错误 |
| -699 | 磁盘空间不足 |

| 代码 | 描述 |
| --- | --- |
| -3601 | 无效的文件句柄 |
| -3602 | 无效的文件名 |
| -3611 | 打开的文件过多 |
| -3621 | 尝试写入只读文件 |
| -3622 | 尝试读取只写文件 |
| -3623 | 尝试定位仅追加文件 |
| -3698 | 文件定位错误 |

文件错误代码通常为负数，但 `ferrortext(ec)` 和 `freturncode(ec)` 都不关心 `ec` 是正数还是负数。

## 符合性

```
ferrortext(ec), freturncode(ec):
    ec: 1 x 1
result: 1 x 1
```

## 诊断

`ferrortext(ec)` 和 `freturncode(ec)` 将 `ec == -1`（文件结束）与 `ec == -612`（意外的文件结束）视为相同。代码 -1 通常不是错误；它仅表示文件结束。假设您在这种情况下不会调用 `ferrortext()` 和 `freturncode()`。如果您确实调用了这里的函数，则假设您的意思是文件结束是意外的。

## 另请参见

- [M-5] fopen() — 文件输入/输出
- [M-4] io — I/O 函数

## 语法

- 复杂向量 fft(数值向量 h)
- 数值向量 invfft(数值向量 H)
- 无返回值 ._fft(复杂向量 h)
- 无返回值 .invfft(复杂向量 H)
- 数值向量 convolve(数值向量 r, 数值向量 s)
- 数值向量 deconvolve(数值向量 r, 数值向量 sm)
- 数值向量 Corr(数值向量 g, 数值向量 h, 实数标量 k)
- 实数向量 ftperiodogram(数值向量 H)
- 数值向量 ftpad(数值向量 h)
- 数值向量 ftwrap(数值向量 r, 实数标量 n)
- 数值向量 ftunwrap(数值向量 H)
- 数值向量 fttime(数值向量 r, 数值向量 s)
- 实数向量 ftfreqs(数值向量 H, 实数标量 delta)

## 描述

H=fft(h) 和 h=invfft(H) 计算傅里叶变换和逆傅里叶变换。h（H）的长度必须是 2 的幂。

.fft(h) 和 .invfft(H) 做同样的事情，但它们就地执行计算，替换 h 和 H 的内容。

convolve(r, s) 返回信号 x 与响应函数 r 的卷积。deconvolve(r, sm) 使用响应函数 r 对模糊信号 sm 进行去卷积，因此是 convolve(.) 的逆运算。

Corr(g, h, k) 返回一个包含 2k + 1 个元素的向量，其中包含 g 和 h 在滞后和超前最大为 k 时的相关系数。

ftperiodogram(H) 返回一个包含 H 的单边周期图的实数向量。

ftpad(h) 返回用 0 填充后的 h，使其长度为 2 的幂。

ftwrap(r, n) 将对称存储的响应函数 r 转换为长度为 n 的环绕格式，其中 n >= rows(r)*cols(r) 且 rows(r)*cols(r) 为奇数。

ftunwrap(H) 解开 fft() 等返回的频率环绕顺序。在绘图或列出结果时，您可能会发现这很有用，但除此之外则不需要。

ffttime(r, s) 将信号 s 重新计时，使其与 convolve(r, s) 处于相同的时间尺度上。这在绘图和列出结果时很有用，但除此之外则不是必需的。

ftfreqs(H, delta) 返回一个包含与 H 元素关联的频率的向量；delta 是采样间隔，通常指定为 1。

## 注释

- 定义、记号和惯例
- 傅里叶变换
- 卷积和去卷积
- 相关
- 实用程序
- 警告

### 定义、记号和惯例

信号 h 是包含实数或复数元素的行向量或列向量。信号的长度定义为向量的元素个数。有时需要将信号填充到给定长度。这是通过形成一个与原始向量相同并在末尾添加零的新向量来完成的。

信号 h 的傅里叶变换通常用 h 的大写字母 H 表示，以频率环绕顺序存储。也就是说，如果 H 中有 n 个元素：

- H[1] 频率 0
- H[2] 频率 1
- H[3] 频率 2
- ...
- H[n/2] 频率 n/2 - 1
- H[n/2 + 1] 频率 n/2（-n/2，混叠）
- H[n/2 + 2] 频率 -(n/2 - 1)
- ...
- H[n - 1] 频率 -2
- H[n] 频率 -1

所有例程都期望并使用此顺序，但请参见下面的 ftunwrap()。

响应函数 r 是包含 m = 2k + 1 个实数或复数元素的行向量或列向量。m 称为响应函数的持续时间。响应函数通常对称存储，尽管响应函数本身不必是对称的。响应向量包含



- r[1] 滞后 -k 时的响应
- r[2] 滞后 -k + 1 时的响应
- ...
- r[k] 滞后 -1 时的响应
- r[k + 1] 同期响应
- r[k + 2] 领先 1 时的响应
- r[k + 3] 领先 2 时的响应
- ...
- r[2k + 1] 领先 k 时的响应

响应函数的长度始终为奇数。响应向量从不填充。

偶尔您可能会发现将响应向量存储为“环绕”顺序（类似于频率环绕顺序）很方便，尽管这里的任何例程都不要求这样。在环绕顺序中：

- wrap[1] 同期响应
- wrap[2] 领先 1 时的响应
- wrap[3] 领先 2 时的响应
- ...
- wrap[k + 1] 领先 k 时的响应
- wrap[k + 2] 滞后 -k 时的响应
- wrap[k + 3] 滞后 -k + 1 时的响应
- ...
- wrap[2k + 1] 滞后 -1 时的响应

以环绕顺序存储的响应向量可以通过在 wrap[k + 1] 和 wrap[k + 2] 之间插入零来内部填充（而不仅仅是填充）到给定长度。

## 傅里叶变换

fft(h) 返回 h 的离散傅里叶变换。h 可以是实数或复数，但其长度必须是 2 的幂，因此通常会编写 fft(ftpad(h))：参见下文的 ftpad()。返回的结果与 h 兼容（p-conformable）。计算由 _fft() 执行。

invfft(H) 返回 H 的离散逆傅里叶变换。H 可以是实数或复数，但其长度必须是 2 的幂。返回的结果与 H 兼容（p-conformable）。计算由 _invfft() 执行。

invfft(H) 可能返回实数或复数。这应被视为一个特性，但如果您希望确保复数解释，请编写 C(invfft(H))。

_fft(h) 是执行原地快速傅里叶变换的内置过程。h 必须是复数，且其长度必须是 2 的幂。

_invfft(H) 是执行原地逆快速傅里叶变换的内置过程。H 必须是复数，且其长度必须是 2 的幂。

## 卷积与去卷积

convolve(r, s) 返回信号 s 与响应函数 r 的卷积。计算通过对元素取 fft()、相乘，并使用 invfft() 将结果变换回来来完成。尽管如此，s 的长度不必是 2 的幂。convolve() 会处理所有必要的填充，包括为防止结果被 s 错误环绕污染而对 s 进行的填充。尽管卷积算子通常被认为是交换的，但 convolve() 不是交换的，因为响应和信号所需的零填充不同。

如果 n 是信号的长度，2k + 1 是响应函数的长度，则返回的结果长度为 n + 2k。前 k 个元素是真实信号开始之前的卷积信号，最后 k 个元素是真实信号结束后的卷积信号。参见下文的 ftruntime()。无论如何，您可能只对元素 convolve()[(k+1)..(n+k)] 感兴趣，即与 s 同期的部分。

如果 s 是行向量，则返回的向量是行向量，否则为列向量。如果 r 和 s 都是实数，则结果保证为实数；否则，结果可能是复数或实数。

不要求响应函数比信号短，尽管通常情况如此。

deconvolve(r, sm) 使用响应函数 r 对模糊信号 sm 进行去卷积，因此是 convolve() 的逆运算。特别是，

```
deconvolve(r, convolve(r,s)) = s  (up to roundoff error)
```

关于 convolve() 的所有说明均同样适用于 deconvolve()。

## 相关性

此处指信号处理意义上的相关性，而非统计学意义上。

Corr(g, h, k) 返回一个包含 2k + 1 个元素的向量，其中包含 g 和 h 在最大为 k 的滞后和领先时的相关性。例如，Corr(g, h, 2) 返回一个五元素向量，第一个元素包含滞后 2 的相关性，第二个元素滞后 1，第三个（中间）元素同期相关性，第四个元素领先 1，第五个元素领先 2。k 必须大于或等于 1。返回的向量是行向量或列向量，取决于 g 是行向量还是列向量，g 和 h 必须具有相同数量的元素，但不需要 p-conformable。

结果通过零填充以避免污染、进行傅里叶变换、相乘 G × conj(H)，并重新排列逆变换结果来获得。尽管如此，g 和 h 的元素数量不必是 2 的幂，因为程序会在内部填充。

## 实用程序

ftpad(h) 返回用 0 填充后的 h，使其长度为 2 的幂。例如，

```
: h = (1,2,3,4,5)
```

```
: ftpad(h)
```

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | 0 | 0 | 0 |

如果 h 是行向量，则返回行向量。如果 h 是列向量，则返回列向量。

ftwrap(r, n) 将对称存储的响应函数 r 转换为长度为 n 的环绕格式，n >= rows(r)*cols(r) 且 rows(r)*cols(r) 为奇数。对称存储的响应函数是奇数长度的向量，例如：

(1, .5, 1, .2, .4)

向量的中间元素表示滞后 0 时的响应函数。中间之前的元素表示滞后，中间之后的元素表示领先。这里 .1 是滞后 2 的响应，.5 是滞后 1 的响应，即同期响应，.2 是领先 1 的响应，.4 是领先 2 的响应。响应函数的环绕格式在首部记录时间 0、1、... 等处的响应，接着是若干个零，然后记录响应函数的最负时间值，以此类推。

例如，

```
: r
```

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | .1 | .5 | 1 | .2 | .4 |

```
: ftwrap(r, 5)
```

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 1 | .2 | .4 | .1 | .5 |

```
: ftwrap(r, 6)
```

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 1 | .2 | .4 | 0 | .1 | .5 |

```
: ftwrap(r, 8)
```

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | .2 | .4 | 0 | 0 | 0 | .1 | .5 |

ftunwrap(H) 解开 fft() 返回的频率环绕顺序。在绘图或列出结果时，您可能会发现这很有用，但除此之外则不需要。频率解开顺序定义为

| unwrap[1] | 频率 -(n/2) + 1 |
|---|---|
| unwrap[2] | 频率 -(n/2) + 2 |
| ... | ... |
| unwrap[n/2 - 1] | 频率 -1 |
| unwrap[n/2] | 频率 0 |
| unwrap[n/2 + 1] | 频率 1 |
| ... | ... |
| unwrap[n - 1] | 频率 n/2 - 1 |
| unwrap[n] | 频率 n/2 |

这里假设 n 为偶数，这通常是正确的。别名（最高）频率被赋予正号。

另请参见下文的 ftperiodogram()。

fttime(r, s) 将信号 s 重新定时，使其与 convolve(r, s) 处于相同的时间尺度上。这在绘图和列出结果时很有用，但除此之外则不需要。fttime() 仅使用 r 的长度，而不使用其内容来执行重新定时。如果响应向量长度为 2k + 1，则返回包含 k 个零、s 和 k 个更多零的向量。因此，fttime(r, s) 的结果与 convolve(r, s) 兼容（p-conformable）。

ftfreq(H, delta) 返回一个与 H 兼容（p-conformable）的向量，包含与 H 元素相关的频率。delta 是采样间隔，通常指定为 1。

ftperiodogram(H) 返回一个长度为 n/2 的实向量，包含 H（长度 n）的单边周期图，计算公式为

|H(f)|^2 + |H(-f)|^2

不包括频率 0。因此 ftperiodogram(H)[1] 对应频率 1，ftperiodogram(H)[2] 对应频率 2，以此类推。

## 警告

如果可能，invfft(H) 会将结果强制转换为实数。如果您希望确保结果存储为复数，请编写 C(invfft(H))。

convolve(r, s) 不等于 convolve(s, r)。

如果可能，convolve(r, s) 会将结果强制转换为实数。如果您希望确保结果存储为复数，请编写 C(convolve(r, s))。

对于 convolve(r, s)，响应函数 r 必须具有奇数长度。

## 兼容性

- fft(H):
  - h: 1 x n 或 n x 1，n 为 2 的幂
  - result: 1 x n 或 n x 1

- invfft(H):
  - H: 1 x n 或 n x 1，n 为 2 的幂
  - result: 1 x n 或 n x 1

- _fft(h):
  - h: 1 x n 或 n x 1，n 为 2 的幂
  - result: void

- _invfft(H):
  - H: 1 x n 或 n x 1，n 为 2 的幂
  - result: void

- convolve(r, s):
  - r: 1 x n 或 n x 1，n > 0，n 为奇数
  - s: 1 x 2k + 1 或 2k + 1 x 1，即 s 为奇数长度
  - result: 1 x 2k + n 或 2k + n x 1





deconvolve(r, sm):
  r: 1 x n 或 n x 1, n > 0, n 为奇数
  sm: 1 x 2k + n 或 2k + n x 1
  result: 1 x 2k + 1 或 2k + 1 x 1

Corr(g, h, k):
  g: 1 x n 或 n x 1, n > 0
  h: 1 x n 或 n x 1
  k: 1 x 1 或 1 x 1, k > 0
  result: 1 x 2k + 1 或 2k + 1 x 1

ftperiodogram(H):
  H: 1 x n 或 n x 1, n 为偶数
  result: n/2 x 1 或 1 x n/2

ftpad(h):
  h: 1 x n 或 n x 1
  result: 1 x N 或 N x 1, N = n 向上取整至 2 的幂

ftwrap(r, n):
  r: 1 x m 或 m x 1, m > 0, m 为奇数
  n: 1 x 1 或 1 x 1, n >= m
  result: 1 x n 或 n x 1

ftunwrap(H):
  H: 1 x n 或 n x 1
  result: 1 x n 或 n x 1

ftrealtime(r, s):
  r: 1 x n 或 n x 1, n > 0, n 为奇数
  s: 1 x 2k + 1 或 2k + 1 x 1, 即 s 的长度为奇数
  result: 1 x 2k + n 或 2k + n x 1

ftfreqs(H, delta):
  H: 1 x n 或 n x 1, n 为偶数
  delta: 1 x 1
  result: 1 x n 或 n x 1

### Diagnostics

如果不符合一致性要求，所有函数都会因错误而中止。当然，这始终成立，但请特别关注上文 Conformability 下列出的要求。

fft(), fft(), invfft(), invfft(), convolve(r, s), deconvolve(r, sm), 和 Corr(g, h, k) 如果任何参数包含缺失值，则返回缺失值。

ftwrap(r, n) 如果 n 包含缺失值，则因错误而中止。

### Also see

[M-4] 数学 — 重要的数学函数

## [M-5] fileexists() -- 文件是否存在

### Syntax

```
real scalar fileexists(string scalar fn)
```

### Description

如果文件 fn 存在且可读，fileexists(fn) 返回 1，否则返回 0。

### Conformability

fileexists(fn):
   fn:      1 x 1
   result:  1 x 1

### Diagnostics

无。

### Also see

[M-4] io — I/O 函数

## [M-5] _fillmissing() — 用缺失值填充矩阵

### Syntax

```
void _fillmissing(transmorphic matrix A)
```

### Description

_fillmissing(transmorphic matrix A) 将 A 的内容更改为缺失值。

### Remarks

缺失值的定义取决于 A 的存储类型：

| 存储类型 | 内容 |
|---|---|
| real | . |
| complex | C(.) |
| string | "" |
| pointer | NULL |

### Conformability

- _fillmissing(A):
  - input: A: r × c
  - output: A: r × c

### Diagnostics

无。

### Also see

[M-4] 操作 — 矩阵操作

## [M-5] findexternal() — 查找、创建和删除外部全局量

### Syntax

```
pointer() scalar  findexternal(string scalar name)
pointer() scalar  crexternal(string scalar name)
void              rmexternal(string scalar name)
string scalar     nameexternal(pointer() scalar p)
```

### Description

findexternal(name) 返回一个指针（参见 [M-2] 指针），指向由 name 指定名称的外部全局矩阵、向量或标量，或者如果 name 的内容以 () 结尾，则指向外部全局函数。如果未找到外部全局量，findexternal() 返回 NULL。

crexternal(name) 使用指定名称创建一个新的 0 × 0 实型外部全局矩阵，并返回指向它的指针；如果该名称的外部全局量已存在，则返回 NULL。

rmexternal(name) 删除指定的外部全局量，如果不存在这样的外部全局量，则不执行任何操作。

nameexternal(p) 返回 *p 的名称。

### Remarks

备注按以下标题组织：

- 全局量的定义
- 全局量的使用

另请参见 [M-2] 声明中的链接到外部全局量。

### 全局量的定义

在交互式使用 Mata 时，您创建的任何变量都被称为外部量、全局量或外部全局量。

```
: myvar = x
```

此类变量可用于随后运行的函数，并且有两种方式可以实现：

```
function example1(...)
{
    external real myvar
    ... myvar ...
}
```

```
function example2(...)
{
    pointer(real) p
    p = findexternal("myvar")
    ... *p ...
}
```

使用第一种方法，您必须在编写源代码时知道全局量的名称，并且在运行程序时，如果全局量不存在，程序将因找不到 myvar 而拒绝运行。使用第二种方法，全局量的名称可以在运行时指定，当全局量不存在时的处理方式由您决定。

在第二个示例中，尽管我们将 p 声明为指向实数的指针，但 myvar 不需要包含实数。在 p = findexternal("myvar") 之后，p 将指向 myvar 包含的任何内容，无论是实数、复数、字符串还是另一个指针。（您可以使用 eltype(*p) 和 orgtype(*p) 诊断 *p 的内容；参见 [M-5] eltype().）

### 全局量的使用

当函数必须记住一次调用到下一次调用的某些内容时，全局量非常有用：

```
function example3(real scalar x)
{
    pointer() scalar p
    if ( (p = findexternal("myprivatevar")) == NULL ) {
        printf("you haven't called me previously")
        p = crexternal("myprivatevar")
    }
    else {
        printf("last time, you said "%g", *p)
    }
    *p = x
}
```

```
: example3(2)
you haven't called me previously
: example3(31)
: last time, you said 2
: example3(9)
: last time, you said 31
```

请注意我们使用的名称 myprivatevar。它实际上并不是私有变量；它是全局变量，如果您描述 Mata 内存的内容，就会看到该变量被列出。由于全局变量暴露程度很高，最好为它们起长长的、不太可能的名称。

一般来说，程序不需要全局变量。例外情况是程序必须记住一次调用到下一次调用的某些内容，尤其是如果该内容必须在一次 Mata 调用到下一次 Mata 调用之间记住时。

当您确实需要全局变量时，您可能需要回忆不止一件事。有两种方法可供选择。一种方法是为每个需要记住的事项创建单独的全局变量。另一种方法是创建一个全局指针向量并将所有内容存储在其中。在以下示例中，我们记住一个标量和一个矩阵：

```
function example4()
{
    pointer(pointer() vector) scalar p
    scalar s
    real matrix X
    pointer() scalar pX

    if ( (p = findexternal("mycollection")) == NULL ) {
        ... calculate scalar s and X from nothing ...
        ... and save them:
        p = crexternal("mycollection")
        *p = (&s, &X)
    }
    else {
        ps = (*p)[1]
        pX = (*p)[2]
        ... calculate using *ps and *pX ...
    }
}
```

在上述示例中，尽管 `findexternal()` 创建了一个 0 x 0 实型全局量，但我们将其转换为一个 1 x 2 指针向量：

```
p = pointer("mycollection")       *p is 0 x 0 real
*p = (&s, &X)                     *p is 1 x 2 vector
```

这与我们对任何非指针对象所能做的一样。

在程序的 else 部分中，我们使用之前的值，但不使用变量 s 和 X，而是使用 ps 和 pX。实际上，我们并不真正需要它们，也可以直接使用 `*(*p)[1]` 和 `*(*p)[2]`，但引入 `*ps` 和 `*pX` 会使代码更易于理解。

实际上，我们可以通过将程序的 else 部分更改为以下内容来使用变量 s 和 X：

```
else {
    s = (*p)[1]
    X = (*p)[2]
    ... calculate using s and X ...
    *p = (&s, &X)    <- remember to put them back
}
```

这样做效率低下，因为 s 和 X 包含全局值的副本。显然，效率低下的程度取决于被复制元素的大小。对于 s，几乎没有效率低下的问题，因为 s 只是一个标量。对于 X，效率低下的程度取决于 X 的维度。复制一个小的 X 矩阵只会引入一点点效率低下。

效率与可读性之间的最佳平衡是通过引入子程序来实现的：

```
function example5()
{
        pointer(pointer() vector) scalar      p
        scalar                                s
        real matrix                           X

        if ( (p = findexternal("mycollection")) == NULL ) {
                example5_sub(1, s, J(0,0,.))
                p = crexternal("mycollection")
                *p = (&s, &X)
        }
        else {
                example5_sub(0, (*p)[1], (*p)[2])
        }
}

function example5_sub(scalar firstcall, scalar x, matrix X)
{
        ...
}
```

在未找到的情况下的最后两行

```
p = crexternal("mycollection")
*p = (&s, &X)
```

也可以编码为

```
*crexternal("mycollection") = (&s, &X)
```

### Conformability

findexternal(name), crexternal(name):
        name:         1 x 1
        result:       1 x 1

rmexternal(name):
        name:         1 x 1
        result:       void

nameexternal(p):
        p:            1 x 1
        result:       1 x 1

### Diagnostics

如果 name 包含无效名称，findexternal(name)、crexternal(name) 和 rmexternal(name) 将因错误而中止。

如果 name 不存在，findexternal(name) 返回 NULL。





crexternal(name) 如果 name 已经存在，则返回 NULL。

namexternal(p) 如果 p = NULL，则返回 ""。此外，namexternal() 不仅可用于指向全局变量的指针，也可用于指向局部变量的指针。例如，你可以编写 namexternal(&myx)，其中 myx 在同一程序或调用程序中声明。namexternal() 通常会返回预期的局部名称，例如 "myx"。但是，在这种情况下，也有可能返回 ""。这是因为，在编译/优化过程中，局部变量的标识可能会丢失。

## 另请参见

- [M-5] valofexternal() --- 获取外部全局变量的值
- [M-4] programming — 编程函数

## [M-5] findfile() — 查找文件

### 语法

```
string scalar  findfile(string scalar fn, string scalar dirlist)

string scalar  findfile(string scalar fn)
```

### 描述

findfile(_fn_, _dirlist_) 沿着分号分隔的目录列表 _dirlist_ 查找文件 _fn_，如果找到 _fn_，则返回完全限定的路径和文件名。如果找不到文件，findfile() 返回 ""。

findfile(_fn_) 等效于 findfile(_fn_, c("adopath"))。带有一个参数的 findfile() 沿着官方 Stata ado-path 查找文件 _fn_。

### 注释

例如。

```
findfile("kappa.ado")
```

可能返回 C:\\Program Files\\Stata12\\ado\\updates\\k\\kappa.ado。

### 符合性

```
findfile(_fn_, _dirlist_):
        fn:   1 × 1
    dirlist:  1 × 1  (optional)
    result:   1 × 1
```

### 诊断

如果找不到文件，findfile(_fn_, _dirlist_) 和 findfile(_fn_) 返回 ""。如果找到文件，则返回的完全限定路径和文件名保证在 findfile() 结束时存在且可读。

### 另请参见

[M-4] io — I/O 函数

## [M-5] floorround() — 四舍五入到 float 精度

### 语法

```
real matrix floorround(real matrix x)
```

### 描述

floorround(x) 将 x 四舍五入到 IEEE 4 字节实数（float）精度。floorround() 是 Stata 的 float() 函数的逐元素等效函数。Mata 函数不能命名为 float()，因为 float 在 Mata 中是保留字。

### 注释

```
: printf("% 21x\n", .1)
+1.999999999999aX-004
: printf("% 21x\n", floorround(.1))
+1.9999a00000000X-004
```

### 符合性

floorround(x):
x:  r x c
result:  r x c

### 诊断

如果 x < -1.fffeX+7e（约为 -1.70141173319e+38）或 x > 1.fffeX+7e（约为 1.70141173319e+38），floorround(x) 返回缺失值 (.)。

与大多数函数不同，如果 x 包含缺失值，floorround() 返回与 x 相同类型的缺失值：如果 x == . 则为 .，如果 x == .a 则为 a，如果 x == .b 则为 b，……，如果 x == .z 则为 z。

### 另请参见

[M-4] utility — 矩阵实用函数

## [M-5] fmtwidth() — %fmt 的宽度

### 语法

real matrix fmtwidth(string matrix f)

### 描述

fmtwidth(f) 返回 f 中包含的 %fmt 的宽度。

### 注释

fmtwidth("%9.2f") 返回 9。
fmtwidth("%20s") 返回 20。
fmtwidth("%tc") 返回 18。
fmtwidth("%tcDay_Mon_DD_hh:mm:ss:%TC_DIT_CCYY") 返回 28。
fmtwidth("not a format") 返回 .（缺失值）。

### 符合性

fmtwidth(f):
    f:  r × c
    result:  r × c

### 诊断

当 f 不包含有效的 Stata 格式时，fmtwidth(f) 返回 .（缺失值）。

### 另请参见

[M-5] strlen() — 字符串长度
[M-4] string — 字符串操作函数

## [M-5] fopen() — 文件 I/O

### 语法

```
real scalar fopen(string scalar fn, mode)
real scalar fopen(string scalar fn, mode, public)
real scalar _fopen(string scalar fn, mode)
real scalar _fopen(string scalar fn, mode, public)
```

其中

mode: 包含 "r"、"w"、"rw" 或 "a" 的字符串标量
public: 可选的实数标量，包含零或非零值

在以下内容中，fh 是 fopen() 或 _fopen() 返回的值：

```
void fclose(fh)
real scalar _fclose(fh)
string scalar fget(fh)
string scalar _fget(fh)
string scalar fgetnl(fh)
string scalar _fgetnl(fh)
string scalar fread(fh, real scalar len)
string scalar _fread(fh, real scalar len)
void fput(fh, string scalar s)
real scalar _fput(fh, string scalar s)
void fwrite(fh, string scalar s)
real scalar _fwrite(fh, string scalar s)
matrix fgetmatrix(fh)
matrix _fgetmatrix(fh)
void fputmatrix(fh, transmorphic matrix X)
real scalar _fputmatrix(fh, transmorphic matrix X)
real scalar fstatus(fh)

real scalar ftell(fh)

real scalar _ftell(fh)

void fseek(fh, real scalar offset, real scalar whence)

real scalar _fseek(fh, real scalar offset, real scalar whence)

(whence 编码为 -1、0 或 1，分别表示从文件开头、从当前位置或从文件末尾；offset 是有符号的：正值表示在 whence 之后，负值表示在 whence 之前)

void ftruncate(fh)

real scalar _ftruncate(fh)
```

### 描述

这些函数用于读取和写入文件。首先，打开文件并获取文件句柄 (`fh`)。文件句柄只不过是一个整数，用于在对其他文件 I/O 函数的调用中引用该文件。完成后，关闭文件。

大多数文件 I/O 函数有两种形式：不带前导下划线和带前导下划线，例如 `fopen()` 和 `_fopen()`，以及 `fwrite()` 和 `_fwrite()`。

在不带前导下划线的函数中，错误会导致执行中止。例如，您尝试打开一个不存在的文件进行读取。执行停止。或者，成功打开文件后，您尝试向其中写入，但磁盘已满。执行停止。当执行停止时，会显示相应的错误消息。

在带前导下划线的函数中，执行继续且不显示错误消息；您有责任 (1) 验证操作是否成功，以及 (2) 如果未成功，则采取适当措施。关于 (1)，一些带下划线的函数返回状态值；其他函数要求您调用 `fstatus()` 以获取状态信息。

您可以混合使用带下划线和不带下划线的函数，例如，使用 `_fopen()` 打开文件并使用 `fread()` 读取，或使用 `fopen()` 打开并使用 `_fwrite()` 写入。

### 注释

- 注释按以下标题呈现：
- 打开和关闭文件
- 从文件读取
- 向文件写入
- 在同一文件中读取和写入
- 读取和写入矩阵
- 重构文件
- 截断文件
- 错误代码

### 打开和关闭文件

### 函数

```
fopen(string scalar fn, string scalar mode)
_fopen(string scalar fn, string scalar mode)
fopen(string scalar fn, string scalar mode, real scalar public)
_fopen(string scalar fn, string scalar mode, real scalar public)
```

打开文件。文件可能位于本地磁盘、网络磁盘，甚至位于 Web 上（例如 http://www.stata.com/index.html）。fn 指定文件名，mode 指定打开文件的方式：

| mode | 含义 |
|---|---|
| "r" | 打开以供读取；文件必须存在且可读。文件可以是 "http://..." 文件。文件将定位在开头。 |
| "w" | 打开以供写入；文件不得存在且目录必须可写。文件不能是 "http://..." 文件。文件将定位在开头。 |
| "rw" | 打开以供读取和写入；文件必须既存在且可写，或不存在且目录可写。文件不能是 "http://..." 文件。文件将定位在开头（新文件）或末尾（现有文件）。 |
| "a" | 打开以供追加；文件必须既存在且可写，或不存在且目录可写。文件不能是 "http://..." 文件。文件将定位在末尾。 |

mode 的其他值会导致 fopen() 和 _fopen() 因无效模式错误而中止。

可选的第三个参数 public 指定，如果正在创建文件，是否应授予所有人可读的权限，或者是否应授予正常权限。不指定 public，或将 public 指定为 0，会使文件具有正常权限。将 public 指定为非零值会使文件可公开读取。public 仅在创建文件时相关，即打开 "w"，或打开 "rw" 且文件先前不存在时。

fopen() 返回文件句柄；文件被打开，否则执行中止。

_fopen() 返回文件句柄或返回负数。如果返回负数，则文件未打开，且该数字指示原因。对于 _fopen()，有几种可能的情况


| 负值 | 含义 |
|---|---|
| -601 | 文件未找到 |
| -602 | 文件已存在 |
| -603 | 文件无法打开 |
| -608 | 文件为只读 |
| -691 | I/O 错误 |

还有许多其他可能性。例如，也许你尝试打开网络上的某个文件（比如说 http://www.newurl.org/upainfo.doc），但 URL 未找到，或者服务器拒绝发回该文件，等等。有关完整代码列表，请参见下文的“错误代码”。

打开文件后，使用其他文件 I/O 命令对其进行读写，然后使用 `fclose()` 或 `_fclose()` 关闭文件。`fclose()` 不返回任何值；如果无法关闭文件，则执行中止。`fclose` 成功时返回 0，否则返回负数。对于 `_fclose()`，可能的情况如下

| 负值 | 含义 |
|---|---|
| -691 | 文件系统 I/O 错误 |

## 从文件读取

你可以从以 "r" 或 "rw" 模式打开的文件中读取。读取命令如下

```
fget(fh)
fgetln(fh)
fread(fh, real scalar len)
```

当然还有。

```
fget(fh)
fgetln(fh)
fread(fh, real scalar len)
```

所有函数（无论是否带下划线）都需要指定文件句柄，且所有函数都返回字符串标量，或返回 J(0, 0, ".")，即一个 0 × 0 字符串矩阵。在文件结束时，它们返回 J(0, 0, "")；对于带下划线的函数，当出于其他原因读取不成功时也会返回该值。使用带下划线的函数时，需使用 fstatus() 获取状态码；有关状态码，请参见下文的“错误代码”。带下划线的读取函数很少被使用，因为读取失败的唯一原因是 I/O 错误，除了中止之外几乎无法采取其他措施，而这正是非带下划线函数所做的。

fget(fh) 用于读取 ASCII 文件：返回文件中的下一行，不包含行尾字符。（如果行长超过 32,768 个字符，则返回前 32,768 个字符。）

fgetln(fh) 与 fget() 非常相似，只是返回结果中未移除换行符。（如果行长超过 32,768 个字符，则返回前 32,768 个字符。）

fread(fh, len) 通常用于读取二进制文件，它从文件中返回接下来的 len 个字符（字节）；如果剩余可读内容少于该数量，则返回所有剩余内容。（在 32 位计算机上，len 不得超过 2,147,483,647；在 64 位计算机上，len 不得超过 9,007,199,254,740,991 [sic]；在大多数计算机上，存储结果的内存不足问题会在达到这些限制之前很久就出现。）

以下代码读取并显示文件：

```
fh = fopen(filename, "r")
while ((line=fget(fh))!=J(0,0,"")) {
    printf("%s\n", line)
}
fclose(fh)
```

## 写入文件

你可以向以 "w"、"rw" 或 "a" 模式打开的文件写入。函数如下

- fput(fh, string scalar s)
- fwrite(fh, string scalar s)
- 当然还有，
- _fput(fh, string scalar s)
- _fwrite(fh, string scalar s)

fh 指定文件句柄；s 指定要写入的字符串。fput() 将写入 s 后跟操作系统适用的换行符。fwrite() 仅写入 s。

fput() 和 fwrite() 不返回任何值；_fput() 和 _fwrite() 在一切正常时返回等于 0 的实标量，否则返回负错误代码；有关错误代码，请参见下文的“错误代码”。

以下代码将文本从一个文件复制到另一个文件：

```
fh_in = fopen(inputname, "r")
fh_out = fopen(outputname, "w")
while ((line=fget(fh_in))!=J(0,0,"")) {
    fput(fh_out, line)
}
fclose(fh_out)
fclose(fh_in)
```

以下代码读取文件（二进制或文本），并将每个出现的 "a" 更改为 "b"：

```
fh_in = fopen(inputname, "r")
fh_out = fopen(outputname, "w")
while ((c=fread(fh_in, 1))!=J(0,0,"")) {
    fput(fh_out,
    (c=="a" ? 'b' : c))
}
fclose(fh_out)
fclose(fh_in)
```

## 在同一文件中读取和写入

你可以从以 "rw" 模式打开的文件中读取和写入，使用上述描述的任何读取或写入函数。在同一文件中进行读取和写入时，通常还会使用文件重定位函数；有关详情，请参见下文的“在文件中重定位”。

## 读取和写入矩阵

- 函数

```
fputmatrix(fh, numeric matrix X)
```

- 以及

```
_fputmatrix(fh, numeric matrix X)
```

将用于将矩阵写入文件。按照惯例，fputmatrix() 不返回任何值；如果发生 I/O 错误，它会中止执行；而 _fputmatrix() 在一切正常时返回等于 0 的标量，否则返回负错误代码。

- 函数

```
fgetmatrix(fh)
```

- 以及

```
_fgetmatrix(fh)
```

用于读取由 fputmatrix() 或 _fputmatrix() 写入的矩阵。两个函数都返回读取的矩阵，或在文件结束时（两个函数）或出错时（仅 _fgetmatrix()）返回 J(0,0,.)。由于 J(0,0,.) 可能就是写入的矩阵，因此要将其与文件结束区分开来，需要随后使用 fstatus()。如果 fgetmatrix() 或 _fgetmatrix() 返回了写入的矩阵，fstatus() 将返回 0；如果是文件结束，则返回 -1；在调用 _fgetmatrix() 之后，还可能返回负错误代码。

fputmatrix() 以紧凑、高效且可移植的格式写入矩阵；在 Windows 计算机上写入的矩阵可以在 Mac 或 Unix 计算机上读回，反之亦然。

以下代码创建一个包含三个矩阵的文件：

```
fh = fopen(filename, "w")
fputmatrix(fh, a)
fputmatrix(fh, b)
fputmatrix(fh, c)
fclose(fh)
```

以下代码将它们读回：

```
fh = fopen(filename, "r")
a = fgetmatrix(fh)
b = fgetmatrix(fh)
c = fgetmatrix(fh)
fclose(fh)
```

## 技术说明

你甚至可以写入指针矩阵

```
mats = (a, &b, &c, NULL)
fh = fopen(filename, "w")
fputmatrix(fh, mats)
fclose(fh)
```

并将它们读回：

```
fh = fopen(filename, "r")
mats = fgetmatrix(fh)
fclose(fh)
```

写入指针矩阵时，fputmatrix() 对任何指向函数的指针值都会写入 NULL。同样建议不要写入自引用矩阵（直接或间接指向自身的矩阵），尽管矩阵的元素可以相互关联，甚至本身就是递归的。如果你正在写入指针矩阵 p，则 p、*p、**p 等的任何元素都不应包含 &p。该地址无法保留，因为在读取矩阵时关联的赋值操作（即 result=fgetmatrix(fh) 中的 "result=" 部分）会将一个具有不同地址的新矩阵与内容关联起来。

## 在文件中重定位

函数 ftell(fh) 返回一个实标量，报告你在文件中的位置，而函数 fseek(fh, real scalar offset, real scalar whence) 将文件位置更改为距文件开头 offset 个字节（whence == -1）、距当前位置 offset 个字节（whence == 0）或距文件末尾 offset 个字节（whence == 1）。

函数 .ftell() 和 .fseek() 与 ftell() 和 fseek() 的作用相同，区别在于，带下划线的函数在出错时不会中止执行，而是返回负错误代码。.ftell() 几乎没什么用，因为可能出现的唯一错误是 I/O 错误，除此之外你还能做什么而不中止呢？然而，.fseek() 是有用的，因为它允许你尝试重定位并检查是否成功。使用 fseek() 时，如果重定位不成功，执行将被中止。

假设你以读取模式打开一个文件：

```
fh = fopen(filename, "r")
```

在 r 模式下打开文件后，你位于文件开头，或者按文件处理的术语，位于位置 0。现在假设你从文件中读取了 10 个字节：

```
part1 = fread(fh, 10)
```

假设读取成功，你现在位于文件的第 10 个位置。假设你接下来从文件中读取一行：

```
line = fget(fh)
```

并假设 fget() 返回 "abc"。你现在位于位置 14 或 15。（不，不是 13：fget() 读取了行和换行符，并返回了该行。如果文件是在 Windows 下写入的，abc 后面跟着回车和换行（两个字符）；如果文件是在 Mac 或 Unix 下写入的，则只跟着回车或换行（一个字符）。）

ftell(fh) 和 _ftell(fh) 告诉你在文件中的位置。编写

```
pos = ftell(fh)
```

这会将 14 或 15 存储在 pos 中。稍后在代码中，读取更多文件内容后，你可以通过编写以下代码返回到该位置：

```
fseek(fh, pos, -1)
```

你可以通过以下代码返回到文件开头：

```
fseek(fh, 0, -1)
```

你可以通过以下代码移动到文件末尾：

```
fseek(fh, 0, 1)
```

ftell(fh) 等效于 _fseek(fh, 0, 0)。

当文件以 "a" 模式打开时，不能使用重定位函数。

## 截断文件

截断是指将较长的文件变短。如果文件以 "w" 或 "rw" 模式打开，你可以使用以下方法在当前位置截断它：

```
ftruncate(fh)
```

或

```
_ftruncate(fh)
```

ftruncate() 不返回任何值；_ftruncate() 成功时返回 0，否则返回负错误代码。

以下代码将文件缩短为前 100 个字节：

```
fh = fopen(filename, "rw")
fseek(fh, 100, -1)
ftruncate(fh)
fclose(fh)
```




## 错误代码

如果使用带下划线的 I/O 函数，如果发生错误，它们将返回负代码。这些代码如下：

| Negative code | Meaning |
|---|---|
| 0 | 一切正常 |
| -1 | 文件结束 |
| -2 | 连接超时 |
| -601 | 文件未找到 |
| -602 | 文件已存在 |
| -603 | 无法打开文件 |
| -608 | 文件为只读 |
| -610 | 文件格式错误 |
| -612 | 意外的文件结束 |
| -630 | 此版本的 Stata 不支持 Web 文件 |
| -631 | 主机未找到 |
| -632 | 在此上下文中不允许 Web 文件 |
| -633 | 在此上下文中不允许 Web 文件 |
| -660 | 代理主机未找到 |
| -661 | 主机或文件未找到 |
| -662 | 代理服务器拒绝发送请求 |
| -663 | 到代理的远程连接失败 |
| -665 | 无法将套接字设置为非阻塞 |
| -669 | 无效 URL |
| -670 | 无效网络端口号 |
| -671 | 未知网络协议 |
| -672 | 服务器拒绝发送文件 |
| -673 | 服务器需要授权 |
| -674 | 来自服务器的意外响应 |
| -675 | 服务器报告服务器错误 |
| -676 | 服务器拒绝发送请求 |
| -677 | 远程连接失败 |
| -678 | 无法打开本地网络套接字 |
| -679 | 意外 Web 错误 |
| -691 | I/O 错误 |
| -699 | 磁盘空间不足 |
| -3601 | 无效文件句柄 |
| -3602 | 无效文件名 |
| -3603 | 无效文件模式 |
| -3611 | 打开的文件过多 |
| -3621 | 尝试写入只读文件 |
| -3622 | 尝试读取只写文件 |
| -3623 | 尝试定位仅追加文件 |
| -3698 | 文件定位错误 |

-600 到 -699 范围内还可能出现其他代码。此范围内的代码对应相应 Stata 返回代码的负值；请参阅 [P] 错误。

如果发生错误，返回实标量的带下划线函数将返回上述代码之一。

如果带下划线函数不返回实标量，则可使用 fstatus() 获取结果状态。例如，读取字符串的函数在文件结束时返回字符串标量或 J(0,0,"")。带下划线的变体也如此，并且在出错时也会返回 J(0,0,"")，这意味着错误看起来像文件结束。您可以使用以下函数确定错误代码：

```
fstatus(fh)
```

fstatus() 返回 0（无先前错误）或上述负代码之一。

可在任何带下划线的 I/O 命令后使用 fstatus() 来获取当前错误状态。

fstatus() 也可在非带下划线的 I/O 命令后使用：此时 fstatus() 将返回 -1 或 0，因为所有其他问题都会导致执行停止。

## 符合性

```
fopen(fh, mode, public), _fopen(fh, mode, public):
  fh:  1 × 1
  mode:  1 × 1
  public:  1 × 1 (optional)
  result:  1 × 1
```

```
fclose(fh):
  fh:  1 × 1
  result: void
```

```
_fclose(fh):
  fh:  1 × 1
  result:  1 × 1
```

```
fget(fh), _fget(fh), fgetn(fh), _fgetn1(fh):
  fh:  1 × 1
  result:  1 × 1 or 0 × 0 if end of file
```

```
fread(fh, len), _fread(fh, len):
  fh:  1 × 1
  len:  1 × 1
  result:  1 × 1 or 0 × 0 if end of file
```

```
fput(fh, s), fwrite(fh, s):
  fh:  1 × 1
  s:  1 × 1
  result: void
```

```
_fput(fh, s), _fwrite(fh, s):
  fh:  1 × 1
  s:  1 × 1
  result:  1 × 1
```

```
fgetmatrix(fh), _fgetmatrix(fh):
  fh:  1 × 1
  result:  r × c or 0 × 0 if end of file
```

```
fputmatrix(fh, X):
    fh:     1 × 1
    X:      r × c
    result: void
```

```
_fputmatrix(fh, X):
    fh:     1 × 1
    X:      r × c
    result: 1 × 1
```

```
fstatus(fh):
    fh:     1 × 1
    result: 1 × 1
```

```
ftell(fh), _ftell(fh):
    fh:     1 × 1
    result: 1 × 1
```

```
fseek(fh, offset, whence):
    fh:     1 × 1
    offset: 1 × 1
    whence: 1 × 1
    result: void
```

```
_fseek(fh, offset, whence):
    fh:     1 × 1
    offset: 1 × 1
    whence: 1 × 1
    result: 1 × 1
```

```
ftruncate(fh):
    fh:     1 × 1
    result: void
```

```
_ftruncate(fh):
    fh:     1 × 1
    result: 1 × 1
```

## 诊断

如果 mode 无效、无法打开 fh 或尝试同时打开过多文件，fopen(fh, mode) 将因错误而中止。

如果 mode 无效或尝试同时打开过多文件，_fopen(fh, mode) 将因错误而中止。如果无法打开 fh，_fopen() 将返回相应的负错误代码。

其余所有 I/O 函数（即使是带前导下划线的函数）如果 fh 不是当前打开文件的句柄，都将因错误而中止。

另外，对于以非下划线开头的函数，如果文件以只读方式打开且发出需要读取访问权限的请求等，也会因错误而中止。请参见上文“错误代码”；除代码 -1（文件结束）外的所有问题都会导致非带下划线的函数因错误而中止。

最后，以下函数也会出于以下特定原因因错误而中止：

在 32 位计算机上，如果 offset 超出 ±2,147,483,647 的范围；在 64 位计算机上，如果 offset 超出 ±9,007,199,254,740,991 的范围；或者在所有计算机上，如果 whence 不是 -1、0 或 1，则 fseek(fh, offset, whence) 和 _fseek(fh, offset, whence) 将因错误而中止。

## 另请参见

- [M-5 cat()] — 将文件加载到字符串矩阵 sprintf() 中
- [M-5 printf()] — 格式化输出
- [M-5 bufio()] — 缓冲（二进制）I/O
- [M-4] io — I/O 函数

## [M-5] fullsvd() — 全奇异值分解

### 语法

```
void    fullsvd(numeric matrix A, U, s, Vt)
numeric matrix    fullsdiag(numeric colvector s, real scalar k)

void    _fullsvd(numeric matrix A, U, s, Vt)
real scalar    _svd_la(numeric matrix A, U, s, Vt)
```

### 描述

fullsvd(A, U, s, Vt) 计算 m × n 矩阵 A 的奇异值分解，并将结果返回在 U、s 和 Vt 中。s 中的奇异值按从大到小排序。

fullsdiag(s, k) 将 fullsvd() 返回的列向量 s 转换为矩阵 S。在所有情况下，此函数的适当调用为
S = fullsdiag(s, rows(A)-cols(A))

_fullsvd(A, U, s, Vt) 与 fullsvd() 的作用相同，但过程中会销毁 A。用 _fullsvd() 代替 fullsvd() 可以节省内存。

_svd_la() 是 [M-1] LAPACK SVD 例程的接口，并用于前面函数的实现。您没有理由要使用它。_svd_la() 与 fullsvd() 类似。它的区别在于，如果数值例程无法收敛，则返回等于 1 的实标量，否则返回 0。在不太可能发生这种情况时，前面的 SVD 例程会将 s 设置为包含缺失值。

### 注释

注释按以下标题呈现：

- 简介
- 全 SVD 与精简 SVD 之间的关系
- s 的内容
- 收敛问题的可能性

此处记录的是全 SVD，适用于所有情况，但主要在 A: m × n 且 m < n 时感兴趣。当 m ≥ n 时，有一种可节省内存的精简 SVD；请参见 [M-5] svd()。两者之间的关系将在下文“全 SVD 与精简 SVD 之间的关系”中讨论。

### 简介

奇异值分解用于计算线性系统和最小二乘问题的精确解、计算 2-范数以及确定矩阵的数值秩。

A: m × n 的奇异值分解（SVD）由以下公式给出：

```
A = USV'
```

其中

- U: m × m 且正交（酉）
- S: m × n 且对角
- V: n × n 且正交（酉）

当 A 为复数时，转置运算符 ' 被理解为共轭转置运算符。

对角矩阵 S 包含奇异值，这些奇异值即使在 A 为复数时也是实数。通常（但非必须）将 S 排列为最大奇异值首先出现，然后是次大奇异值，依此类推。此处记录的 SVD 例程就是这样做的。

全 SVD 例程返回 U 和 V = V'。S 作为列向量 s 返回，S 可通过以下方式获得：

```
S = fullsdiag(s, rows(A)-cols(A))
```

因此我们将 SVD 写为

```
A = U * fullsdiag(s, rows(A)-cols(A)) * Vt
```

函数 fullsvd(A, U, s, Vt) 返回与 A 对应的 U、s 和 Vt。

### 全 SVD 与精简 SVD 之间的关系

SVD 的一种流行变体称为精简 SVD，适用于 m ≥ n 的情况。两种 SVD 具有相同的公式：

```
A = USV'
```

但在精简版本中，U 和 S 的维度有所减小：

| 矩阵 | 全 SVD | 精简 SVD |
| :--- | :--- | :--- |
| U: | m × m | m × n |
| S: | m × n | n × n |
| V: | n × n | n × n |

当 m = n 时，两种变体相同。

当 m > n 时，精简 SVD 很有用，因为此时只有 S 的前 m 个对角元素非零，因此在 A = USV' 中只有 U 的前 m 列是相关的。当 m >> n 时，计算精简 SVD 可以节省大量内存。

因此，许多人将精简 SVD 称为 SVD，并完全忽略全 SVD。如果您处理的矩阵满足 m ≥ n，您也会希望这样做。要获取精简 SVD，请参见 [M-5] svd()。

无论您的矩阵维度如何，您可能只想获取奇异值。在这种情况下，请参见 [M-5] svd() 中记录的 svdsv()。该函数适用于所有情况。





## s 的内容

给定 A: m x n，奇异值返回在 s 中：min(m,n) x 1。

先考虑 m = n 的情况。A 是 m x m，m 个奇异值返回在 s 中，一个 m x 1 列向量。如果 A 是 3 x 3，也许我们会得到

| | s |
|---|---|
| 1 | 13.47 |
| 2 | 5.8 |
| 3 | 2.63 |

如果需要，我们可以简单地通过从 s 创建一个对角矩阵来从 s 获得 S

```
S = diag(s)
S
[symmetric]
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 13.47 | 0 | 0 |
| 2 | 0 | 5.8 | 0 |
| 3 | 0 | 0 | 2.63 |

尽管我们应该这样做的官方方式是

```
S = fullsdiag(s, row(A) - cols(A))
```

这将返回相同的结果。

现在考虑 m < n。假设 A 是 3 x 4。奇异值将返回在 3 x 1 向量 s 中。例如，s 可能仍然包含

| | s |
|---|---|
| 1 | 13.47 |
| 2 | 5.8 |
| 3 | 2.63 |

这里的 S 矩阵需要是 3 x 4，fullsdiag() 将形成它：

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 13.47 | 0 | 0 | 0 |
| 2 | 0 | 5.8 | 0 | 0 |
| 3 | 0 | 0 | 2.63 | 0 |

最后一种情况是 m > n。假设 A 是 4 x 3。我们得到的 s 向量看起来相同

| | s |
|---|---|
| 1 | 13.47 |
| 2 | 5.8 |
| 3 | 2.63 |

但这次，我们需要由它形成的 4 x 3 矩阵，而不是 3 x 4 矩阵。

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 13.47 | 0 | 0 |
| 2 | 0 | 5.8 | 0 |
| 3 | 0 | 0 | 2.63 |
| 4 | 0 | 0 | 0 |

## 收敛问题的可能性

请参阅 [M-5] svd() 中的“收敛问题的可能性”，那里所说的同样适用于此。

## 符合性

```
fullsvd(A, U, s, Vt):
  input:
    A:   m x n
  output:
    U:   m x m
    s:   min(m, n) x 1
    Vt:  n x n
  result: void
```

```
fulldiag(s, k):
  input:
    s:   r x 1
    k:   1 x 1
  output:
    result: r + k x r, if k > 0
            r x r - k, otherwise
```

```
_fullsvd(A, U, s, Vt):
  input:
    A:   m x n
  output:
    A:   0 x 0
    U:   m x m
    s:   min(m, n) x 1
    Vt:  n x n
  result: void
```

```
_svd_la(A, U, s, Vt):
    input:
        A:  m x n
    output:
        A:  m x n,  but contents changed
        U:  m x m
        s:  min(m,n) x 1
        Vt: n x n
        result:  1 x 1
```

## 诊断

如果 A 包含缺失值，fullsvd(A, U, s, Vt) 和 _fullsvd(A, s, Vt) 将返回缺失结果。在所有其他情况下，这些例程应该可以工作，但存在收敛问题的不可能性，在这种情况下也将返回缺失结果；请参阅 [M-5] svd() 中的“收敛问题的可能性”。

如果 A 是视图，_fullsvd() 将出错中止。

不建议直接使用 _svd_la()。

## 另请参见

- [M-5] svd() — 奇异值分解
- [M-5] svsolve() — 使用奇异值分解求解 AX=B 中的 X
- [M-5] pinv() — Moore-Penrose 伪逆
- [M-5] norm() — 矩阵和向量范数
- [M-5] rank() — 矩阵秩
- [M-4] matrix — 矩阵函数

## 语法

```
void  geigensystem(A, B, X, w, b)
void  leftgeigensystem(A, B, X, w, b)

void  geigensystemselectr(A, B, range, X, w, b)
void  leftgeigensystemselectr(A, B, range, X, w, b)

void  geigensystemselecti(A, B, index, X, w, b)
void  leftgeigensystemselecti(A, B, index, X, w, b)

void  geigensystemselectf(A, B, f, X, w, b)
void  leftgeigensystemselectf(A, B, f, X, w, b)
```

其中输入为

- A: 数值矩阵
- B: 数值矩阵
- range: 实向量（要选择的广义特征值的范围）
- index: 实向量（要选择的广义特征值的索引）
- f: 指针标量（指向用于选择广义特征值的函数）

而输出为

- X: 广义特征向量的数值矩阵
- w: 数值向量（广义特征值的分子）
- b: 数值向量（广义特征值的分母）

以下例程用于实现上述例程：

```
void  _geigensystem_la(numeric matrix H, R, XL, XR, w, b,
                       string scalar side)
void  _geigenselectr_la(numeric matrix H, R, XL, XR, w, b,
                        range, string scalar side)
void  _geigenselecti_la(numeric matrix H, R, XL, XR, w, b,
                        index, string scalar side)
void  _geigenselectf_la(numeric matrix H, R, XL, XR, w, b,
                        pointer scalar f, string scalar side)
real scalar  _geigen_la(numeric matrix H, R, XL, XR, w, select,
                        string scalar side, string scalar howmany)
```

## 描述

`geigensystem(A, B, X, w, b)` 计算两个一般实或复方阵 `A` 和 `B` 的广义特征向量，以及它们对应的广义特征值。

- `A` 和 `B` 是两个维度相同的一般实或复方阵。
- `X` 包含广义特征向量。
- `w` 包含广义特征值的分子。
- `b` 包含广义特征值的分母。

`leftgeigensystem(A, B, X, w, b)` 与 `geigensystem()` 对应。区别在于 `leftgeigensystem()` 计算左广义特征向量。

`geigensystemselectr(A, B, range, X, w, b)` 计算两个一般实或复方阵 `A` 和 `B` 的选定广义特征向量，以及它们对应的广义特征值。仅计算与选定的广义特征值对应的广义特征向量。会选择位于某个范围内的广义特征值。选定的广义特征向量将返回在 `X` 中，它们对应的广义特征值将返回在 `(w, b)` 中。

`range` 是长度为 2 的向量。所有绝对值位于半开区间 (`range[1]`, `range[2]`] 内的有限广义特征值都将被选中。

`leftgeigensystemselectr(A, B, range, X, w, b)` 与 `geigensystemselectr()` 对应，区别在于 `leftgeigensystemselectr()` 计算左广义特征向量。

`geigensystemselecti(A, B, index, X, w, b)` 计算两个一般实或复方阵 `A` 和 `B` 的选定右广义特征向量，以及它们对应的广义特征值。仅计算与选定的广义特征值对应的广义特征向量。广义特征值通过索引进行选择。选定的广义特征向量将返回在 `X` 中，选定的广义特征值将返回在 `(w, b)` 中。

有限广义特征值按其绝对值降序排序，随后是无限广义特征值。无限广义特征值之间没有特定顺序。

`index` 是长度为 2 的向量。元素 `index[1]` 到 `index[2]`（包含两端）之间的广义特征值将被选中。

`leftgeigensystemselecti(A, B, index, X, w, b)` 与 `geigensystemselecti()` 对应，区别在于 `leftgeigensystemselecti()` 计算左广义特征向量。

`geigensystemselectf(A, B, f, X, w, b)` 计算两个一般实或复方阵 `A` 和 `B` 的选定广义特征向量，以及它们对应的广义特征值。仅计算与选定的广义特征值对应的广义特征向量。广义特征值通过下面描述的用户编写函数进行选择。选定的广义特征向量将返回在 `X` 中，选定的广义特征值将返回在 `(w, b)` 中。

`leftgeigensystemselectf(A, B, f, X, w, b)` 与 `geigensystemselectf()` 对应，区别在于 `leftgeigensystemselectf()` 计算选定的左广义特征向量。

`_geigen_la()`、`_geigensystem_la()`、`_geigenselectr_la()`、`_geigenselecti_la()` 和 `_geigenselectf_la()` 是用于实现上述函数的 LAPACK 例程的接口；请参阅 [M-1] LAPACK。不建议直接使用它们。

## 备注

备注按以下标题呈现：

- 广义特征值
- 广义特征向量
- 准则选择
- 范围选择
- 索引选择

## 广义特征值

标量 _l_（通常用 _lambda_ 表示）被称为一对 _n_ x _n_ 方形数值矩阵 (**A**, **B**) 的广义特征值，如果存在一个非零列向量 _x_: _n_ x 1（称为广义特征向量），使得

**Ax** = **Bx** (1)

(1) 也可以写成

(**A** - **B**)**x** = 0

这个 _n_ 个齐次线性方程组存在非平凡解的充要条件是

det(**A** - **B**) = 0 (2)

在实践中，矩阵对 (**A**, **B**) 的广义特征值问题通常表述为寻找一对标量 (_w_, _b_) 和一个非零列向量 **x**，使得

_w_**Ax** = _b_**Bx**

如果 _b_ 不为零，标量 _w_/_b_ 是一个有限广义特征值。如果 _b_ 为零或数值上接近零，则对 (_w_, _b_) 表示一个无限广义特征值。如果 **B** 是奇异的，可能会出现这种情况。

计算广义特征值的 Mata 函数将它们返回在两个长度为 _n_ 的复向量 **w** 和 **b** 中。如果 _b_[_i_]=0，则第 _i_ 个广义特征值是无限的；否则，第 _i_ 个广义特征值是 _w_[_i_]/_b_[_i_]。

## 广义特征向量

列向量 **x** 是矩阵对 **A** 和 **B** 的广义特征值 (_w_, _b_) 的右广义特征向量或简称为广义特征向量，如果

_w_**Ax** = _b_**Bx**

行向量 **v** 是矩阵对 **A** 和 **B** 的广义特征值 (_w_, _b_) 的左广义特征向量，如果

_w_**vA** = _b_**vB**





例如，让我们考虑线性系统

```
dx/dt = A1 * x + A2 * u
dy/dt = A3 * x + A4 * u
```

其中

```
: A1 = (-4, -3 \ 2, 1)
: A2 = (3 \ 1)
: A3 = (1, 2)
```

并且

```
: A4 = 0
```

该线性时不变状态空间模型传递函数的有限零点解为

```
g(s) = A3 * (sI - A1)^-1 * A2 + A4    (3)
```

由 A 和 B 的有限广义特征值给出，其中

```
: A = (A1, A2 \ A3, A4)
```

并且

```
: B = (1, 0, 0 \ 0, 1, 0 \ 0, 0, 0)
```

通过使用

```
: geigensystem(A, B, X =, w=, b=)
: X
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | -1 | 0 | 2.9790e-16 |
| 2 | .5 | 0 | 9.9301e-17 |
| 3 | .1 | 1 | 1 |

```
: w
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | -1.97989899 | 3.16227766 | 2.23606798 |

```
: b
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .7071067812 | 0 | 0 |

A 和 B 的唯一有限广义特征值是

```
: w[1,1]/b[1,1]
-2.8
```

在此简单示例中，(3) 可明确写为

```
g(s) = (5s + 14)/(s^2 + 3s + 2)
```

其零点解明显为 -2.8。

## 准则选择

我们有时只想计算那些对应的广义特征值满足特定准则的广义特征向量。我们可以使用 `geigensystemselectf()` 来解决这些问题。

我们必须向 `geigensystemselectf()` 传递一个指向实现我们条件的函数的指针。该函数必须接受两个数值标量参数，以便接收广义特征值的分子 w 和分母 b，并且必须返回实数值 0 表示拒绝，返回非零实数值表示选择。

在此示例中，我们只想计算那些 b 不为零的有限广义特征值。在确定任何小于 1e-15 的值均视为零后，我们定义函数如下

```
: real scalar finiteonly(numeric scalar w, numeric scalar b)
> {
>     return((abs(b)>=1e-15))
> }
```

通过使用

```
: geigensystemselectf(A, B, &finiteonly(), X=, w=, b=)
```

我们得到 A 和 B 的唯一有限广义特征值（在 w 和 b 中）及其对应的特征向量（在 X 中）：

```
: X
```

| | 1 |
|---|---|
| 1 | -.894427191 |
| 2 | .447213595 |
| 3 | -.089442719 |

```
  : w
   -1.97989899

  : b
   .7071067812

  : w/b
   -2.8
```

## 范围选择

我们可以使用 `geigensystemselectr()` 仅计算那些广义特征值的绝对值落在半开区间内的广义特征向量。

例如：

```
: A = (-132, -88, 84, 104 \ -158.4, -79.2, 76.8, 129.6 \
> 129.6, 81.6, -79.2, -100.8 \ 160, 84, -80, -132)

: B = (-60, -60, 40, 50 \ -69, -69.4, 38, 58.2 \ 58.8, 46, -37.6, -48 \
> 70, 50, -40, -60)

: range = (0.99, 2.1)
```

通过使用

```
: geigensystemselectr(A, B, range, X=., w=., b=.)
```

```
: X
```

| | 1 | 2 |
|---|---|---|
| 1 | .059442719 | .02236068 |
| 2 | .04472136 | -.067082039 |
| 3 | .04472136 | .067082039 |
| 4 | .059442719 | -.02236068 |

```
: w
```

| | 1 | 2 |
|---|---|---|
| 1 | .02820603 | -.170176379 |

```
: b
```

| | 1 | 2 |
|---|---|---|
| 1 | .0141030148 | .1701763791 |

广义特征值的绝对值位于半开区间 (0.99, 2.1] 内。

```
: abs(w./b)
```

| | 1 | 2 |
|---|---|---|
| 1 | 2 | 1 |

## 索引选择

`geigensystemselecti()` 使用绝对值对有限广义特征值进行降序排序；将无限广义特征值置于有限广义特征值之后。无限广义特征值之间没有特定顺序。

如果我们只想计算 `geigensystemselecti()` 获得的广义特征值列表中排名为 index[1] 到 index[2] 的广义特征值，可以使用 `geigensystemselecti()`。

在此示例中，要计算前两个广义特征值和广义特征向量，可以指定

```
: index = (1, 2)

: geigensystemselecti(A, B, index, X=., w=., b=.)
```

结果如下

```
: X
```

| | 1 | 2 |
|---|---|---|
| 1 | .02981424 | -.059628479 |
| 2 | .04472136 | -.059628479 |
| 3 | .059442719 | -.02981424 |
| 4 | .01490712 | -.119256959 |

```
: w
```

| | 1 | 2 |
|---|---|---|
| 1 | -.012649111 | .379473319 |

```
: b
```

| | 1 | 2 |
|---|---|---|
| 1 | .0031622777 | .1264911064 |

```
: w/b
```

| | 1 | 2 |
|---|---|---|
| 1 | 4 | 3 |

## 维度一致性

geigensystem(A, B, X, w, b):

    输入:
        A:   n × n
        B:   n × n

    输出:
        X:   n × n
        w:   1 × n
        b:   1 × n

leftgeigensystem(A, B, X, w, b):

    输入:
        A:   n × n
        B:   n × n

    输出:
        X:   n × n
        w:   1 × n
        b:   1 × n

geigensystemselectr(A, B, range, X, w, b):

    输入:
        A:   n × n
        B:   n × n
        range: 1 × 2 或 2 × 1

    输出:
        X:   n × m
        w:   1 × m
        b:   1 × m

leftgeigensystemselectr(A, B, range, X, w, b):

    输入:
        A:   n × n
        B:   n × n
        range: 1 × 2 或 2 × 1

    输出:
        X:   m × n
        w:   1 × m
        b:   1 × m

geigensystemselecti(A, B, index, X, w, b):

    输入:
        A:   n × n
        B:   n × n
        index: 1 × 2 或 2 × 1

    输出:
        X:   n × m
        w:   1 × m
        b:   1 × m

leftgeigensystemselecti(A, B, index, X, w, b):

    输入:
        A:   n × n
        B:   n × n
        index: 1 × 2 或 2 × 1

    输出:
        X:   m × n
        w:   1 × m
        b:   1 × m

geigensystemselectf(A, B, f, X, w, b):

    输入:
        A:   n × n
        B:   n × n
        f:   1 × 1

    输出:
        X:   n × m
        w:   1 × m
        b:   1 × m

leftgeigensystemselectf(A, B, f, X, w, b):

    输入:
        A:   n × n
        B:   n × n
        f:   1 × 1

    输出:
        X:   m × n
        w:   1 × m
        b:   1 × m

## 诊断

如果 A 或 B 包含缺失值，所有函数均返回缺失值结果。

## 参考文献

Gould, W. 2011a. 直观理解矩阵，第 1 部分。Stata 博客：未分类。http://blog.stata.com/2011/03/03/understanding-matrices-intuitively-part-1/

——. 2011b. 直观理解矩阵，第 2 部分，特征值和特征向量。Stata 博客：未分类。http://blog.stata.com/2011/03/09/understanding-matrices-intuitively-part-2/

## 另请参见

- [M-1] LAPACK — LAPACK 线性代数例程
- [M-5] geigensystem() — 广义特征向量和特征值
- [M-5] ghessenbergd() — 广义 Hessenberg 分解
- [M-5] gschurd() — 广义 Schur 分解
- [M-4] matrix — 矩阵函数

## [M-5] ghessenbergd() — 广义 Hessenberg 分解

### 语法

```
void ghessenbergd(numeric matrix A, B, H, R, U, V)
void _ghessenbergd(numeric matrix A, B, U, V)
```

### 描述

ghessenbergd(A, B, H, R, U, V) 计算两个一般实或复方阵 A 和 B 的广义 Hessenberg 分解，将上 Hessenberg 形式矩阵返回在 H 中，上三角矩阵返回在 R 中，正交（酉）矩阵返回在 U 和 V 中。

_ghessenbergd(A, B, U, V) 与 ghessenbergd() 相同。区别在于它将 H 返回在 A 中，R 返回在 B 中。

_ghessenbergd_la() 是用于实现上述函数的 LAPACK 例程的接口；参见 [M-1] LAPACK。不建议直接使用。

### 注释

两个方形数值矩阵（A 和 B）的广义 Hessenberg 分解可写为

```
U' * A * V = H
U' * B * V = R
```

其中 H 为上 Hessenberg 形式。R 为上三角矩阵，U 和 V 如果 A 和 B 为实矩阵则为正交矩阵，否则为酉矩阵。

在以下示例中，我们定义 A 和 B，获取广义 Hessenberg 分解，并列出 H 和 R。

```
: A = (6, 2, 8, -1 \ -3, -4, -6, 4 \ 0, 8, 4, 1 \ -8, -7, -3, 5)
: B = (8, 0, -8, -1 \ -6, -2, -6, -1 \ -7, -6, 2, -6 \ 1, -7, -9, 2)
: ghessenbergd(A, B, H=, R=, U=, V=)
: H
```

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | -4.735690169 | 1.363736029 | 5.097381347 | 3.889763589 |
| 2 | 9.304479208 | -8.594240253 | -7.993282943 | 4.803411217 |
| 3 | 0 | 4.553169015 | 3.236266637 | -2.147709419 |
| 4 | 0 | 0 | 6.997043028 | -3.524616722 |

: R

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | -12.24744871 | -1.089095334 | -1.848528638 | -5.394470103 |
| 2 | 0 | -5.872765311 | 8.891351069 | 3.86967647 |
| 3 | 0 | 0 | 8.056748937 | 1.366322731 |
| 4 | 0 | 0 | 0 | 8.357135399 |





### 符合性

ghessenbergd(A, B, H, R, U, V):
输入:
  A: n × n
  B: n × n
输出:
  H: n × n
  R: n × n
  U: n × n
  V: n × n

_ghessenbergd(A, B, U, V):
输入:
  A: n × n
  B: n × n
输出:
  A: n × n
  B: n × n
  U: n × n
  V: n × n

### 诊断

如果 A 或 B 是视图，_ghessenbergd() 将中止并报错。

如果 A 或 B 包含缺失值，ghessenbergd() 和 _ghessenbergd() 将返回缺失结果。

### 另请参见

- [M-1] LAPACK — LAPACK 线性代数例程
- [M-5] gschurd() — 广义 Schur 分解
- [M-4] matrix — 矩阵函数

## [M-5] ghk() — Geweke-Hajivassiliou-Keane (GHK) 多元正态模拟器

### 语法

```
S = ghk_init(real scalar npts)
```

- (视情况而定) ghk_init_method(S [, 字符串标量 method])
- (视情况而定) ghk_init_start(S [, 实标量 start])
- (视情况而定) ghk_init_pivot(S [, 实标量 pivot])
- (视情况而定) ghk_init_antithetics(S [, 实标量 anti])
- 实标量 ghk_query_npts(S)
- 实标量 ghk(S, 实向量 x, V)
- 实标量 ghk(S, 实向量 x, V, 实行向量 dfdx, dfdv)

如果声明了 S，应声明为

```
transmorphic S
```

而 method 在 ghk_init_method() 中可选指定，为

| 方法 | 说明 |
|---|---|
| "halton" | Halton 序列 |
| "hammersley" | Hammersley 对 Halton 集的变体 |
| "random" | 伪随机均匀数 |

### 描述

S = ghk_init(npts) 构造 transmorphic 对象 S。在调用 ghk(S, ...) 之前，对 ghk_init_method(S, method)、ghk_init_start(S, start)、ghk_init_pivot(S, pivot) 和 ghk_init_antithetics(S, anti) 的调用允许您通过对象 S 修改模拟算法。

ghk(S, x, V) 返回一个实标量，包含在点 x 处具有方差–协方差 V 的多元正态（MVN）分布的模拟值。首先，编写 S = ghk_init(npts)，然后使用 ghk(S, ...) 根据 npts 个模拟点获得模拟值。

ghk(S, x, V, dfdx, dfdv) 做同样的事情，但还返回相对于 x 在 dfdx 中的模拟概率的一阶导数，以及相对于 vech(V) 在 dfdv 中的模拟概率导数。有关半向量化算子的详细信息，请参见 [M-5] vech() 中的 vech()。

ghk_query_npts(S) 函数返回模拟点的数量，即构造 transmorphic 对象 S 时给出的相同值。

### 注释

Halton 和 Hammersley 点集由 [0,1] 上的确定性序列组成，对于维度小于 10 的点集，通常比均匀伪随机序列具有更好的覆盖性。

反变量抽样实际上将点数加倍，并降低模拟概率的变异性。对于抽样 u，反变量抽样为 1 - u。要使用反变量抽样，请在执行 ghk() 之前调用 ghk_init_antithetic(S, 1)。

默认情况下，ghk() 将较宽的积分区间（以及协方差矩阵的相关行/列）枢轴化到多元积分的内部。这提高了求积估计的准确性。当 ghk() 用于 [R] ml 或 [M-5] optimize() 的似然评估器时，当使用的模拟点较少时，可能会导致使用有限差分计算数值二阶导数（用于牛顿–拉夫森优化技术）出现不连续性，从而导致非正定黑森矩阵。要关闭区间枢轴化，请在执行 ghk() 之前调用 ghk_init_pivot(S, 0)。

如果您在似然评估器中使用 ghk()，请确保每次调用似然评估器时都使用相同的序列。对于均匀伪随机序列，ghk_init_method("random")，请将均匀随机变量生成器的种子设置为每次调用似然评估器时的相同值——请参见 [M-5] runiform() 中的 rseed()。

如果您使用 Halton 或 Hammersley 点集，您会希望在一次似然评估中每次调用 ghk() 时都保持序列继续。这可以通过在每次调用 ghk() 后执行的一个表达式来完成：ghk_init_start(S, ghk_init_start(S) + ghk_query_npts(S))。每次调用似然评估器时，您都需要将起始索引重置为 1。这一点假设 transmorphic 对象 S 不会在每次调用似然评估器时重新创建。

与 ghkfast_init()（请参见 [M-5] ghkfast()）不同，由 ghk_init() 创建的 transmorphic 对象 S 创建成本低，因此可以在每次调用似然评估器时重新创建它，而不是将其作为外部全局变量存储并在每次似然评估中重用该对象。或者，可以使用 optimize() 的初始化函数 optimize_init_arguments()。

### 符合性

所有初始化函数都有 1 x 1 输入和 1 x 1 或空输出，除

```
ghk_init(npts):
    input:
        npts:  1 x 1
    output:
        S:  transmorphic
```

```
ghk_query_npts(S):
    input:
        S:  transmorphic
    output:
        result:  1 x 1
```

```
ghk(S, x, V):
    input:
        S:  transmorphic
        x:  1 x m or m x 1
        V:  m x m (symmetric, positive definite)
    output:
        result:  1 x 1
```

```
ghk(S, x, V, dfdx, dfdv):
    input:
        S:  transmorphic
        x:  1 x m or m x 1
        V:  m x m (symmetric, positive definite)
    output:
        result:  1 x 1
        dfdx:  1 x m
        dfdv:  1 x m(m + 1)/2
```

### 诊断

最大维度 m 为 20。

V 必须是对称且正定的。当 V 不是正定时，ghk() 将返回缺失值。当 ghk() 用于 ml（或 optimize()）似然评估器时，向 ml 返回缺失似然值，并让 ml 采取适当操作（即，步长折半）。

### 另请参见

- [M-5] ghkfast() — 使用预生成点的 GHK 多元正态模拟器
- [M-5] halton() — 生成 Halton 或 Hammersley 集
- [M-4] statistical — 统计函数

### 语法

```
S = ghkfast_init(real scalar n, npts, dim, string scalar method)

(varies) ghkfast_init_pivot(S [, real scalar pivot])

(varies) ghkfast_init_antithetics(S [, real scalar anti])

real scalar ghkfast_query_n(S)
real scalar ghkfast_query_npts(S)
real scalar ghkfast_query_dim(S)
string scalar ghkfast_query_method(S)
string scalar ghkfast_query_rseed(S)
real matrix ghkfast_query_pointset_i(S, i)
real colvector ghkfast(S, real matrix X, V)
real colvector ghkfast(S, real matrix X, V, dfdx, dfdv)
real scalar ghkfast_i(S, real matrix X, V, i)
real scalar ghkfast_i(S, real matrix X, V, i, dfdx, dfdv)
```

如果声明了 S，应声明为
transmorphic S

而 ghkfast_init() 中指定的 method 为

| 方法 | 说明 |
| --- | --- |
| "halton" | Halton 序列 |
| "hammersley" | Hammersley 对 Halton 集的变体 |
| "random" | 伪随机均匀数 |
| "ghalton" | 广义 Halton 序列 |

### 描述

请参见 [M-5] ghk()。此处记录的例程做同样的事情，但 ghkfast() 可以更快，代价是使用更多内存。首先，编写 S = ghkfast_init(...) 然后使用 ghkfast(S, ...) 获得模拟值。节省时间的原因是模拟点在 ghkfast_init() 中只生成一次，而对于 ghk()，点在每次调用 ghk() 时生成。此外，ghkfast() 可以从广义 Halton 序列生成模拟概率；请参见 [M-5] halton()。

ghkfast_init(n, npts, dim, method) 计算 ghkfast() 将使用的模拟点。输入 n、npts 和 dim 分别是观测数、模拟重复次数和多元正态（MVN）分布的最大维度。输入 method 指定要生成的点的类型，可以是 "halton"、"hammersley"、"random" 或 "ghalton" 之一。

ghkfast(S, X, V) 返回一个 n x 1 实向量，包含在 n x dim 矩阵 X 的行中存储的点处，具有 dim x dim 方差–协方差矩阵 V 的 MVN 分布的模拟值。

ghkfast(S, X, V, dfdx, dfdv) 与 ghkfast(S, X, V) 做同样的事情，但还返回相对于 X 的行在 dfdx 中的模拟概率的一阶导数，以及相对于 vech(V) 在 dfdv 中的模拟概率导数。有关半向量化算子的详细信息，请参见 [M-5] vech() 中的 vech()。

ghk_query_n(S)、ghk_query_npts(S)、ghk_query_dim(S) 和 ghk_query_method(S) 函数提取在构造 transmorphic 对象 S 时指定的观测数、模拟点数、最大维度和点集生成方法。使用 ghk_query_rseed(S) 检索用于生成 "random" 或 "ghalton" 点集的均匀随机变量种子。ghkfast_query_pointset_i(S, i) 函数将检索用于模拟第 i 个观测的 MVN 概率的第 i 个点集。

ghkfast_i(S, X, V, i, ...) 函数计算第 i 个观测的概率和导数。i = 1, ..., n。

### 注释

对于需要重复调用 GHK 算法的问题，ghkfast() 可能是 ghk() 的首选替代方案。在程序开始时一次性生成点可以提高速度。对于具有许多观测或每个观测有许多模拟点的问题，ghkfast() 将比 ghk() 更快，代价是需要更多内存。

如果 ghkfast() 用于 ml 或 optimize() 的似然评估器中，您需要将 transmorphic 对象 S 存储为外部全局变量，并在每次似然评估中重用该对象。或者，可以使用 optimize() 的初始化函数 optimize_init_arguments()。

在调用 ghkfast() 之前，调用 ghkfast_init_pivot(S, 0) 以关闭 ghkfast() 中进行的积分区间枢轴化。默认情况下，ghkfast() 将较宽的积分区间（以及协方差矩阵的相关行/列）枢轴化到多元积分的内部，以提高求积精度。当 ghkfast() 用于 [R] ml 或 [M-5] optimize() 的似然评估器且每个观测使用的模拟点较少时，此选项可能很有用。在此情况下，枢轴化可能在使用有限差分计算数值二阶导数（用于牛顿–拉夫森技术）时导致不连续性，从而导致非正定黑森矩阵。

此外，对于序列 "halton"、"hammersley" 和 "random"，ghkfast() 将使用广义 Halton 序列 "ghalton"。广义 Halton 序列与 Halton 序列具有相同的均匀覆盖性（低差异），并额外添加了一个伪随机均匀分量。因此，"ghalton" 序列类似于 "random" 序列，如果您希望复制相同的点集，应在使用前设置随机数种子；请参见 [M-5] runiform()。





## 符合性

所有初始化函数的输入均为 1 × 1，输出为 1 × 1 或空，所有查询函数的输入均为任意类型（transmorphic）且输出为 1 × 1，但以下除外：

```
ghkfast_init(n, npts, dim, method):
    input:
        n:      1 × 1
        npts:   1 × 1
        dim:    1 × 1
        method: 1 × 1
    output:
        result:  transmorphic
```

```
ghkfast_query_pointset_i(S, i):
    input:
        S:  transmorphic
        i:  1 × 1
    output:
        result:  npts × dim
```

```
ghkfast(S, X, V):
    input:
        S:  transmorphic
        X:  n × dim
        V:  dim × dim (symmetric, positive definite)
    output:
        result:  n × 1
```

```
ghkfast(S, X, V, dfdx, dfdy):
    input:
        S:  transmorphic
        X:  n × dim
        V:  dim × dim (symmetric, positive definite)
    output:
        result:  n × 1
        dfdx:  n × dim
        dfdy:  n × (dim + 1)/2
```

```
ghkfast_i(S, X, V, i, dfdx, dfdy):
    input:
        S:  transmorphic
        X:  n × dim or 1 × dim
        V:  dim × dim (symmetric, positive definite)
        i:  1 × 1 (1 ≤ i ≤ n)
    output:
        result:  n × 1
        dfdx:  1 × dim
        dfdy:  1 × dim(dim + 1)/2
```

## 诊断

如果维度 dim 大于 20，ghkfast_init(n, npts, dim, method) 将中止并报错。

ghkfast(S, X, V, ...) 和 ghkfast_i(S, X, V, i, ...) 要求 V 为对称且正定。如果 V 不是正定的，则返回的向量（标量）将填充缺失值。

## 另请参见

- [M-5] ghk() — Geweke-Hajivassiliou-Keane (GHK) 多元正态模拟器
- [M-5] halton() — 生成 Halton 或 Hammersley 集
- [M-4] statistical — 统计函数

## [M-5] gschurd() — 广义 Schur 分解

### 语法

```
void    gschurd(A, B, T, R, U, V, w, b)
void    _gschurd(A, B, U, V, w, b)
void    gschurdgroupy(A, B, f, T, R, U, V, w, b, m)
void    _gschurdgroupy(A, B, f, U, V, w, b, m)
```

### 描述

gschurd(A, B, T, R, U, V, w, b) 计算两个方形数值矩阵 A 和 B 的广义 Schur 分解及广义特征值。分解返回在 Schur 形式矩阵 T、上三角矩阵 R 以及正交（酉）矩阵 U' 和 V 中。广义特征值返回在复向量 w 和 b 中。

gschurdgroupy(A, B, f, T, R, U, V, w, b, m) 计算两个方形数值矩阵 A 和 B 的广义 Schur 分解及广义特征值，并根据每个广义特征值是否满足条件对结果进行分组。f 是指向实现每个广义特征值条件的函数的指针，如下文所述。条件为真的广义特征值的数量返回在 m 中。

_gschurd() 与 gschurd() 相同，区别在于它将 T 返回在 A 中，将 R 返回在 B 中。

_gschurdgroupy() 与 gschurdgroupy() 相同，区别在于它将 T 返回在 A 中，将 R 返回在 B 中。

_gschurd_la() 和 _gschurdgroupy_la() 是用于实现上述函数的 LAPACK 例程的接口；参见 [M-1] LAPACK。不建议直接使用它们。

### 注释

注释按以下标题呈现：
广义 Schur 分解
分组结果

### 广义 Schur 分解

一对方形数值矩阵 A 和 B 的广义 Schur 分解可写为

```
U' × A × V = T
U' × B × V = R
```

其中 T 为 Schur 形式，R 为上三角矩阵，且如果 A 和 B 为实数，则 U 和 V 为正交矩阵；如果 A 或 B 为复数，则 U 和 V 为酉矩阵。复向量 w 和 b 包含广义特征值。

如果 A 和 B 为实数，T 为实 Schur 形式且 R 为实上三角矩阵。如果 A 或 B 为复数，T 为复 Schur 形式且 R 为复上三角矩阵。

在以下示例中，我们定义 A 和 B，获取广义 Schur 分解，并列出 T 和 R。

```
: A = ( 6, 2, 8, -1\-3, -4, -6, 4\0, 8, 4, 1\-8, -7, -3, 5)
: B = ( 8, 0, -6, -1\-6, -2, -6, -1\-7, -6, -2, -6\1, -7, 9, 2)
: gschurd(A, B, Tr=, R=, U=, V=, w=, b=)
: T
```

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 12.99319398 | 1.746927947 | 3.931212285 | -10.91622337 |
| 2 | 0 | .0140166016 | 6.153666902 | 1.908836595 |
| 3 | 0 | -4.362999645 | 1.849905717 | -2.998194791 |
| 4 | 0 | 0 | 0 | -5.527285433 |

: R

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 4.406836593 | 6.869534063 | -1.840892081 | 1.740906311 |
| 2 | 0 | 13.88730687 | 0 | -6.995556735 |
| 3 | 0 | 0 | 0 | -4.689386723 |
| 4 | 0 | 0 | 9.409495218 | 9.453096732 |

: w

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 12.9931394 | .409611804+1.834883541i | .024799819-1.110924653i | -5.52728543 |

: b

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 4.406836593 | 4.145676341 | .2509986829 | 9.453080732 |

广义特征值可通过键入以下命令获取

```
: w./b
```

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 2.94840508 | .098804579+-0.442601735i | .098804579-0.442601735i | -.594662287 |

### 分组结果

gschurdgroupy() 重新排序广义 Schur 分解，使选定的一组广义特征值出现在 w 和 b 的主块中。它还相应地重新排序广义 Schur 形式 T、R 以及正交（酉）矩阵 U 和 V。

我们必须向 gschurdgroupy() 传递一个指向实现我们标准的函数的指针。该函数必须接受两个参数，一个复标量和一个实标量，以便它可以接收一个广义特征值，并且必须返回实值 0 以表示拒绝，返回非零实值以表示选择。

在以下示例中，我们使用 gschurdgroupy() 将有限、实数的广义特征值放在前面。gschurdgroupy() 的一个参数是指向函数 onlyreal() 的指针，该函数接受两个参数，一个复标量和一个实标量，它们定义一个广义特征值。如果广义特征值是有限且实数的，onlyreal() 返回 1；否则返回 0。

```
: real scalar onlyreal(complex scalar w, real scalar b)
> {
>     if (w==0) return(0)
>     if (Im(w)/b==0) return(1)
>     return(0)
> }
: gschurdgroupy(A, B, &onlyreal(), T=, R=, U=, V=, w=, b=, m=.)
```

我们得到

: T

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 12.99313938 | 8.19798168 | 6.285710813 | 5.563547054 |
| 2 | 0 | -5.952366071 | -1.473533834 | 2.750066482 |
| 3 | 0 | 0 | -2.015830885 | 3.892051743 |
| 4 | 0 | 0 | 6.337230739 | 1.752690714 |

: R

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 4.406836593 | 2.267479575 | -6.745927817 | 1.720793701 |
| 2 | 0 | 10.18086202 | -2.253089622 | 5.74882307 |
| 3 | 0 | 0 | -12.8704891 | 0 |
| 4 | 0 | 0 | 0 | 9.652818299 |

: w

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 12.9931394 | -5.95236607 | .36499234+1.63500766i | .36499234-1.63500766i |

: b

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 4.406836593 | 10.18086202 | 3.694083258 | 3.694083258 |

: w/b

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 2.94840508 | -.584662287 | .098804679+ .442601735i | .098804579- .442601735i |

m 包含实广义特征值的数量

```
: m
2
```

## 符合性

gschurd(A, B, T, R, U, V, w, b):

- 输入：
  - A: n x n
  - B: n x n

- 输出：
  - T: n x n
  - R: n x n
  - U: n x n
  - V: n x n
  - w: 1 x n
  - b: 1 x n

_gschurd(A, B, U, V, w, b):

- 输入：
  - A: n x n
  - B: n x n

- 输出：
  - A: n x n
  - B: n x n
  - U: n x n
  - V: n x n
  - w: 1 x n
  - b: 1 x n

gschurdgroupy(A, B, f, T, R, U, V, w, b, m):

- 输入：
  - A: n x n
  - B: n x n
  - f: 1 x 1

- 输出：
  - T: n x n
  - R: n x n
  - U: n x n
  - V: n x n
  - w: 1 x n
  - b: 1 x n
  - m: 1 x 1

```
_gschurdgroupy(A, B, f, U, V, w, b, m):
  input:
    A:   n x n
    B:   n x n
    f:   1 x 1
  output:
    A:   n x n
    B:   n x n
    U:   n x n
    V:   n x n
    w:   1 x n
    b:   1 x n
    m:   1 x 1
```

## 诊断

如果 A 或 B 是视图，_gschurd() 和 _gschurdgroupy() 将中止并报错。

如果 A 或 B 包含缺失值，gschurd()、_gschurd()、gschurdgroupy() 和 _gschurdgroupy() 将返回缺失结果。

## 另请参见

- [M-1] LAPACK — LAPACK 线性代数例程
- [M-5] ghessenbergd() — 广义 Hessenberg 分解
- [M-5] geigensystem() — 广义特征向量和特征值
- [M-4] matrix — 矩阵函数





## [M-5] halton() — 生成 Halton 或 Hammersley 集合

### 语法

```
real matrix  halton(real scalar n, real scalar d)
real matrix  halton(real scalar n, real scalar d, real scalar start)
real matrix  halton(real scalar n, real scalar d, real scalar start,
real scalar hammersley)
void         _halton(real matrix x)
void         _halton(real matrix x, real scalar start)
void         _halton(real matrix x, real scalar start,
real scalar hammersley)
real colvector ghalton(real scalar n, real scalar base, real scalar u)
```

### 描述

halton(n, d) 返回一个 n × d 矩阵，包含长度为 n、维度为 d 的 Halton 集合。
halton(n, d, start) 作用相同，但返回矩阵的第一行包含从索引 start 开始的序列。默认值为 start = 1。
halton(n, d, start, hammersley)，当 hammersley ≠ 0 时，返回一个长度为 n、维度为 d 的 Hammersley 集合，返回矩阵的第一行包含从索引 start 开始的序列。
_halton() 修改 n × d 矩阵 x，使其包含长度为 n、维度为 d 的 Halton 集合。
_halton(x, start) 作用相同，但返回矩阵的第一行包含从索引 start 开始的序列。默认值为 start = 1。
_halton(x, start, hammersley)，当 hammersley ≠ 0 时，返回一个长度为 n、维度为 d 的 Hammersley 集合，返回矩阵的第一行包含从索引 start 开始的序列。
ghalton(n, base, u) 返回一个 n × 1 向量，包含使用基 base 并从标量 0 ≤ u < 1 开始的（广义）Halton 序列。对于 u = 0，生成标准 Halton 序列。如果 u 服从 (0, 1) 的均匀分布，则生成随机化 Halton 序列。

### 注释

Halton 序列由前 d 个素数生成，通常在 d 维单位立方体上的覆盖比由伪均匀随机数生成的序列更均匀。但是，基于大素数（d > 10）的 Halton 序列可能高度相关，其覆盖可能比伪随机均匀序列更差。
Hammersley 集合在第一维包含序列 (2 * i − 1)/(2 * n)，i = 1, ..., n，并在维度 2, ..., d 中包含 Halton 序列。
halton() 修改 x，可在重复调用以分块生成长序列时使用。在此，在调用之间使用 start = start + rows(x) 更新起始索引。
ghalton() 使用基 base（最好是素数），并使用 0 <= u < 1 作为起始值生成 Halton 序列。如果 u 服从 (0,1) 的均匀分布，则该序列为随机化 Halton 序列。对于 u = 0，该序列为标准 Halton 序列。可以通过使用 ghalton() 并将前一次调用返回的向量中的最后一个值作为 u 来生成序列块。例如，

```
x = J(n,1,0)
for (i=1; i<=k; i++) {
    x[.,i] = ghalton(n, base, x[n])
}
...
```

### 维度一致性

halton(n, d, start, hammersley):
输入:
n: 1 x 1
d: 1 x 1
start: 1 x 1 (可选)
hammersley: 1 x 1 (可选)
输出:
result: n x d

_halton(x, start, hammersley):
输入:
x: n x d
start: 1 x 1 (可选)
hammersley: 1 x 1 (可选)
输出:
x: n x d

ghalton(n, base, u):
输入:
n: 1 x 1
base: 1 x 1
u: 1 x 1
输出:
result: n x 1

### 诊断

最大维度 d 为 20。标量索引 start 必须是正整数，且标量 u 必须满足 0 <= u < 1。

约翰·亨利·哈尔顿（John Henry Halton，1931– ）出生于比利时布鲁塞尔。他在剑桥大学学习数学和物理学，随后在牛津大学深造，师从 J. M. Hammersley 攻读博士学位。他的职业生涯涉及英国和美国的政府、工业和学术界职位，主要担任威斯康星大学麦迪逊分校和北卡罗来纳大学教堂山分校的计算机科学教授。哈尔顿的工作源于纯数学、理论物理、统计学、概率论和工程领域的问题，并促成了组合、概率和几何性质算法的设计与严格分析。其工作涵盖随机变量之间统计关系的检验、润滑水动力学理论、旅行售货员问题的概率性质，以及蒙特卡洛方法的大多数理论方面，包括伪随机和准随机序列及集合的理论与应用。

约翰·迈克尔·哈默斯利（John Michael Hammersley，1920–2004）出生于苏格兰邓巴顿郡的赫伦斯堡。他在剑桥大学的数学学习期间穿插服役于皇家炮兵团。哈默斯利为使用雷达预测敌机飞行路径做出了贡献，并晋升为少校。毕业后，他移居牛津，其研究涵盖数学和统计学的多个领域。哈默斯利最著名的成就是在空间无序（尤其是渗流模型）和随机过程的研究方面。他是蒙特卡洛方法的先驱，并是一部重要早期专著（Hammersley and Handscomb 1964）的首席作者。哈默斯利为英国数学教学改革做出了贡献，强调解决具体问题的价值。他当选为皇家学会会员。

### 参考文献

- Grimmet, G., and D. Welsh. 2007. 约翰·迈克尔·哈默斯利：1920 年 3 月 21 日–2004 年 5 月 2 日. 皇家学会会员传记回忆录 53: 163–183.

- Hammersley, J. M., and D. C. Handscomb. 1964. 蒙特卡洛方法. 伦敦：Methuen.

### 另请参见

- [M-4] mathematical — 重要数学函数

## [M-5] hash1() — Jenkins' 逐字节哈希函数

### 语法

```
real scalar hash1(x [, n [, byteorder]])
```

where

- `x`: 除 `struct` 外的任何类型，任何维度。
- `n`: 实标量；`1 <= n <= 2,147,483,647` 或 .（缺失值）。可选；默认值为 .（缺失值）。
- `byteorder`: 实标量；1（HILO），2（LOHI），.（缺失值，自然字节序）。可选；默认值为 .（缺失值）。

### 描述

hash1(x) 返回基于 x 的字节计算的 Jenkins 逐字节哈希值；0 <= hash1(x) <= 4,294,967,295。
hash1(x, n) 返回缩放至 1 <= hash1(x, n) <= n 的 Jenkins 逐字节哈希值，假设 n 不为缺失值。hash1(x, .) 等效于 hash1(x)。
hash1(x, n, byteorder) 在 x 的字节按 HILO 计算机（byteorder = 1）或 LOHI 计算机（byteorder = 2）或本计算机（byteorder > .）上的顺序排列后，返回 hash1(x, n)。有关字节序的定义，请参见 [M-5] byteorder()。

在所有情况下，hash1() 返回的值均为整数。

### 注释

使用计算机的自然字节序计算速度显著更快。参数 `byteorder` 主要用于那些罕见的、需要在不同计算机上计算相同哈希值的情况，在 hash1() 中这主要用于测试。由于 hash1() 是一种逐字节方法，不足以用于构建数字签名。它足以用于构建哈希表；请参见 [M-5] `asarray()`，在这种情况下，字节序无关紧要。另请注意，由于字符串在所有计算机上的顺序相同，因此当 `x` 为字符串时，`byteorder` 的值无关紧要。

例如：

```
: hash1("this"), hash1("this", ., 1), hash1("this", ., 2)

      1             2             3
  +---------------------------------------------+
1 |  2385389520   2385389520   2385389520  |
  +---------------------------------------------+
```

```
: hash1(15), hash1(15, ., 1), hash1(15, ., 2)

      1             2             3
  +---------------------------------------------+
1 |  463405819   3338064604   463405819  |
  +---------------------------------------------+
```

运行此示例的计算机显然是 _字节序_ 2，即 LOHI，或最低有效字节优先。

在 Mata 上下文中，hash1() 的两参数形式最为有用。在这种形式中，完整结果映射到 [1,n]：

```
hash(x, n) = floor((hash(x) /4294967295)*n) + 1
```

例如，

```
: hash1("this", 10)
  6
: hash1(15, 10)
  2
```

hash(x, 10) 的结果可直接用于索引一个 10 × 1 数组。

### 维度一致性

```
hash1(x, n, byteorder):
        x:      r × c
        n:      1 × 1         (可选)
byteorder:  1 × 1         (可选)
    result: 1 × 1
```

### 诊断

无。

请注意，hash1(x[., .]) 永远不会返回缺失结果，即使 r 是缺失值或包含缺失值。在缺失值情况下，哈希值是针对缺失值计算的。另请注意，x 可以是向量或矩阵，在这种情况下，结果是按行对齐的元素上计算的，就好像它们是单个元素一样。因此 hash1("a", "b") == hash1("ab")。

### 参考文献

- Jenkins, B. 1997. Dr. Dobb's Journal. 算法小巷：哈希函数. http://www.ddj.com/184410284.

- 未知. 用于哈希表查找的哈希函数. http://www.burtleburtle.net/bob/hash/doobs.html.

### 另请参见

- [M-5] asarray() — 关联数组

- [M-4] programming — 编程函数





## [M-5] hessenbergd() — Hessenberg 分解

### 语法

```
void hessenbergd(numeric matrix A, H, Q)
void _hessenbergd(numeric matrix A, Q)
```

### 描述

hessenbergd(A, H, Q) 计算方形数值矩阵 A 的 Hessenberg 分解，将上 Hessenberg 形式矩阵返回在 H 中，将正交（酉）矩阵返回在 Q 中。如果 A 是实数，则 Q 是正交的；如果 A 是复数，则 Q 是酉的。

_hessenbergd(A, Q) 与 hessenbergd() 的作用相同，只不过它将 H 返回在 A 中。

_hessenbergd_la(A) 是用于实现上述函数的 LAPACK 例程的接口；参见 [M-1] LAPACK。不建议直接使用它。

### 注释

矩阵 A 的 Hessenberg 分解可以表示为

Q' × A × Q = H

其中 H 是上 Hessenberg 矩阵；如果 A 是实数，Q 是正交的；如果 A 是复数，Q 是酉的。

如果矩阵 H 在其第一副对角线以下的所有元素均为零，则称 H 为上 Hessenberg 形式。例如，一个 5 × 5 的上 Hessenberg 矩阵如下所示

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | x | x | x | x | x |
| 2 | x | x | x | x | x |
| 3 | 0 | x | x | x | x |
| 4 | 0 | 0 | x | x | x |
| 5 | 0 | 0 | 0 | x | x |

例如，

```
: A
```

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 3 | 2 | 1 | -2 | -5 |
| 2 | 4 | 2 | 1 | 0 | 3 |
| 3 | 4 | 4 | 0 | 1 | -1 |
| 4 | 5 | 6 | 7 | -2 | 4 |
| 5 | 6 | 7 | 1 | 2 | -1 |

```
: hessenbergd(A, H=, Q=.)
```

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 3 | 2.903464745 | -.552977683 | -4.78764119 | -1.630565451 |
| 2 | -9.643650761 | 7.806451613 | 2.878001785 | 5.1085876 | 5.580422694 |
| 3 | 0 | -3.454023979 | -6.119229633 | -2.947200215 | 1.467932097 |
| 4 | 0 | 0 | 1.404136248 | -1.718528365 | -.9870601984 |
| 5 | 0 | 0 | 0 | -2.665126952 | -.771936536 |

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 1 | -.414780677 | 0 | -.404776856 | 0 |
| 2 | 0 | -.414780677 | -.0368006164 | -.404776856 | -.8140997488 |
| 3 | 0 | -.414780677 | -.4871239484 | -.5692309155 | .5163752637 |
| 4 | 0 | -.5194756474 | -.8096135604 | -.0748449196 | .2647771074 |
| 5 | 0 | -.6221710168 | -.3253849235 | -.7117092905 | -.0221645595 |

许多应用程序在寻找具有更多结构的另一种分解的过程中使用 Hessenberg 分解。

### 维度一致性

```
hessenbergd(A, H, Q):
input:
A: n x n
output:
H: n x n
Q: n x n

_hessenbergd(A, Q):
input:
A: n x n
output:
A: n x n
Q: n x n
```

### 诊断

如果 A 是视图，_hessenbergd() 会中止并报错。

如果 A 包含缺失值，hessenbergd() 和 _hessenbergd() 将返回缺失结果。

卡尔·阿道夫·希森贝格（Karl Adolf Hessenberg，1904–1959）出生于德国法兰克福。他是一名电气工程师，获得达姆施塔特技术大学的学位。他于 1942 年获批的博士论文研究线性方程组的特征值和特征解计算。在同期工作中，他引入了如今称为希森贝格矩阵的概念。数学家格哈德·希森贝格是他的近亲。

### 另请参见

- [M-1] LAPACK — LAPACK 线性代数例程
- [M-5] schurd() — Schur 分解
- [M-4] matrix — 矩阵函数

## [M-5] Hilbert() — Hilbert 矩阵

### 语法

```
real matrix Hilbert(real scalar n)
real matrix invHilbert(real scalar n)
```

### 描述

Hilbert(n) 返回 n × n Hilbert 矩阵，定义为元素 Hij = 1/(i+j - 1) 的矩阵 H。invHilbert(n) 返回 n × n Hilbert 矩阵的逆矩阵，定义为元素 (-1)^(i+j-1) × comb(n+i-1, n-j) × comb(n+j-1, n-i) × comb(i+j-2, i-1)^2 的矩阵。

### 注释

Hilbert(n) 和 invHilbert(n) 用于测试 Mata。Hilbert 矩阵以条件数差而臭名昭著。前五个 Hilbert 矩阵的行列式分别为 1、1/12、1/2160、1/6048000 和 1/266716800000。

### 维度一致性

Hilbert(n), invHilbert(n):
n: 1 × 1
result: trunc(n) × trunc(n)

### 诊断

无。

> 大卫·希尔伯特（David Hilbert，1862–1943）出生于普鲁士柯尼斯堡附近（现俄罗斯加里宁格勒），并在当地大学学习数学。他于 1886 至 1895 年加入该校教职，随后迁往哥廷根，尽管收到诱人的迁校邀请，他仍留在那里。希尔伯特是他那个时代最杰出的数学家之一，在不变量理论、代数数论、几何基础、泛函分析、积分方程和变分法等多个领域产出了重要成果。1900 年，他在巴黎第二届国际数学家大会上的演讲中提出了 23 个关键问题，这些问题至今仍在影响研究方向（Hilbert 1902）。希尔伯特最著名的贡献是希尔伯特空间的概念。他关于如今称为 Hilbert 矩阵的工作发表于 1894 年。

### 参考文献

Choi, M.-D. 1983. 关于 Hilbert 矩阵的技巧与陷阱。《美国数学月刊》90: 301–312.

Hilbert, D. 1894. 关于 Legendre 多项式理论的贡献。《Acta Mathematica》18: 155–159.

——. 1902. 数学问题。《美国数学学会公报》8: 437–479.

Reid, C. 1970. 《希尔伯特》. Berlin: Springer.

### 另请参见

[M-4] standard — 创建标准矩阵的函数

## [M-5] I() — 单位矩阵

### 语法

```
real matrix  I(real scalar n)
real matrix  I(real scalar m, real scalar n)
```

### 描述

I(n) 返回 n × n 单位矩阵。
I(m, n) 返回一个 m × n 矩阵，其主对角线上的元素为 1，其余元素为 0。

### 注释

I() 必须大写输入。

### 维度一致性

```
I(n):
n:        1 × 1
result:   n × n

I(m, n):
m:        1 × 1
n:        1 × 1
result:   m × n
```

### 诊断

如果 n 小于 0 或为缺失值，I(n) 会中止并报错。n 被解释为 trunc(n)。
如果 m 或 n 小于 0 或为缺失值，I(m, n) 会中止并报错。m 和 n 分别被解释为 trunc(m) 和 trunc(n)。

### 另请参见

[M-4] standard — 创建标准矩阵的函数

## [M-5] inbase() — 进制转换

### 语法

```
string matrix inbase(real scalar base, real matrix x [, real scalar fdigits [, err]])
real matrix frombase(real scalar base, string matrix s)
```

### 描述

inbase(base, x) 返回一个字符串矩阵，包含 x 以指定进制表示的值。
inbase(base, x, fdigits) 作用相同；fdigits 指定当 x 具有小数部分时，返回结果中小数点右侧出现的最大位数。inbase(base, x) 等价于 inbase(base, x, 8)。
inbase(base, x, fdigits, err) 与 inbase(base, x, fdigits) 相同，只不过它在 err 中返回 x 与转换结果之间的差值。
x = frombase(base, s) 是 s = inbase(base, x) 的逆运算。它将进制数 s 作为数值返回。我们很想说“作为十进制数值”，但这并不完全准确。它以实数形式返回结果，即 IEEE 二进制双精度浮点数，在显示时以十进制显示。

### 注释

注释按以下标题呈现：
正整数
负整数
具有非零小数部分的数
函数的用法

### 正整数

inbase(2, 1691) 是 11010010111；即，十进制的 1691 等于二进制的 11010010111。frombase(2, "11010010111") 是 1691。
inbase(3, 1691) 是 2022122；即，十进制的 1691 等于三进制的 2022122。frombase(3, "2022122") 是 1691。
inbase(16, 1691) 是 69b；即，十进制的 1691 等于十六进制的 69b。frombase(16, "69b") 是 1691。（十六进制数字为 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f。）
inbase(62, 1691) 是 rh；即，十进制的 1691 等于六十二进制的 rh。frombase(62, "rh") 是 1691。（六十二进制数字为 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, ..., z, A, B, ..., Z。）
不同进制的整数之间存在一一对应关系。转换误差始终为零。

### 负整数

负整数与正整数无不同。例如，inbase(2, -1691) 是 -1101001011；即，十进制的 -1691 等于二进制的 -1101001101。frombase(2, "-1101001101") 是 -1691。

转换误差始终为零。

### 具有非零小数部分的数

inbase(2, 3.5) 是 11.1；即，十进制的 3.5 等于二进制的 11.1。frombase(2, "11.1") 是 3.5。

inbase(3, 3.5) 是 10.1111111。

inbase(3, 3.5, 20) 是 10.111111111111111111。

inbase(3, 3.5, 30) 是 10.1111111111111111111111111111。

因此，十进制的 3.5 等于三进制的 1.111...。三进制中没有一半的精确表示。上述三次转换的误差分别为 .0000762079、1.433399e-10 和 2.45650e-15。如果编写 inbase(3, 3.5, digits, err)，这些值将作为 err 返回。

frombase(3, "10.1111111") 是 3.499923792。

frombase(3, "10.111111111111111111") 是 3.4999999998566。

frombase(3, "10.1111111111111111111111111111") 是 3.4999999999999734。

inbase(16, 3.5) 是 3.8；即，十进制的 3.5 等于十六进制的 3.8。误差为零。frombase(16, "3.8") 是 3.5。

inbase(62, 3.5) 是 3.v；即，十进制的 3.5 等于六十二进制的 3.v。frombase(62, "3.v") 是 3.5。

误差为零。

在 inbase(base, x, digits) 中，digits 指定小数点右侧出现的最大位数。digits 必须大于或等于 1。无论 digits 的值如何，inbase(16, 3.5, digits) 都将是 3.8，因为更多位数是不必要的。

在 inbase(base, x, digits, err) 中返回的误差可能是一种低估。例如，inbase(16, .1, 14, err) 是 0.19999999999999a，且返回的 err 为 0，尽管十进制的 0.1 在十六进制中没有有限位数的表示。这是因为您在调用中指定的 .1 实际上并不是十进制的 0.1。您使用的计算机是二进制的，它将您输入的 .1 转换为

```
0.00011001100110011001100110011001100110011001100110011010 base 2
```

然后才调用 inbase()。0.19999999999999a 是该数在十六进制中的精确表示。





## Use of the functions

这些函数主要用于教学，尤其是关于舍入误差的来源和避免；参见 Gould (2006)。

这些函数在处理整数参数时也可用于数据处理。假设你有一个包含 10 位识别号码的数据集。你希望记录这 10 位数字，但更紧凑一些。你可以将数字转换为 62 进制。最大的 10 位 ID 号码是 9999999999，即 62 进制下的 9t8KYOz。你可以使用 inbase() 将 10 个数字记录在一个六字符字符串中。如果你需要还原原始数字，可以使用 frombase()。

以类似的方式，Stata 内部使用 36 进制来命名临时文件，这在文件名限制为八个字符时很重要。36 进制允许 Stata 生成多达 2,821,109,907,455 个文件名，之后才会出现文件名重复。

## Conformability

```
inbase(base, x, fdigits, err):

input:
    base:    1 × 1
    x:       r × c
    fdigits: 1 × 1   (optional)
output:
    err:     r × c   (optional)
result:
    r × c
```

```
frombase(base, s):
base:    1 × 1
s:       r × c
result:  r × c
```

## Diagnostics

inbase()/frombase() 用于编码/解码结果的数字如下

| 0 0 | 10 a | 20 k | 30 u | 40 E | 50 O | 60 Y |
| 1 1 | 11 b | 21 l | 31 v | 41 F | 51 P | 61 Z |
| 2 2 | 12 c | 22 m | 32 w | 42 G | 52 Q | |
| 3 3 | 13 d | 23 n | 33 x | 43 H | 53 R | |
| 4 4 | 14 e | 24 o | 34 y | 44 I | 54 S | |
| 5 5 | 15 f | 25 p | 35 z | 45 J | 55 T | |
| 6 6 | 16 g | 26 q | 36 A | 46 K | 56 U | |
| 7 7 | 17 h | 27 r | 37 B | 47 L | 57 V | |
| 8 8 | 18 i | 28 s | 38 C | 48 M | 58 W | |
| 9 9 | 19 j | 29 t | 39 D | 49 N | 59 X | |

当 base <= 36 时，frombase() 将 A、B、C、…… 视为 a、b、c、……。

inbase(base, x, fdigits, err) 如果 base < 2、base > 62、base 不是整数或 x 为缺失值，则返回 `.`（缺失值）。如果 fdigits 小于 1 或 fdigits 为缺失值，则结果与指定 fdigits = 8 相同。

frombase(base, s) 如果 base < 2、base > 62、base 不是整数或 s 为缺失值，则返回 `.`（缺失值）；如果 s 不是有效的基数数字，或 s 的转换值的绝对值大于 8.988e+307，则返回 `.`（缺失值）。

## Reference

Gould, W. W. 2006. Mata Matters: Precision. Stata Journal 6: 550–560.

## Also see

- [M-4] 数学 — 重要的数学函数

## Title

## [M-5] indexnot() — 查找列表中不存在的字符

### Syntax

real matrix indexnot(string matrix s1, string matrix s2)

### Description

indexnot(s1, s2) 返回 s1 中第一个不在 s2 中出现的字符的位置，如果 s1 的所有字符都在 s2 中找到，则返回 0。

### Conformability

```
indexnot(s1, s2):
s1: r1 x c1
s2: r2 x c2, s1 and s2 r-conformable
result: max(r1,r2) x max(c1,c2)
```

### Diagnostics

indexnot(s1, s2) 如果 s1 的所有字符都在 s2 中找到，则返回 0。

### Also see

[M-4] 字符串 — 字符串操作函数

## [M-5] invorder() — 排列向量操作

### Syntax

```
real vector invorder(real vector p)
real vector reorder(real vector p)
```

其中 p 被假定为排列向量。

### Description

invorder(p) 返回撤销 p 执行的排列的排列向量。
reorder(p) 返回与 p 执行的排列相反的排列向量。

### Remarks

参见 [M-1] 排列 以了解排列向量的描述。总结如下，

- 1. 排列向量 p 用于置换矩阵 X 的行或列：r x c。

  - 如果 p 用于置换 X 的行，则置换后的 X 通过 Y = X[p, .] 得到。
  - 如果 p 用于置换 X 的列，则置换后的 X 通过 Y = X[., p] 得到。

- 2. 如果 p 用于置换 X 的行，则称为行排列向量。行排列向量是 r x 1 列向量。

- 3. 如果 p 用于置换 X 的列，则称为列排列向量。列排列向量是 1 x c 行向量。

- 4. 行排列向量包含 1 到 r 的整数排列。

- 5. 列排列向量包含 1 到 c 的整数排列。

假设 p 是行排列向量，因此

```
Y = X[p, .]
```

invorder(p) 返回撤销 p 的行排列向量：

```
X = Y[invorder(p), .]
```

即，使用 [M-1] 排列 的矩阵表示法，

```
Y = PX implies X = P^-1 y
```

如果 p 是与排列矩阵 P 对应的排列向量，则 invorder(p) 是与排列矩阵 P^-1 对应的排列向量。

reorder(p) 返回反转 p 顺序的排列向量。例如，假设行排列向量 p 将 X 的行置换，使对角线元素按升序排列。那么 reorder(p) 将把 X 的行置换，使对角线元素按降序排列。

### Conformability

```
invorder(p), reorder(p):
p: r x 1 or 1 x c
result: r x 1 or 1 x c
```

### Diagnostics

当 p 不是排列向量时，invorder(p) 和 reorder(p) 可能会因错误中止或产生无意义的结果。

### Also see

- [M-1] 排列 — 关于排列矩阵和向量的补充
- [M-4] 操作 — 矩阵操作

## [M-5] invsym() — 对称实矩阵求逆

### Syntax

```
real matrix  invsym(real matrix A)
real matrix  invsym(real matrix A, real vector order)

void         _invsym(real matrix A)
void         _invsym(real matrix A, real vector order)
```

### Description

invsym(A) 返回实对称正定矩阵 A 的广义逆。

invsym(A, order) 执行相同操作，但允许你指定哪些列首先被扫除。

_invsym(A) 和 _invsym(A, order) 与 invsym(A) 和 invsym(A, order) 执行相同操作，只是 A 被广义逆结果替换，而不是返回结果。_invsym() 比 invsym() 使用更少内存。

invsym() 和 _invsym() 是 Stata 用于计算对称矩阵逆的例程。

另请参见 [M-5] luinv()、[M-5] qrinv() 和 [M-5] pinv()，用于一般矩阵求逆。

### Remarks

注释按以下标题呈现：

- 广义逆的定义
- 指定列被删除的顺序
- 确定秩，或计算被删除列的数量
- 提取线性相关性

### Definition of generalized inverse

当矩阵满秩且正定时，广义逆等于逆，即，假设 A 是 n x n，

```
invsym(A)*A = A*invsym(A) = I(n)
```

或者，至少上述限制在舍入误差范围内成立。当 A 不是满秩时，广义逆 invsym() 满足（忽略舍入误差）

```
A*invsym(A)*A = A
```

```
invsym(A)*A*invsym(A) = invsym(A)
```

在广义情况下，有无数个逆矩阵可以满足上述限制。invsym() 选择的是将整个列（因此也包括行）设置为 0 的那个，从而将 A 视为降维。选择哪些列（行）是基于最小化舍入误差来确定的。

在上面，我们谈论得好像确定矩阵是否满秩是一个容易的计算。事实并非如此。由于 A 本身在制造和记录中的舍入误差，本应完全共线的列不会共线，但你仍希望 invsym() 表现得好像它们共线一样。invsym() 在做出完全共线判断时容忍少量的非共线偏差。

### Specifying the order in which columns are dropped

如果让 invsym() 自行决定，它将选择要删除（设置为 0）的列，以最小化广义逆计算的总体舍入误差。如果第 1 列和第 3 列共线，则 invsym() 将选择删除第 1 列或第 3 列。

但是，有时你希望确保某个特定列或一组列不会被删除。也许第 1 列对应回归模型的截距——如果在第 1 列和第 3 列中必须删除一个，你更希望是第 3 列。

order 参数允许你指定在广义逆计算中你希望不被删除的矩阵列。在上面的示例中，为防止第 1 列被删除，你可以编写

```
invsym(A, 1)
```

如果你希望保留第 1、5 和 10 列不被删除，你可以编写

```
invsym(A, (1,5,10))
```

指定不删除的列并不保证它们不会被删除，因为它们之间仍可能共线或可能等于常数。但是，如果可以删除任何其他列以满足你的愿望，则会删除该列。

### Determining the rank, or counting the number of dropped columns

如果某列被删除，0 将出现在相应的对角线条目上。因此，可以在 invsym() 求逆后提取原始矩阵的秩：

```
: Ainv = invsym(A)
: rank = row(Ainv)-diagcnt(Ainv)
```

参见 [M-5] diagcnt()。

### Extracting linear dependencies

线性相关性可以从 A*invsym(A) 的行中读取：

```
: A*invsym(A)
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 1 | 0 | -5.20417e-17 |
| 2 | -1 | 0 | 1 |
| 3 | 1.34441e-16 | 0 | 1 |





上文被解释为意味着

```
x1 = x1
x2 = -x1 + x3
x3 = x3
```

忽略舍入误差。

### Conformability

```
invsym(A), invsym(A, order):
    A: n x n
    order: 1 x k or k x 1, k <= n (optional)
    result: n x n
_invsym(A), _invsym(A, order):
    A: n x n
    order: 1 x k or k x 1, k <= n (optional)
    output: A: n x n
```

### Diagnostics

invsym(A), invsym(A, order), _invsym(A), 和 _invsym(A, order) 假设 A 是对称的；它们不会检查。如果 A 不是对称的，它们将其视为对称且等于其上三角。

如果 A 包含缺失值，invsym() 和 _invsym() 将返回包含缺失值的结果。

如果 A 是视图，_invsym() 会中止并报错。如果指定了 order 且包含小于 1、大于 rows(A) 或重复出现的同一值，两个函数都会因参数超出范围而中止。

如果 A 不是正定的，invsym() 和 _invsym() 将返回一个零矩阵。

### Also see

- [M-5] cholinv() — 对称正定矩阵求逆
- [M-5] luinv() — 方阵求逆
- [M-5] qrinv() — 基于 QR 分解的矩阵广义逆
- [M-5] pinv() — Moore-Penrose 伪逆
- [M-5] diag0cnt() — 计算对角线上的零
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 及获取 A 逆矩阵的函数

## [M-5] invtokens() — Concatenate string rowvector into string scalar

### Syntax

```
string scalar  invtokens(string rowvector s)
string scalar  invtokens(string rowvector s, string scalar c)
```

### Description

invtokens() 将 s 的元素用空格分隔后连接成一个字符串标量。invtokens(s) 等价于 invtokens(s, " ")。

invtokens(s, c) 将 s 的元素用 c 分隔后连接成一个字符串标量。

### Remarks

invtokens() 是 tokens() 的逆运算（参见 [M-5] tokens()）：invtokens() 返回将 s 的元素连接成空格分隔列表所得的字符串。

invtokens(s, c) 会在 s 的元素之间放置 c，即使 s 的元素为 ""。例如：

: s = ("alpha", "", "gamma", "")
: invtokens(s, "")
alpha::gamma::

要删除空元素之间的分隔符，请先使用 select()（参见 [M-5] select()）从 s 中删除空元素：

: e2 = select(s, strlen(s):>0)
: e2

| | 1 | 2 |
|---|---|---|
| 1 | alpha | gamma |

: invtokens(e2, ",")
alpha,gamma

### Conformability

```
invtokens(s, c):
    s:   1 x p
    c:   1 x 1  (optional)
result:  1 x 1
```

### Diagnostics

如果 s 是 1 x 0，invtokens(s, c) 返回 ""。

### Also see

- [M-5] token() — 从字符串中获取标记
- [M-4] string — 字符串操作函数

## [M-5] isdiagonal() — Whether matrix is diagonal

### Syntax

```
real scalar isdiagonal(numeric matrix A)
```

### Description

如果 A 在主对角线之外全为零，isdiagonal(A) 返回 1，否则返回 0。isdiagonal() 可用于实矩阵或复矩阵。

### Remarks

有关从向量或非对角矩阵创建对角矩阵，请参见 [M-5] diag()；有关将矩阵对角线提取为向量，请参见 [M-5] diagonal()。

### Conformability

```
isdiagonal(A):
A: r x c
result: 1 x 1
```

### Diagnostics

如果 A 为空，isdiagonal(A) 返回 1。

### Also see

- [M-5] diag() — 创建对角矩阵
- [M-5] diagonal() — 将对角线提取为列向量
- [M-4] utility — 矩阵实用函数

## [M-5] isfleeting() — Whether argument is temporary

### Syntax

```
real scalar isfleeting(polymorphic matrix A)
```

其中 A 是传递给您函数的参数。

### Description

如果 A 是仅为了传递给您的函数而构建的，isfleeting(A) 返回 1，否则返回 0。如果参数是短暂的，您可以更改其内容，并确信调用者不会在意甚至不会知道。

### Remarks

假设您编写了函数 myfunc(A)，它接受 A: r x c 并返回一个 r x c 矩阵。为了便于理解，我们假设 myfunc() 的代码如下

```
real matrix myfunc(real matrix A)
{
    real scalar i
    real matrix B

    B=A
    for (i=1; i<=rows(B); i++) B[i,i] = 1
    return(B)
}
```

函数 myfunc(A) 返回一个与 A 相等但对角线为 1 的矩阵。现在让我们设想 myfunc() 的使用情况。代码片段可能如下

```
...
C = A*myfunc(D)*C
...
```

这里 D 被传递给 myfunc()，参数 D 被认为不是短暂的。现在考虑另一个代码片段：

```
...
D = A*myfunc(D+E)*D
...
```

在此代码片段中，传递给 myfunc() 的参数是 D+E，该参数是短暂的。它之所以是短暂的，是因为它仅为了传递给 myfunc() 而构建，一旦 myfunc() 结束，包含 D+E 的矩阵将被丢弃。

短暂的参数可以重复使用以节省内存。

仔细查看 myfunc() 的代码。它会复制传递给它的矩阵。这样做是为了避免损坏传递给它的矩阵。但是，如果接收到的参数是短暂的，则不需要进行此复制，因为损坏本会被丢弃的东西无关紧要。如果我们没有进行复制，本可以节省计算机时间和内存。函数 myfunc() 可以重新编码为

```
real matrix myfunc(real matrix A)
{
    real scalar i
    real matrix B

    if (isfleeting(A)) {
        for (i=1; i<=rows(A); i++) A[i,i] = 1
        return(A)
    }

    B=A
    for (i=1; i<=rows(B); i++) B[i,i] = 1
    return(B)
}
```

这里我们为短暂和非短暂情况编写了单独的代码。这并非总是必要。我们可以在此使用指针来合并两个代码块：

```
real matrix myfunc(real matrix A)
{
    real scalar i
    real matrix B
    pointer scalar p

    if (isfleeting(A)) p = &\A
    else {
        B = A
        p = &B
    }

    for (i=1; i<=rows(*p); i++) (*p)[i,i] = 1
    return(*p)
}
```

许多官方库函数有两种形式：_foo(A, ...)，它用计算结果替换 A；以及 foo(A, ...)，它返回结果并保持 A 不变。foo() 的代码总是如下

```
function foo(A, ...)
{
    matrix B

    if (isfleeting(A)) {
        _foo(A, ...)
        return(A)
    }
    _foo(B=A, ...)
    return(B)
}
```

这使得函数 foo() 效率极高。如果 foo() 用临时参数调用——即调用者不知情且可被修改的参数——则永远不会创建矩阵的额外副本。

### Conformability

```
isfleeting(A):
A: r × c
result: 1 × 1
```

### Diagnostics

如果 A 是短暂的且不是视图，isfleeting(A) 返回 1。如果 A 不是其出现所在函数的参数，则返回值不确定，因此在交互式使用时 isfleeting() 的值也不确定。

### Also see

- [M-4] programming — 编程函数

## [M-5] isreal() — Storage type of matrix

### Syntax

```
real scalar isreal(transmorphic matrix X)
real scalar iscomplex(transmorphic matrix X)
real scalar isstring(transmorphic matrix X)
real scalar ispointer(transmorphic matrix X)
```

### Description

如果 X 是实数，isreal(X) 返回 1，否则返回 0。
如果 X 是复数，iscomplex(X) 返回 1，否则返回 0。
如果 X 是字符串，isstring(X) 返回 1，否则返回 0。
如果 X 是指针，ispointer(X) 返回 1，否则返回 0。

### Remarks

这些函数基于存储类型返回结果。isreal() 不是检查数字是否为实数的方法，因为它可能存储为复数但仍是实数，例如 2 + 0i。要确定 x 是否为实数，应使用 isrealvalues(x)；参见 [M-5] isrealvalues()。

### Conformability

```
isreal(X), iscomplex(X), isstring(X), ispointer(X):
X: r × c
result: 1 × 1
```

### Diagnostics

这些函数返回 1 或 0；它们不会失败。

### Also see

- [M-5] isrealvalues() — 矩阵是否仅包含实数值
- [M-5] eltype() — 对象的元素类型和组织类型
- [M-4] utility — 矩阵实用函数





## [M-5] isrealvalues() — 矩阵是否仅包含实数值

### Syntax

real scalar isrealvalues(numeric matrix X)

### Description

isrealvalues(X) 如果 X 的存储类型为 real，或者 X 的存储类型为 complex 且所有元素均为实数或缺失值，则返回 1；否则返回 0。

### Remarks

isrealvalues(X) 在逻辑上等价于 X==Re(X)，但速度显著更快，且占用内存更少。

### Conformability

isrealvalues(X):
X: r x c
result: 1 x 1

### Diagnostics

如果 X 为空且为复数，isrealvalues(X) 返回 1。

### Also see

- [M-5] isreal() — 矩阵的存储类型
- [M-4] utility — 矩阵实用函数

## [M-5] issymmetric() — 矩阵是否对称（Hermitian）

### Syntax

```
real scalar issymmetric(transmorphic matrix A)
real scalar issymmetriconly(transmorphic matrix A)
```

### Description

issymmetric(A) 如果 A==A' 则返回 1，否则返回 0。（另请参阅 [M-5] reldif() 中的 mreldifsym()。）
issymmetriconly(A) 如果 A==transposeonly(A) 则返回 1，否则返回 0。

### Remarks

issymmetric(A) 和 issymmetriconly(A) 返回相同的结果，除非 A 是复数。
在复数情况下，issymmetric(A) 如果 A 等于其共轭转置（即 A 为 Hermitian 矩阵，这是对称的复数类比），则返回 1。如果 A 的非对角元素互为共轭且对角元素为实数，则 A 是对称（Hermitian）矩阵。
另一方面，issymmetriconly(A) 使用对称的机械定义：如果 A 的非对角元素相等，则 A 是对称 [sic] 矩阵。从数学角度来看，issymmetriconly() 没有多大意义，但在某些数据管理编程场景中可能很有用。

### Conformability

| | |
|---|---|
| A: | r x c |
| 结果: | 1 x 1 |

### Diagnostics

如果 A 不是方阵，issymmetric(A) 返回 0。如果 A 是 0 x 0，则它是对称的。
如果 A 不是方阵，issymmetriconly(A) 返回 0。如果 A 是 0 x 0，则它是对称的。

> 查尔斯·埃尔米特（Charles Hermite，1822–1901）出生于法国东部的迪约兹，早年便展现出数学天赋，在进入大学前已发表两篇论文。他开始在巴黎综合理工学院学习，但因右足缺陷带来的困难，仅学习一年便离校。然而，埃尔米特很快便在同一机构获得了职位，后来又在索邦大学任教。他在数论、代数和尤其是分析方面做出了杰出贡献，并发表了 e 是超越数的首个证明。埃尔米特的名字延续在埃尔米特多项式、埃尔米特微分方程、埃尔米特插值公式和 Hermitian 矩阵中。

### Reference

James, I. 2002. 《非凡数学家：从欧拉到冯·诺依曼》。Cambridge: Cambridge University Press.

### Also see

- [M-5] makesymmetric() — 将方阵设为对称（Hermitian）
- [M-5] reldif() — 相对/绝对差异
- [M-4] utility — 矩阵实用函数

## [M-5] isview() — 矩阵是否为视图

### Syntax

```
real scalar isview(transmorphic matrix X)
```

### Description

如果 X 是视图，isview(X) 返回 1，否则返回 0。
有关视图的定义，请参见 [M-6] 术语表。

### Remarks

视图矩阵由 st_view() 创建；请参见 [M-5] st_view()。

### Conformability

isview(X):
X: r × c
结果: 1 × 1

### Diagnostics

无。

### Also see

- [M-5] eltype() — 对象的元素类型和组织类型
- [M-4] utility — 矩阵实用函数

## [M-5] J() — 常数矩阵

### Syntax

transmorphic matrix J(real scalar r, real scalar c, scalar val)
transmorphic matrix J(real scalar r, real scalar c, matrix mat)

### Description

J(r, c, val) 返回一个 r × c 矩阵，每个元素均等于 val。

J(r, c, mat) 返回一个 (r*rows(mat)) × (c*cols(mat)) 矩阵，其元素等于 mat。

第一种形式 J(r, c, val) 是 J() 的常见用法。第一种形式只是第二种形式 J(r, c, mat) 的特例，当 mat 为 1 × 1 时。

### Remarks

备注按以下标题呈现：

第一种语法：J(r, c, val)，val 为标量
第二种语法：J(r, c, mat)，mat 为矩阵

#### 第一种语法：J(r, c, val)，val 为标量

J(r, c, val) 创建常数矩阵。例如，J(2, 3, 0) 创建

```
   1 2 3
1  0 0 0
2  0 0 0
```

J() 必须大写输入。

J() 可以创建任何类型的矩阵：

| 函数 | 返回值 |
|---|---|
| J(2, 3, 4) | 2 × 3 实数矩阵，每个元素 = 4 |
| J(2, 3, 4+5i) | 2 × 3 复数矩阵，每个元素 = 4 + 5i |
| J(2, 3, "hi") | 2 × 3 字符串矩阵，每个元素 = "hi" |
| J(2, 3, &x) | 2 × 3 指针矩阵，每个元素 = x 的地址 |

此外，J() 可以创建空矩阵：

| J(0, 0, .) | 0 x 0 实数 |
| J(0, 1, .) | 0 x 1 实数 |
| J(1, 0, .) | 1 x 0 实数 |
| J(0, 0, 11) | 0 x 0 复数 |
| J(0, 1, 11) | 0 x 1 复数 |
| J(1, 0, 11) | 1 x 0 复数 |
| J(0, 0, "") | 0 x 0 字符串 |
| J(0, 1, "") | 0 x 1 字符串 |
| J(1, 0, "") | 1 x 0 字符串 |
| J(0, 0, NULL) | 0 x 0 指针 |
| J(0, 1, NULL) | 0 x 1 指针 |
| J(1, 0, NULL) | 1 x 0 指针 |

当使用 J(r, c, val) 创建空矩阵时，第三个参数的具体值无关紧要。然而，其元素类型决定了生成的矩阵类型。因此，J(0, 0, .)、J(0, 0, 0) 和 J(0, 0, 1/3) 都会创建相同的结果：一个 0 x 0 实数矩阵。同样，J(0, 0, "")、J(0, 0, "name") 和 J(0, 0, "?") 都会创建相同的结果：一个 0 x 0 字符串矩阵。有关空矩阵的使用方法，请参见 [M-2] void。

#### 第二种语法：J(r, c, mat)，mat 为矩阵

J(r, c, mat) 是 J(r, c, val) 的推广。当第三个参数是矩阵时，该矩阵会在结果中被复制。例如，如果 X 是 (1,2\3,4)，则 J(2, 3, X) 创建

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 2 | 1 | 2 |
| 2 | 3 | 4 | 3 | 4 | 3 | 4 |
| 3 | 1 | 2 | 1 | 2 | 1 | 2 |
| 4 | 3 | 4 | 3 | 4 | 3 | 4 |

J(r, c, val) 是 J(r, c, mat) 的特例，只是 mat 恰好为 1 x 1。

创建的矩阵有 r*rows(mat) 行和 c*cols(mat) 列。

注意，如果 r、c、rows(mat) 或 cols(mat) 中任何一个为零，J(r, c, mat) 会创建一个空矩阵。

### Conformability

J(r, c, val):
    r:      1 x 1
    c:      1 x 1
    val:    1 x 1
    结果: r x c

J(r, c, mat):
    r:      1 x 1
    c:      1 x 1
    mat:    m x n
    结果: r*m x c*n

### Diagnostics

如果 r < 0 或 c < 0，或者 r 或 c 为缺失值，J(r, c, val) 和 J(r, c, mat) 会因错误而中止。参数 r 和 c 被解释为 trunc(r) 和 trunc(c)。

### Also see

- [M-5] missing() — 适当的缺失值
- [M-4] standard — 创建标准矩阵的函数

## [M-5] Kmatrix() — 交换矩阵

### Syntax

```
real matrix Kmatrix(real scalar m, real scalar n)
```

### Description

Kmatrix(m, n) 返回 mn × mn 交换矩阵 K，满足 K*vec(X) = vec(X')，其中 X 是一个 m × n 矩阵。

### Remarks

交换矩阵常用于计算矩阵函数的导数。Lütkepohl (1996) 第 9.2 节列出了交换矩阵的许多有用属性。

### Conformability

```
Kmatrix(m, n):
        m:  1 × 1
        n:  1 × 1
结果:  mn × mn
```

### Diagnostics

如果 m 或 n 中任何一个小于 0 或为缺失值，Kmatrix(m, n) 会因错误而中止。m 和 n 被解释为 trunc(m) 和 trunc(n)。

### Reference

Lütkepohl, H. 1996. 《矩阵手册》。纽约：Wiley.

### Also see

- [M-5] Dmatrix() — 复制矩阵
- [M-5] Lmatrix() — 消元矩阵
- [M-5] vec() — 堆叠矩阵列
- [M-4] standard — 创建标准矩阵的函数

## [M-5] lapack() — LAPACK 线性代数函数

### Syntax

```
void _flopin(numeric matrix A)
void lapack_function(...)
void _flopout(numeric matrix A)
```

其中 lapack-function 可以是

- LA_DGBMV()
- LA_DGEBAK()   LA_ZGEBAK()
- LA_DGEBAL()   LA_ZGEBAL()
- LA_DGEEV()    LA_ZGEES()
- LA_DGEEV()    LA_ZGEEV()
- LA_DGEHRD()   LA_ZGEHRD()
- LA_DGGBAL()   LA_ZGGBAK()
- LA_DGGBAK()   LA_ZGGBAL()
- LA_DGGHRD()   LA_ZGGHRD()
- LA_DHGEQZ()   LA_ZHGEQZ()
- LA_DHSEIN()   LA_ZHSEIN()
- LA_DHSEQR()   LA_ZHSEQR()
- LA_DLAMCH()
- LA_DLANGE()
- LA_DLONGR()
- LA_DSYEVX()
- LA_DTGSEN()   LA_ZTGSEN()
- LA_DTEVC()    LA_ZTEVC()
- LA_DTREVC()   LA_ZTREVC()
- LA_DTRSEN()   LA_ZTRSEN()
- LA_ZUNGHR()

### Description

LA_DGBMV()、LA_DGEBAK()、LA_ZGEBAK()、LA_DGEBAL()、LA_ZGEBAL() 等均为原始 LAPACK 函数，原样形式；另请参见 [M-1] LAPACK。这些函数构成了 Mata 许多线性代数功能的基础。cholesky()、svd() 和 eigensystem() 等 Mata 函数是使用这些函数实现的；另请参见 [M-4] matrix。这些函数更易于使用。LA_*() 函数提供更多功能。

_flopin() 和 _flopout() 在矩阵与 LA_*() 函数所需形式之间进行转换。





## 备注

LAPACK 代表线性代数软件包（Linear Algebra PACKage），是一组可免费获取的 Fortran 90 子程序，用于求解线性方程组、特征值问题和奇异值问题。原始 Fortran 子程序的名称由六个字母组成，如 DGEHRD、DORGHR 等。Mata 函数 LA_DGEHRD()、LA_DORGHR() 等是 LAPACK 双精度实数和复数子程序的一个子集。所有 LAPACK 双精度函数最终都将提供。

LAPACK 子程序的文档可在 http://www.netlib.org/lapack/ 上找到，不过我们建议获取 Anderson 等人 (1999) 编写的《LAPACK 用户指南》。

备注按以下标题呈现：

- 从 Fortran 到 Mata 的调用序列映射
- 翻转：为 LAPACK 准备矩阵
- 在 :diagdot() 之后使用行与列
- 警告：检查 info 是您的责任
- 示例

### 从 Fortran 到 Mata 的调用序列映射

LAPACK 函数的名称以 S、D、C 或 Z 开头。S 表示单精度实数，D 表示双精度实数，C 表示单精度复数，Z 表示双精度复数。Mata 提供 D* 和 Z* 函数。LAPACK 文档使用 S* 和 C* 表示。因此，要查找 LA_DGEHRD 的文档，必须在原始文档中查找 SGEHRD。

文档（Anderson 等人，1999，第 227 页）部分内容如下，

```
SUBROUTINE SGEHRD(N, ILO, IHI, A, LDA, TAU, WORK, LWORK, INFO)
INTEGER IHI, ILO, INFO, LDA, LWORK, N
REAL A(LDA, *), TAU(*), WORK(LWORK)
```

文档指出，SGEHRD 通过正交相似变换将实一般矩阵 A 约化为上 Hessenberg 形式 H，即 Q' x A x Q = H。

对应的 Mata 函数 LA_DGEHRD() 具有相同的参数。在 Mata 中，参数 ihi、ilo、info、lda、lwork 和 n 是实标量。参数 A 是实矩阵，参数 tau 和 work 是实向量。

您可以阅读原始文档的其余部分，以了解每个参数中应放置（或返回）的内容。结果发现，A 被假设为 LDA x 某个维度，并且该子程序对 A(1:1)（使用 Fortran 表示法）到 A(N:N) 进行操作。该子程序还需要工作空间，您需在向量 WORK 中提供。按照标准 LAPACK 方式，LAPACK 为您提供选择：您可以预分配 WORK，这种情况下需要为其选择一个相当大的维度；或者您可以进行查询，以了解针对特定问题该维度需要多大。如果您预分配，文档显示 WORK 的大小必须为 N，并且您将 LWORK 设置为 N。如果您希望查询，则将 WORK 的大小设为 1 并将 LWORK 设置为 -1。LAPACK 子程序随后会在 WORK 的第一个元素中返回最优大小。然后您再次调用该函数，将 WORK 分配为最优大小并将 LWORK 设置为等于最优大小。

关于 Mata，上述方法有效。您可以严格按照 LAPACK 文档操作。使用 J() 分配矩阵或向量。或者，您可以将所有大小指定为缺失值 (.)，Mata 将基于您使用整个矩阵的假设填入适当值。

因此，在 LA_DGEHRD() 中，您可以将 lda 指定为缺失值，函数将运行，就好像您已将 lda 指定为 cols(A)。您可以将 n 指定为缺失值，函数将运行，就好像您已将 n 指定为 rows(A)。

然而，工作区域的处理方式不同。您可以遵循上述标准 LAPACK 约定；或者您可以将工作区域的大小（lwork）和工作区域本身（work）指定为缺失值，Mata 将为您分配工作区域。分配将按您指定的方式进行。

某些 LAPACK 函数提供的一项功能不受 Mata 实现支持。如果函数允许函数指针，您无法使用该选项。

### 翻转：为 LAPACK 准备矩阵

Mata 中提供的 LAPACK 函数是原始 LAPACK 函数。基于 C 的 Mata 按行存储矩阵。基于 Fortran 的 LAPACK 按列存储矩阵。Mata 和 Fortran 还对复杂矩阵的组织方式存在分歧。

函数 _flopin() 和 _flopout() 处理这些问题。编写 _flopin(A) 可将矩阵 A 从 Mata 约定更改为 LAPACK 约定。编写 _flopout(A) 可将 A 从 LAPACK 约定更改为 Mata 约定。

LA_*() 函数不会为您执行此操作，因为 LAPACK 通常需要按顺序运行两个或三个 LAPACK 函数才能达到预期结果，而在调用之间切换约定会浪费计算机时间。

### _flopin() 之后使用 row() 和 col() 的警告

使用 row() 和 col() 函数时要小心。翻转矩阵的 row() 返回逻辑列数，翻转矩阵的 cols() 返回逻辑行数！

使用 J() 分配工作区域时，混淆的危险尤其大。如果 LAPACK 函数需要 r x c 的工作区域，您可以这样编写，

```
: LA_function(..., J(r, c, ...), ...)
```

### 警告：检查 info 是您的责任

LAPACK 函数在失败时不会中止并报错。相反，如果成功，它们会在 info（通常是最后一个参数）中存储 0；如果不成功，则存储错误代码。错误代码通常为负数，并指示有问题的参数。

### 示例

以下示例使用 LAPACK 函数 DGEHRD 获取矩阵 A 的 Hessenberg 形式。我们将从以下内容开始：

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 |
| 2 | 4 | 5 | 6 | 7 |
| 3 | 7 | 8 | 9 | 10 |
| 4 | 8 | 9 | 10 | 11 |

第一步是使用 _flopin() 将 A 按 LAPACK 顺序排列：

```
: _flopin(A)
```

接下来，我们进行工作空间查询以获取工作区域的最优大小。

```
: LA_DGEHRD(., 1, 4, A, ., tau=., work=., lwork=-1, info=0)
: lwork = work[1,1]
: lwork
128
```

将工作空间大小放入 lwork 后，我们可以再次调用 LA_DGEHRD() 来执行 Hessenberg 分解：

```
: LA_DGEHRD(., 1, 4, A, ., tau=., work=., lwork, info=0)
```

LAPACK 函数 DGEHRD 将结果保存在 A 的上三角和第一条次对角线中。我们必须使用 _flopout() 将其改回 Mata 顺序，最后，我们提取结果：

```
: flopout(A)
: A = A - lowertriangle(A, 2)
: A
```

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | -5.370750529 | .034341258 | .392232703 | |
| 2 | -11.35781669 | 25.18604651 | -4.40577178 | -.656148399 |
| 3 | 0 | -1.660145888 | -1.860465116 | .1769081813 |
| 4 | 0 | 0 | -8.32667e-16 | -5.27358e-16 |

### 参考文献

Anderson, E., Z. Bai, C. Bischof, S. Blackford, J. Demmel, J. J. Dongarra, J. Du Croz, A. Greenbaum, S. Hammarling, A. McKenney, and D. Sorensen. 1999. 《LAPACK 用户指南》. 第 3 版. 费城：工业与应用数学学会.

### 另请参见

- [M-1] LAPACK — LAPACK 线性代数子程序
- [R] copyright lapack — LAPACK 版权通知
- [M-4] matrix — 矩阵函数

## [M-5] liststruct() — 列出结构体的内容

### 语法

```
void liststruct(struct whatever matrix x)
```

### 描述

liststruct() 列出 x 的内容，其中 x 是结构体 whatever 的一个实例。

### 备注

liststruct() 在调试时通常很有用。

将列出所有元素的维度和类型，并显示标量的值。

### 符合性

```
liststruct(x):

        x:      r × c
        result: void
```

### 诊断

无。

### 另请参见

- [M-2] struct — 结构体
- [M-4] io — I/O 函数

## [M-5] Lmatrix() — 消元矩阵

### 语法

```
real matrix Lmatrix(real scalar n)
```

### 描述

Lmatrix(n) 返回 n(n + 1)/2 x n^2 的消元矩阵 L，使得 L*vec(X) = vech(X)，其中 X 是一个 n x n 对称矩阵。

### 备注

消元矩阵常用于计算对称矩阵函数的导数。Lütkepohl (1996) 第 9.6 节列出了消元矩阵的许多有用属性。

### 符合性

- Lmatrix(n):
- n: 1 x 1
- 结果：n(n + 1)/2 x n^2

### 诊断

如果 n 小于 0 或为缺失值，Lmatrix(n) 会中止并报错。n 被解释为 trunc(n)。

### 参考文献

Lütkepohl, H. 1996. 《矩阵手册》. 纽约：Wiley.

### 另请参见

- [M-5] Dmatrix() — 复制矩阵
- [M-5] Kmatrix() — 交换矩阵
- [M-5] vec() — 堆叠矩阵列
- [M-4] standard — 创建标准矩阵的函数





## [M-5] logit() — 对数几率和互补对数-对数

### 语法

```
real matrix logit(real matrix X)
real matrix invlogit(real matrix X)
real matrix cloglog(real matrix X)
real matrix invcloglog(real matrix X)
```

### 描述

logit(X) 返回 X 元素的几率比的对数，ln(x/(1-x))。
invlogit(X) 返回 X 元素的 logit() 的反函数，exp(x)/(1+exp(x))。
cloglog(X) 返回 X 元素的互补对数-对数，ln(-ln(1-x))。
invcloglog(X) 返回 X 元素的 cloglog() 的逐元素反函数，1-exp(-exp(x))。

### 符合性

所有函数都返回与输入维度相同、包含逐元素计算结果的矩阵。

### 诊断

当 x <= 0 或 x >= 1 时，logit(X) 和 cloglog(X) 返回缺失值。

### 另请参见

[M-4] statistical — 统计函数

## [M-5] lowertriangle() — 提取下三角或上三角

### 语法

```
numeric matrix lowertriangle(numeric matrix A [, numeric scalar d])
numeric matrix uppertriangle(numeric matrix A [, numeric scalar d])
void _lowertriangle(numeric matrix A [, numeric scalar d])
void _uppertriangle(numeric matrix A [, numeric scalar d])
```

其中参数 d 为可选。

### 描述

lowertriangle() 返回 A 的下三角。
uppertriangle() 返回 A 的上三角。
_lowertriangle() 用 A 的下三角替换 A。
_uppertriangle() 用 A 的上三角替换 A。

### 注释

注释按以下标题呈现：

- 可选参数 d
- 非方阵

### 可选参数 d

可选参数 d 指定对角线的处理方式。指定 d>=. 或根本不指定 d，均表示不进行特殊处理；如果

```
A = [ 1 2 3
      4 5 6
      7 8 9 ]
```

则

```
lowertriangle(A, .) = [ 1 0 0
                         4 5 0
                         7 8 9 ]
```

但是，如果为 d 指定了非缺失值，则该值将替换对角线上的每个元素，例如，

```
lowertriangle(A, 1) = [ 1 0 0
                        4 1 0
                        7 8 1 ]
```

### 非方阵

lowertriangle() 和 uppertriangle() 可用于非方阵。如果

```
A = [ 1 2 3 4
      5 6 7 8
      9 10 11 12 ]
```

则

```
lowertriangle(A) = [ 1 0 0
                     5 6 0
                     9 10 11 ]
```

且

```
uppertriangle(A) = [ 1 2 3 4
                     0 6 7 8
                     0 0 11 12 ]
```

但是，_lowertriangle() 和 _uppertriangle() 不可用于非方阵。

### 符合性

lowertriangle(A, d):
A: r x c
d: 1 x 1 (可选)
结果: r x min(r,c)

uppertriangle(A, d):
A: r x c
d: 1 x 1 (可选)
结果: min(r,c) x c

_lowertriangle(A, d), _uppertriangle(A, d):
输入:
A: n x n
d: 1 x 1 (可选)
输出:
A: n x n

### 诊断

无。

### 另请参见

- [M-4] manipulation — 矩阵操作

## [M-5] lud() — LU 分解

### 语法

```
void _lud(numeric matrix A, L, U, p)
```

```
void _lud(numeric matrix L, U, p)
```

```
void _lud_la(numeric matrix A, q)
```

其中

- 1. A 可以是实数或复数，且不必是方阵。
- 2. L、U、p 和 q 的类型无关紧要；结果将返回到这些参数中。

### 描述

_lud(A, L, U, p) 将 A 的 LU 分解（带部分主元）返回到 L 和 U 中，并伴随一个置换向量 p。返回的结果满足 A = L[p, .]*U，误差在舍入误差范围内。

_lud(L, U, p) 与 _lud() 类似，但它节省内存。待分解的矩阵通过 L 传入，相同的存储位置将被计算出的 L 矩阵覆盖。

_lud_la(A, q) 是上述函数用于计算 LU 分解的 [M-1] LAPACK 例程。有关 LAPACK 例程，请参见下文。

### 注释

注释按以下标题呈现：

- LU 分解
- LAPACK 例程

### LU 分解

矩阵 A 的 LU 分解可写为

```
P'A = LU
```

其中 P' 是置换 A 行的置换矩阵。L 是下三角矩阵，U 是上三角矩阵。该分解也可写为

```
A = PLU
```

因为 P 是置换矩阵，所以 P^-1 = P'。

与直接返回 P 不同，返回的是与 P 对应的 p。小写 p 是一个列向量，包含所需顺序中的行下标。即，

PL = L[P, .]

这样做的优点是 p 所需内存少于 P，并且如果需要重新组织，可以更快地执行；请参见 [M-1] 置换。

无论如何，定义 LU 分解的公式可写为

A = L[P, .]*U

也可以写为

B = LU，其中 B[P, .] = A

### LAPACK 例程

_lud_la(A, q) 是上述函数用于计算 LU 分解的 [M-1] LAPACK 例程的接口。如果需要，可以直接使用它。

对矩阵 A 进行分解，并将分解结果放回 A 中。U 存储在 A 的上三角（包括对角线）中。L 存储在 A 的下三角中，且默认 L 的对角线元素为 1。q 是一个列向量，记录主元所需的行交换。这与存储在 p 中的信息相同，但格式不同。

q 记录要进行的行交换。例如，q = (1\2) 表示（从末尾开始）第三行与第二行交换，然后第二行保持不变，最后第一行保持不变。q 可按以下逻辑转换为 p：

```
p = 1:rows(q)
for (i=rows(q); i>=1; i--) {
    hold = p[i]
    p[i] = p[q[i]]
    p[q[i]] = hold
}
```

### 符合性

_lud(A, L, U, p):
输入:
A: r x c
输出:
L: r x m, m=min(r,c)
U: m x c
p: r x 1

_lud(L, U, p):
输入:
L: r x c
输出:
L: r x m, m = min(r,c)
U: m x c
p: r x 1

_lud_la(A, q):
输入:
A: r x c
输出:
A: r x c
q: r x 1

### 诊断

如果 A 包含缺失值，_lud(A, L, U, p) 将返回缺失结果；L 在对角线下方将有缺失值，对角线上为 1，对角线上方为 0。U 在对角线及以上将有缺失值，下方为 0。因此，如果存在缺失值，U[1,1] 将包含缺失值。

如果 A 包含缺失值，_lud(L, U, p) 将按上述方式设置 L 和 U。

如果 A 是视图，_lud_la(A, q) 将中止并报错。

### 另请参见

- [M-5] det() — 矩阵行列式
- [M-5] lusolve() — 使用 LU 分解求解 AX=B 中的 X
- [M-4] matrix — 矩阵函数

## [M-5] luinv() — 方阵求逆

### 语法

```
numeric matrix  luinv(numeric matrix A)
numeric matrix  luinv(numeric matrix A, real scalar tol)
void            _luinv(numeric matrix A)
void            _luinv(numeric matrix A, real scalar tol)
real scalar     _luinv_la(numeric matrix A, b)
```

### 描述

luinv(A) 和 luinv(A, tol) 返回实数或复数方阵 A 的逆矩阵。

_luinv(A) 和 _luinv(A, tol) 做同样的事情，只不过它们不返回逆矩阵，而是用逆矩阵覆盖原始矩阵 A。

在所有情况下，可选参数 tol 指定确定奇异性的容差；请参见下面的注释。

_luinv_la(A, b) 是执行工作的 [M-1] LAPACK 例程的接口。输出 b 是一个实标量，如果 LAPACK 例程使用了阻塞算法，则为 1，否则为 0。

### 注释

这些例程计算 A 的逆矩阵。A 的逆矩阵 \( A^{-1} \) 满足以下条件：

\( AA^{-1} = I \)
\( A^{-1} A = I \)

要求 A 为方阵且满秩。有关非方阵或秩亏矩阵的广义逆，请参见 [M-5] qrinv() 和 [M-5] pinv()。有关实对称矩阵求逆，请参见 [M-5] invsym()。

luinv(A) 在逻辑上等价于 lusolve(A, I(rows(A))); 有关详细信息和可选 tol 参数的用法，请参见 [M-5] lusolve()。

### 符合性

| luinv(A, tol) | |
|---|---|
| A | \( n \times n \) |
| tol | \( 1 \times 1 \) (可选) |
| 结果 | \( n \times n \) |

| _luinv(A, tol) | |
|---|---|
| 输入: A | n × n |
| 输入: tol | 1 × 1 (可选) |
| 输出: A | n × n |

| _luinv_la(A, b) | |
|---|---|
| 输入: A | n × n |
| 输出: A | n × n |
| 输出: b | 1 × 1 |
| 结果 | 1 × 1 |

### 诊断

这些函数返回的逆矩阵如果 A 是实数则为实数，如果 A 是复数则为复数。如果对奇异矩阵使用这些函数，返回的将是缺失值矩阵。奇异性的确定是相对于 tol 进行的。有关详细信息，请参见 [M-5] lusolve() 注释中的 Tolerance。

如果 A 包含缺失值，luinv(A) 和 _luinv(A) 将返回包含缺失值的矩阵。

如果 A 是视图，_luinv(A) 将中止并报错。

不应直接使用 _luinv_la(A, b)；请使用 _luinv()。

有关可选 tol 参数的信息，请参见 [M-5] lusolve() 和 [M-1] tolerance。

### 另请参见

- [M-5] invsym() — 实对称矩阵求逆
- [M-5] cholinv() — 对称正定矩阵求逆
- [M-5] qrinv() — 通过 QR 分解求矩阵广义逆
- [M-5] pinv() — Moore–Penrose 伪逆
- [M-5] lusolve() — 使用 LU 分解求解 AX=B 中的 X
- [M-5] lud() — LU 分解
- [M-5] matlist — 矩阵函数
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 及获取 A 逆矩阵的函数





## [M-5] lusolve() — 使用 LU 分解求解 AX=B 中的 X

### 语法

numeric matrix lusolve(numeric matrix A, numeric matrix B)
numeric matrix lusolve(numeric matrix A, numeric matrix B, real scalar tol)

void _lusolve(numeric matrix A, numeric matrix B)
void _lusolve(numeric matrix A, numeric matrix B, real scalar tol)

real scalar _lusolve_la(numeric matrix A, numeric matrix B)
real scalar _lusolve_la(numeric matrix A, numeric matrix B, real scalar tol)

### 描述

lusolve(A, B) 求解 AX=B 并返回 X。如果 A 为奇异矩阵，lusolve() 将返回缺失值矩阵。

lusolve(A, B, tol) 作用相同，但允许您指定判定 A 为奇异矩阵的容差；请参见下方“备注”中的容差。

_lusolve(A, B) 和 _lusolve(A, B, tol) 作用相同，但它们不返回解 X，而是将解写回 B，并在计算过程中销毁 A 的内容。

_lusolve_la(A, B) 和 _lusolve_la(A, B, tol) 是执行实际工作的 [M-1] LAPACK 例程的接口。它们求解 AX=B 中的 X，并将解返回在 B 中，在计算过程中使用 A 作为工作空间（将其覆盖）。如果 A 为奇异矩阵，则例程返回 1，否则返回 0。如果 A 为奇异矩阵，B 将被缺失值矩阵覆盖。

### 备注

上述函数通过 LU 分解求解 AX=B，且结果准确。另一种方法是 qrsolve()（参见 [M-5] qrsolve()），它使用 QR 分解。从实际角度来看，两种解之间的差异不在于准确性。当 A 满秩时，两个例程都返回等效结果，且 LU 方法更快，大约使用 O(2/3n^3) 次操作，而非 O(4/3n^3)，其中 A 为 n×n 矩阵。

差异出现在 A 为奇异矩阵时。此时，此处记录的基于 LU 的例程将返回缺失值。[M-5] qrsolve() 中记录的基于 QR 的例程将返回广义（最小二乘）解。

有关 LU 和 QR 分解的更多信息，请参见 [M-5] lud() 和 [M-5] qrd()。

备注按以下标题分类：
- 推导
- 与求逆的关系
- 容差

### 推导

我们希望求解 X

```
AX = B (1)
```

对 A 进行 LU 分解，使 A = PLU。那么 (1) 可写为

```
PLUX = B
```

或者，左乘 P' 并利用 P'P = I，

```
LUX = P'B (2)
```

定义

```
Z = UX (3)
```

那么 (2) 可改写为

```
LZ = P'B (4)
```

求解 (4) 得 Z 很容易，因为 L 是下三角矩阵。一旦 Z 已知，求解 (3) 得 X 也很容易，因为 U 是上三角矩阵。

### 与求逆的关系

另一种求解

```
AX = B
```

的方法是求得 A^-1 然后计算

```
X = A^-1 B
```

然而，直接求解 AX = B 更好，因为所需的数值运算更少，因此结果更准确，且耗时更少。

事实上，与其思考如何通过求逆来实现方程组求解，不如思考如何通过求解方程组来实现求逆。求得 A^-1 相当于求解

```
AX = I
```

因此，可以使用 lusolve()（或任何其他求解例程）来求逆。A 的逆可通过编写

```
: Ainv = lusolve(A, I(rows(A)))
```

来获得。事实上，我们提供 luinv()（参见 [M-5] luinv()）用于通过 LU 分解求逆，但 luinv() 实质上是进行上述计算，只是节省了一点内存，因为未构造矩阵 I。

因此，关于 lusolve() 的所有说法均同样适用于 luinv()。

### 容差

使用的默认容差为

```
eta = (1e-13)*trace(abs(U))/n
```

其中 U 是 A 的 LU 分解中的上三角矩阵：n×n。如果 U 的任何对角元素小于或等于 eta，则 A 被判定为奇异矩阵。

如果您指定 tol > 0，则使用您指定的值来乘以 eta。您也可以指定 tol <= 0，此时您指定的值的相反数将代替 eta 使用；请参见 [M-1] tolerance。

那么为什么不指定 tol = 0 呢？您不希望这样做，因为随着矩阵接近奇异，结果可能变得不准确。下面是一个示例：

```
: rseed(12345)
: A = lowertriangle(runiform(4,4))
: A[3,3] = 1e-15
: trux = uniform(4,1)
: b = A*trux
: /* The above created an Ax=b problem, and we have placed the true
> value of x in trux. We now obtain the solution via lusolve()
> and compare trux with the value obtained:
> */
: x = lusolve(A, b, 0)
: trux, x
```

| | | |
|---|---|---|
| 1 | .7997150919 | .7997150919 |
| 2 | .9102488109 | .9102488109 |
| 3 | .442547489 | .3593109488 |
| 4 | .766650276 | .8337468202 |

<- 讨论的数值不稳定性可能导致此输出在不同计算机上略有不同。

我们希望看到第二列几乎等于第一列——估计的 x 几乎等于真实的 x——但存在显著差异。

尽管 x 与 xtrue 之间的差异显著，但它们在预测空间中的差异却很小：

```
: A*x-b, A*x-b
```

| | | |
|---|---|---|
| 1 | 0 | -2.77656e-17 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |

使此问题如此困难的是行 A[3,3] = 1e-15。删除该行，您会发现 x 与 trux 之间的最大差异将为 2.22045e-16。

残差 A*x-b 作为 x 准确性的可靠度量的程度取决于矩阵的条件数，可通过 [M-1] cond() 获得，对于 A，其值为 2.32984e+15。如果矩阵条件良好，则小残差意味着 x 的准确解。如果矩阵条件差，则小残差不是准确性的可靠指标。

检查 x 准确性的另一种方法是设置 tol = 0，并查看如果 x = x 时 x 能多好地获得：

```
: x = lusolve(A, b, 0)
: x2 = lusolve(A, A*x, 0)
```

如果 x 和 x2 几乎相同，则可以安全地假设 x 是数值准确计算的结果。您可以使用 mreldif(x2,x) 比较 x 和 x2；请参见 [M-5] reldif()。在我们的示例中，mreldif(x2,x) 为 .03，差异很大。

如果 A 条件差，则 A 或 B 的微小变化可能导致 X 解出现剧烈差异。

### 符合性

| lusolve(A, B, tol) | |
|---|---|
| 输入: A | n x n |
| 输入: B | n x k |
| 输入: tol | 1 x 1（可选） |
| 输出: 结果 | n x k |

| _lusolve(A, B, tol) | |
|---|---|
| 输入: A | n x n |
| 输入: B | n x k |
| 输入: tol | 1 x 1（可选） |
| 输出: A | 0 x 0 |
| 输出: B | n x k |

| _lusolve_la(A, B, tol) | |
|---|---|
| 输入: A | n x n |
| 输入: B | n x k |
| 输入: tol | 1 x 1（可选） |
| 输出: A | 0 x 0 |
| 输出: B | n x k |
| 输出: 结果 | 1 x 1 |

### 诊断

lusolve(A, B, ...)、_lusolve(A, B, ...) 和 _lusolve_la(A, B, ...) 如果 A 或 B 包含缺失值，则返回包含缺失值的结果。如果 A 为奇异矩阵，则函数返回全缺失值的结果。

_lusolve(A, B, ...) 和 _lusolve_la(A, B, ...) 如果 A 或 B 是视图，则中止并报错。

不应直接使用 _lusolve_la(A, B, ...)，应使用 _lusolve()。

### 另请参见

- [M-5] luinv() — 平方矩阵求逆
- [M-5] lud() — LU 分解
- [M-5] solvelower() — 求解 AX=B 中的 X，A 为三角矩阵
- [M-5] cholsolve() — 使用 Cholesky 分解求解 AX=B 中的 X
- [M-5] qrsolve() — 使用 QR 分解求解 AX=B 中的 X
- [M-5] svsolve() — 使用奇异值分解求解 AX=B 中的 X
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 及获取 A 逆的函数

## [M-5] makesymmetric() — 将平方矩阵设为对称（厄米特）

### 语法

```
numeric matrix  makesymmetric(numeric matrix A)
void        _makesymmetric(numeric matrix A)
```

### 描述

makesymmetric(A) 通过反射对角线以下的元素，将 A 返回为对称（厄米特）矩阵。
_makesymmetric(A) 作用相同，但将结果存回 A 中。

### 备注

如果 A 为实数，则对角线以下的元素将被复制到其对应的对角线以上位置。
如果 A 为复数，则对角线以下元素的共轭将被复制到其对应的对角线以上位置，并且对角线的虚部将被设为零。
无论 A 是实数还是复数，舍入误差都可能导致本应产生对称矩阵的矩阵计算产生稍微偏离对称的矩阵，makesymmetric() 可用于纠正这种情况。

### 符合性

- makesymmetric(A):
  - A: n × n
  - 结果: n × n
- _makesymmetric(A):
  - A: n × n

### 诊断

如果 A 不是方阵，makesymmetric(A) 和 _makesymmetric(A) 将中止并报错。此外，如果 A 是视图，_makesymmetric() 也将中止并报错。

### 另请参见

- [M-5] issymmetric() — 矩阵是否为对称（厄米特）
- [M-4] manipulation — 矩阵操作





## [M-5] matexpsym() — 对称矩阵的幂运算与对数

### 语法

```
numeric matrix  matexpsym(numeric matrix A)
numeric matrix  matlogsym(numeric matrix A)

void            _matexpsym(numeric matrix A)
void            _matlogsym(numeric matrix A)
```

### 描述

matexpsym(A) 返回对称（Hermitian）矩阵 A 的矩阵指数。

matlogsym(A) 返回对称（Hermitian）矩阵 A 的矩阵自然对数。

_matexpsym(A) 和 _matlogsym(A) 与 matexpsym() 和 matlogsym() 的作用相同，但它们不返回结果，而是将结果存储在 A 中。

### 注释

不要将 matexpsym(A) 与 exp(A) 混淆，也不要将 matlogsym(A) 与 log(A) 混淆。

matexpsym(2*matlogsym(A)) 产生的结果与 A*A 相同。exp() 和 log() 返回逐元素结果。

指数结果和对数是通过提取 A 的特征向量和特征值，对特征值执行运算，然后重建矩阵得到的。也就是说，首先找到 X 和 L，使得

AX = X * diag(L)                                          (1)

对于对称（Hermitian）矩阵 A，X 是正交的，即 X'X = XX' = I。因此

A = X * diag(L) * X'                                      (2)

然后定义 matexpsym(A) 为

A = X * diag(exp(L)) * X'                                 (3)

并定义 matlogsym(A) 为

A = X * diag(log(L)) * X'                                 (4)

(1) 通过 symeigensystem() 获得；参见 [M-5] eigensystem()。

### 维度一致性

| 函数 | 输入 | 输出 |
|---|---|---|
| matexpsym(A), matlogsym(A) | A: n x n | 结果: n x n |
| _matexpsym(A), _matlogsym(A) | 输入: A: n x n | 输出: A: n x n |

### 诊断

如果 A 包含缺失值，matexpsym(A)、matlogsym(A)、_matexpsym(A) 和 _matlogsym(A) 将返回缺失结果。

另外：
- 1. 这些函数不会检查 A 是否为对称或 Hermitian。如果 A 是实矩阵，仅使用下三角（包括对角线）。如果 A 是复矩阵，仅使用下三角和对角线元素的实部。
- 2. 这些函数返回与 A 具有相同存储类型的矩阵。

对于 matlogsym(A)，这意味着如果 A 是实数且结果无法表示为实数，则返回缺失值矩阵。如果您想要广义解，请编写 matlogsym(C(A))。这与标量的规则相同：log(-1) 计算结果为缺失值，但 log(C(-1)) 是 3.14159265i。

- 3. 这些函数保证返回的矩阵在数值上是对称的、Hermitian 的或对称的（如果理论表明矩阵应为对称、Hermitian 或对称）。有关此问题的讨论，请参见 [M-5] matpowersym()。

对于此处的函数，实函数 exp(x) 对所有实数 x 都有定义（忽略溢出），因此 matexpsym() 返回的矩阵将是对称的（Hermitian 的）。

matlogsym() 并非如此。log(x) 在 x = 0 时未定义，因此如果 A 的任何特征值为 0 或非常小，将产生缺失值矩阵。此外，log(x) 在 x < 0 时为复数，因此如果任何特征值为负，则生成的矩阵将是 (1) 如果 A 是以实数形式存储的实数，则为缺失值，(2) 如果 A 包含以复数形式存储的实数，则为对称矩阵，(3) 如果 A 是复数，则为一般矩阵。

### 另请参见

- [M-5] matpowersym() — 对称矩阵的幂
- [M-5] eigensystem() — 特征向量和特征值
- [M-4] matrix — 矩阵函数

## [M-5] matpowersym() — 对称矩阵的幂

### 语法

```
numeric matrix matpowersym(numeric matrix A, real scalar p)
void _matpowersym(numeric matrix A, real scalar p)
```

### 描述

matpowersym(A, p) 返回对称矩阵或 Hermitian 矩阵 A 的 A^p。如果 A 是实数，则返回的矩阵是实数；如果 A 是复数，则返回的矩阵是复数。

_matpowersym(A, p) 作用相同，但不返回结果，而是将结果存储在 A 中。

### 注释

不要混淆 matpowersym(A, p) 和 A :^ p。如果 p==2，前者返回 A*A，后者返回每个元素平方后的 A。

幂可以是正数、负数、整数或非整数。因此，matpowersym(A, .5) 是查找平方根矩阵 R（使得 R*R==A）的一种方法，而 matpowersym(A, -1) 是查找逆矩阵的一种方法。对于求逆，可以使用其他例程更快地获得结果。

幂是通过提取 A 的特征向量和特征值，将特征值提升到指定幂，然后重建矩阵得到的。也就是说，首先找到 X 和 L，使得

AX = X * diag(L) (1)

对于对称（Hermitian）矩阵 A，X 是正交的，即 X'X = XX' = I。因此

A = X * diag(L)X' (2)

然后定义 A^p 为

A = X * diag(L:^p) * X' (3)

(1) 通过 symeigensystem() 获得；参见 [M-5] eigensystem()。

### 维度一致性

| 函数 | 输入 | 输出 |
|---|---|---|
| matpowersym(A, p) | A: n x n, p: 1 x 1 | 结果: n x n |
| _matpowersym(A, p) | 输入: A: n x n, p: 1 x 1 | 输出: A: n x n |

### 诊断

如果 A 包含缺失值，matpowersym(A, p) 和 _matpowersym(A, p) 将返回缺失结果。

另外：
- 1. 这些函数不会检查 A 是否为对称或 Hermitian。如果 A 是实矩阵，仅使用下三角（包括对角线）。如果 A 是复矩阵，仅使用下三角和对角线元素的实部。
- 2. 这些函数返回与 A 具有相同存储类型的矩阵。这意味着如果 A 是实数且 A^p 无法表示为实数，则返回缺失值矩阵。如果您想要广义解，请编写 matpowersym(C(A), p)。这与标量的规则相同：(-1)^.5 是缺失值，但 C(-1)^.5 是 1i。
- 3. 这些函数保证返回的矩阵在数值上是对称的、Hermitian 的或对称的（如果理论表明矩阵应为对称、Hermitian 或对称）。

从理论上讲，返回的结果不一定是对称的（Hermitian 的）。对称（Hermitian）矩阵的特征值 L 是实数。如果 L:^p 是实数，则返回的矩阵将是对称的（Hermitian 的），否则则不会。考虑一个负特征值和 p = .5：这会导致 A^p 具有复数特征值。然后，如果原始矩阵是实数（特征向量是实数），则生成的矩阵将是对称的。如果原始矩阵是复数（特征向量是复数），则生成的矩阵将没有特殊结构。

### 另请参见

- [M-5] matexpsym() — 对称矩阵的幂运算与对数
- [M-5] eigensystem() — 特征向量和特征值
- [M-4] matrix — 矩阵函数

## [M-5] mean() — 均值、方差和相关系数

### 语法

```
real rowvector mean(X[, w])
real matrix variance(X[, w])
real matrix quadvariance(X[, w])
real matrix meanvariance(X[, w])
real matrix quadmeanvariance(X[, w])
real matrix correlation(X[, w])
real matrix quadcorrelation(X[, w])
```

其中
X: 实矩阵 X（行是观测值，列是变量）
w: 实列向量 w，可选

### 描述

mean(X, w) 返回数据矩阵 X 的加权或非加权列均值；mean() 在求和时使用四倍精度，因此非常准确。

variance(X, w) 返回 X 的加权或非加权方差矩阵。在计算中，均值被去除，并且这些均值以四倍精度计算，但除此之外不使用四倍精度。

quadvariance(X, w) 返回 X 的加权或非加权方差矩阵。计算非常准确；四倍精度用于形成所有求和。

meanvariance(X, w) 返回 mean(X, w)\variance(X, w)。

quadmeanvariance(X, w) 返回 mean(X, w)\quadvariance(X, w)。

correlation(X, w) 返回 X 的加权或非加权相关系数矩阵。correlation() 从 variance() 获取方差矩阵。

quadcorrelation(X, w) 返回 X 的加权或非加权相关系数矩阵。quadcorrelation() 从 quadvariance() 获取方差矩阵。

在所有情况下，w 指定权重。省略 w，或将 w 指定为 1 以获得非加权均值。

在所有情况下，X 或 w 中包含缺失值的行将被排除在计算之外，这相当于逐例删除。





### Remarks

- 1. 不存在 quadmean() 函数，因为 mean() 实际上就是 quadmean()。mean() 默认使用四重精度计算这一事实，反映了我们的判断：以四重精度计算均值的额外计算成本通常是合理的。

- 2. variance() 和 correlation() 默认不使用四重精度进行计算这一事实，反映了我们的判断：额外的计算成本通常不合理。本句的重点在于 typically 一词。

部分原因在于证明均值合理更容易，因为额外的计算成本更少：只有 k 个均值，但有 k(k + 1)/2 个方差和协方差。

- 3. 如果只需要均值或只需要方差矩阵，请调用 mean() 或 variance()（或 quadvariance()）。如果两者都需要，调用 meanvariance() 而非分别调用两个函数（或调用 meanvariance() 而非分别调用 mean() 和 quadvariance()）可以节省 CPU 时间。

节省量并不大——仅节省了一次 mean() 计算——但 rows(X) 越大，节省量越大。

得到组合结果后，可以通过以下方式高效地将其拆分为各个组成部分：

```
: var = meanvariance(X)
: means = var[., 1]
: var = var[|2, 1 \ ...|]
```

### Conformability

| 函数 | X | w | 结果 |
|---|---|---|---|
| mean(X, w) | n × k | n × 1 或 1 × 1（可选，默认 w = 1） | 1 × k |

| 函数 | X | w | 结果 |
|---|---|---|---|
| variance(X, w), covariance(X, w), correlation(X, w), quadcorrelation(X, w) | n × k | n × 1 或 1 × 1（可选，默认 w = 1） | k × k |

| 函数 | X | w | 结果 |
|---|---|---|---|
| meanvariance(X, w), quadmeanvariance(X, w) | n × k | n × 1 或 1 × 1（可选，默认 w = 1） | (k + 1) × k |

### Diagnostics

所有函数在计算中都会跳过包含缺失值的行，除非所有行都包含缺失值。在这种情况下，返回的结果将全为缺失值。

### Also see

[M-4] statistical — 统计函数

## [M-5] mindouble() — Minimum and maximum nonmissing value

### Syntax

real scalar mindouble()

real scalar maxdouble()

real scalar smallestdouble()

### Description

mindouble() 返回最大的负非缺失值。

maxdouble() 返回最大的正非缺失值。

smallestdouble() 返回 \( \epsilon \) 的最小全精度值，其中 \( \epsilon > 0 \)。\( \epsilon \) 的最大全精度值，其中 \( \epsilon < 0 \) 为 −smallestdouble()。

### Remarks

所有非缺失值 \( x \) 都将满足 \( \text{mindouble}() \leq x \leq \text{maxdouble}() \)。

所有缺失值 \( m \) 都满足 \( m > \text{maxdouble}() \)。

缺失值还满足 \( m \geq \)。

在当前实现 Stata 和 Mata 的所有计算机上（即遵循 IEEE 标准的计算机）：

| 函数 | 精确十六进制值 | 近似十进制值 |
|---|---|---|
| mindouble() | -1.ffffffffffffX+3ff | -1.7977e+308 |
| smallestdouble() | +1.0000000000000X-3fe | 2.2251e-308 |
| epsilon(1) | +1.0000000000000X-034 | 2.2205e-016 |
| maxdouble() | +1.ffffffffffffX+3fe | 8.9885e+307 |

最小的缺失值（. < a < ... < .z）为 +1.000000000000X+3ff。

请勿将 smallestdouble() 与更有趣的值 epsilon(1) 混淆。smallestdouble() 是 \( \epsilon \) 的最小全精度值，其中 \( \epsilon > 0 \)。epsilon(1) 是使 \( \epsilon + 1 > 1 \) 成立的最小 \( \epsilon \) 值；另请参见 [M-5] epsilon()。

### Conformability

| 函数 | 结果 |
|---|---|
| mindouble(), maxdouble(), smallestdouble() | 1 × 1 |

### Diagnostics

无。

### Reference

Linhart, J. M. 2008. Mata Matters：溢出、下溢和 IEEE 浮点格式。Stata Journal 8: 255–268。

### Also see

- [M-5] epsilon() — 单位舍入误差（机器精度）
- [M-4] utility — 矩阵实用函数

## [M-5] minindex() — Indices of minimums and maximums

### Syntax

```
void minindex(real vector v, real scalar k, i, w)
```

```
void maxindex(real vector v, real scalar k, i, w)
```

结果在 i 和 w 中返回。

i 将是一个实型列向量。

w 将是一个 K × 2 的实型矩阵，K ≤ |k|。

### Description

minindex(v, k, i, w) 在 i 和 w 中返回 v 的 k 个最小值的索引。

maxindex(v, k, i, w) 作用相同，但返回的是 k 个最大值的索引。

minindex() 可以在 k < 0 时调用；此时它等价于 maxindex()。

maxindex() 可以在 k < 0 时调用；此时它等价于 minindex()。

### Remarks

注释按以下标题呈现：

- 当 v 所有值均唯一时使用函数
- 当 v 有重复（并列）值时使用函数
- 总结

注释以 minindex() 为例表述，但同样适用于 maxindex()。

#### 当 v 所有值均唯一时使用函数

考虑 v = (3,1,5,7,6)。

- 1. minindex(v, 1, i, w) 返回 i = 2，这意味着 v[2] 是 v 中的最小值。
- 2. minindex(v, 2, i, w) 返回 i = (2,1)'，这意味着 v[2] 是 v 的最小值，而 v[1] 是第二小的值。
- ...
- 5. minindex(v, 5, i, w) 返回 i = (2,1,3,5,4)'，这意味着 v 中的有序值为 v[2]、v[1]、v[3]、v[5] 和 v[4]。
- 6. minindex(v, 6, i, w)、minindex(v, 7, i, w) 等等，返回与 (5) 相同的结果，因为五元素向量中只有五个最小值。

当 v 的值唯一时，w 中返回的值无关紧要。

- - 在 (1) 中，w 将是 (1, 1)。
- - 在 (2) 中，w 将是 (1, 1\2, 1)。
- - ...
- - 在 (5) 中，w 将是 (1, 1\2, 1\3, 1\4, 1\5, 1)。

w 的第二列记录并列值的数量。由于 v 中的值都是唯一的，w 的第二列将全为 1。如果你不确定 v 中的值是否唯一，请编写

```
if (allof(w[.,2], 1)) {
/* uniqueness assumption false */
}
```

#### 当 v 有重复（并列）值时使用函数

考虑 v = (3, 2, 3, 2, 3, 3)。

- 1. minindex(v, 1, i, w) 返回 i = (2, 4)'，这意味着存在一个最小值，并且它在 v 的两个元素中重复出现，即 v[2] 和 v[4]。

在这里，w 将是 (1, 2)，但你可以忽略它。i 中有两个值对应同一个最小值。

当 k==1 时，rows(i) 等于 v 中对应最小值的观测数量，w[1,2] 也是如此。

- 2. minindex(v, 2, i, w) 返回 i = (2, 4, 1, 3, 5, 6)' 和 w = (1, 2\3, 4)。

首先看 w。w 的第一行是 (1, 2)，这表明 v 的第一组最小值的索引从 i[1] 开始，包含两个元素。因此，第一组最小值的索引是 i[1] 和 i[2]（这些最小值分别是 v[1[1]] 和 v[1[2]]，当然相等）。

w 的第二行是 (3, 4)，这表明 v 的第二组最小值的索引从 i[3] 开始，包含四个元素：i[3]、i[4]、i[5] 和 i[6]（即 1、3、5 和 6）。

总之，rows(w) 记录返回的最小值数量。w[m, 1] 记录第 m 个最小值在 i 中的起始位置（它从 i[w[m, 1]] 开始）。w[m, 2] 记录并列值的总数。因此，可以通过以下代码遍历最小值和并列值：

```
minindex(v, k, i, w)
for (m=1; m<=rows(w); m++) {
for (j=w[m,1]; j<=w[m,1]+w[m,2]; j++) {
/* i[j] is the index in v of an mth minimum */
}
}
```

- 3. minindex(v, 3, i, w)、minindex(v, 4, i, w) 等等，返回与 (2) 相同的结果，因为对于 v = (3, 2, 3, 2, 3, 3)，只有两个最小值。

#### 总结

考虑 minindex(v, k, i, w)。将返回

w = [ i1 n1 ; i2 n2 ; ... ] : w : K x 2, K <= |k|
i = [ j1 ; j2 ; j3 ; j4 ; ... ; ... ]
注释：
<- i[1] 是第一组最小值的起始位置 } 包含 n1 个值
<- i[2] 是第二组最小值的起始位置 } 包含 n2 个值
等等。
i : x m . m = n1 + n2 + ...

j1, j2, ..., 是 v 中的索引。

### Conformability

| 输入： | |
|---|---|
| v: | n × 1 或 1 × n |
| k: | 1 × 1 |
| 输出： | |
| i: | L × 1, L ≥ K |
| w: | K × 2, K ≤ |k| |

### Diagnostics

如果 i 或 w 是视图，minindex(v, k, i, w) 和 maxindex(v, k, i, w) 将因错误而中止。

在 minindex(v, k, i, w) 和 maxindex(v, k, i, w) 中，获取最小值和最大值时会忽略 v 中的缺失值。

在上面的示例中，我们将输入向量 v 显示为行向量。它也可以是列向量；这没有区别。

在 minindex(v, k, i, w) 中，输入参数 k 指定要获取的最小值数量。k 可以为零。如果 k 为负数，则获得 -k 个最大值。

同样，在 maxindex(v, k, i, w) 中，输入参数 k 指定要获取的最大值数量。k 可以为零。如果 k 为负数，则获得 -k 个最小值。

minindex() 和 maxindex() 设计用于 k 相对于 length(v) 较小的情况；否则，请参见 [M-5] sort() 中的 order()。





### 另请参见

- [M-5] minmax() — 最小值和最大值
- [M-4] utility — 矩阵实用函数

## [M-5] minmax() — 最小值和最大值

### 语法

- real colvector rowmin(real matrix X)
- real rowvector colmin(real matrix X)
- real scalar min(real matrix X)
- real colvector rowmax(real matrix X)
- real rowvector colmax(real matrix X)
- real scalar max(real matrix X)
- real matrix rowminmax(real matrix X)
- real matrix colminmax(real matrix X)
- real rowvector minmax(real matrix X)
- real matrix rowminmax(real matrix X, real scalar usemiss)
- real matrix colminmax(real matrix X, real scalar usemiss)
- real rowvector minmax(real matrix X, real scalar usemiss)
- real colvector rowmaxabs(numeric matrix A)
- real rowvector colmaxabs(numeric matrix A)

### 描述

这些函数返回 X 的指示最小值和最大值。

rowmin(X) 返回 X 中每行的最小值，colmin(X) 返回每列的最小值，min(X) 返回总体最小值。X 中包含缺失值的元素将被忽略。

rowmax(X) 返回 X 中每行的最大值，colmax(X) 返回每列的最大值，max(X) 返回总体最大值。X 中包含缺失值的元素将被忽略。

rowminmax(X) 在一个 r × 2 矩阵中返回 X 中每行的最小值和最大值；colminmax(X) 在一个 2 × c 矩阵中返回每列的最小值和最大值；minmax(X) 返回总体最小值和最大值。X 中包含缺失值的元素将被忽略。

rowmin()、colmin() 和 minmax() 的两参数版本允许您指定如何处理缺失值。指定值为 0 的第二个参数与使用这些函数的单参数版本相同。在两参数版本中，如果第二个参数不为零，则在确定最小值和最大值时，缺失值将被视为所有其他值：非缺失值 < . < .a < ... < .z。

rowmaxabs(A) 和 colmaxabs(A) 返回与 rowmax(abs(A)) 和 colmax(abs(A)) 相同的结果。其优势是矩阵 abs(A) 永远不会被形成或存储，因此这些函数使用更少的内存。

### 维度一致性

- rowmin(X), rowmax(X):
  - X: r × c
  - result: r × 1

- colmin(X), colmax(X):
  - X: r × c
  - result: 1 × c

- min(X), max(X):
  - X: r × c
  - result: 1 × 1

- rowminmax(X, usemiss):
  - X: r × c
  - usemiss: 1 × 1
  - result: r × 2

- colminmax(X, usemiss):
  - X: r × c
  - usemiss: 1 × 1
  - result: 2 × c

- minmax(X, usemiss):
  - X: r × c
  - usemiss: 1 × 1
  - result: 1 × 2

- rowmaxabs(A):
  - A: r × c
  - result: r × 1

- colmaxabs(A):
  - A: r × c
  - result: 1 × c

### 诊断

当整行包含缺失值时，row*() 函数返回相应最小值或最大值的缺失值。

当整列包含缺失值时，col*() 函数返回相应最小值或最大值的缺失值。

当整个矩阵包含缺失值时，min() 和 max() 返回缺失值。

### 另请参见

- [M-5] minindex() — 最小值和最大值的索引
- [M-4] mathematical — 重要数学函数
- [M-4] utility — 矩阵实用函数

## [M-5] missing() — 统计缺失值和非缺失值

### 语法

- real rowvector colmissing(numeric matrix X)
- real colvector rowmissing(numeric matrix X)
- real scalar missing(numeric matrix X)

- real rowvector colnonmissing(numeric matrix X)
- real colvector rownonmissing(numeric matrix X)
- real scalar nonmissing(numeric matrix X)
- real scalar hasmissing(numeric matrix X)

### 描述

这些函数返回缺失值或非缺失值的指示计数。

colmissing(X) 返回 X 中每列的缺失值计数。rowmissing(X) 返回每行的缺失值计数，missing(X) 返回总体计数。

colnonmissing(X) 返回 X 中每列的非缺失值计数。rownonmissing(X) 返回每行的非缺失值计数，nonmissing(X) 返回总体计数。

如果 X 包含缺失值，hasmissing(X) 返回 1；如果 X 不包含缺失值，则返回 0。

### 注释

```
colnonmissing(X) == rows(X) :- colmissing(X)
rownonmissing(X) == cols(X) :- rowmissing(X)
nonmissing(X) == rows(X)*cols(X) - missing(X)
```

### 维度一致性

- colmissing(X), colnonmissing(X):
  - X: r × c
  - result: 1 × c

- rowmissing(X), rownonmissing(X):
  - X: r × c
  - result: r × 1

- missing(X), nonmissing(X), hasmissing(X):
  - X: r × c
  - result: 1 × 1

### 诊断

无。

### 另请参见

- [M-5] editmissing() — 编辑矩阵以处理缺失值
- [M-4] utility — 矩阵实用函数

## [M-5] missingof() — 适当的缺失值

### 语法

```
transformof scalar missingof(transmorphic matrix A)
```

### 描述

missingof(A) 返回与 A 具有相同元素类型的缺失值：

- 如果 A 是实数，则返回实数缺失值；
- 如果 A 是复数，则返回复数缺失值；
- 如果 A 是指针，则返回 NULL；
- 如果 A 是字符串，则返回 ""。

### 注释

missingof() 在创建与另一个矩阵类型相同的空矩阵时很有用：例如。

```
newmat = J(rows(x), cols(x), missingof(x))
```

### 维度一致性

```
missingof(A):
A:  r × c
result:  1 × 1
```

### 诊断

无。

### 另请参见

[M-4] utility — 矩阵实用函数

## [M-5] mod() — 取模

### 语法

```
real matrix mod(real matrix x, real matrix y)
```

### 描述

mod(x, y) 返回 x 相对于 y 的逐元素取模。mod() 的定义为

mod(x, y) = x - y * trunc(x/y)

### 维度一致性

mod(x, y):
x: r1 × c1
y: r2 × c2, x and y r-conformable
result: max(r1,r2) × max(c1,c2) (elementwise calculation)

### 诊断

当任一参数为缺失值或 y = 0 时，mod(x, y) 返回缺失值。

### 另请参见

[M-4] scalar — 标量数学函数

## [M-5] moptimize() — 模型优化

### 语法

如果您是第一次阅读此条目，请跳转至“描述”和“注释”，尤其是“注释”下的 moptimize() 问题数学表述。

语法在以下标题下呈现：

- 步骤 1：初始化
- 步骤 2：最大化或最小化问题的定义
- 步骤 3：执行优化或执行单次函数求值
- 步骤 4：发布、显示或获取结果
- 所有步骤中使用的实用函数
- M 的定义
- 设置问题
- 指定因变量
- 指定自变量
- 指定约束
- 指定权重变量
- 指定调查数据
- 指定簇和面板
- 指定优化技术
- 指定初始值
- 对目标函数执行一次求值
- 对目标函数执行优化
- 跟踪目标函数的优化
- 指定收敛准则
- 访问结果
- 存储结果
- 高级函数
- 求值器的语法
- 类型 I 求值器的语法
- 类型 II 求值器的语法
- 类型 I^g 求值器的语法
- 类型 II^g 求值器的语法
- 类型 q 求值器的语法
- 将额外信息传递给求值器
- 实用函数

### 步骤 1：初始化

```
M = moptimize_init()
```

### 步骤 2：最大化或最小化问题的定义

在每个函数中，最后一个参数都是可选的。如果指定了该参数，函数将设置值并返回 void。如果未指定，则不做任何更改，而是返回当前设置的值。

```
(various) optimize_init_which(M, {"max"|"min"})
(various) optimize_init_evaluator(M, &functionname())
(various) optimize_init_evaluator(M, "programname")
(various) optimize_init_evaluatortype(M, evaluatortype)
(various) optimize_init_negh(M, {"off"|"on"})
(various) optimize_init_touse(M, "tousvarname")
(various) optimize_init_ndeps(M, D)
(various) optimize_init_depvar(M, j, y)
(various) optimize_init_eq.n(M, m)
(various) optimize_init_eq_dependvars(M, i, X)
(various) optimize_init_eq_cons(M, i, {"on"|"off"})
(various) optimize_init_eq_offset(M, i, o)
(various) optimize_init_eq_exposure(M, i, i)
(various) optimize_init_eq_name(M, i, name)
(various) optimize_init_eq_colnames(M, i, names)
(various) optimize_init_eq_coefs(M, i, b0)
(various) optimize_init_constraints(M, C)
(various) optimize_init_search(M, {"on"|"off"})
(various) optimize_init_search_random(M, {"off"|"on"})
(various) optimize_init_search_repeat(M, nr)
(various) optimize_init_search_bounds(M, i, minmax)
(various) optimize_init_search_rescale(M, {"on"|"off"})
```



- (varies) optimize_init_weight(M, w)
- (varies) optimize_init_weighttype(M, weighttype)
- (varies) optimize_init_cluster(M, c)
- (varies) optimize_init_svy(M, { "off"|"on" })
- (varies) optimize_init_by(M, by)
- (varies) optimize_init_nuserinfo(M, n_user)
- (varies) optimize_init_userinfo(M, l, Z)
- (varies) optimize_init_technique(M, technique)
- (varies) optimize_init_vcetype(M, vcetype)
- (varies) optimize_init_nmsimplexdeltas(M, delta)
- (varies) optimize_init_gnweightmatrix(M, W)
- (varies) optimize_init_singularHmethod(M, singularHmethod)
- (varies) optimize_init_conv_maxiter(M, maxiter)
- (varies) optimize_init_conv_warning(M, { "on"|"off" })
- (varies) optimize_init_conv_ptol(M, ptol)
- (varies) optimize_init_conv_vtol(M, vtol)
- (varies) optimize_init_conv_nrtol(M, nrtol)
- (varies) optimize_init_conv_ignorenrtol(M, { "off"|"on" })
- (varies) optimize_init_iterid(M, id)
- (varies) optimize_init_valueid(M, id)
- (varies) optimize_init_tracelevel(M, tracelevel)
- (varies) optimize_init_trace_ado(M, { "off"|"on" })
- (varies) optimize_init_trace_dots(M, { "off"|"on" })
- (varies) optimize_init_trace_value(M, { "on"|"off" })
- (varies) optimize_init_trace_tol(M, { "off"|"on" })
- (varies) optimize_init_trace_step(M, { "off"|"on" })
- (varies) optimize_init_trace_coefdiffs(M, { "off"|"on" })
- (varies) optimize_init_trace_coefs(M, { "off"|"on" })
- (varies) optimize_init_trace_gradient(M, { "off"|"on" })
- (varies) optimize_init_trace_Hessian(M, { "off"|"on" })

```
(varies) moptimize_init_evaluations(M, {"off"|"on"})
```

```
(varies) moptimize_init_verbose(M, {"on"|"off"})
```

## 步骤 3: 执行优化或执行单次函数求值

```
void moptimize(M)
real scalar _moptimize(M)
void moptimize_evaluate(M)
real scalar _moptimize_evaluate(M)
```

## 步骤 4: 发布、显示或获取结果

```
void moptimize_result_post(M [, vctype])
void moptimize_result_display([M [, vctype ]])
real scalar moptimize_result_value(M)
real scalar moptimize_result_value0(M)
real rowvector moptimize_result_eq_coefs(M [, i])
real rowvector moptimize_result_coefs(M)
string matrix moptimize_result_colstripe(M [, i])
real matrix moptimize_result_scores(M)
real rowvector moptimize_result_gradient(M [, i])
real matrix moptimize_result_Hessian(M [, i])
real matrix moptimize_result_V(M [, i])
string scalar moptimize_result_Vtype(M)
real matrix moptimize_result_V_oim(M [, i])
real matrix moptimize_result_V_opg(M [, i])
real matrix moptimize_result_V_robust(M [, i])
```

## 所有步骤中使用的实用函数

- real scalar optimize_result_iterations(M)
- real scalar optimize_result_converged(M)
- real colvector optimize_result_iterationlog(M)
- real rowvector optimize_result_evaluations(M)
- real scalar optimize_result_errorcode(M)
- string scalar optimize_result_errortext(M)
- real scalar optimize_result_returncode(M)
- void optimize_ado_cleanup(M)

- void optimize_query(M)
- real matrix optimize_util_eq_indices(M, i [, i2])
- (varies) optimize_util_depvar(M, j)
  returns y set by optimize_init_depvar(M, j, y), which is usually a real colvector
- real colvector optimize_util_xb(M, b, i)
- real scalar optimize_util_sum(M, real colvector v)
- real rowvector optimize_util_vecsum(M, i, real colvector s, real scalar value)
- real matrix optimize_util_matsum(M, i, i2, real colvector s, real scalar value)
- real matrix optimize_util_matbysum(M, i, real colvector a, real colvector b, real scalar value)
- real matrix optimize_util_matbysum(M, i, i2, real colvector a, real colvector b, real colvector c, real scalar value)
- pointer scalar optimize_util_by(M)

## M 的定义

M，如果已声明，应声明为 transmorphic 类型。M 由 optimize_init() 获得，然后作为参数传递给其他 optimize() 函数。

optimize_init() 返回 M，称为 optimize() 问题句柄。该函数不接受任何参数。M 保存有关优化问题的信息。

## 设置样本

各种 optimize_init_*() 函数用于设置因变量、自变量等的值。设置这些值时，可以指定 Stata 变量名，也可以指定包含数据本身的 Mata 矩阵。函数 optimize_init_touse() 用于在指定 Stata 变量名时指定要使用的样本。

optimize_init_touse(M, "tousevarname") 指定 Stata 数据集中用于标记要包含的观测值的变量名。Stata 变量为非零的观测值将被包含。默认值为 ""，表示使用所有观测值。

仅当在其他 optimize_init_*() 函数中指定 Stata 变量名时，才需要指定 tousevarname，即使如此也不是必需的。当通过 Mata 矩阵（无论是视图还是非视图）直接指定数据时，设置 tousevar 没有任何效果。

## 指定因变量

D 和 j 索引因变量：

| 索引 | 说明 |
|---|---|
| D | 因变量数量，D >= 0 |
| j | 因变量索引，1 <= j <= D |

D 和 j 是实标量。

您一次设置一个因变量。在特定的优化问题中，您可能没有因变量，或者因变量的数量多于方程数量。

optimize_init_depvar(M, j, y) 将第 j 个因变量设置为 y。y 可以是包含 Stata 变量名的字符串标量，该变量名又包含第 j 个因变量的值，或者 y 可以是直接包含这些值的实列向量。

optimize_init_depvars(M, D) 设置因变量的总数。您可以在定义因变量之前设置 D，这可以略微加快执行速度，但这不是必需的，因为 D 会自动设置为最大 j。

## 指定自变量

自变量在参数中定义，或者等价地说，在方程中定义。参数和方程这两个词意思相同。m、i 和 l2 索引参数：

| 索引 | 说明 |
|---|---|
| m | 参数（方程）数量，m >= 1 |
| i | 方程索引，1 <= i <= m |
| l2 | 方程索引，1 <= l2 <= m |
| m、i 和 l2 是实标量。 | |

要优化的函数是 f(p1, p2, ..., pm)。第 i 个参数（方程）定义为

pi = Xi x bi' + oi + ln(ui) + b0i

其中

| | |
|---|---|
| pi: Ni x 1 |（第 i 个参数） |
| Xi: Ni x ki |（Ni 个观测值上的 ki 个自变量） |
| bi: 1 x ki |（待拟合的系数） |
| oi: Ni x 1 |（偏移形式中的曝光量/偏移量，可选） |
| ti: Ni x 1 |（曝光形式中的曝光量/偏移量，可选） |
| b0i: 1 x 1 |（常数或截距，可选） |

任何一项都可以省略。参数最常见的形式为 pi = Xi x bi' + b0i（标准模型）、pi = Xi x bi'（无常数模型）和 pi = b0i（仅常数模型）。

此外，定义 b = 1 x K 为整个系数向量，也就是说，

b = [b1, [b01,] ... b2, [b02,] ...]

这是因为 bi 是 1 x ki（i = 1, 2, ..., m），所以 b 是 1 x K，其中 K = sum ki + ci，ci 为 1 表示方程 i 包含截距，否则为 0。请注意，如果存在常数或截距，b0i 不包含它，但 b 包含所有系数，包括截距。b 称为完整的系数集。

参数通过以下函数一次定义一个：

- moptimize_init_eq_n(M, m) 设置参数的数量。使用此函数是可选的；m 将从您发出的其他 optimize_init_eq_*() 函数中自动确定。

- moptimize_init_eq_indepvars(M, i, X) 将 X 设置为第 i 个参数的数据（自变量）。X 可以是包含 Stata 变量名的 1 x ki 字符串行向量，也可以是包含空格分隔相同名称的字符串标量，或者 X 可以是包含自变量数据的 Ni x ki 实矩阵。将 X 指定为 "" 以省略项 Xi x bi'，例如在拟合仅常数模型时。默认值为 ""。

- moptimize_init_eq_cons(M, i, "on" | "off") 指定第 i 个参数的方程是否包含 b0i（常数或截距）。指定 "on" 以包含 b0i，"off" 以排除它。默认值为 "on"。





moptimize_init_eq_offset(M, i, o) 指定第 i 个参数方程中的 oi。o 可以是包含 Stata 变量名的字符串标量，也可以是包含偏移量的 N × 1 实型列向量。默认值为 ""，表示省略项 oi。参数不能同时包含 oi 和 ln(fi) 项。

moptimize_init_eq_exposure(M, i, t) 指定第 i 个参数方程中 ln(ti) 项的 ln(ti)。t 可以是包含 Stata 变量名的字符串标量，也可以是包含曝光值的 N × 1 实型列向量。默认值为 ""，表示省略项 ln(ti)。

moptimize_init_eq_name(M, i, name) 指定用于在输出中标记第 i 个参数的字符串标量 name。默认值为使用自动生成的名称。

moptimize_init_eq_colnames(M, i, names) 指定用于在输出中标记第 i 个参数系数的 1 × k_i 字符串行向量 names。默认值为使用自动生成的名称。

## 指定约束

可以对系数 b 施加线性约束，这些约束可以在方程内部或方程之间。

moptimize_init_constraints(M, Cc) 指定一个 R × K + 1 实型矩阵 Cc，该矩阵对 1 × K 的完整系数集合 b 施加 R 个线性限制。可将 Cc 视为 (Cc, c)：C × R × K 和 c: R × 1。优化将在约束 Cb' = c 下进行。默认值为无约束。

## 指定权重或调查数据

您可以指定权重，一旦指定，一切将自动完成，前提是您使用提供的实用函数实现评估器。

moptimize_init_weight(M, w) 指定权重变量或数据。w 可以是包含 Stata 变量名的字符串标量，也可以是直接包含权重值的实型列向量。默认值为 ""，表示无权重。

moptimize_init_weighttype(M, weighttype) 指定 w 的处理方式。weighttype 可以是 "fweight"、"aweight"、"pweight" 或 "iweight"。您可以先设置 w 再设置 weighttype，或反之亦然。如果设置了 w 但未设置 weighttype，则假定为 "fweight"。如果设置了 weighttype 但未设置 w，则忽略 weighttype。默认 weighttype 为 "fweight"。

或者，您可以通过使用 moptimize_init_svy() 从 Stata 继承完整的调查设置。如果这样做，请勿使用 moptimize_init_weight()、moptimize_init_weighttype() 或 moptimize_init_cluster()。使用调查设置时，一切几乎都是自动的，前提是您使用提供的实用函数实现评估器。条件是您的评估器必须是 lf、lf*、gf 或 q 类型的评估器。

moptimize_init_svy(M, { "off"|"on" }) 指定是否应使用 Stata 的调查设置。默认值为 "off"。使用调查设置会将默认 wtype 更改为 "svy"，这等同于 "robust"。

## 指定簇和面板

聚类是指称为簇的组内观测值可能存在非独立性。簇变量在簇内取相同的值，在簇之间取不同的值。设置簇变量后，您无需做任何特殊操作，但需注意，仅当使用 lf、lf*、gf 或 q 类型的评估器时才允许聚类。moptimize_init_cluster() 允许您设置簇变量。

面板是指只能在面板层面计算且没有逐观测分解的似然函数或其他目标函数。与簇不同，这些面板似然函数计算困难，需要使用 d 或 gf 类型的评估器。面板变量在面板内取相同的值，在面板之间取不同的值。moptimize_init_by() 允许您设置面板变量。

您可以同时设置簇变量和面板变量，但需小心，因为对于大多数似然函数，面板在数学上要求嵌套在簇内。

moptimize_init_cluster(M, c) 指定簇变量。c 可以是包含 Stata 变量名的字符串标量，也可以是直接包含簇值的实型列向量。默认值为 ""，表示无聚类。如果指定了聚类，默认 vce 类型将变为 "robust"。

moptimize_init_by(M, by) 指定面板变量，并指定只有面板层面的计算才有意义。by 可以是包含 Stata 变量名的字符串标量，也可以是直接包含面板 ID 值的实型列向量。默认值为 ""，表示无面板。如果指定了面板，默认 vce 类型保持不变，但如果使用 opg 方差估计器，则会修改 opg 计算，使其在面板层面进行聚类。

## 指定优化技术

技术是指用于求解优化问题的数值方法。默认值为 Newton-Raphson 最大化。

moptimize_init_which(M, {"max"|"min"}) 设置是查找目标函数的最大值还是最小值。默认值为 "max"。

moptimize_init_technique(M, technique) 指定用于查找最大化或最小化目标函数的系数向量 b 的技术。允许的值为

| technique | Description |
|---|---|
| "nr" | 修正的 Newton-Raphson 方法 |
| "dfps" | Davidon-Fletcher-Powell 方法 |
| "bfgs" | Broyden-Fletcher-Goldfarb-Shanno 方法 |
| "bhhh" | Berndt-Hall-Hall-Hausman 方法 |
| "nm" | Nelder-Mead 方法 |
| "gn" | Gauss-Newton（二次优化） |

默认值为 "nr"。

您可以通过在空格分隔的列表中指定两个或多个技术，在 "nr"、"dfps"、"bfgs" 和 "bhhh" 之间切换。默认情况下，moptimize() 会在切换到下一个算法之前使用某个算法进行五次迭代。要指定不同的迭代次数，请在技术后面包含次数。例如，指定 `moptimize_init_technique(M, "bhhh 10 nr 1000")` 请求 `moptimize()` 使用 Berndt–Hall–Hall–Hausman 算法执行 10 次迭代，然后使用修正的 Newton–Raphson 算法执行 1,000 次迭代，接着再切换回 Berndt–Hall–Hall–Hausman 算法执行 10 次迭代，如此类推。该过程将持续到收敛或超过 `maxiter` 为止。

`moptimize_init_singularHmethod(M, singularHmethod)` 指定在优化过程中如果发现 Hessian 矩阵奇异且 `technique` 要求 Hessian 矩阵为满秩时应采取的操作。允许的值为

| singularHmethod | Description |
|---|---|
| "marquardt" | 修正的 Marquardt 算法 |
| "hybrid" | 最速下降法与 Newton 法的混合 |

默认值为 "marquardt"。
"hybrid" 等同于 `ml` 的 `difficult` 选项；参见 [R] `ml`。

`moptimize_init_nmsimplexdeltas(M, delta)` 用于 Nelder–Mead（也称为技术 `nm`）。此函数设置要使用的 `delta` 值；连同初始参数，用于构建 Nelder–Mead 所需的单纯形。仅在 Nelder–Mead 情况下才需要使用此函数。`delta` 中的值必须至少是 `ptol` 的 10 倍。初始单纯形将为 `{p, p + (d1, 0, ..., 0), p + (0, d2, 0, ..., 0), ..., p + (0, 0, ..., 0, dk)}`。

## 指定初始值

初始值是您可选择指定的值，通过搜索过程得到起始值，然后用作优化技术的第一次迭代。即，

initial values →(searching) starting values →(optimization technique)→ final results

初始值按参数指定。

`moptimize_init_eq_coefs(M, i, b0)` 将第 `i` 个参数的系数初始值设置为 `b0`：`1 × (k_i + c_i)`。默认值为 `(0, 0, ..., 0)`。

以下函数控制是否使用搜索来改进初始值以生成更好的起始值。除了选择一组预设的硬编码起始值外，还有两种其他方法可用于改进初始值：随机和重缩放。默认情况下，随机处于关闭状态，重缩放处于开启状态。您可以使用其中一种、另一种或两者皆用。

`moptimize_init_search(M, {"on"|"off"})` 决定是否尝试通过搜索技术改进初始值。默认值为 `"on"`。如果指定 `"off"`，则初始值即为起始值。

`moptimize_init_random(M, {"off"|"on"})` 决定是否尝试使用随机方法改进初始值。默认值为 `"off"`。当初始值是或可能是不可行时，建议使用随机方法。不可行是指无法计算函数，这在机械上对应于用户编写的评估器返回缺失值。随机方法很少能改进可行的初始值。当初始值是或可能是不可行时，它效果良好。





moptimize_init_search_repeat(M, nr) 控制在启用随机方法时尝试随机值的次数。默认值为 10。

moptimize_init_search_bounds(M, l, minmax) 指定随机搜索的边界。minmax 是一个 1 x 2 实数行向量，包含第 i 个参数（方程）的最小值和最大值。默认值为 (., .)，表示没有下界和上界。

moptimize_init_search_rescale(M, {"on"|"off"}) 决定是否尝试重新缩放。默认值为 "on"。重新缩放是一种确定性（非随机）方法。它通常也能改善初始值，并通常减少优化技术所需的后续迭代次数。

## 对目标函数进行一次求值

moptimize_evaluate(M) 和 _moptimize_evaluate(M) 在初始值处对函数进行一次求值。可以使用 moptimize_result(*()) 访问结果，包括基于一阶和二阶导数的结果。

moptimize_evaluate() 和 _moptimize_evaluate() 的作用相同，唯一的区别在于：如果出现问题，moptimize_evaluate() 会以非零返回码中止，而 _moptimize_evaluate() 返回实数标量错误代码。不可行的初始值是一个错误。

求值在初始值处进行，而不是在起始值处，即使启用了搜索，此规则也适用。如果要在起始值处进行求值，则将 maxiter 设置为 0 执行优化。

## 对目标函数进行优化

moptimize(M) 和 _moptimize(M) 执行优化。这两个例程的作用相同：它们仅在出现问题时的行为有所不同。moptimize() 不返回任何内容并以错误中止。_moptimize() 返回一个实数标量错误代码。moptimize() 最适合交互式使用，并且通常足以用于不希望考虑优化可能失败的程序中。

优化过程如下：

- 1. 使用初始值创建起始值。计算起始值处的函数值。如果结果为缺失值，则起始值被声明为不可行。moptimize() 以返回码 430 中止；_moptimize() 返回一个非零错误代码，该代码通过 moptimize_result_returncode() 映射到 430。此步骤称为迭代 0。

- 2. 将起始值传递给技术以产生更好的值。通常这涉及技术计算一阶和二阶导数（数值或解析），然后在适当方向上多次步进，但不同技术对此可能有所不同。一般来说，技术执行其所谓的一次迭代，其结果是产生更好的值。这些新值随后成为起始值，过程重复。

如果新的系数向量不可行（导致缺失值），则认为一次迭代失败。然后会尝试恢复，如果这些尝试成功，优化将继续。如果它们失败，moptimize() 会以错误中止，而 _moptimize() 返回一个非零错误代码。

可能出现其他问题，例如奇异海森矩阵或无法找到更好的值。会进行各种修复，优化将继续。这些不被视为失败。

此步骤称为迭代 1、2 等等。

- 3. 步骤 2 将持续进行，直到过程收敛或超过最大迭代次数（`maxiter`）。由于 `maxiter` 而停止不被视为错误。完成后，程序员应检查 `moptimize_result_converged()`。

如果优化成功，即 `moptimize()` 不中止或 `_moptimize()` 返回 0，则可以使用 `moptimize_result_*()` 函数访问结果。

## 跟踪优化

moptimize() 和 _moptimize() 将生成类似以下的输出

```
Iteration 0:   f(p) = ..........
Iteration 1:   f(p) = ..........
```

你可以将 _f_(_p_) 更改为“log likelihood”或任何你想要的内容。你也可以更改“Iteration”。

moptimize_init_iterid(_M_, _id_) 设置用于在迭代日志中标记迭代的字符串。_id_ 是一个字符串标量。默认值为 "Iteration"。

moptimize_init_valueid(_M_, _id_) 设置用于在迭代日志中标记目标函数值的字符串。_id_ 是一个字符串标量。默认值为 "f(p)"。

优化期间可以显示其他结果，在调试评估器时这很有用。这称为跟踪执行。

moptimize_init_tracelevel(_M_, _tracelevel_) 指定优化过程中要显示的输出。允许的值为

| tracelevel | 每次迭代显示的内容 |
|---|---|
| "none" | 无 |
| "value" | 函数值 |
| "tolerance" | 之前 + 收敛值 |
| "step" | 之前 + 步进信息 |
| "coefdiffs" | 之前 + 参数相对差异 |
| "parmdiffs" | 与 "coefdiffs" 相同 |
| "coefs" | 之前 + 参数值 |
| "params" | 与 "coefs" 相同 |
| "gradient" | 之前 + 梯度向量 |
| "hessian" | 之前 + 海森矩阵 |

默认值为 "value"。

设置 `tracelevel` 是一种快捷方式。其他跟踪函数允许你打开和关闭单个功能。在以下内容中，文档化的默认值是当 `tracelevel` 为 "value" 时的默认值。

moptimize_init_trace_ado(_M_, {"off"|"on"}) 跟踪作为 ado 文件编写的评估器的执行。本手册条目不讨论此主题。默认值为 "off"。

moptimize_init_trace_dots(M, { "off"|"on" }) 每次调用评估器时显示一个点。默认值为 "off"。

moptimize_init_trace_value(M, { "on"|"off" }) 在每次迭代开始时显示函数值。默认值为 "on"。

moptimize_init_trace_tol(M, { "off"|"on" }) 在每次迭代结束时显示与有效收敛准则进行比较的计算结果值。默认值为 "off"。

moptimize_init_trace_step(M, { "off"|"on" }) 显示迭代内的步进。列出目标函数值以及 forward 或 backward 单词。默认值为 "off"。

moptimize_init_trace_coeffdiffs(M, { "off"|"on" }) 显示上一次迭代中大于系数容差 ptol 的系数相对差异。默认值为 "off"。

moptimize_init_trace_coefs(M, { "off"|"on" }) 在每次迭代开始时显示系数。默认值为 "off"。

moptimize_init_trace_gradient(M, { "off"|"on" }) 在每次迭代开始时显示梯度向量。默认值为 "off"。

moptimize_init_trace_Hessian(M, { "off"|"on" }) 在每次迭代开始时显示海森矩阵。默认值为 "off"。

## 指定收敛准则

收敛基于由四个参数控制的几条规则：maxiter、ptol、vtol 和 nrtol。第一条规则不是收敛规则，而是停止规则，由 maxiter 控制。

moptimize_init_conv_maxiter(M, maxiter) 指定最大迭代次数。如果超过此数字，优化将停止，结果将发布到可通过 moptimize_result.*() 函数访问的位置，就像已实现收敛一样。但是，moptimize_result.converged() 设置为 0 而不是 1。默认 maxiter 是 Stata 的 c(maxiter)，通常为 16,000。

moptimize_init_conv_warning(M, { "on"|"off" }) 指定在调用此停止规则时是否显示警告消息“convergence not achieved”。默认值为 "on"。

通常，在停止规则生效之前就会发生收敛。收敛准则是三个实数标量值的函数：ptol、vtol 和 nrtol。设

- b = 完整的系数集
- b_prior = 上一次迭代的 b 值
- v = 目标函数值
- v_prior = 上一次迭代的 v 值
- g = 本次迭代的梯度向量
- H = 本次迭代的海森矩阵



为最大化定义，

```
C_ptol:   mreldif(b, b_prior) <= ptol
C_vtol:   reldif(v, v_prior) <= vtol
C_nrtol:  g * invsym(-H) * g' < nrtol
C_concave: -H is positive semidefinite
```

对于最小化，请考虑 -f(j) 的最大化。当以下条件满足时，即判定收敛：

```
(C_ptol | C_vtol) & C_nrtol & C_concave
```

上述内容适用于基于导数的优化，目前除 "nm"（Nelder-Mead）外的所有技术均适用。在 Nelder-Mead 情况下，准则为

```
C_ptol:   mreldif(vertices of R) <= ptol
C_vtol:   reldif(R) <= vtol
```

其中 R 是单纯形上的最小值和最大值。当 C_ptol | C_vtol 时，即判定收敛。

ptol、vtol 和 nrtol 的值由以下函数设置：

- moptimize_init_conv_ptol(M, ptol) 设置 ptol。默认值为 1e-6。
- moptimize_init_conv_vtol(M, vtol) 设置 vtol。默认值为 1e-7。
- moptimize_init_conv_nrtol(M, nrtol) 设置 nrtol。默认值为 1e-5。
- moptimize_init_conv_ignorentol(M, {"off"|"on"}) 设置是否始终将 C_nrtol 视为 true，这实际上会从收敛规则中移除 nrtol 准则。默认值为 "off"。

## 访问结果

成功执行优化或成功执行单次函数求值后，您可以显示结果、将结果发布到 Stata 或访问单个结果。

要显示结果，请使用 moptimize_result_display()。

```
moptimize_result_display(M) displays estimation results. Standard errors are shown using the default vctype.
```

```
moptimize_result_display(M, vctype) displays estimation results. Standard errors are shown using the specified vctype.
```

此外，还有一种语法用于在结果发布到 Stata 后使用，我们将在下文讨论。

```
moptimize_result_display() without arguments (not even M) displays the estimation results currently posted in Stata.
```

vctype 指定如何计算估计量的方差-协方差矩阵（VCE）。允许的值为

| vctype | Description |
|---|---|
| "" | 使用技术的默认值 |
| "oim" | 观测信息矩阵 |
| "opg" | 梯度外积 |
| "robust" | Huber/White/三明治估计量 |
| "svy" | 调查估计量；等效于 robust |

默认 vctype 为 oim，但对于 bhhh 技术除外，此时为 opg。如果使用了 survey、pweights 或 clusters，默认值将变为 robust 或 svy。

顺便说一句：如果在初始化期间设置了 moptimize_init_vctype()，则会更改默认值。

```
moptimize_init_vctype(M, vctype), vctype being a string scalar, resets the default vctype.
```

要将结果发布到 Stata，请使用 moptimize_result_post()。

moptimize_result_post(M) 将估计结果发布到 Stata，其中可以使用 Mata 函数 moptimize_result_post()（不带参数）或 Stata 命令 ereturn display（参见 [P] ereturn）进行显示。发布的 VCE 将使用默认 vctype。

moptimize_result_post(M, vctype) 执行相同操作，但 VCE 将使用指定的 vctype。

其余的 moptimize_result*() 函数仅返回请求的结果。无论结果是否已发布或之前显示过，均无影响。

moptimize_result_value(M) 返回目标函数的实标量值。

moptimize_result_value0(M) 返回起始值处目标函数的实标量值。

moptimize_result_eq_coefs(M [, i]) 返回第 i 个方程的 1 × (ki + ci) 系数行向量。如果 i ≥ . 或省略参数 i，则返回 1 × K 的完整系数集。

moptimize_result_coefs(M) 返回 1 × K 的完整系数集。

moptimize_result_colstripe(M [, i]) 返回一个 (ki + ci) × 2 的字符串矩阵，对于第 i 个方程，第一列包含方程名，第二列包含系数名。如果 i ≥ . 或省略参数 i，则结果为 K × 2。

moptimize_result_scores(M) 返回一个 N × M（评估器类型 lf 和 lf*）、N × K（评估器类型 gf）或 L × K（评估器类型 q）的实矩阵，包含逐观测得分。对于所有其他评估器类型，返回 J(0,...,)。对于评估器类型 lf 和 lf*，得分定义为目标函数对参数的导数。对于评估器类型 gf，得分定义为目标函数对系数的导数。对于评估器类型 q，得分定义为 L 个独立元素对系数的导数。

moptimize_result_gradient(M [, i]) 返回第 i 个方程的 1 × (ki + ci) 梯度行向量。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的 1 × K 梯度。梯度定义为目标函数对系数的导数。

moptimize_result_Hessian(M[, i]) 返回第 i 个方程的 (k+i)×(k+i) 黑森矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的 K×K 黑森矩阵。黑森矩阵定义为目标函数对系数的二阶导数。

moptimize_result_V(M[, i]) 返回根据默认 vctype 计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。

moptimize_result_Vtype(M) 返回包含默认 vctype 的字符串标量。

moptimize_result_Vown(M[, i]) 返回作为负黑森矩阵（观测信息矩阵）的逆计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。

moptimize_result_Vopg(M[, i]) 返回作为梯度外积的逆计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。如果与 lf、lf*、gf 或 q 以外的评估器类型一起使用 moptimize_result_Vopg()，则返回适当维度的零矩阵。

moptimize_result_Vrobust(M[, i]) 返回通过三明治估计量计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。如果与 lf、lf*、gf 或 q 以外的评估器类型一起使用 moptimize_result_Vrobust()，则返回适当维度的零矩阵。

moptimize_result_iterations(M) 返回包含已执行迭代次数的实标量。

moptimize_result_converged(M) 如果已实现收敛，则返回包含 1 的实标量，否则返回 0。

moptimize_result_iterationlog(M) 返回一个实列向量，包含每次迭代结束时的目标函数值。最多返回最后 20 次迭代，每行一个。

moptimize_result_errorcode(M) 返回包含最近一次运行的优化或函数求值的错误代码的实标量。如果没有错误，错误代码为 0。此函数仅在 moptimize() 或 moptimize_evaluate() 之后有用，因为非下划线版本在出现问题时会中止并报错。

moptimize_result_errortext(M) 返回包含与 moptimize_result_errorcode() 对应的错误文本的字符串标量。

moptimize_result_returncode(M) 返回包含与 moptimize_result_errorcode() 对应的 Stata 返回代码的实标量。

以下错误代码及其对应的 Stata 返回代码仅适用于 moptimize()。要查看其他错误代码及其对应的 Stata 返回代码，请参见 [M-5] optimize()。

| Error code | Return code | Error text |
| :--- | :--- | :--- |
| 400 | 1400 | 无法找到可行值 |
| 401 | 491 | Stata 程序评估器返回错误 |
| 402 | 198 | 当评估器为 Stata 程序时，需要视图 |
| 403 | 198 | Stata 程序评估器需要 touse 变量 |

## Stata 评估器

以下函数仅在您的评估器为 Stata 程序而非 Mata 函数时有用。

moptimize_ado_cleanup(M) 删除所有带有 ML_ 前缀的全局宏。如果指定了权重，还会删除临时权重变量。

## 高级函数

这些函数并非真正高级，只是很少使用。

moptimize_init_verbose(M, { "on" | "off" }) 指定是否显示错误消息。默认值为 "on"。

moptimize_init_evaluations(M, { "off" | "on" }) 指定系统是否计算评估器被调用的次数。默认值为 "off"。

moptimize_result_evaluations(M) 返回一个 1 × 3 的实行向量，包含评估器被调用的次数，前提是 moptimize_init_evaluations() 已设置为 on。内容分别为以下目的的调用次数：1) 计算目标函数，2) 计算目标函数及其第一阶导数，3) 计算目标函数及其第一阶和第二阶导数。如果 moptimize_init_evaluations() 已设置为 off，则返回 (0,0,0)。

## 评估器语法

评估器是您编写的一个程序，用于计算正在优化的函数的值，并可选地计算该函数的第一阶和第二阶导数。您编写的评估器由 moptimize() 函数调用。

评估器可以采用五种编写风格，称为类型 lf、d、lf*、gf 和 q。evaluatortype（可在 moptimize_init_evaluatortype() 中可选指定）指定评估器的编写风格。允许的值为



| evaluatortype | Description |
|---|---|
| "lf0" | function() 返回 N × 1 列向量值 |
| "d0" | function() 返回标量值 |
| "d1" | 与 "d0" 相同，并返回梯度行向量 |
| "d2" | 与 "d1" 相同，并返回 Hessian 矩阵 |
| "d1debug" | 与 "d1" 相同，但检查梯度 |
| "d2debug" | 与 "d2" 相同，但检查梯度和 Hessian |
| "lf0" | function() 返回 N × 1 列向量值 |
| "lf1" | 与 "lf0" 相同，并返回方程级得分矩阵 |
| "lf2" | 与 "lf1" 相同，并返回 Hessian 矩阵 |
| "lf1debug" | 与 "lf1" 相同，但检查梯度 |
| "lf2debug" | 与 "lf2" 相同，但检查梯度和 Hessian |
| "gf0" | function() 返回 N × 1 列向量值 |
| "gf1" | 与 "gf0" 相同，并返回得分矩阵 |
| "gf2" | 与 "gf1" 相同，并返回 Hessian 矩阵 |
| "gf1debug" | 与 "gf1" 相同，但检查梯度 |
| "gf2debug" | 与 "gf2" 相同，但检查梯度和 Hessian |
| "q0" | function() 返回列向量值 |
| "q1" | 与 "q0" 相同，并返回得分矩阵 |
| "q1debug" | 与 "q1" 相同，但检查梯度 |

如果未设置，默认值为 "lf"。

"q" 评估器与技术 "gn" 一起使用。

返回的梯度为 1 × K 行向量。

返回的 Hessian 为 K × K 矩阵。

下面概述了每种评估器类型的示例。

您必须使用 moptimize_init_evaluator() 和 moptimize_init_evaluatortype() 函数告诉 moptimize() 评估器的标识和类型。

moptimize_init_evaluator(M, &functionname()) 设置您在 Mata 中编写的评估器函数的标识。

moptimize_init_evaluator(M, "programname") 设置您在 Stata 中编写的评估器程序的标识。

moptimize_init_evaluatortype(M, evaluatortype) 向 moptimize() 告知您编写的评估器样式。evaluatortype 是上表中的字符串标量。默认值为 "lf"。

moptimize_init_negh(M, { "off"|"on" }) 设置您编写的评估器是返回 H 还是 −H（即 Hessian 或 Hessian 的负值），如果它返回 Hessian 的话。这是为了与 Stata ml 命令的早期版本保持向后兼容性（参见 [R] ml）。现代评估器返回 H。默认值为 "off"。

## 类型 lf 评估器的语法

```
lfeval(M, b, fv):
```

```
inputs:
M: problem definition
b: coefficient vector
outputs:
fv: N x 1, N = # of observations
```

### 注意：

- 1. 目标函数为 f() = colsum(fv)。
- 2. 当 f() 为对数似然函数时，对数似然值必须可对观测值求和。
- 3. 适用于除 gn 以外的任何技术。
- 4. 可与 robust、clustering 和 survey 一起使用。
- 5. 如果无法进行评估，则返回包含缺失值的 fv（fv = .）。

## 类型 d 评估器的语法

```
deval(M, todo, b, fv, g, H):
```

```
inputs:
M: problem definition
todo: real scalar containing 0, 1, or 2
b: coefficient vector
outputs:
fv: real scalar
g: 1 x K, gradients, K = # of coefficients
H: K x K, Hessian
```

### 注意：

- 1. 目标函数为 f() = fv。
- 2. 适用于任何对数似然函数或任何函数。
- 3. 适用于除 gn 和 bhhh 以外的任何技术。
- 4. 不可与 robust、clustering 或 survey 一起使用。
- 5. deval() 必须始终填充 fv，如果 todo >= 1 则填充 g，如果 todo = 2 则填充 H。对于类型 d0，todo 始终为 0。对于类型 d1 和 d1debug，todo 为 0 或 1。对于类型 d2 和 d2debug，todo 为 0、1 或 2。
- 6. 如果无法进行评估，则返回 fv = 。

## 类型 lf* 评估器的语法

```
lfeval(M, todo, b, fv, S, H):
```

inputs:
M: 问题定义
todo: 包含 0、1 或 2 的实标量
b: 系数向量

outputs:
fv: N x 1。N = 观测值数量
S: N x m，得分，m = 方程数（参数数）
H: K x K。Hessian，K = 系数数

### 注意：

- 1. 目标函数为 f() = colsum(fv)。
- 2. 类型 lf* 是类型 lf 的一种变体，允许用户提供解析导数。尽管 lf* 可用于任意函数，但其设计初衷是用于 f() 为对数似然函数且对数似然值可对观测值求和的情况。
- 3. 适用于除 gn 以外的任何技术。
- 4. 可与 robust、clustering 和 survey 一起使用。
- 5. 始终返回 fv。如果 todo >= 1 则返回 S，如果 todo = 2 则返回 H。对于类型 lf0，todo 始终为 0。对于类型 lf1 和 lf1debug，todo 为 0 或 1。对于类型 lf2 和 lf2debug，todo 为 0、1 或 2。
- 6. 如果无法进行评估，则返回包含缺失值的 fv（fv = .）。

## 类型 gf 评估器的语法

```
gfeval(M, todo, b, f, S, H):
```

inputs:
M: 问题定义
todo: 包含 0、1 或 2 的实标量
b: 系数向量

outputs:
fv: L x 1，值，L = 独立元素数量
S: L x K，得分，K = 系数数
H: K x K。Hessian

### 注意：

- 1. 目标函数为 f() = colsum(fv)。
- 2. 类型 gf 是类型 lf* 的一种变体，放宽了对数似然函数必须可对观测值求和的要求。gf 特别适用于使用 bhhh 技术拟合面板数据模型。此时 L 为面板数量。
- 3. 适用于除 gn 以外的任何技术。
- 4. 可与 robust、clustering 和 survey 一起使用。
- 5. 始终返回 fv。如果 todo >= 1 则返回 S，如果 todo = 2 则返回 H。对于类型 gf0，todo 始终为 0。对于类型 gf1 和 gf1debug，todo 为 0 或 1。对于类型 gf2 和 gf2debug，todo 为 0、1 或 2。
- 6. 如果无法进行评估，则返回 fv = 。

## 类型 q 评估器的语法

```
qeval(M, todo, b, r, S)
```

inputs:
M: 问题定义
todo: 包含 0 或 1 的实标量
b: 系数向量
outputs:
r: L x 1 的独立元素
S: L x m，得分，m = 参数数

### 注意：

- 1. 类型 q 用于二次优化。目标函数为 f() = r'Wr，其中 r 由 qeval() 返回，W 之前通过 moptimize_init_gnweightmatrix() 设置（如下所述）。
- 2. 仅适用于 gn 和 mm 技术。
- 3. 始终返回 r，如果 todo = 1 则返回 S。对于类型 q0，todo 始终为 0。对于类型 q1 和 q1debug，todo 为 0 或 1。不存在类型 q2。
- 4. 如果无法进行评估，则返回包含缺失值的 r，或 r = 。

在初始化期间使用 moptimize_init_gnweightmatrix() 设置矩阵 W。

moptimize_init_gnweightmatrix(M, W) 设置实矩阵 W：L x L，仅由类型 q 评估器使用。目标函数为 r'Wr。如果未设置 W 且通过 moptimize_init_weight() 设置了观测权重 w，则 W = diag(w)。如果未设置 w，则 W 为单位矩阵。

当您使用 moptimize_init_gnweight() 设置 W 时，moptimize() 不会生成稳健 VCE。

## 向评估器传递额外信息

除评估器接收的参数外，您还可以安排向评估器发送额外信息。使用 `moptimize_init_userinfo()` 指定要发送的额外信息。

moptimize_init_userinfo(M, i, Z) 指定第 i 个额外信息为 Z。i 是实标量。第一个额外信息应为 1；第二个为 2；依此类推。Z 可以是任何内容。不会复制 Z。

moptimize_init_userinfo(M, n_user) 指定要发送的额外信息的总数。设置 n_user 是可选的；它将从您发出的 moptimize_init_userinfo() 调用中自动确定。

在您的评估器内部，您通过 moptimize_util_userinfo() 访问该信息。

moptimize_util_userinfo(M, i) 返回由 moptimize_init_userinfo() 设置的 Z。

## 实用函数

有多种实用函数可帮助编写评估器以及处理 moptimize_result*() 函数返回的结果。

第一组实用函数在编写评估器时很有用，且第一组返回所有评估器都需要的结果。

moptimize_util_depvar(M, j) 返回一个 N x 1 列向量，包含第 j 个因变量的值，即由 moptimize_init_depvar(M, j, ...) 设置的值。

moptimize_util_xb(M, b, i) 返回一个 Ni x 1 列向量，包含第 i 个参数的值，通常为 Xi * b' + b0i，但可能复杂到如 Xi * b' + ot + ln(i) + b0i。

处理评估器的输入后，以下函数有助于进行评估器所需的计算。

moptimize_util_sum(M, v) 返回列向量 v 的“总和”。此函数用于要求返回总体目标函数值而非逐个观测结果的评估器。通常，moptimize_util_sum() 返回 sum(v)，但在您使用 moptimize_init_weight() 指定了权重，或因使用 moptimize_init_svy() 而存在隐含权重的情况下，将返回适当加权后的总和。使用 moptimize_util_sum() 对对数似然值求和。

moptimize_util_vecsum(M, i, s, value) 类似于 moptimize_util_sum()，但用于梯度。梯度定义为 f() 对系数的偏导数向量。某些评估器类型要求您的评估器能够返回此向量。尽管如此，通常以参数而非系数来编写评估器更容易，而此函数处理参数梯度到所需系数梯度的映射。

输入 s 是一个 Ni x 1 列向量，包含每个观测值的 df/dpi。df/dpi 是目标函数的偏导数，但相对于第 i 个参数而非第 i 组系数。moptimize_util_vecsum() 接受 s 并返回 1 x (ki + ci) 的汇总梯度。此外，如果有权重，也会将其计入计算中。





如果你有多个方程，则需要为每个方程调用 moptimize_util_vecsum() m 次，然后将各个结果连接成一个向量。

value 在 moptimize_util_vecsum() 的计算中不起作用，不过 value 应指定为从 moptimize_util_sum() 获得的结果。如果这样做不方便，则将 value 设为任何非缺失值。如果无法从参数空间到向量空间进行计算，或者原始参数空间导数中有任何缺失值，value 将被更改为缺失值。请记住，当无法进行计算时，评估器应为目标函数返回缺失值。因此，将目标函数的值存储在 value 中可确保在需要时你的评估器会返回缺失值。

moptimize_util_matsum(M, i, i2, s, value) 与 moptimize_util_vecsum() 类似，但用于 Hessian 矩阵（二阶导数矩阵）。

输入 s 是一个 N x 1 协向量，包含每个观测值的 d²f/dpidpj，moptimize_util_matsum() 返回 (K + i) x (K + i2) 求和的 Hessian 矩阵。此外，如果有权重，也会计入计算。

如果你有 m > 1 个方程，则需要调用 moptimize_util_matsum() m × (m+1)/2 次，然后将结果合并为一个对称矩阵。

value 在计算中不起作用，其工作方式与在 moptimize_util_vecsum() 中相同。

moptimize_util_matbysum() 是一种附加的 f-speed，用于在你拥有面板数据且对数似然函数的值仅在面板层面存在时进行 moptimize_util_matbysum() 计算。moptimize_util_matbysum(M, i, a, b, value) 用于进行对角线计算，moptimize_util_matbysum(M, i, i2, a, b, c, value) 用于进行非对角线计算。

这是一个高级主题；有关完整描述，请参见 Gould, Pitblado, and Poi (2010, 136–138)。在应用链式法则将结果从参数空间转换为系数空间时，可以使用 moptimize_util_matbysum() 进行部分计算，并使用 moptimize_util_matbysum() 进行其余计算。value 不起作用，其工作方式与其他辅助函数中的相同。当 by 已设置时，有时会使用 moptimize_util_matbysum()，这是通过 moptimize_init_by(M, by) 完成的。除非 by 已设置，否则永远不需要 moptimize_util_matbysum()。

moptimize_util_matbysum(M, i, a, b, value) 实现的公式是

```
\sum_{j=1}^N \left( \sum_{t=1}^{T_j} a_{jt} \right) \left( \sum_{t=1}^{T_j} b_{jt} X'_{jt} \right) \left( \sum_{t=1}^{T_j} b_{jt} X_{jt} \right)
```

moptimize_util_matbysum(M, i, i2, a, b, c, value) 实现的公式是

```
\sum_{j=1}^N \left( \sum_{t=1}^{T_j} a_{jt} \right) \left( \sum_{t=1}^{T_j} b_{jt} X'_{jt} \right) \left( \sum_{t=1}^{T_j} c_{jt} X_{jt} \right)
```

moptimize_util_by() 返回一个指向使用 moptimize_init_by() 设置的组标识符向量的指针。该向量可与 panelsetup() 一起用于执行面板层面计算。

其他实用函数在评估器内部或外部都很有用。其中更有用的一个是 moptimize_util_eq_indices()，它允许两个或三个参数。

moptimize_util_eq_indices(M, i) 返回一个 1 x 2 向量，可与范围下标一起用于从任何 1 x K 向量（即与完整系数向量兼容的任何向量）中提取与第 i 个方程相关的部分。

moptimize_util_eq_indices(M, i1, i2) 返回一个 2 x 2 矩阵，可与范围下标一起用于从任何 K x K 矩阵（即行和列与完整方差矩阵兼容的任何矩阵）中提取与第 i 个和第 i2 个方程相关的部分。

例如，设 b 为 1 x K 完整系数向量，可能通过传递给评估器获得，也可能通过 b = moptimize_result_coefs(M) 获得。那么 b[moptimize_util_eq_indices(M, i)] 就是第 i 个方程的 1 x (ki + ci) 系数向量。

设 V 为通过 V = moptimize_result_V(M) 获得的 K x K 完整方差矩阵。那么 V[moptimize_util_eq_indices(M, i1, i1)] 是第 i 个方程的 (ki + ci) x (ki + ci) 方差矩阵。V[moptimize_util_eq_indices(M, i1, i2)] 是第 i 个和第 j 个方程之间的 (ki + ci) x (kj + cj) 协方差矩阵。

最后，还有一个实用函数可能在你感到困惑时提供帮助：moptimize_query()。

moptimize_query(M) 以可读形式显示你通过 moptimize_init.*() 函数设置的所有内容，以及系统的状态。

## 描述

moptimize() 函数寻找最大化或最小化 f(p1, p2, ..., pm) 的系数 (b1, b2, ..., bm)，其中 p_i = X_i × b_i 是 b_i 与数据的线性组合。moptimize() 的用户编写 Mata 函数或 Stata 程序来评估 f(p1, p2, ..., pm)。数据可以位于 Mata 矩阵中，也可以位于当前驻留在内存中的 Stata 数据集中。

moptimize() 特别适用于获得最大似然模型、最小卡方模型、最小平方残差模型等模型的解。

## 注释

注释按以下标题呈现：

- moptimize() 与 Stata 的 ml 和 Mata 的 optimizer() 的关系
- moptimize() 问题的数学表述
- 从数学表述填充 moptimize()
- 类型 lf 评估器
- 类型 d0、d1 和 q 评估器
- 使用类型 d 的示例
- 使用类型 lf* 的示例

## moptimize() 与 Stata 的 ml 和 Mata 的 optimize() 的关系

moptimize() 是 Mata 和 Stata 的顶级优化例程。这是 Stata 中大多数官方优化估计器使用的例程。

话虽如此，Stata 的 ml 命令——参见 [R] ml——提供了 Mata moptimize() 的大部分功能，并且 ml 更易于使用。事实上，ml 使用 moptimize() 执行优化，ml 只不过是提供更友好界面的外壳。如果你有想要拟合的最大似然模型，我们建议你使用 ml 而不是 moptimize()。当你需要或希望在 Mata 环境中工作，或希望实现拟合某类模型的专用系统时，请使用 moptimize()。

还要注意 Mata 的 optimize() 函数；参见 [M-5] optimize()。moptimize() 寻找最大化或最小化 f(p1, p2, ..., pm) 的系数 (b1, b2, ..., bm)，其中 p1 = Xi × bi，optimize() 处理问题的简化形式，即寻找最大化或最小化 f() 的常数 (p1, p2, ..., pm)。moptimize() 是拟合 Weibull 模型的合适例程，但如果你只需要估计某总体 Weibull 分布的固定参数，moptimize() 就大材小用了，而 optimize() 使用起来会更容易。

这三个例程都相互关联。Stata 的 ml 使用 moptimize() 进行数值工作。moptimize() 反过来又使用 optimize() 执行某些计算，包括参数搜索。optimize() 并无不足之处，只是它无法有效处理参数由系数和数据的线性组合给出的模型。

## moptimize() 问题的数学表述

我们在数学上描述 moptimize() 解决的问题，不仅是为了固定符号和便于沟通，还因为数学符号与 moptimize() 函数之间存在一一对应关系。仅用以下符号写出你的问题，就能清楚你需要哪些 moptimize() 函数以及你的参数应该是什么。

在接下来的内容中，我们将稍微简化数学。例如，我们即将声称 p_i = Xi × bi + ci，但在语法部分，你会看到 p_i = Xi × bi + ci + ln(ti) + ci。在这里我们省略了 ci 和 ln(ti)，因为它们很少使用。我们还将省略一些其他细节。上文语法部分下的问题陈述是完整准确的陈述。我们还将略有不同地使用字体。在语法部分，我们遵循编程惯例使用斜体。在接下来的内容中，我们将使用粗体表示矩阵和向量，使用斜体表示标量，以便你更容易跟踪数学。因此，在本节中，我们将写 bi，而在语法下我们会写 bi；无论字体如何，它们的含义相同。

函数 moptimize() 寻找系数

```
b = ((b1, c1), (b2, c2), ..., (bm, cm))
```

其中

```
b1: 1 x k1,   b2: 1 x k2,   ...,   bm: 1 x km
c1: 1 x 1,    c2: 1 x 1,    ...,   cm: 1 x 1
```

以最大化或最小化函数

```
f(p1, p2, ..., pm: Y1, Y2, ..., YD)
```



其中

p1 = X1 x b1' :+ c1, X1 : N1 x k1
p2 = X2 x b2' :+ c2, X2 : N2 x k2
.
.
.
pm = Xm x bm' :+ cm, Xm : Nm x km

并且其中 y1, y2, ..., yD 的维度为任意。

通常，N1 = N2 = ... = Nm，模型被认为是在 N 个观测值的数据上拟合的。同样，列向量 y1, y2, ..., yD 通常称为因变量，每个向量也包含 N 个观测值。

作为示例，让我们使用上述记法写出线性回归的最大似然估计器。我们以通常的方式陈述问题，但使用类 Mata 的记法：

给定数据 y: N x 1 和 X: N x k，求 ((b, c), s^2) 以拟合

y = X x b' :+ c + u

其中 u 的元素服从 N(0, s^2) 分布。对数似然函数为

ln L = sum_j ln(normalden(y_j - (X_j x b' :+ c), 0, sqrt(s^2)))

其中 normalden(x, mean, sd) 返回指定均值和标准差的高斯正态分布在 x 处的密度；参见 [M-5] normal()。

上述内容在 moptimize() 术语中是一个两参数或等价地说是两方程模型。可能有许多系数，但似然函数可以用两个参数来表示，即 p1 = X x b' :+ c 和 p2 = s^2。以下是在 moptimize() 记法中陈述的问题：

求系数

b = ((b1, c1), (c2))

其中

b1: 1 x k
c1: 1 x 1, c2: 1 x 1

以最大化

f(p1, p2; y) = sum_j ln(normalden(y - p1, 0, sqrt(p2)))

其中

p1 = X x b1' :+ c1, X : N x k
p2 = c2

并且其中 y 是 N x 1。

请注意，在这种记法中，回归系数 (b1, c1) 起次要作用，即确定 p1。也就是说，要优化的函数 f()——这里是对数似然函数——是用 p1 和 p2 表示的。你将编写用于评估 f() 的程序也将用 p1 和 p2 表示，从而抽象化所拟合的特定回归模型。无论回归是 mpg 对 weight，还是 log income 对 age、education 和 experience，你用于计算 f() 的程序都将保持不变。唯一会改变的是 y 和 X 的定义，你将分别将它们传达给 moptimize()。

这种安排还有另一种选择。我们可以在不编写新代码的情况下平凡地推广线性回归。请注意，方差 s^2 由 p2 给出，目前我们有 p2 = c2，即一个常数。moptimize() 允许参数为常数，但同样允许它们由线性组合给出。因此，与其定义 p2 = c2，不如我们可以定义 p2 = X2 x b2' + c2。如果我们这样做，就会有一个第二个线性方程，允许方差按观测值变化。就 moptimize() 而言，该问题与原始问题相同。

## 从数学语句填充 moptimize()

我们示例问题的数学陈述如下：

```
Find coefficients
b = ((b1, c1), (c2))
```

```
b1: 1 x k          c2: 1 x 1
c1: 1 x 1
```

以最大化

```
f(p1, p2; y) = sum_j ln(normalden(y - p1, 0, sqrt(p2)))
```

其中

```
p1 = X x b1' + c1,       X : N x k
p2 = c2
```

并且其中 y 是 N x 1。

执行优化的相应代码如下

```
. sysuse auto
. mata:
: function linregeval(transmorphic M, real rowvector b,
>         real colvector lnf)
{
    real colvector p1, p2
    real colvector y1
    p1 = moptimize_util_xb(M, b, 1)
    p2 = moptimize_util_xb(M, b, 2)
    y1 = moptimize_util_depvar(M, 1)
    lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
}
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

运行上述代码的结果如下：

```
. sysuse auto
(1978 Automobile Data)
. mata:
------------------------------------------------- mata (type end to exit) -----
: function linregeval(transmorphic M, real rowvector b, real colvector lnf)
> {
>         real colvector p1, p2
>         real colvector y1
>         p1 = moptimize_util_xb(M, b, 1)
>         p2 = moptimize_util_xb(M, b, 2)
>         y1 = moptimize_util_depvar(M, 1)
>         lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
> }
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
        initial:       f(p) = -1e+07   (could not be evaluated)
        feasible:      f(p) = -122864.706
        rescale:       f(p) = -243.04355
        rescale eq:    f(p) = -236.58999
        Iteration 0:   f(p) = -236.58999  (not concave)
        Iteration 1:   f(p) = -227.46719
        Iteration 2:   f(p) = -208.62547  (backed up)
        Iteration 3:   f(p) = -194.42006
        Iteration 4:   f(p) = -194.20252
        Iteration 5:   f(p) = -194.18313
        Iteration 6:   f(p) = -194.18306
        Iteration 7:   f(p) = -194.18306
: moptimize_result_display(M)
```

| mpg | 系数 | 标准误 | z | P>|z| | 95% 置信区间 |
|---|---|---|---|---|---|
| eq1 | | | | | |
| weight | -.0058979 | .0006241 | -10.58 | 0.000 | -.007111 | -.0036847 |
| foreign | -1.650029 | 1.053985 | -1.57 | 0.117 | -3.715748 | .4156903 |
| _cons | 41.6797 | 2.121197 | 19.65 | 0.000 | 37.52223 | 46.83717 |
| eq2 | | | | | |
| _cons | 11.13746 | 1.830987 | 6.08 | 0.000 | 7.546789 | 14.72613 |

## 类型 lf 评估器

现在让我们解释一下我们编写的代码，即

```
: function linregeval(transmorphic M, real rowvector b,
>real colvector lnf)
{
    real colvector p1, p2
    real colvector y1
    p1 = moptimize_util_xb(M, b, 1)
    p2 = moptimize_util_xb(M, b, 2)
    y1 = moptimize_util_depvar(M, 1)
    lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
}
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

我们首先定义了用于评估似然函数的函数——我们将该函数命名为 linregeval()。名称由我们选择。之后，我们通过输入 M = moptimize_init() 开始一个优化问题，使用 moptimize_init.*() 函数描述问题，通过输入 moptimize() 执行优化，并使用 moptimize_result_display() 显示结果。

函数 `linregeval()` 是类型 `lf` 评估器的一个示例。有几种不同的评估器类型，包括 `d0`、`d1`、`d2`，一直到 `q1`。在所有这些类型中，类型 `lf` 最易于使用，并且是 `moptimize()` 使用的类型，除非我们另有指示。使 `lf` 易于使用的是，我们只需计算似然函数；不需要计算其导数。`lf` 的说明出现在上方 `Syntax` 下的 `Syntax of type lf evaluators` 标题下。

在语法图中，你会看到类型 `lf` 评估器接收三个参数，`M`、`b` 和 `f()`。虽然在 `linregeval()` 中，我们决定将它们命名为 `M`、`b` 和 `lnf`。前两个参数是输入，你的评估器应使用逐观测值的对数似然函数值填充第三个参数。

输入参数是 `M` 和 `b`。`M` 是问题句柄，我们尚未解释。基本上，所有评估器都将 `M` 作为第一个参数接收，并预期将 `M` 传递给它们调用的任何 `optimize*()` 子例程。`M` 实际上包含优化问题的所有详细信息。第二个参数 `b` 是整个系数向量，在 `linregeval()` 的情况下，它将是我们回归的所有系数、常数（截距）和残差的方差。这些细节不重要。相反，你的评估器将 `M` 和 `b` 传递给 `moptimize()` 实用程序，它们会返回你需要的内容。

使用其中一个实用程序是我们的 `linregeval()` 评估器执行的第一个操作：

```
p1 = moptimize_util_xb(M, b, 1)
```

这将返回第一个参数的逐观测值，即：\(X \times b_1 : + c_1\)。`moptimize_util_xb(M, b, 1)` 返回第一个参数，因为指定的最后一个参数是 1。我们以类似方式获得第二个参数：

```
p2 = moptimize_util_xb(M, b, 2)
```

为了评估似然函数，我们还需要因变量。另一个 `moptimize*()` 实用程序将其返回给我们：

```
y1 = moptimize_util_depvar(M, 1)
```

有了 `p1`、`p2` 和 `y1`，我们就可以填充对数似然值了：

```
lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
```

对于类型 `lf` 评估器，你需要返回对数似然函数的逐观测值：`moptimize()` 本身将对它们求和以获得总对数似然。这正是行 `lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))` 所做的。请注意，`y1` 是 \(N \times 1\)，`p1` 是 \(N \times 1\)，`p2` 是 \(N \times 1\)，因此我们计算的 `lnf` 也是 \(N \times 1\)。其他一些评估器类型预期返回一个标量，等于函数的总体值。

定义评估器后，我们可以通过输入以下内容来估计线性回归：

```
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "cons")
: moptimize(M)
: moptimize_result_display(M)





所有估计问题都始于

```
M = moptimize_init()
```

返回的值 M 被称为问题句柄，从那时起，你将把 M 传递给你调用的每个其他 moptimize() 函数。M 包含你问题的详细信息。如果你列出 M，你会看到类似这样的内容：

```
: M
0x15369a
```

0x15369a 实际上就是存储所有这些详细信息的地址。M 究竟如何工作并不重要，但重要的是你要明白 M 是什么。M 就是你的问题。在更复杂的问题中，你可能需要执行嵌套优化。你可能有一个优化问题，而就在它的中间，甚至就在评估其对数似然函数的过程中，你可能需要设置并求解另一个优化问题。你可以这样做。你设置的第一个问题为 M = moptimize_init()。第二个问题你会设置为 M2 = moptimize_init()。moptimize_init() 不在乎你将其结果命名为 M 还是 M2 或其他任何名称，也不在乎你是否使用 M1 或 M2 作为其 moptimize() 函数的参数来指代哪个问题。另一个例子是，你可能有一个优化问题，M = moptimize_init()，并在进行到一半时决定尝试一些大胆的做法。你可以编写 M2 = M，从而复制该问题，将 moptimize*() 函数与 M2 一起使用，而在此期间你的原始问题将保持不变。

获得问题句柄后，即编写了 M = moptimize_init()，你现在需要填写问题的详细信息。你使用 moptimize_init.*() 函数来完成此操作。执行此操作的顺序无关紧要。我们首先告知 moptimize() 评估器函数的身份：

```
: moptimize_init_evaluator(M, &linregval())
```

我们还必须告知 moptimize() linregval() 是哪种类型的评估器函数，可以通过编写以下代码来实现：

```
: moptimize_init_evaluatortype(M, "lf")
```

不过，我们没有费心这样做，因为类型 lf 是默认值。

之后，我们需要告知 moptimize() 因变量的身份：

```
: moptimize_init_depvar(M, 1, "mpg")
```

因变量在 moptimize() 中不扮演任何特殊角色；它们仅仅是被记住，以便可以传递给我们编写的评估器函数。一个问题可能没有因变量，而另一个问题可能有很多因变量。moptimize_init_depvar(M, i, y) 的第二个参数指定正在设置哪个因变量。不要求因变量的数量与方程的数量匹配。在线性回归的情况下，我们有一个因变量和两个方程。

接下来，我们将自变量，或者说系数到参数的映射，设置为参数。当我们编写

```
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
```

我们是在声明存在一个参数，p1 = X1 × b1 : + c1，并且 X1 = (weight, foreign)。因此 b1 包含两个系数，即 p1 = (weight,foreign) × (b11, b12)' : + c1。实际上，我们尚未指定末尾是否存在常数 c1，但如果我们不另行指定，常数将被包含。如果我们想要抑制常数，在编写 moptimize_init_eq_indepvars(M, 1, "weight foreign") 之后，我们会编写 moptimize_init_eq_cons(M, 1, "off")。这里的 1 表示第一个方程，而 "off" 表示关闭常数。

顺便提一下，我们编写了 moptimize_init_eq_indepvars(M, 1, "weight foreign")，从而指定自变量是 Stata 变量 weight 和 foreign，但自变量不必位于 Stata 中。如果我们有一个名为 data 的 74 × 2 矩阵在 Mata 中，并且想要使用它，我们会编写 moptimize_init_eq_indepvars(M, 1, data)。

要定义第二个参数，我们编写

```
: moptimize_init_eq_indepvars(M, 2, "")
```

因此，我们是在声明存在一个参数，p2 = X2 × b2 : + c2，并且 X2 不存在，剩下 p2 = c2，这意味着第二个参数是一个常数。

定义好问题后，我们编写

```
: moptimize(M)
```

以获取解，并编写

```
: moptimize_result_display(M)
```

以查看结果。解获得后，有许多 moptimize_result_*() 函数可供使用。

## 类型 d、lf*、gf 和 q 的评估器

上面我们以类型 lf 的风格编写了评估器函数。moptimize() 提供了另外四种评估器类型——称为类型 d、lf*、gf 和 q——每种都有其用途。

上面使用类型 lf 时，我们需要计算逐观测的对数似然，仅此而已。使用另一种评估器类型，例如类型 d，我们需要计算总体对数似然，以及可选的一阶导数和可选的二阶导数。相应的评估器类型称为 d0、d1 和 d2。类型 d 优于类型 lf，因为如果我们确实计算了导数，那么 moptimize() 可以执行得更快，并且可以产生略微更准确的结果（关于准确性的更多内容见下文），但不涉及数值导数）。这些速度和准确性的提升证明了类型 d1 和 d2 的合理性，但类型 d0 呢？对于许多优化问题，类型 d0 是多余的，只不过是类型 lf 的微小变体。在这些情况下，类型 d0 的合理性在于，如果我们想要编写类型 d1 或类型 d2 评估器，通常最简单的方法是先编写类型 d0 评估器。使其工作，然后向代码中添加所有内容以将我们的类型 d0 评估器转换为类型 d1 评估器，使其工作，然后，如果我们要完全达到类型 d2，添加代码将我们的类型 d1 评估器转换为类型 d2 评估器。

然而，对于其他优化问题，类型 d0 的存在有实质性的理由。类型 lf 要求对数似然函数的逐观测值，而对于某些似然函数，这些值根本不存在。考虑一个面板数据模型。每个面板内可能有观测值，但它们中每一个都没有相应的对数似然值。对数似然函数仅在整个面板范围内定义。类型 lf 无法处理此类问题。类型 d0 可以。

这使得类型 d0 看起来是对类型 lf 的严格改进。类型 d0 可以处理类型 lf 能处理的任何问题，并且还可以处理其他问题。在两者都能处理问题的情况下，使用类型 d0 的唯一额外工作是我们必须对产生的各个值求和；这并不困难。然而，类型 lf 有其他优势。如果你编写类型 lf 评估器，那么无需再写一行代码，你就可以获得方差的稳健估计、调整聚类、考虑调查设计效应等。`moptimize()` 可以完成所有这些操作，因为它拥有逐观测计算的结果。`moptimize()` 可以介入这些逐观测结果的组装过程并修改其执行方式。`moptimize()` 对于 d0 无法做到这一点。

因此，两种方式各有优势。

另一种提供的评估器类型是类型 lf*。类型 lf* 是类型 lf 的一种变体。它还有 lf0、lf1 和 lf2 等子类型。类型 lf* 允许你进行观测级别的导数计算，这意味着结果可以更快、更准确地获得。类型 lf* 设计为在 lf 适用的地方始终可用，这意味着排除了面板数据估计量。作为回报，它提供了类型 lf 提供的所有辅助功能，这意味着可用稳健标准误、聚类和调查数据调整。当你使用类型 lf* 而不是类型 d 时，你会以略有不同的风格编写评估器函数。

类型 gf 是类型 lf* 的一种变体，它放宽了对数似然函数必须可在观测上求和的要求。因此，类型 gf 可以与面板数据模型一起使用，并恢复稳健标准误、聚类和调查数据调整等功能。然而，类型 gf 评估器比类型 lf* 评估器更难编写。

类型 q 用于二次优化的特殊情况。你要么需要它，那么只有类型 q 才行，要么就不需要。

## 使用类型 d 的示例

让我们回到我们的线性回归最大似然估计器。提醒你，这是一个两参数模型，对数似然函数为

```
f(p1, p2; y) = \sum ln(normalden(y - p1, 0, sqrt(p2)))
```

不过，这次我们将方差参数 p2 参数化为标准差的对数，因此我们将写成

```
f(p1, p2; y) = \sum ln(normalden(y - p1, 0, exp(p2)))
```

我们使用哪种参数化在概念上没有区别，但对数参数化收敛稍快，导数也更容易。我们将为该函数实现类型 d2 评估器。为了省去你动笔算纸的麻烦，我们来告诉你导数：

```
df/dp1 = z/s
df/dp2 = z^2 - 1

d2f/dp1^2 = -1/s^2
d2f/dp2^2 = -2 x z^2
d2f/dp1dp2 = -2 x z/s
```





其中

z = (y - p1)/s
s = exp(p2)

此问题的 d2 评估器函数为

```
function linregval2(transmorphic M, real scalar todo,
>         real rowvector b, fv, g, H)
{
        y1 = moptimize_calc_depvar(M, 1)
        p1 = moptimize_calc_xb(M, b, 1)
        p2 = moptimize_calc_xb(M, b, 2)
        s = exp(p2)
        z = (y1-p1)/s
        fv = moptimize_util_sum(M, ln(normalden(y1-p1, 0, s)))
        if (todo==1) {
                s1 = z/s
                s2 = z^2 - 1
                g1 = moptimize_util_vecsum(M, 1, s1, fv)
                g2 = moptimize_util_vecsum(M, 2, s2, fv)
                g = (g1, g2)
                if (todo==2) {
                        h11 = -1/s:^2
                        h22 = -2*z:^2
                        h12 = -2*z/s
                        H11 = moptimize_util_matsum(M, 1,1, h11, fv)
                        H22 = moptimize_util_matsum(M, 2,2, h22, fv)
                        H12 = moptimize_util_matsum(M, 1,2, h12, fv)
                        H = (H11, H12 \\ H12', H22)
                }
        }
}
```

用于对 mpg 关于 weight 和 foreign 进行建模的代码如下

```
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregvald2())
: moptimize_init_evaluatortype(M, "d2")
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

顺便说一下，函数 linregvald2() 不仅适用于类型 d2，也适用于类型 d1 和 d0。我们的函数包含计算一阶和二阶导数的代码，但如果使用类型 d1，todo 永远不会为 2，因此我们代码中的二阶导数部分将被忽略。如果使用类型 d0，todo 永远不会为 1 或 2，因此我们代码中的一阶和二阶导数部分都将被忽略。如果需要，可以删除不必要的代码块。

另外，也可以尝试使用类型 didebug 和 d2debug 运行上述代码。类型 didebug 类似于 d1；二阶导数代码将不会被使用。另外，类型 didebug 几乎会忽略一阶导数代码。我们的程序将被要求进行计算，但 moptimize() 不会使用结果，除非是为了报告我们计算的导数与数值计算的导数之间的比较。这样，我们可以检查程序是否正确。完成此步骤后，我们将转到类型 d2debug，它将检查我们的二阶导数计算。

## 使用类型 lf* 的示例

线性回归问题的 lf2 评估器函数与类型 d2 评估器几乎相同。其区别在于，我们返回的是观测值级别的对数似然，而不是求和后的对数似然。并且，我们返回的是方程级别的得分，这些得分在与链式法则一起使用时可以求和以生成梯度，而不是直接返回梯度向量。从 d2 到 lf2 的转换之所以成为可能，是因为线性回归问题具有逐观测值的特性：如果评估器不打算实现为 lf，则本应始终实现为 lf1 或 lf2，而不是 d1 或 d2。在上面的 d2 评估器中，我们进行了额外工作——对得分求和——其结果是消除了 moptimize() 的某些功能，例如能够自动调整聚类和调查数据。在更合适的类型 d 问题中——即无法实现类型 lf* 评估器的问题——那些得分本就不会首先可用。

lf2 评估器如下

```
function linregrevalIf2(transmorphic M, real scalar todo,
        real rowvector b, fv, S, H)
{
        y1 = moptimize_calc_depvar(M, 1)
        p1 = moptimize_calc_xb(M, b, 1)
        p2 = moptimize_calc_xb(M, b, 2)

        s = exp(p2)
        z = (y1-p1)/s
        fv = ln(normalden(y1-p1, 0, s))
        if (todo>1) {
                s1 = z:s
                s2 = z^2 :- 1
                S = (s1, s2)
                if (todo==2) {
                        h11 = -1/s:^2
                        h22 = -2*z:^2
                        h12 = -2*z:/s
                        mis = 0
                        H11 = moptimize_util_matsum(M, 1,1, h11, mis)
                        H22 = moptimize_util_matsum(M, 2,2, h22, mis)
                        H12 = moptimize_util_matsum(M, 1,2, h12, mis)
                        H = (H11, H12 \\ H12', H22)
                }
        }
}
```

用于对 mpg 关于 weight 和 foreign 进行建模的代码与我们在类型 d2 情况中使用的代码几乎相同。我们必须指定类型 lf2 评估器的名称，并指定其类型为 lf2：

```
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregrevalIf2())
: moptimize_init_evaluatortype(M, "lf2")
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

## 符合性

请参见上文的语法。

## 诊断

所有函数在使用不当时都会中止并报错。

如果 moptimize() 遇到数值困难，它会中止并报错。_moptimize() 不会；相反，它返回一个非零错误代码。

moptimize_result() 函数在调用 moptimize() 或 moptimize_evaluate() 后遇到数值困难时会中止并报错。在 _moptimize() 或 _moptimize_evaluate() 之后运行时，它们不会中止。相反，它们返回一个维度正确的缺失结果，并设置 moptimize_result_errorcode() 和 moptimize_result_errortext()。

> Ludwig Otto Hesse (1811–1874) 出生于普鲁士的柯尼斯堡（现俄罗斯加里宁格勒），并在当地大学学习数学和自然科学，雅可比是他的老师之一，也是他的博士生导师。短期从事学校教学后，他的职业生涯包括在柯尼斯堡、哈雷、海德堡，最后在慕尼黑的各种大学职位，并在那里去世。Hesse 的主要工作在于代数，包括几何、行列式的使用以及变分法。黑森矩阵以他的名字命名，线性和平面方程的 Hesse 标准形式也是如此。
>
> Donald Wesley Marquardt (1929–1997) 出生于纽约，在哥伦比亚大学和特拉华大学获得物理学、数学和统计学学位。39 年来，他在杜邦公司担任统计学家和质量管理与技术中心的创始经理。退休后，Marquardt 创办了自己的咨询公司，并继续在建立质量管理和质量保证标准方面保持国际领导地位。他关于非线性估计的研究被广泛引用。Marquardt 还在岭回归和广义逆回归、混合设计以及不等间距时间序列分析方面做出了重大贡献。

## 参考文献

Gould, W. W., J. S. Pitblado, 和 B. P. Poi. 2010. 《使用 Stata 进行最大似然估计》. 第 4 版. College Station, TX: Stata Press.

Huz, K. 1972. Ludwig Otto Hesse. 载于 C. C. Gillispie (编), 《科学传记词典》第 6 卷, 第 356–358 页. New York: Charles Scribner’s Sons.

Hahn, G. J. 1995. 与 Donald Marquardt 的对话. 《统计科学》 10: 377–393.

## 另请参见

- [M-5] optimize() — 函数优化
- [M-4] mathematical — 重要数学函数
- [M-4] statistical — 统计函数

## [M-5] more() — 创建 --more-- 条件

### 语法

```
void    more()
real scalar   setmore()
void    setmore(real scalar onoff)
void    setmoreonexit(real scalar onoff)
```

### 描述

more() 显示 --more-- 并等待按键。也就是说，如果 more 已打开（通常如此），more() 会执行此操作；否则不执行任何操作。more 可以通过 Stata 的 set more 命令（参见 [R] more）或以下函数打开和关闭。

setmore() 返回 more 是开还是关，编码为 1 和 0。

setmore(onoff) 在 onoff != 0 时将 more 打开，否则将其关闭。

setmoreonexit(onoff) 在当前执行结束时设置 more 为开或关。它对当前设置没有影响。指定的设置将在控制权交回给 Mata 提示符、调用的 ado-file 或 Stata 本身时生效，无论执行是因为 return、exit()、错误还是中止而结束，该设置都将生效。只有第一次调用 setmoreonexit() 具有该效果。后续调用完全没有效果。

### 注释

setmoreonexit() 用于确保如果程序想要临时重置 more 设置，则可以恢复该设置：

```
setmoreonexit(setmore())
setmore(0)
```

只有第一次调用 setmoreonexit() 才有任何效果。这样一来，在各种上下文中使用的子程序也可能包含

```
setmoreonexit(setmore())
setmore(0)
```

如果之前的例程已经执行过此操作，这不会导致恢复错误的 more 设置；但如果子程序是第一个发出 setmoreonexit() 的，它仍会导致恢复正确的设置。





### 符合性

more() 不接受任何参数，并返回 void。

```
setmore():
    result: 1 × 1
```

```
setmore(onoff), setmoreonexit(onoff):
    onoff: 1 × 1
    result: void
```

### 诊断

无。

### 另请参见

- [P] more — 按键后继续
- [M-4] io — I/O 函数

## [M-5] _negate() — 对实矩阵求负

### 语法

void _negate(real matrix X)

### 描述

_negate(X) 会快速地将 X 替换为 -X。

### 备注

编写 _negate(X) 比编写 X = -X 执行速度更快。

但是，编写
B = A
_negate(B)
的执行速度并不比编写
B = -A
更快。

### 符合性

| | |
|---|---|
| X: | r × c |
| result: | void |

### 诊断

无。X 可以是视图。

### 另请参见

[M-4] utility — 矩阵实用函数

## [M-5] norm() — 矩阵和向量范数

### 语法

```
real scalar norm(numeric matrix A)
real scalar norm(numeric matrix A, real scalar p)
```

### 描述

norm(A) 返回 norm(A, 2)。

norm(A, p) 返回指定 p 的 A 的范数值。p 的可能值及其含义取决于 A 是向量还是矩阵。

当 A 为向量时，norm(A, p) 返回

```
sum(abs(A) :^ p) ^ (1/p) if 1 <= p < .
max(abs(A)) if p >= .
```

当 A 为矩阵时，返回的是

| p | norm(A, p) |
|---|---|
| 0 | sqrt(trace(conj(A)'A)) |
| 1 | max(colsum(abs(A))) |
| 2 | max(svdsv(A)) |
| . | max(rowsum(abs(A))) |

### 备注

norm(A) 和 norm(A, p) 计算向量范数和矩阵范数。A 可以是实数或复数，当它是矩阵时，不必是方阵。

上面呈现的公式并非计算中实际使用的公式。在向量范数情况下，当 1 <= p < . 时，该公式应用于 A: /max(abs(A))，然后将结果乘以 max(abs(A))。这可防止数值溢出。在计算 p = 0 的矩阵范数时，也使用了类似的技术，该技术还避免了存储 conj(A)'A。

### 符合性

| | |
|---|---|
| norm(A): | |
| A: | r × c |
| result: | 1 × 1 |
| norm(A, p): | |
| A: | r × c |
| p: | 1 × 1 |
| result: | 1 × 1 |

### 诊断

如果 A 为空，norm() 被定义为返回 0；如果 A 的任何元素缺失，则返回缺失值。

如果 p 超出范围，norm(A, p) 会中止并报错。当 A 为向量时，p 必须大于或等于 1。当 A 为矩阵时，p 必须是 0、1、2 或 .（缺失值）。

如果请求 2-范数且奇异值分解不收敛，norm(A) 和 norm(A, p) 将返回缺失值；这种情况不应发生；参见 [M-5] svd()。

### 另请参见

- [M-4] matrix — 矩阵函数

## [M-5] normal() — 累积分布、逆累积分布和密度

### 语法

### 高斯正态

```
f = normalden(z)
f = normalden(x, sd)
f = normalden(x, mean, sd)
p = normal(z)
z = invnormal(p)
ln(f) = Lnormalden(z)
ln(f) = Lnormalden(x, sd)
ln(f) = Lnormalden(x, mean, sd)
ln(p) = Lnormal(z)
```

### 二项分布

```
p = binomial(z1, z2, rho)
```

### Beta 分布

```
f = betaden(a, b, x)
p = ibeta(a, b, x)
q = ibetatail(a, b, x)
x = invibeta(a, b, p)
x = invibetatail(a, b, q)
```

### 二项分布

```
pk = binomialp(n, k, pi)
p = binomial(n, k, pi)
q = binomialtail(n, k, pi)
pi = invbinomial(n, k, p)
pi = invbinomialtail(n, k, q)
```

### 卡方分布

```
p = chi2(n, x)
q = chi2tail(n, x)
x = invchi2(n, p)
x = invchi2tail(n, q)
```

### Dunnett 多重比较

```
p = dunnetprob(k, df, x)
x = invdunnetprob(k, df, p)
```

### F 分布

```
f = Fden(n1, n2, Fstat)
p = F(n1, n2, Fstat)
q = Ftail(n1, n2, Fstat)
Fstat = invF(n1, n2, p)
Fstat = invFtail(n1, n2, q)
```

### Gamma 分布

```
f = gammaden(a, b, g, x)
p = gammap(a, x)
q = gammaptail(a, x)
x = invgammap(a, p)
x = invgammatail(a, q)
dg/da = dgammapda(a, x)
dg/dx = gammadpdax(a, x)
d2g/da2 = dgammapdada(a, x)
d2g/dadx = dgammapdadx(a, x)
d2g/dx2 = dgammadpdx(a, x)
```

### 超几何分布

```
pk = hypergeometricp(N, K, n, k)
p = hypergeometric(N, K, n, k)
```

### 负二项分布

```
pk = nbinomialp(n, k, p)
p = nbinomial(n, k, p)
q = nbinomialtail(n, k, p)
p = invnbinomial(n, k, p)
pi = invnbinomialtail(n, k, q)
```

### 非中心 Beta 分布

```
f = nbetaden(a, b, L, x)
p = nbeta(a, b, L, x)
x = invnbeta(a, b, L, p)
```

### 非中心卡方分布

```
p = nchi2(n, L, x)
x = invnchi2(n, L, p)
L = npnchi2(n, x, p)
```

### 非中心 F 分布

```
f = nFden(n1, n2, L, F)
q = nFtail(n1, n2, L, F)
F = invnFtail(n1, n2, L, q)
```

### 泊松分布

```
pk = poissonp(mean, k)
p = poisson(mean, k)
q = poissontail(mean, k)
m = invpoisson(k, p)
m = invpoissontail(k, q)
```

### Student's t 分布

```
f = tden(n, t)
q = ttail(n, t)
t = invttail(n, q)
```

### Tukey 学生化极差

```
p = tukeyprob(k, df, x)
x = invtukeyprob(k, df, p)
```

其中：

- 1. 所有函数均返回实数，且所有参数均为实数。
- 2. 左侧符号用于帮助解释返回值的含义：
  - f = 密度值
  - pk = 离散结果 K 的概率，即 Pr(K = k)
  - p = 左累积概率
    - p = Pr(−∞ < 统计量 <= x)（连续型）
    - = Pr(0 <= K <= k)（离散型）
  - q = 右累积概率
    - = 1 − p（连续型）
    - = Pr(K >= k) = 1 − p + pk（离散型）
- 3. 超几何分布。
  - N = 总体中的对象数量
  - K = 总体中具有感兴趣特征的对象数量，K < N
  - n = 样本大小，n < N
  - k = 样本中具有感兴趣特征的对象数量，max(0, n − N + K) <= k <= min(K, n)
- 4. 负二项分布：n > 0，且可以是非整数。

### 描述

上述函数返回密度值、累积分布、逆累积分布，在某一情况下还返回指示概率密度函数的导数。这些函数与同名的 Stata 函数对应，事实上就是 Stata 函数。

有关函数详情，请参见 [D] 函数中的“概率分布和密度函数”。在上述语法图中，部分参数已重命名，以期有助于理解，但函数参数与底层 Stata 函数一一对应。

### 备注

备注按以下标题呈现：

- R-一致性
- 关于 ibinomial() 和 ibinomialtail() 的说明
- 关于 ibeta() 的说明
- 关于 gammap() 的说明

### R-conformability

上述函数通常用于标量参数，并返回标量结果：

```
: x = chi2(10, 12)
: x
.7149434997
```

不过，参数也可以是向量或矩阵。例如：

```
: x = chi2((10,11,12), 12)
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .6363567795   .5543203586  |
+---------------------------------------------+
```

```
: x = chi2(10, (12,12.5,13))
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .7470146767   .7763281832  |
+---------------------------------------------+
```

```
: x = chi2((10,11,12), (12,12.5,13))
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .6727441644   .6309593164  |
+---------------------------------------------+
```

在最后一个示例中，数字分别对应 chi2(10,12)、chi2(11,12.5) 和 chi2(12,13)。

参数要求为 r-一致性（参见 [M-6] 术语表），因此：

```
: x = chi2((10\11\12), (12,12.5,13))
: x
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .7149434997 | .7470146767 | .7763281832 |
| 2 | .6363567795 | .6727441644 | .7066745906 |
| 3 | .5543203586 | .593595568 | .6309593164 |

这对应于

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | chi2(10, 12) | chi2(10, 12.5) | chi2(10, 13) |
| 2 | chi2(11, 12) | chi2(11, 12.5) | chi2(11, 13) |
| 3 | chi2(12, 12) | chi2(12, 12.5) | chi2(12, 13) |

### 关于 invbinomial() 和 invbinomialtail() 的说明

invbinomial(n, k, p) 和 invbinomialtail(n, k, q) 用于计算成功概率 pi 的置信区间。invbinomial() 返回概率 pi，使得在 n 次试验中观察到 k 次或更少成功的概率为 p。invbinomialtail() 返回概率 pi，使得在 n 次试验中观察到 k 次或更多成功的概率为 q。

### 关于 ibeta() 的说明

ibeta(a, b, x) 称为累积 Beta 分布，也称为不完全 Beta 函数 I_x(a, b)。

### 关于 gammap() 的说明

gammap(a, x) 称为累积 Gamma 分布，也称为不完全 Gamma 函数 P(a, x)。

### 符合性

所有函数都要求参数为 r-一致性；参见上文的 R-一致性。返回的是一个矩阵，其行数为参数中的最大行数，列数为参数中的最大列数，包含逐元素计算的结果。

### 诊断

当参数超出范围时，所有函数均返回缺失值。





## 另请参见

- [M-4] statistical — 统计函数

## [M-5] optimize() — 函数优化

### 语法

```
S = optimize_init()

(varies) optimize_init_which(S [, { "max" | "min" } ])
(varies) optimize_init_evaluator(S [, &function()])
(varies) optimize_init_evaluatortype(S [, evaluatortype])
(varies) optimize_init_negh(S { "off" | "on" })
(varies) optimize_init_params(S [, real rowvector initialvalues])
(varies) optimize_init_nmsimplexdeltas(S [, real rowvector delta])
(varies) optimize_init_nmsimplexdelta(S [, real scalar k , X])
(varies) optimize_init_arguments(S [, real scalar K])
(varies) optimize_init_cluster(S , c)
(varies) optimize_init_colstripe(S [, stripe])
(varies) optimize_init_technique(S [, technique])
(varies) optimize_init_singularHmethod(S [, singularHmethod])
(varies) optimize_init_conv_maxiter(S [, real scalar maxiter])
(varies) optimize_init_conv_warning(S { "on" | "off" })
(varies) optimize_init_conv_ptol(S [, real scalar ptol])
(varies) optimize_init_conv_vtol(S [, real scalar vtol])
(varies) optimize_init_conv_ntol(S [, real scalar ntol])
(varies) optimize_init_ignore_rtol(S { "off" | "on" })
(varies) optimize_init_iterid(S [, string scalar id])
(varies) optimize_init_valueid(S [, string scalar id])
(varies) optimize_init_tracelevel(S [, tracelevel])
```

(varies) optimize_init_trace_dots(S, { "off" | "on" })
(varies) optimize_init_trace_value(S, { "on" | "off" })
(varies) optimize_init_trace_tol(S, { "off" | "on" })
(varies) optimize_init_trace_step(S, { "off" | "on" })
(varies) optimize_init_trace_paradiffs(S, { "off" | "on" })
(varies) optimize_init_trace_params(S, { "off" | "on" })
(varies) optimize_init_trace_gradient(S, { "off" | "on" })
(varies) optimize_init_trace_Hessian(S, { "off" | "on" })
(varies) optimize_init_evaluations(S, { "off" | "on" })
(varies) optimize_init_constraints(S [, real matrix Cc])
(varies) optimize_init_verbose(S [, real scalar verbose])

real rowvector optimize(S)
real scalar _optimize(S)
void optimize_evaluate(S)
real scalar _optimize_evaluate(S)

real rowvector optimize_result_params(S)
real scalar optimize_result_value(S)
real scalar optimize_result_value0(S)
real rowvector optimize_result_gradient(S)
real matrix optimize_result_scores(S)
real matrix optimize_result_Hessian(S)
real matrix optimize_result_V(S)
string scalar optimize_result_Vtype(S)
real matrix optimize_result_V_oim(S)
real matrix optimize_result_V_opg(S)
real matrix optimize_result_V_robust(S)
real scalar optimize_result_iterations(S)
real scalar optimize_result_converged(S)
real colvector optimize_result_iterationlog(S)
real rowvector optimize_result_evaluations(S)
real scalar optimize_result_errorcode(S)
string scalar optimize_result_errortext(S)
real scalar optimize_result_returncode(S)

void optimize_query(S)
其中 S（如果已声明）应被声明
transmorphic S
并且在 optimize_init_evaluatortype() 中可选指定的求值器类型为

| evaluatortype | 描述 |
|---|---|
| "d0" | function() 返回标量值 |
| "d1" | 与 "d0" 相同，并返回梯度行向量 |
| "d2" | 与 "d1" 相同，并返回黑森矩阵 |
| "didebug" | 与 "d1" 相同，但检查梯度 |
| "d2debug" | 与 "d2" 相同，但检查梯度和黑森矩阵 |
| "gf0" | function() 返回列向量值 |
| "gf1" | 与 "gf0" 相同，并返回得分矩阵 |
| "gf2" | 与 "gf1" 相同，并返回黑森矩阵 |
| "gf1debug" | 与 "gf1" 相同，但检查梯度 |
| "gf2debug" | 与 "gf2" 相同，但检查梯度和黑森矩阵 |

如果未设置，默认值为 "d0"。

并且在 optimize_init_technique() 中可选指定的 technique 为

| technique | 描述 |
|---|---|
| "nr" | 修正的 Newton–Raphson |
| "dfp" | Davidon–Fletcher–Powell |
| "bfgs" | Broyden–Fletcher–Goldfarb–Shanno |
| "bhhh" | Berndt–Hall–Hall–Hausman |
| "nm" | Nelder–Mead |

默认值为 "nr"。

并且在 optimize_init_singularHmethod() 中可选指定的 singularHmethod 为

| singularHmethod | 描述 |
|---|---|
| "m-marquardt" | 修正的 Marquardt 算法 |
| "hybrid" | 最速下降法与 Newton 法的混合 |

如果未设置，默认值为 "m-marquardt"；
"hybrid" 等效于 ml 的 difficult 选项；参见 [R] ml。

并且在 `optimize_init_tracelevel()` 中可选指定的 `tracelevel` 为

| tracelevel | 每次迭代显示的内容 |
|---|---|
| "none" | 无 |
| "value" | 函数值 |
| "tolerance" | 前项 + 收敛值 |
| "step" | 前项 + 步长信息 |
| "paramdiffs" | 前项 + 参数相对差异 |
| "params" | 前项 + 参数值 |
| "gradient" | 前项 + 梯度向量 |
| "hessian" | 前项 + 黑森矩阵 |

如果未设置，默认值为 "value"。

### 描述

这些函数用于寻找参数向量或标量 _p_，使得函数 _f_(_p_) 取得最大值或最小值。

`optimize_init()` 开始定义问题并返回 _S_，即设置为包含默认值的问题描述句柄。

然后，`optimize_init_*(_S_, ...)` 函数允许您修改这些默认值。您可以使用这些函数来描述您的特定问题、设置是希望最大化还是最小化、设置函数 _f_() 的标识、设置初始值等等。

然后，`optimize(_S_)` 执行优化。`optimize()` 返回包含产生最大值或最小值的参数值的实数行向量 _p_。

然后，可以使用 `optimize_result_*(_S_)` 函数来访问与解相关的其他值。

通常您到此为止即可。在其他情况下，您可以使用得到的参数向量作为新的初始值、更改优化技术并重新启动优化来重新开始优化：

```
optimize_init_params(_S_, optimize_result_params(_S_))
optimize_init_technique(_S_, "dfp")
optimize(_S_)
```

注：`optimize_init_*(_S_, ...)` 函数有两种操作模式。每个函数都有一个可选参数，您可以指定该参数来设置值，也可以省略该参数来查询值。例如，`optimize_init_params()` 的完整语法是

```
void optimize_init_params(_S_, real rowvector initialvalues)
real rowvector optimize_init_params(_S_)
```

第一种语法设置初始值且不返回任何内容。第二种语法返回先前设置的（或未设置时的默认）初始值。

所有 `optimize_init_*(_S_, ...)` 函数的工作方式相同。

### 注释

注释按以下标题呈现：

- 第一个示例
- 符号
- d 类型求值器
- d、d1、d4 和 d2 的示例
- d1debug 和 d2debug
- gf 类型求值器
- gf0、gf1 和 gf2 的示例
- gf0、gf1 和 gf2 的函数
- optimize_init()
- optimize_init_which()
- optimize_init_evaluator() 和 optimize_init_evaluatortype()
- optimize_init_args()
- optimize_init_argument()
- optimize_init_technique()
- optimize_init_tracedelta()
- optimize_init_argument() 和 optimize_init_arguments()
- optimize_init_cluster()
- optimize_init_cluster()
- optimize_init_technique()
- optimize_init_simplex()
- optimize_init_nrstep()
- optimize_init_nrstep()
- optimize_init_conv_maxiter()
- optimize_init_conv_tolerance()
- optimize_init_conv_ptol(), ..., -ptol()
- optimize_init_conv_ftol(), ..., -ftol()
- optimize_init_conv_nrtol()
- optimize_init_iterid()
- optimize_init_valueid()
- optimize_init_tracelevel()
- optimize_init_tracegrid(), ..., -value(), ..., -tol(), ..., -step(), ..., -paramdiffs(), ..., -params(), ..., -gradient(), ..., -Hessian()
- optimize_init_evaluations()
- optimize_init_constraints()
- optimize_init_verbose()
- optimize()
- optimize()
- optimize_evaluator()
- optimize_evaluate()
- optimize_result_params()
- optimize_result_value() 和 optimize_result_value0()
- optimize_result_gradient()
- optimize_result_score()
- optimize_result_Hessian()
- optimize_result_V() 和 optimize_result_Vtype()
- optimize_result_V_oim(), ..., -opg(), ..., -robust()
- optimize_result_rank()
- optimize_result_converged()
- optimize_result_iterationlog()
- optimize_result_evaluations()
- optimize_result_returncode(), ..., -returntext(), and ... -returncode()
- optimize_query()

### 第一个示例

优化函数可以交互式使用。




下面我们使用这些函数来找到最大化 y = exp(-x^2 + x - 3) 的 x 值：

```
void myeval(todo, x, y, g, H)
{
    y = exp(-x^2 + x - 3)
}
```

注意：参数 todo 未使用
注意：参数 g 未使用
注意：参数 H 未使用

S = optimize_init()
optimize_init_evaluator(S, &myeval())
optimize_init_params(S, 0)
x = optimize(S)

迭代 0: f(p) = 0.04978707
迭代 1: f(p) = 0.04978708
迭代 2: f(p) = 0.06381186
迭代 3: f(p) = 0.06392796
迭代 4: f(p) = 0.06392796

x
-0.8

## 符号说明

我们以上述数学家的思维方式编写，即优化 y = f(x)。而统计学家则倾向于优化 s = f(b)。为了避免偏袒，我们将写成 v = f(p)，并使用以下记法来表述一般问题：

- 最大化或最小化 v = f(p)，
- v：标量
- p：1 x p
- 受约束 Cp' = c，
- C：nc x p（如果没有约束，则 nc = 0）
- c：nc x 1
- 其中 g，梯度向量，为 g = f'(p) = df/dp，
- g：1 x np
- 而 H，黑森矩阵，为 H = f''(p) = d^2f/dpdp'
- H：np x np

## 类型 d 评估器

在使用优化函数之前，必须编写一个评估器函数来计算 f()。我们上面展示的示例就是所谓的类型 d 评估器。我们继续沿用此类型。

我们编写的评估器函数如下

```
void myeval(todo, x, y, g, H)
{
    y = exp(-x^2 + x - 3)
}
```

所有类型 d 评估器的开头方式相同，

```
void evaluator(todo, x, y, g, H)
```

尽管你为参数命名的方式由你决定。我们以数学家的思维方式为参数命名，当然也可以像统计学家那样命名：

```
void evaluator(todo, b, s, g, H)
```

为了避免偏袒，我们将它们写成

```
void evaluator(todo, p, v, g, H)
```

也就是说，我们将从优化 v = f(p) 的角度来思考。

类型 d 评估器的完整定义如下：

```
void evaluator(real scalar todo, real rowvector p, v, g, H)
```

其中 v、g 和 H 是要返回的值：

- v：实标量
- g：实行向量
- H：实矩阵

evaluator() 根据 p 中的值填充 v，并根据 todo 的值可选地填充 g 和 H：

| todo | evaluator() 需要执行的操作 |
|---|---|
| 0 | 计算 v = f(p) 并存储在 v 中 |
| 1 | 计算 v = f(p) 和 g = f'(p) 并存储在 v 和 g 中 |
| 2 | 计算 v = f(p)、g = f'(p) 和 H = f''(p) 并存储在 v、g 和 H 中 |

如果在 p 处无法计算 f()，evaluator() 可以返回 v=.。即使被要求，此时也无需填充 g 和 H。

评估器不必具备所有这些功能。在第一个示例中，myeval() 只能处理 todo = 0。类型 d 评估器有三种：

| d 类型 | 对 evaluator() 期望的功能 |
|---|---|
| d0 | 可以计算 v = f(p) |
| d1 | 可以计算 v = f(p) 和 g = f'(p) |
| d2 | 可以计算 v = f(p)、g = f'(p) 和 H = f''(p) |

myeval() 是一个类型 d0 评估器。类型 d0 评估器永远不会被要求计算 g 或 H。类型 d0 是默认类型，但如果我们担心它不是，可以在调用 optimize() 之前通过编写以下代码来设置评估器类型：

```
optimize_init_evaluatortype(S, "d0")
```

以下是三种评估器的代码轮廓：

```
void d0_evaluator(todo, p, v, g, H)
{
    v = ...
}

void d1_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
    }
}

void d2_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
        if (todo==2) {
            H = ...
        }
    }
}
```

以下是评估器中有三个额外用户参数的代码轮廓：

```
void d0_user3_eval(todo, p, u1, u2, u3, v, g, H)
{
    v = ...
}
```

## d0、d1 和 d2 示例

我们希望找到使以下表达式达到最大值的 p1 和 p2：

```
v = exp(-p_1^2 - p_2^2 - p_1,p_2 + p_1 - p_2 - 3)
```

## 问题的 d0 解法如下

```
void eval0(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
}

注意：参数 todo 未使用
注意：参数 g 未使用
注意：参数 H 未使用

S = optimize_init()
optimize_init_evaluator(S, &eval0())
optimize_init_params(S, (0,0))
p = optimize(S)

迭代 0:   f(p) = 0.04978707   (非凹)
迭代 1:   f(p) = 0.12813024
迭代 2:   f(p) = 0.13495896
迭代 3:   f(p) = 0.13533527
迭代 4:   f(p) = 0.13533528

p       1    2
    1   1   -1
```

## 问题的 d1 解法如下

```
void eval1(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
    if (todo==1) {
        g[1] = (-2*p[1] - p[2] + 1)*v
        g[2] = (-2*p[2] - p[1] - 1)*v
    }
}

注意：参数 H 未使用

S = optimize_init()
optimize_init_evaluator(S, &eval1())
optimize_init_evaluatortype(S, "d1")      <- 重要
optimize_init_params(S, (0,0))
p = optimize(S)

迭代 0:   f(p) = 0.04978707   (非凹)
迭代 1:   f(p) = 0.12813024
迭代 2:   f(p) = 0.13495896
迭代 3:   f(p) = 0.13533527
迭代 4:   f(p) = 0.13533528

p       1    2
    1   1   -1
```

d1 解法优于 d0 解法，因为它运行更快且通常更准确。然而，类型 d1 评估器需要更多代码，并且推导解析导数并不总是可行。

## 问题的 d2 解法如下

```
void eval2(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
    if (todo==1) {
        g[1] = (-2*p[1] - p[2] + 1)*v
        g[2] = (-2*p[2] - p[1] - 1)*v
        if (todo==2) {
            H[1,1] = -2*v + (-2*p[1]-p[2]+1)^2*g[1]
            H[2,1] = -4*v + (-2*p[2]-p[1]-1)*g[1]
            H[2,2] = -2*v + (-2*p[2]-p[1]-1)^2*g[2]
            _makesymmetric(H)
        }
    }
}
```

```
S = optimize_init()
optimize_init_evaluator(S, &eval2())
optimize_init_evaluatortype(S, "d2") <- 重要
optimize_init_params(S, (0,0))
p = optimize(S)
```

```
迭代 0: f(p) = 0.04978707 (非凹)
迭代 1: f(p) = 0.12513026
迭代 2: f(p) = 0.29505705
迭代 3: f(p) = 0.13533527
迭代 4: f(p) = 0.13533528

p
```

| 1 | 2 |
|---|---|
| 1 | -1 |

d2 解法最佳，因为它运行最快且通常最准确。类型 d2 评估器需要最多的代码，并且推导解析导数并不总是可行。

在 d2 评估器 eval2() 中，请注意我们使用了 :makesymmetric()。类型 d2 评估器要求将 H 作为对称矩阵返回；仅填充下三角或上三角是不够的。最简单的方法是先填充下三角，然后使用 _makesymmetric() 反射下三角非对角元素；请参见 [M-5] makesymmetric()。

## d1debug 和 d2debug

除了在 optimize_init_evaluatortype(S, "evaluatortype()") 中指定的评估器类型 "d0"、"d1" 和 "d2" 之外，还有两种："d1debug" 和 "d2debug"。它们有助于编写 d1 和 d2 评估器。

在上面的 d0、d1 和 d2 示例中，我们承认在最初并未正确编写函数 eval1() 和 eval2()，在看到它们之前也是如此。在这两种情况下，都是因为我们对导数求错了。问题不在于我们的代码，而在于我们的数学。d1debug 和 d2debug 帮助我们找到了问题。

d1debug 是 d1 的替代方案。当你编写 optimize_init_evaluatortype(S, "d1debug") 时，你计算的导数不会被当真。相反，optimize() 会计算其自身的数值导数并使用它们。不过，每次 optimize() 这样做时，它都会将你的导数与其计算的导数进行比较，并给出一份关于两者差异的报告。如果你编写正确，它们不应相差太多。

d2debug 对 d2 评估器做同样的事情。当你编写 optimize_init_evaluatortype(S, "d2debug") 时，optimize() 使用数值导数，但每次 optimize() 都会给出一份关于你的梯度和黑森矩阵结果与数值计算结果之间差异的报告。

对于每次比较，optimize() 只报告一个数字：你的结果与数值结果之间的 mreldif()（请参见 [M-5] reldif()）。当你做得对时，梯度向量将相差约 1e-12 或更少，黑森矩阵将相差 1e-7 或更少。

当差异较大时，你不仅想看到汇总比较，还想看到完整的向量和矩阵，以便你可以将你的结果与数值计算结果逐元素比较。有时错误只出现在一个元素中，而不在其他元素中。为此，在调用 optimize() 之前，使用 optimize_init_tracelevel(S, tracelevel) 设置跟踪级别。编写 optimize_init_tracelevel(S, "gradient") 以获取梯度比较的完整报告，或设置 optimize_init_tracelevel(S, "hessian") 以获取梯度比较和黑森矩阵比较的完整报告。

## 类型 gf 评估器

在某些统计应用中，你会发现 gf0、gf1 和 gf2 比 d0、d1 和 d2 更方便编码。gf 代表通用形式。

在统计应用中，人们倾向于将数据视为排列在矩阵 X 中的值，其行是观测值。可以为每一行单独计算函数 h(p, X[i, .])，而这些结果值的总和构成了要最大化或最小化的函数 f(p)。

gf0、gf1 和 gf2 方法适用于此类情况。

在类型 d0 评估器中，你返回标量 v = f(p)。

在类型 gf0 评估器中，你返回一个列向量 v，使得 colsum(v) = f(p)。

在类型 d1 评估器中，你返回 v = f(p) 并返回一个行向量 g = f'(p)。

在类型 gf1 评估器中，你返回 v 使得 colsum(v) = f(p)，并返回矩阵 g 使得 colsum(g) = f'(p)。

在类型 d2 评估器中，你返回 v = f(p)、g = f'(p) 和 H = f''(p)。

在类型 gf2 评估器中，你返回 v 使得 colsum(v) = f(p)，g 使得 colsum(g) = f'(p)，并返回 H = f''(p)。这与 d2 返回的 H 相同。

类型 gf 评估器的代码轮廓与 d 评估器相同。例如，gf2 评估器的轮廓如下：

```
void gf2_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
        if (todo==2) {
            H = ...
        }
    }
}
```


与 d2 评估器的大纲相同。唯一的区别是，v 和 g 在 d2 情况中是实标量和实行向量，而在 gf2 情况中现在是实列向量和实矩阵。gf1 和 gf0 也是如此。

gf 类型评估器出现在统计应用中，在这样的应用中，会有数据；也就是说，仅知道 p 不足以计算 v、g 和 H。实际上，在编写 d 类型评估器时也可能出现同样的问题。

你可以向评估器传递额外参数，无论它们是 d0、d1 或 d2，还是 gf0、gf1 或 gf2。无论风格如何，所有评估器的第一行都是

```
void evaluator(todo, p, v, g, H)
```

如果你编写

```
optimize_init_argument(S, 1, X)
```

第一行变为

```
void evaluator(todo, p, X, v, g, H)
```

如果你编写

```
optimize_init_argument(S, 1, X)
optimize_init_argument(S, 2, Y)
```

第一行变为

```
void evaluator(todo, p, X, Y, v, g, H)
```

依此类推，最多可传递九个额外参数。也就是说，你可以指定要传递给函数的额外参数。这些额外参数应紧跟在参数向量之后。

## gf0、gf1 和 gf2 示例

你有以下数据：

|   |   |
|---|---|
| 1 | .35 |
| 2 | .29 |
| 3 | .3 |
| 4 | .55 |
| 5 | .46 |
| 6 | .56 |
| 7 | .37 |
| 8 | .16 |
| 9 | .26 |
| 10 | .19 |

你认为这些数据是具有固定参数 alpha 和 beta 的 beta 分布过程的结果，并希望获得 alpha 和 beta 的最大似然估计（以下为 a 和 b）。beta 分布的密度公式是

```
density(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} x^{a-1} (1-x)^{b-1}
```

此问题的 gf0 解是

```
: void lnbeta0deno(todo, p, x, lnf, S, H)
{
    a = p(1)
    b = p(2)
    lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :+
        (a-1)*log(x) :+ (b-1)*log(1-x)
}
note:  argument todo unused
note:  argument S unused
note:  argument H unused

: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta0deno())
: optimize_init_evaluatortype(S, "gf0")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
     <-- important
: p = optimize(S)

Iteration 0:   f(p) =     0
Iteration 1:   f(p) =  5.7294728
Iteration 2:   f(p) =  5.7646641
Iteration 3:   f(p) =  5.7647122
Iteration 4:   f(p) =  5.7647122

: p
```

| 1 | 2 |
|---|---|
| 3.714209592 | 7.014926315 |

注意以下几点：

- 1. 我们没有将返回值命名为 v，而是将其命名为 lnf。你可以随意命名参数。
- 2. 我们通过编写 optimize_init_argument(S, 1, x) 安排传递一个额外参数。该额外参数是向量 x，我们之前已为你列出。在我们的函数中，我们将该参数接收为 x，但也可以使用不同的名称，就像我们使用 lnf 而不是 v 一样。
- 3. 我们将评估器类型设置为 "gf0"。

由于这是一个统计问题，我们不仅应关注估计值 p，还应关注其方差。我们可以从负海森矩阵的逆中获取此信息，即观测信息矩阵：

```
: optimize_result_V_coin(S)
[symmetric]
```

| 1 | 2 |
|---|---|
| 2.556301184 | |
| 4.498194785 | 9.716647065 |

此问题的 gf1 解是

```
: void lnbeta1deno(todo, p, x, lnf, S, H)
{
    a = p[1]
    b = p[2]
    lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :+
        (a-1)*log(x) :+ (b-1)*log(1-x)
    if (todo >= 1) {
        S = J(rows(x), 2, .)
        S[.,1] = log(x) :+ digamma(a+b) :- digamma(a)
        S[.,2] = log(1-x) :+ digamma(a+b) :- digamma(b)
    }
}
note: argument H unused
: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta1deno())
: optimize_init_evaluatortype(S, "gf1")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
: p = optimize(S)
Iteration 0:   f(p) =  7.769706
Iteration 1:   f(p) =  8.764398
Iteration 2:   f(p) =  8.7647121
Iteration 3:   f(p) =  8.7647122
: p
```

| | 1 | 2 |
|---|---|---|
| 1 | 3.714209343 | 7.014925751 |

: optimize_result_V_coin(S)

[symmetric]
| | 1 | 2 |
|---|---|---|
| 1 | 2.556299425 | |
| 2 | 4.49819212 | 9.716643068 |

注意以下几点：

- 1. 我们按照标准统计术语，将 lnbeta1deno() 的倒数第二个参数命名为 S 而不是 g。返回的实际上是观测水平的得分，它们加起来构成梯度向量。
- 2. 我们将倒数第二个参数命名为 S，尽管该名称与程序外部的 S 冲突，在程序外部 S 是问题句柄。也许我们本应重命名外部的 S，但 Mata 方面没有混淆。
- 3. 在我们的程序中，我们自己分配了 S：S = J(rows(x), 2, .)。将此与 d0、d1 和 d2 示例中的 d1 示例进行比较是有价值的，在该示例中我们不需要分配 g。在 d1 中，optimize() 为我们预分配了 g。在 gf1 中，optimize() 无法这样做，因为它不知道我们有多少个“观测”。

此问题的 gf2 解是

```
: void lnbeta2(todo, p, x, lnf, H)
{
    a = p[1]
    b = p[2]
    lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :+
        (a-1)*log(x) :+ (b-1)*log(1-x)
    if (todo > 1) {
        S = J(rows(x), 2, .)
        S[.,1] = log(x) :+ digamma(a+b) :- digamma(a)
        S[.,2] = log(1-x) :+ digamma(a+b) :- digamma(b)
        if (todo==2) {
            n = rows(x)
            H[1,1] = n*(trigamma(a+b) - trigamma(a))
            H[2,1] = n*(trigamma(a+b))
            H[1,2] = n*(trigamma(a+b) - trigamma(b))
            H = symmetrize(H)
        }
    }
}
```

```
: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta2())
: optimize_init_evaluatortype(S, "gf2")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
: p = optimize(S)
: Iteration 0: f(p) = 0
Iteration 1: f(p) = 5.7297061
Iteration 2: f(p) = 5.7641349
Iteration 3: f(p) = 5.7647121
Iteration 4: f(p) = 5.7647122
: p
```

| 1 | 2 |
|---|---|
| 3.714209343 | 7.014925751 |

: optimize_result_V_coin(S)

[symmetric]
| 1 | 2 |
|---|---|
| 2.556299574 | |
| 4.498192412 | 9.716643651 |

## Functions

### optimize_init()

```
transmorphic optimize_init()
```

optimize_init() 用于开始一个优化问题。将返回的结果存储在你选择的变量名中；在本文档中，我们使用了 S。你将 S 作为第一个参数传递给其他 optimize_*() 函数。

optimize_init() 将所有 optimize_init_*() 值设置为其默认值。你可以使用 optimize_init_*() 的查询形式来确定单个默认值，或者可以使用 optimize_query() 来查看所有默认值。optimize_init_*() 的查询形式可以在 optimize() 执行优化之前或之后使用。

### optimize_init_which()

```
void  optimize_init_which(S, {"max"|"min"})
string scalar  optimize_init_which(S)
```

optimize_init_which(S, which) 指定 optimize() 是执行最大化还是最小化。如果你不调用此函数，默认值为最大化。

optimize_init_which(S) 根据当前设置返回 "max" 或 "min"。

### optimize_init_evaluator() 和 optimize_init_evaluatortype()

```
void optimize_init_evaluator(S, pointer(real function) scalar fptr)
void optimize_init_evaluatortype(S, evaluatortype)
pointer(real function) scalar  optimize_init_evaluator(S)
string scalar  optimize_init_evaluatortype(S)
```

optimize_init_evaluator(S, fptr) 指定用于计算 f(p) 的函数。必须使用此函数。如果你的函数名为 myfcn()，则编写 optimize_init_evaluator(S, &myfcn())。

optimize_init_evaluatortype(S, evaluatortype) 指定使用 optimize_init_evaluator() 设置的函数的功能。evaluatortype 的备选项为 "d0"、"d1"、"d2"、"d1debug"、"d2debug"、"gf0"、"gf1"、"gf2"、"gf2debug" 和 "gf2debug"。如果你不调用此函数，默认值为 "d0"。

optimize_init_evaluator(S) 返回指向已设置函数的指针。

optimize_init_evaluatortype(S) 返回当前设置的 evaluatortype。

### optimize_init_negH()

optimize_init_negH(S, {"off"|"on"}) 设置你编写的评估器是返回 H 还是 -H（即海森矩阵或海森矩阵的负值），如果它返回海森矩阵的话。这是为了与 Stata ml 命令的早期版本保持向后兼容性（参见 [R] ml）。现代评估器返回 H。默认值为 "off"。

### optimize_init_params()

```
void  optimize_init_params(S, real rowvector initialvalues)
real rowvector  optimize_init_params(S)
```

optimize_init_params(S, initialvalues) 设置第一次迭代开始时使用的 p 值。必须使用此函数。

optimize_init_params(S) 返回将要（或已）使用的初始值。





## optimize_init_nmsimplexdelta()

```
void optimize_init_nmsimplexdelta(S, real rowvector delta)
real rowvector optimize_init_nmsimplexdelta(S)
```

optimize_init_nmsimplexdelta(S, delta) 设置将与初始参数一起用于构建技术 "nm" (Nelder-Mead) 所需的单纯形的 delta 值。仅在 Nelder-Mead 情况下需要使用此函数。delta 中的值必须至少比 ptol 大 10 倍，ptol 由 optimize_init_conv_ptol() 设置。初始单纯形将为 {p, p+(d1,0),...,0, p+(0,d2,0,...,0), ..., p+(0,0,...,0,dk)}。

optimize_init_nmsimplexdelta(S) 返回将（或已）使用的 delta 值。

## optimize_init_argument() and optimize_init_narguments()

```
void optimize_init_argument(S, real scalar k, X)
void optimize_init_narguments(S, real scalar K)
pointer scalar optimize_init_argument(S, real scalar k)
real scalar optimize_init_narguments(S)
```

optimize_init_argument(S, k, X) 将求值函数的第 k 个额外参数设置为 X，其中 k 只能是 1, 2, 3, ..., k。X 可以是任何东西，包括视图矩阵甚至函数指针。不会复制 X；存储的是 X 的指针，因此在设置 X 到 X 被使用之间对 X 所做的任何更改都将反映在传递给求值函数的内容中。

optimize_init_narguments(S, K) 设置要传递给求值函数的额外参数的数量。此函数无用，仅为了完整性而包含。随着你使用 optimize_init_argument()，额外参数的数量会自动设置。

optimize_init_argument(S) 返回先前设置的对象的指针。

optimize_init_nargs(S) 返回传递给求值函数的额外参数的数量。

## optimize_init_cluster()

optimize_init_cluster(S, c) 指定聚类变量。c 可以是包含 Stata 变量名的字符串标量，也可以是直接包含聚类值的实数列向量。默认值为 ""，表示不进行聚类。如果指定了聚类，默认的 vectype 变为 "robust"。

## optimize_init_colstripe()

optimize_init_colstripe(S [, stripe ]) 设置与参数向量关联的字符串矩阵。请参阅 [P] matrix rownames 中的矩阵 colnames。

## optimize_init_technique()

```
void  optimize_init_technique(S, string scalar technique)
string scalar  optimize_init_technique(S)
```

optimize_init_technique(S, technique) 设置要使用的优化技术。当前选项为

| 技术 | 描述 |
|---|---|
| "nr" | 修正的牛顿–拉夫逊法 |
| "dfp" | Davidon–Fletcher–Powell |
| "bfgs" | Broyden–Fletcher–Goldfarb–Shanno |
| "bhhh" | Berndt–Hall–Hall–Hausman |
| "nm" | Nelder–Mead |

默认值为 "nr"。

optimize_init_technique(S) 返回当前设置的技术。

注：所有技术都要求设置 optimize_init_params()。技术 "nm" 还要求设置 optimize_init_nmsimplexdelta()。参数（和 delta）可以在设置技术之前或之后设置。

您可以通过在空格分隔的列表中指定两个或多个技术，在 "nr"、"dfp"、"bfgs" 和 "bhhh" 之间切换。默认情况下，optimize() 会在切换到下一个算法之前使用某个算法进行五次迭代。要指定不同的迭代次数，请在技术后包含次数。例如，指定 optimize_init_technique(S, "bhhh 10 nr 1000") 请求 optimize() 使用 Berndt–Hall–Hall–Hausman 算法执行 10 次迭代，然后使用修正的牛顿–拉夫逊算法执行 1,000 次迭代，然后再切换回 Berndt–Hall–Hall–Hausman 算法执行 10 次迭代，以此类推。该过程将持续到收敛或超过 maxiter。

## optimize_init_singularHmethod()

```
void  optimize_init_singularHmethod(S, string scalar singularHmethod)
string scalar  optimize_init_singularHmethod(S)
```

optimize_init_singularHmethod(S, singularHmethod) 指定当优化器在某个迭代步骤中发现 H 为奇异矩阵时应采取的操作。当前选项为

| singularHmethod | 描述 |
|---|---|
| "m-marquardt" | 修正的 Marquardt 算法 |
| "hybrid" | 最速下降法与 Newton 法的混合 |

如果未设置，默认值为 "m-marquardt"；

"hybrid" 等同于 m1 的 difficult 选项；请参见 [R] ml。

optimize_init_singularHmethod(S) 返回当前设置的 singularHmethod。

## optimize_init_conv_maxiter()

```
void      optimize_init_conv_maxiter(S, real scalar maxiter)
real scalar optimize_init_conv_maxiter(S)
```

optimize_init_conv_maxiter(S, maxiter) 设置在停止 optimize() 之前要执行的最大迭代次数；结果会发布到 optimize_result_*()，就好像已实现收敛一样，但 optimize_result_converged() 会被设置为 0。如果未设置，默认 maxiter 为 c(maxiter)，可能为 16,000；在 Stata 中键入 return list 以确定当前默认值。

optimize_init_conv_maxiter(S) 返回当前设置的 maxiter。

## optimize_init_conv_warning()

optimize_init_conv_warning(S, {"on"|"off"}) 指定在调用此停止规则时是否显示警告消息 "convergence not achieved"。默认值为 "on"。

## optimize_init_conv_ptol(), ..., vtol(), ..., nrtol()

```
void      optimize_init_conv_ptol(S, real scalar ptol)
void      optimize_init_conv_vtol(S, real scalar vtol)
void      optimize_init_conv_nrtol(S, real scalar nrtol)

real scalar optimize_init_conv_ptol(S)
real scalar optimize_init_conv_vtol(S)
real scalar optimize_init_conv_nrtol(S)
```

这些函数的两参数形式设置控制 optimize() 收敛准则的容差。optimize() 会执行迭代，直到满足收敛准则或迭代次数超过 optimize_init_conv_maxiter()。当满足收敛准则时，optimize_result_converged() 会被设置为 1。ptol、vtol 和 nrtol 的默认值分别为 1e-6、1e-7 和 1e-5。

这些函数的单参数形式返回 ptol、vtol 和 nrtol 的当前值。

### 优化准则

### 定义

```
C_ptol:   mreldif(p, p_prior) < ptol
C_vtol:   reldif(v, v_prior) < vtol
C_nrtol:  g * invsym(-H) * g' < nrtol
C_concave: -H is positive semidefinite
```

上面的定义适用于极大化。对于极小化，可以将其视为 f(p) 的极大化。当

(C_ptol | C_vtol) & C_concave & C_nrtol

时，optimize() 会声明收敛。

对于 optimize_init_technique() == "nm" (Nelder–Mead)，准则定义如下：

设 R 为单纯形上的最小值和最大值，并定义

```
C_ptol: reldif(vertices of R) < ptol
C_vtol: reldif(R) < vtol
```

当

```
C_ptol | C_vtol
```

时，optimize() 会声明成功收敛。

## optimize_init_conv_ignorentol()

optimize_init_conv_ignorentol(S, {"off"|"on"}) 设置是否在所有情况下都将 C_nrtol 简单视为真，这实际上从收敛规则中移除了 nrtol 准则。默认值为 "off"。

## optimize_init_iterid()

```
void optimize_init_iterid(S, string scalar id)
string scalar optimize_init_iterid(S)
```

默认情况下，optimize() 会显示迭代日志，其中一行如下所示

```
Iteration 1: f(p) = 5.7641349
```

请参见下文的 optimize_init_tracelevel()。

optimize_init_iterid(S, id) 设置用于在迭代日志中标记迭代的字符串。默认值为 "Iteration"。

optimize_init_iterid(S) 返回当前使用的 id。

## optimize_init_valueid()

```
void optimize_init_valueid(S, string scalar id)
string scalar optimize_init_valueid(S)
```

默认情况下，optimize() 会显示迭代日志，其中一行如下所示

```
Iteration 1: f(p) = 5.7641349
```

请参见下文的 optimize_init_tracelevel()。

optimize_init_valueid(S, id) 设置用于标识值的字符串。默认值为 "f(p)"。

optimize_init_valueid(S) 返回当前使用的 id。

## optimize_init_tracelevel()

```
void optimize_init_tracelevel(S, string scalar tracelevel)
string scalar optimize_init_tracelevel(S)
```





## optimize_init_tracelevel()

optimize_init_tracelevel(S, tracelevel) 设置迭代日志中显示的内容。tracelevel 的允许值为

| tracelevel | 每次迭代显示的内容 |
| :--- | :--- |
| "none" | 无（禁止日志） |
| "value" | 函数值 |
| "tolerance" | 之前 + 收敛值 |
| "step" | 之前 + 步进信息 |
| "paramdiffs" | 之前 + 参数相对差异 |
| "params" | 之前 + 参数值 |
| "gradient" | 之前 + 梯度向量 |
| "hessian" | 之前 + 黑森矩阵 |

如果未重置，默认值为 "value"。

optimize_init_tracelevel() 返回当前设置的 tracelevel 值。

```
optimize_init_trace_dots(), ..., value(), ..., tol(), ..., step(), ..., paramdiffs(),
...params(), ..., gradient(), ..., Hessian()
```

## optimize_init_trace_dots()

optimize_init_trace_dots(S, { "off" | "on" }) 每次调用评估器时显示一个点。默认值为 "off"。

## optimize_init_trace_value()

optimize_init_trace_value(S, { "on" | "off" }) 在每次迭代开始时显示函数值。默认值为 "on"。

## optimize_init_trace_tol()

optimize_init_trace_tol(S, { "off" | "on" }) 在每次迭代结束时显示与有效收敛准则进行比较的计算结果值。默认值为 "off"。

## optimize_init_trace_step()

optimize_init_trace_step(S, { "off" | "on" }) 显示迭代中的步长。列出目标函数的值以及 forward 或 backward 字样。默认值为 "off"。

## optimize_init_trace_paramdiffs()

optimize_init_trace_paramdiffs(S, { "off" | "on" }) 显示上一次迭代中大于参数容差 ptol 的参数相对差异。默认值为 "off"。

## optimize_init_trace_params()

optimize_init_trace_params(S, { "off" | "on" }) 在每次迭代开始时显示参数。默认值为 "off"。

## optimize_init_trace_gradient()

optimize_init_trace_gradient(S, { "off" | "on" }) 在每次迭代开始时显示梯度向量。默认值为 "off"。

## optimize_init_trace_Hessian()

optimize_init_trace_Hessian(S, { "off" | "on" }) 在每次迭代开始时显示黑森矩阵。默认值为 "off"。

## optimize_init_evaluations()

optimize_init_evaluations(S, { "off" | "on" }) 指定系统是否统计评估器被调用的次数。默认值为 "off"。

## optimize_init_constraints()

```
void  optimize_init_constraints(S, real matrix Cc)
real matrix  optimize_init_constraints(S)
```

可对 p 中的 np 个参数施加 nc 个线性约束，约束关系为 Cp' = c，其中 C 为 nc × np，c 为 nc × 1。例如，若有四个参数并希望施加单一约束 p1 = p2，则 C = (1, -1, 0, 0)，c = (0)。若希望添加约束 p4 = 2，则 C = (1, -1, 0, 0, 0, 0, 0, 1)，c = (0, 2)。

optimize_init_constraints(S, Cc) 允许施加此类约束，其中 Cc = (C, c)。使用此函数是可选的。如果未设置任何约束，则 Cc 为 0 × (np + 1)。

optimize_init_constraints(S) 返回当前的 Cc 矩阵。

## optimize_init_verbose()

```
void  optimize_init_verbose(S, real scalar verbose)
real scalar  optimize_init_verbose(S)
```

optimize_init_verbose(S, verbose) 设置在 optimize() 或 _optimize() 执行过程中产生的错误消息是否显示。verbose=1 表示显示；0 表示不显示。默认值为 1。将 verbose 设置为 0 仅对 _optimize() 的用户有意义。如果希望禁止所有输出代码

```
optimize_init_verbose(S, 0)
optimize_init_tracelevel(S, "none")
```

optimize_init_verbose(S) 返回当前的 verbose 值。

## optimize()

```
real rowvector  optimize(S)
```

optimize(S) 调用优化过程并返回结果参数向量。如果出错，optimize() 会中止并报错。

在调用 optimize() 之前，必须先定义评估器函数 evaluator() 并设置初始值：

```
S = optimize_init()
optimize_init_evaluator(S, &evaluator())
optimize_init_params(S, ...)
```

上述内容假设您的评估器函数为 d0。通常您还会编写 optimize_init_evaluatortype(S, "d0")

并且可能还编写了其他 optimize_init_*() 函数。

optimize() 完成后，您可以使用 optimize_result_*() 函数。您也可以继续使用 optimize_init_*() 函数来访问初始设置，并可使用它们更改设置并重新启动优化（即，如果需要，再次调用 optimize()。如果这样做，通常希望将第一轮优化的结果参数值作为第二轮的初始值。如果是，请不要忘记编写

```
optimize_init_params(S, optimize_result_params(S))
```

## _optimize()

```
real scalar _optimize(S)
```

_optimize(S) 执行与 optimize(S) 相同的操作，但不同之处在于：_optimize() 不返回结果参数向量，而是返回一个实标量；并且，如果出现数值问题，_optimize() 不会中止，而是返回一个非零值。如果一切正常，_optimize() 返回 0。返回值称为错误代码。

optimize() 返回结果参数向量 p。之所以可以这样工作，是因为优化必须已成功完成。否则，optimize() 会中止执行。

_optimize() 返回错误代码。如果为 0，则优化成功，您可以使用 optimize_result_params() 获取参数向量。如果优化未成功，您可以使用错误代码诊断出错原因并采取相应措施。

因此，_optimize(S) 是 optimize(S) 的替代方案。两个函数执行相同的操作。区别在于遇到数值困难时会发生什么。

optimize() 和 _optimize() 可以绕过大多数数值困难。例如，您编写的评估器函数允许返回 v 等于缺失值，如果它无法在 p 的当前值下计算 f()。如果在优化过程中发生这种情况，optimize() 和 _optimize() 会回退到上一个有效值并选择不同的方向。但是，optimize() 无法容忍这种情况发生在参数的初始值上，因为 optimize() 没有可回退的值。optimize() 会发出错误消息并中止，即停止执行。这样做也有好处。调用程序不需要为这种情况包含复杂的代码，因为停止就足够了，人类会知道要处理问题。

但是，_optimize() 不会停止执行。它不中止，而是向调用者返回一个非零值，以标识出错原因。

实现高级系统的程序员会希望使用 _optimize() 而不是 optimize()。其他所有人都应该使用 optimize()。

使用 _optimize() 的程序员还会对以下函数感兴趣

- optimize_init_verbose()
- optimize_result_errorcode()
- optimize_result_errortext()
- optimize_result_returncode()

如果使用 _optimize() 执行优化，则所有 optimize_result_*() 函数的行为都会改变。通常的行为是，如果需要计算且出现数值问题，这些函数会中止并报错。但是，在 _optimize() 之后，会返回一个维度合适的缺失结果，并适当设置 optimize_result_errorcode() 和 optimize_result_errortext()。

_optimize() 返回的错误代码列在下面的 optimize_result_errorcode() 标题下。

## optimize_evaluate()

```
void optimize_evaluate(S)
```

optimize_evaluate(S) 在 optimize_init_params() 处计算 f() 并将结果发布到 optimize_result.*()，就好像已经执行了优化一样，这意味着所有 optimize_result.*() 函数都可用。optimize_result_converged() 设置为 1。

运行此函数的设置与运行 optimize() 的设置相同：

```
S = optimize_init()
optimize_init_evaluator(S, &evaluator())
optimize_init_params(S, (...))
```

通常，您还会编写

```
optimize_init_evaluatortype(S, ...)
```

其他 optimize_init.*() 设置无关紧要。

## _optimize_evaluate()

```
real scalar _optimize_evaluate(S)
```

_optimize_evaluate() 与 optimize_evaluate() 的关系与 _optimize() 与 optimize() 的关系相同；请参阅 optimize()。

_optimize_evaluate() 返回错误代码。

## optimize_result_params()

```
real rowvector optimize_result_params(S)
```

optimize_result_params(S) 返回结果参数值。这些与 optimize() 本身返回的值相同。访问结果没有计算开销，因此与其编写

```
p = optimize(S)
```

不如如果您觉得编写以下内容更方便，请这样做：

```
(void) optimize(S)
...
p = optimize_result_params(S)
```





## optimize_result_value() 和 optimize_result_value0()

```
real scalar optimize_result_value(S)
```

```
real scalar optimize_result_value0(S)
```

optimize_result_value(S) 返回在 p 等于 optimize_result_params() 时 f() 的值。

optimize_result_value0(S) 返回在 p 等于 optimize_init_params() 时 f() 的值。

无论使用哪种求值器或技术，都可以调用这些函数。

## optimize_result_gradient()

```
real rowvector optimize_result_gradient(S)
```

optimize_result_gradient(S) 返回在 p 等于 optimize_result_params() 时梯度向量的值。无论使用哪种求值器或技术，都可以调用此函数。

## optimize_result_scores()

```
real matrix optimize_result_scores(S)
```

optimize_result_scores(S) 返回在 p 等于 optimize_result_params() 时得分的值。仅当使用类型 gf 求值器时才能调用此函数，但与所使用的技术无关。

## optimize_result_Hessian()

```
real matrix optimize_result_Hessian(S)
```

optimize_result_Hessian(S) 返回在 p 等于 optimize_result_params() 时 Hessian 矩阵的值。无论使用哪种求值器或技术，都可以调用此函数。

## optimize_result_V() 和 optimize_result_Vtype()

```
real matrix optimize_result_V(S)
```

```
string scalar optimize_result_Vtype(S)
```

optimize_result_V(S) 返回 optimize_result_V_oin(S) 或 optimize_result_V_oop(S)，具体取决于所使用的优化技术的自然共轭是哪一个。如果没有自然共轭，则返回 optimize_result_V_oin(S)。

optimize_result_Vtype(S) 返回 "oin" 或 "oop"。

## optimize_result_V_oinv(), ...opg(), ...robust()

```
real matrix optimize_result_V_oinv(S)
```

```
real matrix optimize_result_V_opg(S)
```

```
real matrix optimize_result_V_robust(S)
```

这些函数返回在 p 等于 optimize_result_params() 时 p 的方差矩阵。这些函数仅适用于对数似然函数的极大化，但可以在任何上下文中调用，包括极小化。

optimize_result_V_oinv(S) 返回 invsym(-H)，即从观测信息矩阵获得的方差矩阵。对于极小化，返回的是 invsym(H)。

optimize_result_V_opg(S) 返回 invsym(S'S)，其中 S 是 N x np 的得分矩阵。这被称为从梯度外积获得的方差矩阵。optimize_result_V_opg() 仅在求值器函数为类型 gf 时可用，但与所使用的技术无关。

optimize_result_V_robust(S) 返回 H * invsym(S'S) * H，即方差的稳健估计，也称为方差的三明治估计量。optimize_result_V_robust() 仅在求值器函数为类型 gf 时可用，但与所使用的技术无关。

## optimize_result_iterations()

```
real scalar optimize_result_iterations(S)
```

optimize_result_iterations(S) 返回获得结果所使用的迭代次数。

## optimize_result_converged()

```
real scalar optimize_result_converged(S)
```

如果结果收敛，optimize_result_converged(S) 返回 1，否则返回 0。收敛的定义请参见 optimize_init_conv_ptol()。

## optimize_result_iterationlog()

```
real colvector optimize_result_iterationlog(S)
```

optimize_result_iterationlog(S) 返回最后 20 次迭代开始时 f() 值的列向量，如果迭代次数少于 20 次，则返回实际迭代次数对应的值。返回的向量大小为 min(optimize_result_iterations(), 20) x 1。

## optimize_result_evaluations()

optimize_result_evaluations(S) 返回一个 1 x 3 的实型行向量，包含求值器被调用的次数，前提是 optimize_init_evaluations() 已设置为开启。内容分别为以下目的的调用次数：1) 计算目标函数，2) 计算目标函数及其一阶导数，3) 计算目标函数及其一阶和二阶导数。如果 optimize_init_evaluations() 设置为关闭，则返回 (0,0,0)。

## optimize_result_errcode(), ... errcode(), ... returncode()

- real scalar optimize_result_errcode(S)
- string scalar optimize_result_errortext(S)
- real scalar optimize_result_returncode(S)

这些函数用于 _optimize() 之后。

optimize_result_errcode(S) 返回 _optimize()、_optimize_evaluate() 或前两个函数之后最后运行的 optimize_result_*() 的错误代码。如果没有错误，值为零。错误代码列在下方。

optimize_result_errortext(S) 返回包含与错误代码对应的错误消息的字符串。如果错误代码为零，字符串将为 ""。

optimize_result_returncode(S) 返回与错误代码对应的 Stata 返回代码。映射关系列在下方。

在高级代码中，这些函数可能会这样使用

```
(void) _optimize(S)
...
if (ec = optimize_result_errcode(S)) {
    errprintf("{%g}\n")
    errprintf("{%s}\n", optimize_result_errortext(S))
    errprintf("{%g}\n")
    exit(optimize_result_returncode(S))
}
/*NOTREACHED*/
```

错误代码及其对应的 Stata 返回代码如下

| 错误代码 | 返回代码 | 错误文本 |
| :--- | :--- | :--- |
| 1 | 1400 | 初始值不可行 |
| 2 | 412 | 冗余或不一致的约束 |
| 3 | 430 | 求值器返回缺失值 |
| 4 | 430 | Hessian 矩阵不是正半定义或不是负半定义 |
| 5 | 430 | 无法计算数值导数--遇到带有缺失值的不连续区域 |
| 6 | 430 | 无法计算数值导数--遇到平坦或不连续区域 |
| 7 | 430 | 无法计算改进--遇到不连续区域 |
| 8 | 430 | 无法计算改进--遇到平坦区域 |
| 9 | 430 | 无法更新 Hessian 矩阵--Hessian 矩阵不稳定 |
| 10 | 111 | 技术未知 |
| 11 | 111 | 技术组合不兼容 |
| 12 | 111 | 奇异 H 方法未知 |
| 13 | 198 | 参数向量的矩阵条带无效 |
| 14 | 198 | 不允许负收敛容差值 |
| 15 | 503 | 无效的起始值 |
| 16 | 111 | 找不到 optimize() 子程序 |
| 17 | 111 | 需要单纯形 delta |
| 18 | 3499 | 单纯形 delta 与参数向量不符合 |
| 19 | 198 | 单纯形 delta 值太小（绝对值必须大于 10 × ptol） |
| 20 | 198 | 求值器类型要求 nr 技术 |
| 21 | 198 | 指定的技术不允许使用该求值器类型 |
| 22 | 111 | 找不到 optimize() 子程序 |
| 23 | 198 | bhhh 技术不允许使用该求值器类型 |
| 24 | 111 | 需要求值器函数 |
| 25 | 198 | 需要参数的起始值 |
| 26 | 198 | 不允许缺失参数值 |
| 27 | 198 | 无效的求值器类型 |

- 注意：(1) 错误 1 仅在对初始参数求 f() 值时可能发生。
- (2) 错误 2 仅在指定约束时可能发生。
- (3) 错误 3 仅在技术为 "nm" 时可能发生。
- (4) 错误 9 仅在技术为 "bfgs" 或 "dfp" 时可能发生。

## optimize_query()

```
void optimize_query(S)
```

optimize_query(S) 显示所有 optimize_init_*() 和 optimize_result*() 值的报告。optimize_query() 可在 optimize() 之前或之后使用，在交互式使用 optimize() 或调试调用 optimize() 或 _optimize() 的程序时很有用。

## 维度一致性

除以下情况外，所有函数的输入均为 1 x 1，输出为 1 x 1 或 void：

- optimize_init_params(S, initialvalues):
  - S: transmorphic
  - initialvalues: 1 x np
  - result: void

- optimize_init_params(S):
  - S: transmorphic
  - result: 1 x np

- optimize_init_argument(S, k, X):
  - S: transmorphic
  - k: 1 x 1
  - X: anything
  - result: void

- optimize_init_nnsimplexdeltas(S, delta):
  - S: transmorphic
  - delta: 1 x np
  - result: void

- optimize_init_nnsimplexdeltas(S):
  - S: transmorphic
  - result: 1 x np

- optimize_init_constraints(S, Cc):
  - S: transmorphic
  - Cc: nc x (np + 1)
  - result: void

- optimize_init_constraints(S):
  - S: transmorphic
  - result: nc x (np + 1)

- optimize(S):
  - S: transmorphic
  - result: 1 x np

- optimize_result_params(S):
  - S: transmorphic
  - result: 1 x np



optimize_result_gradient(S), optimize_result_evaluations(S):
S: transmorphic
result: 1 x np

optimize_result_scores(S):
S: transmorphic
result: N x np

optimize_result_Hessian(S):
S: transmorphic
result: np x np

optimize_result_V(S), optimize_result_V_oim(S), optimize_result_V_opg(S),
optimize_result_V_robust(S):
S: transmorphic
result: np x np

optimize_result_iterationlog(S):
S: transmorphic
result: L x 1, L <= 20

有关 optimize_init_cluster(S, C) 和 optimize_init_colstripe(S)，请参见上文的“语法”部分。

### 诊断

所有函数在使用不当的情况下都会中止并报错。

optimize() 遇到数值困难时会中止并报错。_optimize() 不会；它反而返回非零错误代码。

optimize_evaluate() 遇到数值困难时会中止并报错。
_optimize_evaluate() 不会；它反而返回非零错误代码。

如果在 optimize() 或 optimize_evaluate() 之后调用 optimize_result_*() 函数，它们在遇到数值困难时会中止并报错。在 _optimize() 或 _optimize_evaluate() 之后运行时，它们不会中止。相反，它们会返回一个维度合适的缺失结果，并设置 optimize_result_errorcode() 和 optimize_result_errortext()。

公式 \(x_{i+1} = x_i - f(x_i)/f'(x_i)\) 及其用于求解 \(f(x) = 0\)（及其推广）的推广，各被称为牛顿法或牛顿–拉普森方法。实际历史比这些名称所暗示的更为复杂，其根源可追溯至阿拉伯代数学家和 François Viète 的早期工作。

牛顿约在 1669 年的最初表述仅涉及多项式方程的求解，且未使用微积分。在他的 *自然哲学的数学原理* 中（首次出版于 1687 年），该方法被用于求解非多项式方程，但并不明显。Raphson 的著作（首次出版于 1690 年）同样涉及多项式方程，并在不使用微积分的情况下代数推进，但更强调迭代计算，因此更接近现代思想。直到 1740 年，Thomas Simpson 才出版了一个更通用的版本，该版本明确用微积分术语表述，并应用于多项式和非多项式方程，以及单方程和方程组。Simpson 的工作随后在拉格朗日和傅里叶的有影响力的后期论述中被忽视，但他的贡献也值得认可。

艾萨克·牛顿（1643–1722）是一位英国数学家、天文学家、物理学家、自然哲学家、炼金术士、神学家、圣经学者、历史学家、政治家和公务员。他出生于林肯郡，后来在那里以及剑桥大学学习，曾是三一学院的研究员，并于 1669 年当选卢卡西安教授。牛顿证明了广义二项式定理，在幂级数方面做出了重大工作，并与戈特弗里德·莱布尼茨一起因微积分的发展而受到赞誉。他们在 1711 年卷入了一场长期的优先权争议，一直持续到莱布尼茨于 1716 年去世。

牛顿描述了经典力学的核心——万有引力和运动定律，并表明地球上及地球以外物体的运动都受相同定律的支配。牛顿发明了反射望远镜，并发展了一种基于棱镜将白光分解为可见光谱的颜色理论。他还研究了冷却和声音速度，并提出了关于恒星起源的理论。他晚年的大部分时间都在伦敦度过，包括短暂担任议会议员，以及较长时间担任造币厂厂长和皇家学会主席。他于 1705 年被封为爵士。尽管毫无疑问是有史以来最伟大的数学和科学天才之一，但牛顿也极其矛盾、神秘且好争吵。

约瑟夫·拉普森（1648–1715）是一位英国或可能是爱尔兰的数学家。他的出生和死亡年份没有确切日期。他似乎主要是自学成才，并在出版其最著名的著作 *普遍方程分析*（1690 年）以及当选皇家学会院士后，获得剑桥大学授予的学位。

托马斯·辛普森（1710–1761）出生于英格兰莱斯特郡的市场博斯沃思。尽管他缺乏正规教育，但还是自学成才，掌握了数学。辛普森搬到伦敦，在伦敦咖啡馆担任教师（德·莫ivre 也是如此），随后在伍尔维奇皇家军事学院任教。他出版了关于微积分、天文学和概率的著作。他的遗产包括插值和数值积分方法方面的工作，即辛普森法则（辛普森是从牛顿那里学到的）。辛普森也是皇家学会院士。

### 参考文献

Berndt, E. K., B. H. Hall, R. E. Hall, and J. A. Hausman. 1974. 非线性结构模型中的估计与推断. *经济与社会计量年鉴* 3(4): 653–665.

Davidon, W. C. 1959. 最小化的变标度方法. ANL-5990 技术报告，阿贡国家实验室，美国能源部，伊利诺伊州阿贡。

Fletcher, R. 1970. 变标度算法的新方法. *计算机杂志* 13: 317–322.
———. 1987. *优化的实用方法*. 第 2 版. 纽约：Wiley.
Fletcher, R., and M. J. D. Powell. 1963. 一种快速收敛的最小化下降法. *计算机杂志* 6: 163–168.
Gleick, J. 2003. *艾萨克·牛顿*. 纽约：Pantheon.
Goldfarb, D. 1970. 通过变分法导出的一族变标度方法. *计算数学* 24: 23–26.
Marquardt, D. W. 1963. 非线性参数最小二乘估计的一种算法. *工业与应用数学学会杂志* 11: 431–441.
Nelder, J. A., and R. Mead. 1965. 函数最小化的单纯形法. *计算机杂志* 7: 308–313.
Newton, I. 1671. *关于流数与无穷级数的方法*. 约翰·考尔森译为 *流数与无穷级数方法* 版，伦敦：Henry Wood Fall，1736 年。
Raphson, J. 1690. *普遍方程分析*. 伦敦：Abellem Swalle 出售。
Shanno, D. F. 1970. 函数最小化的拟牛顿方法的条件数. *计算数学* 24: 647–656.
Westfall, R. S. 1980. *永不安息：艾萨克·牛顿传*. 剑桥：剑桥大学出版社.
Ypma, T. J. 1995. 牛顿–拉普森方法的历史发展. *SIAM 评论* 37: 531–551.

### 另请参见

- [M-5] moptimize() — 模型优化
- [M-4] mathematical — 重要数学函数
- [M-4] statistical — 统计函数

## [M-5] panelsetup() — 面板数据处理

### 语法

```
info =  panelsetup(V, idcol)
info =  panelsetup(V, idcol, minobs)
info =  panelsetup(V, idcol, minobs, maxobs)

real rowvector  panelsstats(info)
real matrix     panelsubmatrix(V, i, info)
void            panelsubview(SV, V, i, info)
```

| V | 实数或字符串矩阵，可能是视图 |
|---|---|
| idcol | 实数标量 |
| minobs | 实数标量 |
| maxobs | 实数标量 |
| info | 实数矩阵 |
| i | 实数标量 |
| SV | 要创建的矩阵，可能是视图 |

### 描述

这些函数用于协助处理面板数据。其思路是使编写如下循环变得容易且快速：

```
for (i=1; i<=number_of_panels; i++) {
    X = matrix corresponding to panel i
    ...
    ... (calculations using X) ...
    ...
}
```

使用这些函数，该循环可变为：

```
st_view(Vid, ., "idvar", "touse")
st_view(V, ., ("x1", "x2", "touse")
info = panelsetup(Vid, 1)
for (i=1; i<=rows(info); i++) {
    X = panelsubmatrix(V, i, info)
    ...
    ... (calculations using X) ...
    ...
}
```

panelsetup(V, idcol, ...) 设置面板处理。它返回一个矩阵（info），该矩阵将被传递给其他面板处理函数。

panelsstats(info) 返回一个行向量，包含面板数量、观测数量、每个面板的最小观测数量和每个面板的最大观测数量。

panelsubmatrix(V, i, info) 返回一个包含面板 i 的 V 内容的矩阵。

panelsubview(SV, V, i, info) 几乎做同样的事。不过，它不返回矩阵，而是将矩阵放入 SV。如果 V 是视图，则放入 SV 的矩阵也将是视图。

### 注释

注释按以下标题呈现：

- 面板数据的定义
- 问题的定义
- 准备工作
- panelsetup() 的使用
- 使用 panelsstats()
- 使用 panelsubmatrix()
- 使用 panelsubview()

### 面板数据的定义

面板数据包括对受试者、国家等的多次观测：

| 受试者 ID | 时间 ID | x1 | x2 |
|---|---|---|---|
| 1 | 1 | 4.2 | 3.7 |
| 1 | 2 | 3.2 | 3.7 |
| 1 | 3 | 9.2 | 4.2 |
| 2 | 1 | 1.7 | 4.0 |
| 2 | 2 | 1.9 | 5.0 |
| 3 | 1 | 9.5 | 1.3 |
| ... | ... | ... | ... |

在上述数据集中，受试者 1 有三次观测，受试者 2 有两次观测，等等。我们将受试者内的标识符标记为时间，但这仅具有暗示性，无论如何，次要标识符在以下内容中都不会发挥作用。

如果我们谈论第一个面板，我们指的是该数据集的前 3 次观测。如果我们谈论第二个，那对应第 4 和第 5 次观测。

通常用字母 i 表示面板编号。通常用 Ti 表示第 i 个面板中的观测数量，即使面板内的数据与随时间重复观测无关。





## 问题定义

我们想要在面板数据上计算某些统计量。计算相当于

\(\sum_{i=1}^K f(X_i)\)

其中求和是跨面板进行的，\(X_i\) 是面板 \(i\) 的数据矩阵。例如，给定上一节中的示例

\(X_1 = \begin{bmatrix} 4.2 & 3.7 \\ 3.2 & 3.7 \\ 9.2 & 4.2 \end{bmatrix}\)

和 \(X_2\) 是类似构造的 \(2 \times 2\) 矩阵。

取决于计算的性质，会有以下情况：

- 1. 我们希望使用所有面板，
- 2. 我们希望仅使用包含两个或更多观测值的面板，以及
- 3. 我们希望在所有面板中使用相同数量的观测值（平衡面板）。

除了简单的此类问题，

\(\sum_{i=1}^K f(X_i)\)

你可能还需要处理如下形式的问题，

\(\sum_{i=1}^K f(X_i, Y_i, ...)\)

也就是说，你可能需要处理每个主体有多个矩阵的问题。

我们仅用求和算子作为说明，尽管它是最常见的。你的问题可能是

\(F(X_1, Y_1, ..., X_2, Y_2, ...)\)

## 准备

在使用本文档中记录的函数之前，创建包含数据的矩阵或矩阵。为说明起见，创建包含我们示例问题中所有数据的 \(V\) 将就足够了：

```
V =
[ 1  1  4.2  3.7
  1  2  3.2  3.7
  1  3  9.2  4.2
  2  1  1.7  1.0
  2  2  1.9  5.0
  3  1  9.5  1.3
  ... ]
```

但你可能会发现创建至少两个矩阵更方便（我们也推荐这样做），一个包含主体标识符，另一个包含 X 变量（并完全省略主体内的“时间”标识符）：

```
V1 = [ 1
       1
       1
       2
       2
       3
       ... ]

V2 = [ 4.2  3.7
       3.2  3.7
       9.2  4.2
       1.7  1.0
       1.9  5.0
       9.5  1.3
       ... ]
```

在上述内容中，矩阵 V1 包含主体标识符，矩阵 V2 包含所有 X 矩阵的数据，用于

\(\sum_{i=1}^{K} f(X_i)\)

如果你的计算是

\(\sum_{i=1}^{K} f(X_i, Y_i, \dots)\)

创建额外的 V 矩阵，V3 对应 Yi，依此类推。

要创建这些矩阵，请使用 [M-5] st_view()

```
st_view(V1, ., "idvar")
st_view(V2, ., ("x1", "x2"), "tobs")
```

尽管如果你偏好，也可以使用 [M-5] st_data()。使用 st_view() 将节省内存。你也可以随意构建 V1, V2, ...，它们只是矩阵。确保矩阵对齐，例如：一个矩阵的第 4 行对应另一个矩阵的第 4 行。我们在上面通过假设数据集中已包含（或构建）时间变量来实现这一点。

## 使用 panelsetup()

panelsetup(Vi, idcol, ...) 设置面板处理，返回一个 K x 2 矩阵，其中包含每个面板的一行。该行记录对应于该面板的第一个和最后一个观测编号（V 中的行号）。

例如，在我们的示例中，panelsetup() 将返回

```
[ 1  3
  4  5
  6  9
  .  .
  .  . ]
```

第一个面板记录在观测值 1 到 3 中；它包含 3 − 1 + 1 = 3 个观测值。第二个面板记录在观测值 4 到 5 中，包含 5 − 4 + 1 = 2 个观测值，依此类推。我们将第三个面板记录为观测值 6 到 9，尽管我们没有向你展示足够的原始数据让你知道 9 是 ID 3 的最后一个观测值。

panelsetup() 在构建此结果方面具有更多功能，但重要的是要认识到，返回此观测编号矩阵就是 panelsetup() 所做的全部工作。其他面板函数只需要知道这个矩阵。它们使用 panelsetup() 生成的信息，但同样可以使用任何包含观测编号的两列矩阵。相应地，panelsetup() 不会进行任何秘密行为来占用内存、使你进入某种模式或其他任何事情：panelsetup() 仅生成此矩阵。

panelsetup() 返回的矩阵的行数等于 K，即面板的数量。

panelsetup() 的语法是

```
info = panelsetup(V, idcol, minobs, maxobs)
```

最后两个参数是可选的。

必需参数 V 指定包含至少面板识别号的矩阵，必需参数 idcol 指定 V 中包含该 ID 的列。在这里，我们将使用仅包含识别号的矩阵 V1：

```
info = panelsetup(V, 1)
```

两个可选参数是 minobs 和 maxobs。minobs 指定我们愿意容忍的面板内最小观测数：如果一个面板的观测数少于此值，我们希望完全省略它。例如，如果我们指定

```
info = panelsetup(V1, 1, 3)
```

那么 panelsetup() 将包含更少的行。在我们的示例中，返回的 info 矩阵将包含

```
[ 1  3
  6  9
  .  .
  .  . ]
```

观测值 4 和 5 现在被省略，因为它们对应于一个两观测值的面板，我们表示只有包含三个或更多观测值的面板才应被包括。

我们选择三作为演示。事实上，最常见的是编码

```
info = panelsetup(V1, 1, 2)
```

因为这消除了单例（只有一个观测值的面板）。

最后一个可选参数是 maxobs。例如，

```
info = panelsetup(V1, 1, 2, 5)
```

表示每个面板最多包含五个观测值。超过五个的观测值将被修剪。如果我们编码

```
info = panelsetup(V1, 1, 3, 3)
```

那么包含在 `info` 中的所有面板都将有三个观测值。如果一个面板少于三个观测值，它将被完全省略。如果一个面板多于三个观测值，则只包括前三个。

每个面板具有相同观测数量的面板数据集被称为平衡。`panelsetup()` 还提供面板平衡功能。如果你将 `maxobs` 指定为 0，则

- 1. `panelsetup()` 首先计算具有 `minobs` 个观测值或更多观测值的面板中的 `min(T)`。将该数字称为 `m`。
- 2. `panelsetup()` 然后返回 `panelsetup(V1, idcol, m, m)`，从而创建大小为 `m` 的平衡面板，并生成一个在面板数量最大的前提下具有最大面板内观测数量的数据集。

如果我们编码

```
info = panelsetup(V1, 1, 2, 0)
```

那么 `panelsetup()` 将在不允许单例且面板平衡的约束下，创建面板数量最多且面板内观测数量最多的面板。

## 使用 panelstats()

`panelstats(info)` 可用于任何包含观测编号的两列矩阵。`panelstats()` 返回一个行向量，包含

```
panelstats()[1] = number of panels (same as `rows(info)`)
panelstats()[2] = number of observations
panelstats()[3] = min(T)
panelstats()[4] = max(T)
```

## 使用 panelsubmatrix()

使用 `panelsetup()` 创建 `info` 矩阵后，你可以使用以下命令获取对应于第 `i` 个面板的矩阵：

```
X = panelsubmatrix(V, i, info)
```

`panelsubmatrix()` 不必与用于生成 `info` 的相同矩阵一起使用。我们创建了包含 `id` 编号的矩阵 `V1`，并创建了包含 `x` 变量的矩阵 `V2`

```
st_view(V1, ., "idvar", "tenure")
st_view(V2, ., ("x1", "x2"), "tenure")
```

并使用 `V1` 创建 `info`：

```
info = panelsetup(V1, 1)
```

现在我们可以通过编码创建相应的 X 矩阵

```
X = panelsubmatrix(V2, i, info)
```

并且，如果我们创建了对应于 Y1 的 V3 矩阵，我们也可以编码

```
Y = panelsubmatrix(V3, i, info)
```

依此类推。

## 使用 panelsubview()

panelsubview() 的工作方式与 panelsubmatrix() 非常相似。区别在于，你不再编码

```
X = panelsubmatrix(V, i, info)
```

而是编码

```
panelsubview(X, V, i, info)
```

要定义的矩阵成为 panelsubview() 的第一个参数。这是因为 panelsubview() 是专门为与视图一起工作而设计的。panelsubmatrix() 可以与视图一起使用，但 panelsubview() 会做一些特殊的事情。与返回普通矩阵（在行话中称为数组）不同，如果 V 是视图，panelsubview() 会在其第一个参数中返回一个视图。视图节省内存。

视图可以节省大量内存，因此你似乎总是希望用 panelsubview() 代替 panelsubmatrix()。然而，并非总有人意识到，访问视图中记录的数据对 Mata 来说需要更长时间，因此存在权衡。

如果面板可能很大，你希望使用 panelsubview()。节省内存高于所有其他考虑因素。

事实上，大多数数据集中出现的面板并不大，即使数据集本身很大。如果你打算对 X 进行许多计算，你可能希望使用 panelsubmatrix()。

panelsubmatrix() 和 panelsubview() 都适用于视图和非视图矩阵。当基础矩阵 V 不是视图时，panelsubview() 会生成一个常规矩阵，就像 panelsubmatrix() 一样。区别在于，当 V 是视图时，panelsubview() 会生成一个视图，而 panelsubmatrix() 始终生成一个非视图矩阵。

## 符合性

panelsetup(V, idcol, minobs, maxobs):

- V: r x c
- idcol: 1 x 1
- minobs: 1 x 1 (optional)
- maxobs: 1 x 1 (optional)
- result: K x 2, K = number of panels

panelstats(info):

- info: K x 2
- result: 1 x 4





panelsubmatrix(V, i, info):
    V:  r x c
    i:  1 x 1,  1 <= i <= rows(info)
    info: K x 2
    result:  t x c,  t = number of obs. in panel

panelsubview(SV, V, i, info):
    input:
        SV:  irrelevant
        V:   r x c
        i:   1 x 1,  1 <= i <= rows(info)
        info: K x 2
        result: t x c,  t = number of obs. in panel
    output:
        SV:  t x c,  t = number of obs. in panel

### Diagnostics

panelsubmatrix(V, i, info) 和 panelsubview(SV, V, i, info) 在 i < 1 或 i > rows(info) 时会中止并报错。

panelsetup() 可以返回一个 0 x 2 的结果。

### Also see

[M-4] utility — 矩阵实用函数

## [M-5] pathjoin() — 文件路径操作

### Syntax

```
string scalar pathjoin(string scalar path1, string scalar path2)
void pathsplit(string scalar path, path1, path2)
string scalar pathbasename(string scalar path)
string scalar pathsuffix(string scalar path)
string scalar pathrmsuffix(string scalar path)
real scalar pathisurl(string scalar path)
real scalar pathisabs(string scalar path)
real scalar pathisciisuffix(string scalar path)
real scalar pathstatasuffix(string scalar path)
string rowvector pathlist(string scalar dirlist)
string rowvector pathlist()
string rowvector pathsubsysdir(string rowvector pathlist)
string rowvector pathsearchlist(string scalar fn)
```

### Description

pathjoin(path1, path2) 从逻辑上构成 path1/path2，但会以适当的样式执行。例如，path1 可能是一个 URL，而 path2 是一个 Windows 的 dirname\filename，即便如此，这两个路径仍会被正确连接。所有关于 path1 是否以目录分隔符结尾、path2 是否以目录分隔符开头等问题，都会自动处理。

pathsplit(path, path1, path2) 执行逆操作，移除路径的最后一个元素（通常是文件名），并将其存储在 path2 中，将其余部分存储在 path1 中。

pathbasename(path) 返回路径的最后一个元素。

pathsuffix(path) 返回文件后缀，带前导点（如果存在），否则返回 ""。例如，pathsuffix("this.that.ado") 返回 ".ado"。

pathrmsuffix(path) 返回移除后缀后的路径（如果存在后缀）。例如，pathrmsuffix("this.that.ado") 返回 "this.that"。

pathisurl(path) 如果 path 是 URL 则返回 1，否则返回 0。

pathisabs(path) 如果 path 是绝对路径则返回 1，如果是相对路径则返回 0。c:\this 是绝对路径。this\that 是相对路径。URL 被视为绝对路径。

pathisciisuffix(path) 和 pathstatasuffix(path) 主要供 StataCorp 使用。pathisciisuffix() 如果根据文件后缀已知文件为 ASCII，则返回 1。StataCorp 在 Stata 的 not 命令中使用此函数，以决定在下载过程中是否应修改跨操作系统不同的行尾字符。pathstatasuffix() 是 Stata 的 net 和 update 命令用于决定文件是否属于官方目录的函数。pathstatasuffix("example.ado") 为真，但 pathstatasuffix("example.do") 为假，因为 do 文件不会放入系统目录。

pathlist(dirlist) 返回一个行向量，其每个元素包含分号分隔的路径列表 dirlist 的一个元素。例如，pathlist("a;b;c") 返回 ("a", "b", "c")。

pathlist() 不带参数时返回 pathlist(c("adopath"))，即官方 Stata ado 路径的拆分元素。

pathsubsysdir(pathlist) 返回 pathlist，其中任何作为 Stata 系统目录简写的元素（例如 UPDATES、PLUS、PERSONAL）都会被替换为实际目录名。例如，获取 Stata 搜索文件的官方目录的正确方法是 pathsubsysdir(pathlist())。

pathsearchlist(jn) 返回一个行向量。其元素是完整路径/文件名，按顺序指定 Stata 将沿官方 Stata ado 路径查找 jn 的所有位置。

### Remarks

使用这些函数，你更有可能编写出无论操作系统如何都能正确运行的代码。

### Conformability

- pathjoin(path1, path2):
- path1: 1 x 1
- path2: 1 x 1
- result: 1 x 1

- pathsplit(path, path1, path2):
- input:
-   path: 1 x 1
- output:
-   path1: 1 x 1
-   path2: 1 x 1

- pathbasename(path), pathsuffix(path), pathrmsuffix(path):
- path: 1 x 1
- result: 1 x 1

- pathisurl(path), pathisabs(path), pathisciisuffix(path), pathstatasuffix(path):
- path: 1 x 1
- result: 1 x 1

- pathlist(dirlist):
- dirlist: 1 x 1 (optional)
- result: 1 x k

- pathsubsysdir(pathlist):
- pathlist: 1 x k
- result: 1 x k

- pathsearchlist(fn):
- fn: 1 x 1
- result: 1 x k

### Diagnostics

如果路径对于操作系统来说太长，所有例程都会中止并报错；其他情况不会导致中止并报错。

### Also see

- [M-4] io — I/O 函数

## [M-5] pinv() — Moore-Penrose 伪逆

### Syntax

```
numeric matrix  pinv(numeric matrix A)
numeric matrix  pinv(numeric matrix A, rank)
numeric matrix  pinv(numeric matrix A, rank, real scalar tol)

real scalar     _pinv(numeric matrix A)
real scalar     _pinv(numeric matrix A, real scalar tol)
```

rank 的类型无关紧要；A 的秩会返回到该位置。

要获取具有不同归一化的对称矩阵的广义逆，请参见 [M-5] invsym()。

### Description

pinv(A) 返回实数或复数、对称或非对称、方阵或非方阵矩阵 A 的唯一 Moore–Penrose 伪逆。

pinv(A, rank) 做同样的事情，并在 rank 中返回 A 的秩。

pinv(A, rank, tol) 做同样的事情，并允许你指定用于确定 A 的秩的容差，该容差也用于伪逆的计算。有关可选 tol 参数的信息，请参见 [M-5] svsolve() 和 [M-1] tolerance。

pinv(A) 和 pinv(A, tol) 与 pinv() 做同样的事情，只是 A 被替换为其逆，并且返回秩。

### Remarks

Moore–Penrose 伪逆也称为 Moore–Penrose 逆和广义逆。无论你怎么称呼它，矩阵 A 的伪逆 A* 满足四个条件。

```
A(A*)A = A
(A*)A(A*) = A*
(A(A*))' = A(A*)
((A*)A)' = (A*)A
```

其中转置算符 ' 在 A 为复数时理解为共轭转置。另外，如果 A 是满秩的，则 $A^* = A^{-1}$。

pinv(A) 在逻辑上等价于 svsolve(A, I(rows(A))); 有关详细信息和可选 tol 参数的用法，请参见 [M-5] svsolve()。

### Conformability

- pinv(A, rank, tol):
- input:
- A: r x c
- tol: 1 x 1 (optional)
- output:
- rank: 1 x 1 (optional)
- result: c x r

- _pinv(A, tol):
- input:
- A: r x c
- tol: 1 x 1 (optional)
- output:
- result: c x r
- 1 x 1 (containing rank)

### Diagnostics

这些函数返回的逆如果 A 是实数则为实数，如果 A 是复数则为复数。

如果 A 包含缺失值，pinv(A, rank, tol) 和 _pinv(A, tol) 会返回缺失结果。

如果用于计算 SVD 的算法 [M-5] svd() 未能收敛，pinv() 和 _pinv() 也会返回缺失值。这是一个近乎零概率的事件。在此情况下，rank 也会作为缺失值返回。

有关可选 tol 参数的信息，请参见 [M-5] svsolve() 和 [M-1] tolerance。

### References

- James, I. 2002. 《杰出数学家：从欧勒到冯·诺依曼》。剑桥：剑桥大学出版社。

- Moore, E. H. 1920. 《关于一般代数矩阵的倒数》。美国数学学会通报 26: 394–395。

- Penrose, R. 1955. 《矩阵的广义逆》。剑桥哲学学会数学论文集 51: 406–415。

### Also see

- [M-5] invsym() — 对称实矩阵求逆
- [M-5] cholinv() — 对称正定矩阵求逆
- [M-5] luinv() — 方阵求逆
- [M-5] qrinv() — 通过 QR 分解求矩阵的广义逆
- [M-5] svd() — 奇异值分解
- [M-5] fullsvd() — 完整奇异值分解
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 及求取 A 逆的函数

Eliakim Hastings Moore (1862–1932) 出生于俄亥俄州马里埃塔。他在耶鲁大学学习数学和天文学，并因关于 n 维几何的论文获得博士学位。在德国学习一年，并在西北大学和耶鲁大学任教后，他于 1892 年定居于芝加哥大学。Moore 从事代数（包括域和群）、几何基础和分析基础、代数几何、数论和积分方程方面的工作。他是一位鼓舞人心的教师和美国数学界的伟大组织者，在美国数学学会早期发挥了重要作用。

Roger Penrose (1931– ) 出生于英国科尔切斯特。他的父亲是一位注重统计的医学遗传学家，母亲是一名医生。Penrose 在伦敦大学学院和剑桥大学学习数学，并于 1955 年发表了一篇关于广义矩阵逆的文章。他在英国和美国的几所大学任教和研究，之后于 1973 年被任命为牛津大学 Rouse Ball 数学教授。Penrose 或许最著名的是其涵盖宇宙学和广义相对论（包括与斯蒂芬·霍金的合作）到关于平面铺砌结果的纯数学的论文，以及其半通俗性和广泛涉猎的书籍，这些书籍在物理学、计算机、心智和意识之间建立了有争议的联系。他于 1994 年被封为爵士。





## [M-5] polyeval() — 操作和求值多项式

### 语法

- numeric vector polyeval(numeric rowvector c, numeric vector x)
- numeric rowvector polysolve(numeric vector y, numeric vector x)
- numeric rowvector polytrim(numeric vector c)
- numeric rowvector polyderiv(numeric rowvector c, real scalar i)
- numeric rowvector polyinteg(numeric rowvector c, real scalar i)
- numeric rowvector polyadd(numeric rowvector c1, numeric rowvector c2)
- numeric rowvector polymult(numeric rowvector c1, numeric rowvector c2)
- void polydiv(numeric rowvector c1, numeric rowvector c2, cq, cr)
- complex rowvector polyroots(numeric rowvector c)

在上述内容中，行向量 c 包含一个 (cols(c)-1) 次多项式的系数。例如。

```
c = (4,2,1)
```

记录多项式

```
4 + 2x + x^2
```

### 描述

polyeval(c, x) 在 x 中记录的每个值上求多项式 c 的值，并将结果返回为与 x 兼容的向量。例如，polyeval((4,2,1), (3\5)) 返回 (4+2*3+3^2 \ 4+2*5+5^2) = (19\39)。

polysolve(y, x) 返回拟合 y = polyeval(c, x) 的最低次数多项式 c。解法通过拉格朗日插值公式实现。

polytrim(c) 返回移除尾随零后的多项式 c。例如，polytrim((1,2,3,0)) 返回 (1,2,3)。polytrim((0,0,0,0)) 返回 (0)。因此，如果 n = cols(polytrim(c))，则 c 记录一个 (n-1) 次多项式。

polyderiv(c, i) 返回多项式 c 的 i 阶导多项式。例如，polyderiv((4,2,1), 1) 返回 (2,2)（4+2x+x^2 的导数是 2+2x）。多项式 c 在 x 处的一阶导数值为 polyeval(polyderiv(c,1),x)。

polyinteg(c, i) 返回多项式 c 的 i 阶积分多项式。例如，polyinteg((4,2,1), 1) 返回 (0,4,1, .333333)（4+2x+x^2 的积分是 0+4x+x^2+.3333x^3）。多项式 c 在 x 处的积分值为 polyeval(polyinteg(c,1), x)。

polyadd(c1, c2) 返回多项式 c1 和 c2 的和多项式。例如，polyadd((2,1), (3,5,1)) 为 (5,6,1)（2+x 和 3+5x+x^2 的和是 5+6x+x^2）。

polymult(c1, c2) 返回多项式 c1 和 c2 的积多项式。例如，polymult((2,1), (3,5,1)) 为 (6,13,7,1)（2+x 和 3+5x+x^2 的积是 6+13x+7x^2+x^3）。

polydiv(c1, c2, cq, cr) 计算多项式 c1/c2，将商多项式存储在 cq 中，将余数多项式存储在 cr 中。例如，polydiv((3,5,1), (2,1), cq, cr) 返回 cq=(3,1) 和 cr=(-3)；即，

$$\frac{3+5x+x^2}{2+x} = 3+x \text{ with a remainder of } -3$$

或

$$3+5x+x^2 = (3+x)(2+x) - 3$$

polyroots(c) 查找多项式 c 的根，并将其以复数行向量形式返回（即使 c 是实数，结果也是复数）。例如，polyroots((3,5,1)) 返回 (-4.303+0i, -.697+0i)（3+5x+x^2 的根是 -4.303 和 -.697）。

### 注释

给定定义 x 中 n-1 次多项式的实系数或复系数 c，polyroots(c) 返回满足以下条件的 n-1 个根：

$$0 = c_1 + c_2 x^1 + c_3 x^2 + \cdots + c_n x^{n-1}$$

polyroots(c) 通过计算伴随矩阵的特征值来获取根。由 c 定义的多项式的 (n-1) x (n-1) 伴随矩阵为

$$C = \left[ \begin{array}{ccccc} -c_{n-1}s & -c_{n-2}s & \cdots & -c_2s & -c_1s \\ 1 & 0 & \cdots & 0 & 0 \\ 0 & 1 & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 1 & 0 \\ 0 & 0 & \cdots & 0 & 1 \end{array} \right]$$

其中，如果 c 是实数，则 s = 1/c_n，且

$$x = C' \left( \begin{array}{cc} \text{Re}(c_n) & -\text{Im}(c_n) \\ (\text{Re}(c_n))^2 + \text{Im}(c_n))^2 & \text{Re}(c_n)^2 + \text{Im}(c_n))^2 \end{array} \right)$$

否则。

与所有非对称特征值问题一样，返回的根是复数，并按从大到小排序，参见 [M-5] eigensystem()。

### 兼容性

```
polyeval(c, x):
    c:      1 x n, n > 0
    x:      r x 1 or 1 x c
    result: r x 1 or 1 x c
```

```
polysolve(y, x):
    y:      n x 1 or 1 x n, n >= 1
    x:      n x 1 or 1 x n
    result: 1 x k, 1 <= k <= n
```

```
polytrim(c):
    c:      1 x n
    result: 1 x k, 1 <= k <= n
```

```
polyderiv(c, i):
    c:      1 x n, n > 0
    i:      1 x 1, i may be negative
    result: 1 x max(1, n - i)
```

```
polyinteg(c, i):
    c:      1 x n, n > 0
    i:      1 x 1, i may be negative
    result: 1 x max(1, n + i)
```

```
polyadd(c1, c2):
    c1:     1 x n1, n1 > 0
    c2:     1 x n2, n2 > 0
    result: 1 x max(n1, n2)
```

```
polymult(c1, c2):
    c1:     1 x n1, n1 > 0
    c2:     1 x n2, n2 > 0
    result: 1 x n1 + n2 - 1
```

```
polydiv(c1, c2, cq, cr):
    input:
    c1:     1 x n1, n1 > 0
    c2:     1 x n2, n2 > 0
    output:
    cq:     1 x k1, 1 <= k1 <= max(n1 - n2 + 1, 1)
    cr:     1 x k2, 1 <= k2 <= max(n1 - n2, 1)
```

```
polyroots(c):
    c:      1 x n, n > 0
    result: 1 x (k-1), k == cols(polytrim(c))
```

### 诊断

如果多项式系数行向量为空，所有函数都会中止并报错，但不一定会给出指示问题的错误信息。多项式系数行向量可能包含缺失值。

当 i = 0 时，polyderiv(c, i) 返回 c。当 i < 0 时，它返回 polyinteg(c, -i)。当 i 为缺失值时，它返回 (0)（可将缺失值视为正无穷）。

当 i = 0 时，polyinteg(c, i) 返回 c。当 i < 0 时，它返回 polyderiv(c, -i)。如果 i 为缺失值，它会中止并报错（可将缺失值视为正无穷）。

如果 c 的任何元素等于缺失值，polyroots(c) 返回一个缺失值向量。

### 另请参见

- [M-4] mathematical — 重要的数学函数

## [M-5] printf() — 格式化输出

### 语法

```
void  printf(string scalar fmt, r1, r2, ..., rN)
string scalar sprintf(string scalar fmt, r1, r2, ..., rN)
```

其中 fmt 可以包含文本和 %fmts 的混合，例如

```
printf("The result is %9.2f, adjusted\n", result)
printf("%s = %9.0g\n", name, value)
```

fmt 中的 %fmts 与要显示的结果数量必须一一对应。

除了 Stata 提供的常规 %fmts（参见 [D] format）外，还提供了

| 格式 | 含义 |
| :--- | :--- |
| %t | %11.0g, 压缩 |
| %g | %11.0g, 压缩 |
| %e | %11.8e, 压缩 |
| %s | %#s，# = 必要的任何内容 |

压缩是指，在应用指示的格式后，删除所有前导和尾随空格。

C 程序员，请注意：%d 是 Stata 的（旧式）日历日期格式（相当于现代 Stata 的 %td 格式），而非整数格式；格式化整数请使用 %t。

以下字符序列在包含于 fmt 中时具有特殊含义：

| 字符序列 | 含义 |
| :--- | :--- |
| %% | 一个 % |
| \n | 换行符 |
| \r | 回车符 |
| \t | 制表符 |
| \\ | 一个 \\ |

### 描述

printf() 在终端显示输出。

printf() 返回一个字符串，该字符串随后可以在终端显示、写入文件，或以任何字符串可用的方式使用。

### 注释

注释按以下标题呈现：

```
printf()
printf()
```

### printf()

printf() 在终端显示输出。程序可能包含以下行

```
printf("the result is %f\n", result)
```

并显示输出

```
the result is 5.213
```

或者它可能包含以下行

```
printf("{%txt}(space 13){c } Coef. Std. Err.\n")
printf("{%hline 13}{c +}{%nline 24}\n")
printf("{%txt}%12s {c } {res}%10.0g %10.0g\n",
       varname(i), coef(i), se(i))
```

并显示如下输出

| | 系数 | 标准误 |
|---|---|---|
| mpg | -.0058541 | .0005921 |

不要忘记在行末包含 \n。如果不包含 \n，行将继续。例如，代码

```
printf("{%txt}(space 13){c } Coef. Std. Err.\n")
printf("{%hline 13}{c +}{%nline 24}\n")
printf("{%txt}%12s {c } {res}%", varname(i))
printf("%10.0g", coef(i))
printf(" %10.0g", se(i))
printf("\n")
```

产生与上面所示相同的输出。

虽然用户可能未意识到，Stata 会缓冲输出。这使 Stata 更快。然而，缓冲的一个副作用是，输出可能不会在您希望它出现时出现。考虑以下代码片段

```
for (n=1; !converged(b, b0); n++) {
    printf("Iteration %f: diff = %12.0g\n", n, b-b0)
    b0 = b
    ... new calculation of b...
}
```





迭代输出的目的之一是让用户知道代码确实在运行，但按照上面的代码编写方式，用户可能不会在迭代消息发生时看到它们。相反，一段时间内什么都不会出现，然后，出乎意料地，许多迭代消息会在 Stata 缓冲区已满、决定将等待输出发送到终端时出现。

To force output to be displayed, use [M-5] displayflush():

```
for (n=1; !converged(b, b0); n++) {
    printf("Iteration %4.2f: diff = %12.0g\\n", n, b-b0)
    displayflush()
    b0 = b
    ... new calculation of b ...
}
```

只有在像上面这样的情况下才需要使用 displayflush()。在其他情况下，最好让 Stata 决定何时刷新输出缓冲区。（Ado 文件程序员：您从来不必担心这个问题，因为在 ado 级别，所有输出在创建时都会被刷新。然而，Mata 设计为快速，因此 printf() 直到高效时才会强制刷新输出。）

## sprintf()

sprintf() 与 printf() 的区别在于，printf() 将生成的字符串发送到终端，而 sprintf() 返回它。由于 Mata 显示未赋值给变量的表达式的结果，单独使用 sprintf() 也会显示输出：

```
: sprintf("the result is %4.2f\\n", result)
the result is 5.2130a
```

结果与 printf() 生成的结果略有不同，因为输出未赋值表达式例程会将结果缩进 2 个空格并显示字符串中的所有字符（末尾的 0a 是 \\n 换行符）。另外，输出未赋值表达式例程不遵循 SMCL，而是选择显示代码：

```
: sprintf("%txt\\tthe result is {res}%4.2f", result)
{txt}the result is {res}5.213
```

sprintf() 的目的是创建字符串，这些字符串随后将与 printf()、[M-5] display()、fput()（参见 [M-5] fopen()）或其他某些函数一起使用。

假设我们正在创建一个动态格式化的表格。表格中的一列包含整数，我们想要创建一个宽度正好合适的 %fmt。也就是说，如果表格中要出现的整数是 2、9 和 20，我们想要为该列创建一个 %2.0f 格式。我们假设下面的整数在列向量 dof 中：

```
max = 0
for (i=1; i<=rows(dof); i++) {
    len = strlen(sprintf("%4.2f", dof[i]))
    if (len>max) max = len
}
fmt = sprintf("%%%d.0f", max)
```

在上面的代码中，我们两次使用了 sprintf()。我们首先使用 sprintf() 生成整数 dof[1] 的字符串表示，并使用了 %2f 格式，使长度正好是必要的长度，不多不少。我们在 max 中得到了最大长度。如果 dof 包含 2、9 和 20，到循环结束时，max 将包含 2。最后，我们使用 sprintf() 创建了我们想要的 %#.0f 格式：%2.0f。

最终 sprintf() 中的格式字符串 %2#f.0f 有点难以阅读。前两个百分号相当于一个真正的百分号，因此在输出中我们现在有 %，剩下 %f.0f。%f 是一个格式——它是我们用来格式 max 的方式——因此在输出中我们现在有 %2，剩下 .0f。.0f 只是一个字符串，因此最终输出是 %2.0f。

### 符合性

**printf(fmt, r1, r2, ..., rN)**

| 参数 | 维度 |
|------|------|
| fmt | 1 × 1 |
| r1 | 1 × 1 |
| r2 | 1 × 1 |
| ... | ... |
| rN | 1 × 1 |
| 结果 | void |

**sprintf(fmt, r1, r2, ..., rN)**

| 参数 | 维度 |
|------|------|
| fmt | 1 × 1 |
| r1 | 1 × 1 |
| r2 | 1 × 1 |
| ... | ... |
| rN | 1 × 1 |
| 结果 | 1 × 1 |

### 诊断

如果 %fmt 指定错误，或者数值型 %fmt 对应字符串结果或字符串型 %fmt 对应数值结果，或者 fmt 中的 %fmt 数量与指定的结果数量相比太少或太多，printf() 和 sprintf() 将中止并报错。

### 另请参见

- [M-5] displayas() — 设置显示级别
- [M-5] displayflush() — 刷新终端输出缓冲区
- [M-4] io — I/O 函数

## [M-5] qrd() — QR 分解

### 语法

```
void     qrd(numeric matrix A, Q, R)
void     hqrd(numeric matrix A, H, tau, R1)
void     _hqrd(numeric matrix A, tau, R1)
numeric matrix hqrdmultq(numeric matrix H, rowvector tau, numeric matrix X, real scalar transpose)
numeric matrix hqrdmultq1t(numeric matrix H, rowvector tau, numeric matrix X)
numeric matrix hqrdq(numeric matrix H, numeric matrix tau)
numeric matrix hqrdq1(numeric matrix H, numeric matrix tau)
numeric matrix hqrdr(numeric matrix H)
numeric matrix hqrdr1(numeric matrix H)
void     qrdp(numeric matrix A, Q, R, real rowvector p)
void     hqrdp(numeric matrix A, H, tau, R1, real rowvector p)
void     _hqrdp(numeric matrix A, tau, R1, real rowvector p)
void     _hqrdp_la(numeric matrix A, tau, real rowvector p)
```

### 描述

qrd(A, Q, R) 计算 A 的 QR 分解：m × n，m ≥ n，结果返回在 Q 和 R 中。

hqrd(A, H, tau, R1) 计算 A 的 QR 分解：m × n，m ≥ n，但不返回 Q 和 R，而是将 Householder 向量返回在 H 中，将缩放因子 tau（可从中形成 Q）返回，并将上三角矩阵返回在 R1 中；R1 是 R 的一个子矩阵；其定义见下面的“备注”。这样做节省了计算和内存，其他例程允许您操作这些矩阵：

- hqrdmultq(H, tau, X, transpose) 基于 H 和 tau 隐含的 Q 返回 QX 或 Q′X。如果 transpose = 0，则返回 QX，否则返回 Q′X。
- hqrdmultq1t(H, tau, X) 基于 H 和 tau 隐含的 Q1 返回 Q′X。
- hqrdq(H, tau) 返回 H 和 tau 隐含的 Q 矩阵。此函数很少使用。
- hqrdq1(H, tau) 返回 H 和 tau 隐含的 Q1 矩阵。此函数很少使用。
- hqrdr(H) 返回完整的 R 矩阵。此函数很少使用。（您可能会惊讶于 hqrdr() 是 H 的函数而不是 R1，R1 也碰巧存储在 H 中，那里还有其他有用信息。）
- hqrdr1(R) 返回 R1 矩阵。此函数很少使用。

_hqrd(A, tau, R1) 与 hqrd(A, H, tau, R1) 做同样的事情，只是它将 H 覆盖到 A 中，从而节省更多内存。

qrdp(A, Q, R, p) 与 qrd(A, Q, R) 类似：它在 Q 和 R 中返回 A 的 QR 分解。区别在于此例程允许主元化。新参数 p 指定某列是否可用于主元化，在输出时，p 会被覆盖为一个记录实际执行的主元化的置换向量。在输入时，p 可以指定为 .（缺失值）——表示所有列均可用于主元化——或者 p 可以指定为一个包含 0 和 1 的 n × 1 列向量，其中 1 表示该列固定，因此不可主元化。

hqrdp(A, H, tau, R1, p) 是 hqrd(A, H, tau, R1) 的推广，正如 qrdp() 是 qrd() 的推广。

_hqrdp(A, tau, R1, p) 与 hqrdp(A, H, tau, R1, p) 做同样的事情，只是 _hqrdp() 将 H 覆盖到 A 中。

_hqrdp_la() 是执行 QR 计算的 [M-1] LAPACK 例程的接口；上述所有例程都使用它。不建议直接使用 _hqrdp_la()。

### 备注

备注按以下标题呈现：

- QR 分解
- 避免计算 Q
- 主元化
- 删除列的最小二乘解

#### QR 分解

方阵或非方阵矩阵 A 的分解可以写成

A = QR

其中 Q 是正交矩阵（Q'Q = I），R 是上三角矩阵。qrd(A, Q, R) 将进行此计算：

```
: A =

   1   2
1   7   4
2   9   6
3   9   5
4   7   2
5   3   1

: Q = R = -

: qrd(A, Q, R, B)

: Ahat = Q*R

: mreldif(Ahat, A)

3.55271e-16
```

#### 避免计算 Q

事实上，您可能不想使用 qrd()。计算形成 Q 所需的必要成分并不太困难，但从这些必要成分形成 Q 却极其棘手。通常所需的必要成分就是您需要的全部，即 Householder 向量及其缩放因子，称为 H 和 tau。例如，可以写出一个数学函数 f(H, tau, X)，它会为某个矩阵 X 计算 QX 或 Q'X。

另外，QR 分解通常在形状非常不方阵的矩阵 A 上进行：m × n，m >> n。我们可以写出

```
A_{m \times n} = \left[ \begin{array}{cc} Q_1 & Q_2 \\ m \times n & m \times m-n 
\end{array} \right] \left[ \begin{array}{c} R_1 \\ R_2 
\end{array} \right]_{m \times n \quad n \times n} = Q_1 R_1 + Q_2 R_2
```

R2 为零，因此

```
A_{m \times n} = \left[ \begin{array}{cc} Q_1 & Q_2 \\ m \times n & m \times m-n 
\end{array} \right] \left[ \begin{array}{c} R_1 \\ 0 
\end{array} \right]_{n \times n \quad m-n \times n} = Q_1 R_1_{m \times n}
```

因此，只需知道 Q1 和 R1 即可。与其将 QR 分解定义为

```
A = QR, Q : m x m, R : m x n (1)
```

不如将其定义为

```
A = Q1*R1 Q1 : m x n R1 : n x n (1')
```

为了体会节省的空间，考虑 m = 4,000 且 n = 3 的合理情况：

```
A = QR, Q : 4,000 x 4,000, R : 4,000 x 3
```

与

```
A = Q1*R1 Q1 : 4,000 x 3 R1 : 3 x 3
```

内存消耗从 125,094 千字节减少到 94 千字节，节省了 99.92%！

综合上述论点，我们无需保存 Q，因为 Q1 就足够了；我们无需计算 Q1，因为 H 和 tau 就足够了；我们无需存储 R，因为 R1 就足够了。

这就是 hqrd(A, H, tau, R1) 所做的。使用 hqrd() 后，如果您需要将完整的 Q 与某个矩阵 X 相乘，可以使用 hqrdmultq()。使用 hqrd() 后，如果您需要完整的 Q，可以使用 hqrdq() 获得它，但到那时您将进行试图避免的极其棘手的计算，因此您一开始就可以直接使用 qrd()。如果您想要 Q1，可以使用 hqrdq1()。最后，使用 hqrd() 后，如果您需要 R 或 R1，可以使用 hqrdr() 和 hqrdr1()。





| | 1 | 2 |
|---|---|---|
| 1 | 7 | 4 |
| 2 | 9 | 6 |
| 3 | 9 | 6 |
| 4 | 7 | 2 |
| 5 | 3 | 1 |

: H = tau * R1 .

: hqrd(A, H, tau, R1)

: Ahat = hqrd(H, tau) * R1      // i.e., Q1*R1

: mreldif(Ahat, A)
3.55271e-16

## 主元化

带列主元的 QR 分解求解

AP = QR (2)

或者，如果你更喜欢，

AP = Q₁R₁ (2′)

其中 P 是置换矩阵；参见 [M-1] 置换。我们可以将其改写为

A = QRP′ (3)

和

A = Q₁R₁P′ (3′)

列主元可以提高数值精度。函数 qrdp(A, Q, R, p) 和 hqrd(A, H, tau, R1, p) 执行主元化，并以置换向量形式返回置换矩阵 P：

| | 1 | 2 |
|---|---|---|
| 1 | 7 | 4 |
| 2 | 9 | 6 |
| 3 | 9 | 6 |
| 4 | 7 | 2 |
| 5 | 3 | 1 |

: Q = R * p = .

: qrdp(A, Q, R, p)

: Ahat = Q[., invorder(p)]      // i.e., QRP'

: mreldif(Ahat, A)

: H = tau * R1 = p = .

: hqrd(A, H, tau, R1, p)

: Ahat = (hqrd(H, tau)R1)[., invorder(p)]   // i.e., Q1R1P'

: mreldif(Ahat, A)
3.55271e-16

在调用 `qrdp()` 或 `hqrdp()` 之前，我们将 $p$ 设置为 missing，指定所有列都可以进行主元操作。我们也可以将 $p$ 设置为 $(0, 0)$，这将表明两列都有资格进行主元操作。

当不允许主元化，且 $A$ 不是满列秩时，列出现的顺序会影响产生的广义解的类型：实际上，后面的列会被丢弃。当允许主元化时，列会根据数值精度考虑重新排序。在秩不足的情况下，你事先不知道哪些列会被丢弃，因为你不知道列会以什么顺序出现。通常，你不关心，但有时你会关心。

在这种情况下，你可以指定哪些列有资格进行主元化，哪些没有——你将 $p$ 指定为一个向量，如果 $p_{,i}=1$，则第 $i$ 列不得进行主元操作。$p_{,i}=1$ 的列（概念上）被移动到矩阵最前面出现，其余列随后以最优顺序排列。返回在 $p$ 中的置换向量考虑了所有这些情况。

## 丢弃列的最小二乘解

最小二乘解是 QR 分解的一种常见用途。我们希望求解 $x$

$$Ax = b \quad (A: m \times n, \ m \ge n)$$ (4)

问题是，当 $m > n$ 时，(4) 无解，因为方程多于未知数。然后我们希望找到 $x$，使 $(Ax - b)'(Ax - b)$ 最小。

如果 $A$ 是满列秩，那么众所周知，$x$ 的最小二乘解由 `solveupper(R1, Q1'b)` 给出，其中 `solveupper()` 是一个上三角求解器；参见 [M-5] `solveupper()`。

如果 $A$ 不是满列秩，且我们不在乎哪些列被丢弃，那么可以使用相同的解：`solveupper(R1, Q1'b)`。

在上述基础上添加主元化几乎不会使问题复杂化；解变为 `solveupper(R1, Q1'b) [invorder(p)]`。

对于两种情况，完整细节如下

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 3 | 9 | 1 |
| 2 | 3 | 8 | 1 |
| 3 | 3 | 7 | 1 |
| 4 | 3 | 6 | 1 |

: b

| | 1 |
|---|---|
| 1 | 7 |
| 2 | 3 |
| 3 | 12 |
| 4 | 0 |

: H = tau = R1 = p .
: hqrdp(A, H, tau, R1, p)
: q1b = hqrdmult(Qt(A, H, tau, b)
: xhat = solveupper(R1, q1b)[invorder(p)]
    // i.e., Q1'b

: xhat

| | 1 |
|---|---|
| 1 | -1.166666667 |
| 2 | 0.2 |
| 3 | 1.0 |

上述示例中的 A 矩阵不是满列秩：第一列包含一个没有变化的变量，第三列包含截距的数据。上述解是正确的，但我们可能更喜欢包含截距的解。为此，我们需要指定第三列不得进行主元操作：

: p = (0, 0, 1)
: H = tau = R1 = .
: hqrdp(A, H, tau, R1, p)
: q1b = hqrdmultqt(H, tau, b)
: xhat = solveupper(R1, q1b)[invorder(p)]
: xhat

| | 1 |
|---|---|
| 1 | 1.0 |
| 2 | 1.2 |
| 3 | -3.5 |

## 符合性

| 函数 | qrd(A, Q, R) |
|------|--------------|
| 输入 | A: m x n, m >= n |
| 输出 | Q: m x m |
| 输出 | R: m x n |

| 函数 | hqrd(A, H, tau, R) |
|------|--------------------|
| 输入 | A: m x n, m >= n |
| 输出 | H: m x n |
| 输出 | tau: 1 x n |
| 输出 | R: n x n |

| 函数 | _hqrd(A, tau, R) |
|------|------------------|
| 输入 | A: m x n, m >= n |
| 输出 | A: m x n (contains H) |
| 输出 | tau: 1 x n |
| 输出 | R: n x n |

| 函数 | hqrdmultq(H, tau, X, transpose) |
|------|---------------------------------|
| H | m x n |
| tau | 1 x n |
| X | m x c |
| transpose | 1 x 1 |
| 结果 | m x c |

| 函数 | hqrdmultqt(H, tau, X) |
|------|-----------------------|
| H | m x n |
| tau | 1 x n |
| X | m x c |
| 结果 | n x c |

| 函数 | hqrdq(H, tau) |
|------|---------------|
| H | m x n |
| tau | 1 x n |
| 结果 | m x m |

| 函数 | hqrdq1(H, tau) |
|------|----------------|
| H | m x n |
| tau | 1 x n |
| 结果 | m x n |

| 函数 | hqrdr(H) |
|------|----------|
| H | m x n |
| 结果 | m x n |

| 函数 | hqrdr1(H) |
|------|-----------|
| H | m x n |
| 结果 | n x n |

| 函数 | qrdp(A, Q, R, p) |
|------|------------------|
| 输入 | A: m x n, m >= n |
| 输入 | p: 1 x 1 or 1 x n |
| 输出 | Q: m x m |
| 输出 | R: m x n |
| 输出 | p: 1 x n |

| 函数 | hqrdp(A, H, tau, R1, p) |
|------|-------------------------|
| 输入 | A: m x n, m >= n |
| 输入 | p: 1 x 1 or 1 x n |
| 输出 | H: m x n |
| 输出 | tau: 1 x n |
| 输出 | R1: n x n |
| 输出 | p: 1 x n |

| 函数 | _qrdp(A, tau, R1, p) |
|------|----------------------|
| 输入 | A: m x n, m >= n |
| 输入 | p: 1 x 1 or 1 x n |
| 输出 | A: m x n (contains H) |
| 输出 | tau: 1 x n |
| 输出 | R1: n x n |
| 输出 | p: 1 x n |

| 函数 | _qrdp_la(A, tau, p) |
|------|---------------------|
| 输入 | A: m x n, m >= n |
| 输入 | p: 1 x 1 or 1 x n |
| 输出 | A: m x n (contains H) |
| 输出 | tau: 1 x n |
| 输出 | p: 1 x n |

## 诊断

qrd(A, ...), hqrd(A, ...), _hqrd(A, ...), qrdp(A, ...), hqrdp(A, ...), 和 _hqrdp(A, ...) 如果 A 包含缺失值则返回缺失结果。也就是说，Q 将包含全缺失值。R 在对角线及其上方包含缺失值。p 将包含整数 1, 2, ...。

_qrdp(...) 和 `_hqrdp(...)` 如果 A 是视图则会中止并报错。

hqrdmultq(H, tau, X, transpose) 和 hqrdmultqt(H, tau, X) 如果 X 包含缺失值则返回缺失结果。

> Alston Scott Householder (1904–1993) 出生于伊利诺伊州罗克福德，在阿拉巴马州长大。他在西北大学和康奈尔大学学习哲学，随后学习数学，在芝加哥大学获得变分法博士学位。Householder 在芝加哥从事数学生物学研究数年，但于 1946 年转到橡树岭国家实验室，并于 1948 年成为数学分部的创始主任。在那里，他转向数值分析，专攻线性方程和特征系统，并通过评论和研讨会帮助统一了该领域。他最后的职位是在田纳西大学。

## 另请参见

- [M-5] qrsolve() — 使用 QR 分解求解 AX=B 中的 X
- [M-5] qrinv() — 通过 QR 分解求矩阵的广义逆
- [M-4] matrix — 矩阵函数

## [M-5] qrinv() — 通过 QR 分解求矩阵的广义逆

### 语法

```
numeric matrix  qrinv(numeric matrix A)
numeric matrix  qrinv(numeric matrix A, rank)
numeric matrix  qrinv(numeric matrix A, rank, real scalar tol)
real scalar  _qrinv(numeric matrix A)
real scalar  _qrinv(numeric matrix A, real scalar tol)
```

其中 rank 的类型无关紧要；A 的秩将返回在此处。

### 描述

qrinv(A, ...) 返回实数或复数矩阵 A: m × n, m ≥ n 的逆或广义逆。如果指定了可选参数 rank，则 A 的秩将返回在此处。

_qrinv(A, ...) 做同样的事情，只不过它不是返回结果，而是用结果覆盖原始矩阵 A。_qrinv() 返回 A 的秩。

在两种情况下，可选参数 tol 指定确定奇异性的容差；参见下面的注释。

### 注释

qrinv() 和 _qrinv() 最常用于方阵及可能秩不足的矩阵，但也可用于行数多于列数的非方阵。另请参见 [M-5] pinv() 以了解替代方法。参见 [M-5] luinv() 以获取满秩方阵逆的更高效方法，并参见 [M-5] invsym() 以获取实对称矩阵的逆。

当 A 满秩时，qrinv() 计算的逆本质上与更快的 luinv() 计算的相同。当 A 奇异时，qrinv() 和 _qrinv() 计算一个广义逆 A*，它满足

```
A(A*)A = A
(A*)A(A*) = A*
```

对于行数多于列数的非方阵，也会计算此广义逆，然后返回的是一个最小二乘解。如果 A 是 m × n, m ≥ n，且 A 的秩等于 n，则 (A*A)A = I，忽略舍入误差。

qrinv(A) 实现为 qrsolve(A, I(rows(A))); 有关详细信息和可选 tol 参数的用法，请参见 [M-5] qrsolve()。





### 符合性

qrinv(A, rank, tol):
输入:
A: m x n, m >= n
tol: 1 x 1 (可选)
输出:
rank: 1 x 1 (可选)
result: n x m

_qrinv(A, tol):
输入:
A: m x n, m >= n
tol: 1 x 1 (可选)
输出:
A: n x m
result: 1 x 1 (包含秩)

### 诊断

这些函数返回的逆矩阵若 A 为实数则为实数，若 A 为复数则为复数。
如果 A 包含缺失值，qrinv(A, ...) 和 _qrinv(A, ...) 将返回包含缺失值的结果。
如果 A 是视图，_qrinv(A, ...) 将中止并报错。
有关可选 tol 参数的信息，请参见 [M-5] qrsolve() 和 [M-1] tolerance。

### 另请参见

- [M-5] invsym() — 对称实矩阵逆
- [M-5] cholinv() — 对称正定矩阵逆
- [M-5] luinv() — 方阵逆
- [M-5] pinv() — Moore-Penrose 伪逆
- [M-5] qrsolve() — 使用 QR 分解求解 AX=B 中的 X
- [M-5] solve_tol() — 求解器和逆运算使用的容差
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 及获取 A 逆的函数

## [M-5] qrsolve() — 使用 QR 分解求解 AX=B 中的 X

### 语法

```
numeric matrix   qrsolve(A, B)
numeric matrix   qrsolve(A, B, rank)
numeric matrix   qrsolve(A, B, rank, tol)

real scalar      _qrsolve(A, B)
real scalar      _qrsolve(A, B, tol)
```

- 其中
- A:   数值矩阵
- B:   数值矩阵
- rank: 无关；返回的实标量
- tol:  实标量

### 描述

qrsolve(A, B, ...) 使用 QR 分解求解 AX = B 并返回 X。当 A 为奇异矩阵或非方阵时，qrsolve() 计算最小二乘广义解。当指定 rank 时，其中将存放 A 的秩。

_qrsolve(A, B, ...) 做同样的事情，只不过它会销毁 A 的内容并用解覆盖 B。返回的是 A 的秩。

在两种情况下，tol 都指定用于确定 A 是否为满秩的容差。tol 的标准解释方式为：如果指定了 tol > 0，则将其作为默认值的乘数；如果指定了 tol <= 0，则将其作为绝对值用于替代默认值；参见 [M-1] tolerance。

### 注释

qrsolve(A, B, ...) 适用于方阵及可能秩不足的矩阵 A，或当 A 的行数多于列数时。当 A 为方阵且满秩时，qrsolve() 返回的解与 lusolve() 相同（参见 [M-5] lusolve()），误差仅为舍入误差。当 A 为奇异矩阵时，qrsolve() 返回广义（最小二乘）解。

注释按以下标题呈现：

- 推导
- 与逆运算的关系
- 容差

### 推导

我们希望求解 X

```
AX = B (1)
```

对 A 进行 QR 分解，使得 A = QRP'。然后 (1) 可改写为

```
QRP'X = B
```

左乘 Q' 并牢记 Q'Q = QQ' = I，我们得到

```
RP'X = Q'B (2)
```

定义

```
Z = P'X (3)
```

然后 (2) 可改写为

```
RZ = Q'B (4)
```

因为 R 是上三角矩阵，所以求解 (4) 得到 Z 很容易。得到 Z 后，我们可以通过 (3) 得到 X，因为 Z = P'X，左乘 P（并牢记 PP' = I）可得

```
X = PZ
```

有关 QR 分解的更多信息，请参见 [M-5] qrd()。

### 与逆运算的关系

有关一般性讨论，请参见 [M-5] lusolve() 中的“与逆运算的关系”。

有关基于 QR 分解的逆，请参见 [M-5] qrinv()。qrinv(A) 相当于 qrsolve(A, I(rows(A)))，尽管实际并非如此实现。

### 容差

使用的默认容差为

```
eta = 1e-13 * trace(abs(R))/rows(R)
```

其中 R 是 QR 分解的上三角矩阵；参见上文“推导”。当 A 不满秩，差 d 个自由度时，R 也秩不足 d 个自由度，且 R 的底部 d 行基本为零。如果 R 的第 i 个对角元素小于或等于 eta，则将 Z 的第 i 行设为零。因此，如果矩阵是奇异的，qrsolve() 提供广义解。

如果您指定了 tol > 0，则指定的值将用于乘以 eta。或者，您可以指定 tol <= 0，此时指定值的负数将用于替代 eta；参见 [M-1] tolerance。

### 符合性

qrsolve(A, B, rank, tol):
输入:
A: m x n, m >= n
B: m x k
tol: 1 x 1 (可选)
输出:
rank: 1 x 1 (可选)
result: n x k

_qrsolve(A, B, tol):
输入:
A: m x n, m >= n
B: m x k
tol: 1 x 1 (可选)
输出:
A: 0 x 0
B: n x k
result: 1 x 1

### 诊断

如果 A 或 B 包含缺失值，qrsolve(A, B, ...) 和 _qrsolve(A, B, ...) 将返回包含缺失值的结果。

如果 A 或 B 是视图，_qrsolve(A, B, ...) 将中止并报错。

### 另请参见

- [M-5] qrinv() — 通过 QR 分解的矩阵广义逆
- [M-5] qrd() — QR 分解
- [M-5] solvelower() — 求解 AX=B 中的 X，A 为三角矩阵
- [M-5] cholsolve() — 使用 Cholesky 分解求解 AX=B 中的 X
- [M-5] lusolve() — 使用 LU 分解求解 AX=B 中的 X
- [M-5] svsolve() — 使用奇异值分解求解 AX=B 中的 X
- [M-5] solve_tol() — 求解器和逆运算使用的容差
- [M-4] matrix — 矩阵函数
- [M-4] solvers — 求解 AX=B 及获取 A 逆的函数

## [M-5] quadcross() — 四重精度交叉积

### 语法

```
real matrix  quadcross(X, Z)
real matrix  quadcross(X, w, Z)
real matrix  quadcross(X, xc, Z, zc)
real matrix  quadcross(X, xc, w, Z, zc)
real matrix  quadcrossdev(X, x, Z, z)
real matrix  quadcrossdev(X, x, w, Z, z)
real matrix  quadcrossdev(X, xc, x, Z, zc, z)
real matrix  quadcrossdev(X, xc, x, w, Z, zc, z)
```

- X:  实矩阵 X
- xc: 实标量 xc
- x:  实行向量 x
- w:  实向量 w
- Z:  实矩阵 Z
- zc: 实标量 zc
- z:  实行向量 z

### 描述

quadcross() 执行以下形式的计算

- X'X
- X'Z
- X'diag(w)X
- X'diag(w)Z

此函数镜像 cross()（参见 [M-5] cross()），区别在于求和以四重精度而非双精度进行，因此 quadcross() 更准确。

quadcrossdev() 执行以下形式的计算

- (X:-x)'(X:-x)
- (X:-x)'(Z:-z)
- (X:-x)'diag(w)(X:-x)
- (X:-x)'diag(w)(Z:-z)

此函数镜像 crossdev()（参见 [M-5] crossdev()），区别在于求和以四重精度而非双精度进行，因此 quadcrossdev() 更准确。

### 注释

返回的结果是双精度，但创建该双精度结果时的求和计算是以四重精度进行的。

### 符合性

quadcross() 的符合性要求与 cross() 相同；参见 [M-5] cross()。

quadcrossdev() 的符合性要求与 crossdev() 相同；参见 [M-5] crossdev()。

### 诊断

请参见 [M-5] cross() 中的“诊断”和 [M-5] crossdev() 中的“诊断”。

### 另请参见

- [M-5] cross() — 交叉积
- [M-5] crossdev() — 偏差交叉积
- [M-4] statistical — 统计函数
- [M-4] utility — 矩阵实用函数

## [M-5] range() — 指定范围上的向量

### 语法

```
numeric colvector  range(a, b, numeric scalar delta)
numeric colvector  rangen(a, b, real scalar n)
where a and b are numeric scalars.
```

### 描述

range(a, b, delta) 返回一个列向量，从 a 到 b，步长为 abs(delta)（当 b >= a）或 -abs(delta)（当 b < a）。
rangen(a, b, n) 返回一个 round(n) × 1 列向量，从 a 到 b，分 round(n)-1 步。
a 可以小于、等于或大于 b。

### 注释

range(0, 1, .25) 返回 (0 \\ .25 \\ .5 \\ .75 \\ 1)。第三个参数的符号无关紧要；range(0, 1, -.25) 返回相同的结果。range(1, 0, .25) 和 range(1, 0, -.25) 返回 (1 \\ .75 \\ .5 \\ .25 \\ 0)。

rangen(0, .5, 6) 返回 (0 \\ .1 \\ .2 \\ .3 \\ .4 \\ .5)。rangen(.5, 0, 6) 返回 (.5 \\ .4 \\ .3 \\ .2 \\ .1 \\ 0)。

range() 和 rangen() 可用于复数参数。range(1, 1i, .4) 返回 (1 \\ .75+.25i \\ .5+.5i \\ .25+.75i \\ 1i)。rangen(1, 1i, 5) 返回相同的结果。对于 range()，只有 delta 到零的距离重要，因此 range(1, 1i, .41) 将产生相同的结果，range(1, 1i, .25+.312i) 也是如此。

### 符合性

| 参数 | 维度 |
|------|------|
| a | 1 x 1 |
| b | 1 x 1 |
| delta | 1 x 1 |
| result | 如果 a = b，则为 1 x 1；否则为 max(1+abs(b-a)/abs(delta),2) x 1 |

| 参数 | 维度 |
|------|------|
| a | 1 x 1 |
| b | 1 x 1 |
| n | 1 x 1 |





### 诊断

range(a, b, delta) 如果 a、b 或 delta 包含缺失值，或者 abs(b-a)/abs(delta) 导致溢出，或者 1+abs(b-a)/abs(delta) 产生的向量相对于可用内存来说太大，则会中止并报错。

range(a, b, delta) 当 a = b 时返回 1 × 1 的结果。在所有其他情况下，结果为 2 × 1 或更长。

如果 round(n) 小于 0 或为缺失值，range(a, b, n) 会中止并报错。

### 另请参见

- [M-5] standard — 用于创建标准矩阵的函数

## [M-5] rank() — 矩阵的秩

### 语法

```
real scalar  rank(numeric matrix A)
real scalar  rank(numeric matrix A, real scalar tol)
```

### 描述

rank(A) 和 rank(A, tol) 返回 A 的秩：m × n。

### 备注

m × n 矩阵 A 的行秩是 A 中线性无关行的数量。列秩是线性无关列的数量。然而，“行秩”和“列秩”这两个术语仅用于强调。两者相等，结果简称为 A 的秩。

rank() 通过计算 A 的奇异值分解（SVD）中非零奇异值的数量来计算秩，其中“非零”是相对于容差来解释的。rank() 使用与 pinv()（参见 [M-5] pinv()）和 svsolve()（参见 [M-5] svsolve()）相同的容差，可选参数 tol 的指定方式也与这些函数相同。

因此，如果你打算在使用 pinv() 计算逆矩阵之前使用 rank()，最好直接跳过 rank() 并进入 pinv() 步骤，因为 pinv() 会将秩作为计算逆矩阵的副产品返回。如果提前使用 rank()，SVD 将被计算两次。

总的来说，rank() 会重复计算；更糟的是，如果你不打算使用 pinv() 或 svsolve()，而是打算使用其他函数，那么 rank() 返回的秩可能与你随后使用的任何数值方法所隐含的秩不一致，因为每种数值方法都有其自身的精度和容差。

尽管如此，rank() 在交互式和教学场景中很有用。

### 维度一致性

| 参数 | 维度 |
|---|---|
| A: | m × n |
| tol: | 1 × 1（可选） |
| result: | 1 × 1 |

### 诊断

如果 A 包含缺失值，rank(A) 返回缺失值。

### 另请参见

- [M-5] svd() — 奇异值分解
- [M-5] fullsvd() — 全奇异值分解
- [M-5] pinv() — Moore-Penrose 伪逆
- [M-4] matrix — 矩阵函数

## [M-5] Re() — 提取实部或虚部

### 语法

```
real matrix Re(numeric matrix Z)
real matrix Im(numeric matrix Z)
```

### 描述

Re(Z) 返回包含 Z 实部的实矩阵。Z 可以是实数或复数。
Im(Z) 返回包含 Z 虚部的实矩阵。Z 可以是实数或复数。如果 Z 是实数，Im(Z) 返回一个全零矩阵。

### 维度一致性

| 参数 | 维度 |
|---|---|
| Z: | r × c |
| result: | r × c |

### 诊断

Re(Z)。如果 Z 是实数，则直接返回 Z 而非 Z 的副本。这使得对实参数应用 Re() 的执行立即完成。

### 另请参见

- [M-5] C() — 创建复数
- [M-4] scalar — 标量数学函数
- [M-4] utility — 矩阵实用函数

## [M-5] reldif() — 相对/绝对差异

### 语法

- 实数矩阵 reldif(数值矩阵 X, 数值矩阵 Y)
- 实数标量 mreldif(数值矩阵 X, 数值矩阵 Y)
- 实数标量 mreldifsym(数值矩阵 X)
- 实数标量 mreldifre(数值矩阵 X)

### 描述

reldif(X, Y) 按元素计算定义为以下内容的相对差异：

\( r = \frac{|X - Y|}{|Y| + 1} \)

mreldif(X, Y) 返回最大相对差异，等价于 max(reldif(X, Y))。

mreldifsym(X) 等价于 mreldif(X', X)，因此是衡量矩阵距离对称（厄米特）程度的指标。

mreldifre(X) 等价于 mreldif(Re(X)，X)，因此是衡量矩阵距离实数程度的指标。

### 维度一致性

reldif(X, Y):

| 参数 | 维度 |
|---|---|
| X: | r × c |
| Y: | r × c |
| result: | r × c |

mreldif(X, Y):

| 参数 | 维度 |
|---|---|
| X: | r × c |
| Y: | r × c |
| result: | 1 × 1 |

mreldifsym(X):

| 参数 | 维度 |
|---|---|
| X: | n × n |
| result: | 1 × 1 |

mreldifre(X):

| 参数 | 维度 |
|---|---|
| X: | r × c |
| result: | 1 × 1 |

### 诊断

相对差异函数将相等的缺失值视为差异为 0，将不同的缺失值视为差异为缺失值（.）。

```
reldif(., .) == reldif(a, a) == ... == reldif(z, z) == 0
reldif(., a) == reldif(., z) == ... == reldif(y, z) == .
```

### 另请参见

- [M-4] utility — 矩阵实用函数

## [M-5] rows() — 行数和列数

### 语法

```
real scalar rows(transmorphic matrix P)
real scalar cols(transmorphic matrix P)
real scalar length(transmorphic matrix P)
```

### 描述

rows(P) 返回 P 的行数。
cols(P) 返回 P 的列数。
length(P) 返回 rows(P)*cols(P)。

### 备注

length(P) 通常与向量一起使用，如下所示：

```
for (i=1; i<=length(x); i++) {
 ... x[i] ...
}
```

### 维度一致性

| 参数 | 维度 |
|---|---|
| P: | r × c |
| result: | 1 × 1 |

### 诊断

rows(P)、cols(P) 和 length(P) 返回的结果大于或等于零。

### 另请参见

[M-4] utility — 矩阵实用函数

## [M-5] rowshape() — 重塑矩阵

### 语法

```
transmorphic matrix  rowshape(transmorphic matrix T, real scalar r)
transmorphic matrix  colshape(transmorphic matrix T, real scalar c)
```

### 描述

rowshape(T, r) 返回将 T 转换为具有 trunc(r) 行的矩阵。
colshape(T, c) 返回具有 trunc(c) 列的 T。

在两种情况下，元素都按顺序分配，列索引变化更快。有关行索引变化更快的函数，请参见 [M-5] vec()。

### 备注

备注按以下标题呈现：
rowshape() 示例
colshape() 示例

### rowshape() 示例

```
: A
   1  2  3  4
1  11 12 13 14
2  21 22 23 24
3  31 32 33 34
4  41 42 43 44

: rowshape(A, 2)
      1  2  3  4  5  6  7  8
1  11 12 13 14 21 22 23 24
2  31 32 33 34 41 42 43 44
```

### colshape() 示例

```
: colshape(A, 2)
      1  2
1  11 12
2  13 14
3  21 22
4  23 24
5  31 32
6  33 34
7  41 42
8  43 44
```

### 维度一致性

rowshape(T, r):

| 参数 | 维度 |
|---|---|
| T: | r0 × c0 |
| r: | 1 × 1 |
| result: | r × r0c0/r |

colshape(T, c):

| 参数 | 维度 |
|---|---|
| T: | r0 × c0 |
| c: | 1 × 1 |
| result: | r0c0/c × c |

### 诊断

设 r0 和 c0 分别为 T 的行数和列数。

如果 r0 × c0 不能被 trunc(r) 整除，rowshape() 会中止并报错。

如果 r0 × c0 不能被 trunc(c) 整除，colshape() 会中止并报错。

### 另请参见

- [M-4] manipulation — 矩阵操作

## [M-5] runiform() — 均匀和非均匀伪随机变量

### 语法

```
real matrix runiform(real scalar r, real scalar c)
string scalar rseed()
void rseed(string scalar newseed)
void rseed(real scalar newseed)
real matrix rbeta(real scalar r, real scalar c, real matrix a, real matrix b)
real matrix rbinomial(real scalar r, real scalar c, real matrix n, real matrix p)
real matrix rchi2(real scalar r, real scalar c, real matrix df)
real matrix rdiscrete(real scalar r, real scalar c, real colvector p)
real matrix rgamma(real scalar r, real scalar c, real matrix a, real matrix b)
real matrix rhypergeometric(real scalar r, real scalar c, real matrix N, real matrix K, real matrix n)
real matrix rnbinomial(real scalar r, real scalar c, real matrix n, real matrix p)
real matrix rnormal(real scalar r, real scalar c, real matrix m, real matrix s)
real matrix rpoisson(real scalar r, real scalar c, real matrix m)
real matrix rt(real scalar r, real scalar c, real matrix df)
```

### 描述

runiform(r, c) 返回一个 r × c 实数矩阵，其中包含在 [0,1) 上均匀分布的随机变量。runiform() 与 Stata 的 runiform() 函数相同。

rseed() 以加密字符串形式返回当前的随机变量种子。rseed() 返回的内容与 Stata 的 c(seed) 相同；参见 [R] set seed 和 [P] trunc。

rseed(newseed) 设置种子：参数可以指定之前从 rseed() 获得的字符串，也可以指定一个整数。rseed() 的效果与 Stata 的 set seed 命令相同；参见 [R] set seed。





rbeta(r, c, a, b) 返回一个包含 β 随机变量的 r × c 实数矩阵。实数矩阵 a 和 b 包含 β 形状参数。矩阵 a 和 b 必须是 r-一致性的，其中 i = max(rows(a), rows(b)) 且 j = max(cols(a), cols(b))。

rbinomial(r, c, n, p) 返回一个包含二项分布随机变量的 r × c 实数矩阵。实数矩阵 n 和 p 包含试验次数和概率参数。矩阵 n 和 p 必须是 r-一致性的，其中 i = max(rows(n), rows(p)) 且 j = max(cols(n), cols(p))。

rchi2(r, c, df) 返回一个包含卡方分布随机变量的 r × c 实数矩阵。实数矩阵 df 包含自由度参数，其中 i = rows(df) 且 j = cols(df)。

rdiscrete(r, c, p) 返回一个包含来自由向量 p 中的概率指定的离散分布的随机变量的 r × c 实数矩阵，向量 p 的长度为 k。离散变量的范围是 1, 2, ..., k。使用 Walker (1977) 的别名方法从离散分布中采样。

rgamma(r, c, a, b) 返回一个包含伽马分布随机变量的 r × c 实数矩阵。实数矩阵 a 和 b 分别包含伽马形状参数和尺度参数。矩阵 a 和 b 必须是 r-一致性的，其中 i = max(rows(a), rows(b)) 且 j = max(cols(a), cols(b))。

rhypergeometric(r, c, N, K, n) 返回一个包含超几何分布随机变量的 r × c 实数矩阵。整数矩阵 N 包含总体大小，整数矩阵 K 包含每个总体中具有感兴趣属性的元素数量，整数矩阵 n 包含样本大小。矩阵 N、K 和 n 必须是 r-一致性的，其中 i = max(rows(N), rows(K), rows(n)) 且 j = max(cols(N), cols(K), cols(n))。

rnbinomial(r, c, n, p) 返回一个包含负二项分布随机变量的 r × c 实数矩阵。当矩阵 n 的元素为整数值时，rnbinomial() 返回在第 n 次成功之前的失败次数，其中单次抽取的成功概率包含在实数矩阵 p 中。n 的元素也可以是非整数但必须为正。矩阵 n 和 p 必须是 r-一致性的，其中 i = max(rows(n), rows(p)) 且 j = max(cols(n), cols(p))。

rnormal(r, c, m, s) 返回一个包含正态（高斯）分布随机变量的 r × c 实数矩阵。实数矩阵 m 和 s 分别包含均值和标准差参数。矩阵 m 和 s 必须是 r-一致性的，其中 i = max(rows(m), rows(s)) 且 j = max(cols(m), cols(s))。

rpoisson(r, c, m) 返回一个包含泊松分布随机变量的 r × c 实数矩阵。实数矩阵 m 包含泊松均值参数，其中 i = rows(m) 且 j = cols(m)。

rt(r, c, df) 返回一个包含学生 t 分布随机变量的 r × c 实数矩阵。实数矩阵 df 包含自由度参数，其中 i = rows(df) 且 j = cols(df)。

## 备注

此处描述的函数生成随机变量。每个生成器的参数限制与 Stata 随机数函数中记录的相同，除了 rdiscrete()，它没有 Stata 对应函数。

在以下示例中，我们生成并汇总 1,000 个均值为 3、标准差为 1 的随机正态偏差值。

```
: rseed(18579)
: x = rnormal(1000, 1, 3, 1)
: meanvariance(x)
```

| 1 |
|---|
| 2.942981879 |
| 1.061992176 |

下一个示例使用一个 1 × 3 伽马形状参数向量来生成一个 1000 × 3 伽马随机变量矩阵 X。

```
: a = (0.5,1.5,2.5)
: rseed(19579)
: X = rgamma(1000,1,a,1)
: mean(X)
```

| 1 | 2 | 3 |
|---|---|---|
| .5339343609 | 1.510028772 | 2.451447187 |

```
: diagonal(variance(X))'
```

| 1 | 2 | 3 |
|---|---|---|
| .6129792956 | 1.669457192 | 2.284915684 |

X 的第一列包含形状参数为 0.5 的伽马变量，第二列包含形状参数为 1.5 的伽马变量，第三列包含形状参数为 2.5 的伽马变量。

下面我们生成一个 4 × 3 β 变量矩阵，以演示使用两个 r-一致性参数矩阵 a 和 b。

```
: a = (0.5,1.5,2.5)
: b = (0.5,0.75,1,0.1,0.125,1.5,1.5,1.75)
: rseed(18579)
: rbeta(2,1,a,b)
```

| 1 | 2 | 3 |
|---|---|---|
| .608359305 | .3238859912 | .7785175363 |
| .266459731 | .7665943496 | .634730294 |
| .0373430126 | .9246702534 | .851879254 |
| .1903514438 | .5012842811 | .8759050005 |

用于生成这些 β 变量的 4 × 3 形状参数矩阵如下所示：

```
: J(2,1,(rows(b),1,a))
```

| 1 | 2 | 3 |
|---|---|---|
| .5 | 1.5 | 2.5 |
| .5 | 1.5 | 2.5 |
| .5 | 1.5 | 2.5 |
| .5 | 1.5 | 2.5 |

|   | 1 | 2 | 3 |
|---|---|---|---|
| 1 | .5 | .75 | 1 |
| 2 | 1.25 | 1.5 | 1.75 |
| 3 | .5 | .75 | 1 |
| 4 | 1.25 | 1.5 | 1.75 |

## 一致性

```
runiform(r, c):
  r: 1 x 1
  c: 1 x 1
result: r x c
```

```
rseed():
result: 1 x 1
```

```
rseed(newseed):
newseed: 1 x 1
result: void
```

```
rbeta(r, c, a, b):
  r: 1 x 1
  c: 1 x 1
  a: 1 x 1 or i x 1 or 1 x j or i x j
  b: 1 x 1 or i x 1 or 1 x j or i x j
result: r x c or r x c or r x jc or ir x jc
```

```
rbinomial(r, c, n, p):
  r: 1 x 1
  c: 1 x 1
  n: 1 x 1 or i x 1 or 1 x j or i x j
  p: 1 x 1 or i x 1 or 1 x j or i x j
result: r x c or r x c or r x jc or ir x jc
```

```
rchi2(r, c, df):
  r: 1 x 1
  c: 1 x 1
  df: i x j
result: ir x jc
```

```
rdiscrete(r, c, p):
  r: 1 x 1
  c: 1 x 1
  p: k x 1
result: r x c
```

```
rgamma(r, c, a, b):
    r:  1 x 1
    c:  1 x 1
    a:  1 x 1 or i x 1 or 1 x j or i x j
    b:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rhypergeometric(r, c, N, K, n):
    r:  1 x 1
    c:  1 x 1
    N:  1 x 1
    K:  1 x 1 or i x 1 or 1 x j or i x j
    n:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rbinomial(r, c, n, p):
    r:  1 x 1
    c:  1 x 1
    n:  1 x 1 or i x 1 or 1 x j or i x j
    p:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rnormal(r, c, m, s):
    r:  1 x 1
    c:  1 x 1
    m:  1 x 1 or i x 1 or 1 x j or i x j
    s:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

```
rpoisson(r, c, m):
    r:  1 x 1
    c:  1 x 1
    m:  i x j
result:  ir x jc
```

```
rt(r, c, df):
    r:  1 x 1
    c:  1 x 1
    df:  1 x 1 or i x 1 or 1 x j or i x j
result:  r x c or ir x c or r x jc or ir x jc
```

## 诊断

所有随机变量生成器在 r < 0 或 c < 0 时都会中止并报错。

rseed(seed) 在指定字符串种子且其格式不正确（未从 rseed() 获得）时中止并报错。

rnormal(r, c, m, s)、rbeta(r, c, a, b)、rbinomial(r, c, n, p)、rhypergeometric(r, c, N, K, n) 和 rbinomial(r, c, k, p) 在参数矩阵不一致时中止并报错。有关矩阵一致性规则，请参阅 [M-6] 术语表中的 c-conformability。

rdiscrete() 在 p 中的概率不在 [0,1] 内或不等于 1 时中止并报错。

## 参考文献

Walker, A. J. 1977. An efficient method for generating discrete random variables with general distributions. ACM Transactions on Mathematical Software 3: 253–256.

## 另请参见

- [M-5] standard — 用于创建标准矩阵的函数
- [M-5] statistical — 统计函数

## [M-5] runningsum() — 向量的累积和

### 语法

```
numeric vector  runningsum(numeric vector x [, missing])
numeric vector  quadrunning(numeric vector x [, missing])
void            _runningsum(y, numeric vector x [, missing])
void            _quadrunning(y, numeric vector x [, missing])
```

其中可选参数 missing 是一个实标量，用于确定如何处理 x 中的缺失值：

- 1. 将 missing 指定为 0 等同于未指定该参数；x 中的缺失值被视为对总和贡献 0。
- 2. 将 missing 指定为 1 指定 x 中的缺失值将被视为缺失值并使总和变为缺失。

### 描述

runningsum(x) 返回一个与 x 具有相同维度的向量，包含 x 的累积和。缺失值被视为对总和贡献零。

```
runningsum(x, missing) does the same but lets you specify how missing values are treated.
runningsum(y, x) is the same as runningsum(x). runningsum(x, 1) specifies that missing values are to turn the sum to missing where they occur.
quadrunningsum(x) and quadrunningsum(x, missing) do the same but perform the accumulation in quad precision.
_runningsum(y, x [, missing]) and _quadrunning(y, x [, missing]) work the same way, except that rather than returning the running-sum vector, they store the result in y. This method is slightly more efficient when y is a view.
```

### 备注

(1, 2, 3) 的累积和是 (1, 3, 6)。

所有函数返回与参数相同的类型，如果参数是实数则为实数，如果参数是复数则为复数。





## 符合性（Conformability）

runningsum(x, missing), quadrunningsum(x, missing):
    x:      r x 1   或   1 x c
    missing: 1 x 1          (可选)
    result:  r x 1   或   1 x c

_runningsum(y, x, missing), _quadrunningsum(y, x, missing):
    输入:
        x:      r x 1   或   1 x c
        y:      r x 1   或   1 x c      (内容无关)
        missing: 1 x 1          (可选)
    输出:
        y:      r x 1   或   1 x c

## 诊断（Diagnostics）

如果 missing = 0，缺失值被视为对总和贡献零；它们不会使总和变为缺失。否则，缺失值会使总和变为缺失。

如果 y 与 x 不符合 p-conformable 要求且元素类型（eltype）相同，_runningsum(y, x, missing) 和 _quadrunningsum(y, x, missing) 会中止并报错。y 的内容无关。

## 另请参见（Also see）

- [M-5] sum() — 求和
- [M-4] mathematical — 重要的数学函数
- [M-4] utility — 矩阵实用函数

## [M-5] schurd() — Schur 分解

### 语法（Syntax）

```
void schurd(X, T, Q)
void _schurd(X, Q)

void schurdgroupby(X, f, T, Q, w, m)
void _schurdgroupby(X, f, Q, w, m)
```

其中输入为

- X: 数值矩阵
- f: 指针标量（指向用于对特征值分组的函数）

输出为

- T: 数值矩阵（Schur 形式矩阵）
- Q: 数值矩阵（正交或酉矩阵）
- w: 特征值数值向量
- m: 实标量（满足分组条件的特征值个数）

### 描述（Description）

schurd(X, T, Q) 计算方形数值矩阵 X 的 Schur 分解，返回 Schur 形式矩阵 T 和 Schur 向量矩阵 Q。如果 X 是实数，Q 是正交的；如果 X 是复数，Q 是酉的。

_schurd(X, Q) 的作用与 schurd() 相同，只是它将 T 返回在 X 中。

schurdgroupby(X, f, T, Q, w, m) 计算方形数值矩阵 X 的 Schur 分解和特征值，并根据每个特征值是否满足某个条件对结果进行分组。schurdgroupby() 将 Schur 形式矩阵返回在 T 中，将 Schur 向量矩阵返回在 Q 中，将特征值返回在 w 中，将满足条件的特征值个数返回在 m 中。f 是实现每个特征值条件的函数指针，如下文所述。

_schurdgroupby(X, f, Q, w, m) 的作用与 schurdgroupby() 相同，只是它将 T 返回在 X 中。

_schurd_la() 和 _schurdgroupby_la() 是用于实现上述函数的 LAPACK 例程的接口；参见 [M-1] LAPACK。不建议直接使用它们。

### 注释（Remarks）

注释按以下标题呈现：

- Schur 分解
- 对结果进行分组

### Schur 分解

许多算法首先求方阵的 Schur 分解。

矩阵 X 的 Schur 分解可写为

Q' × X × Q = T

其中 T 为 Schur 形式。Q（Schur 向量矩阵）如果 X 是实数则为正交矩阵，如果 X 是复数则为酉矩阵。

如果实方阵是由 1 × 1 和 2 × 2 对角块组成的分块上三角矩阵，则其为 Schur 形式。每个 2 × 2 对角块具有相等的对角元素和异号的非对角元素。如果复方阵是上三角矩阵，则其为 Schur 形式。X 的特征值可通过对 Schur 形式进行几次快速计算得到。

在以下示例中，我们定义 X，求得 Schur 分解，并列出 T。

```
: X=(.31, .69, .13, .56)\31, .5, .72, .42\ .68, .37, .71, .8\ .09, .16, .83, .9)
: schurd(X, T*, Q*)
: T
```

|   | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 2.10742167 | -.1286712792 | .0549744934 | .3329112999 |
| 2 | 0 | -.0766307549 | .3470959084 | .1042286548 |
| 3 | 0 | -.4453774708 | -.0766307549 | .3900309803 |
| 4 | 0 | 0 | 0 | -.4658398402 |

### 对结果进行分组

在许多应用中，如果特征值的模小于一，则存在稳定解；如果特征值的模大于或等于一，则存在爆炸解。人们通常对这些情况分别处理，并希望将 Schur 分解结果分组为对应稳定解的块和对应爆炸解的块。

在以下示例中，我们使用 schurdgroupby() 将稳定解放在前面。schurdgroupby() 的一个参数是指向函数的指针，该函数接受一个复数标量参数（即特征值），若选择该特征值则返回 1，否则返回 0。这里 iststable() 在特征值小于 1 时返回 1：

```
: real scalar iststable(scalar p)
{
    return(abs(p)<1)
}
```

使用此函数对结果进行分组，我们可以看到 Schur 形式矩阵已被重新排序。

```
: schurdgroupby(X, &iststable(), T*, Q*, u*, v*)
: T
```

|   | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | -.0766307549 | .445046622 | .3029641608 | -.0341867415 |
| 2 | -.3473539401 | -.0766307549 | -.1036268268 | .7999058566 |
| 3 | 0 | 0 | .4658398402 | -.3478594686 |
| 4 | 0 | 0 | 0 | 2.10742167 |

列出特征值的模，可以发现它们被分组为稳定组和爆炸组。

```
: abs(w)
          1          2          3          4
1   .4005757984  .4005757984  .4658398402   2.10742167
```

m 包含稳定解的个数

```
: m
  3
```

### 符合性（Conformability）

schurd(X, T, Q):
输入:
  X:  n x n
输出:
  T:  n x n
  Q:  n x n

_schurd(X, Q):
输入:
  X:  n x n
输出:
  X:  n x n
  Q:  n x n

schurdgroupby(X, f, T, Q, w, m):
输入:
  X:  n x n
  f:  1 x 1
输出:
  T:  n x n
  Q:  n x n
  w:  1 x n
  m:  1 x 1

_schurdgroupby(X, f, Q, w, m):
输入:
  X:  n x n
  f:  1 x 1
输出:
  X:  n x n
  Q:  n x n
  w:  1 x n
  m:  1 x 1

### 诊断（Diagnostics）

如果 X 是视图（view），_schurd() 和 _schurdgroupby() 会中止并报错。

如果 X 包含缺失值，schurd()、_schurd()、schurdgroupby() 和 _schurdgroupby() 会返回缺失结果。

schurdgroupby() 通过矩阵变换对结果进行分组。如果问题病态条件很差，应用此矩阵变换可能导致特征值发生变化。在极端情况下，分组后的特征值可能不再满足用于执行分组的条件。

Issai Schur（1875–1941）出生于莫吉廖夫（现属白俄罗斯）。他在柏林大学学习数学和物理，弗罗本尼乌斯是他的老师之一。Schur 凭借关于复数域上一般线性群的有理表示的论文获得博士学位。此后，他在柏林大学（在波恩有一段间隔）任教和研究，直至 1935 年被纳粹解雇。他是一位出色的讲师。Schur 目前主要因其在群表示理论方面的基础性贡献而闻名，但他也在代数的其他领域工作过，包括矩阵、数论和分析。1939 年，他移居巴勒斯坦，后来在那里贫困而终。

### 参考文献（Reference）

Ledermann, W. 1983. Issai Schur and his school in Berlin. Bulletin of the London Mathematical Society 15: 97–106.

### 另请参见（Also see）

- [M-1] LAPACK — LAPACK 线性代数例程
- [M-5] hessenbergd() — Hessenberg 分解
- [M-4] matrix — 矩阵函数

## [M-5] select() — 选择行或列

### 语法（Syntax）

```
transmorphic matrix select(transmorphic matrix X, real vector v)
void st_select(A, transmorphic matrix X, real vector v)
```

### 描述（Description）

select(X, v) 返回 X

1. 省略 v[j]==0 的行（v 为列向量）或
2. 省略 v[j]==0 的列（v 为行向量）。

st_select(A, X, v) 的作用相同，只是结果放置在 A 中，且如果 X 是视图，A 也将是视图。

### 注释（Remarks）

注释按以下标题呈现：

示例
使用 st_select()

### 示例（Examples）

- 1. 要选择 5 x c 矩阵 X 的第 1、2 和 4 行，
  submat = select(X, (1\1\0\1\0))
  参见 [M-2] 下标 了解另一种解决方案，submat = X[(1\2\4), .]。

- 2. 要选择 r x 5 矩阵 X 的第 1、2 和 4 列，
  submat = select(X, (1,1,0,1,0))
  参见 [M-2] 下标 了解另一种解决方案，submat = X[, (1,2,4)]。

- 3. 要选择 X 中第一个元素为正的行，
  submat = select(X, X[, 1]:>0)

- 4. 要选择 X 中第一个元素为正的列，
  submat = select(X, X[1, .]:>0)

- 5. 要选择 X 中没有缺失值的行，
  submat = select(X, rowmissing(X):==0)





- 6. 要选择方阵 X 中对角线元素为正的行和列，

```
pos = diagonal(X) :> 0
submat = select(X, pos)
submat = select(submat, pos')
```

或者，等价地，

```
pos = diagonal(X) :> 0
submat = select(select(X, pos), pos')
```

## 使用 st_select()

### 编码

```
st_select(submat, X, v) (1)
```

产生与编码相同的结果

```
submat = st_select(X, v) (2)
```

区别在于结果的存储方式。如果 X 是视图（不一定是），那么 (1) 将 submat 生成为视图，或者如果你愿意，子视图，而在 (2) 中，submat 将始终是常规（非视图）矩阵。

当 X 是视图时，(1) 的执行速度比 (2) 更快，并且产生的结果占用内存更少。

有关视图的描述，请参见 [M-5] st_view()。

### 符合性

| | |
|---|---|
| select(X, v): | |
| X: | r1 x c1 |
| v: | r1 x 1 或 1 x c1 |
| result: | r2 x c1 或 r1 x c2，r2 <= r1，c2 <= c1 |

| | |
|---|---|
| st_select(A, X, v): | |
| input: | |
| X: | r1 x c1 |
| v: | r1 x 1 或 1 x c1 |
| output: | |
| A: | r2 x c1 或 r1 x c2，r2 <= r1，c2 <= c1 |

### 诊断

无。

### 另请参见

- [M-5] st_subview() — 从视图创建视图
- [M-2] op.colon — 冒号运算符
- [M-2] subscripts — 下标的使用
- [M-4] utility — 矩阵实用函数

## [M-5] setbreakintr() — 中断键处理

### 语法

```
real scalar   setbreakintr(real scalar val)
real scalar   querybreakintr()
real scalar   breakkey()
void          breakkeyreset()
```

### 描述

setbreakintr(val) 关闭（val=0）或打开（val!=0）中断键中断，并返回先前的中断键模式值：如果之前是开启状态则为 1，如果之前是关闭状态则为 0。

querybreakintr() 如果中断键中断处于开启状态，则返回 1，否则返回 0。

breakkey()（用于 setbreakintr(0) 模式）如果自上次重置以来已按下中断键，则返回 1。

breakkeyreset()（用于 setbreakintr(0) 模式）重置中断键。

### 注释

注释按以下标题呈现：

- 默认中断键处理
- 挂起中断键中断
- 中断键轮询

### 默认中断键处理

默认情况下，如果用户按下 Break，Mata 停止执行并将控制权返回给控制台，将返回代码设置为 1。

要获得此行为，您无需做任何事情。您不需要使用这些函数。

### 挂起中断键中断

默认行为称为中断-on-break，也称为 setbreakintr(1) 模式。

另一种选择是中断键挂起，也称为 setbreakintr(0) 模式。

例如，您有几个步骤必须完整执行或完全不执行。实现此目的的方法是

```
val = setbreakintr(0)
...
(critical code) ...
(void) setbreakintr(val)
```

第一行将当前中断键处理模式存储在 val 中，然后将模式设置为中断键挂起。然后运行关键代码。如果在执行关键代码期间用户按下 Break，则将被忽略。最后，代码恢复先前的中断键处理模式。

### 中断键轮询

在编写大型交互式系统时，您可能希望采用中断键轮询编码风格，而不是中断-on-break。在这种替代编码风格中，您关闭中断-on-break：

```
val = setbreakintr(0)
```

并且，从此之后在您的代码中，无论您在何处愿意中断代码，您都会询问（轮询）是否已按下中断键：

```
if (breakkey()) {
...
}
...
```

在这种编码风格中，您必须决定何时何地重置中断键，因为一旦中断键被按下，breakkey() 每次被调用时都将继续返回 1。要重置中断键，请编码：

```
breakkeyreset()
```

您也可以采用混合编码风格，在某些地方使用中断-on-break，在其他地方使用轮询。然后可以使用函数 querybreakintr() 来确定当前模式。

### 符合性

| 函数 | 参数 | 结果 |
|---|---|---|
| setbreakintr(val) | val: 1 x 1 | 1 x 1 |
| querybreakintr(), breakkey() | | 1 x 1 |
| breakkeyreset() | | void |

### 诊断

如果自上次 setbreakintr(0) 或 breakkeyreset() 以来已按下中断键，setbreakintr(1) 将因中断而中止。如果您不希望出现此行为，请在 setbreakintr(1) 之前编码 breakkeyreset()。

编码 setbreakintr(1) 后，请记住恢复 setbreakintr(0) 模式。但是，如果即将执行 exit() 或 _error()，则不需要恢复原始模式。

breakkey() 一旦中断键被按下，将继续返回 1，直到执行 breakkeyreset()。

在 setbreakintr(0) 模式中使用 breakkey() 绝对没有理由，因为它可能返回的唯一值是 0。

### 另请参见

- [M-5] error() — 发出错误消息
- [M-4] programming — 编程函数

## [M-5] sign() — 符号和复数二次函数

### 语法

```
real matrix sign(real matrix R)
real matrix quadrant(complex matrix Z)
```

### 描述

sign(R) 返回 R 的逐元素符号。sign() 的定义如下

| 参数范围 | sign(arg) |
| :--- | :--- |
| arg > . | . |
| arg < 0 | -1 |
| arg = 0 | 0 |
| arg > 0 | 1 |

quadrant(Z) 返回一个实矩阵，记录 Z 中每个复数项的象限。quadrant() 的定义如下

| Re(arg) | Im(arg) | quadrant(arg) |
| :--- | :--- | :--- |
| Re >= . | . | . |
| Re = 0 | Im = 0 | . |
| Re > 0 | Im >= 0 | 1 |
| Re >= 0 | Im > 0 | 2 |
| Re < 0 | Im <= 0 | 3 |
| Re >= 0 | Im < 0 | 4 |

quadrant(+10i)==1, quadrant(-10i)==3; quadrant(+01i)==2, quadrant(0-1i)==4

### 符合性

| 函数 | 参数 | 结果 |
|---|---|---|
| sign(R) | R: r x c | r x c |
| quadrant(Z) | Z: r x c | r x c |

### 诊断

当 R 缺失时，sign(R) 返回缺失值。

当 Z 缺失时，quadrant(Z) 返回缺失值。

### 另请参见

- [M-5] dsign() — 类似 FORTRAN 的 DSIGN() 函数
- [M-4] scalar — 标量数学函数

### 语法

- 数值矩阵 sin(数值矩阵 Z)
- 数值矩阵 cos(数值矩阵 Z)
- 数值矩阵 tan(数值矩阵 Z)
- 数值矩阵 asin(数值矩阵 Z)
- 数值矩阵 acos(数值矩阵 Z)
- 数值矩阵 atan(数值矩阵 Z)
- 实矩阵 atan2(实矩阵 X, 实矩阵 Y)
- 实矩阵 arg(复数矩阵 Z)
- 数值矩阵 sinh(数值矩阵 Z)
- 数值矩阵 cosh(数值矩阵 Z)
- 数值矩阵 tanh(数值矩阵 Z)
- 数值矩阵 asinh(数值矩阵 Z)
- 数值矩阵 acosh(数值矩阵 Z)
- 数值矩阵 atanh(数值矩阵 Z)
- 实标量 pi()

### 描述

sin(Z)、cos(Z) 和 tan(Z) 返回相应的三角函数。角度以弧度为单位。如果参数是实数，则全部返回实数；如果参数是复数，则返回复数。

sin(x)，x 为实数，返回 x 的正弦。sin() 返回 -1 到 1 之间的值。

sin(z)，z 为复数，返回 z 的复正弦。数学定义为 {exp(i * z) - exp(-i * z)}/2i。

cos(x)，x 为实数，返回 x 的余弦。cos() 返回 -1 到 1 之间的值。

cos(z)，z 为复数，返回 z 的复余弦。数学定义为 {exp(i * z) + exp(-i * z)}/2。

tan(x)，x 为实数，返回 x 的正切。

tan(z)，z 为复数，返回 z 的复正切，数学定义为 sin(z)/cos(z)。

asin(Z)、acos(Z) 和 atan(Z) 返回相应的反三角函数。返回结果以弧度为单位。如果参数是实数，则全部返回实数；如果参数是复数，则返回复数。

asin(x)，x 为实数，返回范围 [-π/2, π/2] 的反正弦。如果 x < -1 或 x > 1，则返回缺失值 (.)。

asin(z)，z 为复数，返回复反正弦，数学定义为 -i * ln(i * z + sqrt(1 - z * z))。Re(asin()) 被选择在区间 [-π/2, π/2] 内。

acos(x)，x 为实数，返回范围 [0, π] 的反余弦。如果 x < -1 或 x > 1，则返回缺失值 (.)。

acos(z)，z 为复数，返回复反余弦，数学定义为 i * ln(z + sqrt(z * z - 1))。Re(acos()) 被选择在区间 [0, π] 内。

atan(x)，x 为实数，返回范围 (-π/2, π/2) 的反正切。

atan(z)，z 为复数，返回复反正切，数学定义为 ln((1 + i * z) / (1 - i * z)) / (2i)。Re(atan()) 被选择在区间 [0, π] 内。

atan2(Y, X) 返回由 (X,Y) 确定的向量的角度的弧度值，范围为 [-π, π]。第 1 和 2 象限的结果范围为 [-π, π]，第 4 和 3 象限的范围为 [0, -π]。X 和 Y 必须是实数。atan2(X, Y) 等价于 arg(C(X, Y))。

arg(Z) 返回在正确象限中 Im(Z)/Re(Z) 的反正切，结果范围为 (-π, π]。第 1 和 2 象限为 [0, π]，第 4 和 3 象限为 [0, -π]。arg(Z) 等价于 atan2(Re(Z), Im(Z))。

sinh(Z)、cosh(Z) 和 tanh(Z) 分别返回双曲正弦、双曲余弦和双曲正切。如果参数是实数，则返回值为实数；如果参数是复数，则返回复数。

sinh(x)，x 为实数，返回 x 的双曲正弦，数学定义为 {exp(x) - exp(-x)}/2。

cosh(x)，x 为实数，返回 x 的双曲余弦，数学定义为 {exp(x) + exp(-x)}/2。

tanh(x)，x 为实数，返回 x 的双曲正切，数学定义为 sinh(x)/cosh(x)。

tanh(z)，z 为复数，返回 z 的复双曲正切，数学定义为 sinh(z)/cosh(z)。

asinh(Z)、acosh(Z) 和 atanh(Z) 分别返回反双曲正弦、反双曲余弦和反双曲正切。如果参数是实数，则返回值为实数；如果参数是复数，则返回复数。

asinh(x)，x 为实数，返回反双曲正弦。




asinh(z)，z 为复数，返回复数反双曲正弦；数学上定义为 ln(z + sqrt(z * z + 1))。Im(asinh()) 被选取在区间 [-pi/2, pi/2] 内。

acosh(x)，x 为实数，返回反双曲余弦。如果 x < 1，则返回缺失值 (.)。

acosh(z)，z 为复数，返回复数反双曲余弦，数学上定义为 ln(z + sqrt(z * z - 1))。Im(acosh()) 被选取在区间 [-pi, pi] 内；Re(acosh()) 被选取为非负值。

atanh(x)，x 为实数，返回反双曲正切。如果 |x| > 1，则返回缺失值 (.)。

atanh(z)，z 为复数，返回复数反双曲正切，数学上定义为 ln((1 + z)/(1 - z))/2。Im(atanh()) 被选取在区间 [-pi/2, pi/2] 内。

pi() 返回圆周率 pi 的值。

### 符合性

atan2(X, Y):

| | |
|---|---|
| X | r1 x c1 |
| Y | r2 x c2, X 和 Y r-符合性 |
| result | max(r1,r2) x max(c1,c2) |

pi() 返回一个 1 x 1 标量。

其他所有函数都返回与输入维度相同的矩阵，包含逐元素计算的结果。

### 诊断

当结果为复数时，所有函数对实数参数均返回缺失值。例如，acos(2) = .，而 acos(2+0i) = -1.317i。

### 另请参见

- [M-4] scalar — 标量数学函数

## [M-5] sizeof() — 对象占用的字节数

### 语法

real scalar sizeof(transmorphic matrix A)

### 描述

sizeof(A) 返回 A 占用的字节数。

### 注释

sizeof(A) 返回的数字与 mata describe 显示的相同；参见 [M-3] mata describe。

500 × 5 的实数矩阵占用 20,000 字节：

```
: sizeof(nymatrix)
20000
```

不过，500 × 5 的视图矩阵仅占用 24 字节：

```
: sizeof(nyview)
24
```

要获取函数占用的字节数，请传递一个已解引用的函数指针：

```
: sizeof(*myfcn())
320
```

### 符合性

sizeof(A):

| | |
|---|---|
| A | r x c |
| result | 1 x 1 |

### 诊断

sizeof(A) 返回的数字不包括任何开销，开销通常为 64 字节，但可以更小（在最近使用的标量情况下可小至零）。

如果 A 是指针矩阵，返回的数字反映存储 A 本身所需的内存量，不包括其兄弟项占用的内存。

### 另请参见

[M-4] programming — 编程函数

## [M-5] solve_tol() — 求解器和逆转器使用的容差

### 语法

```
real scalar solve_tol(numeric matrix Z, real scalar usertol)
```

### 描述

solve_tol(Z, usertol) 返回许多 Mata 求解器用于求解 AX = B 以及许多 Mata 逆转器用于获取 A<sup>-1</sup> 时使用的容差。usertol 是用户指定的容差；如果用户未指定容差，则为缺失值。

### 注释

许多 Mata 求解器用于求解 AX = B 以及许多 Mata 逆转器用于获取 A<sup>-1</sup> 时使用的容差为

```
eta = s * trace(abs(Z)) / n (1)
```

其中 s = 1e-13 或用户指定的值，n 为 min(rows(Z), cols(Z))，Z 是与 A 相关的矩阵，通常通过某种分解形式获得，但也可能是 A 本身（例如，如果 A 是三角矩阵）。参见 [M-5] solverlower() 和 [M-5] cholsolve()。

当指定 usertol > 0 且 usertol < . 时，solve_tol() 返回使用 s = usertol 计算的 eta。

当指定 usertol <= 0 时，solve_tol() 返回 -usertol。

当指定 usertol >= . 时，solve_tol() 返回按以下方式计算的默认结果：

- 1. 如果外部实数标量 solvetolerance 不存在（通常情况），则返回使用 s = 1e-13 计算的 eta 值。
- 2. 如果外部实数标量 solvetolerance 存在，
  - a. 如果 _solvetolerance > 0，则返回使用 s = solvetolerance 计算的 eta 值。
  - b. 如果 _solvetolerance <= 0，则返回 -_solvetolerance。

### 符合性

solve_tol(Z, usertol):

| | |
|---|---|
| Z | r × c |
| usertol | 1 × 1 |
| result | 1 × 1 |

### 诊断

solve_tol(Z, usertol) 在计算 (1) 时会跳过 Z 中的缺失值；n 定义为对角线上非缺失元素的数量。

### 另请参见

- [M-4] utility — 矩阵实用函数

## [M-5] solverlower() — 求解 AX=B 中的 X，A 为三角矩阵

### 语法

```
numeric matrix solverlower(A, B [, rank [, tol [, d ]]])
numeric matrix solverupper(A, B [, rank [, tol [, d ]]])
real scalar _solverlower(A, B [, tol [, d ]])
real scalar _solverupper(A, B [, tol [, d ]])
```

- 其中
- A：数值矩阵
- B：数值矩阵
- rank：无关；返回实数标量
- tol：实数标量
- d：数值标量

### 描述

这些函数用于其他求解函数的实现：参见 [M-5] lusolve()、[M-5] qrsolve() 和 [M-5] svsolve()。

solverlower(A, B, ...) 和 _solverlower(A, B, ...) 求解下三角系统。

solverupper(A, B, ...) 和 _solverupper(A, B, ...) 求解上三角系统。

不带前导下划线的函数——solverlower() 和 solverupper()——返回解；A 和 B 保持不变。

带前导下划线的函数——_solverlower() 和 _solverupper()——在 B 中返回解。

如果 A 是奇异矩阵，所有四个函数都会产生广义解。不带下划线的函数（如果指定了该参数）会将 A 的秩放入 rank 中。带下划线的函数返回秩。

奇异性通过 tol 来判定。tol 的标准解释方式为：如果指定了 tol > 0，则将其视为默认值的乘数；如果指定了 tol <= 0，则将其视为替代默认值的绝对量。

所有四个函数都允许可选地指定 d。指定 d = . 等同于未指定 d。

如果指定了 d != .，则该值将被视为出现在 A 的对角线上。实际上，这四个函数并不要求 A 是三角矩阵；它们仅查看下三角或上三角部分，并假设对面三角包含零。当分解实用程序将下三角和上三角都存储在一个矩阵中时，此功能非常有用，因为无需拆分组合矩阵。在这种情况下，有时会发生矩阵的对角线对应一个矩阵但不对应另一个矩阵，而对于另一个矩阵，人们仅知道对角线元素（例如）为 1。此时，您可以指定 d = 1。

### 注释

此处记录的三角求解函数利用 A 中的三角结构，通过递归代入求解 X。

当 A 满秩时，这些函数提供与其他求解函数（如 [M-5] lusolve()、[M-5] qrsolve() 和 [M-5] svsolve()）相同的解。但是，solverlower() 和 solverupper() 函数会因大量计算节省而更快地得出答案。

但是，当 A 是奇异矩阵时，您可能需要考虑是否要使用这些三角求解函数。此处记录的三角求解函数通过在 Aj 为零或过小时（由 tol 确定）将所有 j 的 Bj 设置为 0 来达到广义解。该方法产生广义逆，但存在许多广义逆，这个广义逆可能不具备您想要的其他属性。

注释按以下标题呈现：

- 推导
- 容差

### 推导

我们希望求解

```
AX = B
```

当 A 为三角矩阵时。首先考虑下三角情况。solverlower() 可以处理 B 和 X 的全矩阵，但让我们假设 X: n x 1 和 B: m x 1：

```
[ a11  0   0  ...  0 ]   [ x1 ]   [ b1 ]
[ a21  0   0  ...  0 ]   [ x2 ]   [ b2 ]
[  .   .   .  ...  . ] * [  . ] = [  . ]
[  .   .   .  ...  . ]   [  . ]   [  . ]
[ am1 am2 am3 ... amn ] [ xn ]   [ bm ]
```

要求解的第一个方程是

```
a11x1 = b1
```

解为

```
x1 = b1 / a11
```

要求解的第二个方程是

```
a21x1 + a22x2 = b2
```

由于我们已经求解了 x1，解为

```
x2 = (b2 - a21x1) / a22
```

对 A 的其余行采用类似方法。如果 B 和 X 中有其他列，则可以像上面处理第一列一样处理每个其余列。

在上三角情况下，公式类似，只不过是从 A 的最后一行开始。




## 容差

在 (2) 和 (3) 中，我们除以 A 的对角元素。如果元素 $a_{i,i}$ 的绝对值小于 eta，则将相应的 $x_i$ 设为零。eta 由以下给出

```
eta = 1e-13 * trace(abs(A))/rows(A)
```

如果您指定 `tol > 0`，则您指定的值用于乘以 `eta`。或者，您可以指定 `tol <= 0`，然后您指定的值的负数将代替 `eta` 使用；请参阅 [M-1] `tolerance`。

## 维度一致性

solverlower(A, B, rank, tol, d)、solverupper(A, B, rank, tol, d):

| 参数 | 维度 |
|------|------|
| A | n × n |
| B | n × k |
| tol | 1 × 1（可选） |
| d | 1 × 1（可选） |

输出：

| 参数 | 维度 |
|------|------|
| rank | 1 × 1（可选） |
| result | n × k |

._solverlower(A, B, tol, d)、._solverupper(A, B, tol, d):

| 参数 | 维度 |
|------|------|
| A | n × n |
| B | n × k |
| tol | 1 × 1（可选） |
| d | 1 × 1（可选） |

输出：

| 参数 | 维度 |
|------|------|
| B | n × k |
| result | 1 × 1（包含 rank） |

## 诊断

`solverlower(A, B, ...)`、`._solverlower(A, B, ...)`、`solverupper(A, B, ...)` 和 `._solverupper(A, B, ...)` 不会验证 A 的上（下）三角是否包含零；它们只是使用 A 的下（上）三角。

如果 B 是视图，`._solverlower(A, B, ...)` 和 `._solverupper(A, B, ...)` 不会因错误而中止，但可能会产生受相当大舍入误差影响的结果。

## 另请参见

+   [M-5] `cholsolve()` — 使用 Cholesky 分解求解 AX=B 中的 X
+   [M-5] `lusolve()` — 使用 LU 分解求解 AX=B 中的 X
+   [M-5] `qrsolve()` — 使用 QR 分解求解 AX=B 中的 X
+   [M-5] `svsolve()` — 使用奇异值分解求解 AX=B 中的 X
+   [M-5] `solve_tol()` — 求解器和逆矩阵使用的容差
+   [M-4] `matrix` — 矩阵函数

## [M-5] sort() — 重新排序矩阵的行

### 语法

```
transmorphic matrix  sort(transmorphic matrix X, real rowvector idx)
void                 _sort(transmorphic matrix X, real rowvector idx)

transmorphic matrix  jumble(transmorphic matrix X)
void                 _jumble(transmorphic matrix X)

real colvector       order(transmorphic matrix X, real rowvector idx)
real colvector       unorder(real scalar n)

void                 _collate(transmorphic matrix X, real colvector p)
```

### 其中

+   1. X 不能是指针矩阵。
+   2. p 必须是一个排列列向量，即一个 1 × c 向量，以某种顺序包含整数 1, 2, ..., c。

### 描述

sort(X, idx) 返回按 idx 指定的列的升序或降序排列行的 X。例如，sort(X, 1) 按 X 的第一列对 X 进行排序；sort(X, (1,2)) 按 X 的第一列和第二列对 X 进行排序（意味着第一列值相等的行按其第二列排序）。一般来说，第 i 个排序键是列 abs(idx[i])。如果 idx[i] > 0，则顺序为升序，否则为降序。对于复数，升序和降序定义为 [M-5] abs()（元素长度）。

_sort(X, idx) 与 sort(X, idx) 执行相同的操作，只是 X 原地排序。

jumble(X) 返回行以随机顺序排列的 X。例如，要洗牌一副编号为 1 到 52 的卡片，可以编写 jumble(1:52)。有关设置随机数种子的信息，请参见 [M-5] runiform() 中的 rseed()。

_jumble(X) 与 jumble(X) 执行相同的操作，只是 X 原地随机排列。

order(X, idx) 返回排列向量——请参见 [M-1] 排列——该向量将按 idx 指定的列的升序（降序）排列 X。行排列向量是一个 1 × c 列向量，以某种顺序包含整数 1, 2, ..., c。向量 (1\2\3)、(1\3\2)、(2\1\3)、(2\3\1)、(3\1\2) 和 (3\2\1) 是示例。行排列向量用于指定矩阵 X 的行出现的顺序。如果 p 是行排列向量，X[p, .] 返回按 p 的顺序排列行的 X；p = (3\2\1) 将反转 X 的行。order(X, idx) 返回将对 X 进行排序的行排列向量，事实上，sort(X, idx) 实现为 X[order(X, idx), .]。

unordered(n) 返回一个 1 × n 排列向量，用于将行置于随机顺序。随机数由 runiform() 计算；有关设置随机数种子的信息，请参见 [M-5] runiform() 中的 seed()。jumble() 通过 unorder() 实现：jumble(X) 等效于 X[unorder(rows(X)), ]。

_collate(X, p) 等效于 X = X[p, .]；它更改 X 的行顺序。_collate() 由 _sort() 和 _jumble() 使用，相比于下标索引，其优势在于当结果要赋回自身时不需要额外内存。请考虑

```
X = X(p, .)
```

可能存在这样一个瞬间：X[p, .] 已经计算出来，但结果尚未赋回 X，此时存在 X 的两个副本。_collate(X, p) 避免了这种情况。_collate() 并非在所有情况下都替代下标索引；_collate() 要求 p 是排列向量。

### 注释

如果 X 是复数，则顺序定义为其元素的 [M-5] abs()。

另请参见 [M-5] invorder() 中的 invorder() 和 reorder()。设 p 为 order() 返回的排列向量：

```
p = order(X, ...)
```

那么 X[p, .] 是 X 的排序后的行。reorder() 可用于反转排序顺序：X[reorder(p), .] 是 X[p, .] 的逆序中的 X 的行。invorder() 提供逆变换：如果 Y = X[p, .]，则 Y = Y[invorder(p), ]。

### 维度一致性

sort(X, idx):

| 参数 | 维度 |
|------|------|
| X | r1 × c1 |
| idx | 1 × c2，c2 ≤ c1 |
| 结果 | r1 × c1 |

_sort(X, idx)、_jumble(X):

| 参数 | 维度 |
|------|------|
| X | r1 × c1 |
| idx | 1 × c2，c2 ≤ c1 |
| 结果 | 空；X 行顺序已修改 |

order(X, idx):

| 参数 | 维度 |
|------|------|
| X | r1 × c1 |
| idx | 1 × c2，c2 ≤ c1 |
| 结果 | r1 × 1 |

unorder(n):

| 参数 | 维度 |
|------|------|
| n | 1 × 1 |
| 结果 | n × 1 |

_collate(X, p):

| 参数 | 维度 |
|------|------|
| X | r × c |
| p | r × 1 |
| 结果 | 空；X 行顺序已修改 |

### 诊断

如果 abs(idx) 的任何元素小于 1 或大于 rows(X)，sort(X, idx) 会因错误而中止。

如果 abs(idx) 的任何元素小于 1 或大于 rows(X)，或者 X 是视图，_sort(X, idx) 会因错误而中止。

如果 X 是视图，_jumble(X) 会因错误而中止。

如果 abs(idx) 的任何元素小于 1 或大于 rows(X)，order(X, idx) 会因错误而中止。

如果 n < 1，unorder(n) 会因错误而中止。

如果 p 不是排列向量或 X 是视图，_collate(X, p) 会因错误而中止。

### 另请参见

+   [M-5] invorder() — 排列向量操作
+   [M-5] uniqrows() — 获取排序后的唯一值
+   [M-4] manipulation — 矩阵操作

## [M-5] soundex() — 将字符串转换为 soundex 代码

### 语法

```
string matrix soundex(string matrix s)
string matrix soundex_nara(string matrix s)
```

### 描述

soundex(s) 返回字符串 s 的 soundex 代码。soundex 代码由一个字母后跟三个数字组成：字母是名称的第一个字母，数字对其余辅音进行编码。发音相似的辅音由相同的数字编码。

soundex_nara(s) 返回字符串 s 的美国人口普查 soundex 代码。soundex 代码由一个字母后跟三个数字组成：字母是名称的第一个字母，数字对其余辅音进行编码。发音相似的辅音由相同的数字编码。

当 s 不是标量时，这些函数返回逐元素结果。

### 注释

```
soundex("Ashcraft") returns "A226".
soundex_nara("Ashcraft") returns "A261".
```

### 维度一致性

soundex(s)、soundex_nara(s):

| 参数 | 维度 |
|------|------|
| s | r × c |
| 结果 | r × c |

### 诊断

无。

### 另请参见

[M-4] string — 字符串操作函数

## [M-5] spline3() — 三次样条插值

### 语法

```
real matrix spline3(real vector x, real vector y)
real vector spline3eval(real matrix spline_info, real vector x)
```

### 描述

spline3(x, y) 返回三次自然样条 S(x) 的系数。x 的元素必须是严格单调递增的。

spline3eval(spline_info, x) 使用 spline3() 返回的信息在横坐标 x 处计算并返回样条。如果返回的结果超出样条范围，则其元素设为缺失值。假设 x 是单调递增的。

### 注释

spline3() 和 spline3eval() 是 Herriot 和 Reinsch (CUBNATSPLINE) (1973) 移植到 Mata 的版本。

对于区间 [x_i, x_{i+1}] 中的 xx：

S(xx) = {(d_i t + c_i) t + b_i} t + y_i

其中 t = xx - x_i。

spline3() 返回 (b, c, d, x, y)，或者，如果 x 和 y 是行向量，则返回 (b, c, d, x', y')。

### 维度一致性

spline3(x, y):

| 参数 | 维度 |
|------|------|
| x | n × 1 或 1 × n |
| y | n × 1 或 1 × n |
| 结果 | n × 5 |

spline3eval(spline_info, x):

| 参数 | 维度 |
|------|------|
| spline_info | n × 5 |
| x | m × 1 或 1 × m |
| 结果 | m × 1 或 1 × m |

### 诊断

spline3(x, y) 要求 x 按升序排列。

spline3eval(spline_info, x) 要求 x 按升序排列。





### 参考文献

Herriot, J. G., and C. H. Reinsch. 1973. Algorithm 472: Procedures for natural spline interpolation [E1]. Communications of the ACM 16: 763–768.

### 另请参见

- [M-4] mathematical — 重要数学函数

## [M-5] sqrt() — 平方根

### 语法

numeric matrix  sqrt(numeric matrix Z)

### 描述

sqrt(Z) 返回 Z 的逐元素平方根。

### 符合性

sqrt(Z):
    Z:      r × c
    result: r × c

### 诊断

当 Z 为实数且 Z < 0 时，sqrt(Z) 返回缺失值；即，sqrt(-4) = . 但 sqrt(-4+0i) = 2i。

## [M-5] st_addobs() — 向当前 Stata 数据集添加观测值

### 语法

```
void  st_addobs(real scalar n)
void  st_addobs(real scalar n, real scalar nofill)

real scalar  _st_addobs(real scalar n)
real scalar  _st_addobs(real scalar n, real scalar nofill)
```

### 描述

st_addobs(n) 向当前 Stata 数据集添加 n 个观测值。

st_addobs(n, nofill) 执行相同的操作，但如果 nofill != 0，则通过不使用适当的缺失值代码填充附加观测值来节省计算机时间。st_addobs(n, 0) 等效于 st_addobs(n)。不建议将 nofill != 0 与 st_addobs() 一起使用。如果您指定 nofill != 0，则有责任确保在将控制权返回给 Stata 之前，添加的观测值最终被填充或删除。

st_addobs(n) 和 _st_addobs(n, nofill) 执行与 st_addobs(n) 和 st_addobs(n, nofill) 相同的操作，但如果成功则返回 0，否则返回适当的 Stata 返回码（否则通常由内存不足引起）。如果 _st_addobs() 会返回非零值，则 st_addobs() 会因错误而中止。

### 注释

添加观测值不需要定义任何变量。如果您试图从无中创建数据集，可以先添加观测值再添加变量，也可以先添加变量再添加观测值。使用 st_addvar()（参见 [M-5] st_addvar()）来添加变量。

### 符合性

```
st_addobs(n, nofill):
        n:      1 x 1
        nofill: 1 x 1   (optional)
        result:  void

_st_addobs(n, nofill):
        n:      1 x 1
        nofill: 1 x 1   (optional)
        result:  1 x 1
```

### 诊断

如果 n < 0，st_addobs(n[, nofill]) 和 _st_addobs(n[, nofill]) 会因错误而中止。如果 n = 0，则它们不执行任何操作。

如果内存不足无法添加请求的观测值数量，st_addobs() 会因错误而中止。

如果 n < 0，_st_addobs() 会因错误而中止，但如果无法添加观测值，否则会返回适当的 Stata 返回码。如果添加成功，则返回 0。

st_addobs() 和 _st_addobs() 不会设置 st_update()（参见 [M-5] st_update()）：如果您希望设置它，则必须自行设置。

## [M-5] st_addvar() — 向当前 Stata 数据集添加变量

### 语法

```
real rowvector  st_addvar(type, name)
real rowvector  st_addvar(type, name, nofill)
real rowvector  _st_addvar(type, name)
real rowvector  _st_addvar(type, name, nofill)
```

其中：
type:  字符串标量或行向量，包含 "byte"、"int"、"long"、"float"、
    "double" 或 "str#"
    或包含 #（解释为 str#）的实数标量或行向量
name:  包含新变量名的字符串行向量
nofill: 包含 0 或非 0 的实数标量

### 描述

st_addvar(type, name) 将类型为 type 的新变量名添加到 Stata 数据集中。返回新变量的变量索引。如果任何变量已存在或因其他原因无法添加，st_addvar() 会因错误而中止（且不添加任何变量）。

st_addvar(type, name, nofill) 执行相同的操作：nofill != 0 指定变量的值不应填充为缺失值。st_addvar(type, name, 0) 与 st_addvar(type, name) 相同。通常不建议使用 nofill != 0。有关详情，请参见下方注释中的“使用 nofill”。

_st_addvar() 与 st_addvar() 执行相同的操作，但如果无法添加新变量，则不会因错误而中止，而是返回一个包含适当 Stata 返回码负值的 1 × 1 标量。

### 注释

- 注释按以下标题呈现：
- 创建一个新变量
- 创建多个新变量
- 创建字符串变量
- 创建一个新临时变量
- 创建多个临时变量
- 处理错误
- 使用 nofill

### 创建一个新变量

要将新变量 myvar 创建为 double 类型，请编写

```
idx = st_addvar("double", "myvar")
```

或

```
(void) st_addvar("double", "myvar")
```

如果您稍后需要变量的索引号，请使用第一种形式；否则使用第二种形式。

### 创建多个新变量

您可以添加多个变量。例如，

```
idx = st_addvar("double", ("myvar1","myvar2"))
```

添加两个新变量，均为 double 类型。

```
idx = st_addvar(("double","float"), ("myvar1","myvar2"))
```

也添加两个新变量，但这次 myvar1 为 double，myvar2 为 float。

### 创建字符串变量

创建字符串变量与其他类型无异：

```
idx = st_addvar(("str10","str5"), ("myvar1","myvar2"))
```

将 myvar1 创建为 str10，myvar2 创建为 str5。

但是，还有另一种指定类型的方法。

```
idx = st_addvar((10,5), ("myvar1","myvar2"))
```

同样将 myvar1 创建为 str10，myvar2 创建为 str5。

```
idx = st_addvar(10, ("myvar1","myvar2"))
```

将两个变量均创建为 str10。

### 创建一个新临时变量

函数 st_tempname()（参见 [M-5] st_tempname()）返回临时变量名。要将临时变量创建为 double 类型，请编写

```
idx = st_addvar("double", st_tempname())
```

或编写

```
(void) st_addvar("double", name=st_tempname())
```

如果您稍后需要变量的索引，请使用第一种形式；如果您稍后需要变量的名称，请使用第二种形式。您肯定需要其中之一。如果您两者都需要，请编写

```
idx = st_addvar("double", name=st_tempname())
```

### 创建多个临时变量

st_tempname() 可以返回一个临时变量名向量。

```
idx = st_addvar("double", st_tempname(5))
```

创建五个临时变量，每个均为 double 类型。

### 处理错误

st_addvar() 可能失败的三个常见原因是：变量名无效、该名称下已存在变量或内存不足无法添加另一个变量。如果添加变量时出现问题，st_addvar() 会因错误而中止。如果您希望避免跟踪日志，只让 Stata 发出错误，请使用 st_addvar() 并编写

```
if ((idx = st_addvar("double", "myvar"))<0) exit(error(idx))
```

如果您要添加多个变量，请查看 _st_addvar() 返回内容的第一个元素：

```
if ((idx = _st_addvar(types, names))[1]<0) exit(error(idx))
```

### 使用 nofill

st_addvar() 和 _st_addvar() 的三参数版本允许您避免填充新创建变量的值。如果接下来要做的事情是用其他值填充这些值，那么用缺失值填充它们确实是浪费时间。另一方面，在将控制权返回给 Stata 之前，必须填充新变量上的所有观测值，这包括因后续错误或用户按下中断键而返回 Stata 的情况。因此，通常不建议使用 nofill != 0。填充值实际上并不需要太长时间。

但是，如果您决心节省计算机时间，请参见 [M-5] breakkey()。要正确执行，您需要关闭中断键，创建变量，填充它，然后重新打开中断键处理。

但是，有一种情况可以使用 nofill != 0，并且不需要付出这样的努力：即创建临时变量时。临时变量无论如何都会消失，在消失之前是否填充并不重要。

实际上，临时变量消失的时间不是 Mata 结束时，而是调用 Mata 的 ado-file 结束时（如果存在 ado-file）。我们假设存在 ado-file，因为这正是您会创建临时变量的唯一情况。由于它们不会立即消失，因此如果变量未填充，可能会出现问题。但是，如果我们假设您的 Mata 程序编写正确并最终会填充该变量，那么出现问题的可能性就很小。如果用户按下中断键，或者程序中出现其他导致 Mata 中止的问题，则 ado-file 也会中止，变量也会消失。

还要补充一点，即使变量未填充，Stata 也不会崩溃，即使它重新获得控制权。危险在于用户会查看该变量，或者更糟的是，使用它并对所看到的内容感到困惑，这可能不仅涉及奇怪的值，还涉及 NaN 和更糟的情况。





## 兼容性

```
st_addvar(type, name, nofill):
      type:  1 x 1   or   1 x k
      name:  1 x k
      nofill: 1 x 1  (optional)
      result: 1 x k
```

```
_st_addvar(type, name, nofill):
      type:  1 x 1   or   1 x k
      name:  1 x k
      nofill: 1 x 1  (optional)
      result: 1 x k   or, if error, 1 x 1
```

## 诊断

- 1. `type` 不是有效的 Stata 变量类型，也不是能形成有效 `str#` 变量类型的数字；
- 2. `name` 不是有效的变量名；
- 3. 名为 `name` 的变量已存在；
- 4. 内存不足，无法添加另一个变量。

`_st_addvar(type, name, nofill)` 对于上述第 1 个原因会因错误而中止，但否则，它将返回相应的 Stata 返回码的负值。

两个函数在创建多个变量时，要么全部创建，要么全部不创建。无论创建一个变量还是多个变量，如果创建了变量，则会设置 `st_update()`（参见 [M-5] `st_update()`），除非所有变量都是临时变量；参见 [M-5] `st_tempname()`)。

## 参考文献

Gould, W. W. 2006. Mata Matters：创建新变量——听起来无聊，不是吗？*Stata 期刊* 6: 112–123.

## 另请参见

- [M-5] `st_store()` — 修改当前 Stata 数据集中存储的值
- [M-5] `st_tempname()` — 临时 Stata 名称
- [M-4] `stata` — Stata 接口函数

## [M-5] st_data() — 加载当前 Stata 数据集的副本

### 语法

```
real scalar _st_data(real scalar i, real scalar j)
real matrix st_data(real matrix i, rowvector j) (1,2)
real matrix st_data(real matrix i, rowvector j, scalar selectvar) (1,2,3)
string scalar _st_sdata(real scalar i, real scalar j)
string matrix st_sdata(real matrix i, rowvector j) (1,2)
string matrix st_sdata(real matrix i, rowvector j, scalar selectvar) (1,2,3)
```

### 其中

- 1. i 可以指定为 1 × 1 标量、包含缺失值的 1 × 1 标量、观测编号的列向量、指定观测范围的行向量，或同时指定两者的 k × 2 矩阵。
  - a. st_data(1, 2) 返回第二个变量的第一个观测值。
  - b. st_data(., 2) 返回第二个变量的所有观测值。
  - c. st_data((1\2\5), 2) 返回第二个变量的第 1、2 和 5 个观测值。
  - d. st_data((1,5), 2) 返回第二个变量的第 1 到第 5 个观测值。
  - e. st_data((1,5\7,9), 2) 返回第二个变量的第 1 到第 5 个观测值和第 7 到第 9 个观测值。

当指定范围时，范围中的任何元素 (i1, i2) 如果 i2 = i1 − 1，可以指定为贡献零个观测值。

- 2. j 可以指定为实数行向量，或字符串标量或字符串行向量。
  - a. st_data(., .) 返回 Stata 数据集中所有变量、所有观测值的值。
  - b. st_data(., 1) 返回第一个变量的值，所有观测值。
  - c. st_data(., (3,1,9)) 返回所有观测值的第三、第一和第九个变量的值。
  - d. st_data(., ("mpg", "weight")) 返回变量 mpg 和 weight 的值，所有观测值。
  - e. st_data(., ("mpg weight")) 与上述 d 相同。
  - f. st_data(., ("gnp", "1.gnp")) 返回 gnp 和 gnp 的滞后值，所有观测值。
  - g. st_data(., ("gnp1.gnp")) 与上述 f 相同。
  - h. st_data(., ("mpg i.rep78")) 返回 mpg 的值和与 i.rep78 关联的 5 个伪变量。之所以有 5 个伪变量，是因为我们假设 auto.dta 在内存中；实际数量是样本中变量所取值的函数。因变量只能与字符串标量一起指定；指定 ("mpg", "i.rep78") 将不起作用。

- 3. selectvar 可以指定为实数或字符串。对于 selectvar != 0 的观测值将被选中。如果 selectvar 是实数，则将其解释为变量编号。如果是字符串，selectvar 应包含 Stata 变量的名称。

将 selectvar 指定为 "" 或缺失值 (.) 与不指定 selectvar 的结果相同；不会排除任何观测值。

将 selectvar 指定为 0 表示要排除 j 指定的变量具有缺失值的观测值。

### 描述

_st_data(i, j) 返回第 j 个 Stata 变量的第 i 个观测值的数值。观测值编号为 1 到 st_nobs()。变量编号为 1 到 st_nvar()。

st_data(i, j) 与 _st_data(i, j) 类似，但不同之处在于

- 1. i 可以指定为向量或矩阵，以同时获取多个观测值，
- 2. j 可以使用名称或索引指定（索引速度更快），并且
- 3. j 可以指定以同时获取多个变量。

其净效果是 st_data() 可以返回标量（一个观测值中一个变量的值）、行向量（一个观测值中多个变量的值）、列向量（多个观测值中一个变量的值）或矩阵（多个观测值中多个变量的值）。

st_data(i, j, selectvar) 的工作方式与 st_data(i, j) 类似，只不过只返回 selectvar != 0 的观测值。

st_sdata() 和 _st_sdata() 是 _st_data() 和 st_data() 的字符串变体。_st_data() 和 st_data() 用于数值变量；与字符串变量一起使用时，它们返回缺失值 (.)。_st_sdata() 和 st_sdata() 用于字符串变量；与数值变量一起使用时，它们返回空字符串 ("")。

### 注释

- 注释按以下标题呈现：

  - _st_data() 和 st_data() 的描述
  - st_sdata() 和 _st_sdata() 的描述
  - 使用 st_data() 和 st_sdata() 的观测值下标详情

### _st_data() 和 _st_sdata() 的描述

_st_data() 在一个观测值中返回一个变量的值。您通过编号引用变量和观测值。Stata 数据集中的第一个变量是 1；第一个观测值是 1。

| 命令 | 描述 |
|---|---|
| . _st_data(1, 1) | 第 1 个观测值，第 1 个变量的值 |
| . _st_data(1, 2) | 第 1 个观测值，第 2 个变量的值 |
| . _st_data(2, 1) | 第 2 个观测值，第 1 个变量的值 |

_st_sdata() 的工作方式与 _st_data() 相同，_st_data() 用于数值变量，而 _st_sdata() 用于字符串变量。

_st_data() 和 _st_sdata() 是获取一个观测值中变量值的最快方式。

### st_data() 和 st_sdata() 的描述

st_data() 可以像 _st_data() 一样使用，并以这种方式使用时，它会产生相同的结果。但是，变量可以通过名称或编号引用：

| 命令 | 描述 |
|---|---|
| st_data(1, 1) | 第 1 个观测值，第 1 个变量的值 |
| st_data(1, 2) | 第 1 个观测值，第 2 个变量的值 |
| st_data(2, 1) | 第 2 个观测值，第 1 个变量的值 |
| st_data(1, "mpg") | 第 1 个观测值，变量 mpg 的值 |
| st_data(2, "mpg") | 第 2 个观测值，变量 mpg 的值 |

此外，您可以指定多个变量：

| 命令 | 描述 |
|---|---|
| st_data(2, (1,2,3)) | 第 2 个观测值，变量 1、2 和 3 的值 |
| st_data(2, "mpg","weight","displ") | 第 2 个观测值，变量 mpg、weight 和 displ 的值 |
| st_data(2, "mpg weight displ") | (与上述相同) |

以这种方式使用时，st_data() 返回一个行向量。

同样，您可以获取多个观测值：

| 命令 | 描述 |
|---|---|
| st_data((1\\2\\3), 10) | 变量 10 的观测值 1、2 和 3 的值 |
| st_data((1,5), 10) | 变量 10 的观测值 1 到 5 的值 |
| st_data((1,5)\\(7,9), 10) | 变量 10 的观测值 1 到 5 和 7 到 9 的值 |

_st_sdata() 的工作方式与 st_data() 相同。

### 使用 st_data() 和 st_sdata() 的观测值下标详情

- 1. i 可以指定为标量：返回指定的单个观测值。i 必须介于 1 和 st_nobs() 之间；参见 [M-5] st_nvar()。

- 2. i 可以指定为包含缺失值的标量：返回所有观测值。

- 3. i 可以指定为列向量：返回指定的观测值。i 的每个元素必须介于 1 和 st_nobs() 之间，也可以是缺失值。缺失值被解释为 st_nobs()。

- 4. i 可以指定为 1 × 2 行向量：返回指定范围的观测值：(c1, c2) 返回 c2 - c1 + 1 个观测值 c1 到 c2。
  c2 - c1 + 1 必须计算为大于或等于 0 的数。一般来说，c1 和 c2 必须介于 1 和 st_nobs() 之间，但如果 c2 - c1 + 1 = 0，则 c1 可以介于 1 和 st_nobs() + 1 之间，c2 可以介于 0 和 st_nobs() 之间。无论如何，c1 == . 或 c2 == . 被解释为 st_nobs()。

- 5. i 可以指定为 k × 2 矩阵：((1, 5) \\ (7, 7) \\ (20, 30)) 指定观测值 1 到 5、7 和 20 到 30。

### 兼容性

```
_st_data(i, j), _st_sdata(i, j):
        i:  1 x 1
        j:  1 x 1
    result:  1 x 1

st_data(i, j), st_sdata(i, j):
        i:  n x 1       or  n2 x 2
        j:  1 x k       or  1 x 1 containing k elements when expanded
    result:  n x k

st_data(i, j, selectvar), st_sdata(i, j, selectvar):
        i:  n x 1       or  n2 x 2
        j:  1 x k       or  1 x 1 containing k elements when expanded
    selectvar:  1 x 1
    result:  (n - e) x k,  where e is number of observations excluded by selectvar
```

### 诊断

_st_data(i, j) 如果 i 或 j 超出范围，则返回缺失值 (.)；它不会因错误而中止。

_st_sdata(i, j) 如果 i 或 j 超出范围，则返回 ""；它不会因错误而中止。

st_data(i, j) 和 st_sdata(i, j) 如果 i 或 j 的任何元素超出范围，则因错误而中止。j 可以指定为变量名称或变量索引。如果指定名称，允许使用缩写。如果您不希望这样，并且未指定因变量或时间序列算子变量，请使用 st_varindex()（参见 [M-5] st_varindex()）将变量名称转换为变量索引。





## 另请参见

- [M-5] st_view() — 创建当前 Stata 数据集的视图矩阵
- [M-5] st_store() — 修改当前 Stata 数据集中存储的值
- [M-4] stata — Stata 接口函数
- [D] putmata — 将 Stata 变量放入 Mata 反之亦然

## [M-5] st_dir() — 获取 Stata 对象列表

### 语法

```
string colvector st_dir(cat, subcat, pattern)
string colvector st_dir(cat, subcat, pattern, adorn)
```

- cat: 包含 "local", "global", "r()", "e()", "s()", 或 "char" 的字符串标量
- subcat: 包含 "macro", "numscalar", "strscalar", "matrix" 的字符串标量，或者，如果 cat=="char"，则为 "_dta" 或名称。
- pattern: 包含 [M-5] strmatch() 中定义的模式的字符串标量
- adorn: 包含 0 或非 0 的字符串标量

有效的 cat-subcat 组合及其含义如下

| cat | subcat | 含义 |
|---|---|---|
| "Local" | "macro" | Stata 的局部宏 |
| "global" | "macro" | Stata 的全局宏 |
| "global" | "numscalar" | Stata 的数值标量 |
| "global" | "strscalar" | Stata 的字符串标量 |
| "global" | "matrix" | Stata 的矩阵 |
| "r()" | "macro" | r() 中的宏 |
| "r()" | "numscalar" | r() 中的数值标量 |
| "r()" | "matrix" | r() 中的矩阵 |
| "e()" | "macro" | e() 中的宏 |
| "e()" | "numscalar" | e() 中的数值标量 |
| "e()" | "matrix" | e() 中的矩阵 |
| "s()" | "macro" | s() 中的宏 |
| "char" | "_dta" | _dta[] 中的特性 |
| "char" | "name" | variable name[] 中的特性 |

如果指定了无效的 cat-subcat 组合，st_dir() 将返回空列表。

### 描述

`st_dir(cat, subcat, pattern)` 和 `st_dir(cat, subcat, pattern, adorn)` 返回一个列向量，包含与 pattern 匹配的由 cat-subcat 描述的 Stata 对象的名称。

参数 `adorn` 是可选的；不指定它等同于指定 `adorn == 0`。默认情况下，返回简单名称。如果指定了 `adorn != 0`，则名称将以描述对象的标准 Stata 方式进行修饰。假设正在列出 `e()` 中的宏，其中一个元素是 `e(cmd)`。默认情况下，返回的向量将包含等于 `"cmd"` 的元素。使用 `adorn != 0` 时，该元素将是 `"e(cmd)"`。

对于许多对象，名称的修饰形式和未修饰形式相同。

### 符合性

```
st_dir(cat, subcat, pattern, adorn):
  cat:       1 x 1
  subcat:    1 x 1
  pattern:   1 x 1
  adorn:     1 x 1  (optional)
  result:    k x 1
```

### 诊断

如果 `cat` 或 `subcat` 无效，`st_dir(cat, subcat, pattern)` 和 `st_dir(cat, subcat, pattern, adorn)` 将因错误而中止。但是，如果组合无效，则返回 `J(0,1,"")`。除非 `cat=="char"`，否则 `subcat=="name"` 被视为无效。

如果 `st_dir()` 的任何参数是视图，则会因错误而中止。

## 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_dropvar() — 删除变量或观测值

### 语法

```
void st_dropvar(transmorphic rowvector vars)
void st_dropobsin(real matrix range)
void st_dropobsif(real colvector select)
void st_keepvar(transmorphic rowvector vars)
void st_keepobsin(real matrix range)
void st_keepobsif(real colvector select)
```

### 描述

st_dropvar(vars) 删除指定的变量。vars 是一个行向量，可能包含变量名或变量索引。st_dropvar() 删除所有变量和观测值。

st_dropobsin() 和 st_dropobsif() 与删除观测值有关。

st_dropobsin(range) 指定要删除的观测值：
st_dropobsin(5) 删除观测值 5。
st_dropobsin((5,9)) 删除观测值 5 到 9。
st_dropobsin((5\8\12)) 删除观测值 5、8 和 12。
st_dropobsin((5,7\8,11\13,13)) 删除观测值 5 到 7、8 到 11 和 13。
st_dropobsin(.) 删除所有观测值（但不删除变量）。
st_dropobsin(J(0,1,.)) 不删除任何观测值（或变量）。

st_dropobsif(select) 指定一个 st_nobs() × 1 向量。对于 select_i != 0 的观测值 i 将被删除。

st_keepvar()、st_keepobsin() 和 st_keepobsif() 执行相同的操作，只是指定要保留的变量和观测值。

### 注释

要删除所有变量和观测值，请编写以下任一代码：

```
st_dropvar(.)
st_keepvar(J(1,0,.))
st_keepvar(J(1,0,""))
```

它们都执行相同的操作。删除所有变量会清除数据集。但是，删除所有观测值会保留变量。

### 符合性

```
st_dropvar(vars), st_keepvar(vars):
vars: 1 x k
result: void

st_dropobsin(range), st_keepobsin(range):
range: k x 1 or k x 2
result: void

st_dropobsif(select), st_keepobsif(select):
select: st_nobs() x 1
result: void
```

### 诊断

如果 vars 的任何元素缺失，st_dropvar(vars) 和 st_keepvar(vars) 将因错误而中止，除非 vars 是 1 x 1，在这种情况下它们会删除或保留所有变量。

如果 vars 的任何元素不是有效的变量索引或名称，或者 vars 是视图，st_dropvar(vars) 和 st_keepvar(vars) 将因错误而中止。如果 vars 指定为名称，则不允许使用缩写。

st_dropvar() 和 st_keepvar() 会设置 st_updata()（参见 [M-5] st_updata()），除非删除的所有变量都是临时变量；参见 [M-5] st_tempname()。

如果 range 的任何元素缺失，st_dropobsin(range) 和 st_keepobsin(range) 将因错误而中止，除非 range 是 1 x 1，在这种情况下它们会删除或保留所有观测值。

如果 range 的任何元素不是有效的观测编号（不在 1 到 st_nobs() 之间，包含端点）（参见 [M-5] st_nobs()），或者 range 是视图，st_dropobsin(range) 和 st_keepobsin(range) 将因错误而中止。

如果 select 是视图，st_dropobsif(select) 和 st_keepobsif(select) 将因错误而中止。

如果从数据中删除了任何观测值，st_dropobsin()、st_dropobsif()、st_keepobsin() 和 st_keepobsif() 会设置 st_updata()。

请注意，在删除任何变量或观测值后，先前构建的任何视图（参见 [M-5] st_view()）可能都无效，因为视图在内部是按变量编号和观测编号存储的。随后使用无效视图可能会导致意外结果或因错误而中止。

## 另请参见

[M-4] stata — Stata 接口函数

## [M-5] st_global() — 从全局宏获取字符串并将字符串放入全局宏

### 语法

```
string scalar  st_global(string scalar name)
void           st_global(string scalar name, string scalar contents)
void           st_global(string scalar name, string scalar contents, string scalar hcat)

string scalar  st_global_hcat(string scalar name)
```

其中

- 1. name 应包含
  - a. 全局宏，例如 "myname"
  - b. r() 宏，例如 "r(names)"
  - c. e() 宏，例如 "e(cmd)"
  - d. s() 宏，例如 "s(vars)"
  - e. c() 宏，例如 "c(current_date)"
  - f. 数据集特性，例如 "_dta[date]"
  - g. 变量特性，例如 "_mpg[note]"
- 2. st_global(name) 返回指定 Stata 全局宏的内容。如果全局宏不存在，则返回 ""。
- 3. st_global(name, contents) 设置或重置指定 Stata 全局宏的内容。
- 4. st_global(name, "") 删除指定的 Stata 全局宏。即使 name 不是宏，它也会执行此操作。st_global("r(N)", "") 会删除 r(N)，无论它是宏、标量还是矩阵。
- 5. st_global(name, contents, hcat) 设置或重置指定 Stata 全局宏的内容，并且当 name 是 e() 或 r() 值时，它会设置或重置隐藏或历史状态。允许的 hcat 值为 "visible"、"hidden"、"historical"，以及字符串标量发行版本号，例如 "10.1"、"10.1.0"，或任何匹配 "#[#][.[#][.[#]]]" 的字符串发行版本号。有关隐藏和历史 r() 和 e() 值的描述，请参见 [P] return。

当 st_global(name, contents) 用于设置 e() 或 r() 值时，其 hcat 设置为 "visible"。

- 6. st_global_hcat(name) 返回与 e() 或 r() 值关联的 hcat。

### 描述

st_global(name) 返回指定 Stata 全局宏的内容。

st_global(name, contents) 设置或重置指定 Stata 全局宏的内容。如果 Stata 全局宏之前不存在，则会创建一个新的全局宏。如果全局宏已存在，则新内容将替换旧内容。

st_global(name, contents, hcat) 和 st_global_hcat(name) 用于设置和查询与 e() 或 r() 值对应的 hcat。它们也很少使用。有关更多信息，请参见 [R] 保存结果 和 [P] return。

### 注释

Mata 提供了一组用于获取和设置全局宏、局部宏、保存结果等内容的函数。有时，知道应该使用哪个函数可能会令人困惑。下一页的表格将提供帮助。





## Stata 组件/动作函数调用

### 局部宏

获取内容
`contents = st_local("name")`

创建/设置/替换
`st_local("name", contents)`

删除
`st_local("name", "")`

### 全局宏

获取内容
`contents = st_global("name")`

创建/设置/替换
`st_global("name", contents)`

删除
`st_global("name", "")`

### 全局数值标量

获取内容
`value = st_numscalar("name")`

创建/设置/替换
`st_numscalar("name", value)`

删除
`st_numscalar("name", J(0,0,.))`

### 全局字符串标量

获取内容
`contents = st_strscalar("name")`

创建/设置/替换
`st_strscalar("name", contents)`

删除
`st_strscalar("name", J(0,0,""))`

### 全局矩阵

获取内容
`matrix = st_matrix("name")`
`rowlabel = st_matrixrowstripe("name")`
`collabel = st_matrixcolstripe("name")`

创建/设置/替换
`st_matrix("name", matrix)`
`st_matrixrowstripe("name", rowlabel)`
`st_matrixcolstripe("name", collabel)`

替换
`st_replacematrix("name", matrix)`

删除
`st_matrix("name", J(0,0,.))`

### 特征

获取内容
`contents = st_global("name [name]")`

创建/设置/替换
`st_global("name [name]", contents)`

删除
`st_global("name [name]", "")`

| Stata 组件/动作 | 函数调用 |
|---|---|
| r() 结果 | |
| 宏 | |
| 获取内容 | contents = st_global("r(name)") |
| 创建/设置/替换 | st_global("r(name)", contents) |
| 数值标量 | |
| 获取内容 | value = st_numscalar("r(name)") |
| 创建/设置/替换 | st_numscalar("r(name)", value) |
| 矩阵 | |
| 获取内容 | matrix = st_matrix("r(name)")<br>rowlabel = st_matrixrowstripe("r(name)")<br>collabel = st_matrixcolstripe("r(name)") |
| 创建/设置/替换 | st_matrix("r(name)", matrix)<br>st_matrixrowstripe("r(name)", rowlabel)<br>st_matrixcolstripe("r(name)", collabel)<br>st_replacematrix("r(name)", matrix) |
| 替换 | |
| 所有情况 | |
| 删除 | st_global("r(name)", "")<br>st_rclear() |
| 删除所有 r() | |
| e() 结果 | 与 r() 结果相同，但代码使用 e(name) 和 st_eclear() |
| s() 结果 | |
| 宏 | |
| 获取内容 | contents = st_global("s(name)") |
| 创建/设置/替换 | st_global("s(name)", contents) |
| 删除 | st_global("s(name)", "") |
| 删除所有 s() | st_sclear() |
| c() 结果 | |
| 宏 | |
| 获取内容 | contents = st_global("c(name)") |
| 数值标量 | |
| 获取内容 | value = st_numscalar("c(name)") |

### 符合性

```
st_global(name):
    name:         1 × 1
    result:       1 × 1

st_global(name, contents):
    name:         1 × 1
    contents:     1 × 1
    result:       void

st_global(name, contents, hcat):
    name:         1 × 1
    contents:     1 × 1
    hcat:         1 × 1
    result:       void

st_global hcat(name):
    name:         1 × 1
    result:       1 × 1
```

### 诊断

如果 name 中包含的名称未定义，st_global(name) 返回 ""。如果名称格式错误，st_global(name) 会中止并报错，例如 st_global("invalid name")。

如果 name 中包含的名称格式错误，st_global(name, contents) 会中止并报错。Mata 中字符串的最大长度显著长于 Stata。如果有必要，st_global() 会在适当的最大长度处截断存储内容。

当 name 不是 e() 或 r() 值时，st_global hcat(name) 返回 "visible"；当 name 是不存在的 e() 或 r() 值时，返回 ""。

### 参考文献

Gould. W. W. 2008. Mata Matters: Macros. Stata Journal 8: 401–412.

### 另请参见

- [M-5] st_rclear() — 清除 r(), e(), 或 s()
- [M-4] stata — Stata 接口函数

## [M-5] st_isfmt() — 是否为有效的 %fmt

### 语法

```
real scalar st_isfmt(string scalar s)
real scalar st_isnumfmt(string scalar s)
real scalar st_istrfmt(string scalar s)
```

### 描述

如果 s 包含有效的 Stata %fmt，st_isfmt() 返回 1，否则返回 0。
如果 s 包含有效的 Stata 数值 %fmt，st_isnumfmt() 返回 1，否则返回 0。
如果 s 包含有效的 Stata 字符串 %fmt，st_istrfmt() 返回 1，否则返回 0。

### 符合性

st_isfmt(s), st_isnumfmt(s), st_istrfmt(s):

s: 1 × 1
result: 1 × 1

### 诊断

如果 s 是视图，st_isfmt()、st_isnumfmt() 和 st_istrfmt() 会中止并报错。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_isname() — 是否为有效的 Stata 名称

### 语法

```
real scalar st_isname(string scalar s)
real scalar st_ismname(string scalar s)
```

### 描述

如果 s 包含有效的 Stata 名称，st_isname(s) 返回 1，否则返回 0。
如果 s 包含有效的 Stata 局部宏名称，st_ismname(s) 返回 1，否则返回 0。

### 符合性

```
st_isname(s), st_ismname(s):
s: 1 × 1
result: 1 × 1
```

### 诊断

如果 s 是视图，st_isname(s) 会中止并报错（但 st_ismname() 不会）。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_local() — 从 Stata 宏中获取字符串并将字符串写入 Stata 宏

### 语法

```
string scalar st_local(string scalar name)

void st_local(string scalar name, string scalar contents)
```

注意：st_local(name, "") 会删除宏。

### 描述

st_local(name) 返回指定局部宏的内容。

st_local(name, contents) 设置或重置指定局部宏的内容。如果宏之前不存在，则会创建新宏。如果之前存在，则新内容替换旧内容。

### 注释

另请参见 [M-5] st_global() 和 [M-5] st_rclear()。

### 符合性

| | |
|---|---|
| st_local(name): | |
| name: | 1 × 1 |
| result: | 1 × 1 |
| st_local(name, contents): | |
| name: | 1 × 1 |
| contents: | 1 × 1 |
| result: | void |

### 诊断

如果 name 中包含的名称未定义，st_local(name) 返回 ""。如果名称格式错误，st_local(name) 会中止并报错。

如果 name 中包含的名称格式错误，st_local(name, contents) 会中止并报错。

### 参考文献

Gould, W. W. 2008. Mata Matters: Macros. Stata Journal 8: 401–412.

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_macroexpand() — 在字符串中展开 Stata 宏

### 语法

```
string scalar  st_macroexpand(string scalar s)
real scalar   _st_macroexpand(S, string scalar s)
```

注意：`S` 的类型无关紧要；它会被替换并成为字符串标量。

### 描述

`st_macroexpand(s)` 返回展开所有带引号或美元符号前缀宏后的 `s`。

`_st_macroexpand(S, s)` 将展开所有带引号或美元符号前缀宏后的 `s` 内容放入 `S`，并返回一个 Stata 返回码（如果一切正常则返回 0）。

### 注释

编写包含带引号或前缀宏的字符串字面量时要小心，因为宏在编译时也会展开。例如，请考虑

`s = st_macroexpand("regress 'varlist'")`

'varlist' 会在编译时被替换为其值。你可能想要的是

`s = st_macroexpand("regress " + "'" + "varlist" + "'")`

### 符合性

st_macroexpand(s):

  s:      1 × 1
  result:  1 × 1

_st_macroexpand(S, s):

  输入:
    s:      1 × 1
  输出:
    S:      1 × 1
    result:  1 × 1

### 诊断

如果 `s` 过长（极不可能）或宏展开失败（也不太可能），`st_macroexpand(s)` 会中止并报错。

如果 `s` 过长，`_st_macroexpand(S, s)` 会中止并报错。

### 另请参见

- [M-4] `stata` — Stata 接口函数

## [M-5] st_matrix() — 获取和设置 Stata 矩阵

### 语法

```
real matrix    st_matrix(string scalar name)
string matrix  st_matrixrowstripe(string scalar name)
string matrix  st_matrixcolstripe(string scalar name)

void           st_matrix(string scalar name, real matrix X)
void           st_matrix(string scalar name, real matrix X, string scalar hcat)
void           st_matrixrowstripe(string scalar name, string matrix s)
void           st_matrixcolstripe(string scalar name, string matrix s)

void           st_replacematrix(string scalar name, real matrix X)

string scalar  st_matrix_hcat(name)
```

### 其中

- 1. 所有函数都允许 _name_ 为
  - a. 全局矩阵名称，例如 "my matrix"，
  - b. r() 矩阵，例如 "r(Z)"，或
  - c. e() 矩阵，例如 "e(V)"。

- 2. st_matrix(name) 返回指定 Stata 矩阵的内容。如果矩阵不存在，则返回 J(0,0,.)。

- 3. st_matrix(name, X) 设置或重置指定 Stata 矩阵的内容。行和列标签将设置为默认值 r1, r2, ... 和 c1, c2, ...。

- 4. st_replacematrix(name, X) 是替换现有 Stata 矩阵的另一种方法。X 的行数和列数必须与要替换的 Stata 矩阵匹配，作为回报，行和列标签不会被替换。

- 5. 如果 value==J(0,0,.)（即 value 为 0 × 0），st_matrix(name, X) 会删除指定的 Stata 矩阵。

- 6. st_matrix() 和 st_replacematrix() 均不能用于设置、替换或删除特殊的 Stata e() 矩阵 e(b)、e(V) 或 e(Cns)。只有 Stata 命令 ereturn post 和 ereturn repost 可用于设置这些特殊矩阵；另请参见 [P] ereturn。另请参见 [M-5] stata() 以了解如何从 Mata 执行 Stata 命令。

- 7. st_matrix(name, X, hcat) 设置或重置指定的 Stata 矩阵，并在设置 Stata e() 或 r() 矩阵时设置隐藏或历史状态。允许的 hcat 值为 "visible",


"hidden", "historical", 和字符串标量发行版本号，例如 "10"、"10.1"，或任何匹配 "#[#].[#][#]" 的字符串发行版本号。有关 hidden 和 historical 保存结果的说明，请参见 [P] return。

- st_matrix.hcat(name) 返回与 Stata e() 或 r() 矩阵关联的 hcat。
- st_matrixrowstripe() 和 st_matrixcolstripe() 允许查询和重置现有或先前创建的 Stata 矩阵的行和列条带。

## Description

st_matrix(name) 返回 Stata 矩阵 name 的内容，如果矩阵不存在，则返回 J(0,0,.)。

st_matrixrowstripe(name) 返回与矩阵 name 关联的行条带，如果矩阵不存在，则返回 J(0,2,"")。

st_matrixcolstripe(name) 返回与矩阵 name 关联的列条带，如果矩阵不存在，则返回 J(0,2,"")。

st_matrix(name, X) 将 Stata 矩阵 name 的内容设置或重置为 X。如果矩阵之前不存在，则创建一个新矩阵。如果矩阵已存在，则新内容替换旧内容。无论哪种情况，行和列条带也将重置为包含 "r1"、"r2"、... 和 "c1"、"c2"、...。

st_matrix(name, X) 当 X 为 0 x 0 时删除 Stata 矩阵 name：st_matrix(name, J(0,0,.)) 删除 Stata 矩阵 name，如果 name 不存在则不执行任何操作。

st_matrixrowstripe(name, s) 和 st_matrixcolstripe(name, s) 将内容更改为与已存在的 Stata 矩阵 name 关联的行和列条带。在任一情况下，s 必须是 n x 2，其中 n = 基础矩阵的行数（列数）。

st_matrixrowstripe(name, s) 和 st_matrixcolstripe(name, s) 当 s 为 0 x 2（即 J(0,2,"")）时，将行和列条带重置为 "r1"、"r2"、... 和 "c1"、"c2"、...。

st_replacematrix(name, X) 将 Stata 矩阵 name 的内容重置为 X。现有的 Stata 矩阵必须具有与 X 相同的行数和列数。行条带和列条带保持不变。

st_matrix(name, X, hcat) 和 st_matrix.hcat(name) 用于设置和查询与 Stata e() 或 r() 矩阵对应的 hcat。它们也很少使用。有关更多信息，请参见 [R] saved results 和 [P] return。

## Remarks

Remarks 以下标题呈现：

- 处理 Stata 的行和列条带
- Stata 的 matsize 无关紧要

另请参见 [M-5] st_global() 和 [M-5] st_rclear()。

## Processing Stata's row and column stripes

行条带和列条带以相同的方式呈现：s 的每一行表示与基础矩阵的行或列关联的 eq:op. 名称。第一列记录 eq.，第二列记录 op. 名称。例如，给定以下 Stata 矩阵

```
             eq2:       eq2:
             L.         L.
             turn       turn
    mpg      1          2          3          4
    L.mpg    5          6          7          8
    eq2:L.mpg 9         10         11         12
    eq2:L.L.mpg 13      14         15         16
```

st_matrixrowstripe(name) 返回 4 x 2 字符串矩阵

```
"       "mpg"
"       "L.mpg"
"eq2"   "mpg"
"eq2"   "L.mpg"
```

和 st_matrixcolstripe(name) 返回

```
"       "turn"
"       "L.turn"
"eq2"   "turn"
"eq2"   "L.turn"
```

## Stata's matsize is irrelevant

Stata 中的矩阵受 matsize（参见 [R] matsize）限制，该数值在 10 到 11,000 之间。Mata 矩阵没有此类限制。

在获取矩阵时，matsize 限制不起作用。

在放置矩阵时，matsize 限制被忽略；这意味着，要在 Stata 中使用该矩阵，用户可能需要重置 matsize，或者，如果矩阵太大，用户可能根本无法使用该矩阵。

## Conformability

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | m x n (0 x 0 if not found) |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | m x 2 (0 x 2 if not found) |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | n x 2 (0 x 2 if not found) |

## Diagnostics

st_matrix(name)、st_matrixrowstripe(name) 和 st_matrixcolstripe(name) 如果 name 格式不正确，则会中止并报错。另外。

- st_matrix(name) 如果 Stata 矩阵 name 不存在，则返回 J(0,0,.)。
- st_matrixrowstripe(name) 和 st_matrixcolstripe(name) 如果 Stata 矩阵 name 不存在，则返回 J(0,2,"")。矩阵 name 可能存在但没有行和列条带的可能性不存在。

st_matrix(name, X)、st_matrixrowstripe(name, s) 和 st_matrixcolstripe(name, s) 如果 name 格式不正确，则会中止并报错。另外。

- st_matrixrowstripe(name, s) 如果 rows(s) 不等于 Stata 矩阵 name 的行数且 rows(s) != 0，或 cols(s) != 2，则会中止并报错。
- st_matrixcolstripe(name, s) 如果 cols(s) 不等于 Stata 矩阵 name 的列数且 cols(s) != 0，或 cols(s) != 2，则会中止并报错。

st_replacematrix(name, X) 如果 Stata 矩阵 name 的行数和列数与 X 不相同，则会中止并报错。st_replacematrix() 如果 Stata 矩阵 name 不存在且 X != J(0,0,.)，也会中止并报错。如果矩阵不存在且 X = J(0,0,.)，st_replacematrix() 不执行任何操作。st_replacematrix() 如果 name 格式不正确，则会中止并报错。

st_matrix(name, X, hcat) 如果 hcat 不是允许的值，则会中止并报错。
st_matrix.hcat(name) 当 name 不是 Stata e() 或 r() 矩阵时返回 "visible"，当 name 是不存在的 e() 或 r() 值时返回 ""。

## Also see

- [M-5] st_rclass() — 清除 r(), e(), 或 s()
- [M-4] stata — Stata 接口函数

## [M-5] st.numscalar() — 从 Stata 标量获取值并向其中放入值

## Syntax

```
real  st_numscalar(string scalar name)
void  st_numscalar(string scalar name, real value)
void  st_numscalar(string scalar name, real value, string scalar hcat)
string  st_numscalar_hcat(string scalar name)
string  st_strscalar(string scalar name)
void  st_strscalar(string scalar name, string value)
```

where

- 所有函数允许 name 为
  - 全局标量，例如 "myname"，
  - r() 标量，例如 "r(mean)"，
  - e() 标量，例如 "e(N)"，或
  - c() 标量，例如 "c(namen)"。
- st_numscalar(name) 和 st_strscalar(name) 返回指定 Stata 标量的值。如果指定的 Stata 标量存在，则返回 1 × 1 结果，否则返回 0 × 0 结果。
- st_numscalar(name, value) 和 st_strscalar(name, value) 设置或重置指定 Stata 标量的内容。
- st_numscalar(name, value) 和 st_strscalar(name, value) 如果 value == J(0,0,.)（即 value 为 0 × 0），则删除指定的 Stata 标量。
- st_numscalar(name, value, hcat) 设置或重置指定的 Stata 标量，并在 name 为 e() 或 r() 值时设置或重置 hidden 或 historical 状态。允许的 hcat 值为 "visible"、"hidden"、"historical"，以及字符串标量发行版本号，例如 "10.1"。字符串标量发行版本号，例如 "#[#].[#]...[#]"，如 "10"、"10.1"，或任何匹配 "#[#].[#]...[#]" 的字符串发行版本号。有关 hidden 和 historical 保存结果的说明，请参见 [P] return。

当 st_numscalar(name, value) 用于设置 e() 或 r() 值时，其 hcat 设置为 "visible"。

st_strscalar() 没有三参数形式，因为不存在 r() 或 e() 字符串标量值。

## Description

st_numscalar(name) 返回指定 Stata 数值标量的值，如果标量不存在，则返回 J(0,0,.)。

st_numscalar(name, value) 设置或重置指定数值标量的值，假设 value != J(0,0,.)。st_numscalar(name, value) 如果 value == J(0,0,.)，则删除指定的标量。st_numscalar("x", J(0,0,.)) 擦除标量 x，如果标量 x 不存在，则不执行任何操作。

st_strscalar(name) 返回指定 Stata 字符串标量的值，如果标量不存在，则返回 J(0,0,"")。

st_strscalar(name, value) 设置或重置指定标量的值，假设 value != J(0,0,"")。st_strscalar(name, value) 如果 value == J(0,0,"")，则删除指定的标量。st_strscalar("x", J(0,0,"")) 擦除标量 x，如果标量 x 不存在，则不执行任何操作。

关于删除标量，无论你编写 st_numscalar(name, J(0,0,.)) 还是 st_strscalar(name, J(0,0,"")) 都无关紧要；两者产生相同的结果。

st_numscalar(name, value, hcat) 和 st_numscalar_hcat(name) 用于设置和查询与 e() 或 r() 值对应的 hcat。它们也很少使用。有关更多信息，请参见 [R] saved results 和 [P] return。

## Remarks

另请参见 [M-5] st_global() 和 [M-5] st_clear()。

## Conformability

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | 1 x 1 or 0 x 0 |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| value | 1 x 1 or 0 x 0 |
| result | void |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| value | 1 x 1 |
| hcat | 1 x 1 |
| result | void |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | 1 x 1 |

## Diagnostics

如果 name 格式不正确，所有函数都会中止并报错。




st_numscalar(name) 和 st_strscalar(name) 如果 Stata 标量 name 不存在，则返回 J(0,0,.) 或 J(0,0,"")。不过，如果 name 格式不正确，它们会中止并报错。

st_numscalar(name, value, heat) 如果 heat 不是允许的值，则中止并报错。

st_numscalar_heat(name) 当 name 不是 e() 或 r() 值时返回 "visible"，当 name 是不存在的 e() 或 r() 值时返回 ""。

### 另请参见

- [M-5] st_rclear() --- 清除 r(), e(), 或 s()
- [M-4] stata --- Stata 接口函数

## [M-5] st_nvar() — 变量和观测值的数量

### 语法

real scalar st_nvar()

real scalar st_nobs()

### 描述

st_nvar() 返回当前在 Stata 中加载的数据集中定义的变量数量。

st_nobs() 返回当前在 Stata 中加载的数据集中定义的观测值数量。

### 符合性

st_nvar(), st_nobs():
结果：1 x 1

### 诊断

无。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_rclear() — 清除 r(), e(), 或 s()

### 语法

```
void st_rclear()
void st_eclear()
void st_sclear()
```

### 描述

st_rclear() 清除 Stata 的 r() 保存结果。
st_eclear() 清除 Stata 的 e() 保存结果。
st_sclear() 清除 Stata 的 s() 保存结果。

### 注释

在 r(), e(), 或 s() 中返回结果是将 Mata 中计算的结果传回 Stata 的一种方式；参见 [M-1] ado。有关 e(), r(), 和 s() 的描述，参见 [R] 保存结果。

使用 st_rclear()、st_eclear() 或 st_sclear() 清除结果，然后使用 st_global() 定义宏，st_numscalar() 定义标量，并使用 st_matrix() 在 r(), e(), 或 s() 中定义 Stata 矩阵。例如，

```
st_rclear()
st_global("r(name)", "tab")    参见 [M-5] st_global()
st_numscalar("r(N)", n1+n2)     参见 [M-5] st_numscalar()
st_matrix("r(table)", X+Y)     参见 [M-5] st_matrix()
```

保存前不需要清除，但除非你打算添加到先前保存的结果中，否则这被视为良好风格。

如果保存的结果已存在，可以使用 st_global()、st_numscalar() 和 st_matrix() 重新定义它，甚至可以将其重新定义为不同的类型。例如，继续我们的示例，同一代码中稍后可能出现

```
if (...) {
    st_matrix("r(name)", X)
}
```

保存结果 r(name) 之前定义为包含 "tab" 的宏，即便如此，现在也可以重新定义为矩阵。

如果要消除特定的保存结果，请使用 st_global() 将其内容更改为 ""：

```
st_global("r(name)", "")
```

无论保存结果的类型如何，都要这样做。这里我们使用 st_global() 清除保存结果 r(name)，它可能是宏，也可能是矩阵。

### 符合性

st_rclear()、st_eclear() 和 st_sclear() 不接受参数，并返回 void。

### 诊断

st_rclear()、st_eclear() 和 st_sclear() 不会失败。

### 另请参见

- [M-5] st_global() — 从全局宏获取字符串并将字符串放入全局宏
- [M-5] st_numscalar() — 从 Stata 标量获取值并将值放入 Stata 标量
- [M-5] st_matrix() — 获取和放置 Stata 矩阵
- [M-4] stata — Stata 接口函数

## [M-5] st_store() — 修改当前 Stata 数据集中存储的值

### 语法

```
void _st_store(real scalar i, real scalar j, real scalar x)
void _st_store(real matrix i, rowvector j, real matrix X) (1,2)
void _st_store(real matrix i, rowvector j, scalar selectvar, real matrix X) (1,2,3)
void _st_store(real scalar i, real scalar j, string scalar s)
void _st_store(real matrix i, rowvector j, string matrix X) (1,2)
void _st_store(real matrix i, rowvector j, scalar selectvar, string matrix X) (1,2,3)
```

其中

- 1. i 的指定方式与 st_data() 相同。
- 2. j 的指定方式与 st_data() 相同，但不能指定时间序列算子。
- 3. selectvar 的指定方式与 st_data() 相同。
- 参见 [M-5] st_data()。

### 描述

这些函数与 _st_data()、st_data() 和 st_sdata() 对应。这些命令不是返回 Stata 数据集的内容，而是将这些内容更改为最后一个参数给定的值。

### 注释

参见 [M-5] st_data()。

### 符合性

```
_st_store(i, j, x), _st_store(i, j, ...):
 i: 1 x 1
 j: 1 x 1
 x: 1 x 1
 result: void

st_store(i, j, X), st_store(i, j, X):
 i: n x 1 or n2 x 2
 j: 1 x k
 X: n x k
 result: void
```

```
st_store(i, j, selectvar, X), st_store(i, j, selectvar, X):
 i: n x 1 or n2 x 2
 j: 1 x k
 selectvar: 1 x 1
 X: (0 - e) x k, 其中 e 是 selectvar 排除的观测值数量
 result: void
```

### 诊断

如果 i 或 j 超出范围，st_store(i, j, X) 和 st_store(i, j, s) 不执行任何操作；它们不会中止并报错。

如果 i 或 j 的任何元素超出范围，st_store(i, j, X) 和 st_store(i, j, s) 会中止并报错。j 可以指定为变量名向量或变量索引向量。如果指定名称，允许使用缩写。如果你不希望这样，请使用 st_varindex()（参见 [M-5] st_varindex()）将变量名转换为变量索引。

如果 X 与 st_data()（st_sdata()）将返回的矩阵不 p-符合，st_store() 和 st_store() 会中止并报错。

### 另请参见

- [M-5] st_data() — 加载当前 Stata 数据集的副本
- [M-5] st_addvar() — 向当前 Stata 数据集添加变量
- [M-4] stata — Stata 接口函数
- [D] putmata — 将 Stata 变量放入 Mata 反之亦然

## [M-5] st_subview() — 从视图创建视图

### 语法

```
void st_subview(X, transmorphic matrix V, real matrix i, real matrix j)
```

### 其中

- 1. X 的类型无关紧要；它将被替换。
- 2. V 通常是视图，但这不是必需的。不过，V 必须是实数或字符串。

### 描述

st_subview(X, V, i, j) 从现有视图矩阵 V 创建新视图矩阵 X。V 应该是之前调用 st_view()（参见 [M-5] st_view()）或 st_subview() 创建的。

虽然 st_subview() 旨在用于视图矩阵，但当 V 是常规矩阵时，也可以使用它。因此，可以编写代码，使其无论矩阵是否为视图都能工作。

i 可以指定为 1 × 1 标量、包含缺失值的 1 × 1 标量、行号列向量、指定行号范围的行向量，或指定两者的 k × 2 矩阵：

- a. st_subview(X, V, 1,2) 使 X 等于 V 的第二列的第一行。
- b. st_subview(X, V, ., 2) 使 X 等于 V 的第二列的所有行。
- c. st_subview(X, V, (1\2\5), 2) 使 X 等于 V 的第二列的第 1、2 和 5 行。
- d. st_subview(X, V, (1,5), 2) 使 X 等于 V 的第二列的第 1 至 5 行。
- e. st_subview(X, V, (1,5\7,9), 2) 使 X 等于 V 的第二列的第 1 至 5 行和第 7 至 9 行。
- f. 当指定范围时，如果 i2 = i1 - 1，范围 (i1,i2) 的任何元素可以设置为贡献零个观测值。例如，(1,0) 不是错误，(1,0\5,7) 也不是错误。

j 的指定方式与 i 相同，只是转置，以指定选定的列：

- a. st_subview(X, V, 2, .) 使 X 等于 V 的第二行的所有列。
- b. st_subview(X, V, 2, (1,2,5)) 使 X 等于 V 的第二行的第 1、2 和 5 列。
- c. st_subview(X, V, 2, (1\5)) 使 X 等于 V 的第二行的第 1 至 5 列。
- d. st_subview(X, V, 2, ((1\5),(7\9))) 使 X 等于 V 的第二行的第 1 至 5 列和第 7 至 9 列。
- e. 当指定范围时，如果 j2 = j1 - 1，范围 (j1 \ j2) 的任何元素可以设置为贡献零个列。例如，(1 \ 0) 不是错误，((1 \ 0), (5 \ 7)) 也不是错误。

显然，i 和 j 的表示法可以同时指定：

- a. st_subview(X, V, ., .) 使 X 成为 V 的副本。
- b. st_subview(X, V, ., (1\5)) 使 X 等于 V 所有行的第 1 至 5 列。
- c. st_subview(X, V, (10,25), (1\5)) 使 X 等于 V 第 10 至 25 行的第 1 至 5 列。

此外，st_subview() 可用于从 V 创建带有重复变量或观测值的视图。

### 注释

假设你需要对可能是视图的矩阵 X 和 Y 进行计算。也许计算是 invsym(X'X)*X'Y。无论如何，你开始如下：

```
st_view(X, .., "v2 v3 v4", 0)
st_view(Y, .., "v1 v7" , 0)
```

你已经陷入麻烦。你巧妙地将第四个参数编码为 0，表示排除缺失值，但你不知道在 X 的制作过程中排除的观测值是否与 Y 的制作过程中排除的相同。

如果你之前在数据集中创建了一个 touse 变量来标记计算中要使用的观测值，一个解决方案是

```
st_view(X, .., "v2 v3 v4", "touse")
st_view(Y, .., "v1 v7" , "touse")
```

推荐该解决方案，但让我们假设你没有这样做。另一个解决方案是

```
st_view(M, .., "v2 v3 v4 v1 v7", 0)
st_subview(X, M, ., (1,2,3))
st_subview(Y, M, ., (4,5))
```

第一次调用 st_view() 将消除任何变量上有缺失值的观测值，接下来的两次 st_subview() 调用将创建你想要的矩阵，从正确形成的 M 中获取它们。基本上，这两次 st_subview() 调用相当于

```
X = M[., (1,2,3)]
Y = M[., (4,5)]
```

但你不想这样编码，因为那样矩阵 X 和 Y 将包含数据的副本，而你担心数据集可能很大。





作为第二个例子，假设你正在处理面板数据集，并对面板内的矩阵 X 进行计算。你的代码大致如下

```
st_view(id, ., "panelid", 0)
for (i=1; i<=rows(id); i++) {
    j = endobs(id, i)
    st_view(X, (i,j), "v1 v2 ...", 0)
    ...
}
```

其中你之前已将函数 endobs() 编写为

```
scalar endobs(vector id, scalar i)
{
    scalar j
    for (j=i+1; j<=rows(id); j++) {
        if (id[j]==id[i]) return(j-1)
    }
    return(rows(id))
}
```

无论如何，都可能存在问题。变量 panelid 的缺失值可能与变量 v1、v2 等的缺失值不一致。其结果可能是观测值和行号不一致，或者看似存在一个实际上全为缺失数据的组。处理该问题的正确方法是

```
st_view(M, ., "panelid v1 v2 ...", 0)
st_subview(id, M, ., 1)
for (i=1; i<=rows(id); i++) {
    j = endobs(id, i)
    st_subview(X, M, (i,j), (2::cols(M)))
    ...
}
```

## 维度兼容性

```
st_subview(X, V, i, j):
    input:
        V:   r x c
        i:   1 x 1, 1 x m x 1, or m x 2
        j:   1 x 1, 1 x k, or 2 x k
    output:
        X:   n x k
```

## 诊断

如果 i 或 j 超出范围，st_subview(X, V, i, j) 会因错误而中止。i 和 j 指的是 V 的行号和列号，而不是底层 Stata 数据集的观测值和变量号。

## 另请参见

- [M-5] st_view() — 使矩阵成为当前 Stata 数据集的视图
- [M-5] select() — 选择行或列
- [M-4] stata — Stata 接口函数

## [M-5] st_tempname() — 临时 Stata 名称

## 语法

```
string scalar  st_tempname()
string rowvector  st_tempname(real scalar n)

string scalar  st_tempfilename()
string rowvector  st_tempfilename(real scalar n)
```

## 描述

st_tempname() 返回一个 Stata 临时名称，与 Stata 的 tempvar 和 tempname 命令返回的相同；参见 [P] macro。

st_tempname(n) 返回 n 个临时 Stata 名称，n >= 0。

st_tempfilename() 返回一个 Stata 临时文件名，与 Stata 的 tempfile 命令返回的相同；参见 [P] macro。

st_tempfilename(n) 返回 n 个临时文件名，n >= 0。

## 注释

注释按以下标题呈现：

### 创建临时对象

st_tempname() 可用于命名 Stata 的变量、矩阵和标量。虽然在 Stata 中对 tempvars 和 tempnames 有所区分，但实际上并无真正区别，因此 st_tempname() 在 Mata 中同时处理两者。例如，可以通过以下代码创建一个临时变量

```
idx = st_advar("double", st_tempname())
```

另请参见 [M-5] st_advar()。

可以通过以下代码创建一个临时文件

```
fh = fopen(st_tempfilename(), "w")
```

另请参见 [M-5] fopen()。

### 何时删除临时对象

临时对象不会在 Mata 函数结束时消失，也不会在 Mata 本身结束时消失。它们在调用 Mata 的 ado-file（或 do-file）终止时被删除。

暂且不论 Mata。Stata 在创建临时变量和文件的程序结束时会删除它们。同样的规则适用于 Mata：是 Stata 删除它们，而不是 Mata，这意味着调用 Mata 的 ado-file 或 do-file 会在该 ado-file 或 do-file 结束时删除它们。当 Mata 函数结束时，Mata 不会删除临时变量和文件。因此，Mata 函数可以为其调用的 ado-file 创建临时对象，如果这有用的话。

## 维度兼容性

```
st_tempname(), st_tempfilename():
    result: 1 x 1
```

```
st_tempname(n), st_tempfilename(n):
    n: 1 x 1
    result: 1 x n
```

## 诊断

如果 n < 0，st_tempname(n) 和 st_tempfilename(n) 会因错误而中止；如果 n = 0，则返回 J(1,0,"")。

## 另请参见

- [M-5] _addvar() — 向当前 Stata 数据集添加变量
- [M-4] stata — Stata 接口函数

## [M-5] st_tsevar() — 创建时间序列 op.varname 变量

## 语法

```
real rowvector st_tsevar(string rowvector s)
real rowvector _st_tsevar(string rowvector s)
```

## 描述

st_tsevar() 相当于 Stata 的 [TS] tsevar 编程命令：它生成包含 s 中出现的任何 op.varname 组合求值的临时变量。

_st_tsevar() 与 st_tsevar() 的作用相同。两个函数的区别在于对 s 中无效元素的响应方式。st_tsevar() 会因错误而中止，而 _st_tsevar() 会在返回结果的相应元素中放入缺失值。

## 注释

使用视图和时间序列变量时，这两个函数都有助于提高效率。假设在 vars 中，你有一个 Stata 变量名称列表，其中一些可能包含时间序列 op.varname 组合，例如 l.gnp。例如，vars 可能包含

```
vars = "gnp r l.gnp"
```

如果你想在 V 中创建数据视图，通常会编写

```
st_view(V, ., vars)
```

不过，我们不会这样做，因为我们计划对 V 进行许多计算，并且为了加快执行速度，希望在创建 V 时仅对任何 op.varname 组合求值一次。当然，如果效率是我们唯一关心的问题，我们会编写

```
V = st_data(., vars)
```

不过，假设我们有大量数据，因此内存是一个问题，但我们仍希望在不复制数据的约束下尽可能提高效率。解决方案是编写

```
st_view(V, ., st_tsevar(tokens(vars)))
```

st_tsevar() 将为每个 op.varname 组合（在我们的示例中为 1.gnp）创建临时变量，然后返回每个变量的 Stata 变量索引，无论是新创建的还是已存在的。如果 gnp 是数据集中的第二个变量，r 是第 23 个，总共有 54 个变量，那么 st_tsevar() 返回的将是 (2, 23, 55)。变量 55 是新变量，由 st_tsevar() 创建，包含 l.gnp 的值。新变量是临时变量，将在适当的时间自动删除。

## 维度兼容性

```
st_tsevar(s), _st_tsevar(s):
s: 1 x c
result: 1 x c
```

## 诊断

如果找不到任何变量名或任何 op.varname 组合无效，st_tsevar() 会因错误而中止。

对于找不到的任何变量名或无效的任何 op.varname 组合，_st_tsevar() 会在返回结果的相应元素中放入缺失值。

## 另请参见

- [M-5] st_varname() — 从变量索引获取变量名
- [M-4] stata — Stata 接口函数
- [M-5] st_varindex() — 从变量名获取变量索引

## [M-5] st_updata() — 确定或设置数据已更改标志

## 语法

```
real scalar  st_updata()
void         st_updata(real scalar value)
```

## 描述

如果内存中的数据自上次保存以来未更改，st_updata() 返回 0，否则返回 1。

st_updata(value) 将数据已更改标志设置为 0（如果 value = 0）或 1（否则）。

## 注释

Stata 的 describe 命令（参见 [D] describe）报告数据自上次保存以来是否已更改。如果内存中当前的数据自上次更改以来未保存，Stata 的 use 命令（参见 [D] use）将拒绝加载新数据集。Stata 的其他组件也会对数据已更改标志做出反应。

st_updata() 允许你遵循同一标志。

另外，作为 Mata 程序员，如果你的函数更改了内存中的数据，则必须设置该标志。Mata 会尝试为你设置该标志（例如，当你使用 st_addvar() 添加新变量时[参见 [M-5] st_addvar()]），但还有其他应该设置标志的地方，你必须自行设置。例如，Mata 不会在你每次更改数据集中的值时设置该标志。设置标志（可能多达几千次）会过度降低性能。

此外，即使 Mata 设置了标志，也可能不恰当，因为你的程序逻辑欺骗了 Mata。例如，也许你添加了一个变量，后来又删除了它。在这种情况下，适当的代码是

```
priorupdatavalue = st_updata()
...
st_updata(priorupdatavalue)
```

## 维度兼容性

```
st_updata():
    result:         1 x 1
st_updata(value):
    value:          1 x 1
    result:         void
```





### 诊断

无。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_varformat() — 获取/设置 Stata 变量的格式等

### 语法

```
string scalar  st_varformat(scalar var)
void       st_varformat(scalar var, string scalar fmt)

string scalar  st_varlabel(scalar var)
void       st_varlabel(scalar var, string scalar label)

string scalar  st_varvaluelabel(scalar var)
void       st_varvaluelabel(scalar var, string scalar labelname)
```

其中 var 包含 Stata 变量名或 Stata 变量索引。

### 描述

st_varformat(var) 返回与 var 关联的显示格式，例如 "%9.0gc"。st_varformat(var, fmt) 更改 var 的显示格式。

st_varlabel(var) 返回与 var 关联的变量标签，例如 "Sex of Patient"，如果 var 没有变量标签，则返回 ""。st_varlabel(var, label) 更改 var 的变量标签。

st_varvaluelabel(var) 返回与 var 关联的值标签名称，例如 "origin"，如果 var 没有值标签，则返回 ""。st_varvaluelabel(var, labelname) 更改与 var 关联的值标签名称。

### 符合性

```
st_varformat(var), st_varlabel(var), st_varvaluelabel(var):
        var:  1 × 1
    result:  1 × 1

st_varformat(var, fmt), st_varlabel(var, label), st_varvaluelabel(var, labelname):
        var:  1 × 1
    value:  1 × 1
    result:  void
```

### 诊断

在所有函数中，如果 var 指定为名称，则不允许使用缩写。

如果 var 不是有效的 Stata 变量，所有函数都会因错误而中止。

如果 fmt 不包含 var 的有效显示格式，st_varformat(var, fmt) 会因错误而中止。

如果 label 过长，st_varlabel(var, label) 会截断 label。

如果 var 是 Stata 字符串变量，或者 labelname 不包含有效名称（假设 labelname 不是 ""），st_varvaluelabel(var, labelname) 会因错误而中止。但是，不要求标签名称必须存在。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_varindex() — 从变量名获取变量索引

### 语法

```
real rowvector  st_varindex(string rowvector s)
real rowvector  st_varindex(string rowvector s, real scalar abbrev)
real rowvector  _st_varindex(string rowvector s)
real rowvector  _st_varindex(string rowvector s, real scalar abbrev)
```

### 描述

st_varindex(s) 返回 s 中记录的每个变量名关联的变量索引。st_varindex(s) 不允许变量名缩写，例如将 "pr" 用作 "price" 的缩写。st_varindex(s, abbrev) 做同样的事情，但允许您指定是否允许变量名缩写。如果 abbrev != 0，则允许缩写。st_varindex(s) 等同于 st_varindex(s, 0)。_st_varindex() 与 st_varindex() 做同样的事情。这两个函数在名称未找到时的响应方式不同。st_varindex() 会因错误而中止；而 _st_varindex() 会在返回结果的相应元素中放置缺失值。

### 注释

这些函数要求 s 的每个元素包含一个变量名，例如 s = ("price", "mpg", "weight")。如果您有一个包含多个名称的字符串 s = ("price mpg weight")，则使用 tokens() 将其拆分为所需形式，例如 k = st_varindex(tokens(s))。另请参见 [M-5] tokens()。

### 符合性

```
st_varindex(s, abbrev), _st_varindex(s, abbrev):
s:         1 x k
abbrev:    1 x 1  (optional)
result:    1 x k
```

### 诊断

如果有任何名称未找到，st_varindex() 会因错误而中止。

_st_varindex() 会在返回结果的相应元素中为任何未找到的名称放置缺失值。

### 另请参见

- [M-5] st_varname() — 从变量索引获取变量名
- [M-5] tokens() — 从字符串获取标记
- [M-4] stata — Stata 接口函数

## [M-5] st_varname() — 从变量索引获取变量名

### 语法

```
string rowvector  st_varname(real rowvector k)
string rowvector  st_varname(real rowvector k, real scalar tsmmap)
```

### 描述

st_varname(k) 返回存储在 k 中的变量索引关联的 Stata 变量名。
例如，在内存中加载汽车数据时

names = st_varname((1..3))
会使 names 成为 ("make", "price", "mpg")。

st_varname(k, tsmmap) 做同样的事情，但允许您指定是否要获取由 Mata 函数 st_tsrevar()（另请参见 [M-5] st_tsrevar()）或 Stata 命令 tsset（另请参见 [TS] tsset）创建的任何时间序列操作变量的实际名称或逻辑名称。

st_varname(k) 等同于 st_varname(k, 0)；返回实际变量名。

st_varname(k, 1) 返回逻辑变量名。

### 注释

要理解 st_varname(k, 1) 的操作，假设变量 58 是由 st_tsrevar() 创建的：

k = st_tsrevar(("gmp", "r", "1.gmp"))

假设 k 现在包含 (12, 5, 58)。变量 58 是一个新的临时变量，包含 1.gnp 值。如果您询问变量的实际名称

actualnames = st_varname(k)

actualnames 将包含 ("gnp", "r", "__000004a")；尽管快速变量的名称会因它是临时变量而有所不同。如果您询问逻辑名称，

logicalnames = st_varname(k, 1)

您将得到 ("gmp", "r", "L.gnp")。

### 符合性

st_varname(k, tsmmap)
k: 1 × c
tsmmap: 1 × 1 (optional)
result: 1 × c

### 诊断

如果 k 的任何元素小于 1 或大于 st_nvar()，st_varname(k) 和 st_varname(k, tsmmap) 会因错误而中止；另请参见 [M-5] st_nvar()。

### 另请参见

- [M-5] st_varindex() — 从变量名获取变量索引
- [M-5] st_isrvar() — 创建时间序列 op.varname 变量
- [M-4] stata — Stata 接口函数

## [M-5] st_varrename() — 重命名 Stata 变量

### 语法

```
void st_varrename(scalar var, string scalar newname)
```

其中 var 包含 Stata 变量名或 Stata 变量索引。

### 描述

st_varrename(var, newname) 将 var 的名称更改为 newname。

如果 var 指定为名称，则不允许使用缩写。

### 符合性

```
st_varrename(var, newname):
    var:         1 x 1
    newname:     1 x 1
    result:      void
```

### 诊断

如果 var 不是有效的 Stata 变量，或者 newname 不是有效名称，或者名为 newname 的变量已存在，st_varrename(var, newname) 会因错误而中止。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_vartype() — Stata 变量的存储类型

### 语法

```
string scalar  st_vartype(scalar var)
real scalar   st_isnumvar(scalar var)
real scalar   st_isstrvar(scalar var)
```

其中 var 包含 Stata 变量名或 Stata 变量索引。

### 描述

在所有函数中，如果 var 指定为名称，则不允许使用缩写。
st_vartype(var) 返回 var 的存储类型，例如 float、double 或 str18。
如果 var 是数值变量，st_isnumvar(var) 返回 1，否则返回 0。
如果 var 是字符串变量，st_isstrvar(var) 返回 1，否则返回 0。

### 注释

st_isstrvar(var) 和 st_isnumvar(var) 是反义词。这两个函数仅为方便而提供；它们不会告诉您从 st_vartype(var) 中无法发现的任何信息。

### 符合性

st_vartype(var):
        var:  1 × 1
    result:  1 × 1

st_isnumvar(var), st_isstrvar(var):
        var:  1 × 1
    result:  1 × 1

### 诊断

如果 var 不是有效的 Stata 变量，所有函数都会因错误而中止。

### 另请参见

- [M-4] stata — Stata 接口函数

## [M-5] st_view() — 创建当前 Stata 数据集的视图矩阵

### 语法

```
void st_view(V, real matrix i, rowvector j)

void st_view(V, real matrix i, rowvector j, scalar selectvar)

void st_sview(V, real matrix i, rowvector j)

void st_sview(V, real matrix i, rowvector j, scalar selectvar)
```

- where
  1. V 的类型无关紧要；它会被替换。
  2. i 的指定方式与 st_data() 相同。
  3. j 的指定方式与 st_data() 相同。可以指定因变量和时间序列操作变量。
  4. selectvar 的指定方式与 st_data() 相同。
  另请参见 [M-5] st_data()。

### 描述

st_view() 和 st_sview() 创建一个当前 Stata 数据集的视图矩阵。

### 注释

- 注释按以下标题呈现：
  - 概述
  - 视图的优点和缺点
  - 不使用视图的情况
  - 使用视图时的注意事项 1：节省内存
  - 使用视图时的注意事项 2：赋值
  - 效率

### 概述

st_view() 的用途与 st_data() 相同——st_sview() 的用途与 st_sdata() 相同——区别在于，st_view() 和 st_sview() 不返回底层值的副本矩阵，而是创建一个 Stata 数据集本身的视图矩阵。

要理解这种区别，请考虑

X = st_data(., "mpg displ weight")





和

`st_view(X, ., "mpg disp weight")`

两条命令都用相同的数据填充矩阵 X。但是，如果你在 `st_data()` 设置之后编写

X[2,1] = 123

你会改变矩阵 X 中的值，但 Stata 数据集将保持不变。在 `st_view()` 设置之后，改变矩阵中的值会导致第二个观测值中 `mpg` 的值变为 123。

## 视图的优缺点

视图使更改数据集变得容易，这可能是优点也可能是缺点，具体取决于你的目标。

撇开这个不谈，视图通常优于副本，因为 1) 设置所需时间更短，2) 占用内存更少。内存节省可能非常可观。考虑一个包含 100,000 个观测值和 30 个变量的数据集。编写

X = st_data(., .)

会创建一个大小为 24 MB 的新矩阵。与此同时，

st_view(X, ., .)

的总存储需求大约只有 128 字节！

这有一个代价：当你使用矩阵 X 时，访问单个元素需要更长时间。不过，你需要对 X 进行大量计算，更长的访问时间之和才能等于设置时节省的初始时间，即便如此，更长的访问时间可能也值得节省的内存。

## 不应使用视图的情况

不要将视图用作标量的替代品。如果你打算逐个观测值地循环遍历数据，并且你对 X 的每次使用都在标量计算中，请使用 `st_data()`。对于这个问题，没有比这更快的方法了。

撇开这种极端情况不谈，视图的大小越大，相对于副本就越高效；也就是说，对于少量数据，使用 `st_data()` 更高效，尤其是当你打算对其进行计算密集型计算时。

## 使用视图时的注意事项 1：节省内存

如果你使用视图，很可能是因为你关心内存，如果是这样，你需要小心避免创建视图的副本。视图的副本不是视图；它们是副本。例如，

st_view(V, ., .)
Y = V

看似无害的 `Y = V` 刚刚复制了整个数据集，这意味着如果数据集有 100,000 个观测值和 30 个变量，Y 现在占用 24 MB。在某些情况下编写 `Y = V` 可能是可取的，但一般来说，最好设置另一个视图。

同样，要注意下标。考虑以下代码片段

```
st_view(V, ., .)
for (i=1; i<=cols(V); ++) {
    sum = colsum(V[,i])
    ...
}
```

上述代码的问题在于 V[,i]。它创建了一个新的列向量，包含 V 中第 i 列的值。给定 100,000 个观测值，该新列向量需要 800k 的内存。更好的编码方式是

```
for (i=1; i<=cols(V); ++) {
    st_view(v, ., i)
    sum = colsum(v)
    ...
}
```

如果你需要 V 和 v，那也是可以的。你可以同时设置许多数据视图。

同样，使用运算符时要小心视图。X'X 在创建转置的过程中会复制 X。使用设计为尽量减少内存使用的函数，例如 cross()（参见 [M-5] cross()）。

不要过度担心这个问题。复制视图的一列相当于在 Stata 程序中引入临时变量——这是经常做的事情。

## 使用视图时的注意事项 2：赋值

能够向视图赋值并从而更改底层数据，这可能是方便的也可能是危险的，具体取决于你的目标。进行此类赋值时，有两件事你需要注意。

第一个更多是 Stata 问题而非 Mata 问题。赋值不会导致类型提升。编写

```
V[1,2] = 4059.125
```

可能会将 4059.125 存储在视图中第二个变量的第一个观测值中。或者：如果该第二个变量是 int，则存储的将是 4059，或者如果它是 byte，则存储的将是缺失值。

第二个注意事项是 Mata 问题。要重新赋值视图的所有值，请编写

```
V[.,.] = matrix_expression
```

不要编写

```
V = matrix_expression
```

第二个表达式不会向底层数据集赋值，它会将 V 重新定义为常规矩阵。

当视图包含因子变量或时间序列操作变量（例如 i.rep78 或 l.gnp）时，Mata 不允许将视图用作赋值的目标。

## 效率

尽可能将 `st_view(V, i, j)` 和 `st_sview(V, i, j)` 的参数 $i$ 指定为 .（缺失值）或行向量范围（例如，$(1_i, 2_i)$），而不是列向量列表。

每当 `st_view()` 和 `st_sview()` 在循环中与相同变量一起使用时（且视图不包含因子变量或时间序列操作变量），请将参数 $j$ 指定为实数行向量而不是字符串。这可以防止 Mata 一遍又一遍地查找相同的名称。

## 符合性

st_view(V, i, j), st_sview(V, i, j):
输入：
i: n x 1 或 n2 x 2
j: 1 x k 或 1 x 2（展开后包含 k 个元素）
输出：
V: n x k

st_view(V, i, j, selectvar), st_sview(V, i, j, selectvar):
输入：
i: n x 1 或 n2 x 2
j: 1 x k 或 1 x 2（展开后包含 k 个元素）
selectvar: 1 x 1
输出：
V: (n - e) x k，其中 e 是 selectvar 排除的观测值数量

## 诊断

st_view(i, j[, selectvar]) 和 st_sview(i, j[, selectvar]) 如果 i 的任何元素超出观测值范围，或者 j 中记录的变量名或索引未找到，则会中止并报错。允许使用变量名缩写。如果你不希望这样，并且未指定因子变量或时间序列操作变量，请使用 st_varindex()（参见 [M-5] st_varindex()）将变量名转换为变量索引。

如果 i 的任何元素超出范围（如 [M-5] st_data() 中“使用 st_data() 和 st_data() 的观测值下标详情”标题下所述），st_view() 和 st_sview() 会中止并报错。

某些函数不允许将视图作为参数。如果 example(X) 不允许视图，你仍然可以通过编写

```
... example(X=V) ...
```

来使用它，因为这会在 X 中创建视图 V 的副本。大多数不允许视图的函数会在其诊断部分中提及这一点，但有些不会，因为没人预料到有人会在这种情况下使用视图。如果函数不允许视图，你会在跟踪日志中看到：

```
: myfunction(...)
 example(): 3103 view found where array required
 myfunction(): - function returned error
 myfunction(): - function returned error
 <istmt>: - function returned error
 r(3103);
```

上述内容意味着函数 example() 不允许视图。

## 参考文献

Gould, W. W. 2005. Mata Matters: Using views onto the data. Stata Journal 5: 567–573.

## 另请参见

- [M-5] st_subview() — 从视图创建视图
- [M-5] select() — 选择行或列
- [M-5] st_viewvars() — 视图的变量和观测值
- [M-5] st_data() — 加载当前 Stata 数据集的副本
- [M-4] stata — Stata 接口函数
- [D] putmata — 在 Stata 变量和 Mata 之间相互传递数据

## [M-5] st_viewvars() — 视图的变量和观测值

## 语法

real rowvector  st_viewvars(matrix V)

real vector     st_viewobs(matrix V)

其中 V 必须是视图。

## 描述

st_viewvars(V) 返回与 V 的列对应的 Stata 变量索引。

st_viewobs(V) 返回与 V 的行对应的 Stata 观测值编号。返回的是记录观测值范围的 1 × 2 行向量，或记录单个观测值编号的 N × 1 列向量。

## 注释

这两个函数返回的结果适合作为后续调用 st_view() 和 st_view() 的参数；参见 [M-5] st_view()。

## 符合性

- st_viewvars(V):
  - V: N × k
  - result: 1 × k
- st_viewobs(V):
  - V: N × k
  - result: 1 × 2 或 N × 1

## 诊断

如果 V 不是视图，st_viewvars(V) 和 st_viewobs(V) 会中止并报错。

## 另请参见

- [M-5] st_view() — 创建当前 Stata 数据集的视图矩阵
- [M-4] stata — Stata 接口函数





## [M-5] st_vlexists() — 使用和操作值标签

### 语法

```
real scalar  st_vlexists(name)
void         st_vldrop(name)
string matrix st_vlmap(name, real matrix values)
real matrix  st_vlsearch(name, string matrix text)
void         st_vlload(name, values, text)
void         st_vlmodify(name, real colvector values, real colvector text)
```

其中 name 是字符串标量，st_vlload() 中 values 和 text 的类型无关紧要，因为它们会被替换。

### 描述

st_vlexists(name) 如果值标签 name 存在则返回 1，否则返回 0。
st_vldrop(name) 如果值标签 name 存在则删除它。
st_vlmap(name, values) 通过值标签 name 映射 values 并返回结果。
st_vlsearch(name, text) 执行相反操作；它返回与文本对应的值。
st_vlload(name, values, text) 将值标签 name 放入 values 和 text 中。
st_vlmodify(name, values, text) 创建新值标签或修改现有值标签。

### 注释

值标签具有名称，并记录数值到文本的映射。例如，名为 sexlbl 的值标签可能记录 1 对应 male，2 对应 female。值标签附加到 Stata 数值变量上。如果 Stata 数值变量附加了值标签 sexlbl，则变量中的 1 和 2 将显示为 male 和 female。其他值（如果有）的显示方式不受影响。

注释按以下标题呈现：

- 值标签映射
- 值标签创建和编辑
- 加载值标签

### 值标签映射

让我们考虑值标签 sexlbl 将 1 映射到 male，2 映射到 female。

st_vlmap("sexlbl", values) 将通过 sexlbl 映射 r×c 矩阵 values，并返回包含结果的 r×c 字符串矩阵。没有映射的任何值都将导致 ""。因此

```
: res = st_vlmap("sexlbl", 1)
: res
  male
: res = st_vlmap("sexlbl", (2,3,1))
: res
    1    2    3
  +-------------+
1 |  female     male  |
  +-------------+
```

st_vlsearch(name, text) 执行反向映射：

```
: txt = st_vlsearch("sexlbl", ("female","","male"))
: txt
    1 2 3
  +-----------+
1 | 2 . 1 |
  +-----------+
```

### 值标签创建和编辑

st_vlmodify(name, values, text) 创建新值标签并修改现有值标签。

如果值标签 sexlbl 不存在，则编写

```
: st_vlmodify("sexlbl", (1\2), ("male"\ "female"))
```

这将创建它。如果值标签之前已存在，则上述操作将修改它，使 1 现在对应 male，2 对应 female，而不论 1 或 2 之前对应什么（如果它们之前对应过任何内容）。值标签中可能包含的其他映射保持不变。因此

```
: st_vlmodify("sexlbl", 3, "unknown")
```

这将向标签添加另一个映射。通过将文本指定为 "" 来删除值，因此

```
: st_vlmodify("sexlbl", 3, "")
```

这将删除 3 的映射（如果存在映射）。如果删除所有映射，则值标签本身会自动被删除：

```
: st_vlmodify("sexlbl", (1\2), (""\ ""))
```

如果 1 和 2 是其中的最后映射，这将导致值标签 sexlbl 被删除。

### 加载值标签

st_vlload(name, values, text) 在 values 和 text 中返回值标签，你可以随意处理。因此你可以编写

```
st_vlload("sexlbl", values, text)
...
st_vldrop("sexlbl")
st_vlmodify("sexlbl", values, text)
```

### 符合性

- st_vlexists(name):
    - name: 1 × 1
    - 结果: 1 × 1

- st_vldrop(name):
    - name: 1 × 1
    - 结果: void

- st_vlmap(name, values):
    - name: 1 × 1
    - values: r × c
    - 结果: r × c

- st_vlsearch(name, text):
    - name: 1 × 1
    - text: r × c
    - 结果: r × c

- st_vlload(name, values, text):
    - 输入:
        - name: 1 × 1
    - 输出:
        - values: k × 1
        - text: k × 1

- st_vlmodify(name, values, text):
    - name: 1 × 1
    - values: m × 1
    - text: m × 1
    - 结果: void

### 诊断

上述函数仅在 name 格式错误或 Mata 内存不足时中止并报错。函数对所有其他问题均具有容错性。

如果值标签 name 不存在，st_vldrop(name) 不执行任何操作。

如果值标签 name 不存在，st_vlmap(name, values) 返回 J(rows(values), cols(values), "")。当值标签存在时，没有记录映射的单个值将作为 "" 返回。

如果值标签 name 不存在，st_vlsearch(name, text) 返回 J(rows(values), cols(values), .)。当值标签存在时，没有对应值的单个文本值将作为 .（缺失值）返回。

如果值标签 name 不存在，st_vlload(name, values, text) 将 values 和 text 设置为 0×1。

如果值标签不存在，st_vlmodify(name, values, text) 会创建该值标签。值标签仅可将整数和 .a、.b、...、.z 进行映射。尝试为 . 插入映射将被忽略。非整数值将被截断为整数值。如果 text 的一个元素为 ""，则删除相应的映射。

### 另请参见

[M-4] stata — Stata 接口函数

## [M-5] stata() — 执行 Stata 命令

### 语法

```
void    stata(cmd)
void    stata(cmd, nooutput)
void    stata(cmd, nooutput, nomacroexpand)

real scalar   _stata(cmd)
real scalar   _stata(cmd, nooutput)
real scalar   _stata(cmd, nooutput, nomacroexpand)

where
    cmd:              string scalar
    nooutput:         real scalar
    nomacroexpand:    real scalar
```

### 描述

stata(cmd) 执行字符串标量 cmd 中包含的 Stata 命令。命令的输出显示在终端上，cmd 中包含的任何宏都会被展开。

stata(cmd, nooutput) 执行相同操作，但如果 nooutput != 0，则不显示执行产生的输出。stata(cmd, 0) 等效于 stata(cmd)。

stata(cmd, nooutput, nomacroexpand) 执行相同操作，但在执行前，如果 nomacroexpand != 0，则抑制 cmd 中包含的任何宏的展开。stata(cmd, 0, 0) 等效于 stata(cmd)。

_stata() 重复 stata() 的语法。区别在于，stata() 在执行结果为非零返回码时中止并报错，而 _stata() 返回相应的返回码。

### 注释

你执行的命令可能会调用一个进程，从而导致另一个 Mata 实例被调用。例如，Stata 程序 A 调用 Mata 函数 m1()，m1() 执行 stata() 以调用 Stata 程序 B，B 反过来调用 Mata 函数 m2()，以此类推。

stata(cmd) 和 _stata(cmd) 在当前运行级别执行 cmd。这意味着任何局部宏都引用调用者空间中的局部宏。请考虑以下示例：

```
program example
    ...
    local x = "value from A"
    mata: myfunc()
    display "`x'"
    ...
end

mata void myfunc()
{
    stata("local x = "new value"")
}
```

example 执行 mata: myfunc() 后，‘x’ 将为 "new value"。

stata() 和 -stata() 这样工作是有意为之：Mata 函数可以修改调用者的环境，以便为调用者创建临时变量等，你只需稍加注意。使用 stata() 函数运行其他 ado 文件和程序不会造成问题，因为其他 ado 文件和程序会创建自己的新环境，其中临时变量、局部宏等是私有的。

另外，不要使用 stata() 或 -stata() 执行多行命令，或执行可能被视为多行命令的第一行。一旦执行第一行，Stata 将从调用者环境中获取剩余行。例如，请考虑

```
mata void myfunc()
{
    stata("if (1==1) ")
}
mata: myfunc()
display "hello"
```

在上述示例中，myfunc() 将消耗 display "hello" 和 } 行。

### 符合性

```
stata(cmd, nooutput, nomacroexpand):
        cmd:         1 x 1
        nooutput:    1 x 1  (optional)
        nomacroexpand: 1 x 1  (optional)
        result:      void
```

```
_stata(cmd, nooutput, nomacroexpand):
        cmd:         1 x 1
        nooutput:    1 x 1  (optional)
        nomacroexpand: 1 x 1  (optional)
        result:      1 x 1
```





### Diagnostics

stata() 如果 cmd 过长（极不可能）、宏展开失败或执行结果返回非零代码，则会中止并报错。

_stata() 如果 cmd 过长，则会中止并报错。

### 另请参见

- [M-5] mata stata — 执行 Stata 命令
- [M-4] stata — Stata 接口函数

## [M-5] stataversion() — 正在使用的 Stata 版本

### Syntax

```
real scalar stataversion()
real scalar statasetversion()
void statasetversion(real scalar version)
```

注意：版本号乘以 100：Stata 2.0 为 200，Stata 5.1 为 510，Stata 12.0 为 1200。

### Description

stataversion() 返回当前运行的 Stata/Mata 版本，乘以 100。例如，如果您的计算机上安装了 Stata 12，stataversion() 返回 1200。

statasetversion() 返回用户设置的 Stata 版本——即 Stata 当前正在模拟的 Stata 版本——乘以 100。通常 stataversion() == statasetversion()。如果用户设置了早期版本——例如，在 Stata 中键入 version 8 设置版本 8——statasetversion() 将返回小于 stataversion() 的数字。

statasetversion(version) 允许您重置正在模拟的版本。结果与使用 Stata 的 version 命令相同；参见 [P] version。但是，version 指定为等于您想要的版本乘以 100 的整数。

### Remarks

通常不需要重置 statasetversion()。如果您确实重置了 statasetversion()，良好的做法是在完成后将其设置回来：

```
current_version = statasetversion()
statasetversion(desired_version)
...
statasetversion(current_version)
```

### Conformability

- stataversion():
- 结果：1 x 1
- statasetversion():
- 结果：1 x 1
- statasetversion(version):
- version：1 x 1
- 结果：void

### Diagnostics

如果 version 小于 100 或大于 stataversion()，stataversion(version) 将中止并报错。

### 另请参见

- [M-5] bufio() — 缓冲（二进制）I/O
- [M-5] byteorder() — 计算机使用的字节顺序
- [M-4] programming — 编程函数

## [M-5] strdup() — 字符串复制

### Syntax

```
n * s
s * n
n : * s
s : * n
```

其中 n 为实数，s 为字符串。

### Description

没有 strdup() 函数。相反，使用乘法运算符：

3*"example" = "exampleexampleexample"
0*"this" = ""

### Conformability

| | n | s | 结果 |
|---|---|---|---|
| n*s, s*n | 1 × 1 | r × c | r × c |
| n:*s, s:*n | r₁ × c₁ | r₂ × c₂，n 和 s 列兼容 | max(r₁,r₂) × max(c₁,c₂) |

### Diagnostics

如果 n < 0，结果等同于 n = 0：返回 ""。

如果 n 不是整数，结果等同于指定了 trunc(n)。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] strlen() — 字符串长度

### Syntax

```
real matrix strlen(string matrix s)
```

### Description

strlen() 返回字符串 s 的长度——即 s 包含的字符数。

当 s 不是标量时，strlen() 返回逐元素结果。

### Remarks

Stata 将 strlen() 视为其自身 length() 函数的同义词，因此您可以在 Stata 和 Mata 代码中都使用名为 strlen() 的函数。但是，在 Mata 中想表达 strlen() 时，请勿使用 length()。Mata 的 length() 函数返回向量的长度（元素数量）。

### Conformability

| | |
|---|---|
| strlen(s)： | |
| r： | r × c |
| 结果： | r × c |

### Diagnostics

当 s 为二进制字符串（包含二进制 0 的字符串）时，strlen() 返回字符串的总长度，而非二进制 0 的位置。如果您想获取二进制 0 的位置，请使用 strpos(s, char(0))；参见 [M-5] strpos()。

### 另请参见

- [M-5] strpos() — 在字符串中查找子串
- [M-5] fmtwidth() — %fmt 的宽度
- [M-4] string — 字符串操作函数

## [M-5] strmatch() — 确定字符串是否匹配模式

### Syntax

real matrix strmatch(string matrix s, string matrix pattern)

### Description

如果 s 匹配 pattern，strmatch(s, pattern) 返回 1，否则返回 0。

当参数不是标量时，strmatch() 返回逐元素结果。

### Remarks

在 pattern 中，* 表示此处可有 0 个或多个字符，? 表示此处恰好有一个字符。因此 pattern="**" 匹配任何字符串，而 pattern="?p**" 匹配所有第二个字符为 p 且最后一个字符为 x 的字符串。

Stata 将 strmatch() 视为其自身 strmatch() 函数的同义词，因此您可以在 Stata 和 Mata 代码中都使用 strmatch() 函数。

### Conformability

| | |
|---|---|
| s | r1 × c1 |
| pattern | r2 × c2，s 和 pattern 行兼容 |
| 结果 | max(r1,r2) × max(c1,c2) |

### Diagnostics

在 strmatch(s, pattern) 中，如果 s 或 pattern 包含二进制 0（通常不会），则字符串被视为在此点结束。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] strtoreal() — 将实数转换为字符串

### Syntax

```
string matrix strtoreal(real matrix R)
string matrix strtoreal(real matrix R, string matrix format)
```

### Description

strtoreal(R) 使用 Stata 的 %9.0g 格式将 R 作为字符串返回。strtoreal(R) 等同于 strtoreal(R, "%9.0g")。

strtoreal(R, format) 使用 format 格式将 R 作为字符串返回。

结果中的前导空格将被修剪。

当参数不是标量时，strtoreal() 返回逐元素结果。

### Conformability

- strtoreal(R, format):
- R：r1 × c1
- format：r2 × c2，R 和 format 行兼容（可选）
- 结果：max(r1,r2) × max(c1,c2)

### Diagnostics

如果 format 无效，strtoreal(R, format) 返回 "."。

### 另请参见

- [M-5] strtoreal() — 将字符串转换为实数
- [M-4] string — 字符串操作函数

## [M-5] strpos() — 在字符串中查找子串

### Syntax

```
real matrix strpos(string matrix haystack, string matrix needle)
```

### Description

strpos(haystack, needle) 返回 needle 在 haystack 中首次出现的位置；如果 needle 未出现，则返回 0。

当参数不是标量时，strpos() 返回逐元素结果。

### Remarks

处理二进制字符串时，可以使用 strpos(c, char(0)) 查找二进制 0 的位置。

### Conformability

| | |
|---|---|
| haystack | r1 × c1 |
| needle | r2 × c2，haystack 和 needle 行兼容 |
| 结果 | max(r1,r2) × max(c1,c2) |

### Diagnostics

如果在 haystack 中未找到 needle，strpos(haystack, needle) 返回 0。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] strreverse() — 反转字符串

### Syntax

```
string matrix strreverse(string matrix s)
```

### Description

strreverse(s) 返回字符顺序颠倒的 s。

当 s 不是标量时，strreverse() 返回逐元素结果。

### Remarks

Stata 将 strreverse() 视为其自身 reverse() 函数的同义词，因此您可以在 Stata 和 Mata 代码中都使用 strreverse() 名称。

### Conformability

| | r × c |
|---|---|
| s | r × c |
| 结果 | r × c |

### Diagnostics

无。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] strtoname() — 将字符串转换为 Stata 名称

### Syntax

```
string matrix strtoname(string matrix s, real scalar p)
string matrix strtoname(string matrix s)
```

### Description

strtoname(s, p) 将 s 转换为 Stata 名称并返回。s 中不允许用于 Stata 名称的每个字符都将转换为下划线字符 _。如果 s 的第一个字符是数字字符且 p 不为 0，则结果将以下划线开头。结果将被截断为 32 个字符。

strtoname(s) 等同于 strtoname(s, 1)。

当参数不是标量时，strtoname() 返回逐元素结果。

### Remarks

- strtoname("StataName") 返回 "StataName"。
- strtoname("not a Stata name") 返回 "not_a_Stata_name"。
- strtoname("'0 is off'") 返回 "_0_is_off"。
- strtoname("'0 is off'", 0) 返回 "0_is_off"。

### Conformability

| 函数 | 变量 | 维度 |
| :--- | :--- | :--- |
| strtoname(s, p) | s | r x c |
| | p | 1 x 1 |
| | 结果 | r x c |
| strtoname(s) | s | r x c |
| | 结果 | r x c |

### Diagnostics

无。

### 另请参见

- [M-4] string — 字符串操作函数





## [M-5] strtoreal() — 将字符串转换为实数

### 语法

```
real matrix strtoreal(string matrix S)
real scalar _strtoreal(string matrix S, R)
```

### 描述

strtoreal(S) 将 S 转换为实数。S 中无法转换的元素将作为 .（缺失值）返回。

_strtoreal(S, R) 与上述相同——它在 R 中返回转换后的值——并返回无法转换的元素数量。在这种情况下，R 的相应值包含 .（缺失值）。

### 注释

```
strtoreal("1.5") returns (numeric) 1.5.
strtoreal("-2.5e+1") returns (numeric) -25.
strtoreal("not a number") returns (numeric) . (missing).
```

通常，strtoreal(S) 和 _strtoreal(S, R) 与标量一起使用，但如果应用于向量或矩阵 S，则返回逐元素结果。

在执行转换时，忽略前导和尾随空格："1.5" 和 " 1.5 " 均转换为（数值）1.5，但 "1.5 kilometers" 转换为 .（缺失值）。使用 strtoreal(tokenize(S) [1]) 仅转换第一个空格分隔的部分。

所有 Stata 数值格式均被理解，例如 0、1、-2、1.5、1.5e+2 和 -1.0x+8，以及缺失值代码 .、a、.b、...、.z。

因此，使用 strtoreal(S)，如果 S 的某个元素转换为 .（缺失值），你无法判断该元素是有效且等于 "."，还是该元素无效并因此默认为 .（缺失值），例如如果 S 包含 "cat" 或 "dog" 或 "1.5 kilometers"。

当区分这些情况很重要时，请使用 _strtoreal(S, R)。转换结果在 R 中返回，函数返回无效元素的数量。如果 _strtoreal() 返回 0，则所有值均有效。

### 维度兼容性

strtoreal(S):
    input:
        S: r × c
    output:
        result: r × c
_strtoreal(S, R):
    input:
        S: r × c
    output:
        R: r × c
        result: 1 × 1

### 诊断

strtoreal(S) 在 S 中任何元素无法转换为数字的地方返回缺失值。

_strtoreal(S, R) 执行相同操作，但结果在 R 中返回。

### 另请参见

- [M-5] strtoreal() — 将字符串转换为实数
- [M-4] string — 字符串操作函数

## [M-5] strtrim() — 删除空格

### 语法

```
string matrix strtrim(string matrix s)
string matrix strltrim(string matrix s)
string matrix strrtrim(string matrix s)
```

### 描述

strtrim(s) 返回 s，其中所有连续的内部空格折叠为一个空格。
strltrim(s) 返回 s，其中前导空格已删除。
strrtrim(s) 返回 s，其中尾随空格已删除。
strtrim(s) 返回 s，其中前导和尾随空格已删除。
当 s 不是标量时，这些函数返回逐元素结果。

### 注释

Stata 将 strtrim()、strltrim()、strrtrim() 和 strtrim() 视为其 itrim()、ltrim()、rtrim() 和 trim() 函数的同义词，因此您可以在 Stata 和 Mata 代码中使用 str*() 名称。

### 维度兼容性

```
strtrim(s), strltrim(s), strrtrim(s):
        s: r x c
    result: r x c
```

### 诊断

无。

### 另请参见

[M-4] string — 字符串操作函数

## [M-5] strupper() — 将字符串转换为大写（小写）

### 语法

```
string matrix  strupper(string matrix s)
string matrix  strlower(string matrix s)
string matrix  strproper(string matrix s)
```

### 描述

strupper(s) 返回转换为大写的 s。
strlower(s) 返回转换为小写的 s。
strproper(s) 返回一个字符串，其中首字母大写，任何紧跟在非字母字符后的其他字母也大写；所有其他字母转换为小写。
当 s 不是标量时，这些函数返回逐元素结果。

### 注释

strproper("Mr. john a. Smith") 返回 Mr. John A. Smith。
strproper("jack o'reilly") 返回 Jack O'Reilly。
strproper("2-cent's worth") 返回 2-Cent'S Worth。

此外，Stata 将 strupper()、strlower() 和 strproper() 视为其自身 upper()、lower() 和 proper() 函数的同义词，因此您可以在 Stata 和 Mata 代码中使用 str*() 名称。

### 维度兼容性

```
strupper(s), strlower(s), strproper(s):
    s:  r × c
result:  r × c
```

### 诊断

无。

### 另请参见

[M-4] string — 字符串操作函数

## [M-5] subinstr() — 替换文本

### 语法

```
string matrix  subinstr(string matrix s, string matrix old, string matrix new)
string matrix  subinstr(string matrix s, string matrix old, string matrix new,
             real matrix cnt)

string matrix  subinword(string matrix s, string matrix old, string matrix new)
string matrix  subinword(string matrix s, string matrix old, string matrix new,
             real matrix cnt)
```

### 描述

subinstr(s, old, new) 返回 s，其中所有 old 的出现都更改为 new。

subinstr(s, old, new, cnt) 返回 s，其中前 cnt 个 old 的出现更改为 new。如果 cnt 包含缺失值，则更改所有出现。

subinword(s, old, new) 返回 s，其中单词边界上所有 old 的出现更改为 new。

subinword(s, old, new, cnt) 返回 s，其中单词边界上前 cnt 个 old 的出现更改为 new。如果 cnt 包含缺失值，则更改所有出现。

当参数不是标量时，这些函数返回逐元素结果。

### 注释

subinstr("th thin man", "th", "the") 返回 "the thein man"。

subinword("th thin man", "th", "the") 返回 "the thin man"。

### 维度兼容性

- subinstr(s, old, new, cnt), subinword(s, old, new, cnt):
  - s: r1 × c1
  - old: r2 × c2
  - new: r3 × c3
  - cnt: r4 × c4 (optional): s old, new, cnt r-兼容
  - result: max(r1,r2,r3,r4) × max(c1,c2,c3,c4)

### 诊断

subinstr(s, old, new, cnt) 和 subinword(s, old, new, cnt) 将 cnt < 0 视为指定了 cnt = 0；返回原始字符串 s。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] sublowertriangle() — 返回对角线上方为零的矩阵

### 语法

```
numeric matrix sublowertriangle(numeric matrix A [, numeric scalar p])
void _sublowertriangle(numeric matrix A [, numeric scalar p])
```

其中参数 p 是可选的。

### 描述

sublowertriangle(A, p) 返回 A，其中对角线上方的元素设置为零。在返回的矩阵中，对于所有 i < j < p，A[i, j] = 0。如果未指定，p 设置为零。
_sublowertriangle() 与 sublowertriangle() 类似但修改 A。_sublowertriangle(A, p) 对于所有 i < j < p 设置 A[i, j] = 0。如果未指定，p 设置为零。

### 注释

注释按以下标题呈现：
获取矩阵的下三角
非方阵

### 获取矩阵的下三角

如果 A 是方阵，则 sublowertriangle(A, 0) = lowertriangle(A)。sublowertriangle() 是 lowertriangle() 的推广。
我们首先定义 A
: A = (1, 2, 3 \ 4, 5, 6 \ 7, 8, 9)

sublowertriangle(A, 0) 返回 A，其中主对角线上方为零，与 lowertriangle() 相同：

|   | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 1 | 0 | 0 |
| 2 | 4 | 5 | 0 |
| 3 | 7 | 8 | 9 |

sublowertriangle(A, 1) 返回 A，其中主对角线及其上方为零。

|   | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 0 | 0 | 0 |
| 2 | 4 | 0 | 0 |
| 3 | 7 | 8 | 0 |

sublowertriangle(A, p) 可以采用负值 p。例如，设置 p = -1 得到

|   | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 1 | 2 | 0 |
| 2 | 4 | 5 | 6 |
| 3 | 7 | 8 | 9 |

### 非方阵

sublowertriangle() 和 _sublowertriangle() 可用于非方阵。

例如，我们定义一个非方阵 A

```
: A = (1, 2, 3, 4 \ 5, 6, 7, 8 \ 9, 10, 11, 12)
```

我们使用 sublowertriangle() 获取 A 的下三角：

|   | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 0 |
| 2 | 5 | 6 | 0 | 0 |
| 3 | 9 | 10| 11| 0 |

### 维度兼容性

```
sublowertriangle(A, p):
input:
A: r x c
p: 1 x 1 (optional)
output:
result: r x c
```

```
_sublowertriangle(A, p):
input:
A: r x c
p: 1 x 1 (optional)
output:
A: r x c
```





## 诊断

无。

## 另请参见

- [M-4] manipulation — 矩阵操作

## [M-5] _substr() — 替换字符串中的内容

### 语法

```
void _substr(string scalar s, string scalar tosub, real scalar pos)
```

### 描述

_substr(s, tosub, pos) 将 tosub 替换入 s 的位置 pos 处。s 的第一个位置为 pos = 1。_substr() 可用于文本字符串或二进制字符串。
请勿将 _substr() 与 substr() 混淆，substr() 用于提取子字符串；请参见 [M-5] substr()。

### 备注

如果 s 包含 "abcdef"，则 _substr(s, "XY", 2) 会将 s 更改为包含 "aXYdef"。

### 符合性

| | 输入 | 输出 |
|---|---|---|
| s | 1 × 1 | 1 × 1 |
| tosub | 1 × 1 | |
| pos | 1 × 1 | |

### 诊断

如果 tosub==""，_substr(s, tosub, pos) 不执行任何操作。
_substr(s, tosub, pos) 不可用于扩展 s：如果将 tosub 替换入 s 会导致字符串长度超过原始 s，则 _substr() 会因错误而中止。如果 pos ≤ 0 或 pos ≥ .（除非 tosub 为 ""），_substr() 也会因错误而中止。
如果 s 或 tosub 是视图，_substr(s, tosub, pos) 会因错误而中止。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] substr() — 提取子字符串

### 语法

string matrix substr(string matrix s, real matrix b, real matrix l)
string matrix substr(string matrix s, real matrix b)

### 描述

substr(s, b, l) 返回从位置 b 开始且长度为 l 的 s 的子字符串。

其中
- 1. b 指定起始位置；字符串的第一个字符为 b = 1。
- 2. b > 0 被解释为从字符串开头开始的距离；b = 2 表示从第二个字符开始。
- 3. b < 0 被解释为从字符串末尾开始的距离；b = -1 表示从最后一个字符开始；b = -2 表示从倒数第二个字符开始。
- 4. l 指定长度；l = 2 表示两个字符。
- 5. l < 0 与 l = 0 处理方式相同；不复制任何字符。
- 6. l >= . 被解释为直到字符串末尾。

对于不包含二进制 0 的字符串，substr(s, b) 等效于 substr(s, b, .)。如果在 b 要开始的位置右侧存在二进制 0，则返回从 b 开始但不包括该二进制 0 的子字符串。

当参数不是标量时，substr() 按元素逐个返回结果。

### 符合性

| 函数 | s | b | l | 结果 | 符合性 |
|---|---|---|---|---|---|
| substr(s, b, l) | r1 × c1 | r2 × c2 | r3 × c3 | max(r1, r2, r3) × max(c1, c2, c3) | s、b 和 l 兼容 |
| substr(s, b) | r1 × c1 | r2 × c2 | | max(r1, r2) × max(c1, c2) | s 和 b 兼容 |

### 诊断

在 substr(s, b, l) 和 substr(s, b) 中，如果 b 描述的位置在字符串开头之前或末尾之后，则返回 ""。如果 b + l 描述的位置在字符串末尾右侧，则结果与指定了较小的 l 值相同。

### 另请参见

- [M-4] string — 字符串操作函数

## [M-5] sum() — 求和

### 语法

```
numeric colvector    rowsum(numeric matrix Z [, missing])
numeric rowvector    colsum(numeric matrix Z [, missing])
numeric scalar       sum(numeric matrix Z [, missing])

numeric colvector    quadrowsum(numeric matrix Z [, missing])
numeric rowvector    quadcolsum(numeric matrix Z [, missing])
numeric scalar       quadsum(numeric matrix Z [, missing])
```

其中可选参数 missing 是一个实标量，用于确定 Z 中缺失值的处理方式：

- 1. 将 missing 指定为 0 等同于未指定该参数；Z 中的缺失值被视为对求和贡献 0。
- 2. 将 missing 指定为 1（或非零）指定 Z 中的缺失值应被视为缺失值，并使求和结果为缺失值。

### 描述

rowsum(Z) 和 rowsum(Z, missing) 返回一个列向量，包含 Z 按行求和的结果。

colsum(Z) 和 colsum(Z, missing) 返回一个行向量，包含 Z 按列求和的结果。

sum(Z) 和 sum(Z, missing) 返回一个标量，包含 Z 按行和列求和的结果。

quadrowsum()、quadcolsum() 和 quadsum() 是上述函数的四精度变体。求和在四精度中累积，然后舍入为双精度并返回。

参数 missing 决定缺失值的处理方式。如果未指定 missing，结果与指定 missing = 0 相同；缺失值被视为零。如果指定 missing = 1，缺失值被视为缺失值。

这些函数可用于实数或复数矩阵 Z。

### 备注

所有函数返回与参数相同的类型。如果参数是实数，则为实数；如果参数是复数，则为复数。

### 符合性

| 函数 | Z | missing | 结果 |
|---|---|---|---|
| rowsum(Z, missing), quadrowsum(Z, missing) | r × c | 1 × 1 (可选) | 1 × 1 |
| colsum(Z, missing), quadcolsum(Z, missing) | r × c | 1 × 1 (可选) | 1 × 1 |
| sum(Z, missing), quadsum(Z, missing) | r × c | 1 × 1 (可选) | 1 × 1 |

### 诊断

如果 missing = 0，缺失值被视为对求和贡献零；它们不会使求和结果变为缺失值。否则，缺失值会使求和结果变为缺失值。

### 另请参见

- [M-5] mean() — 均值、方差和相关性
- [M-5] runningsum() — 向量的累积和
- [M-5] cross() — 叉积
- [M-4] mathematical — 重要的数学函数
- [M-4] utility — 矩阵实用函数

## [M-5] svd() — 奇异值分解

### 语法

```
void svd(numeric matrix A, U, s, Vt)
real colvector svdsvd(numeric matrix A)
void _svd(numeric matrix A, s, Vt)
real colvector _svdsvd(numeric matrix A)
real scalar _svd_la(numeric matrix A, s, Vt)
```

### 描述

svd(A, U, s, Vt) 计算 A 的奇异值分解：m × n，m ≥ n，结果返回在 U、s 和 Vt 中。s 中返回的奇异值按从大到小排序。

svdsvd(A) 返回 A 的奇异值：m × n，m ≥ n 或 m < n（即无限制），在长度为 min(m,n) 的列向量中。不计算 U 和 Vt。

_svd(A, s, Vt) 与 svd() 的作用相同，只不过它将 U 返回在 A 中。使用 _svd() 可节省内存。

_svdsvd(A) 与 svdsvd() 的作用相同，只不过在过程中会销毁 A。使用 _svdsvd() 可节省内存。

_svd_la() 是 [M-1] LAPACK SVD 例程的接口，用于前面函数的实现。您无理由想要使用它。

### 备注

备注按以下标题介绍：
简介
收敛问题的可能性
此处记录的是精简 SVD，适用于 A: m × n，m ≥ n。有关适用于所有情况的完整 SVD，请参见 [M-5] fullsvd()。两者之间的关系在 [M-5] fullsvd() 中的“完整 SVD 与精简 SVD 之间的关系”中讨论。
当 m ≥ n 时，优先使用精简 SVD——即此处记录的函数。

### 简介

SVD 用于计算线性系统和最小二乘问题的精确解，计算 2-范数，并确定矩阵的数值秩。

$A: m \times n, m \ge n$ 的奇异值分解 (SVD) 由以下公式给出

$A = U * \text{diag}(s) * V'$

其中：
U: m × n 且 U'U = I(n)
s: n × 1
V: n × n 且为正交（酉）矩阵

当 A 为复数时，转置算符 ' 被理解为共轭转置算符。

向量 s 包含奇异值，即使 A 为复数，这些值也是实数。s 的排序方式是最大奇异值排在第一位，然后是次大奇异值，依此类推。

函数 svd(A, U, s, Vt) 返回 U、s 和 Vt = V'。

函数 svdsvd(A) 返回 s，省略 U 和 Vt 的计算。此外，虽然 svd() 仅适用于 m >= n 的情况，但 svdsvd() 可用于所有情况。

### 收敛问题的可能性

虽然可能性极低，但 SVD 例程可能无法收敛。在这种情况下，svd()、svdsvd()、_svd() 和 _svdsvd() 将在 s 中返回等于 missing 的奇异值。

在编码中，完全可以忽略这种可能性，因为 (1) 这种情况极不可能发生，(2) 即使发生这种不太可能的情况，缺失值也会正确反映情况。如果您确实希望进行检查，除了检查 missing(s)>0（请参见 [M-5] missing()）之外，还必须检查 missing(A)==0，因为这是 s 可能包含缺失值的另一个原因。如果 missing(s) > 0 & missing(A)==0，则未实现收敛。如果您正在调用会销毁 A 的 SVD 版本之一，请在提取奇异值之前记住检查 missing(A)==0。

### 符合性

| | 输入 | 输出 |
|---|---|---|
| A | m × n, m ≥ n | |
| U | | m × n |
| s | | n × 1 |
| Vt | | n × n |





svdsv(A):

A: m x n, m >= n or m < n
min(m,n) x 1

```
_svd(A, s, Vt):

input:
 A: m x n, m >= n
output:
 A: m x n, contains U
 s: n x 1
 Vt: n x n
```

```
_svdsv(A):

input:
 A: m x n, m >= n or m < n
output:
 A: 0 x 0
 result: min(m,n) x 1
```

```
_svd_la(A, s, Vt):

input:
 A: m x n, m >= n
output:
 A: m x n, contains U
 s: n x 1
 Vt: n x n
 result: 1 x 1
```

### Diagnostics

svd(A, U, s, Vt) 和 _svd(A, s, Vt) 如果 A 包含缺失值，则返回缺失结果。在所有其他情况下，这些例程应该可以工作，但存在不太可能的收敛问题，在这种情况下也会返回缺失结果；参见上文“收敛问题的可能性”。

svdsv(A) 和 _svdsv(A) 如果 A 包含缺失值或存在收敛问题，则返回缺失结果。

._svd() 和 _svdsv() 如果 A 是视图，则会中止并报错。

不建议直接使用 ._svd_la()。

> 奇异值分解有多个根源，Stewart (1993) 生动地解释了这一点。Eugenio Beltrami（意大利，1835–1900）、Camille Jordan（法国，1838–1922）和 James Joseph Sylvester（英国，1814–1897）是通过我们现在称为线性代数的方法接触到它们的，而 Erhard Schmidt（德国，1876–1959）和 Hermann Klaus Hugo Weyl（德国，1885–1955）则是从积分方程的角度研究它们的。虽然他们中没有人使用现代工作者所熟悉的矩阵术语或符号，但对他们来说，看到方程组内部的结构比对我们来说更为熟悉。术语“奇异值”似乎源自积分方程文献。现代数值分析中将 SVD 用作主力工具，主要归功于 Gene Howard Golub（美国，1932–2007）。

### References

- Stewart, G. W. 1993. On the early history of the singular value decomposition. SIAM Review 35: 551–566.

- Trefethen, L. N. 2007. Obituary: Gene H. Golub (1932–2007). Nature 450: 962.

### Also see

- [M-5] fullsvd() — 全奇异值分解

- [M-5] svsolve() — 使用奇异值分解求解 AX=B 中的 X

- [M-5] pinv() — Moore–Penrose 伪逆

- [M-5] norm() — 矩阵和向量范数

- [M-5] rank() — 矩阵的秩

- [M-4] matrix — 矩阵函数

## [M-5] svsolve() — 使用奇异值分解求解 AX=B 中的 X

### Syntax

```
numeric matrix  svsolve(A, B)
numeric matrix  svsolve(A, B, rank)
numeric matrix  svsolve(A, B, rank, tol)

real scalar     _svsolve(A, B)
real scalar     _svsolve(A, B, tol)

where
A:      numeric matrix
B:      numeric matrix
rank:   irrelevant; real scalar returned
tol:    real scalar
```

### Description

svsolve(A, B, ...) 使用奇异值分解求解 AX = B 并返回 X。当 A 为奇异矩阵时，svsolve() 计算最小范数最小广义最小二乘解。当指定 rank 时，A 的秩将存储在其中。

_svsolve(A, B, ...) 做同样的事情，但它会销毁 A 的内容，并用解覆盖 B。返回的是 A 的秩。

在两种情况下，tol 指定确定 A 是否为满秩的容差。tol 的解释方式为标准方式——如果指定了 tol > 0，则将其作为默认值的乘数；如果指定了 tol <= 0，则将其作为绝对值代替默认值。

### Remarks

svsolve(A, B, ...) 适用于方阵或非方阵、满秩或秩不足的矩阵 A。当 A 为满秩时，qrsolve() 返回与 lusolve() 相同的解（参见 [M-5] lusolve()）。忽略舍入误差。当 A 为奇异矩阵时，svsolve() 返回最小范数最小广义最小二乘解。qrsolve()（参见 [M-5] qrsolve()）作为一种替代方案，返回广义最小二乘解，相当于丢弃 A 的行。

Remarks 在以下标题下介绍：

Derivation
Relationship to inversion
Tolerance

### Derivation

我们希望求解 X

AX = B (1)

对 A 进行奇异值分解，使得 A = USV'。然后 (1) 可以重写为

USV'X = B

左乘 U' 并记住 U'U = I，我们得到

SV'X = U'B

矩阵 S 是对角矩阵，因此其逆容易计算，我们得到

V'X = S^-1 U'B

当我们左乘 V 并记住 VV' = I 时，解为

X = VS^-1 U'B (2)

有关 SVD 的更多信息，请参见 [M-5] svd()。

### Relationship to inversion

有关一般讨论，请参见 [M-5] lusolve() 中的 Relationship to inversion。

有基于 SVD 的逆，请参见 [M-5] pinv()。pinv(A) 相当于 svsolve(A, I(rows(A)))。虽然 pinv() 有使用较少内存的独立代码。

### Tolerance

在上面的 (2) 中，我们需要计算对角矩阵 S 的逆。广义解是通过将 S^-1 的第 i 个对角元素替换为零来获得的，其中 S 的第 i 个对角元素的绝对值小于或等于 eta。eta 的默认值为

eta = epsilon(1) + rows(A) * max(S)

如果您指定 tol > 0，则指定的值用于乘以 eta。或者，您可以指定 tol <= 0，然后指定值的负数将代替 eta 使用；请参见 [M-1] tolerance。

### Conformability

svsolve(A, B, rank, tol):
input:
    A: m x n
    B: m x k
    tol: 1 x 1 (optional)
output:
    rank: 1 x 1 (optional)
    result: n x k

_svsolve(A, B, tol):
input:
    A: m x n
    B: m x k
    tol: 1 x 1 (optional)
output:
    A: 0 x 0
    B: m x k
    result: 1 x 1

### Diagnostics

svsolve(A, B, ...) 和 _svsolve(A, B, ...) 如果 A 或 B 包含缺失值，则返回缺失结果。

_svsolve(A, B, ...) 如果 A（但不是 B）是视图，则会中止并报错。

### Also see

- [M-5] solvelower() — 求解 AX=B 中的 X，A 为三角矩阵

- [M-5] cholsolve() — 使用 Cholesky 分解求解 AX=B 中的 X

- [M-5] lusolve() — 使用 LU 分解求解 AX=B 中的 X

- [M-5] qrsolve() — 使用 QR 分解求解 AX=B 中的 X

- [M-4] matrix — 矩阵函数

- [M-4] solvers — 求解 AX=B 并获取 A 逆的函数

## [M-5] swap() — 交换变量内容

### Syntax

```
void swap(transmorphic matrix A, transmorphic matrix B)
```

### Description

swap(A, B) 交换 A 和 B 的内容。A 和 B 不需要具有相同的类型或维度。

### Remarks

当你不关心赋值后 B 的内容时，没有比 swap(A, B) 更快的方法来执行 A=B。例如，你有如下代码

```
A = B
B = ...(matrix expression)...
```

更快的是

```
swap(A, B)
B = ...(matrix expression)...
```

swap() 的执行时间与 A 和 B 的大小无关，并且 swap() 还能节省内存。假设 B 是一个 900 × 900 矩阵。在执行 A=B 之后，但在重新赋值 B 之前，会存在两个 900 × 900 矩阵的副本。使用 swap() 则不会发生这种情况。

### Conformability

swap(A, B):
input:
A: r1 × c1
B: r2 × c2
output:
A: r2 × c2
B: r1 × c1

### Diagnostics

swap(A, B) 仅适用于变量。例如，不要编写 swap(A[i, j], A[j, i])。这不是错误，但不会产生任何效果。

### Also see

- [M-4] programming — 编程函数

## [M-5] Toeplitz() — Toeplitz 矩阵

### Syntax

```
numeric matrix Toeplitz(numeric colvector cl, numeric rowvector rl)
```

### Description

Toeplitz(cl, rl) 返回由 cl 作为其第一列和 rl 作为其第一行定义的 Toeplitz 矩阵。Toeplitz 矩阵 T 的特征是 T[i, j] = T[i - 1, j - 1]，i, j > 1。在 Toeplitz 矩阵中，每个对角线都是常数。向量 cl 和 rl 指定 T 的第一列和第一行。

### Remarks

cl[1] 用于填充 T[1, .]，rl[1] 未被使用。要获得对称（Hermitian）Toeplitz 矩阵，请编写 Toeplitz(v, v')（如果 v 是列向量）。或者如果 v 是行向量，则编写 Toeplitz(v', v)。

### Conformability

```
Toeplitz(cl, rl):
    cl:   r x 1
    rl:   1 x c
    result: r x c
```

### Diagnostics

无。

> Otto Toeplitz (1881–1940) 出生于德国布雷斯劳（现波兰弗罗茨瓦夫），在那里接受数学教育。他在哥廷根、基尔和波恩的大学进行研究和教学，对代数和分析做出了许多贡献，但于 1935 年因犹太人身份被解雇。Toeplitz 于 1939 年移居巴勒斯坦，但几个月后在耶路撒冷去世。他对数学史着迷，并与 Hans Rademacher 合著了一部通俗著作《数学的乐趣》。

### Reference

Robinson, A. 1976. Toeplitz, Otto. In Vol. 13 of Dictionary of Scientific Biography, ed. C. C. Gillispie. New York: Scribner's.





### 另请参见

- [M-4] standard — 用于创建标准矩阵的函数

## [M-5] tokenget() — 高级解析

### 语法

```
t = tokeninit([wchars [, pchars [, qchars [, allownum [, allowhex]]]]])
t = tokeninitstata()

void      tokenget(t, string scalar s)

string rowvector tokengetall()
string scalar  tokenget(t)
string scalar  tokenpeek(t)
string scalar  tokenrest(t)

real scalar  tokenoffset(t)
void         tokenoffset(t, real scalar offset)

string scalar  tokenwchars(t)
void         tokenwchars(t, string scalar wchars)

string rowvector tokenpchars(t)
void         tokenpchars(t, string rowvector pchars)

string rowvector tokenqchars(t)
void         tokenqchars(t, string rowvector qchars)

real scalar  tokenallownum(t)
void         tokenallownum(t, real scalar allownum)

real scalar  tokenallowhex(t)
void         tokenallowhex(t, real scalar allowhex)
```

### 参数说明

t 是 transformic 类型，包含解析环境信息。您从 tokeninit() 或 tokeninitstata() 获得 t，然后将 t 传递给其他函数。

wchars 是一个字符串标量，包含要视为空白字符的字符，例如 " "、(" " + char(9)) 或 ""。

pchars 是一个字符串行向量，包含要视为解析字符的字符串，例如 "+" 和 (">", "<", ">=", "<=", "=")。"" 和 J(1,0,"") 被赋予相同的解释：即没有解析字符。

qchars 是一个字符串行向量，包含要视为引号字符的字符对。""（即空字符串）被赋予与 J(1,0,"") 相同的解释；即没有引号字符。qchars = (""""")（即两个字符的字符串 ""）表示 " 将被视为开引号，" 将被视为闭引号。qchars = ("""""" , """"""" ) 表示，此外，"" 将被视为开引号，"""" 将被视为闭引号。在不使用 < 和 > 作为解析字符的语法中，qchars = ("<>") 表示 < 将被视为开引号，> 将被视为闭引号。

allownum 是一个包含 0 或 1 的字符串标量。allownum = 1 表示，即使违反其他解析规则，12.23 和 1.52e+02 等数字也将作为单个标记返回。

allowhex 是一个包含 0 或 1 的字符串标量。allowhex = 1 表示，即使违反其他解析规则，1.921fb54442d18X+001 和 1.0x+a 等数字也将作为单个标记返回。

### 描述

这些函数提供高级解析。如果您只想通过按空格分隔将字符串转换为行向量，将 "mpg weight displ" 转换为 ("mpg", "weight", "displ")，请参见 [M-5] tokenget()。

### 注释

注释按以下标题呈现：

- 概念：
- 空白字符
- 解析字符
- 引号字符
- 覆盖设置
- 设置环境以按空格解析并绑定引号
- 设置环境以解析完整的 Stata 语法
- 设置环境以解析制表符分隔的文件
- 函数概述
- tokeninit() 和 tokeninitstata()
- tokenget()
- tokengetall()
- tokenget()、tokenpeek() 和 tokenrest()
- tokenoffset()
- tokenwchars()、tokenpchars() 和 tokenqchars()
- tokenallownum() 和 tokenallowhex()

### 概念

解析是指将字符串拆分为若干片段，我们将这些片段称为标记。token*() 函数实现的解析由以下内容定义：(1) 空白字符 wchars、(2) 解析字符 pchars 和 (3) 引号字符 qchars。

### 空白字符

考虑字符串 "this that what"。如果没有空白字符、没有解析字符和没有引号字符，即 wchars = pchars = qchars = ""，那么解析 "this that what" 的结果将是一个标记，该标记就是字符串本身："this that what"。

如果 wchars 为 " "，则解析 "this that what" 的结果为 ("this", "that", "what")。解析 "this that what"（注意多个空格）的结果也是一样的。空白字符将一个标记与下一个标记分开，但除此之外没有其他意义。

### 解析字符

如果我们将 wchars 设为 ""，并将 pchars 设为 " "，那么 "this that what" 将解析为 ("this", " ", "that", " ", " ", "what")，而解析 "this that what" 的结果为 ("this", " ", "that", " ", " ", " ", "what")。

pchars 与 wchars 类似，但它们本身具有意义。

pchars 通常不包含空格。更合理的 pchars 定义是 ("+", "-")。那么解析 "x+y" 的结果为 ("x", "+", "y")。此外，解析字符可以是字符组合。如果 pchars = ("+", "*", "-", "++", "--", "-=")，那么解析 "x+++y" 的结果为 ("x", "+", "+", "y")，解析 "x++-y" 的结果为 ("x", "+", "+", "-", "y")。较长的 pchars 会在较短的 pchars 之前匹配，无论它们在 pchars 向量中出现的顺序如何。

### 引号字符

qchars 指定引号字符。被引号包围的待解析字符串片段将作为一个标记返回，忽略通常会因 wchars 和 pchars 定义而发生的分隔。考虑字符串

```
mystr = "x = y"
```

令 wchars = " "，pchars 包含 "="。单独使用会导致上述字符串解析为五个标记

```
| mystr | = | "x | = | y" |
```

现在令 qchars = ("""""")；即 qchars 是两个字符的字符串 """。解析结果为三个标记

```
| mystr | = | "x = y" |
```

qchars 的每个元素包含一个字符对：开字符后跟闭字符。我们将上述两个字符定义为 " 和 "，即相同。这两个字符可以不同。我们可以将第一个定义为 `，第二个定义为 '。当字符不同时，引号可以嵌套。引号 "he said "hello"" 没有意义，因为它解析为 ("he said ", hello, ")。然而，引号 "he said 'hello'" 非常合理，并产生单个标记 "he said 'hello'"。

引号字符本身可以是多个字符。您可以将开引号定义为 "，闭引号定义为 "：qchars = ("""""", """""")。或者您可以定义多组引号字符，例如 qchars = ("""""", """"""。

引号字符甚至不一定非要是引号。在某些上下文中，您可能会发现将它们指定为 ("(", ")") 很方便。使用该定义，"2 * (3 + 2))" 将解析为一个标记。以这种方式指定它们可能有用，但通常我们不建议这样做。通常最好编写代码，使引号字符真正是引号字符，并将处理其他类型嵌套表达式的工作推回给调用者。

### 覆盖设置

token*() 函数提供两个覆盖设置：allownum 和 allowhex。这些与解析数字有关。首先，考虑没有覆盖设置的情况。您已设置 `wchars = " "` 和 `pchars = ("=", "+", "-", "*", "/", "^")`。您尝试解析

```
y = x + 1e13
```

结果为

| y | = | x | + | 1e | + | 13 |
|---|---|---|---|---|---|---|

而您想要的是

| y | = | x | + | 1e+13 |
|---|---|---|---|---|

设置 `allownum = 1` 将实现所需结果。`allownum` 指定，当一个标记可以被解释为数字时，即使违反其他解析规则，也应采用数字解释。

设置 `allownum = 1` 不会找到字符串中间埋藏的数字，例如 `"x1e+3"` 中的 `1e+3`，但如果数字出现在根据 `wchars` 和 `pchars` 设置的解析规则确定的标记开头，`allownum = 1` 将继续该标记（即使违反这些规则），只要这会产生一个有效数字。

覆盖设置 `allowhex` 类似，且是 Stata 特有的。Stata（和 Mata）提供了一种独特且有用的方式，以可打印、简短且精确的方式编写十六进制浮点数：`.` 可以写作 `1.921fb54442d18X+001`。设置 `allowhex = 1` 允许此类数字。

### 设置环境以按空格解析并绑定引号

Stata 解析 do 文件参数的默认规则是“按空格解析并绑定引号”。复制该行为的设置为

```
wchars = " "
pchars = ( " " )
qchars = ( <quote>, <compound> )
allownum = 0
allowhex = 0
```

可以通过编写以下代码获得此行为

```
r = tokeninit(" ", "", "<quote>", "<compound>", 0, 0)
```

或通过编写

```
r = tokeninit()
```

因为在 `tokeninit()` 中，参数是可选的，“按空格解析并绑定引号”是默认设置。





使用这些设置，解析 `"first second "third fourth" fifth"` 将产生 `("first", "second", ""third fourth"", "fifth")`。

此结果与 Stata 的结果略有不同，因为第三个标记包含引号绑定字符。假设解析后的字符串是通过以下代码获得的

```
res = tokengetall(r)
```

如果需要，以下代码将删除开头和结尾的引号。

```
for (i=1; i<=cols(res); i++) {
    if (res[i]=="""') {
        res[i] = substr(res[i], 2, strlen(res[i])-2)
    }
    else if (substr(res[i], 1, 2)=="' + """") {
        res[i] = substr(res[i], 3, strlen(res[i])-4)
    }
}
```

## 设置环境以解析完整的 Stata 语法

要解析完整的 Stata 语法，设置如下

```
wchars = " "
pchars = ( "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "@n", "n", "==n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n" )
qchars = ( """"""', """"""", char(96)+char(39))
allownum = 1
allowhex = 1
```

以上内容略有简化。Stata 是一种解释型语言，Stata 不要求用户在引号中输入文件名，尽管 Stata 允许这样做。因此，"\n" 有时是解析字符，有时不是，"/" 也是如此。当 Stata 从左到右解析一行时，当下一个标记可能是或已知是文件名时，它会在 `tokenget()` 调用之间更改 `pchars`。有时 Stata 会向前查看以决定如何解析。您可以通过使用 `tokenpchars()` 和 `tokenpeek()` 函数来做同样的事情。

要获得上述环境，请编写

```
r = tokeninitstata()
```

## 设置环境以解析制表符分隔的文件

可以使用 `token*()` 函数来解析制表符分隔文件中的行。制表符分隔文件包含以下形式的行

```
(field1)(\tab)(field2)(\tab)(field3)
```

解析环境变量为

```
wchars = ""
pchars = ( char(9) ) (i.e., tab)
qchars = ( "" )
allownum = 0
allowhex = 0
```

要设置此环境，请编写

```
r = tokeninit("", char(9), "", 0, 0)
```

假设您随后解析以下行

```
Farber, William(tab) 2201.00(tab)12
```

结果将是

```
("Farber, William", char(9), " 2201.00", char(9), "12")
```

如果行是

```
Farber, William(tab)(tab)12
```

结果将是

```
("Farber, William", char(9), char(9), "12")
```

当缺失字段出现在行末时，制表符分隔格式定义不明确。记录最后一个字段缺失的行可能如下

```
Farber, William(tab) 2201.00(tab)
```

或

```
Farber, William(tab) 2201.00
```

记录最后两个字段缺失的行可能如下

```
Farber, William(tab)(tab)
```

或

```
Farber, William(tab)
```

或

```
Farber, William
```

以下程序可以正确解析带有缺失字段的行，无论它们如何记录：

```
real rowvector readtabbed(transmorphic t, real scalar n)
{
    real scalar      i
    string rowvector res
    string scalar    token
    res = J(1, n, "")
    i = 1
    while ((token = tokenget(t)) != "") {
        if (token==char(9)) i++
        else res[i] = token
    }
    return(res)
}
```

## 函数概览

基本做法是初始化解析环境并将其存储在变量中，

```
t = tokeninit(...)
```

然后设置要解析的字符串 s，

```
tokenset(t, s)
```

最后，使用 tokenget() 一次获取一个标记（当到达行尾时，tokenget() 返回 ""），或使用 tokengetall(t) 一次性获取所有标记。也就是说，要么

```
while((token = tokenget(t)) != "") {
    ... process token ...
}
```

或

```
tokens = tokengetall(t)
for (i=1; i<=cols(tokens); i++) {
    ... process tokens[i] ...
}
```

之后，设置下一个要解析的字符串，

```
tokenset(t, nextstring)
```

然后重复。

## tokeninit() 和 tokeninitstata()

tokeninit() 和 tokeninitstata() 是两种替代方案。除非您正在编写相当复杂的函数，否则通常不需要 tokeninitstata()。

无论使用哪个函数，请编写

```
r = tokeninit(...)
```

或

```
r = tokeninitstata()
```

如果声明 `r`，请将其声明为 transmorphic。`r` 实际上是一个包含解析环境所有详细信息的结构，但这被故意对您隐藏，以免您意外修改环境。

tokeninit() 最多允许五个参数：

```
r = tokeninit(wchars, pchars, qchars, allownum, allowhex)
```

您可以省略末尾的参数。如果省略，参数的默认值为

- allowhex = 0
- allownum = 0
- qchars = ( "" , "" )
- pchars = ( "" )
- wchars = " "

## 注意

- 1. 关于 wchars：
  - a. `wchars` 是一个字符串标量。空白字符在字符串中一个接一个出现。字符出现的顺序无关紧要。
  - b. 将 `wchars` 指定为 " " 以将空格视为空白。
  - c. 将 `wchars` 指定为 ""+char(9) 以将空格和 `tab` 视为空白。仅当要解析的字符串从文件中获取时，包含 `tab` 是必要的；从 Stata 获得的字符串已删除 `tab` 字符。
  - d. 任何字符都可以被视为空白字符，包括字母。
  - e. 将 `wchars` 指定为 "" 以指定没有空白字符。
- 2. 关于 pchars：
  - a. `pchars` 是一个字符串行向量。向量的每个元素都是一个单独的解析字符。指定解析字符的顺序无关紧要。
  - b. 将 `pchars` 指定为 ("+", "-") 以使 + 和 - 成为解析字符。
  - c. 解析字符可以是字符组合，例如 ++ 或 >=。字符组合长度可达四个字符。
  - d. 将 `pchars` 指定为 "" 或 J(1,0,"") 以指定没有解析字符。您指定哪个都无区别，但如果您仔细考虑，会发现 J(1,0,"") 在逻辑上更一致。
- 3. 关于 qchars：
  - a. qchars 是一个字符串行向量。向量的每个元素包含先出现的开字符，后出现的闭字符。指定引号字符集的顺序无关紧要。
  - b. 将 qchars 指定为 ("""") 以使 " 成为开闭字符。
  - c. 将 qchars 指定为 ("""", "(")") 以使 "" 和 "()" 成为引号字符。
  - d. 单个引号字符长度可达两个字符。
  - e. 将 qchars 指定为 "" 或 J(1,0,"") 以指定没有引号字符。

## tokenget()

在 tokeninit() 或 tokeninitstata() 之后，初始化尚未完成。您必须使用 tokenset(s) 来指定要解析的字符串标量。您对一行使用 tokenset()，对其进行解析，如果还有更多行，则再次使用 tokenset() 并重复该过程。通常您只需要解析一行。也许您希望编写一个程序来解析 Stata ado 文件中复杂选项的参数。结构如下

```
program ...
    ...
    syntax ..., [ ... Myoption(string) ...]
    mata: parseoption(""myoption"")
    ...
end

mata:
void parseoption(string scalar option)
{
    transmorphic t
    t = tokeninit(...)
    tokenset(t, option)
    ...
}
end
```

## 注意

- 1. 当您使用 tokenset(s) 时，s 的内容不会被存储。相反，会存储对 s 的指针。这种方法节省了内存和时间，但这意味着如果您在设置后更改 s，将更改 token*() 函数的后续行为。
- 2. 仅更改 s 不足以重新开始解析。如果您更改 s，必须再次使用 tokenset(s)。

## tokengetall()

处理标记有两种替代方案。您可以使用 tokengetall() 将整行解析为包含所有单独标记的行向量。

```
tokens = tokengetall(r)
```

或者，您可以使用 tokenget() 一次处理一个标记，这将在下一节中讨论。

使用 tokengetall() 时，tokens[1] 将是第一个标记，tokens[2] 是第二个标记，依此类推。总共有 cols(tokens) 个标记。如果行为空或仅包含空白字符，则 cols(tokens) 将为 0。

## tokenget()、tokenpeek() 和 tokenrest()

tokenget() 一次返回一个标记，并在到达行尾时返回 ""。

处理行中所有标记的基本循环是

```
while((token = tokenget()) != "") {
    ...
}
```

tokenpeek() 允许您在不实际获取的情况下向前查看下一个标记，因此返回的内容将在下一次调用 tokenget() 时再次返回。tokenpeek() 仅适用于在 tokenget() 之后获取下一个标记。连续两次调用 tokenpeek() 不会返回接下来的两个标记；它会返回两次相同的下一个标记。要获取接下来的两个标记，请编写

```
...
current = tokenget()    // get the current token
i2 = i                  // copy parse environment
next_1 = tokenget(2)    // peek at next token
next_1 = tokenget(2)    // peek at token after that
...
current = tokenget()    // get next token
```

如果声明 i2，请将其声明为 transmorphic。

tokenrest() 返回 tokenset() 字符串的未解析部分。假设您刚刚使用 tokenget() 获取了第一个标记。tokenrest() 将返回第一个标记之后的原始字符串的其余部分，未解析。tokenrest(r) 返回 substr(original_string, tokenoffset(r), .)。

## tokenoffset()

tokenoffset() 仅在使用 tokenget() 而非 tokengetall() 编程风格时才有用。假设您要 tokenget() 的原始字符串是 "this is an example"。在对该字符串使用 tokenget() 后，tokenoffset() 为 1：

```
this is an example
|
tokenoffset() = 1
```

获取第一个标记（假设为 "this"）后，tokenoffset() 为 5：

```
this is an example
|
tokenoffset() = 5
```



tokenoffset() 始终位于上一个已解析字符之后的第一个字符上。

tokenoffset() 的语法为

tokenoffset()

和

tokenoffset( i, newoffset)

第一个返回当前偏移量值。第二个重新设置解析器在字符串中的位置。

### tokenwchars()、tokenpchars() 和 tokenqchars()

tokenwchars()、tokenpchars() 和 tokenqchars() 允许重新设置当前的 wchars、pchars 和 qchars。与 tokenoffset() 类似，它们有两种语法。

只有一个参数 i 时，它们返回该设置的当前值。有两个参数 i 和 newvalue 时，它们重新设置该值。

在解析过程中重新设置是一个高级问题。这些函数中最有用的是 tokenqchars()，因为对于交互式语法，有时需要在某个解析字符（例如 /）之间切换开启和关闭，该字符在一个上下文中表示除法，在另一个上下文中表示文件分隔符。

### tokenallownum 和 tokenallowhex()

这两个函数允许获取 allownum 和 allowhex 的当前值并重新设置它们。

### 维度一致性

tokeninit(wchars, pchars, qchars, allownum, allowhex):
wchars: 1 x 1（可选）
pchars: 1 x Cp（可选）
qchars: 1 x Cq（可选）
allownum: 1 x 1（可选）
allowhex: 1 x 1（可选）
result: 可变类型

tokeninitstata():
result: 可变类型

tokenset(i, s):
t: 可变类型
s: 1 x 1
result: 无返回值

tokengetall(i):
t: 可变类型
result: 1 x k

tokenget(i), tokenpeek(i), tokenrest(i):
t: 可变类型
result: 1 x 1

```
tokenoffset(), tokenwchars(), tokenallownum(), tokenallowhex():
    t:      transmorphic
    result: 1 x 1
tokenoffset(i, newvalue), tokenwchars(i, newvalue),
tokenallownum(i, newvalue), tokenallowhex(i, newvalue):
    t:      transmorphic
    newvalue: 1 x 1
    result: void
tokenpchars(), tokenqchars():
    t:      transmorphic
    result: 1 x c
tokenpchars(i, newvalue), tokenqchars(i, newvalue):
    t:      transmorphic
    newvalue: 1 x c
    result: void
```

### 诊断

无。

### 另请参见

- [M-5] tokens() — 从字符串中获取标记
- [M-4] programming — 编程函数
- [M-4] string — 字符串操作函数

## [M-5] tokens() — 从字符串中获取标记

### 语法

```
string rowvector  tokens(string scalar s)
```

```
string rowvector  tokens(string scalar s, string scalar parsechars)
```

### 描述

tokens(s) 返回 s 的内容，拆分为单词。

tokens(s, parsechars) 根据 parsechars 将 s 的内容拆分为标记。

tokens(s) 等效于 tokens(s, " ")。

如果需要更高级的解析，请参见 [M-5] tokenget()。

### 注释

tokens() 常用于将包含一系列变量名的字符串拆分为行向量，每个元素包含一个变量名：

```
tokens("mpg weight displacement") = ("mpg", "weight", "displacement")
```

某些 Stata 接口函数要求以这种形式指定变量名。例如，st_varindex() 就有此要求；参见 [M-5] st_varindex()。如果有一个包含一个或多个变量名的字符串标量 vars，可以通过编写以下代码获取它们的变量索引：

```
indices = st_varindex(tokens(vars))
```

### 维度一致性

| | |
|---|---|
| tokens(s, parsechars): | |
| s: | 1 × 1 |
| parsechars: | 1 × 1（可选） |
| result: | 1 × w。w = s 中的单词（标记）数量 |

### 诊断

如果 s 包含 ""，tokens() 返回 J(1,0,"")。

如果 s 包含带双引号或复合双引号的内容，则会去除引号，并将该内容作为一个标记返回。例如，

```
tokens(""this "is an" example"") = ("this", "is an", "example")
```

如果 s 包含引号内容且引号不匹配，结果就好像在 s 末尾添加了适当数量的结束引号。例如，

```
tokens(""this "is an example"") = ("this", "is an example")
```

### 另请参见

- [M-5] invtokens() — 将字符串行向量连接为字符串标量
- [M-5] tokenget() — 高级解析
- [M-4] string — 字符串操作函数

## [M-5] trace() — 方阵的迹

### 语法

```
numeric scalar trace(numeric matrix A)
numeric scalar trace(numeric matrix A, numeric matrix B)
numeric scalar trace(numeric matrix A, numeric matrix B, real scalar t)
```

### 描述

trace(A) 返回 A 的对角线元素之和。如果 A 是实数，返回结果为实数；如果 A 是复数，返回结果为复数。

trace(A, B) 返回 trace(AB)，计算过程中不计算或存储 AB 的非对角线元素。如果 A 和 B 都是实数，返回结果为实数；否则为复数。

trace(A, B, t) 如果 t = 0 则返回 trace(A'B)，否则返回 trace(A'B)。如果 A 或 B 中有任一为复数，则转置理解为共轭转置。如果 A 和 B 都是实数，返回结果为实数；否则为复数。

### 注释

trace(A, B) 返回的结果与 trace(A*B) 相同，但如果不需要计算 A*B，则该方法更高效。

trace(A, B, 1) 返回的结果与 trace(A'B) 相同，但更高效。

对于实数矩阵 A 和 B。

```
trace(A') = trace(A)
trace(AB) = trace(BA)
```

对于复数矩阵，

```
trace(A') = conj(trace(A))
trace(AB) = trace(BA)
```

其中，对于复数矩阵，转置理解为共轭转置。

因此，对于实数矩阵。

| 要计算 | 代码 |
|---|---|
| trace(AB) | trace(A, B) |
| trace(A'B) | trace(A, B, 1) |
| trace(AB') | trace(A, B, 1) |
| trace(A'B') | trace(A, B) |

对于复数矩阵，

| 要计算 | 代码 |
|---|---|
| trace(AB) | trace(A, B) |
| trace(A'B) | trace(A, B, 1) |
| trace(AB') | conj(trace(A, B, 1)) |
| trace(A'B') | conj(trace(A, B)) |

第一列中的转置指共轭转置。

### 维度一致性

trace(A):
  A: n x n
  result: 1 x 1

trace(A, B):
  A: n x m
  B: m x n
  result: 1 x 1

trace(A, B, i):
  A: n x m 如果 i == 0，否则为 m x n
  B: m x n
  t: 1 x 1
  result: 1 x 1

### 诊断

如果 A 不是方阵，trace(A) 会因错误而中止。

如果矩阵不符合维度要求或其乘积不是方阵，trace(A, B) 和 trace(A, B, i) 会因错误而中止。

0 x 0 矩阵的迹为 0。

### 另请参见

- [M-4] matrix — 矩阵函数

## [M-5] _transpose() — 原地转置

### 语法

void _transpose(numeric matrix A)

### 描述

_transpose(A) 将 A 替换为 A'。编写 _transpose(A) 等效于编写 A = A'，只是执行可能稍长且使用的内存更少。当 A 为复数时，A 将被替换为其共轭转置；如果希望不共轭地转置，请参见 [M-5] transposeonly()。

### 注释

在某些计算中，你需要 A'

X = ... 使用 A' 的计算 ...

如果 A 很大，可以通过编写以下代码节省大量内存：

_transpose(A)
X = ... 使用 A 的计算 ...
_transpose(A)

### 维度一致性

_transpose(A):

输入:
A: r x c

输出:
A: c x r

### 诊断

如果 A 是视图，_transpose(A) 会因错误而中止。

### 另请参见

- [M-2] op_transpose — 共轭转置运算符
- [M-5] transposeonly() — 不共轭的转置
- [M-5] conj() — 复共轭
- [M-4] manipulation — 矩阵操作

## [M-5] transposeonly() — 不共轭的转置

### 语法

```
numeric matrix  transposeonly(numeric matrix A)
void      _transposeonly(numeric matrix A)
```

### 描述

transposeonly(A) 返回互换行和列后的 A。当 A 为实数时，transposeonly(A) 的操作与编写 A' 无法区分；参见 [M-2] op_transpose。返回的结果相同，执行时间也相同。但是，当 A 为复数时，transposeonly(A) 等效于编写 conj(A)'，但 transposeonly() 获取结果的速度更快。

_transposeonly(A) 在原地互换 A 的行和列——不使用额外内存——并将转置（但未共轭）的结果返回在 A 中。

### 注释

transposeonly() 在以编程（而非数学）意义编码时很有用。假设你有两个行向量 a 和 b，并希望将这两个向量放在一起形成矩阵 R，并将它们转换为列向量。如果 a 和 b 肯定是实数，可以直接编写

```
R = (a', b')
```

但是，如果 a 或 b 是复数，上述行不仅会改变 R 的组织方式，还会改变 R 中记录的值。解决方案是编写

```
R = (transposeonly(a), transposeonly(b))
```

上述行适用于实数或复数的 a 和 b。如果担心内存消耗，可以改为编写

```
R = (a \\ b) _transposeonly(R)
```

### 维度一致性

transposeonly(A):
A: r x c
result: c x r





._transposeonly(A):
输入:
    A: r × c
输出:
    A: c × r

### 诊断

如果 A 是视图，`._transposeonly(A)` 会中止并报错。

### 另请参见

- [M-2] op.transpose — 共轭转置算符
- [M-5] _transpose() — 原地转置
- [M-4] manipulation — 矩阵操作

## [M-5] trunc() — 取整

### 语法

- real matrix trunc(real matrix R)
- real matrix floor(real matrix R)
- real matrix ceil(real matrix R)
- real matrix round(real matrix R)
- real matrix round(real matrix R, real matrix U)

### 描述

这些函数通过向零方向移动、向下移动、向上移动或四舍五入，将非整数值转换为整数。这些函数通常用于标量参数，在这种情况下返回标量。当用于向量或矩阵时，操作逐元素执行。

- `trunc(R)` 返回 R 的整数部分。
- `floor(R)` 返回满足 i <= R 的最大整数 i。
- `ceil(R)` 返回满足 i >= R 的最小整数 i。
- `round(R)` 返回最接近 R 的整数。
- `round(R, U)` 返回以 U 为单位对 R 进行四舍五入后的值，等价于 round((R/U)):*U。
- 例如，`round(R, 2)` 返回 R 四舍五入到最接近的偶数。`round(R, .5)` 返回 R 四舍五入到最接近的 0.5 的倍数。`round(R, 1)` 返回 R 四舍五入到最接近的整数，因此等价于 `round(R)`。

### 注释

注释按以下标题呈现：

- 与 Stata 函数的关系
- 四舍五入示例

### 与 Stata 函数的关系

`trunc()` 等同于 Stata 的 `int()` 函数。

`floor()`、`ceil()` 和 `round()` 等同于同名的 Stata 函数。

### 四舍五入示例

| x | trunc(x) | floor(x) | ceil(x) | round(x) |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 |
| 1.3 | 1 | 1 | 2 | 1 |
| 1.6 | 1 | 1 | 2 | 2 |
| −1 | −1 | −1 | −1 | −1 |
| −1.3 | −1 | −2 | −1 | −1 |
| −1.6 | −1 | −2 | −1 | −2 |

### 符合性

```
trunc(R). floor(R). ceil(R):
R: r × c
result: r × c
```

```
round(R):
R: r × c
result: r × c
```

```
round(R, U):
R: r1 × c1
U: r2 × c2, R and U c-conformable
result: max(r1, r2) × max(c1, c2)
```

### 诊断

大多数 Stata 和 Mata 函数在参数包含缺失值时返回缺失值，特别是，无论参数是 .、.a、.b、...、.z 都返回 .。其逻辑是，对缺失值执行操作始终会产生相同的缺失值结果。例如，sqrt(.a) == .

然而，这些函数在传入缺失值时，会返回该特定的缺失值。因此 trunc(.a) == .a，floor(.b) == .b，ceil(.c) == .c，round(.d) == .d。

对于带有两个参数的 round()，此规则仅适用于第一个参数，且仅当第二个参数不为缺失值时。如果第二个参数为缺失值（无论是 .、.a、... 或 .z），则返回 .。

### 另请参见

- [M-4] scalar — 标量数学函数

## [M-5] uniqurows() — 获取排序后的唯一值

### 语法

transmorphic matrix  uniqurows(transmorphic matrix P)

### 描述

`uniqurows(P)` 返回包含 P 的唯一行的排序矩阵。

### 注释

: x

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 4 | 5 | 7 |
| 2 | 4 | 5 | 6 |
| 3 | 1 | 2 | 3 |
| 4 | 4 | 5 | 6 |

: uniqurows(x)

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 1 | 2 | 3 |
| 2 | 4 | 5 | 6 |
| 3 | 4 | 5 | 7 |

### 符合性

uniqurows(P)
P: r1 × c1
result: r2 × c1, r2 ≤ r1

### 诊断

在 `uniqurows(P)` 中，如果 rows(P)==0，则返回 J(0, cols(P), missingof(P))。
如果 rows(P)>0 且 cols(P)==0，则返回 J(1, 0, missingof(P))。

### 另请参见

- [M-5] sort() — 重新排序矩阵行
- [M-4] manipulation — 矩阵操作

## [M-5] unitcircle() — 包含单位圆的复向量

### 语法

```
complex colvector unitcircle(real scalar n)
```

### 描述

`unitcircle(n)` 返回一个列向量，包含在 0 ≤ θ ≤ 2π 范围内的 n 个点上的 C(cos(θ), sin(θ))。

### 符合性

unitcircle(n):
n: 1 × 1
result: n × 1

### 诊断

无。

### 另请参见

- [M-4] standard — 创建标准矩阵的函数

## [M-5] unlink() — 删除文件

### 语法

```
void unlink(real scalar filename)
real scalar _unlink(real scalar filename)
```

### 描述

如果 `filename` 存在，`unlink(filename)` 会删除它；如果 `filename` 不存在，则不执行任何操作；如果 `filename` 存在但无法删除，则中止并报错。

`_unlink(filename)` 执行相同的操作，但如果无法删除 `filename`，则不中止并报错，而是返回负错误代码。如果 `filename` 已被删除或不存在，`_unlink()` 返回 0。

### 注释

要删除目录，请参阅 [M-5] chdir() 中的 rmdir()。

### 符合性

| 项目 | 值 |
|---|---|
| unlink(filename): | |
| filename: | 1 × 1 |
| result: | void |
| _unlink(filename): | |
| filename: | 1 × 1 |
| result: | 1 × 1 |

### 诊断

当 `_unlink()` 会返回负结果时，`unlink(filename)` 会中止并报错。

如果无法删除文件，`_unlink(filename)` 返回负结果，否则返回 0。如果文件不存在，则返回 0。出现错误时，最常见的返回值为 -3602（文件名无效）或 -3621（文件为只读）。

### 另请参见

- [M-4] io — I/O 函数

## [M-5] valofexternal() — 获取外部全局变量的值

### 语法

```
transmorphic matrix  valofexternal(string scalar name)
```

### 描述

`valofexternal(name)` 返回名为 `name` 的外部全局矩阵、向量或标量的内容；如果未找到外部全局变量，则返回 J(0,0,.)。

另请参见 [M-2] 声明 中的 链接到外部全局变量。

### 注释

另请参见 [M-5] findexternal()。与 findexternal() 不同，valofexternal() 不返回指向外部全局变量的指针，而是返回外部全局变量的内容。当外部全局变量包含标量时，这很有用：

```
tol = valofexternal("tolerance")
if (tol==J(0,0,.)) tol = 1e-6
```

使用 findexternal()，一种替代方法是

```
if (p == findexternal("tolerance"))==NULL) tol = 1e-6
else tol = *p
```

出于效率考虑，非标量对象应避免使用 valofexternal()；请参见 [M-5] findexternal()。

### 符合性

valofexternal(name):
name:  1 × 1
result:  r × c  or  0 × 0 if not found

### 诊断

如果 `name` 包含无效名称，`valofexternal()` 会中止并报错。
如果 `name` 不存在，`valofexternal(name)` 返回 J(0,0,.)。

### 另请参见

- [M-5] findexternal() — 查找、创建和删除外部全局变量
- [M-4] programming — 编程函数

### 语法

numeric matrix  Vandermonde(numeric colvector x)

### 描述

`Vandermonde()` 返回 Vandermonde 矩阵，其每行包含参数的等比数列：

| 1 | x1 | x1^2 | x1^3 | ... | x1^(n-1) |
|---|---|---|---|---|---|
| 1 | x2 | x2^2 | x2^3 | ... | x2^(n-1) |
| ... | ... | ... | ... | ... | ... |
| 1 | xn | xn^2 | xn^3 | ... | xn^(n-1) |

其中 n = rows(x)。某些作者使用上述矩阵的转置。

### 注释

Vandermonde 矩阵在多项式插值中很有用。

### 符合性

Vandermonde(x):
x: n × 1
result: n × n

### 诊断

无。

亚历克西-泰奥菲尔·凡德蒙（Alexandre-Théophile Vandermonde，1735-1796）出生于巴黎。他最初的热爱是音乐（尤其是小提琴），直到35岁才转向数学。1771年和1772年的四篇论文是他全部的数学成果，尽管所有论文都包含出色的工作。他还从事实验科学和音乐理论研究，主张音乐家应尊重所有理论并信任自己训练有素的耳朵，并且忙于各种委员会和其他行政事务。凡德蒙是法国大革命的坚定支持者。他如今最著名的是凡德蒙行列式，尽管它并未出现在他的任何论文中，以及相关的矩阵。勒贝格后来推测，这种归因源于对凡德蒙记号的误读。

### 参考文献

Jones, P. S. 1976. 凡德蒙，亚历克西-泰奥菲尔。载于《科学人物传记》第13卷，C. C. Gillespie 编，第571–572页。纽约：斯克里布纳出版社。

### 另请参见

- [M-4] standard — 创建标准矩阵的函数





## [M-5] vec() — 堆叠矩阵列

### 语法

```
transmorphic colvector vec(transmorphic matrix T)
transmorphic colvector vech(transmorphic matrix T)
transmorphic matrix invvech(transmorphic colvector v)
```

### 描述

vec(T) 将 T 转换为一个列向量，将一列堆叠到下一列。

vech(T) 将方阵（通常为对称矩阵）T 转换为列向量；仅记录矩阵的下半部分。

invvech(v) 将 vech() 风格的列向量 v 转换为对称（厄米）矩阵。

### 备注

备注按以下标题呈现：

vec() 示例

vech() 和 invvech() 示例

### vec() 示例

```
: x

       1   2   3
    +-------------+
  1 |  1   2   3  |
  2 |  4   5   6  |
    +-------------+

: vec(x)
       1
    +-----+
  1 |  1  |
  2 |  4  |
  3 |  2  |
  4 |  5  |
  5 |  3  |
  6 |  6  |
    +-----+
```

### vech() 和 invvech() 示例

```
: x
[symmetric]
     1   2   3
  1  1
  2  2   4
  3  3   6   9
```

```
: v = vech(x)
: v
     1
  1  1
  2  2
  3  3
  4  4
  5  6
  6  9
```

```
: invvech(v)
[symmetric]
     1   2   3
  1  1
  2  2   4
  3  3   6   9
```

### 符合性

vec(T):
  T:      r x c
  result: r * c x 1

vech(T):
  T:      n x n
  result: ((n+1)/2) x 1

invvech(v):
  v:      ((n+1)/2) x 1
  result: n x n

### 诊断

vec(T) 不会失败。

如果 T 不是方阵，vech(T) 会中止并报错。vech() 仅记录 T 的下三角；不要求 T 是对称的。

如果 v 的行数不是 0、1、3、6、10、...，invvech(v) 会中止并报错。

### 另请参见

- [M-4] manipulation — 矩阵操作

## [M-6] Mata 常用术语表

### 描述

常用术语在此定义。

### Mata 术语表

### 参数

函数接收的值称为函数的参数。例如，在 lud(A, L, U) 中，A、L 和 U 是参数。

### 数组

数组是任何作为元素持有其他对象的索引对象。向量是一维数组的示例。向量 v 是一个数组，v[1] 是其第一个元素。矩阵是二维数组。矩阵 X 是一个数组；X[1, 1] 是其第一个元素。理论上，可以有三维、四维及更高维数组；尽管 Mata 不直接提供它们。有关 Mata 中数组的更多信息，请参见 [M-2] subscripts。

数组通常由连续整数索引，但在关联数组中，索引是没有自然顺序的字符串。关联数组可以是一维、二维或更高维。如果 A 是关联数组，则 A["first"] 可能是其元素之一。有关 Mata 中关联数组的信息，请参见 [M-5] array()。

### 二元运算符

二元运算符是作用于两个参数的运算符。在 2-3 中，减号是二元运算符，与 -9 中的减号（一元运算符）不同。

### 广义类型

如果两个矩阵中的元素均为数值、字符串或指针，则称它们具有相同的广义类型。Mata 提供两种数值类型：实数和复数。广义类型一词用于掩盖数值内部的区别，并在讨论运算符或函数时经常使用。有人可能会说，“逗号运算符可用于连接两个具有相同广义类型的矩阵的行”，其含义是可以将实数与复数连接。结果将是复数。另请参见 eltype 和 orgtype。

### c-符合性

矩阵、向量或标量 A 与矩阵、向量或标量 B 具有相同的行数和列数（它们是 p-符合性），或具有相同的行数且其中一个是向量，或具有相同的列数且其中一个是向量，或其中之一是标量，则称 A 与 B 是 c-符合性。c 代表冒号；c-符合性矩阵适合与 Mata 的 :op 运算符一起使用。A 和 B 是 c-符合性的充要条件是

| A | B |
|---|---|
| r × c | r × c |
| r × 1 | r × c |
| 1 × c | r × c |
| 1 × 1 | r × c |
| r × c | r × 1 |
| r × c | 1 × c |
| r × c | 1 × 1 |

c-符合性的思想是广义逐元素运算。考虑 C=A:#B。如果 A 和 B 具有相同的行数和列数，则 C[i,j] = [A[i,j]#B[i,j]]。现在假设 A 是列向量，B 是矩阵。则 ||Cij|| = ||Aij#Bij||；A 的每个元素应用于 B 的整行。如果 A 是行向量，A 的每个列应用于 B 的整列。如果 A 是标量，A 应用于 B 的每个元素。然后所有规则重复，A 和 B 的角色互换。有关完整定义，请参见 [M-2] op_colon。

### 类编程

参见面向对象编程。

### 冒号运算符

冒号运算符是以冒号开头的运算符，冒号表示运算符将逐元素执行。A:#B 表示逐元素乘法，而 A#B 表示矩阵乘法。冒号可以放在任何运算符前面。通常人们认为逐元素意味着 cij = aij <op> bij，但在 Mata 中，逐元素还被广义化为包括 c-符合性。有关完整定义，请参见 [M-2] op_colon。

### 列主序

矩阵存储为向量。列主序指定矩阵的向量形式是通过堆叠列创建的。例如，

```
: A 1 2
    1 1 4
    2 2 5
    3 3 6
```

在列主序中存储为

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 | 6 |

在列主序中。LAPACK 函数使用列主序。Mata 使用行主序。参见行主序。

### 列向量

参见 vector、colvector 和 rowvector。

### 复数

如果矩阵的元素是复数，则称该矩阵为复数矩阵。Complex 是 Stata 中两种数值类型之一，另一种是 real。Complex 通常用于描述矩阵的存储方式，而不是其中碰巧包含的数字类型：复数矩阵 Z 可能碰巧包含实数。另请参见 type、eltype 和 orgtype。

### 条件数

与数值问题相关的条件数是衡量该量对数字计算友好程度的指标。条件数低的问题称为良好条件问题，而条件数高的问题称为不良条件问题。

有时会报告条件数的倒数，但作者仍会不严谨地将其称为条件数。倒数条件数通常在 0 和 1 之间缩放，接近 epsilon(1) 的值表示存在问题。

### 符合性

符合性是指两个或多个矩阵之间的行和列匹配。例如，要相乘 A*B，A 的列数必须与 B 的行数相同。如果不成立，则称矩阵不可乘（不可符合）。

Mata 文档中经常提到三种符合性：p-符合性、c-符合性 和 r-符合性。

### 共轭

如果 z = a + bi，则 z 的共轭为 conj(z) = a - bi。共轭是通过反转虚部符号获得的。实数的共轭是其本身。

### 共轭转置

参见转置。

### 数据矩阵

包含 k 个变量上 n 个观测值的数据集通常存储在 n × k 矩阵中。观测值指该矩阵的一行；变量指一列。当行是观测值且列是变量时，该矩阵称为数据矩阵。

### 声明

声明指定了函数、参数和变量的 eltype 和 orgtype。在

```
real matrix myfunc(real vector A, complex scalar B)
{
    real scalar i
    ...
}
```

real matrix 是函数声明，real vector 和 complex scalar 是参数声明，real scalar i 是变量声明。real matrix 表示函数返回一个实矩阵。real vector 和 complex scalar 说明 myfunc() 期望和要求的参数类型。real scalar i 帮助 Mata 生成更高效的编译代码。

声明是可选的，因此上述内容也可以写成

```
function myfunc(A, B)
{
    ...
}
```

当你省略函数声明时，必须用 function 替代。

当你省略其他声明时，将假定为 transmorphic matrix，这是一个花哨的行话，指可以存储任何内容的矩阵。显式声明的优点是它们减少了在编码或使用函数时出错的机会，并帮助 Mata 生成更高效的代码。在交互式工作中，大多数人省略声明。

有关更多信息，请参见 [M-2] declarations。

### 缺陷矩阵

如果 n × n 矩阵没有 n 个线性无关特征向量，则称其为缺陷矩阵。

### 解引用

解引用是对指针执行的操作。指针包含内存地址，例如 0x2a41228。假设 0x2a41228 处存储着感兴趣的内容，例如等于 2 的实标量。当通过指针使用 *ptr 访问该 2 时，即称为正在解引用指针。一元 * 是解引用运算符。

### 对角矩阵

如果非对角元素为零，则矩阵为对角矩阵；如果对于 i != j 有 A[i,j] = 0，则 A 为对角矩阵。通常，对角矩阵也是方阵。某些定义要求对角矩阵也必须是方阵。





## 矩阵的对角线

矩阵的对角线是元素 \(A[i,j]\) 的集合。

## 二元运算符

二元运算符的同义词。

## 特征值和特征向量

标量 \(\lambda\) 被称为方阵 \(\mathbf{A}: n \times n\) 的特征值，如果存在非零列向量 \(\mathbf{x}: n \times 1\)（称为特征向量），使得

\(\mathbf{A}\mathbf{x} = \lambda\mathbf{x}\) (1)

方程 (1) 还可写为

\((\mathbf{A} - \lambda\mathbf{I})\mathbf{x} = 0\)

其中 \(\mathbf{I}\) 是 \(n \times n\) 单位矩阵。该 \(n\) 个齐次线性方程组的非零解存在当且仅当

\(\det(\mathbf{A} - \lambda\mathbf{I}) = 0\) (2)

关于 \(\lambda\) 的这个 \(n\) 次多项式称为 \(\mathbf{A}\) 的特征多项式或特征方程，特征值 \(\lambda\) 是其根，也称为特征根。

由 (1) 定义的特征向量也称为右特征向量，因为矩阵 \(\mathbf{A}\) 由特征向量 \(\mathbf{x}\) 右乘。参见 [M-5] eigensystem() 和左特征向量。

## 元素类型

参见 type、eltype 和 orgltype。

## epsilon(1) 等

epsilon() 是指与计算机相关的单位舍入误差，也非正式地称为机器精度。它是数字与 1 之间可能存在的最小差量。对于 IEEE 双精度变量，epsilon(1) 约为 2.22045e-16。

epsilon(x) 是实数与 x 之间可能存在的最小差量，或其近似值；参见 [M-5] epsilon()。

## exp

exp 在语法图中用于表示“此处可出现任何有效表达式”；参见 [M-2] exp。

## 外部变量

参见全局变量。

## 函数

program 和 function 这两个词混用。在 Mata 中编写的程序实际上都是函数。函数接收参数，并可选择返回结果。

Mata 包含的函数示例有 `sqrt()`、`tail()` 和 `substr()`。此类函数通常称为内置函数或库函数。

内置函数指的是实现 Mata 的 C 代码中实现的函数，而库函数指的是用 Mata 编程语言编写的函数，但许多用户混用这两个词，因为函数的实现方式不太重要。

但是，如果在使用内置函数和库函数之间有选择，内置函数通常执行速度更快，而库函数更易于使用。

但是，大多数功能以一种或另一种方式实现，你没有选择。

另请参见 *下划线函数*。

有关 Mata 提供的函数列表，请参见 [M-4] intro。

## 广义特征值

标量 λ 被称为一对 n × n 方形数值矩阵 A, B 的广义特征值，如果存在非零列向量 x: n × 1（称为广义特征向量），使得

```
Ax = λBx
```

方程 (1) 还可写为

```
(A - λB)x = 0
```

该 n 个齐次线性方程组的非零解存在当且仅当

```
det(A - λB) = 0
```

在实践中，矩阵对 (A, B) 的广义特征值问题通常表述为寻找一对标量 (w, b) 和一个非零列向量 x，使得

```
wAx = bBx
```

如果 b 不为零，标量 w/b 是一个广义特征值。

如果 b 为零或在数值上接近于零，则无穷大是一个广义特征值。如果 B 是奇异矩阵，可能出现这种情况。

计算广义特征值的 Mata 函数将它们返回在两个复向量 w 和 b 中，长度为 n。如果 b[i] == 0，则第 i 个广义特征值为无穷大，否则第 i 个广义特征值为 w[i]/b[i]。

## 全局变量

全局变量（也称为外部变量和全局外部变量）是指跨程序共享的变量，程序可以在不将变量作为参数传递的情况下访问这些变量。

交互式创建的变量是全局变量。尽管如此，程序在不进行另一步操作的情况下无法访问这些变量，并且全局变量可以在不交互式创建它们的情况下被创建。

要访问（如有必要则创建）全局外部变量，请在程序体中声明该变量：

```
function myfunction(...)
{
    external real scalar globalvar
    ...
}
```

参见 [M-2] declarations 中的“链接到外部全局变量”。

创建和访问全局变量的其他方法也存在，但推荐使用声明方法。替代方法是 crexternal()、findexternal() 和 rnexternal()，findexternal() 在 [M-5] findexternal() 中有记载，valofexternal() 在 [M-5] valofexternal() 中有记载。

## 哈希、哈希函数和哈希表

哈希是指一种用于快速查找与标识符对应的信息的技术。

标识符可以是姓名、社会安全号码、指纹或任何其他用于索引信息的内容。

哈希函数将标识符映射到整数的一个稠密子范围，返回一个多对一的映射。

这些整数称为哈希值，随后用于索引哈希表。

哈希表中选定的元素指定一个包含标识符和信息的列表。

随后在列表中搜索所需的特定标识符。

其优势在于，无需搜索一个大列表，只需在 K 个较小的列表中的一个中搜索即可。

为了使此过程快速，哈希函数必须计算迅速，并在可能观察到的标识符范围内产生大致相等的哈希值频率。

## 埃尔米特矩阵

如果矩阵 A 等于其共轭转置，则称为埃尔米特矩阵；A = A'；参见转置。

这意味着每个非对角元素 aij 必须等于 aji 的共轭，并且对角元素必须是实数。

以下矩阵是埃尔米特矩阵：

![](img/6e3621c81e2b5f6636568f99a9f7cca5_652_0.png)

定义 A = A' 与对称矩阵的定义相同，尽管通常对称一词专用于实矩阵，而埃尔米特专用于复矩阵。在本手册中，我们对两者都使用对称一词；参见对称矩阵。

## Hessenberg 分解

矩阵 A 的 Hessenberg 分解可写为

```
Q'AQ = H
```

其中 H 为上 Hessenberg 形式，如果 A 是实数则 Q 为正交矩阵，如果 A 是复数则 Q 为酉矩阵。

参见 [M-5] hessenberg()。

## Hessenberg 形式

如果矩阵 A 所有第一副对角线以下的元素均为零，则称其为上 Hessenberg 形式：对于所有 i > j + 1，A_ij = 0。

如果矩阵 A 所有第一超对角线以上的元素均为零，则称其为下 Hessenberg 形式：对于所有 j > i + 1，A_ij = 0。

## 实例和实现

实例和实现是变量的同义词，如 Mata 变量。

例如，考虑一个实标量变量 X。

也可以同样地说 X 是一个实标量的实例或一个实标量的实现。

作者以这种方式表示变量，当他们希望强调 X 并不代表所有实标量，而只是众多实标量中的一个时。

当作者希望强调类的一个实例中包含的值与另一个实例中包含的值之间的差异时，通常将实例与结构和类一起使用。

说 V 是类 C 会令人困惑，尽管人们常这么说，因为读者可能会将 C 的定义与 V 中包含的特定值混淆。

因此，严谨的作者会说 V 是类 C 的一个实例。

## istmt

istmt 是交互式语句，是在 Mata 冒号提示符下输入的语句。

## J(r, c, value)

J() 是返回一个所有元素都设置为 value 的 r × c 矩阵的函数；参见 [M-5] J()。此外，J() 在文档中常用于描述各种类型的空矩阵；参见空矩阵。

因此，文档可能会说在某些条件下，某某函数返回 J(0, 0, .)。

这另一种说法是某某函数返回一个 0 × 0 实矩阵。

当 r 或 c 为 0 时，没有元素需要用 value 填充，但即便如此，value 仍用于确定矩阵的类型。

因此，J(0, 0, 11) 指的是一个 0 × 0 复矩阵，J(0, 0, "") 指的是一个 0 × 0 字符串矩阵，J(0, 0, NULL) 指的是一个 0 × 0 指针矩阵。

在文档中，J() 不仅用于描述 0 × 0 矩阵。

有时，被描述的矩阵是 r × 0 或 0 × c。

假设函数 example(X) 应该返回一个列向量；也许它返回 X 的最后一列。

现在假设 X 是 0 × 0。

函数 example() 仍然应该返回一个列向量，因此它返回一个 0 × 1 矩阵。

这将通过指出当 X 是 0 × 0 时 example() 返回 J(0, 1, .) 来记录。




## LAPACK

LAPACK 代表线性代数软件包（Linear Algebra PACKage），是 Mata 许多线性代数功能的基础；参见 [M-1] LAPACK。

## 左特征向量

如果存在非零标量 λ，使得向量 x（n×1）是方阵 A（n×n）的左特征向量，则

```
xA − λx
```

## lval

lval 代表左侧值（left-hand-side value），定义为能够出现在等号赋值运算符左侧的属性。在 Mata 中，矩阵是 lval，因此

```
X = ...
```

是有效的。函数不是 lval；因此，你不能编写

```
substr(str1, 1, 3) = "abc"
```

lval 原本易于描述，但指针也可以是 lval。很少有人使用指针。有关完整定义，请参见 [M-2] op_assignment。

## 机器精度

参见 epsilon() 等。

## .mata 文件

按照惯例，我们将函数 function() 的 Mata 源代码存储在文件 function.mata 中；参见 [M-1] source。

## 矩阵

数据最通用的组织形式，包含 r 行和 c 列。向量、列向量、行向量和标量都是矩阵的特例。

## .mlib 库

函数的目标代码可以收集并存储在库中。事实上，大多数 Mata 函数都位于随 Stata 提供的官方库中。你可以创建自己的库。参见 [M-3] mata mlib。

## .mo 文件

函数的目标代码可以存储在 .mo 文件中，以便日后重用。参见 [M-1] how 和 [M-3] mata mosave。

## 单目运算符

一元运算符的同义词。

## NaN

NaN 代表“不是一个数字”（Not a Number），是一种特殊的计算机浮点代码，用于表示无法计算的结果。Mata（和 Stata）不使用 NaN。当出现 NaN 时，它们会被转换为 .（缺失值）。

## 范数

范数是满足以下条件的实值函数 f(x)：

```
f(0) = 0
f(x) > 0       for all x ≠ 0
f(cx) = |c|f(x)
f(x+y) ≤ f(x)+f(y)
```

当“范数”用于向量 x 时，通常指其欧几里得范数、p=2 范数或长度：即其平方元素之和的平方根。还有其他范数，常用的有 p=1（其元素绝对值之和）和 p=无穷（最大元素）。范数也可以推广到处理矩阵。参见 [M-5] norm()。

## NULL

指针的一个特殊值，表示“指向无”。如果列出包含 NULL 的指针变量的内容，地址将显示为 0x0。参见 pointer。

## 数值型

如果矩阵的元素是实数或复数，则称其为数值型；参见 type、eltype 和 orgtype。

## 目标代码

目标代码是指 Mata 从你输入的源代码生成的二进制代码。参见 [M-1] how。

## 面向对象编程

面向对象编程是一种编程概念，它将编程元素视为对象，并专注于影响这些对象的操作，而不仅仅是指令列表。面向对象编程使用类来描述对象。类很像结构体，主要区别在于类可以包含函数（称为方法）以及变量。然而，与结构体不同，类可以从其他类继承变量和函数，这在理论上使面向对象程序比非面向对象程序更易于扩展和修改。

## 观测值和变量

包含 _n_ 个观测值和 _k_ 个变量的数据集通常存储在 _n_ × _k_ 矩阵中。观测值指该矩阵的一行；变量指一列。

## 运算符

运算符是 +、-、* 等。大多数运算符是二元运算符（或称 dyadic），例如 _A_+_B_ 中的 + 和 _C_*_D_ 中的 *。二元运算符还包括逻辑运算符，例如 _E_&_F_ 中的 & 和 _G_|_H_ 中的 |（“和”和“或”）。其他运算符是一元运算符（或称 monadic），例如 !_J_ 中的 !（非）；既是一元又是二元的运算符，例如 -_K_ 中的 - 和 _L_-_M_ 中的 -。当我们说“运算符”而未指定具体是哪种时，指的是二元运算符。因此，冒号运算符实际上是冒号二元运算符。参见 [M-2] exp。

## 优化

Mata 会编译你编写的代码。编译后，Mata 会执行一个 _优化_ 步骤，其目的是使编译后的代码运行得更快。你可以关闭优化步骤——参见 [M-3] **mata 设置**——但不建议这样做。

## 组织类型

参见 _type_、_eltype_ 和 _orgtype_。

## 正交矩阵和酉矩阵

如果 _A_ 是方阵且 _A_′_A_=_I_，则称 _A_ 为正交矩阵。正交一词通常专用于实矩阵；如果矩阵是复数，则称为酉矩阵（此时转置指共轭转置）。我们对实矩阵和复矩阵都使用正交一词。如果 _A_ 是正交矩阵，则 det(_A_)=±1。

## p-符合性

如果矩阵、向量或标量 _A_ 与矩阵、向量或标量 _B_ 满足 `rows`(_A_)==`rows`(_B_) 且 `cols`(_A_)==`cols`(_B_)，则称 _A_ 与 _B_ 是 p-符合的。_p_ 代表加法（plus）；p-符合性是能够相加矩阵所需的属性之一。然而，p-符合性并不意味着矩阵类型相同。因此，(1,2,3) 与 (4,5,6) 以及 ("this","that","what") 是 p-符合的，但与 (4\5\6) 不是。

## 排列矩阵和排列向量

排列矩阵是一个 _n_ × _n_ 矩阵，它是单位矩阵的行（或列）排列。如果 _P_ 是排列矩阵，则 _P_∗_A_ 会重排 _A_ 的行，_A_∗_P_ 会重排 _A_ 的列。排列矩阵还具有 _P_<sup>-1</sup>=_P_′ 的属性。

排列向量是一个 1 × _n_ 或 _n_ × 1 向量，包含整数 1, 2, ..., _n_ 的一个排列。排列向量可以与下标配合使用，以重新排序矩阵的行或列。排列向量是记录排列矩阵的一种节省内存的方式；参见 [M-1] **排列**。

## 指针

如果矩阵的元素是指针，则称该矩阵为指针矩阵。

指针是变量的地址。假设变量 X 包含一个矩阵。另一个变量 p 可能包含 137,799,016，当且仅当 137,799,016 是 X 存储的地址时，才会说 p 指向 X。地址很少用十进制书写，因此与其说 p 包含 137,799,016，不如说 p 包含 0x836a568，这是我们用十六进制书写数字的方式。无论如何，p 包含一个数字，该数字对应另一个变量的地址。

在我们的程序中，如果我们引用 p，则指的是 p 的内容，即数字 0x836a568。单目运算符 * 被定义为“引用地址”或“解引用”；*p 表示 X。我们可以编写 Y = *p 或 Y = X，无论哪种方式，结果都相同。在我们的程序中，我们可以引用 X[i, j] 或 (*p)[i, j]，无论哪种方式，都会得到 X 的 i,j 元素。

单目运算符 & 是我们将地址放入 p 的方式。要将 X 的地址加载到 p，我们编写 p = &X。

特殊地址 0（零，以十六进制写作 0x0），也称为 NULL，是我们记录指针变量指向无的方式。指针变量包含 NULL 或包含另一个变量的有效地址。

有关指针及其用法的完整描述，请参见 [M-2] pointers。

## pragma

“（实用信息）一种标准化的注释形式，对编译器有意义。它可能在正常注释语法中使用特殊语法或特定形式。pragma 通常传递非关键信息，通常旨在帮助编译器优化程序。”参见《自由在线计算机词典》，http://www.foldoc.org/。编辑 Denis Howe。对于 Mata，请参见 [M-2] pragma。

## 秩

常用术语包括秩、行秩和列秩。矩阵 A（m × n）的行秩是 A 中线性无关行的数量。列秩定义类似，即线性无关列的数量。然而，行秩和列秩这两个术语仅用于强调；两者相等，结果简称为 A 的秩。

对于方阵 A（其中 m=n），当且仅当 rank(A)==n 时，该矩阵可逆。人们常说在这种情况下 A 是满秩，否则是秩亏。参见 [M-5] rank()。

## r-符合性

如果两个或多个矩阵、向量或标量 A、B、... 都与一个具有 max(rows(A), rows(B), ...) 行和 max(cols(A), cols(B), ...) 列的矩阵是 c-符合的，则称它们是 r-符合的。

r-符合性是 c-符合性的一种更宽松形式，因为如果两个矩阵是 c-符合的，则它们是 r-符合的，但反之不成立。例如，A: 1 × 3 和 B: 3 × 1 是 r-符合的，但不是 c-符合的。此外，c-符合性仅针对一对矩阵定义；r-符合性可以应用于一组矩阵。




R-符合性通常是那些本应自然地预期需要标量的函数的参数所要求的。有关示例，请参见 [M-5] normal() 中的 R-符合性。

## 实型

如果矩阵的所有元素均为实数且存储为实数矩阵，则称该矩阵为实数矩阵。实数是 Mata 中的两种数值类型之一，另一种是复数。另请参见 type、eltype 和 orgtype。

## 行主序

矩阵存储为向量。行主序指定矩阵的向量形式是通过堆叠行创建的。例如，

```
: A
      1  2  3
    1  1  2  3
    2  4  5  6
```

存储为

```
      1  2  3  4  5  6
    1  1  2  3  4  5  6
```

采用行主序。Mata 使用行主序。LAPACK 函数使用列主序。另请参见列主序。

## 行向量

另请参见 vector、colvector 和 rowvector。

## 标量

具有一行一列的矩阵的特例。标量可以替代任何需要矩阵、向量、列向量或行向量的位置，但反之则不行。

## Schur 分解

矩阵 A 的 Schur 分解可写为

```
Q'AQ = T
```

其中 T 为 Schur 形式，Q（Schur 向量矩阵）在 A 为实数时为正交矩阵，在 A 为复数时为酉矩阵。另请参见 [M-5] schurd()。

## Schur 形式

如果实矩阵是由 1 × 1 和 2 × 2 对角块组成的分块上三角矩阵，则称其为 Schur 形式。每个 2 × 2 对角块具有相等的对角元素和异号的非对角元素。实特征值位于对角线上，复特征值可从 2 × 2 对角块中得到。

如果复方阵是上三角矩阵且特征值位于对角线上，则称其为 Schur 形式。

## 源代码

源代码是指输入到 Mata 中以定义函数的人类可读代码。源代码被编译为目标代码，目标代码是二进制形式。另请参见 [M-1] how。

## 方阵

如果矩阵的行数和列数相同，则称其为方阵。3 × 3 矩阵是方阵；3 × 4 矩阵不是。

## 字符串

如果矩阵的元素是字符串（文本），则称其为字符串矩阵；另请参见 type、eltype 和 orgtype。在 Mata 中，字符串可以是文本或二进制，长度可达 2,147,483,647 个字符（字节）。

## 结构

结构是一种 eltype，表示一组在同一名称下绑定在一起的变量。struct mystruct 可能如下所示

```
struct mystruct {
        real scalar   n1, n2
        real matrix   X
}
```

如果变量 a 被声明为 struct mystruct 标量，则标量 a 包含三个部分：两个实标量和一个实矩阵。这些部分分别称为 a.n1、a.n2 和 a.X。如果变量 b 也被声明为 struct mystruct 标量，它也将包含三个部分，即 b.n1、b.n2 和 b.X。结构的优势在于可以将其作为一个整体引用。你可以编写 a.n1=b.n1 来复制一个部分，或者如果你想复制所有三个部分，可以编写 a=b。在所有方面，a 和 b 都是变量。例如，你可以将 a 传递给子程序，这相当于传递所有三个值。

结构变量通常是标量，但不限于此。如果 A 是 struct mystruct 矩阵，则 A 的每个元素将包含三个部分，并且可以引用，例如，A[2,3].n1、A[2,3].n2 和 A[2,3].X，甚至可以引用 A[2,3].X[3,2]。

另请参见 [M-2] struct。

## 下标

下标是引用矩阵元素甚至子矩阵的方式。

Mata 提供两种下标，称为列表下标和范围下标。

在列表下标中，A[2,3] 引用 A 的 (2,3) 元素。A[(2\3), (4,6)] 引用由 A 的第二行和第三行、第四列和第六列组成的子矩阵。

在范围下标中，A[1,2|3] 也引用 A 的 (2,3) 元素。A[1,2|3,4,6] 引用从 (2,3) 元素开始到 (4,6) 元素结束的子矩阵。

有关更多信息，请参见 [M-2] subscripts。

## 对称矩阵

如果 A = A'，则称矩阵 A 为对称矩阵。对称一词通常专用于实矩阵，在这种情况下，对称矩阵是满足 a_ij = a_ji 的方阵。

如果 A = A'，则称矩阵 A 为厄米特矩阵，其中转置运算符理解为共轭转置运算符，另请参见厄米特矩阵。在 Mata 中，' 运算符是共轭转置运算符，因此，在本手册中，我们将使用对称一词既指代实对称矩阵，也指代复厄米特矩阵。

有时，你会看到我们在对称一词后跟一个括号内的 Hermitian，例如，“结果矩阵是对称（厄米特）的”。这仅用于强调。

对称（厄米特）矩阵的逆矩阵也是对称（厄米特）的。

## 对称地

“对称地”是我们创造的一个词，用于指代相应非对角元素相等的方阵，无论该矩阵是实数还是复数。对称地矩阵没有数学意义，但在数据处理和内存管理例程中，有时能够区分此类矩阵是有用的。

## 时间序列操作变量

时间序列操作变量是 Stata 的一个概念。该术语指 op.varname 组合，例如 L.gnp 表示变量 gnp 的滞后值。Mata 的 [M-5] st_data() 函数处理时间序列操作变量的方式与处理其他变量相同，但许多其他 Stata 接口函数不允许 op.varname 组合。在这些情况下，必须使用 [M-5] st_revar()。

## 回溯日志

当函数失败——无论是由于编程错误还是使用不当——时，它会生成一个回溯日志：

```
: nfunction(2,3)
solve():  3200  conformability error
mysub():  - function returned error
nfunction():  - function returned error
<istmt>:  - function returned error

r(3200);
```

日志显示 solve() 检测到了问题——参数不符合性——并且 solve() 是由 mysub() 调用，mysub() 是由 nfunction() 调用，nfunction() 是由你在键盘上输入的内容调用的。

有关更多信息，请参见 [M-2] errors。

## 多态型

多态型是一种 eltype。标量、向量或矩阵可以是多态型，这表明其元素可以是实数、复数、字符串、指针甚至结构。元素都是同一类型；你只是没有说明是哪种类型。未声明的变量被假定为多态型，或者变量可以显式声明为多态型。多态型只是花哨的行话，意思是标量、向量或矩阵的元素可以是任何东西，并且从一时刻到下一时刻，标量、向量或矩阵可能会从保存一种类型的元素变为保存另一种类型的元素。

另请参见 [M-2] declarations。

## 转置

转置运算符在不同书籍中的写法各不相同，包括 '、上标 H、上标 T 和上标 H。在这里，我们使用 ' 表示法：A' 表示 A 的转置，即 A 的行和列互换。

在复分析中，转置运算符无论以何种方式书写，通常定义为共轭转置；也就是说，先互换矩阵的行和列，然后对每个元素取共轭，或者按相反顺序进行——结果没有区别。共轭仅仅是将复数的虚部符号反转；1+2i 的共轭是 1-2i。实数的共轭是它本身；2 的共轭是 2。

在 Mata 中，' 被定义为共轭转置。由于实数的共轭是它本身，当 A 为实数时，A' 是普通转置。同样，我们定义 ' 使其对字符串和指针矩阵执行普通转置。然而，对于复矩阵，' 还执行共轭。

如果你有一个复矩阵，只想对其进行转置而不对其元素取共轭，请参见 [M-5] transpose()。或者编写 conj(A')。额外的 conj() 将撤销转置运算符执行的不需要的共轭。

然而，通常你希望转置和共轭同时进行。大多数推广到复数的数学公式都是这种方式。

## 三角矩阵

三角矩阵是对角线上方所有元素均为零或对角线下方所有元素均为零的矩阵。

如果对角线上方所有元素均为零，即 A[i, j] = 0 (j > i)，则称矩阵 A 为下三角矩阵。

如果对角线下方所有元素均为零，即 A[i, j] = 0 (j < i)，则称矩阵 A 为上三角矩阵。

对角矩阵既是下三角矩阵也是上三角矩阵。这值得一提，因为任何适用于三角矩阵的函数也适用于对角矩阵。

三角矩阵通常是方阵。

三角矩阵的逆矩阵是三角矩阵。三角矩阵的行列式是对角元素的乘积。三角矩阵的特征值是对角元素。





## type、eltype 和 orgtype

矩阵（或向量或标量）的类型正式定义为该矩阵的 eltype 和 orgtype，依次列出——例如 real vector——但也可以仅指其中之一——例如 eltype real 或 orgtype vector。

eltype 指的是元素的类型。eltypes 包括

| real | 例如 1、2、3.4 这样的数字 |
| complex | 例如 1+2i、3+0i 这样的数字 |
| string | 例如 "bill" 这样的字符串 |
| pointer | 例如 kvarname 这样的指针 |
| struct | 结构 |
| numeric | 指 real 或 complex |
| transmorphic | 指上述任意一种 |

orgtype 指的是组织类型。orgtype 指定元素的组织方式。orgtypes 包括

| matrix | 二维数组 |
| vector | 一维数组 |
| colvector | 一维列数组 |
| rowvector | 一维行数组 |
| scalar | 单个项目 |

完全指定的类型是元素类型和组织类型的组合，例如 real vector。

## 一元运算符

一元运算符是作用于一个参数的运算符。在 -2 中，减号是一元运算符。在 !(a==b | a==c) 中，! 是一元运算符。

## 下划线函数

名称以下划线开头的函数称为下划线函数，当存在下划线函数时，通常也存在不带下划线前缀的函数。在这些情况下，该函数通常是通过下划线函数实现的，而下划线函数更难使用，但速度更快或提供更大的控制权。通常，区别在于错误的处理方式。

例如，函数 fopen() 打开一个文件。如果文件不存在，您的程序执行将被中止。函数 _fopen() 做同样的事情，但如果无法打开文件，它将返回一个指示失败的特殊值，并且由您的程序负责检查该指示并采取适当操作。当文件可能不存在时，这很有用，如果文件不存在，您会希望停止，而使用 fopen() 将允许您编写更少的代码。

## 单位矩阵

另见正交矩阵。

## 变量

在程序中，存储值（a、b、c、...、x、y、z）的实体称为变量。变量的名称长度为 1 到 32 个字符。严格来说：变量是一个容器；它包含矩阵、向量或标量，并通过其变量名或包含指向它的指针的另一个变量来引用。

此外，variable 有时也用于指代数据矩阵的列；另见数据矩阵。

## 向量、列向量和行向量

具有一行或一列的矩阵的特例。在需要矩阵的任何地方都可以用向量代替。但是，矩阵不能代替向量。

列向量是具有一列的向量。

行向量是具有一行的向量。

向量要么是行向量，要么是列向量，但不指定是哪一种。

## 视图

视图是一种特殊的矩阵类型，看起来像普通矩阵，但实际上矩阵中的值是当前内存中 Stata 数据集中某些或所有变量和观测值的值。其值不仅等于数据集的值；它们就是数据集的值：如果更改矩阵的一个元素，Stata 数据集中的相应变量和观测值也会更改。视图通过 st_view() 获得，且效率高；另见 [M-5] st_view()。

## 空函数

如果函数不返回任何内容，则称为空函数。例如，函数 [M-5] printf() 是一个空函数：它打印结果，但不返回任何内容，例如 [M-5] sqrt() 那样返回。编写 x = printf("hi there") 没有任何意义，但编写 x = sqrt(2) 完全合乎逻辑。

## 空矩阵

如果矩阵是 0 × 0、r × 0 或 0 × c，则称为空矩阵；另见 [M-2] void。

## 另见

- [M-0] intro — Mata 手册简介
- [M-1] intro — 简介和建议

## 主题和作者索引

这是 Mata 参考手册的主题和作者索引。对 Mata 以外主题感兴趣的读者应参阅快速参考和索引中的综合主题索引（以及综合作者索引）。

## A

- abbrev() 函数, [M-5] abbrev()
- abs() 函数, [M-5] abs()
- acos() 函数, [M-5] sin()
- acosh() 函数, [M-5] sin()
- adjustment, [M-2] op_arith, [M-2] op_colon
- adjoin matrix, [M-2] op_transpose, [M-5] conj()
- adjugate matrix, [M-2] op_transpose, [M-5] conj()
- ado-files, [M-1] ado
- ado-path, [M-1] adosubdir1
- advice, [M-5] whatsnew()
- alias() 函数, [M-5] all()
- all() 函数, [M-5] all()
- alloc() 函数, [M-5] alloc()
- Anderson, E., [M-1] LAPACK, [M-5] lapack()
- any() 函数, [M-5] all()
- anyof() 函数, [M-5] all()
- arg() 函数, [M-5] sin()
- argmax() 函数, [M-5] arg()
- argmin() 函数, [M-5] arg()
- arguments
  - program, [M-2] declarations, [M-6] Glossary
  - values returned in, [M-1] returncodes
  - varying number, [M-2] op_arith, [M-5] args()
- arithmetic operators, [M-2] op_arith
- array()
- array(), [M-6] Glossary, [M-5] array()
- asarray() 函数, [M-5] array()
- asarray() contains() 函数, [M-5] asarray()
- asarray_contents() 函数, [M-5] asarray()
- asarray_create() 函数, [M-5] asarray()
- asarray_elements() 函数, [M-5] asarray()
- asarray_eltype() 函数, [M-5] asarray()
- asarray_filt() 函数, [M-5] asarray()
- asarray_key() 函数, [M-5] asarray()
- asarray_keys() 函数, [M-5] asarray()
- asarray_list() 函数, [M-5] asarray()
- asarray_next() 函数, [M-5] asarray()
- asarray_notfound() 函数, [M-5] asarray()
- asarray_remove() 函数, [M-5] asarray()
- ASCII codes, [M-5] ascii()
- ascii() 函数, [M-5] ascii()
- asin() 函数, [M-5] sin()
- asinh() 函数, [M-5] sin()
- assert() 函数, [M-5] assert()
- assert_eq() 函数, [M-5] assert()
- assertion operator, [M-2] op_assignment
- associative arrays, [M-5] array()
- atan() 函数, [M-5] sin()
- atan2() 函数, [M-5] sin()
- atanh() 函数, [M-5] sin()

## B

- Bai, Z., [M-1] LAPACK, [M-5] lapack()
- Barbin, E., [M-5] cholesky()
- base conversion, [M-5] inbase()
- Baum, C. F., [M-1] intro
- Bayesian analysis, [M-5] intro
- Berndt, E. K., [M-5] optimize()
- Berndt–Hall–Hall–Hausman method, [M-5] moptimize(), [M-5] optimize()
- beta function, [M-5] normal()
- betaden() 函数, [M-5] normal()
- binary I/O, [M-6] Glossary
- binomial() 函数, [M-5] normal()
- binomialp() 函数, [M-5] normal()
- binomialtail() 函数, [M-5] normal()
- binomialtail() 函数, [M-5] normal()
- binormal() 函数, [M-5] normal()
- Bishop, C., [M-1] LAPACK, [M-5] lapack()
- block diagonal matrix, [M-5] lapack()
- block diagonal matrix, [M-5] blocking()
- blockdiag() 函数, [M-5] blockdiag()
- bfof() 函数, [M-5] date()
- Broyden, J., [M-5] cholesky()
- break, [M-2] break
- break key processing, [M-5] setbreakintr()
- breakpoint, [M-6] Glossary
- breakpoint() 函数, [M-5] setbreakintr()
- breaktype() 函数, [M-5] setbreakintr()
- Broyden–Fletcher–Goldfarb–Shanno method, [M-5] moptimize(), [M-5] optimize()
- bsubfactorial() 函数, [M-5] factorial()
- bsubfactorial() 函数, [M-5] bufio()
- bsuborder() 函数, [M-5] bufio()
- buffered I/O, [M-5] bufio()
- bufget() 函数, [M-5] bufio()
- bufio() 函数, [M-5] bufio()
- bufset() 函数, [M-5] bufio()
- bufsetindexvalue() 函数, [M-5] bufio()
- bufput() 函数, [M-5] bufio()
- bytes() 函数, [M-5] date()
- byteorder() 函数, [M-5] byteorder()

## C

- C() 函数, [M-5] C()
- c() 函数, [M-5] c()
- callersversion() 函数, [M-5] callersversion()
- cat() 函数, [M-5] cat()
- c-conformability, [M-2] op_colon, [M-6] Glossary
- Gdms() 函数, [M-5] date()
- ceil() 函数, [M-5] trunc()
- Cholesky decomposition, [M-5] cholesky()
- Cholesky decomposition, [M-5] cholesky()
- char() 函数, [M-5] ascii()





- 特征根, [M-5] eigensystem()
- _chardt() 函数, [M-5] chardt()
- chideg() 函数, [M-5] chideg()
- chi2() 函数, [M-5] chi2()
- chi2tail() 函数, [M-5] chi2tail()
- chns() 函数, [M-5] chns()
- Choi, M.-D., [M-5] Hilbert
- Cholesky A=L... [M-5] cholesky()
- Cholesky 分解, [M-5] cholesky()
- _cholesky() 函数, [M-5] cholesky()
- cholesky() 函数, [M-5] cholesky()
- _cholinv() 函数, [M-5] cholinv()
- cholinv() 函数, [M-5] cholinv()
- cholsolve() 函数, [M-5] cholsolve()
- 类, [M-2] class
- 类, 保存, [M-6] Glossary
- classify() 函数, [M-5] class
- 清除, [M-3] mata clear
- clock() 函数, [M-5] date()
- clock() 函数, [M-5] date()
- c(log) 函数, [M-5] log()
- c(log) 函数, [M-5] log()
- c(old) 函数, [M-5] do()
- c(old) 函数, [M-5] do()
- c(old) 函数, [M-5] date()
- c(old) 函数, [M-5] date()
- _collate() 函数, [M-5] sort()
- colmax() 函数, [M-5] minmax()
- colmissing() 函数, [M-5] minmax()
- colmin() 函数, [M-5] minmax()
- colminmax() 函数, [M-5] minmax()
- colmissing() 函数, [M-5] missing()
- colmissing() 函数, [M-5] missing()
- colnonmissing() 函数, [M-5] missing()
- 冒号运算符, [M-2] op_colon, [M-6] Glossary
- colsc() 函数, [M-5] row()
- colsof() 函数, [M-5] matelib()
- colshape() 函数, [M-5] rowshape()
- colsum() 函数, [M-5] sum()
- 列连接运算符, [M-2] op_join
- 矩阵列, 选择, [M-5] select()
- 列优先顺序, [M-6] Glossary
- columns() 函数, [M-5] columns(), [M-6] Glossary
- 组合函数, [M-5] combinatorial() 函数, [M-5] comb()
- 注释, [M-2] comments
- 交换矩阵, [M-5] knmatrix()
- 复数, [M-2] declarations, [M-6] Glossary
- conj() 函数, [M-5] conj()
- 条件数, [M-5] cond(), [M-6] Glossary
- 条件数, 行和列, [M-5] ...
- 一致性, [M-2] void, [M-6] Glossary, 另请参见 c-conformability, p-conformability, 和 r-conformability
- _cond() 函数, [M-5] cond()
- conj() 函数, [M-5] conj()
- 共轭, [M-5] conj(), [M-6] Glossary
- 共轭转置, [M-2] op_transpose, [M-5] conj(), [M-6] Glossary
- 常量, [M-2] class
- 容器, [M-5] asarray()
- convalue() 函数, [M-5] fft()
- copysource, [M-1] source
- Corr() 函数, [M-5] fft()
- _corr() 函数, [M-5] corr()
- corr() 函数, [M-5] corr()
- corr() 函数, [M-5] corr() mean(), [M-5] fft()
- correlation() 函数, [M-5] mean()
- cos() 函数, [M-5] sin()
- cosh() 函数, [M-5] sin()
- cremat() 函数, [M-5] indexexternal()
- cross() 函数, [M-5] cross()
- cross() 函数, [M-5] cross(), [M-5] crossdev(), [M-5] spcross()
- crossdev() 函数, [M-5] crossdev()
- 三次自然样条, [M-5] spline3()
- cypernuate() 函数, [M-5] cypernuate()
- cypernuatesetup() 函数, [M-5] cypernuate()

## D

- 数据矩阵, [M-5] st_data(), [M-5] st_view(), [M-6] Glossary
- 数据已更改, [M-5] st_updaten()
- date() 函数, [M-5] date()
- date() 函数, [M-5] date()
- 日期函数, [M-5] date()
- david 函数, [M-5] date()
- Davison, W. C., [M-5] optimizer()
- Davison-Fletcher-Powell 方法, [M-5] moptimize(), [M-5] optimize()
- day() 函数, [M-5] date()
- dcorr() 函数, [M-5] correlations(), [M-6] Glossary
- 分解, [M-5] cholesky(), [M-5] fullsvd(), [M-5] gessenberg(), [M-5] schurd(), [M-5] hessenberg(), [M-5] lud(), [M-5] qrd(), [M-5] schurd(), [M-5] svd()
- decrement() 函数, [M-5] fft()
- decrement() 函数, [M-5] op_increment
- 递减, [M-6] Glossary
- 删除, [M-5] unlink()
- #delimit, [M-2] semicolons
- Demmel, J., [M-1] LAPACK, [M-5] lapack()
- 密度函数, [M-5] normal()
- 导数, [M-6] Glossary
- 解引用, [M-2] ftof, [M-2] pointers
- _deriv() 函数, [M-5] deriv()
- deriv() 函数, [M-5] deriv()
- 导数, [M-5] deriv()
- deriv_init() 函数, [M-5] deriv()
- deriv_init_*() 函数, [M-5] deriv()
- deriv_query() 函数, [M-5] deriv()
- deriv_setup() 函数, [M-5] deriv()
- 描述, [M-3] mata describe
- 描述矩阵, [M-5] descriptmatrix(), [M-5] k()
- designmatrix() 函数, [M-5] designmatrix()
- destroy() 类函数, [M-2] class
- 析构函数, [M-2] class
- det() 函数, [M-5] det()
- 矩阵行列式, [M-5] det()
- detriangular() 函数, [M-5] det()
- 偏差交叉积, [M-5] crossdev(), [M-5] Glossary
- dgammapda() 函数, [M-5] normal()
- dgammapdada() 函数, [M-5] normal()
- dgammapdadd() 函数, [M-5] normal()
- dgammapdrd() 函数, [M-5] normal()
- dgammapdrdd() 函数, [M-5] normal()
- dhas() 函数, [M-5] date()
- _dlag() 函数, [M-5] dlag()
- dlag() 函数, [M-5] dlag()
- diag() 函数, [M-5] diag()
- diagcnt() 函数, [M-5] diagcnt()
- diagonal() [M-5] diagonal(), [M-6] Glossary
- diagonal() 函数, [M-5] diagonal()
- 对角矩阵, [M-5] diag(), [M-5] diag(), [M-5] Glossary, [M-5] ediagonal(), [M-6] Glossary
- 字典, [M-5] asarray()
- 微分, [M-5] deriv()
- dgamma() 函数, [M-5] factorial()
- dir() 函数, [M-5] dir()
- 目录 [M-5] chdir(), [M-5] dir(), [M-5] mkdir()
- direxists() 函数, [M-5] direxists()
- direxternal() 函数, [M-5] direxternal()
- 显示
  - 作为错误, [M-5] display(), [M-5] errprintf()
  - 作为文本, 作为结果, 等等, [M-5] display()
- display() 函数, [M-5] display()
- display(format) 函数, [M-5] display()
- displayflush() 函数, [M-5] displayflush()
- displayfunctions() 函数, [M-5] normal()
- 除法, [M-2] op_arith, [M-2] op_colon
- Matrix() 函数, [M-5] Dmatrix
- do ... while, [M-2] do, [M-2] continue, [M-2] break
- doc() 函数, [M-5] date()
- doc*() 函数, [M-5] date()
- docf() 函数, [M-5] date()
- dofn() 函数, [M-5] date()
- dof() 函数, [M-5] date()
- dofn() 函数, [M-5] date()
- dof() 函数, [M-5] date()
- dofn() 函数, [M-5] date()
- dof() 函数, [M-5] date()
- DoF() 函数, [M-5] date()
- DoF() J. J., [M-5] LAPACK, [M-5] lapack()
- doy() 函数, [M-5] date()
- doy() 函数, [M-5] date()
- 删除, [M-5] mata drop
- dsign() 函数, [M-5] dsign(), [M-5] sign()
- Du Croz, J., [M-1] LAPACK, [M-5] lapack()
- dunntestpost() 函数, [M-5] normal()
- 复制矩阵, [M-5] Dmatrix()
- 二元运算, [M-2] syntax, [M-6] Glossary

## E

- e() 函数, [M-5] e()
- _edmissing() 函数, [M-5] edmissing()
- edmissing() 函数, [M-5] edmissing()
- _editoin() 函数, [M-5] editoin()
- _editoin() 函数, [M-5] editoin()
- _editoint() 函数, [M-5] editoint()
- _editoint() 函数, [M-5] editoint()
- _editoinzero() 函数, [M-5] editoinzero()
- _editozero() 函数, [M-5] editozero()
- _editozero() 函数, [M-5] editozero()
- _editozerol() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- editozero() 函数, [M-5] editozero()
- _eigen() 函数, [M-5] eigensystem()
- _eigensystem() 函数, [M-5] eigensystem()
- _eigensystem() 函数, [M-5] eigensystem()
- eigenvalues() 函数, [M-5] eigensystem()
- [M-5] eigensystem() 函数, [M-5] eigensystemselect()
- eigensystemselect() 函数, [M-5] eigensystemselect()
- eigenvalues(), [M-5] eigensystem(), [M-6] Glossary
- eigenvalues() 函数, [M-5] eigensystem()
- _eigenvalues() 函数, [M-5] eigensystem()
- 特征向量, [M-5] eigensystem(), [M-6] Glossary
- 消元矩阵, [M-5] Lmatrix
- 元素类型, [M-2] declarations, [M-6] Glossary
- eLtype() 函数, [M-5] eltype
- 结束, [M-2] function
- _epolon() 函数, [M-5] epolon(), [M-6] Glossary
- _epolon() 函数, [M-5] epolon()
- equilibration(), [M-5] equilr()
- _equilr() 函数, [M-5] equilr()
- _equilrc() 函数, [M-5] equilrc()
- 错误, [M-2] errors
- error() 函数, [M-5] error()
- error() 函数, [M-5] error()
- errprintf() 函数, [M-5] errprintf()
- exit() 函数, [M-5] exit()
- exp Mata, [M-5] Glossary
- exp() 函数, [M-5] exp()
- exp() 函数, [M-5] exp()
- 幂运算, [M-5] exp, [M-5] matexpsym()
- 表达式, [M-2] exp
- 外部, [M-2] declarations
- 外部, [M-2] declarations, [M-5] indexexternal(), [M-5] indexexternal(), [M-5] direxternal(), [M-6] Glossary
- external() 函数, [M-5] external()
- 提取对角线, [M-5] diagonal(), [M-5] diag()

## F

- F() 函数, [M-5] normal()
- factorial() 函数, [M-5] factorial()





favspeed() 函数, [M-5] favspeed()

fget() 函数, [M-5] help_adv...

fget() 函数, [M-5] bufio()

fclose() 函数, [M-5] fopen()

fclose() 函数, [M-5] fopen()

Fden() 函数, [M-5] normal()

ferrortext() 函数, [M-5] ferrortext()

ff() 函数, [M-5] ftt()

fft() 函数, [M-5] fft()

fft() 函数, [M-5] fopen()

fget() 函数, [M-5] fopen()

fgetmatrix() 函数, [M-5] fopen()

fgetmatrix() 函数, [M-5] fopen()

fgeturl() 函数, [M-5] fopen()

fgeturl() 函数, [M-5] fopen()

文件处理, [M-4] to, [M-5] fcopy(), [M-5] cat(), [M-5] chdir(), [M-5] chmod(), [M-5] fileexists(), [M-5] filefind(), [M-5] fopen(), [M-5] unlink()

fileexists() 函数, [M-5] fileexists()

文件名操作, [M-5] dosubdir(), [M-5] pathname()

filename() 函数, [M-5] _allmissing()

final, [M-2] class

findexternal() 函数, [M-5] findexternal()

findfile() 函数, [M-5] findfile()

弗莱彻, R. [M-5] optimize()

浮点数, [M-5] float()

floattostr() 函数, [M-5] floatround()

floor() 函数, [M-5] trunc()

向下取整函数, [M-5] lapack()

flopout 函数, [M-5] lapack()

fwidth() 函数, [M-5] fwidth()

文件夹, 参见 directories()

fopen() 函数, [M-5] fopen()

fopen() 函数, [M-5] fopen()

for, [M-2] for, [M-2] continue, [M-2] break, [M-2] 分号

格式宽度, [M-5] fwidth()

FORTRAN, [M-2] goto, [M-5] dsig()

Fortran 转换, [M-5] ftt()

fprintf() 函数, [M-5] ftt()

fput() 函数, [M-5] fopen()

fputmatrix() 函数, [M-5] fopen()

fputmatrix() 函数, [M-5] fopen()

freadd() 函数, [M-5] fopen()

freadd() 函数, [M-5] fopen()

freadd() 函数, [M-5] ferrortext()

freadd() 函数, [M-5] ferrortext()

fseek() 函数, [M-5] fopen()

fseek() 函数, [M-5] fopen()

fstatus() 函数, [M-5] fopen()

ftell() 函数, [M-5] normal()

ftell() 函数, [M-5] fopen()

ftell() 函数, [M-5] fopen()

ftell() 函数, [M-5] ftt()

ftell() 函数, [M-5] ftt()

ftpericdialog() 函数, [M-5] ftt()

frget() 函数, [M-5] ftt()

_fruncate() 函数, [M-5] fopen()

fruncate() 函数, [M-5] fopen()

frunwrap() 函数, [M-5] ftt()

frwrap() 函数, [M-5] ftt()

fulldiag() 函数, [M-5] fullsvd()

fulsvd() 函数, [M-5] fullsvd()

fullsvd() 函数, [M-5] fullsvd()

函数, [M-2] 函数, [M-6] 术语表

参数, [M-2] 返回值, 另见 参数

命名约定, [M-1] 命名

函数, [M-4] 简介, [M-1] 简介

传递给函数, [M-2] to

下划线, [M-6] 术语表

_fwrite() 函数, [M-5] fopen()

fwrite() 函数, [M-5] fopen()

## G

gamma() 函数, [M-5] factorial()

gammaden() 函数, [M-5] normal()

gammap() 函数, [M-5] normal()

gammaln() 函数, [M-5] normal()

-geigen_lapack() 函数, [M-5] geigensystem()

-geigenselect() <la> 函数. [M-5] geigensystem()

geigensystem() 函数, [M-5] geigensystem()

-geigensystem_lapack() 函数, [M-5] geigensystem()

geigensystem() 函数, [M-5] geigensystem()

[M-5] geigensystem()

广义特征系统, [M-5] geigensystem()

广义特征值, [M-6] 术语表

广义 Hessenberg 分解, [M-5] hessenberg()

广义逆, [M-5] invsym(), [M-5] pinv(), [M-5] qrinv()

广义 Schur 分解, [M-5] gschur()

Geweke–Hajivassiliou–Keane 多元正态模拟, [M-5] gbk(), [M-5] gbkfast()

gbk() 函数, [M-5] gbk()

-gbkfast() 函数, [M-5] gbkfast()

-gbkfastderiv() 函数, [M-5] gbkfastderiv()

-gbkfastderiv() 函数, [M-5] gbkfastderiv()

-gbkfastderiv_la() 函数, [M-5] gbkfastderiv()

gbk() 函数, [M-5] gbk()

gbkfast() 函数, [M-5] gbkfast()

gbkfast_1() 函数, [M-5] gbkfast()

gbkfast_deriv() 函数, [M-5] gbkfast()

gbkfast_deriv_1() 函数, [M-5] gbkfast()

gbkfast_query_*() 函数, [M-5] gbkfast()

gbk_init() 函数, [M-5] gbk()

gbk_init_*() 函数, [M-5] gbk()

gbk_query_npts() 函数, [M-5] gbk()

格吕克, J. [M-5] optimize()

全局宏, [M-2] 宏定义, [M-5] global(), [M-5] indexexternal(), [M-5] valofexternal(), [M-6] 术语表

戈尔德法布, D. [M-5] optimize()

戈卢布, G. H. [M-5] svd()

## H

goto [M-2] goto

古尔德, W. W. [M-1] how, [M-1] 交互式. [M-2] exp, [M-2] goto, [M-2] struct. [M-2] 下标, [M-2] 语法. [M-4] io, [M-4] mata, [M-5] deriv(). [M-5] 术语表, [M-5] 术语表索引(), [M-5] inbase(), [M-5] glossary(), [M-5] st_addvar(), [M-5] st_global(), [M-5] st_local(), [M-5] st_view()

语法 [M-2] 语法

格林鲍姆, A. [M-1] LAPACK, [M-5] lapack()

格里肖, C. [M-5] haldon()

_gschurd() 函数, [M-5] gschurd()

gschurd() 函数, [M-5] gschurd()

_gschurdgroupy() 函数, [M-5] gschurd()

gschurdgroupy() 函数, [M-5] gschurd()

_gschurdgroupy_la() 函数, [M-5] gschurd()

gschurdgroupy_la() 函数, [M-5] gschurd()

_ghschurd_la() 函数, [M-5] gschurd()

吉勒莫, M. [M-5] cholesky()

哈恩, K. [M-5] moptimize()

海利, G. J. [M-5] moptimize()

halfyearly() 函数, [M-5] date()

halfyearly() 函数, [M-5] date()

霍尔, B. H. [M-5] optimize()

霍尔, R. E. [M-5] optimize()

_halton() 函数, [M-5] halton()

halton() 函数, [M-5] halton()

哈尔顿, J. H. [M-5] halton()

汉密尔顿, J. D. [M-1] LAPACK, [M-5] lapack()

汉密尔顿, S. [M-1] LAPACK, [M-5] lapack()

汉默斯利, J. M. [M-5] halton()

汉默斯利集, [M-5] halton()

汉姆斯科布, D. C. [M-5] halton()

哈希函数: [M-5] hash(), [M-6] 术语表

哈希表, [M-5] asarray(), [M-6] 术语表

hash() 函数, [M-5] hash()

哈希 [M-6] 术语表

hamming() 函数, [M-5] missing()

豪斯曼, J. A. [M-5] optimize()

帮助, [M-1] 帮助, [M-3] mata 帮助

埃尔米特, C. [M-5] issymmetric()

厄米特 [M-2] op_transpose, [M-5] conj() 矩阵, [M-5] issymmetric(), [M-5] makesymmetric(), [M-6] 术语表 转置, [M-2] op_transpose, [M-5] conj()

赫里奥, J. G. [M-5] spline()

黑塞, L. O. [M-5] moptimize()

黑森 [M-6] 术语表 分解, [M-5] hessenbergd() [M-6] 术语表 形式, [M-6] 术语表

黑森伯格, K. A. [M-5] hessenbergd()

_hessenbergd() 函数, [M-5] hessenbergd()

hessenbergd() 函数, [M-5] hessenbergd()

_hessenbergd_la() 函数, [M-5] hessenbergd()

hc() 函数, [M-5] date()

hc() 函数, [M-5] date()

隐藏保存结果, [M-5] st_global(), [M-5] st_matrix(), [M-5] st_numscalar()

希尔伯特, D. [M-5] Hilbert()

Hilbert() 函数, [M-5] Hilbert()

HILO, [M-5] bysort(), [M-5] st_global(), histogram() 函数, [M-5] st_numscalar(), [M-5] st_matrix(), [M-5] st_numscalar()

hms() 函数, [M-5] date()

hofd() 函数, [M-5] date()

hours() 函数, [M-5] date()

豪斯霍尔德, A. S. [M-5] qrd()

hqrd() 函数, [M-5] qrd()

hqrd() 函数, [M-5] qrd()

hqrdmult() 函数, [M-5] qrd()

hqrdmultq() 函数, [M-5] qrd()

hqrdmultq() 函数, [M-5] qrd()

hqrdp() 函数, [M-5] qrd()

hqrdp_la() 函数, [M-5] qrd()

hqrdp_la() 函数, [M-5] qrd()

hqrdq() 函数, [M-5] qrd()

hqrdr() 函数, [M-5] qrd()

hqrdr() 函数, [M-5] qrd()

双曲函数, [M-5] sin()

hypergeometric() 函数, [M-5] normal()

hypergeometrictrp() 函数, [M-5] normal()

invcloglog() 函数, [M-5] logit()

invdumn() 函数, [M-5] normal()

逆矩阵, [M-1] 求解器, [M-5] invsym(), [M-5] cholinv(), [M-5] luinv(), [M-5] qrinv(), [M-5] pinv(), [M-5] solve(), tol()

inv() 函数, [M-5] normal()

_invfft() 函数, [M-5] fft()

invfft() 函数, [M-5] fft()

invfft() 函数, [M-5] fft()

invsym() 函数, [M-5] normal()

invgammap() 函数, [M-5] normal()

invhuber() 函数, [M-5] Huber()

invibeta() 函数, [M-5] normal()

invtbeta() 函数, [M-5] normal()

invt() 函数, [M-5] normal()

invtail() 函数, [M-5] normal()

invnchi2() 函数, [M-5] normal()

invnormal() 函数, [M-5] normal()

invnormal() 函数, [M-5] normal()

involve() 函数, [M-5] normal()

involve() 函数, [M-5] normal()

involve() 函数, [M-5] normal()

involssmall() 函数, [M-5] normal()

_invsym() 函数, [M-5] invsym()

invsym() 函数, [M-5] invsym()

invt() 函数, [M-5] invt()

invtail() 函数, [M-5] invt()

invt() 函数, [M-5] normal()

invech() 函数, [M-5] vec()

IO 函数, [M-4] io

iscomplex() 函数, [M-5] isreal()

isdiagonal() 函数, [M-5] isdiagonal()

isfloating() 函数, [M-5] isfloat()

isreal() 函数, [M-5] isreal()

issymmetric() 函数, [M-5] issymmetric()

isrealvalues() 函数, [M-5] isrealvalues()

isstring() 函数, [M-5] isreal()

issymmetric() 函数, [M-5] issymmetric()

issymmetric() 函数, [M-5] issymmetric()

istmt(), [M-1] how, [M-6] 术语表

ivriw() 函数, [M-5] ivriw()

## J

J() 函数, [M-5] J(), [M-2] void, [M-6] 术语表

雅可比, C. G. J. [M-5] deriv()

詹姆斯, L. [M-2] op_kronecker, [M-5] deriv(), [M-5] pinv(), [M-5] pinv()

詹金斯, B. [M-5] hshj()

连接运算符, [M-2] op_join

琼斯, P. S. [M-5] Vandermonde()

若尔当, C. [M-5] svd()

_jumble() 函数, [M-5] sort()

jumble() 函数, [M-5] sort()

## K

Kmatrix() 函数, [M-5] Kmatrix()

克罗内克直积运算符, [M-2] op_kronecker

克罗内克, L. [M-2] op_kronecker

## L

LAPACK, [M-1] LAPACK, [M-5] cholesky(), [M-5] cholinv(), [M-5] cholsolve(), [M-5] eigensystem(), [M-5] eigensystemselect(), [M-5] fullsvd(), [M-5] gshessenberg(), [M-5] lapack(), [M-5] luf(), [M-5] luinv(), [M-5] lup(), [M-5] lurd(), [M-5] qrinv(), [M-5] qrsolve(), [M-5] svd(), [M-5] svd(), [M-6] 术语表

隐根, [M-5] eigensystem()

莱德曼, W. [M-5] schur()

左特征向量, [M-5] eigensystem(), [M-6] 术语表

左特征向量(), [M-5] eigensystem()

leftgeigensystem() 函数, [M-5] eigensystem()

leftgeigensystemselect() 函数, [M-5] eigensystemselect()

leftgeigensystem() 函数, [M-5] eigensystem()

leftgeigensystemselect() 函数, [M-5] eigensystemselect()

长度, [M-5] get(), [M-5] rows(), [M-5] strlen()

length() 函数, [M-5] rows()

lengths() 函数, [M-5] rows()

库, [M-1] how, [M-3] mata 库, [M-3] mata which

限制, [M-1] 限制

林巴尔, J. M. [M-5] mindouble()

列表下标, 参见 subscripts

liststruct() 函数, [M-5] liststruct()

Lmatrix() 函数, [M-5] Lmatrix()

Ln() 函数, [M-5] exp()

lnfactorial() 函数, [M-5] factorial()

lngamma() 函数, [M-5] factorial()

lnnormal() 函数, [M-5] normal()

lnnormalden() 函数, [M-5] normal()

log() 函数, [M-5] exp()

log10() 函数, [M-5] exp()

对数, [M-5] exp(), [M-5] matexpsym()

逻辑运算符, [M-2] op_logical

logical() 函数, [M-5] logit()

LOHI, [M-5] bysort()

循环, [M-2] do, [M-2] for, [M-2] while 继续, [M-2] continue 退出, [M-2] break 使用分号在, [M-2] 分号

小写, [M-5] strlower()

lowertriangle() 函数, [M-5] lowertriangle()

lowertriangle() 函数, [M-5] lowertriangle()

下三角矩阵, [M-5] lowertriangle()

LU 分解, [M-5] lu

lud() 函数, [M-5] lud()

lud() 函数, [M-5] lud()

_lud() 函数, [M-5] lud()

_lud_la() 函数, [M-5] lud()






- _luinv() 函数, [M-5] luinv()

- luinv() 函数, [M-5] luinv()

- _luinv_todo() 函数, [M-5] luinv()

- _lusolve() 函数, [M-5] lusolve()

- lusolve() 函数, [M-5] lusolve()

- _lusolve_todo() 函数, [M-5] lusolve()

- 吕克尔, H., [M-5] Dnmatrix(), [M-5] Knatrix(), [M-5] Lnmatrix()

- _lvar() [M-2] 非赋值, [M-6] 术语表

## M

- 机器精度, [M-5] epsilon(), [M-6] 术语表

- _makesymmetric() 函数, [M-5] makesymmetric()

- makesymmetric() 函数, [M-5] makesymmetric()

- makesymmetric() 函数, [M-5] makesymmetric()

- 映射, [M-5] asarray()

- Mata, [M-5] 简介

- Mata, [M-5] optimize(), [M-5] optimize()

- 马夸德, D. W., [M-5] moptimize(), [M-5] optimize()

- Mata

- 命令, [M-1] 简介

- 错误消息, [M-5] error(), 另见 traceback

- 日志

- mata, [M-3] mata clear, [M-3] mata describe, [M-3] mata [M-3] mata drop, [M-3] mata help, [M-3] mata matsize, [M-3] mata memory, [M-3] mata which, [M-3] matlist()

- mata which, [M-3] matlist()

- .mata 文件, [M-1] source, [M-3] mata mlib, [M-6] 术语表

- mata (术语表, [M-3] mata

- mata describe, [M-3] matset,

- matacache, [M-3] mata set

- matafavor, [M-3] mata set, [M-5] favorspeed()

- matalibs, [M-3] mata set

- matamof, [M-3] mata set

- matastrict, [M-3] mata set

- matastatus, [M-3] mata set

- matavex, [M-3] mata set

- matadeclare, [M-3] mata set, [M-2] 声明, [M-1] ado

- matsdescribe, [M-3] mata matsave

- _matexpym() 函数, [M-5] matexpym()

- matexpym() 函数, [M-5] matexpym()

- 数学函数, [M-4] 数学,

- 数学函数, [M-4] 数学, [M-4] 标准, [M-4] 求解器, [M-4] 求解器,

- _matlogym() 函数, [M-5] matlogym()

- matlogym() 函数, [M-5] matlogym()

- _matpowersym() 函数, [M-5] matpowersym()

- matpowersym() 函数, [M-5] matpowersym()

- 矩阵, [M-1] 简介, [M-6] 术语表 信息, [M-4] 操作, [M-4] 矩阵, [M-4] 求解器, [M-4] 标准范数, [M-5] norm()

- 矩阵, [M-2] 声明

- matsave, [M-3] mata matsave

- matsize, [M-1] 限制

- matrone, [M-3] mata matsave

- max() 函数, [M-5] minmax()

- maxdouble() 函数, [M-5] mindouble()

- 极大化, [M-5] optimize(), [M-5] optimize()

- 字符串最大长度, [M-1] 限制 矩阵大小, [M-1] 限制 最大值, [M-5] minmax()

- maxindex() 函数, [M-5] minindex()

- 麦克凯维和扎沃伊纳, [M-5] LAPACK(), [M-5] lapack()

- mdy() 函数, [M-5] date()

- mdyms() 函数, [M-5] date()

- 梅奥, R., [M-5] optimize()

- mean() 函数, [M-5] mean()

- meanvariance() 函数, [M-5] mean()

- 成员变量, [M-2] 类

- 内存, [M-1] 限制内存, [M-3] mata memory 内存利用率, [M-1] 限制, [M-3] mata memory 方法, [M-5] 类 米歇尔-普若尔, A., [M-5] chokey()

- min() 函数, [M-5] minmax()

- minbyte() 函数, [M-5] mindouble()

- minindex() 函数, [M-5] minindex()

- 极小化, [M-5] optimize(), [M-5] optimize()

- 最小值, [M-5] minindex()

- minindex() 函数, [M-5] minindex()

- minmax() 函数, [M-5] minmax()

- minutes() 函数, [M-5] date()

- missing() 函数, [M-5] missing()

- 缺失值, [M-1] 缺失值, [M-5] missing(), [M-5] missing(), [M-5] fillmissing(),

- missing() 函数, [M-5] missing()

- _mdir() 函数, [M-5] chdir()

- mkdir() 函数, [M-5] chdir()

- mldiv() 函数, [M-5] chdir()

- mldiv() 函数, [M-5] chdir()

- 所有, [M-5] 文件, [M-1] 如何, [M-3] mata describe, [M-3] mata mlib, [M-3] mata set, [M-3] mata which, [M-6] 术语表

- mat() 函数, [M-5] date()

- mat() 文件, [M-1] 如何, [M-3] matsave

- mat() 函数, [M-5] date()

- mat() 文件, [M-1] 如何, [M-3] matsave, [M-3] mata which, [M-6] 术语表

- mod() 函数, [M-5] mod()

- modulus() 函数, [M-5] mod()

- mod() 函数, [M-5] date()

- months() 函数, [M-5] date(), [M-6] 术语表

- month() 函数, [M-5] date()

- monthly() 函数, [M-5] date()

- 摩尔, E. H., [M-5] pinv()

- 穆尔-彭罗兹伪逆, [M-5] pinv()

- _optimize() 函数, [M-5] optimize()

- optimize() 函数, [M-5] optimize()

- optimize() 函数, [M-5] optimize()

- optimize() 函数, [M-5] optimize()

- _optimize_evaluate() 函数, [M-5] optimize()

- moptimize_evaluate() 函数, [M-5] optimize()

- moptimize_init() 函数, [M-5] optimize()

- moptimize_init_*() 函数, [M-5] optimize()

- moptimize_query() 函数, [M-5] optimize()

- moptimize_result_*() 函数, [M-5] moptimize()

- moptimize_util_*() 函数, [M-5] moptimize()

- more() 函数, [M-5] more()

- mssc, [M-5] mata more()

- mssc_alt() 函数, [M-5] mssc()

- mreldif() 函数, [M-5] reldif()

- mreldif_a() 函数, [M-5] reldif()

- mreldifym() 函数, [M-5] reldif()

- msohours() 函数, [M-5] date()

- msofminutes() 函数, [M-5] date()

- msofseconds() 函数, [M-5] date()

- 乘法, [M-2] op_arith, [M-2] op_colon

- 多元正态模拟器, [M-5] gmk(), [M-5] gmkint()

## N

- n:external() 函数, [M-5] findexternal()

- namelist(), [M-5] namelist()

- 命名约定, [M-1] 命名

- NaN, [M-6] 术语表

- nbadof() 函数, [M-5] normal()

- nbinomial() 函数, [M-5] normal()

- nbinomialp() 函数, [M-5] normal()

- nbinomialtail() 函数, [M-5] normal()

- nchi2() 函数, [M-5] normal()

- nchi2tail() 函数, [M-5] normal()

- nchoose() 函数, [M-5] combinatorial()

- 否定, [M-2] op_arith, [M-5] negate()

- 纳尔德, J. A., [M-5] optimize()

- 纳尔德-米德法, [M-5] moptimize(), [M-5] optimize()

- new() 类函数, [M-2] 类

- 牛顿, L., [M-5] optimize()

- 牛顿-拉夫逊法, [M-5] moptimize(), [M-5] optimize()

- nFden() 函数, [M-5] normal()

- nFtail() 函数, [M-5] normal()

- nbeta() 函数, [M-5] normal()

- nbinomial() 函数, [M-5] missing()

- norm(), [M-6] 术语表

- norm() 函数, [M-5] norm()

- normal() 函数, [M-5] normal()

- normalden() 函数, [M-5] normal()

- npnchi2() 函数, [M-5] normal()

- NULL, [M-2] 指针, [M-6] 术语表

- 数值型, [M-2] 声明, [M-6] 术语表

## O

- 目标代码, [M-1] 如何, [M-6] 术语表

- 面向对象编程, [M-2] 类, [M-6] 术语表

- 在线帮助, [M-1] 帮助, [M-3] mata help

- 运算符, [M-2] op_arith, [M-2] op_assignment, [M-2] op_colon, [M-2] op_conditional, [M-2] op_increment, [M-2] op_join, [M-2] op_kronecker, [M-2] op_logical, [M-2] op_range, [M-2] op_transpose, [M-6] 术语表

- optimize(), [M-5] mata set, [M-5] moptimize(), [M-5] optimize(), [M-6] 术语表

- _optimize() 函数, [M-5] optimize()

- optimize() 函数, [M-5] optimize()

- _optimize_evaluate() 函数, [M-5] optimize()

- optimize_evaluate() 函数, [M-5] optimize()

- optimize_init() 函数, [M-5] optimize()

- optimize_init_*() 函数, [M-5] optimize()

- optimize_query() 函数, [M-5] optimize()

- optimize_result_*() 函数, [M-5] optimize()

- order() 函数, [M-5] sort()

- orgtype(), [M-5] 声明, [M-6] 术语表

- orgtype() 函数, [M-5] eltype()

- 正交矩阵, [M-6] 术语表

## P

- panel_data(), [M-5] panelsetup()

- panelsetup() 函数, [M-5] panelsetup()

- panelsetup() 函数, [M-5] panelsetup()

- panelsetupmatrix() 函数, [M-5] panelsetup()

- panelinvsubview() 函数, [M-5] panelsetup()

- 解析, [M-5] tokenget(), [M-5] tokens()

- pathbiasuffix() 函数, [M-5] pathjoin()

- pathbasename() 函数, [M-5] pathjoin()

- pathisabs() 函数, [M-5] pathjoin()

- pathjoin() 函数, [M-5] pathjoin()

- pathrelative() 函数, [M-5] pathjoin()

- pathsplit() 函数, [M-5] pathjoin()

- pathsuffix() 函数, [M-5] pathjoin()

- pathsuffixstrip() 函数, [M-5] pathjoin()

- pathsystem() 函数, [M-5] pathjoin()

- pathvarname() 函数, [M-5] pathjoin()

- 模式匹配, [M-5] strmatch()

- p-兼容性, [M-6] 术语表

- 彭罗斯, R., [M-5] pinv()

- _perhapsqusic() 函数, [M-5] equicr()

- _perhapsqusicr() 函数, [M-5] equicr()

- _perhapsqusicr() 函数, [M-5] equicr()

- 排列矩阵和向量, [M-1] 排列, [M-5] ivorder(), [M-6] 术语表

- 排列, [M-5] permutec()

- p1() 函数, [M-5] sin()

- _piv() 函数, [M-5] pinv()

- pinv() 函数, [M-5] pinv(), [M-5] pinv()

- Poi(), [M-5] normal(), [M-5] moptimize()

- 波伊, B. P., [M-5] deriv(), [M-5] moptimize()

- 指针, [M-2] ftof, [M-2] 指针, [M-5] findexternal(), [M-6] 术语表

- poisson() 函数, [M-5] normal()


poisson() 函数，[M-5] normal()

poissonian() 函数，[M-5] normal()

poissadd() 函数，[M-5] poisson()

polyderiv() 函数，[M-5] polyeval()

polydiv() 函数，[M-5] polyeval()

polyeval() 函数，[M-5] polyeval()

polyinteg() 函数，[M-5] polyeval()

polymake() 函数，[M-5] polyeval()

polymat() 函数，[M-5] 矩阵函数

polymod() 函数，[M-5] polyeval()

polypowers() 函数，[M-5] polyeval()

polysolve() 函数，[M-5] polyeval()

polytinv() 函数，[M-5] polyeval()

Powell, M. J. D.，[M-5] optimize()

power()，[M-2] orth_arith，[M-2] op_colon，[M-6] 术语表

pragma，[M-2] pragma，[M-6] 术语表

pragma unset，[M-2] pragma

pragma unused，[M-2] pragma

print() 函数，[M-5] printf()

printf()，[M-2] 类

print()，[M-2] op_arith，[M-2] op_colon，product()，[M-2] op_arith，[M-5] cross()，[M-5] op_crossdev()，[M-5] quadcross()

编程函数，[M-4] 编程

nuc，[M-1] ado

特征值，[M-5] eigensystem()

特征向量，[M-2] 类

伪逆，[M-5] pinv()

公有，[M-2] 类

pubd() 函数，[M-5] chdir()

## Q

qf() 函数，[M-5] date()

QR 分解，[M-5] qrd()

qrd() 函数，[M-5] qrd()

qreord() 函数，[M-5] qrd()

qrsolve() 函数，[M-5] qrinv()

qrinv() 函数，[M-5] qrinv()

qrinsv() 函数，[M-5] qrinv()

qrsolve() 函数，[M-5] qrsolve()

qrsolve() 函数，[M-5] qrsolve()

quadpanel()，[M-5] sum()，[M-5] sum()

quadcon() 函数，[M-5] quadcross()，[M-5] sum()

quadcross() 函数，[M-5] sum()

quadcross() 函数，[M-5] mean()

quadcross() 函数，[M-5] quadcross()

quadcrossdev() 函数，[M-5] quadcross()

quadmeanvariance() 函数，[M-5] mean()

quadrant() 函数，[M-5] sign()

quadrowext() 函数，[M-5] sum()

quadsum() 函数，[M-5] runningsum()

quadrunningsum() 函数，[M-5] runningsum()

quadsum() 函数，[M-5] sum()

quadvariance() 函数，[M-5] mean()

quarter() 函数，[M-5] date()

quarterly() 函数，[M-5] date()

查询：[M-3] mata set

querybreakint() 函数，[M-5] setbreakint()

退出 Mata，[M-3] end

## R

随机数，[M-5] runiform()

随机变量，[M-5] runiform()

范围运算符，[M-2] op_range

下标，参见下标

向量，[M-5] range()

range() 函数，[M-5] range()

rangen() 函数，[M-5] range()

rank()，[M-5] rank()，[M-6] 术语表

rank() 函数，[M-5] rank()

Raphson, J.，[M-5] optimize()

rbernoulli() 函数，[M-5] runiform()

rbinomial() 函数，[M-5] runiform()

rchi2() 函数，[M-5] runiform()

rconformability()，[M-5] normal()，[M-6] 术语表

rdiscrete() 函数，[M-5] runiform()

Re() 函数，[M-5] Re()

real()，[M-5] Re()，[M-6] 术语表

real()，[M-5] Re()

实现，[M-6] 术语表

Reid, C.，[M-5] Hilbert()

Reinsch, C. H.，[M-5] spline3()

reldif() 函数，[M-5] reldif()

rename，[M-3] mata rename

rename()，[M-2] reswords

rename() 函数，[M-5] reswords

reorder() 函数，[M-5] svorder()

rgamma() 函数，[M-5] runiform()

rhypergeometric() 函数，[M-5] runiform()

右特征向量，[M-5] eigensystem()

rnormal() 函数，[M-5] runiform()

rnormal() 函数，[M-5] chdir()

rnormal() 函数，[M-5] findfileexternal()

rnormal() 函数，[M-5] runiform()

Robinson, A.，[M-5] Toeplitz()

多项式根，[M-5] polyeval()

round() 函数，[M-5] trunc()

roundzero() 函数，[M-5] editzero()，[M-5] editint()

行连接运算符，[M-2] op_join

矩阵行，选择，[M-5] select()

行主序，[M-6] 术语表

rowmax() 函数，[M-5] rowmax()

rowmean() 函数，[M-5] rowmean()

rowmin() 函数，[M-5] minmax()

rowmiss() 函数，[M-5] minmax()

rownmissing() 函数，[M-5] missing()

rownmissing() 函数，[M-5] missing()

rownmissing() 函数，[M-5] missing()

rowns() 函数，[M-5] row()

rowscalefactors() 函数，[M-5] equilrc()

## S

- 保存的结果。
- 清除，[M-5] st_clear()
- 隐藏或历史，[M-5] st_global()
- [M-5] st_matrix()，[M-5] st_numscalar()
- 标量，[M-2] 声明，[M-6] 术语表
- 标量函数，[M-4] 标量
- Schmidt, E.，[M-5] svd
- Schur 分解，[M-5] schurd()，[M-6] 术语表
- 形式，[M-6] 术语表
- Schur, I.，[M-5] schurd()
- schurd() 函数，[M-5] schurd()
- schurd() 函数，[M-5] schurd()
- _schurdgroup() 函数，[M-5] schurd()
- schurdgroup() 函数，[M-5] schurd()
- schurdgroup() 函数，[M-5] schurd()
- schurdla() 函数，[M-5] schurd()
- schurdla() 函数，[M-5] schurd()
- schurdla() 函数，[M-5] schurd()
- second() 函数，[M-5] date()
- select() 函数，[M-5] select()
- 分号，[M-2] 分号
- 设置，[M-5] mata set
- set() 函数，[M-5] st_setmatintr()
- setmatintr() 函数，[M-5] more()
- setmoreoff() 函数，[M-5] more()
- setmoreon() 函数，[M-5] more()
- Shanno, D. E.，[M-5] optimize()
- sign() 函数，[M-5] sign()，[M-5] sign()
- Simpson, T.，[M-5] optimize()
- sin() 函数，[M-5] sin()
- sinh() 函数，[M-5] sinh()
- size() 函数，[M-5] svd()，[M-5] svd()
- sinh() 函数，[M-5] sinh()
- size() 函数，[M-5] size()
- size() 函数，[M-5] size()
- SMCL，[M-5] 术语表
- solve()，[M-5] solvel()，[M-5] solvel()
- AX=B，[M-5] solvers()，[M-5] solvel()
- [M-5] lusolve()，[M-5] qrsolve()，
- [M-5] solvel()，[M-5] solvel()
- solvel() 函数，[M-5] solvel()
- solvelower() 函数，[M-5] solvelower()
- solvelower() 函数，[M-5] solvelower()
- solvelower() 函数，[M-5] solvelower()
- solvetolerance，[M-5] solvel_tol()
- solvetolerance，[M-5] solvel_tol()
- solveupper() 函数，[M-5] solvelower()
- solveupper() 函数，[M-5] solvelower()
- Sorensen, D.，[M-1] LAPACK，[M-5] lapack()
- _sort() 函数，[M-5] sort()
- sort() 函数，[M-5] sort()
- sorder() 函数，[M-5] sorder()
- soundex_nara() 函数，[M-5] soundex()
- 源代码，[M-1] how，[M-1] source，[M-6] 术语表
- spline3() 函数，[M-5] spline3()
- spline3eval() 函数，[M-5] spline3()
- sprint() 函数，[M-5] printf()
- sqrt() 函数，[M-5] sqrt()
- ssc() 函数，[M-5] ssc()
- 矩阵，[M-6] 术语表
- 根，[M-5] sqrt()，[M-5] cholesky()
- ss() 函数，[M-5] date()
- ssc() 函数，[M-5] date()
- _st_addobs() 函数，[M-5] st_addobs()
- st_addobs() 函数，[M-5] st_addobs()
- _st_addvar() 函数，[M-5] st_addvar()
- st_addvar() 函数，[M-5] st_addvar()
- st_alias() 函数，[M-5] st_alias()
- st_data() 函数，[M-5] st_data()
- st_data() 函数，[M-5] st_data()
- st_dir() 函数，[M-5] st_dir()
- st_dropobs() 函数，[M-5] st_dropobs()
- st_dropvar() 函数，[M-5] st_dropvar()
- st_el() 函数，[M-5] st_el()
- st_el() 函数，[M-5] st_el()
- st_global() 函数，[M-5] st_global()
- st_global() 函数，[M-5] st_global()
- st_isfmt() 函数，[M-5] st_isfmt()
- st_islabel() 函数，[M-5] st_islabel()
- st_isname() 函数，[M-5] st_isname()
- st_isnum() 函数，[M-5] st_isnum()
- st_isstr() 函数，[M-5] st_isstr()
- st_isvarfmt() 函数，[M-5] st_isvarfmt()
- st_isvarfmt() 函数，[M-5] st_isvarfmt()
- st_isvarstr() 函数，[M-5] st_isvarstr()
- st_keepobs() 函数，[M-5] st_dropobs()
- st_keepvar() 函数，[M-5] st_dropvar()
- st_keepobs() 函数，[M-5] st_dropvar()
- st_keepvar() 函数，[M-5] st_local()
- st_local() 函数，[M-5] st_local()
- st_local() 函数，[M-5] st_local()
- st_macropands() 函数，[M-5] st_macropands()
- st_matrix() 函数，[M-5] st_matrix()
- st_matrix() 函数，[M-5] st_matrix()
- st_matrix() 函数，[M-5] st_matrix()
- st_matrixcolstripe() 函数，[M-5] st_matrix()
- st_matrixrowstripe() 函数，[M-5] st_matrix()
- st_nobs() 函数，[M-5] st_nvar()
- st_numscalar() 函数，[M-5] st_numscalar()
- st_nvar() 函数，[M-5] st_nvar()
- st_ofobservations() 函数，[M-5] st_nvar()
- st_ofobservations() 函数，[M-5] st_nvar()
- st_recode() 函数，[M-5] st_recode()
- st_replacemat() 函数，[M-5] st_matrix()
- st_sclear() 函数，[M-5] st_sclear()
- st_sdata() 函数，[M-5] st_sdata()
- st_select() 函数，[M-5] st_select()
- st_select() 函数，[M-5] st_select()
- st_store() 函数，[M-5] st_store()





- st_store() 函数, [M-5] st_store()
- .st_store() 函数, [M-5] st_store()
- st_strcscalar() 函数, [M-5] st_strcscalar()
- st_subview() 函数, [M-5] st_subview()
- st_tempname() 函数, [M-5] st_tempname()
- .st_review() 函数, [M-5] st_review()
- st_estore() 函数, [M-5] st_estore()
- st_update() 函数, [M-5] st_update()
- st_varformat() 函数, [M-5] st_varformat()
- .st_varindex() 函数, [M-5] st_varindex()
- st_varlabel() 函数, [M-5] st_varlabel()
- st_varname() 函数, [M-5] st_varname()
- st_varstname() 函数, [M-5] st_varstname()
- st_vartype() 函数, [M-5] st_vartype()
- st_varwavelabel() 函数, [M-5] st_varwavelabel()
- st_view() 函数, [M-5] st_view()
- st_viewvar() 函数, [M-5] st_viewvar()
- st_vload() 函数, [M-5] st_vload()

- Stata
- c() 类结果, [M-5] st_global()
- 特性, [M-5] st_global(), [M-5] st_dir()
- c() 类结果, [M-5] st_global(), [M-5] st_dir(), [M-5] st_relop()
- 错误消息, [M-5] error
- 示例, [M-5] mata stata, [M-5] stata()
- 宏, [M-5] st_global(), [M-5] st_local(), [M-5] st_dir()
- 矩阵, [M-5] st_matrix(), [M-5] st_dir()
- op.varname, 另请参阅 Stata, 时间序列操作变量
- r() 类结果, [M-5] st_global(), [M-5] st_dir(), [M-5] st_relop()
- s() 类结果, [M-5] st_global(), [M-5] st_dir(), [M-5] st_relop()
- 标量, [M-5] st_numscalar(), [M-5] st_dir()
- 临时名称
- 文件名, [M-5] st_tempname()
- 名称, [M-5] st_tempname()
- 时间序列操作变量, [M-5] st_estreaver(), [M-6] Glossary
- 值标签, [M-5] st_varformat(), [M-5] st_vlexist()
- 变量名
- 格式, [M-5] st_varformat()
- 标签, [M-5] st_varformat()
- stata, [M-3] mata stata
- .stata() 函数, [M-5] stata()
- stata() 函数, [M-5] stata()

- Stata 标记和控制语言, [M-5] display(), [M-5] print(), [M-5] creturn()
- stataversion() 函数, [M-5] stataversion()
- 静态, [M-2] class
- 静态
- 密度函数, [M-5] normal()
- 分布函数, [M-5] normal()
- 最速下降 (上升), [M-5] optimize()
- Stewart, G. W., [M-5] svd()
- strdup() 函数, [M-5] strdup()
- strlen()
- 复制, [M-5] strdup()
- 函数, [M-4] string
- 模式匹配, [M-5] strmatch()
- 字符串, [M-2] declarations, [M-6] Glossary
- 字符串连接, [M-5] invokest()
- 字符串到矩阵, [M-5] st_recode()
- strlower() 函数, [M-5] strlower()
- strmatch() 函数, [M-5] strmatch()
- strofreal() 函数, [M-5] strofreal()
- strpos() 函数, [M-5] strpos()
- strproper() 函数, [M-5] strproper()
- strreverse() 函数, [M-5] strreverse()
- strtrim() 函数, [M-5] strtrim()
- strtonum() 函数, [M-5] strtonum()
- strtoname() 函数, [M-5] strtoname()
- strtonum() 函数, [M-5] strtonum()
- 结构体, [M-2] struct
- 结构, [M-2] struct, [M-5] liststruct(), [M-6] Glossary
- strtod() 函数, [M-5] strtod()
- stwrong() 函数, [M-2] stwrong()
- 下标
- subscript() 函数, [M-5] subscript()
- subview() 函数, [M-5] subview()
- _subviewtriangle() 函数, [M-5] subviewtriangle()
- subview() 函数, [M-5] subview()
- 下标, [M-2] subscripts, [M-6] Glossary
- _subview() 函数, [M-5] _subview()
- subview() 函数, [M-5] subview()
- 减法, [M-2] op.arith, [M-2] op.colon
- sum() 函数, [M-5] sum()
- SVD, 另请参阅奇异值分解
- .svd() 函数, [M-5] svd()
- .svd() 函数, [M-5] svd(), [M-5] fullsvd()
- _svd() 函数, [M-5] svd()
- svd() 函数, [M-5] svd()

## T

- _ssolve() 函数, [M-5] ssolve()
- _svsolve() 函数, [M-5] svsolve()
- swap() 函数, [M-5] swap()
- Sylvester, J. J., [M-5] svd()
- _symeigensystem() 函数, [M-5] eigensystem()
- _symeigensystem_select() 函数, [M-5] eigensystem_select()
- symeigensystemselect*() 函数, [M-5] eigensystem()
- _syminv() 函数, [M-5] invsym()
- symeinvvalues() 函数, [M-5] eigensystem()
- 对称矩阵, [M-5] issymmetric(), [M-5] makesymmetric(), [M-6] Glossary
- 对称地, [M-6] Glossary
- 语法, [M-2] syntax

- tan() 函数, [M-5] tan()
- tanh() 函数, [M-5] tanh()
- tdef() 函数, [M-5] tdef()
- 时间和日期, [M-5] el(), [M-5] date()
- 时间序列操作变量, [M-5] tsdata(), [M-5] tsvar(), [M-6] Glossary
- Toeplitz() 函数, [M-5] Toeplitz()
- Toeplitz, O., [M-5] Toeplitz()
- tokenget() 函数, [M-5] tokenget()
- tokenall() 函数, [M-5] tokenall()
- tokengetall() 函数, [M-5] tokengetall()
- tokeninit() 函数, [M-5] tokeninit()
- tokeninstate() 函数, [M-5] tokeninstate()
- tokenoffset() 函数, [M-5] tokenoffset()
- tokens() 函数, [M-5] tokens()
- tokenpos() 函数, [M-5] tokenpos()
- tokenschars() 函数, [M-5] tokenschars()
- tokensrest() 函数, [M-5] tokensrest()
- tokenset() 函数, [M-5] tokenset()
- tolerance() 函数, [M-5] solvel_tol()
- 容差, [M-1] tolerance
- trace() 函数, [M-5] trace()
- 矩阵迹, [M-5] trace()
- 回溯日志, [M-2] errors, [M-5] error(), [M-6] Glossary
- 转置, [M-2] declarations, [M-6] Glossary
- 转置, [M-6] Glossary, 另请参阅共轭转置
- 原地, [M-5] _transpose()
- 运算符, [M-2] op_transpose
- 不共轭, [M-5] transposenonly()
- _transpose() 函数, [M-5] _transpose()
- _transposenonly() 函数, [M-5] transposenonly()
- transposeonly() 函数, [M-5] transposeonly()
- transposeonly() 函数, [M-5] transposeonly(), [M-5] op_transpose()
- Trefethen, L. N., [M-5] svd()

- 三角矩阵, [M-5] solvelowert(), [M-6] Glossary
- trigamma() 函数, [M-5] trigamma()
- 三角函数, [M-5] sin()
- trunc() 函数, [M-5] trunc()
- 类型, [M-2] function, [M-5] normal()
- 类型, [M-2] declarations, [M-6] Glossary
- 类型, 广义, [M-6] Glossary

## U

- 一元运算符, [M-6] Glossary
- 下划线函数, [M-4] naming, [M-6] Glossary
- 均匀分布随机数, [M-5] runiform()
- 均匀分布随机变量, [M-5] runiform()
- unigrams() 函数, [M-5] unigrams()
- 未初始化, [M-6] Glossary
- unicodere() 函数, [M-5] unicodere()
- _unlink() 函数, [M-5] unlink()
- unlink() 函数, [M-5] unlink()
- unorder() 函数, [M-5] unorder()
- 大写, [M-5] strupper()
- _uppertriangular() 函数, [M-5] _uppertriangular()
- 上三角矩阵, 另请参阅三角矩阵

## V

- valofexternal() 函数, [M-5] valofexternal()
- Vandermonde, A.-T., [M-5] Vandermonde()
- Vandermonde() 函数, [M-5] Vandermonde()
- 变量, [M-2] declarations, [M-5] st_data(), [M-6] Glossary
- 变量命名约定, [M-1] naming
- variance() 函数, [M-5] variance()
- vec() 函数, [M-5] vec()
- vecdiag() 函数, [M-5] vecdiag()
- 向量, [M-2] declarations, [M-6] Glossary
- 向量范数, [M-5] norm()
- 版本, [M-2] version
- 版本控制, [M-2] version, [M-5] callersversion()
- Stata 版本, [M-5] statasversion()
- 视图, [M-5] st_view(), [M-5] st_subview(), [M-6] Glossary
- viewsource() 函数, [M-5] viewsource(), [M-6] Glossary
- viewsource, [M-1] source
- 虚拟, [M-2] class
- 空
- 函数, [M-2] declarations, [M-6] Glossary
- 矩阵, [M-2] void, [M-6] Glossary

## W

- Walker, A. J., [M-5] runiform()



警告消息，[M-2] pragma

week() 函数，[M-5] date()

weekofyear() 函数，[M-5] date()

Weiss, D. [M-5] bahttext()

Westfall, R. S., [M-5] optimize()

Welch, H. K. H., [M-5] svd()

which(), [M-3] mata which

while, [M-2] while, [M-2] continue, [M-2] break, [M-2] 分号

fmt() 的 width()，[M-5] fmtwidth()

widthof() 函数，[M-5] strtod()

wordcount()

## Y

year() 函数，[M-5] date()

yearly() 函数，[M-5] date()

yh() 函数，[M-5] date()

ylabel() 函数，[M-5] date()

ylabelopt() 函数，[M-5] date()

yf() 函数，[M-5] optimize()

yfopt() 函数，[M-5] optimize()

yv() 函数，[M-5] date()

yvopt() 函数，[M-5] date()

## MATA 矩阵编程 [M-4]-[M-6]

Stata® 适用于多种操作系统，包括 Windows®、Mac® OS X 和 Unix®。

有关 Stata 和 Stata 产品的更多信息，请联系

StataCorp LP
4905 Lakeway Drive
College Station, TX 77845
USA

电话: 979-696-4600
800-782-8272
800-STATAPC
传真: 979-696-4601
www.stata.com
service@stata.com

![](img/6e3621c81e2b5f6636568f99a9f7cca5_679_0.png)

版权所有 © 2011

![](img/6e3621c81e2b5f6636568f99a9f7cca5_679_1.png)

