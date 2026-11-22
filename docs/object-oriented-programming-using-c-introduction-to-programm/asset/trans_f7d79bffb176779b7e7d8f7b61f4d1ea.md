

```cpp
class Convertible: public Car
{
    private:
        bool isTopUp;
    public:
        void putTopUp();
        void putTopDown();
        void showCar();
};
```

- 3. 函数 putTopUp() 和 putTopDown() 分别将 isTopUp 字段设置为 true 和 false。

```cpp
void Convertible::putTopUp()
{
    isTopUp = true;
}
void Convertible::putTopDown()
{
    isTopUp = false;
}
```

- 4. showCar() 函数重写了同名的父类函数。它调用父类函数来显示点火和速度的状态，然后还根据 isTopUp 字段的状态显示适当的消息。

```cpp
void Convertible::showCar()
{
    Car::showCar();
    if(isTopUp)
        cout << "Top is up." << endl;
    else
        cout << "Top is down." << endl;
}
```

- 5. 最后，创建一个 main() 函数，声明一个 Convertible 对象，并使用函数启动 Convertible、设置速度、放下和抬起车顶，等等。

```cpp
int main()
{
    Convertible myCar;
    myCar.turnIgnitionOn();
    myCar.setSpeed(35);
    myCar.putTopDown();
    myCar.showCar();
    myCar.setSpeed(70);
    myCar.showCar();
    myCar.putTopUp();
    myCar.turnIgnitionOff();
    myCar.showCar();
    return 0;
}
```

- 6. 将文件再次另存为 Convertible.cpp。编译并运行程序。输出如图 10-31 所示。请注意，Convertible 对象可以访问所有 Car 函数以及其自身更具体的函数。

![](img/931ae0131a3043a96531f0f62c6ccd8c_511_0.png)

图 10-31 Convertible.cpp 程序的输出

## 创建另一个子类

在下一组步骤中，你将创建一个 RaceCar 类，作为你之前创建的 Car 类的子类。RaceCar 具有 Car 的所有属性，但其最大允许速度更高。

- 1. 打开 Car.cpp 文件。删除 main() 函数，并将修改后的文件另存为 RaceCar.cpp。

- 2. 将 Car 类的 private 访问说明符更改为 protected，以便在扩展 Car 类时，其子类可以直接使用 Car 的数据字段。

- 3. 在文件底部，定义 RaceCar 类以扩展 Car，并包含一个新的 setSpeed() 函数，该函数重写 Car 类的 setSpeed() 函数。

```cpp
class RaceCar: public Car
{
    public:
    void setSpeed(int mph);
};
```

- 4. 实现 RaceCar::setSpeed() 函数，使其将 RaceCar 速度设置为传入函数的值，只要速度不超过每小时 200 英里。请记住，Car 的速度限制仅为每小时 65 英里。

```cpp
void RaceCar::setSpeed(int mph)
{
    const int MAX_SPEED = 200;
    if(isIgnitionOn())
    if(mph < MAX_SPEED)
    speed = mph;
    else
    speed = MAX_SPEED;
    else
    cout << "Can't set speed - ignition is off!" << endl;
}
```

- 5. 编写一个 main() 函数，实例化一个 Car 和一个 RaceCar。使用 setSpeed() 函数尝试将每个对象的速度设置为 80，然后显示结果。

```cpp
int main()
{
    Car aCar;
    RaceCar aRaceCar;
    aCar.turnIgnitionOn();
    aCar.setSpeed(80);
    cout << "Car at 80 mph: ";
    aCar.showCar();
    aRaceCar.turnIgnitionOn();
    aRaceCar.setSpeed(80);
    cout << "Race car at 80 mph: ";
    aRaceCar.showCar();
    return 0;
}
```

- 6. 将文件另存为 RaceCar.cpp 并编译它。执行程序。结果如图 10-32 所示。当你尝试将 Car 速度设置为 80 时，它会被降低到 65。但是，80 是 RaceCar 可接受的速度。每个对象使用其自身类的 setSpeed() 函数版本。

![](img/931ae0131a3043a96531f0f62c6ccd8c_512_0.png)

图 10-32 RaceCar.cpp 程序的输出

- 7. 更改 Car 和 RaceCar 的速度值，然后再次编译和运行程序，以确保函数工作正确，无论设置的速度高于还是低于 65 和 200 的截止值。

## 使用多重继承

在下一组步骤中，你将创建一个新类 ConvertibleRaceCar，它同时继承自 Convertible 和 RaceCar。

