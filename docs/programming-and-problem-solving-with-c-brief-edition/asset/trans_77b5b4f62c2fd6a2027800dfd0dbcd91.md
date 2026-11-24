

![](img/2f70687b46b1c97cd2f65c31b526af4b_523_0.png)

要访问指针所指向的变量，我们使用一元 * 运算符——即解引用或间接运算符。表达式 *intPtr 表示 intPtr 所指向的变量。在我们的示例中，intPtr 当前指向 beta，因此语句

```
*intPtr = 28;
```

间接寻址 先使用指针给出变量的位置，然后分两步访问变量。直接寻址 使用变量名分一步访问变量。

该语句解引用 intPtr 并将值 28 存储到 beta 中。这条语句表示对 beta 的间接寻址：机器首先访问 intPtr，然后使用其内容来定位 beta。相比之下，语句

```
beta = 28;
```

表示对 beta 的直接寻址。直接寻址就像打开一个邮政信箱（例如 P.O. Box 15）并找到一个包裹，而间接寻址就像打开 P.O. Box 23 并找到一张便条，上面写着你的包裹放在 P.O. Box 15 中。

继续我们的示例，如果我们执行语句

```
*intPtr = 28;
cout << intPtr << endl;
cout << *intPtr << endl;
```

则输出为

```
5008
28
```

第一个输出语句打印 intPtr 的内容（5008）；第二个打印 intPtr 所指向的变量的内容（28）。

指针可以指向任何类型的变量。例如，我们可以定义一个指向结构体的指针，如下所示：

```
struct PatientRec
{
   int idNum;
   int height;
   int weight;
};
PatientRec patient;
PatientRec *patientPtr = &patient;
```

表达式 *patientPtr 表示类型为 PatientRec 的结构体变量。此外，表达式 (*patientPtr).idNum、(*patientPtr).height 和 (*patientPtr).weight 表示 *patientPtr 的 idNum、height 和 weight 成员。注意访问表达式是如何构建的。

| patientPtr | 类型为“指向 PatientRec 的指针”的指针变量。 |
| :--- | :--- |
| *patientPtr | 类型为 PatientRec 的结构体变量。 |
| (*patientPtr).weight | 类型为 PatientRec 的结构体变量的 weight 成员。 |

表达式 (*patientPtr).weight 是指针解引用和结构体成员选择的混合体。括号是必要的，因为点运算符的优先级高于解引用运算符（有关 C++ 运算符优先级，请参见附录 B）。如果没有括号，表达式 *patientPtr.weight 会被错误地解释为 *(patientPtr.weight)。

当指针指向结构体（或类或联合体）变量时，将指针解引用括在括号内会变得繁琐。除了点运算符，C++ 还提供另一个成员选择运算符：->。这个箭头运算符由两个连续符号组成：连字符和大于号。按定义，

```
PointerExpression -> MemberName
```

等价于

```
(*PointerExpression).MemberName
```

因此，我们可以写

```
(*patientPtr).weight as patientPtr->weight.
```

在两个成员选择运算符（点和箭头）之间进行选择的一般准则如下：如果第一个操作数表示结构体、类或联合体变量，则使用点运算符；如果第一个操作数表示指向结构体、类或联合体变量的指针，则使用箭头运算符。

## 指针表达式

你在本书早期章节中学到，算术表达式由变量、常量、运算符号和括号组成。同样，指针表达式由指针变量、指针常量、某些允许的运算符和括号组成。我们已经讨论过指针变量——保存其他变量地址的变量。现在让我们来看看指针常量。

在 C++ 中，只有一个指针字面常量：值 0。指针常量 0，称为空指针，不指向任何东西。语句

```
intPtr = 0;
```

将空指针存储到 intPtr 中。然而，这条语句并不会导致 intPtr 指向内存位置零；空指针保证与任何实际内存地址不同。因为空指针不指向任何东西，我们用下图来表示空指针，而不是使用箭头指向某个位置：

![](img/2f70687b46b1c97cd2f65c31b526af4b_525_0.png)

与使用常量 0 相比，许多程序员更喜欢使用标准头文件 cstddef 提供的命名常量 NULL。

```
#include <cstddef>

.
.
.
intPtr = NULL;
```

与任何命名常量一样，标识符 NULL 使程序更具自我文档化。它的使用还降低了将空指针与整数常量 0 混淆的机会。解引用空指针是错误的，因为它不指向任何东西。空指针仅用作程序可以测试的特殊值：

```
if (intPtr == NULL)
    DoSomething();
```

我们现在已经看到三个对指针有效的 C++ 运算符：=、* 和 ->。此外，关系运算符可以应用于指针。例如，我们可以使用以下测试来询问指针是否指向任何东西：

```
if (ptr1 == NULL)
    DoSomething();
```

重要的是要记住，这些操作是应用于指针，而不是指向的变量。例如，如果 intPtr1 和 intPtr2 是 int* 类型的变量，测试

```
if (intPtr1 == intPtr2)
```

比较的是指针，而不是它们指向的变量。换句话说，我们比较的是内存地址，而不是 int 值。要比较 intPtr1 和 intPtr2 所指向的整数，我们需要写

```
if (*intPtr1 == *intPtr2)
```

![](img/2f70687b46b1c97cd2f65c31b526af4b_525_1.png)

## 10.8 引用类型

根据图 10.7，只剩下一个内置类型：引用类型。像指针变量一样，引用变量包含其他变量的地址。语句

```
int& intRef;
```

声明 intRef 是一个可以包含 int 变量地址的变量。以下是声明引用变量的语法模板：

### 引用变量声明

```
[ DataType& Variable ; ... ]
```

> 引用类型 由一个无界值集组成的简单数据类型，每个值都是给定类型变量的地址。引用变量在实例化时必须初始化，之后该变量的每次出现都会隐式解引用。与指针不同，引用不能设置为 0。

虽然引用变量和指针变量都包含数据对象的地址，但它们之间有两个根本区别。首先，解引用和取地址运算符（* 和 &）不用于解引用引用变量。引用变量声明后，编译器会不可见地解引用该引用变量的每一次出现。如果你对引用变量使用 * 或 &，它将应用于该变量引用的对象。

### 使用引用变量

```
int gamma = 26;
int& intRef = gamma;
// intRef is a reference
// variable that points
// to gamma

intRef = 35;
// gamma == 35

intRef = intRef + 3;
// gamma == 38
```

### 使用指针变量

```
int gamma = 26;
int* intPtr = &gamma;
// intPtr is a pointer
// variable that points
// to gamma

*intPtr = 35;
// gamma == 35

*intPtr = *intPtr + 3;
// gamma == 38
```

一些程序员喜欢将引用变量视为另一个变量的别名。在前面的代码中，我们可以将 intRef 视为 gamma 的别名。在声明中初始化 intRef 后，我们对 intRef 所做的一切实际上都发生在 gamma 上。

引用变量和指针变量之间的第二个区别是，编译器将引用变量视为常量指针。因此，该变量的值在初始化后不能重新赋值。也就是说，我们不能将 intRef 赋值为指向另一个变量。任何这样做的尝试都只是将新值赋给 intRef 指向的变量。还应注意，引用变量不能初始化为 0 或 NULL；引用必须指向实际存在的东西。相比之下，指针可以设置为 NULL 以指示它不指向任何东西。

