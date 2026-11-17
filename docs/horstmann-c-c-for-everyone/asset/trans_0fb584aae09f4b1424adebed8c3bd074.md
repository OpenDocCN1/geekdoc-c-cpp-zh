

当 K 从 H 得到答案，即 K 在应用于自身时会停止，它被编程为进入无限循环。否则 K 退出。在 C++ 中，程序可能如下所示：

```
int main()
{
 string r = read program input;
 HaltChecker checker;
 if (checker.check(r, r))
 {
 while (true) { }
 // Infinite loop
 }
 else
 return 0;
}
```

现在问问你自己：当被问及 K 在以 K 作为输入时是否会停止，停止检查器会回答什么？也许它会发现，在这样的输入下 K 会进入无限循环。但等等，那不可能是对的。那将意味着当 r 是 K 的程序代码时，checker.check(r, r) 返回 false。如你所见，在这种情况下，main 函数返回，所以 K 并没有进入无限循环。这表明 K 中 check(r, r) 应该返回 true。但随后 main 函数不会终止——它会进入无限循环。这表明，在逻辑上不可能实现一个能够检查每个程序是否在特定输入上停止的程序。

得知计算存在局限性，这令人警醒。有些问题是无论计算机程序多么巧妙，都无法回答的。

理论计算机科学家正在从事涉及计算本质的其他研究。一个重要问题是解决某些问题有多困难。这些问题可能本身就很难，在这种情况下，试图寻找更好的算法将是徒劳的。此类理论研究可能具有重要的实际应用。例如，目前，没有人知道当今最常用的加密方案是否可以通过发现新算法来破解。有关加密算法的更多信息，请参见 Random Fact 8.1。知道不存在破解特定代码的快速算法，可能会让我们对加密的安全性更加放心。

| 指令编号 | 如果磁带符号是 | 替换为 | 然后移动磁头 | 然后转到指令 |
|:---|:---|:---|:---|:---|
| 1 | 0 | 2 | 右 | 2 |
| 1 | 1 | 1 | 左 | 4 |
| 2 | 0 | 0 | 右 | 2 |
| 2 | 1 | 1 | 右 | 2 |
| 2 | 2 | 0 | 左 | 3 |
| 3 | 0 | 0 | 左 | 3 |
| 3 | 1 | 1 | 左 | 3 |
| 3 | 2 | 2 | 右 | 3 |
| 4 | 1 | 1 | 右 | 5 |
| 4 | 2 | 0 | 左 | 4 |

![](img/a735f9b626e35f219906b2e4385b73b7_497_0.png)

## 章节摘要

### 解释继承、基类和派生类的概念。

- 派生类从基类继承数据和行为。
- 您始终可以使用派生类对象来代替基类对象。

![](img/a735f9b626e35f219906b2e4385b73b7_497_1.png)

### 在 C++ 中实现派生类。

- 派生类可以通过提供新实现来覆盖基类函数。
- 派生类继承所有它不覆盖的数据成员和所有函数。
- 除非另有说明，基类数据成员使用默认构造函数进行初始化。
- 派生类的构造函数可以向基类构造函数提供参数。

![](img/a735f9b626e35f219906b2e4385b73b7_498_0.png)

### 描述派生类如何覆盖基类中的函数。

- 派生类可以从基类继承函数，也可以通过提供另一个实现来覆盖它。
- 使用 BaseClass::function 表示法显式调用基类函数。

### 描述虚函数和多态。

- 将派生类对象转换为基类时，派生类数据会被切除。
- 派生类指针可以转换为基类指针。
- 调用虚函数时，将调用隐式参数实际类型所属的版本。
- 多态（字面意思是“具有多种形状”）描述的是共享一组任务并以不同方式执行它们的对象。

![](img/a735f9b626e35f219906b2e4385b73b7_498_1.png)

## 复习练习

### R10.1 在下面的每对类中识别基类和派生类。

- a. Employee, Manager
- b. Polygon, Triangle
- c. GraduateStudent, Student
- d. Person, Student
- e. Employee, Professor
- f. BankAccount, CheckingAccount
- g. Vehicle, Car
- h. Vehicle, Minivan
- i. Car, Minivan
- j. Truck, Vehicle

### R10.2 一个面向对象的交通模拟系统有以下类：

