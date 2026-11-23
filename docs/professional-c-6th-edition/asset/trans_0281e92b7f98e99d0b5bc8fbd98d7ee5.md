

class Dog : public Animal
{
    public:
        virtual void bark() { println("Woof!"); }
        void eat() override { println("The dog ate."); }
};

class Bird : public Animal
{
    public:
        virtual void chirp() { println("Chirp!"); }
        void eat() override { println("The bird ate."); }
};

class DogBird : public Dog, public Bird
{
    public:
        using Dog::eat;
};

针对菱形层次结构中顶层类的一种更精细的机制——虚基类，将在本章后面解释。

## 多重继承的用途

到此，你可能会好奇程序员为何要在代码中处理多重继承。多重继承最直接的用例是定义一类对象，它们既是一种东西，也是另一种东西。如第5章所述，任何遵循此模式的现实世界对象不太可能很好地转化为代码。

多重继承最有说服力且简单的用途之一是实现混入类。混入类在第5章中介绍，并在第32章“融入设计技术和框架”中详细讨论。

人们有时使用多重继承的另一个原因是建模基于组件的类。第5章给出了飞行模拟器的示例。Airplane 类拥有引擎、机身、控制装置和其他组件。虽然 Airplane 类的典型实现会将每个组件作为单独的数据成员，但你可以使用多重继承。飞机类将从引擎、机身和控制装置继承，实际上获得所有组件的行为和属性。我建议你远离这种代码，因为它混淆了清晰的 has-a 关系与继承，继承应用于 is-a 关系。推荐的解决方案是让 Airplane 类包含类型为 Engine、Fuselage 和 Controls 的数据成员。

## 有趣且晦涩的继承问题

扩展类会引发各种问题。类的哪些特征可以更改，哪些不可以？什么是非公有继承？什么是虚基类？这些问题及更多内容将在以下章节中解答。

### 更改被重写成员函数的返回类型

大多数情况下，你重写成员函数是为了更改其实现。然而，有时你可能想更改成员函数的其他特征，例如其返回类型。

一个好的经验法则是使用基类所用的完全相同的成员函数声明（或成员函数原型）来重写成员函数。实现可以更改，但原型保持不变。

然而，情况不一定如此。在 C++ 中，只要基类中成员函数的返回类型是指向类的指针或引用，而派生类中的返回类型是指向后代（即更专门化的类）的指针或引用，重写的成员函数就可以更改返回类型。此类类型称为协变返回类型。当基类和派生类处理并行层次结构中的对象时（即另一组与第一个类层次结构相切但相关的类），此功能有时很有用。

例如，考虑一个基本的汽车模拟器。你可能有两个类层次结构，它们模拟不同的现实世界对象，但显然相关。第一个是汽车层次结构。基类 Car 有派生类 GasolineCar 和 ElectricalCar。同样，还有另一个类层次结构，其基类称为 PowerSource，派生类为 GasolinePowerSource 和 ElectricalPowerSource。图 10.11 显示了这两个类层次结构。

![](img/1e3dba313b3eae12647163eeefc3f762_444_0.png)

图 10.11

假设电源可以打印其自身类型，汽油电源有一个名为 fillTank() 的成员函数，而电气电源有一个名为 chargeBatteries() 的成员函数：

```
class PowerSource
{
public:
    virtual void printType() = 0;
};

class GasolinePowerSource : public PowerSource
{
public:
    void printType() override { println("GasolinePowerSource"); }
    virtual void fillTank() { println("Gasoline tank filled up."); }
};

class ElectricalPowerSource : public PowerSource
{
public:
    void printType() override { println("ElectricalPowerSource"); }
    virtual void chargeBatteries() { println("Batteries charged."); }
};
```

现在假设 Car 有一个名为 getFilledUpPowerSource() 的虚成员函数，它返回特定汽车“已加满”的电源的引用：

```
class Car {
public:
    virtual PowerSource& getFilledUpPowerSource() = 0;
};
```

这是一个纯虚抽象成员函数，因为只有在具体派生类中提供实际实现才有意义。由于 GasolinePowerSource 是 PowerSource，GasolineCar 类可以按如下方式实现此成员函数：

```
class GasolineCar : public Car
{
public:
    PowerSource& getFilledUpPowerSource() override
    {
        m_engine.fillTank();
        return m_engine;
    }
private:
    GasolinePowerSource m_engine;
};
```

ElectricalCar 可以按如下方式实现它：

```
class ElectricalCar : public Car
{
public:
    PowerSource& getFilledUpPowerSource() override
    {
        m_engine.chargeBatteries();
        return m_engine;
    }
private:
    ElectricalPowerSource m_engine;
};
```

这些类可以按如下方式测试：

```
GasolineCar gc;
gc.getFilledUpPowerSource().printType();
println("");
ElectricalCar ev;
ev.getFilledUpPowerSource().printType();
```

输出为：

```
Gasoline tank filled up.
GasolinePowerSource
Batteries charged.
ElectricalPowerSource
```

此实现没问题。然而，因为你知道 `GasolineCar` 的 `getFilledUpPowerSource()` 成员函数始终返回 `GasolinePowerSource`，而 `ElectricalCar` 始终返回 `ElectricalPowerSource`，你可以通过更改返回类型向这些类的潜在用户指明这一事实，如下所示：

```
class GasolineCar : public Car
{
public:
    GasolinePowerSource& getFilledUpPowerSource() override
    { /* omitted for brevity */ }
};

class ElectricalCar : public Car
{
public:
    ElectricalPowerSource& getFilledUpPowerSource() override
    { /* omitted for brevity */ }
};
```

判断是否可以更改重写成员函数返回类型的一个好方法是考虑现有代码是否仍然可用；这称为里氏替换原则（LSP）。在前面的示例中，更改返回类型没问题，因为任何假设 `getFilledUpPowerSource()` 成员函数始终返回 `PowerSource` 的代码仍然可以编译并正确运行。因为 `ElectricalPowerSource` 和 `GasolinePowerSource` 都是 `PowerSources`，任何在 `getFilledUpPowerSource()` 返回 `PowerSource` 的结果上调用的成员函数，仍然可以在 `getFilledUpPowerSource()` 返回 `ElectricalPowerSource` 或 `GasolinePowerSource` 的结果上调用。

例如，你不能将返回类型更改为完全不相关的东西，如 `int&`。以下代码无法编译：

```
class ElectricalCar : public Car
{
public:
    int& getFilledUpPowerSource() override // Error!
    { /* omitted for brevity */ }
};
```

这会生成一个编译错误，类似于这样：

> 'ElectricalCar::getFilledUpPowerSource': 重写的虚函数返回类型不同，且与 'Car::getFilledUpPowerSource' 不具有协变性

此示例使用对 `PowerSources` 的引用，而非智能指针。例如，当使用 `shared_ptr` 作为返回类型时，更改返回类型无效。假设 `Car::getFilledUpPowerSource()` 返回 `shared_ptr<PowerSource>`。在这种情况下，你不能将 `ElectricalCar::getFilledUpPowerSource()` 的返回类型更改为 `shared_ptr<ElectricalPowerSource>`。原因是 `shared_ptr` 是一个类模板。会创建 `shared_ptr` 类模板的两个实例化，`shared_ptr<PowerSource>` 和 `shared_ptr<ElectricalPowerSource>`。这两个实例化是完全不同的类型，彼此之间毫无关系。你不能将重写成员函数的返回类型更改为返回完全不同的类型。

