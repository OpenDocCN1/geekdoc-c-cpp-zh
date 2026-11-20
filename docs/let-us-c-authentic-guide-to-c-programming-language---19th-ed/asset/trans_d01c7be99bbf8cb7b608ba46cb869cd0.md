

## Contents

- 枚举数据类型
  - 枚举数据类型的用途
  - 枚举是否必要？
- 使用 typedef 重命名数据类型
- 类型转换
- 位域
- 函数指针
- 返回指针的函数
- 可变参数函数
- 联合体
  - 联合体的实用性
- volatile 限定符
- 程序
- 练习
- KanNotes

本章讨论的主题要么过于庞大，要么与主流 C 编程相差太远，因此未收录在前面的章节中。这些主题提供了某些有用的编程特性，在某些编程策略中可能大有帮助。这些包括枚举数据类型、typedef 关键字、类型转换、位域、函数指针、可变参数函数和联合体。让我们逐一了解它们。

### 枚举数据类型

枚举数据类型让我们有机会自定义数据类型，并定义该类型变量可以取哪些值。这有助于使程序清单更具可读性，当程序变得复杂或由多个程序员共同开发时，这将是一个优势。使用枚举数据类型还可以帮助我们减少编程错误。

例如，可以自定义一个名为 mar_status 的数据类型，它有四个可能的值——单身、已婚、离异或丧偶。mar_status 的 enum 声明和 mar_status 类型变量的定义如下。

```c
enum mar_status
{
    single, married, divorced, widowed
};
enum mar_status person1, person2;
```

现在可以给这些变量赋值了。

```c
person1 = married;
person2 = divorced;
```

请记住，不能使用原始声明中不存在的值。

因此，以下表达式会导致错误：

```c
person1 = unknown;
```

在内部，编译器将枚举符视为整数。允许值列表中的每个值都对应一个整数，从 0 开始。因此，在我们的示例中，single 存储为 0，married 存储为 1，divorced 存储为 2，widowed 存储为 3。

程序员可以通过将枚举符初始化为不同的整数值来覆盖这种赋值方式，如下所示。

```c
enum mar_status
{
    single = 100, married = 200, divorced = 300, widowed = 400
};
```

### 枚举数据类型的用途

枚举变量通常用于澄清程序的操作。例如，如果我们需要在工资单程序中使用员工部门，使用 Assembly、Manufacturing、Accounts 等值而不是 0、1、2 等整数值，会使清单更易于阅读。以下程序说明了我想表达的观点：

```c
#include <stdio.h>
#include <string.h>
int main()
{
    enum department
    {
        assembly, manufacturing, accounts, stores
    };
    struct employee
    {
        char name[30]; int age; enum department dept;
    };
    struct employee e;
    strcpy(e.name, "Lothar Matthaeus");
    e.age = 28;
    e.dept = manufacturing;
    printf("Name = %s\n", e.name);
    printf("Age = %d\n", e.age);
    printf("Department = %d\n", e.dept);
    if (e.dept == accounts)
        printf("%s is an accountant\n", e.name);
    else
        printf("%s is not an accountant\n", e.name);
    return 0;
}
```

以下是程序的输出...

```
Name = Lothar Matthaeus
Age = 28
Department = 1
Lothar Matthaeus is not an accountant
```

现在让我们分解一下程序。我们首先定义了数据类型 **enum department** 并指定了四个可能的值，即 assembly、manufacturing、accounts 和 stores。然后我们在结构体中定义了类型为 **enum department** 的变量 **dept**。结构体 **employee** 还有另外两个包含员工信息的元素。

程序首先为结构体中的变量赋值。语句，

```c
e.dept = manufacturing;
```

将值 manufacturing 赋给 **e.dept** 变量。对于阅读程序的任何人来说，这比以下语句要有信息量得多，

```c
e.dept = 1;
```

程序的下一部分展示了使用 **enum** 变量的一个重要弱点……无法在 **scanf()** 和 **printf()** 等输入/输出函数中直接使用枚举值。

**printf()** 函数不够智能，无法执行转换；部门会被打印为 1 而不是 manufacturing。当然，我们可以编写一个使用 **switch** 语句的函数来打印正确的枚举值，但这会降低程序的清晰度。尽管如此，在许多情况下，枚举变量都是天赐之物！