| Vehicle | PickupTruck |
|:---|:---|
| Car | SportUtilityVehicle |
| Truck | Minivan |
| Sedan | Bicycle |
| Coupe | Motorcycle |

绘制一个 UML 图，显示这些类之间的继承关系。

### R10.3 您会在以下类之间建立什么继承关系？

| Student | Professor |
|:---|:---|
| Employee | Secretary |
| Person | Janitor |
| DepartmentChair | |

### R10.4 绘制一个 UML 图，显示以下类之间的继承和聚合关系：

| Person | Instructor |
|:---|:---|
| Student | Lecture |
| Course | Lab |

### R10.5 考虑一个用于管理小型家电商店库存的程序。为什么有一个基类 SmallAppliance 和派生类 Toaster、CarVacuum、TravelIron 等等并没有用？

### R10.6 How To 10.1（第 464 页）中的 CheckingAccount 类从其基类继承哪些数据成员？它添加了哪些数据成员？

### R10.7 How To 10.1（第 464 页）中的 SavingsAccount 类从其基类继承哪些函数？它覆盖哪些函数？它添加哪些函数？

### R10.8 为几何图形（矩形、正方形和圆形）设计一个继承层次结构。绘制一个 UML 图。提供一个计算图形面积的虚函数。为每个类提供适当的构造函数。编写类定义，但不要提供成员函数的实现。

### R10.9 通过编写一个执行以下步骤的 main 函数来继续练习 R10.8：

- **使用一个矩形、一个正方形和一个圆形填充形状指针向量。**
- **打印每个形状的面积。**
- **释放所有堆对象。**

### R10.10 您能将基类对象转换为派生类对象吗？将派生类对象转换为基类对象？将基类指针转换为派生类指针？将派生类指针转换为基类指针？如果可以，请给出示例。如果不可以，请解释原因。

### R10.11 考虑函数 process_file(ostream& str)。图 2 中的哪些类的对象可以作为参数传递给此函数？

### R10.12 下面的程序打印什么？

```
class B
{
public:
    void print(int n) const;
};

void B::print(int n) const
{
    cout << n << endl;
}

class D : public B
{
public:
    void print(int n) const;
};

void D::print(int n) const
{
    if (n <= 1) { B::print(n); }
    else if (n % 2 == 0) { print(n / 2); }
    else { print(3 * n + 1); }
}

int main()
{
    D d;
    d.print(3);
    return 0;
}
```

请通过手动推导得出答案，而不是通过编译和运行程序。

### R10.13 假设类 D 继承自类 B。以下哪些赋值是合法的？

```
B b;
D d;
B* pb;
D* pd;
```

- a. b = d;
- b. d = b;
- c. pd = pb;
- d. pb = pd;
- e. d = pd;
- f. b = *pd;
- g. *pd = *pb;

### R10.14 假设类 Sub 派生自类 Sandwich。以下哪些赋值是合法的？

```
Sandwich* x = new Sandwich();
Sub* y = new Sub();
```

- a. x = y;
- b. y = x;
- c. y = new Sandwich();
- d. x = new Sub();
- e. *x = 'y';
- f. *y = *x;

### R10.15 程序打印什么？请通过跟踪每个调用的流程来解释您的答案。

```
class B
{
public:
    B();
    virtual void p() const;
    void q() const;
};

B::B() {}

void B::p() const { cout << "B::p\n"; }
void B::q() const { cout << "B::q\n"; }

class D : public B
{
public:
    D();
    virtual void p() const;
    void q() const;
};

D::D() {}

void D::p() const { cout << "D::p\n"; }
void D::q() const { cout << "D::q\n"; }

int main()
{
    B b;
    D d;
    B* pb = new B;
    B* pd = new D;
    D* pd2 = new D;

    b.p(); b.q();
    d.p(); d.q();
    pb->p(); pb->q();
    pd->p(); pd->q();
    pd2->p(); pd2->q();

    return 0;
}
```

### R10.16 使用 Worked Example 10.1（随附代码中的 ch10/salaries.cpp）中的 Employee 类，形成 Employee 的子类 Volunteer，并提供一个构造函数 Volunteer(string name)，将薪水设置为 0。

### R10.17 在 How To 10.1 的 accounts.cpp 程序中，将 get_balance 函数设为虚函数是否合理？请解释您的理由。

### R10.18 仅在 ChoiceQuestion 类中声明 display 成员函数为虚函数有什么效果？

