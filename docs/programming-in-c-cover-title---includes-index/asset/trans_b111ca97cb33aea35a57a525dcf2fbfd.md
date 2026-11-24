

explicitly assigned a value, has a value 1 greater than the value of the enumerator that immediately precedes it. The piece of code in Program 9-37 illustrates the interpretation of this rule.

| Line | Prog 9-37.c | Output window |
|---|---|---|
| 1 | // If not explicitly specified, values to the enumeration constants are | 各种枚举常量的值为： |
| 2 | // automatically assigned | 013412 |
| 3 | #include <stdio.h> | 备注： |
| 4 | enum CARS {allo, omni, esteem=3, wagonR, swift=1, dzire}; | • 第一个枚举量，即 allo，自动初始化为 0 |
| 5 | main() | • 每个后续枚举量，如果未显式赋予值，其值比紧邻其前面的枚举量的值大1。因此，枚举常量 omni 的值将为 1 |
| 6 | { | • 枚举常量 esteem 显式赋予值 3 |
| 7 | printf("The value of various enumeration constants are\n"); | • 枚举常量 wagonR 的值将为 3+1=4 |
| 8 | printf("%d %d %d %d %d %d", allo, omni, esteem, wagonR, swift, dzire); | • 同样，枚举常量 swift 和 dzire 的值将分别为 1 和 2 |
| 9 | } | |

Program 9-37 | 说明枚举常量值自动设置的程序

- viii. 枚举定义可以可选地带有存储类说明符和类型限定符。但是，只有在定义的枚举类型的对象同时声明时，才应在枚举类型定义语句中使用它们。

- ix. 枚举定义是一条语句，必须以分号结束。

## 2. 声明枚举类型的对象

声明枚举类型变量有两种方式：

- a. 在枚举类型定义时：枚举类型的对象可以在枚举类型定义时声明。表9.7中给出的定义枚举类型的变量声明是有效的。

| enum BOOL {false, true} flag1, flag2; | enum {false, true} flag1, flag2; |
|---|---|
| (a) | (b) |

表9.8中给出的定义枚举类型的常量声明是有效的。

| enum BOOL {false, true} const flag1=true, flag2=false; | const enum BOOL {false, true} flag1=true, flag2=false; |
|---|---|
| (a) | (b) |
| enum {false, true} const flag1=true, flag2=false; | const enum {false, true} flag1=true, flag2=false; |
| (c) | (d) |

- b. 在枚举类型定义后的单独声明语句中：只有当枚举类型有名称或标记时，才能在其定义后创建其对象。关键字 enum 用于声明定义的枚举类型的变量。它与 const 限定符配合使用，以创建新创建类型的常量。声明定义的枚举类型对象的一般形式是：

```
[storage_class_specifier][type_qualifier]enum named_enumeration_type identifier_name[=initializer[,...]];
```

关于声明定义的枚举类型对象的重要要点如下：

- i. 方括号内的术语是可选的，可能不出现在枚举对象声明中。以粗体显示的术语是枚举对象声明的强制部分。

- ii. 枚举对象声明由以下部分组成：

- a. 用于声明枚举变量的关键字 enum。关键字 enum 与 const 限定符配合使用，用于声明定义的枚举类型的常量。

- b. 定义的枚举类型的标记名称。

- c. 逗号分隔的标识符列表（即变量名和常量名）。变量可以通过提供初始化器可选地进行初始化。但是，常量的初始化是必须的。

- d. 枚举类型的对象可以用同一枚举类型的另一个对象、枚举列表中的某个枚举量或一个整数值进行初始化。程序9-38中的代码片段说明了这一事实。

| Line | Prog 9-38.c | Output window |
|---|---|---|
| 1 | //Initialization of an object of the enumeration type | 枚举对象 s1 的值为 1 |
| 2 | #include<stdio.h> | 枚举对象 s2 的值为 1 |
| 3 | enum SWITCH {off, on}; | 枚举对象 s3 的值为 0 |
| 4 | main() | 警告(2)： |
| 5 | { | 在函数 main() 中用 int 初始化 SWITCH |
| 6 | enum SWITCH s1=on; | 函数 main() 应该返回一个值 |
| 7 | enum SWITCH s2=s1, s3=0; | 备注： |
| 8 | printf("The value of enumeration object s1 is %d\n",s1); | • 枚举的行为类似于整数，但当枚举类型的对象用其常量或其类型的表达式以外的内容进行初始化时，编译器通常会发出警告消息 |
| 9 | printf("The value of enumeration object s2 is %d\n",s2); | • 当用整数初始化枚举对象时，编译器不会检查初始化值是否对该枚举有效 |
| 10 | printf("The value of enumeration object s3 is %d\n",s3); | • 因此，甚至可以用 -8、9 或任何其他整数值初始化 s3 |
| 11 | } | |

Program 9-38 | 说明枚举常量值自动设置的程序

## 3. 枚举类型对象上的操作

可以对枚举类型的对象执行以下操作：

- a. 枚举对象或枚举类型的大小：枚举对象包含一个枚举量，实际上是一个整数常量。因此，当 sizeof 运算符应用于枚举对象或枚举类型时，它输出整数的大小。程序9-39中的代码片段说明了这一事实。

