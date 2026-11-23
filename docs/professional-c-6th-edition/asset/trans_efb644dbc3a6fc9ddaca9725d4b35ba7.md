

```
int main()
{
    FordFactory fordFactory;
    ToyotaFactory toyotaFactory;
    createSomeCars (fordFactory);
    createSomeCars (toyotaFactory);
}
```

此代码片段的输出如下：

```
Sedan: Ford Sedan
SUV: Ford SUV
Sedan: Toyota Sedan
SUV: Toyota SUV
```

## 工厂方法模式

工厂相关模式的第二种称为工厂方法模式。使用此模式，完全由具体工厂决定创建哪种对象。在之前的抽象工厂示例中，ICarFactory 有一个成员函数，用于创建 SUV 或轿车。使用工厂方法模式，你只需向工厂请求一辆汽车，具体工厂决定构建什么。让我们看看另一个汽车工厂模拟。

### 示例：第二个汽车工厂模拟

在现实世界中，当你谈论驾驶汽车时，可以不提及具体的汽车类型。你可能在讨论一辆丰田或福特。这无关紧要，因为丰田和福特都是可以驾驶的。现在，假设你想要一辆新车。那么你需要指定你想要丰田还是福特，对吧？不总是。你可以直接说，“我想要一辆车”，并且根据你所在的位置，你会得到一辆特定的汽车。如果你在丰田工厂说“我想要一辆车”，很可能你会得到一辆丰田。（或者你会被逮捕，这取决于你如何提出。）如果你在福特工厂说“我想要一辆车”，你会得到一辆福特。

相同的概念也适用于 C++ 编程。第一个概念，即可驾驶的通用汽车，并非新鲜事物；它是标准多态，在第 5 章“使用类进行设计”中有所描述。你可以编写一个抽象的 ICar 接口，定义一个虚拟 drive() 成员函数。丰田和福特都可以实现这样的接口。

你的程序可以驾驶汽车，而不需要知道它们到底是丰田还是福特。然而，使用标准面向对象编程时，唯一需要指定丰田或福特的地方是在创建汽车时。在这里，你需要调用其中一个的构造函数。你不能只说，“我想要一辆车。”然而，假设你还有一个平行的汽车工厂类层次结构。CarFactory 基类可以定义一个公共非虚拟 requestCar() 成员函数，将工作转发给私有虚拟 createCar() 成员函数。ToyotaFactory 和 FordFactory 派生类重写 createCar() 成员函数来构建丰田或福特。图 33.3 显示了 ICar 和 CarFactory 层次结构。

![](img/1e3dba313b3eae12647163eeefc3f762_1238_0.png)

图 33.3

现在，假设程序中有一个 `CarFactory` 对象。当程序中的代码（例如汽车经销商）想要一辆新车时，它会在 `CarFactory` 对象上调用 `requestCar()`。根据该汽车工厂到底是 `ToyotaFactory` 还是 `FordFactory`，代码会得到一辆 `Toyota` 或一辆 `Ford`。图 33.4 显示了使用 `ToyotaFactory` 的汽车经销商程序中的对象。

![](img/1e3dba313b3eae12647163eeefc3f762_1238_1.png)

图 33.4

图 33.5 显示了相同的程序，但使用 `FordFactory` 而不是 `ToyotaFactory`。请注意，`CarDealer` 对象及其与工厂的关系保持不变。

![](img/1e3dba313b3eae12647163eeefc3f762_1238_2.png)

图 33.5

此示例演示了如何将多态与工厂一起使用。当你向汽车工厂请求一辆汽车时，你可能不知道它是丰田工厂还是福特工厂，但无论哪种情况，它都会给你一辆可以驾驶的汽车。这种方法会导致易于扩展的程序；只需更改工厂实例，就可以让程序在完全不同的一组对象和类上工作。

## 工厂方法的实现

