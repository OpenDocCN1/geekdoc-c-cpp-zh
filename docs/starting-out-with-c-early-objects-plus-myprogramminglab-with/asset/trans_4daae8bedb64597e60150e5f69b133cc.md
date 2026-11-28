

数组中所有数字。在一个要求用户输入一组数字并打印其和的程序中演示该函数的用法。

## 5. 递归乘法

编写一个递归函数，将两个参数分别接收到参数 x 和 y 中。该函数应返回 x 乘以 y 的值。请记住，乘法可以作为重复加法来执行：

```
7 * 4 = 4 + 4 + 4 + 4 + 4 + 4 + 4 + 4
```

## 6. 递归成员测试

编写一个名为 isMember 的递归布尔函数。该函数应接受三个参数：一个整数数组、一个指示数组中元素个数的整数，以及一个要查找的整数值。如果在数组中找到该值，则函数应返回 true；否则返回 false。在一个要求用户输入一组数字和一个要查找的值的程序中演示该函数的用法。

## 7. 字符串反转器

编写一个递归函数，接受一个字符串作为其参数，并按逆序打印该字符串。在驱动程序中演示该函数。

## 8. 阿克曼函数

阿克曼函数是一种递归数学算法，可用于测试计算机执行递归的效果。编写一个函数 A(m, n) 来求解阿克曼函数。在函数中使用以下逻辑：

```
if m = 0 then return n + 1
if n = 0 then return A(m-1, 1)
Otherwise, return A(m-1, A(m, n-1))
```

在驱动程序中测试你的函数，该程序显示以下值：

- A(0, 0) A(0, 1) A(1, 1) A(1, 2) A(1, 3) A(2, 2) A(3, 2)

## 9. 前缀转后缀

编写一个程序，读取前缀表达式并将其转换为后缀表达式。每个前缀表达式应单独输入一行。程序应继续读取前缀表达式并将其转换为后缀表达式，直到输入空行为止。

## 10. 前缀转中缀

编写一个程序，读取前缀表达式并将其转换为中缀表达式。中缀表达式应完全加括号以显示运算符的应用顺序。每个前缀表达式应单独输入一行。程序应继续读取前缀表达式并将其转换为中缀表达式，直到输入空行为止。

## 11. 祖先树

假设以下数组已全局定义。

```
const string people[] = {"Al", "Beth", "Bob", "Carol", "Chuck",
"Candy", "Cain", "Debbie", "Doug",
"Diane", "Wayne", "Delores", "Dwight"
};
const string mother[] = {"Beth", "Carol", "Charity", "Debbie",
"Diane", "", "", "Delores"
};
const string father[] = {"Bob", "Charley", "Cain", "Douglas",
"Wayne", "", "Dwight"
};
const int mom[] = {1, 3, 5,
7, 7, 9, -1, 11, -1, -1, -1, -1, -1, -1};
const int pop[] = {2, 4, 6, 8, 10, -1, 12, -1, -1, -1, -1, -1, -1};
```

people 数组建立了姓名与其在数组中的位置之间的对应关系：Al 被分配索引 0，Beth 被分配索引 1，以此类推。mother 和 father 数组指定了父母信息。索引为 0 的 Al 的母亲是 Beth（mother[0]），父亲是 Bob（father[0]）。同样，Beth 的母亲和父亲分别是 Carol 和 Charley。索引为 5 的 Candy 的母亲和父亲未知，因此用空字符串表示。

mom 和 pop 数组以整数而非字符串格式提供相同的信息。值 -1 表示未知信息。例如，索引为 4 的人的母亲索引为 mom[4] = 9，父亲索引为 pop[4] = 10。

一个人的祖先谱系是一个以该人开头并包含其所有祖先的列表。例如，Al（索引 0）的祖先谱系由 people 数组给出，而 Cain（索引 6）的祖先谱系是 Cain、Delores、Dwight。

