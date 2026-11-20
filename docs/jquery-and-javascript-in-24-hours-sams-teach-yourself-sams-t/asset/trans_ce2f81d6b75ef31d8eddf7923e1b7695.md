

此语句创建一个名为 `wichita` 的 `Tricycle` 对象。`Tricycle` 类用作对象的模板。该对象将拥有类中定义的所有成员变量和成员函数。

C++ 区分类 `Tricycle`（即三轮车的概念）和每个单独的 `Tricycle` 对象。

一个 `object` 只是类的一个单独实例。当你创建一个对象时，据说你正在从类中“实例化”它。

> 注意
> 由于 C++ 区分大小写，所有类名应遵循相同的约定以尽量减少错误。与其记住类是称为 `Tricycle`、`tricycle` 还是 `TRICYCLE`，不如始终将类名的首字母大写，这样你就知道它是 `Tricycle`。有些程序员会在每个类名前加上特定的小写字母（例如，`cTricycle` 或 `cSkateboard`）。本书采用的约定是首字母大写，如 `Tricycle` 和 `Sasquatch`。
> 成员变量和函数也应遵循相同的命名规则。本书将两者都以小写字母开头，如 `speed` 和 `pedal()`，并在每个后续单词（如果有）的开头使用大写字母，如 `bringMyTrike()`。

## 访问类成员

创建对象后，你使用点运算符（ . ）来访问该对象的成员函数和变量。如你所记得，`Tricycle` 类有一个名为 `speed` 的成员变量。要设置此变量，请使用点运算符：

```
Tricycle wichita;
wichita.speed = 6;
```

定义成员函数 `pedal()` 后，使用点运算符来调用它：

```
wichita.pedal();
```

## 私有与公有访问

`Tricycle` 类有两个公有成员变量和两个公有成员函数。`public` 关键字使类的这些部分对公众可用——换句话说，其他使用 `Tricycle` 对象的类和程序都可以访问。

默认情况下，所有成员变量和函数都是私有的。私有成员只能在类本身的函数中访问。公有成员可以在其他任何地方访问。以下是 `Tricycle` 的修改定义：

```
class Tricycle
{
    unsigned int speed;
    unsigned int wheelSize;
    pedal();
    brake();
};
```

当 `public` 关键字出现在类定义中时，关键字之后的所有成员变量和函数都是公有的：

```
class Tricycle
{
    int model = 110;

public:
    unsigned int speed;
    unsigned int wheelSize;
    pedal();
    brake();
};
```

前面的代码将 `Tricycle` 类中的所有内容都声明为公有，除了 `model` 成员变量。

还有一个 `private` 关键字，用于使随后的所有成员变量和函数私有。

每次使用 `public` 或 `private` 都会从该点开始更改访问控制，直到类结束或直到下一个访问控制关键字。

将成员数据保持为私有可以限制访问并控制其值的更改方式。

虽然成员变量可以是公有的，但最好将它们全部保持为私有，并仅通过函数使其可用。

用于设置或获取私有成员变量值的函数称为访问器。其他类必须调用访问器，而不是直接处理变量。

访问器使你能够将数据存储的细节与数据使用的方式分开。如果你以后更改数据存储方式，则不需要重写使用数据的函数。

你将在下一节中创建访问器。

### 实现成员函数

你声明的每个类成员函数也必须定义。

成员函数定义以类名开头，后跟作用域解析运算符（::）和函数名。以下是一个示例：

```
void Tricycle::pedal()
{
    std::cout << "Pedaling trike\n";
}
```

类函数与普通函数具有相同的功能；它们可以有参数并返回一个值。

清单 8.1 中的 Tricycle 程序定义了一个 Tricycle 类并对其进行了测试驾驶。