使用工厂的一个原因是，你想要创建的对象的类型可能取决于某些条件。例如，如果你想要一辆汽车，你可能希望将订单下到迄今收到请求最少的工厂，而不管你最终得到的是丰田还是福特。以下实现展示了如何在 C++ 中编写此类工厂。

我们需要的第一件事是汽车的层次结构：

```
export class ICar
{
    public:
    virtual ~ICar() = default; // Always a virtual destructor!
    virtual std::string info() const = 0;
};

export class Ford : public ICar
{
    public:
    std::string info() const override { return "Ford"; }
};

export class Toyota : public ICar
{
    public:
    std::string info() const override { return "Toyota"; }
};
```

CarFactory 基类稍微有趣一些。每个工厂都会跟踪生产的汽车数量。当调用公共非虚拟 requestCar() 成员函数时，工厂生产的汽车数量加一，并调用私有虚拟 createCar() 成员函数，该函数创建并返回一个新的具体汽车。这种惯例也称为非虚拟接口惯例（NVI）。其思想是，各个工厂重写 createCar() 以返回适当类型的汽车。CarFactory 本身实现 requestCar()，负责更新生产的汽车数量。requestCar() 成员函数是模板方法设计模式的一个示例。

CarFactory 还提供一个公共成员函数，用于查询每个工厂生产的汽车数量。CarFactory 类及其派生类的类定义如下：

```
export class CarFactory
{
    public:
    virtual ~CarFactory() = default; // Always a virtual destructor!
    // Omitted defaulted default ctor, copy/move ctor, copy/move assignment op.

    std::unique_ptr<ICar> requestCar()
    {
    // Increment the number of cars produced and return the new car.
    ++m_numberOfCarsProduced;
    return createCar();
    }

    unsigned getNumberOfCarsProduced() const { return m_numberOfCarsProduced; }

    private:
    virtual std::unique_ptr<ICar> createCar() = 0;
    unsigned m_numberOfCarsProduced { 0 };
};
```

```
export class FordFactory final : public CarFactory
{
 private:
 std::unique_ptr<ICar> createCar() override {
 return std::make_unique<Ford>();
 }
};
```

```
export class ToyotaFactory final : public CarFactory
{
 private:
 std::unique_ptr<ICar> createCar() override {
 return std::make_unique<Toyota>();
 }
};
```

如你所见，派生类只需重写 createCar() 以返回其生产的特定类型的汽车。

> 注意 工厂方法是实现虚拟构造函数的一种方式，虚拟构造函数是创建不同类型对象的成员函数。例如，requestCar() 成员函数会创建丰田和福特，具体取决于调用它的具体工厂对象。

## 使用工厂方法

使用工厂的最简单方法是实例化它并调用相应的成员函数，如下面的代码片段所示：

```
ToyotaFactory myFactory;
auto myCar { myFactory.requestCar() };
println!("{}", myCar->info()); // Outputs Toyota
```

一个更有趣的示例利用虚拟构造函数的思想，在生产汽车最少的工厂中构建一辆汽车。为此，你可以创建一个名为 LeastBusyFactory 的新工厂，它从 CarFactory 派生，并在其构造函数中接受多个其他 CarFactory 对象。与所有 CarFactory 类一样，LeastBusyFactory 重写 createCar() 成员函数。其实现会在传递给构造函数的工厂列表中找到最不繁忙的工厂，并请求该工厂创建一辆汽车。以下是此类工厂的实现：

```
class LeastBusyFactory final : public CarFactory
{
 public:
 // Constructs an instance, taking ownership of the given factories.
 explicit LeastBusyFactory(std::vector<std::unique_ptr<CarFactory>> factories);
 private:
 std::unique_ptr<ICar> createCar() override;
 std::vector<std::unique_ptr<CarFactory>> m_factories;
};
```

```
LeastBusyFactory::LeastBusyFactory(std::vector<std::unique_ptr<CarFactory>> factories)
 : m_factories { std::move(factories) }
{
```