编写一个函数 void ancestors(int index)，打印一个由给定索引的人的祖先谱系组成的姓名列表。

## 第 15 章 多态性与虚函数

| 15.1 继承层次结构中的类型兼容性 | 15.4 面向对象编程聚焦：组合与继承 |
| --- | --- |
| 15.2 多态性与虚成员函数 | 15.5 安全加密系统公司案例研究 |
| 15.3 抽象基类与纯虚函数 | 15.6 总结：让我们移动它 |

### 15.1 继承层次结构中的类型兼容性

> 派生类的对象可以在期望基类对象的任何地方使用。

#### 继承层次结构

如您在第 11 章中所学，当新类是现有类的特殊版本时，基于现有类创建新类通常很有意义。派生类随后可以作为其他类的基类，从而形成继承层次结构。例如，在第 11 章中，我们使用继承过程创建了几个类的层次结构：Person、Student、Faculty 和 Faculty。继承关系通常使用矩形表示类，并使用从派生类指向基类的箭头来表示，如图 15-1 所示。

当然，此层次结构可以扩展。例如，Student 类本身可以作为另外两个派生类 CSStudent 和 RSStudent 的基类。最后这两个类可用于表示一类通勤学生和另一类住校学生。

#### 图 15-1

![](img/9245f44394d422ccff065269d9e9978e_960_0.png)

#### 继承中的类型兼容性

在继承层次结构中，不同类之间存在某些类型兼容性关系。由于继承层次结构中的对象通常通过指针访问，我们以指针的形式陈述这些规则：

- 派生类指针始终可以赋值给基类指针。这意味着基类指针可以指向派生类对象。
- 执行将基类指针赋值给派生类指针的相反操作时，需要进行类型转换。如果基类指针实际上并未指向派生类对象，则可能在运行时出错。

让我们通过一个简单示例来说明这些规则的用法。

```
class Base
{
public:
    int i;
    Base(int k){i = k;}
};
class Derived : public Base
{
public:
    double d;
    Derived(int k, double g) : Base(k){ d = g ; }
};
```

第一条规则表示我们可以将派生类指针赋值给基类指针。因此我们可以写：

```
Base *pb1 = pd;
Base *pb2 = new Derived(7, 11.5);
```

第二条规则表示如果我们使用类型转换，可以将基类指针赋值给派生类指针。因此我们可以写：

```
Derived *pd1 = static_cast<Derived *>(pb);
```

此赋值使 pd1（指向 Derived 的指针）指向一个 Derived 类对象，并允许通过 pd1 对 Derived 类成员的后续访问正确执行：

```
cout << pd1->d;
```

现在考虑一种场景：指向基类对象的基类指针 pb 使用类型转换被赋值给派生类指针。

```
pd = static_cast<Derived *>(pb);
```

该语句编译正确，但执行时，它会使派生类指针指向基类对象。随后通过 pd 对派生类成员的访问会导致运行时错误：

```
cout << pd->d; // Error
```

错误的原因是 pd 指向的基类对象没有成员 d。

这些兼容性规则即使对于深层继承层次结构也适用。例如，如图 15-1 所示，如果 Person 是 Faculty 的基类，而 Faculty 又是 TAFaculty 的基类，那么您可以将 TFaculty 指针赋值给 Person 指针：

```
TFaculty *pTF = new TFaculty(name, disc);
Person *p ;
p = pTF;
```

然而，反向赋值需要进行类型转换：

```
pTF = static_cast<TFaculty *>(p);
```

为了进一步说明这些概念，请考虑以下程序，它使用了在第 11 章第 12 节中首次遇到的类的修改版本。

### Inheritance4.h 的内容

```
1 #include <string>
2 using namespace std;
3
4 enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
5 enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };
6
7 class Person
8 {
9   protected:
10    string name;
11  public:
12    Person() { setName(""); }
13    Person(string pName) { setName(pName); }
14    void setName(string pName) { name = pName; }
15    string getName() const { return name; }
16 };
```

