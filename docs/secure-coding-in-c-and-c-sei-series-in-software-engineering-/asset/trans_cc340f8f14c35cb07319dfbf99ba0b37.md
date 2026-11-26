

扩展该值。

当表达式包含不同宽度的无符号整数操作数时，C 标准要求每个操作的结果具有其操作数中较宽者的类型（和表示范围）。只要相应的数学运算产生的结果在结果类型的可表示范围内，所得表示值即为该数学值。

当数学结果值无法在结果类型中表示时会发生什么？

## 无符号，精度丢失

仅针对无符号整数类型，C 规定该值模 2^w(type) 取余，即比结果类型所能表示的最大值大 1 的数。

假设以下声明针对 w(unsigned char) 为 8 的实现进行编译：

```
unsigned int ui = 300;
unsigned char uc = ui;
```

当 uc 被赋予 ui 中存储的值时，值 300 模 2^8 取余，即 300 - 256 = 44。

将无符号整数类型中的值转换为较窄宽度，定义明确为模较窄宽度取余。这是通过截断较大值并保留低位来实现的。如果值无法在新类型中表示，则会丢失数据。如果程序员未预料到这种可能性，可能会发生编程错误或漏洞。

任何大小的有符号和无符号整数类型之间的转换，当值无法在新类型中表示时，都可能导致数据丢失或被误解。

## 无符号转有符号

当将大无符号值转换为相同宽度的有符号类型时，C 标准规定，当起始值在新（有符号）类型中不可表示时：

- 结果是实现定义的，或
- 引发一个实现定义的信号。

至少，依赖实现定义的行为是一个移植问题，如果程序员未预料到，则可能是错误的来源。

常见的实现是不引发信号但保留位模式，因此不会丢失数据。在这种情况下，高位成为符号位。如果符号位被置位，则值的符号和大小都会改变。例如，如果无符号 int 值为 UINT_MAX - 1，如图 5.4 所示，则相应的有符号值为 -2。

![](img/306ff08bf9633cc820247ee762b7c9da_161_0.png)

图 5.4. 无符号转补码转换

从无符号类型转换为有符号类型时，可能发生类型范围错误，包括数据丢失（截断）和符号丢失（符号错误）。当大无符号整数转换为较小的有符号整数类型时，值会被截断，高位成为符号位。所得值可能为负或正，取决于截断后高位的值。如果值无法在新类型中表示，则会丢失（或误解）数据。如果程序员未预料到这种可能性，可能会发生编程错误或漏洞。

以下示例在大多数实现中会导致截断错误：

![](img/306ff08bf9633cc820247ee762b7c9da_162_0.png)

```
unsigned long int ul = ULONG_MAX;
signed char sc;
sc = (signed char)ul; /* cast eliminates warning */
```

从无符号类型转换为有符号类型时，应验证范围。例如，在从 unsigned long int 转换为 signed char 时，可以使用以下代码：

![](img/306ff08bf9633cc820247ee762b7c9da_162_1.png)

```
unsigned long int ul = ULONG_MAX;
signed char sc;
if (ul <= SCHAR_MAX) {
    sc = (signed char)ul; /* use cast to eliminate warning */
}
else {
    /* handle error condition */
}
```

表 5.8 总结了 x86-32 架构中无符号整数类型的转换。

| 来源 | 目标 | 方法 | 潜在后果 |
|---|---|---|---|
| unsigned char | signed char | 保留位模式；高位成为符号位 | 数据被误解 |
| unsigned char | short | 零扩展 | 始终安全 |
| unsigned char | long | 零扩展 | 始终安全 |
| unsigned char | unsigned short | 零扩展 | 始终安全 |
| unsigned char | unsigned long | 零扩展 | 始终安全 |
| unsigned short | signed char | 保留低序字节（8 位） | 数据丢失或被误解 |
| unsigned short | short | 保留位模式；高位成为符号位 | 数据被误解 |
| unsigned short | long | 零扩展 | 始终安全 |
| unsigned short | unsigned char | 保留低序字节（8 位） | 数据丢失或被误解 |
| unsigned long | signed char | 保留低序字节（8 位） | 数据丢失或被误解 |
| unsigned long | short | 保留低序字（16 位） | 数据丢失或被误解 |
| unsigned long | long | 保留位模式；高位成为符号位 | 数据被误解 |
| unsigned long | unsigned char | 保留低序字节（8 位） | 数据丢失 |
| unsigned long | unsigned short | 保留低序字（16 位） | 数据丢失 |

