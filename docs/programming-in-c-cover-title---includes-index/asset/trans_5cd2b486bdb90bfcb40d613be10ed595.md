

| 行号 | 程序 9-46.c | 输出窗口 |
|---|---|---|
| 1 | // Unnamed bit-fields | 编译错误 "位段必须至少包含一位" |
| 2 | #include<stdio.h> | 注释： |
| 3 | struct receiver | • 如果指定位段位数的常量表达式的值为 0，则该声明不应具有声明符 |
| 4 | { | • 如果位段有名称，则它必须至少包含 1 位 |
| 5 | unsigned int parity: 1; | • 因此，第 6 行声明模式的规范会导致编译错误 |
| 6 | unsigned int mode: 0; | • 删除声明符名称 mode 并重新编译代码 |
| 7 | unsigned int start_bits:2; | |
| 8 | int data; | |
| 9 | }; | |
| 10 | main() | |
| 11 | { | |
| 12 | // Statements... | |
| 13 | } | |

程序 9-46 | 说明若位段大小为 0，则该位段应为未命名的程序

可对位段执行的操作如下：

- 1. 引用位段：由于位段是结构体或联合体对象的一部分，它们的引用方式与其他结构体或联合体成员的引用方式相同。程序 9-47 中的代码片段说明了这一点。

| | 程序 9-47.c | 输出窗口 |
|---|---|---|
| 1 | // Referencing a bit-field | 接收器使用奇偶校验 |
| 2 | #include<stdio.h> | 接收器支持异步数据传输 |
| 3 | struct receiver | 应有 2 个起始位 |
| 4 | { | 注意： |
| 5 | unsigned int parity: 1; | • 位段的引用方式与结构体或联合体类型的其他成员的引用方式相同，即使用直接成员访问运算符或间接成员访问运算符 |
| 6 | unsigned int mode: 1; | |
| 7 | unsigned int start_bits: 2; | |
| 8 | int data; | |
| 9 | }; | |
| 10 | main() | |
| 11 | { | |
| 12 | struct receiver mobile_receiver={1,1,2,200}; | |
| 13 | if(mobile_receiver.parity==0) | |
| 14 | printf("The receiver works with even parity\n"); | |
| 15 | else | |
| 16 | printf("The receiver works with odd parity\n"); | |
| 17 | if(mobile_receiver.mode==0) | |
| 18 | printf("The receiver supports synchronous data transmission\n"); | |
| 19 | else | |
| 20 | printf("The receiver supports asynchronous data transmission\n"); | |
| 21 | | |
| 22 | printf("There should be %d start bits\n", mobile_receiver.start_bits); | |
| 23 | } | |
| 24 | } | |

程序 9-47 | 说明如何访问位段的程序

- 2. 其他操作：位段的行为类似于整数对象，可以以与整数类型对象完全相同的方式参与表达式，无论位段中有多少位。

以下操作无法对位段执行：

- 1. 位段的取地址：无法获取位段成员的地址。

一元取地址运算符不能应用于位段对象。因此，不可能拥有位段数组或位段指针。程序 9-48 中的代码片段说明了这一点。