### 清单 8.1 Tricycle.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Tricycle
4: {
5:   public:
6:     int getSpeed();
7:     void setSpeed(int speed);
8:     void pedal();
9:     void brake();
10:   private:
11:     int speed;
12: };
13:
14: // get the trike's speed
15: int Tricycle::getSpeed()
16: {
17:   return speed;
18: }
19:
20: // set the trike's speed
21: void Tricycle::setSpeed(int newSpeed)
22: {
23:   if (newSpeed >= 0)
24:   {
25:     speed = newSpeed;
26:   }
27: }
28:
29: // pedal the trike
30: void Tricycle::pedal()
31: {
32:     setSpeed(speed + 1);
33:     std::cout << "\nPedaling; tricycle speed " << speed << " mph\n";
34: }
35:
36: // apply the brake on the trike
37: void Tricycle::brake()
38: {
39:     setSpeed(speed - 1);
40:     std::cout << "\nBraking; tricycle speed " << speed << " mph\n";
41: }
42:
43: // create a trike and ride it
44: int main()
45: {
46:     Tricycle wichita;
47:     wichita.setSpeed(0);
48:     wichita.pedal();
49:     wichita.pedal();
50:     wichita.brake();
51:     wichita.brake();
52:     wichita.brake();
53:     return 0;
54: }
```

Tricycle 程序创建一个 Tricycle 对象，将其初始速度设置为 0，并多次调用 `pedal()` 和 `brake()` 成员函数。这些函数分别增加和降低速度。以下是输出：

踩踏；三轮车速度 1 mph
踩踏；三轮车速度 2 mph
刹车；三轮车速度 1 mph
刹车；三轮车速度 0 mph
刹车；三轮车速度 0 mph

第 3-12 行包含 Tricycle 类的定义。第 5 行包含关键字 `public`，它告诉编译器随后是一组公有成员。第 6 行有公有访问器 `getSpeed()` 的声明，它提供对第 11 行声明的私有成员变量 `speed` 的访问。第 7 行有公有访问器 `setSpeed()`，它接受一个整数作为参数，并将 `speed` 设置为该参数的值。

第 10 行开始私有部分，其中仅包括私有成员变量 `speed` 的声明。

第 15-18 行包含成员函数 `getSpeed()` 的定义。该函数不接受参数；它返回一个整数。请注意，类成员函数包括类名，后跟两个冒号和类名。此语法告诉编译器，你在此处定义的 `getSpeed()` 函数就是你在 `Tricycle` 类中声明的那个。除了这个标题行之外，`getSpeed()` 函数的创建方式与任何函数相同。

`getSpeed()` 函数只有一条语句，即返回成员变量 `speed` 的值。程序的 `main()` 函数无法访问 `speed`，因为它在 `Tricycle` 类中是私有的。`main()` 函数可以访问公有函数 `getSpeed()`。因为 `getSpeed()` 是类的一个函数，它对其 `speed` 变量有完全访问权限。这种访问使该函数能够将 `speed` 的值返回给 `main()`。

第 21–27 行包含 `setSpeed()` 函数的定义。它接受一个整数参数，并将 `speed` 的值设置为该参数的值，但前提是该参数大于或等于 0。通过使用访问器并将 `speed` 设为私有，类控制变量的设置方式。这种对负速度的限制就是一个示例。

第 30 行开始 `pedal()` 函数。该函数通过调用 `setSpeed()` 将三轮车的速度增加 1，并显示加速后的当前速度。

第 37 行开始 `brake()` 函数，它通过调用 `setSpeed()` 将速度降低 1，并显示当前速度。如果 `speed` 等于 0，则降低速度的尝试会失败，因为 0 英里/小时是三轮车能行驶的最慢速度。

第 44 行以 `main()` 函数开始程序主体。创建一个名为 `wichita` 的 `Tricycle` 对象，并将其初始速度设置为 0。调用 `Tricycle` 对象的 `pedal()` 和 `brake()` 函数来更改速度。

第 52 行对 `brake()` 的最后一次调用表明速度不会低于 0。如输出所示，三轮车在第 51 行时已经停止。

## 创建和删除对象

定义整数等内置类型有两种方法。一种方法是先定义变量，然后在程序后面为其赋值：

```
int weight;
weight = 7;
```

或者，你可以定义整数并立即初始化它：

```
int weight = 7;
```

初始化将变量的定义与其初始赋值合并。没有什么能阻止你以后更改该值，但初始化确保变量始终有一个值。

