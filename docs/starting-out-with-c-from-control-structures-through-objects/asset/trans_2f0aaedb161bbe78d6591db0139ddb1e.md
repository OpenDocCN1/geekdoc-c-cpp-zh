

| 在受保护的基类中，此基类成员访问说明... | ...在派生类中变为此访问说明。 |
|---|---|
| private | |
| protected | |
| public | |

- 18. 在下表右侧列中填入 private、protected、public 或 inaccessible 以完成表格：

| 在公有基类中，此基类成员访问说明... | ...在派生类中变为此访问说明。 |
|---|---|
| private | |
| protected | |
| public | |

## 填空题

- 19. 派生类继承其基类的 ________。
- 20. 当基类和派生类都有构造函数时，基类的构造函数被调用 ________（first/last）。
- 21. 当基类和派生类都有析构函数时，基类的析构函数被调用 ________（first/last）。
- 22. 派生类中的函数可以通过使用 ________ 运算符来调用被覆盖的基类函数。
- 23. 当派生类重新定义基类中的函数时，定义为基类的对象调用哪个版本的函数？ ________ ________
- 24. 基类中的一个(n) ________ 成员函数期望在派生类中被覆盖。
- 25. ________ 绑定是指编译器在编译时绑定成员函数调用。
- 26. ________ 绑定是指函数调用在运行时绑定。
- 27. ________ 是指类层次结构中的成员函数根据执行调用的对象不同而表现不同。
- 28. 当指向基类的指针被指向派生类时，该指针忽略派生类执行的任何 ________，除非该函数是 ________。
- 29. 一个(n) ________ 类不能被实例化。
- 30. 一个(n) ________ 函数在其声明的类中没有函数体或定义。
- 31. 一个(n) ________ 继承是指一个类派生自第二个类，而第二个类又派生自第三个类。
- 32. ________ 是指派生类有两个或多个基类。
- 33. 在多重继承中，派生类应始终 ________ 在多个基类中具有相同名称的函数。

## 算法工作台

- 34. 编写 `PooDle` 类声明的第一行。该类应以公有基类访问方式从 `Dog` 类派生。
- 35. 编写 `SoundSystem` 类声明的第一行。使用多重继承将该类基于 `CDPlayer` 类、`Tuner` 类和 `CassettePlayer` 类。在所有情况下都使用公有基类访问。
- 36. 假设名为 `Tiger` 的类同时从 `Felis` 类和 `Carnivore` 类派生。以下是 `Tiger` 类声明的第一行：

```cpp
class Tiger : public Felis, public Carnivore
```

以下是 `Tiger` 构造函数的函数头：

```cpp
Tiger(int x, int y) : Carnivore(x), Felis(y)
```

首先调用哪个基类构造函数，`Carnivore` 还是 `Felis`？

- 37. 编写类 `B` 的声明。该类的成员应为
    - `m`，一个整数。该变量不应可被类外部的代码或任何从类 `B` 派生的类中的成员函数访问。
    - `n`，一个整数。该变量不应可被类外部的代码访问，但应可被任何从类 `B` 派生的类中的成员函数访问。
    - `setM`、`getM`、`setN` 和 `getN`。这些是成员变量 `m` 和 `n` 的设置函数和获取函数。这些函数应可被类外部的代码访问。
    - `calc`，一个公有虚拟成员函数，返回 `m` 乘以 `n` 的值。

  接下来编写类 `D` 的声明，它从类 `B` 派生。该类的成员应为
    - `q`，一个浮点数。该变量不应可被类外部的代码访问，但应可被任何从类 `D` 派生的类中的成员函数访问。
    - `r`，一个浮点数。该变量不应可被类外部的代码访问，但应可被任何从类 `D` 派生的类中的成员函数访问。
    - `setQ`、`getQ`、`setR` 和 `getR`。这些是成员变量 `q` 和 `r` 的设置函数和获取函数。这些函数应可被类外部的代码访问。
    - `calc`，一个公有成员函数，覆盖基类的 `calc` 函数。该函数应返回 `q` 乘以 `r` 的值。

## 判断题

- 38. T F 基类的访问说明会影响基类成员函数访问基类成员变量的方式。
- 39. T F 基类的访问说明会影响派生类继承基类成员的方式。
- 40. T F 私有基类的私有成员对派生类变得不可访问。
- 41. T F 私有基类的公有成员变成派生类的私有成员。
- 42. T F 私有基类的保护成员变成派生类的公有成员。
- 43. T F 保护基类的公有成员变成派生类的私有成员。
- 44. T F 保护基类的私有成员对派生类变得不可访问。
- 45. T F 公有基类的保护成员变成派生类的公有成员。
- 46. T F 基类构造函数在派生类构造函数之后被调用。
- 47. T F 基类析构函数在派生类析构函数之后被调用。
- 48. T F 基类不可能有多个构造函数。
- 49. T F 参数由派生类构造函数传递给基类构造函数。
- 50. T F 派生类的成员函数不能与基类的成员函数同名。
- 51. T F 指向基类的指针可以被赋值为派生类对象的地址。
- 52. T F 基类不能从另一个类派生。

## 找出错误

下面的每个类声明和/或成员函数定义都有错误。尽可能多地找出错误。

```cpp
class Car, public Vehicle
{
public:
    Car();
    ~Car();
protected:
    int passengers;
}
```

```cpp
class Truck, public : Vehicle, protected
{
private:
    double cargoWeight;
public:
    Truck();
    ~Truck();
};
```

```cpp
class SnowMobile : Vehicle
{
protected:
    int horsePower;
    double weight;
public:
    SnowMobile(int h, double w), Vehicle(h)
    { horsePower = h; }
    ~SnowMobile();
};
```

```cpp
class Table : public Furniture
{
protected:
    int numSeats;
public:
    Table(int n) : Furniture(numSeats)
    {
        numSeats = n;
    }
    ~Table(){};
};
```

- 57. class Tank : public Cylinder
```cpp
{
    private:
        int fuelType;
        double gallons;
    public:
        Tank(){}
        ~Tank(){}
        void setContents(double);
        void setContents(double);
};
```

- 58. class Three : public Two : public One
```cpp
{
    protected:
        int x;
    public:
        Three(int a, int b, int c), Two(b), Three(c)
        {
            x = a;
        }
    ~Three(){};
};
```

## 编程挑战

访问 www.myprogramminglab.com 在线完成许多这些编程挑战并获得即时反馈。

### 1 Employee 和 ProductionWorker 类

设计一个名为 Employee 的类。该类应在成员变量中保存以下信息：

- 员工姓名
- 员工编号
- 雇佣日期

为该类编写一个或多个构造函数以及适当的访问函数和修改函数。

接下来，编写一个名为 ProductionWorker 的类，它派生自 Employee 类。ProductionWorker 类应具有成员变量来保存以下信息：

- 班次（一个整数）
- 时薪（一个双精度浮点数）

工作日分为两个班次：白班和夜班。shift 变量将保存一个整数值，表示员工工作的班次。白班是班次 1，夜班是班次 2。为该类编写一个或多个构造函数以及适当的访问函数和修改函数。通过编写一个使用 ProductionWorker 对象的程序来演示这些类。