| 行号 | 程序 9-48.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Address-of a bit-field member | 编译错误 "在函数 main() 中对位段取地址是非法的" |
| 2 | #include<stdio.h> | 注释： |
| 3 | struct receiver | • 不允许对位段成员取地址 |
| 4 | { | • 因此，第 14 行有误并导致编译错误 |
| 5 | unsigned int parity: 1; | • 注释掉第 14 行并重新执行代码，可以看到可以对包含位段的结构体对象取地址 |
| 6 | unsigned int mode: 1; | |
| 7 | unsigned int start_bits: 2; | |
| 8 | int data; | |
| 9 | }; | |
| 10 | main() | |
| 11 | { | |
| 12 | struct receiver mobile_receiver={1,1,2,200}; | |
| 13 | printf("The memory address of object mobile_receiver is %p\n",&mobile_receiver); | |
| 14 | printf("The memory address of bit-field parity is %p\n",&mobile_receiver.parity); | |
| 15 | /*Other statements... | |
| 16 | } | |

![](img/3d14756609e8eafda95ec23c7624d706_605_0.png)

- 2. 位段的 sizeof：与取地址运算符类似，无法对位段对象应用 sizeof 运算符。程序 9-49 中的代码片段说明了这一点。

| 程序 9-49.c | 输出窗口 |
| :--- | :--- |
| 1 // Size-of a bit-field member | 编译错误 "在函数 main() 中不能对位段应用 sizeof" |
| 2 #include<stdio.h> | 注释： |
| 3 struct receiver | • 不允许对位段对象应用 sizeof 运算符 |
| 4 { | • 因此，第 13 行有误并导致编译错误 |
| 5 unsigned int parity: 1; | |
| 6 unsigned int mode: 1; | |
| 7 unsigned int start_bits: 2; | |
| 8 int data; | |
| 9 }; | |
| 10 main() | |
| 11 { | |
| 12 struct receiver mobile_receiver={1,1,2,200}; | |
| 13 printf("The size of bit-field object parity is %d\n",sizeof(mobile_receiver.parity)); | |
| 14 /*Other statements... | |
| 15 } | |

![](img/3d14756609e8eafda95ec23c7624d706_605_1.png)

关于对位段应用 sizeof 运算符的重要要点如下：

- 1. 实现可以分配足够大的可寻址存储单元来容纳位段。如果剩余空间足够，结构中紧随另一个位段之后的位段应被打包到同一单元的相邻位中。如果剩余空间不足，不适合的位段是放入下一个单元还是与相邻单元重叠，由实现定义。

- 2. 未命名位段（即宽度为 0 的位段）表示不再将任何位段打包到放置前一位段（如果有）的单元中。程序 9-50 中的代码片段说明了这一点。

| 行号 | 程序 9-50.c | 输出窗口 (Turbo C 4.5) |
| :--- | :--- | :--- |
| 1 | // Size of structure having unnamed bit-field | 对象 mobile_receiver 的大小为 8 |
| 2 | #include <stdio.h> | 注释： |
| 3 | struct receiver | • 未命名位段用于对齐目的 |
| 4 | { | • 未命名位段表示不再将任何位段打包到放置前一位段的单元中 |
| 5 | unsigned int parity: 1; | • 因此，位段（即 mode 和 start_bits）被放置在位段 parity 所在单元的下一个单元中 |
| 6 | int : 0; // Unnamed bit-field | • 结构体成员 data 占用 2 字节 |
| 7 | unsigned int mode: 1; | • 因此，结构体对象 mobile_receiver 占用的总大小为 2+2=2 = 6 字节 |
| 8 | unsigned int start_bits: 2; | |
| 9 | int data; | |
| 10 | }; | |
| 11 | main() | |
| 12 | { | |
| 13 | struct receiver mobile_receiver; | |
| 14 | printf("The size of object mobile_receiver is %d\n", sizeof(mobile_receiver)); | |
| 15 | // Other statements... | |
| 16 | } | |

程序 9-50 | 说明使用未命名位段进行对齐的程序

## 9.12 总结

- 1. C 语言还提供创建新类型（称为用户定义类型）的灵活性。
- 2. 用户定义类型可以通过结构体、联合体和枚举来创建。
- 3. 与数组不同，可以使用结构体将不同类型的数据分组并在一起存储。
- 4. 结构体是在单个名称下的变量集合，提供了一种将多个相关信息片段分组在一起的便捷方式。
- 5. 结构体定义定义了一种新类型，称为结构体类型。
- 6. 结构体定义中的结构体声明列表由一个或多个变量的声明组成，可能为不同类型。
- 7. 结构体声明列表不能包含 void 类型、不完整类型或函数类型的成员。
- 8. 结构体定义不能包含其自身的实例。
- 9. 结构体定义可以包含指向其自身实例的指针。这种结构称为自引用结构体。

