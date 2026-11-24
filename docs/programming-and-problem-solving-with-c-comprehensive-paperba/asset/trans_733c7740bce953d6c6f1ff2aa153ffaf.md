

```
case 'D' : return DOG;
case 'B' : if (toupper(str.at(i)) == 'I')
           return BIRD;
           else
           return BOVINE;
case 'H' : return HORSE;
default : return SHEEP;
}
```

在这个函数中，为什么我们没有在每个 case 分支后包含 Break 语句？因为当其中一个分支执行 Return 语句时，控制权会立即退出函数。控制权不可能“fall through”到下一个分支。

Here is the main function of the previous program, which calls the StrToAnimal function to convert a string into a value of type Animals:

```
int main()
{
    string animalName;
    Animals inPatient;
    cout << "Enter the name of an animal." << endl;
    cout << "Enter Quit to stop." << endl;
    cin >> animalName;
    while ((toupper(animalName.at(0))) != 'Q')
    {
        cout << "You entered ";
        switch (StrToAnimal(animalName)) // Converts string to Animals
        {
            case RODENT : cout << "Rodent";
                          break;
            case CAT    : cout << "Cat";
                          break;
            case DOG    : cout << "Dog";
                          break;
            case BIRD   : cout << "Bird";
                          break;
            case REPTILE: cout << "Reptile";
                          break;
            case HORSE  : cout << "Horse";
                          break;
            case BOVINE : cout << "Bovine";
                          break;
            case SHEEP  : cout << "Sheep";
        }
        cout << endl;
        cout << "Enter the name of an animal." << endl;
        cout << "Enter Quit to stop." << endl;
        cin >> animalName;
    }
}
```

## 命名和匿名数据类型

我们之前研究过的枚举类型 Animals 和 Days 被称为命名类型，因为它们的声明中包含了类型名称。这些新数据类型的变量是分别使用类型标识符 Animals 和 Days 来声明的。

C++ 还允许我们直接在变量声明中引入新类型。与其编写如下声明

```
enum CoinType {NICKEL, DIME, QUARTER, HALF_DOLLAR};
enum StatusType {OK, OUT_OF_STOCK, BACK_ORDERED};
CoinType change;
StatusType status;
```

我们可以编写

```
enum {NICKEL, DIME, QUARTER, HALF_DOLLAR} change;
enum {OK, OUT_OF_STOCK, BACK_ORDERED} status;
```

![](img/072322c3be4443731901ac3fb2a79d1a_503_0.png)

在变量声明中声明的新类型称为匿名类型，因为它没有名称——也就是说，它没有关联的类型标识符。

如果我们可以在变量声明中创建数据类型，为什么还要费心编写单独的类型声明来创建命名类型呢？命名类型（如命名常量）能使程序更易读、更易懂、更易修改。此外，声明类型和声明该类型的变量是两个不同的概念：最好将它们分开。

我们现在给出枚举类型声明的更完整语法模板。该模板显示类型名称是可选的（从而产生匿名类型），并且声明中可以选择包含变量列表。

### 枚举声明

```
enum Name { Enumerator , Enumerator ... } VariableName , VariableName ... ;
```

- 10.21 为四个季节编写一个枚举类型定义。（第 468 页）
- 10.22 编写一个 for 循环表头，遍历问题 10.21 中定义的 Seasons 类型。（第 470 页）
- 10.23 Typedef 语句用于什么？（第 466 页）
- 10.24 命名数据类型和匿名数据类型有什么区别？（第 476 页）

## 10.3 简单数据类型与结构化数据类型

简单类型中的值是单个数据项；它不能分解为组成部分。例如，每个 int 值都是一个单一的整数，不能进一步分解。

![](img/072322c3be4443731901ac3fb2a79d1a_504_0.png)

图 10.2 原子（简单）和结构化数据类型

> 结构化数据类型 每个值都是组件集合的数据类型，其组织方式由访问各个组件的方法来表征。结构化数据类型允许访问各个组件。该数据类型包括单个组件的存储和检索。

相比之下，结构化数据类型是每个值都是组件项集合的类型。整个集合被赋予一个单一名称，但每个组件仍可以单独访问。

C++ 中结构化数据类型的一个示例是 string 类，用于创建和操作字符串。当你声明一个名为 myString 的 string 类型变量时，myString 不仅代表一个原子数据值；相反，它代表一个完整的字符集合。尽管如此，字符串中的每个组件仍可以通过类似 myString.at(3) 的表达式单独访问，该表达式访问位置 3 处的 char 值。

简单数据类型（无论是内置的还是用户定义的）都是结构化类型的构建块。结构化类型将一组组件值聚集在一起，并通常对它们施加特定的排列方式（参见图 10.2）。访问结构化类型各个组件的方法取决于组件的排列方式。在讨论各种结构化数据的方法时，我们将探讨相应的访问机制。