### 枚举是否必要？

我们难道不能通过使用如下宏来实现同样的便利性和可读性吗

```c
#define ASSEMBLY 0
#define MANUFACTURING 1
#define ACCOUNTS 2
#define STORES 3
```

可以，但宏有一个严重的限制——它们具有全局作用域，而 enum 的作用域可以是全局的（如果在所有函数外声明）或局部的（如果在函数内声明）。

### 使用 typedef 重命名数据类型

还有一种技术，在某些情况下可以帮助澄清 C 程序的源代码。这种技术是使用 **typedef** 声明。其目的是重新定义现有变量类型的名称。

例如，考虑以下语句，其中类型 **unsigned long int** 被赋予新名称 **UTI**：

```c
typedef unsigned long int UTI;
```

现在我们可以通过编写以下内容来声明类型为 **unsigned long int** 的变量，

```c
UTI var1, var2;
```

而不是

```c
unsigned long int var1, var2;
```

因此，**typedef** 提供了一个很好的快捷方式。通常，新名称使用大写字母，以明确我们正在处理重命名的数据类型。

虽然在这个例子中可读性的提升可能不大，但当特定数据类型的名称很长且笨拙时（这在结构体声明中很常见），其意义可能非常重大。例如，考虑以下结构体声明：

```c
struct employee
{
   char name[30]; int age; float bs;
};
typedef struct employee EMP;
EMP e1, e2;
```

使用 **typedef** 重命名后，如下所示，此结构体声明可以更易于使用。

因此，通过减少数据类型的长度和表面复杂性，**typedef** 可以帮助澄清源代码清单，并节省理解程序所花费的时间和精力。

上述 **typedef** 也可以写成

```c
typedef struct employee
{
 char name[30]; int age; float bs;
} EMP;
EMP e1, e2;
```

**typedef** 还可以用于重命名指针数据类型，如下所示。

```c
struct employee
{
 char name[30]; int age; float bs;
};
typedef struct employee * PEMP;
PEMP p;
p->age = 32;
```

### 类型转换

有时我们需要强制编译器将表达式的值显式转换为特定数据类型。以下示例将说明这一点：

```c
#include <stdio.h>
int main()
{
 float a, b;
 int x = 6, y = 4;
 a = x / y;
 printf( "Value of a = %f\n", a );
 b = ( float ) x / y;
 printf( "Value of b = %f\n", b );
 return 0;
}
```

以下是输出...

```
Value of a = 1.000000
Value of b = 1.500000
```

a 的值结果为 1.000000 而不是 1.5。这是因为 6 和 4 都是整数，因此 6 / 4 得到一个整数 1。这个 1 存储在 b 中时转换为 1.000000。但是，如果我们不希望商被截断怎么办？一个解决方案是将 x 或 y 设为 float。假设程序的其他要求不允许我们这样做。在这种情况下，我们该怎么办？使用类型转换。这包括在目标数据类型名称周围加上一对括号。在本程序中，我们使用了，

```c
b = ( float ) x / y ;
```

表达式 ( float ) 导致变量 x 从 int 类型转换为 float 类型，以用于除法操作。

### 位域

假设我们想存储关于员工的以下数据。每个员工可以：

- (a) 是男性或女性
- (b) 是单身、已婚、离异或丧偶
- (c) 拥有八种不同爱好中的一种
- (d) 可以从公司提出的十五种不同方案中选择一种来追求他的/她的爱好。

这意味着我们需要 1 位来存储性别，2 位来存储婚姻状况，3 位来存储爱好，4 位来存储方案（其中一个值用于那些不希望使用任何方案的人）。因此，我们总共需要 10 位来存储这些数据。那么，当 10 位就足够时，为什么要浪费多个整数呢？在这种情况下，我们可以使用“位域”将多个值存储在单个整数中。以下程序展示了如何使用位域。

```c
#include <stdio.h>
#define MALE 0
#define FEMALE 1
#define SINGLE 0
#define MARRIED 1
#define DIVORCED 2
#define WIDOWED 3
```