| Line | Prog 9-39.c | Output window |
|---|---|---|
| 1 | //Size of an enumeration object or enumeration type | 枚举类型 SWITCH 的大小为 2 |
| 2 | #include<stdio.h> | 枚举对象的大小为 2 |
| 3 | enum SWITCH {off, on}; | 备注： |
| 4 | main() | • 枚举类型或枚举对象的大小与整数对象的大小相同 |
| 5 | { | • 如果使用 MS-VC++ 6.0 执行，它输出 4 |
| 6 | enum SWITCH s=on; | |
| 7 | printf("The size of the enumeration type SWITCH is %d\n",sizeof(enum SWITCH)); | |
| 8 | printf("The size of the enumeration object is %d\n",sizeof(s)); | |
| 9 | } | |

Program 9-39 | 说明在枚举类型和枚举对象上使用 sizeof 运算符的程序

- b. 枚举对象的取地址：可以对枚举对象应用取地址运算符，以查找分配给它的内存空间的地址。程序9-40中的代码片段说明了在枚举对象上应用取地址运算符的情况。

| Line | Prog 9-40.c | Output window |
|---|---|---|
| 1 | //Address-of operator and structures | 分配给 s 的内存空间地址为 249F:220C |
| 2 | #include<stdio.h> | 备注： |
| 3 | enum SWITCH {off, on}; | • 由于内存分配是纯随机的，打印的地址可能在不同时间或不同机器上执行时有所不同 |
| 4 | main() | • 枚举类型的定义在内存中不占用任何空间，即数据段。但是，由于它成为代码的一部分，它在代码段中占用一些空间 |
| 5 | { | • 因此，可以对枚举类型应用取地址运算符 |
| 6 | enum SWITCH s=on; | |
| 7 | printf("Address of memory space allocated to s is %p\n",&s); | |
| 8 | } | |

Program 9-40 | 说明在枚举类型对象上使用取地址运算符的程序

- c. 将枚举对象赋值给枚举变量：枚举类型的变量可以用同一枚举类型的另一个对象、枚举列表中的某个枚举量或一个整数值进行赋值。

- d. 枚举类型对象上相等运算符的行为：可以应用相等运算符来检查两个枚举类型对象的相等性。程序9-41中的代码片段说明了在枚举类型对象上使用赋值运算符和相等运算符的情况。

| Line | Prog 9-41.c | Output window |
|---|---|---|
| 1 | //Equality of enumeration objects | 两个开关都处于 ON 状态 |
| 2 | #include<stdio.h> | 备注： |
| 3 | enum SWITCH {off, on}; | • 整数也可以赋值给枚举类型 |
| 4 | main() | • 当用整数赋值给枚举对象时，编译器不会检查赋值的值是否对该枚举有效。但是，它会发出警告消息 |
| 5 | { | • 可以将同一枚举类型的枚举对象相等 |
| 6 | enum SWITCH s1=s2, s2; | • 甚至可以将枚举对象与整数常量或整数变量相等 |
| 7 | s2=on; // Assignment to an enumeration variable | |
| 8 | if(s1=s2) // Testing the equality of two enumeration variables | |
| 9 | printf("Both the switches are in ON state\n"); | |
| 10 | else | |
| 11 | printf("Switches are in different states\n"); | |
| 12 | } | |

Program 9-41 | 说明在枚举类型对象上使用相等运算符的程序

- e. 其他运算符：所有作用于整数对象的运算符都可以应用于枚举类型的对象，那些可以应用于整数常量的运算符可以应用于枚举量。程序9-42中的代码片段说明了在枚举类型对象上使用逻辑运算符的情况。

| Line | Prog 9-42.c | Output window |
|---|---|---|
| 1 | //Enumerations and logical operators | 串联配置 |
| 2 | #include<stdio.h> | 输入电路的配置：（按1表示串联，按2表示并联）1 |
| 3 | enum COMBINATION {series=1, parallels=2}; | 输入开关的状态：（按0表示OFF状态，按1表示ON状态）1 1 |
| 4 | enum SWITCH {OFF, ON}; | 灯泡将亮起 |
| 5 | main() | 并联配置 |
| 6 | { | |
| 7 | enum COMBINATION ckt; | |
| 8 | enum SWITCH s1, s2; | 输出窗口（第二次执行） |
| 9 | printf("Enter the configuration of the circuit:\n"); | |
| 10 | printf("Press 1 for series and 2 for parallel\n"); | 输入电路的配置：（按1表示串联，按2表示并联）1 |
| 11 | scanf("%d",&ckt); | 输入开关的状态：（按0表示OFF状态，按1表示ON状态）1 0 |
| 12 | printf("Enter the status of the switches.\n"); | 电路不完整，灯泡不会亮 |
| 13 | printf("(Press 0 for OFF state and 1 for ON state)\n"); | |
| 14 | scanf("%d %d",&s1,&s2); | |
| 15 | if(ckt==series) | |
| 16 | { | |
| 17 | if(s1==ON && s2==ON) | |
| 18 | printf("The bulb will glow"); | |