图 10.3 显示了 C++ 中可用的结构化类型。此图是图 3.1 中所示完整图表的一部分。

本章讨论了 struct 和 union 数据类型。数组在第 11 章介绍；类是第 12 章的主题。

![](img/072322c3be4443731901ac3fb2a79d1a_504_1.png)

图 10.3 C++ 结构化类型

- 10.3.1 简单数据类型是什么的构建块？（第 477 页）
- 10.3.2 C++ 中有哪四种结构化类型？（第 477 页）

## 10.4 记录（结构体）

记录（C++ 中的 struct）
一种具有固定数量组件的结构化数据类型，这些组件通过名称访问。组件可以是异构的（不同类型）。
字段（C++ 中的成员）
记录的一个组件。

在计算机科学中，记录是一种异构结构化数据类型。异构是指记录的各个组件可以是不同的数据类型。记录的每个组件称为记录的一个字段，每个字段都有一个称为字段名的名称。C++ 对记录使用其自己的术语。记录是一种称为结构体（struct）的结构，记录的字段称为结构体的成员，每个成员都有一个成员名。
在 C++ 中，记录数据类型最常根据以下语法声明：

```
struct TypeName
{
 MemberList
};
```

其中 TypeName 是为数据类型命名的标识符，而 MemberList 定义为

```
DataType MemberName ;
DataType MemberName ;
|
```

保留字 struct 是 structure 的缩写。由于 structure 在计算机科学中有许多其他含义，我们将使用 struct 或 record 来避免任何可能的混淆。
你可能已经注意到，成员列表的语法与一系列变量声明几乎相同。请注意：struct 声明是一个类型声明，我们仍然必须声明该类型的变量，才能将内存位置与成员名关联起来。让我们看一个将邮寄地址各部分组合在一起的示例：

```
// Type declaration
struct MailingAddress
{
 string street;
 string city;
 string state;
 int zipcode;
};
```

1. 从技术上讲，C++ 的 struct 类型几乎与我们在第 12 章中介绍的 class 类型相同。但是，在 C 语言中，struct 具有记录的属性，大多数 C++ 程序员继续将 struct 用于其传统角色，即直接表示记录。在本书中，我们保留这一标准做法。

```
// Variable definitions
MailingAddress homeAddress;
MailingAddress businessAddress;
```

MailingAddress 结构体包含四个成员，分别表示街道地址、城市名称、州和邮政编码。请注意，每个成员名都有一个类型。此外，结构体类型中的成员名必须是唯一的，就像块中的变量名必须是唯一的一样。

MailingAddress 数据类型的声明只是指定该类型变量的形式；它不分配任何用于存储成员值的空间。当我们定义 MailingAddress 类型的变量时，C++ 编译器会在每个变量中分配用于保存四个成员的空间。

请注意，无论是在此示例中还是在语法模板中，struct 声明都以分号结束。到目前为止，你已经学习了不要在复合语句（块）的右花括号后加分号。但是，struct 声明中的成员列表不被视为复合语句；花括号只是声明中所需的语法。struct 声明（如所有 C++ 声明语句一样）必须以分号结束。

让我们看另一个示例。我们可以使用结构体来描述班级中的一名学生。我们想要存储学生的名和姓、本课程之前的总绩点平均分、编程作业成绩、测验成绩、期末考试成绩以及最终课程成绩。

```
// Type declarations
enum GradeType {A, B, C, D, F};
struct StudentRec
{
    string firstName;
    string lastName;
    float gpa;        // Grade-point average
    int   programGrade; // Assume 0..400
    int   quizGrade;    // Assume 0..300
    int   finalExam;    // Assume 0..300
    GradeType courseGrade;
};
// Variable definitions
StudentRec firstStudent;
StudentRec student;
int grade;
```

在此示例中，firstName、lastName、gpa、programGrade、quizGrade、finalExam 和 courseGrade 是结构体类型 StudentRec 中的成员名。这些成员名构成了成员列表。firstName 和 lastName 是 string 类型。gpa 是 float 成员。programGrade、quizGrade 和 finalExam 是 int 成员。courseGrade 是由 A 到 D 及 F 等级组成的枚举数据类型。

就像我们在 MailingAddress 示例中看到的那样，在声明 StudentRec 类型的变量之前，结构体的任何成员都不与内存位置关联。StudentRec 仅仅是结构体的一个模式（参见图 10.4）。

变量 firstStudent 和 student 是 StudentRec 类型的变量。每个变量都包含用于存储七个成员值的空间，依据类型声明中指定的模式。