- 1. 要么将 Car、Convertible 和 RaceCar 三个类的定义粘贴到同一文件中，要么开始一个新文件并使用 #include 语句将这些文件包含到新文件中。

- 2. 创建 ConvertibleRaceCar 类，该类不包含任何新的数据成员或自身的函数。

```cpp
class ConvertibleRaceCar : public Convertible, public RaceCar
{
};
```

- 3. 添加一个 main() 函数，实例化一个 ConvertibleRaceCar 并测试所有源自父类的函数——尝试设置各种速度以及放下和抬起车顶。

```cpp
int main()
{
    ConvertibleRaceCar aCar;
    aCar.turnIgnitionOn();
    aCar.setSpeed(30);
    cout << "Car at 30 mph: ";
    aCar.showCar();
    aCar.putTopDown();
    aCar.setSpeed(80);
    cout << "Car at 80 mph with top down: ";
    aCar.showCar();
    aCar.putTopUp();
    aCar.setSpeed(210);
    cout << "Car at 210 mph with top up: ";
    aCar.showCar();
    return 0;
}
```

- 4. 将文件另存为 ConvertibleRaceCar.cpp 并编译程序。你应该会收到错误消息，指出 turnIgnitionOn() 等函数是歧义的，因为它们在两个父类中都存在。为纠正此问题，如下面的阴影部分所示，将关键字 virtual 添加到 Convertible 和 RaceCar 类的类头中：

```cpp
class Convertible : virtual public Car
class RaceCar : virtual public Car
```

添加 virtual 关键字可确保原始基类 Car 的成员仅被继承一次。

- 5. 保存文件，再次编译并执行。输出如图 10-33 所示。尽管 ConvertibleRaceCar 类没有自身的成员，但它可以访问其祖先的所有非私有数据字段和函数。

![](img/931ae0131a3043a96531f0f62c6ccd8c_513_0.png)

图 10-33 ConvertibleRaceCar.cpp 程序的输出

## 章节摘要

- ¶1 C++ 中的继承意味着你可以创建从现有类派生属性的类；换句话说，新创建的类可以吸收已使用类的所有数据字段和函数。当一个类从另一个类派生时，原始类是父类、基类、超类或祖先；派生类是子类、派生类或后代。

- ¶2 要真正实现“面向对象”，编程语言必须支持继承。从现有类派生新类的程序具有多种优势；你的类所需的大部分代码已经编写并经过测试。

- ¶3 要创建派生类，你需要包含关键字 class、派生类名称、冒号、类访问说明符（public、private 或 protected 之一）、基类名称、左花括号、类定义语句、右花括号和分号。

- ¶4 当一个类作为其他类的基类时，从派生类创建对象时会包含其所有成员。但是，基类的私有成员无法从子类函数中直接访问。访问说明符遵循以下规则：私有数据和函数只能在类内部访问，受保护的数据和函数只能由类函数或子类中的函数访问，公共数据和函数可以在任何地方访问。以下内容永远不会被继承：构造函数、析构函数、友元函数、静态数据成员、静态成员函数、重载的 new 运算符和重载的 = 运算符。

- ¶5 定义派生类时，可以在基类名称之前插入三个类访问说明符（public、private 或 protected）之一。C++ 程序员通常对继承使用 public 访问说明符。类的私有数据只能由类的成员函数（或友元函数）访问，而不能由派生类中的任何函数访问。如果一个类作为基类，其数据成员通常是受保护的——或者数据成员是私有的，并提供公共函数来检索值。派生类中的继承访问说明符通常是 public，以便派生类可以引用基类的所有非私有数据和函数，并且非私有基类成员在派生类中保留其原始可访问性级别。当一个类从另一个派生类派生时，新派生类对基类成员的访问权限永远不会比其直接前任更宽松。

- ¶6 存在九种继承访问说明符组合：基类中私有、受保护或公共的成员可以以私有、受保护或公共访问权限继承。此外，你可以为任何派生类成员重写类访问说明符。对于大多数 C++ 类，数据是私有或受保护的，大多数函数是公共的。大多数继承使用 public 访问权限激活，以便子类成员保留父类中可用的相同访问权限。但是，你可以通过使用任何三个访问说明符进行继承，并为特定子类成员重写访问说明符，来实现各种效果。

- ¶7 任何与父类具有相同名称和参数列表的子类函数都会重写父函数；任何与父类具有相同名称但参数不同的子类函数都会重载父函数。当任何