此表不包括 signed/unsigned int（在 x86-32 上与 long 大小相同）和 signed/unsigned long long。

## 来自有符号整数类型的转换

较小的有符号整数类型到较大的有符号整数类型的转换始终安全，并在补码表示中通过符号扩展值来实现。

### 有符号，精度丢失

将有符号整数类型中的值转换为较窄宽度的结果是实现定义的，或可能引发实现定义的信号。常见的实现是截断到较小的大小。在这种情况下，所得值可能为负或正，取决于截断后高位的值。如果值无法在新类型中表示，则会丢失（或误解）数据。如果程序员未预料到这种可能性，可能会发生编程错误或漏洞。

例如，对于 `int` 宽度大于 `short` 宽度的实现，以下代码具有实现定义的行为或可能引发实现定义的信号：

单击此处查看代码图像

```c
signed long int sl = LONG_MAX;
signed char sc = (signed char)sl; /* cast eliminates warning */
```

对于典型的 `sc` 被截断的实现，`sc = -1`。

从有符号类型转换为精度较低的有符号类型时，应验证范围。例如，可以使用以下代码从 `signed int` 转换为 `signed char`：

单击此处查看代码图像

```
1 signed long int sl = LONG_MAX;
2 signed char sc;
3 if ((sl < SCHAR_MIN) || (sl > SCHAR_MAX)) {
/* handle error condition */
}
else {
sc = (signed char)sl; /* use cast to eliminate warning */
}
```

从精度较高的有符号类型转换为精度较低的有符号类型，需要同时检查上界和下界。

### 有符号转无符号

当对无符号和有符号整数类型进行操作时，常规算术转换确定公共类型，其宽度至少为所涉及的最宽类型的宽度。C 要求，如果数学结果在该宽度内可表示，则生成该值。当有符号整数类型转换为无符号整数类型时，会反复加减新类型的宽度（2^N），以将结果带入可表示范围。

当有符号整数值转换为等宽或更宽的无符号整数值，且有符号整数的值不为负时，值保持不变。例如，在使用补码时，转换为更宽的整数是通过对有符号值进行符号扩展来完成的。

例如，以下代码将 `c`（一个有符号整数）的值与 `ui`（在 x86-32 上大小更大的无符号整数）的值进行比较：

单击此处查看代码图像

```
unsigned int ui = ULONG_MAX;
signed char c = -1;
if (c == ui) {
puts("Why is -1 = 4,294,967,295???");
}
```

由于整数提升，`c` 被转换为值为 `0xFFFFFFFF`（即 4,294,967,295）的 `unsigned int`。这是比较负值和无符号值时固有问题的一个很好示例。

从有符号类型转换为无符号类型时，可能发生类型范围错误，包括数据丢失（截断）和符号丢失（符号错误）。以下代码会导致符号丢失：

单击此处查看代码图像

```c
signed int si = INT_MIN;
unsigned int ui = (unsigned int)si; /* cast eliminates warning */
```

当有符号整数类型转换为等宽的无符号整数类型时，不会丢失数据，因为位模式被保留。然而，高位失去了作为符号位的功能。如果有符号整数的值不为负，则值保持不变。如果值为负，则所得无符号值将被评估为一个大的有符号整数。例如，如果有符号值为 -2，如图 5.5 所示，则相应的 unsigned int 值为 UINT_MAX - 1。

